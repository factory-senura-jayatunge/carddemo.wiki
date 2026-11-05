# Architecture

CardDemo has two runtime halves that share one set of VSAM files: a CICS online application for cardholders and administrators, and a JCL batch cycle that posts transactions and produces statements and reports. Three optional modules bolt DB2, IMS DB and MQ onto that core. This fork adds a third half that only exists off the mainframe: a local toolchain that builds, runs and tests the batch programs with GnuCOBOL.

## System context

```mermaid
graph LR
    subgraph Mainframe
        CICS["CICS online programs (CO*)"]
        Batch["Batch jobs (JCL + CB* programs)"]
        VSAM[("VSAM files")]
        Opt["Optional modules: DB2, IMS DB, MQ"]
    end
    User["3270 terminal user"] -->|"transaction CC00"| CICS
    CICS -->|"READ / WRITE / REWRITE"| VSAM
    CICS -->|"TDQ JOBS submits TRANREPT"| Batch
    Batch -->|"IDCAMS load, post, report"| VSAM
    Sched["CA7 / Control-M"] -->|"schedules"| Batch
    Opt -->|"reads"| VSAM
    subgraph Workstation
        Tool["tools/carddemo.py"]
        Tests["tests/ + scripts/cobol_lint.py"]
    end
    Tool -->|"GnuCOBOL build and run"| Batch
    Tests -->|"verify"| Tool
```

## Languages and size

Line counts of the tracked sources on the `agent-readiness-tooling` branch (from `git ls-files`, counted with `wc -l`):

```mermaid
xychart-beta horizontal
    title "Lines by file type"
    x-axis ["COBOL programs", "Copybooks", "Python", "BMS maps", "JCL", "Markdown", "CSD", "Procs", "Shell", "Control cards", "Assembler"]
    y-axis "Lines" 0 --> 32000
    bar [30623, 10650, 7105, 5756, 3402, 3046, 683, 588, 425, 252, 114]
```

[By the numbers](by-the-numbers) has the full breakdown.

## Online application (CICS)

Every online program is pseudo-conversational. It checks `EIBCALEN` to tell a first entry from a re-entry, sends or receives one BMS map, and ends with `EXEC CICS RETURN TRANSID(...) COMMAREA(...)`. Programs hand control to each other with `EXEC CICS XCTL` and pass state in the shared commarea `app/cpy/COCOM01Y.cpy` (`CARDDEMO-COMMAREA`: from/to transaction and program, user id, user type `A` or `U`, program context, and the selected customer, account and card).

```mermaid
graph TD
    SGN["COSGN00C (CC00) sign-on"] -->|"user type U"| MEN["COMEN01C (CM00) main menu"]
    SGN -->|"user type A"| ADM["COADM01C (CA00) admin menu"]
    MEN --> ACT["Account view/update: COACTVWC, COACTUPC"]
    MEN --> CRD["Cards: COCRDLIC, COCRDSLC, COCRDUPC"]
    MEN --> TRN["Transactions: COTRN00C, COTRN01C, COTRN02C"]
    MEN --> RPT["Reports: CORPT00C"]
    MEN --> BIL["Bill payment: COBIL00C"]
    ADM --> USR["Users: COUSR00C to COUSR03C"]
    RPT -->|"JCL records to TDQ JOBS"| JOB["TRANREPT batch job"]
```

Screens are BMS mapsets in `app/bms/`; each has a generated symbolic map copybook of the same name in `app/cpy-bms/`. CICS resources (programs, transactions, mapsets, the VSAM `FILE` definitions and the extra-partition queue `JOBS`) are defined in `app/csd/CARDDEMO.CSD`. Details: [Online CICS layer](systems--online-cics).

## Batch cycle

Batch jobs in `app/jcl/` fall into three groups:

- **Load and housekeeping.** IDCAMS and IEBGENER jobs define and load the VSAM files from flat sample data (`ACCTFILE`, `CARDFILE`, `CUSTFILE`, `XREFFILE`, `TRANFILE`, `DISCGRP`, `TCATBALF`, `TRANCATG`, `TRANTYPE`, `DUSRSECJ`), define GDG bases (`DEFGDGB`), and close or open the files in CICS through SDSF (`CLOSEFIL`, `OPENFIL`).
- **Processing.** `POSTTRAN` runs `app/cbl/CBTRN02C.cbl` to post the daily transaction file; `INTCALC` runs `app/cbl/CBACT04C.cbl` to compute interest; `COMBTRAN` sorts system and daily transactions together; `CREASTMT` runs `app/cbl/CBSTM03A.CBL` to print statements; `TRANREPT` runs `app/cbl/CBTRN03C.cbl` for the transaction report.
- **Utilities and demos.** Reader jobs (`READACCT`, `READCARD`, `READXREF`, `READCUST`), `CBEXPORT`/`CBIMPORT` data migration, `WAITSTEP`, FTP, text-to-PDF and internal reader examples.

```mermaid
graph LR
    D["DALYTRAN daily file"] --> P["POSTTRAN (CBTRN02C)"]
    P -->|"posted"| T[("TRANSACT")]
    P -->|"balances"| A[("ACCTDATA, TCATBALF")]
    P -->|"rejects"| R["DALYREJS GDG"]
    A --> I["INTCALC (CBACT04C)"]
    I -->|"interest transactions"| C["COMBTRAN (SORT)"]
    T --> C
    C --> S["CREASTMT (CBSTM03A)"]
    C --> X["TRANREPT (CBTRN03C)"]
```

The job order, GDGs and the CA7 and Control-M definitions in `app/scheduler/` are covered in [Batch cycle](systems--batch-cycle). The batch programs share one error-handling shape: they check each `FILE STATUS`, keep a result code in `APPL-RESULT`, and on failure perform `9910-DISPLAY-IO-STATUS` and `9999-ABEND-PROGRAM`, which calls the LE service `CEE3ABD`.

## Data

The data model lives in copybooks in `app/cpy/`: customer (`CVCUS01Y`), account (`CVACT01Y`), card (`CVACT02Y`), card/account/customer cross-reference (`CVACT03Y`), transaction (`CVTRA05Y`), daily transaction (`CVTRA06Y`), category balance (`CVTRA01Y`), and reference data for disclosure groups, transaction types and categories (`CVTRA02Y` to `CVTRA04Y`). The files are VSAM KSDS clusters, some with alternate indexes (card by account, cross-reference by account). Sample data comes in two encodings: `app/data/EBCDIC/` for binary upload to z/OS and `app/data/ASCII/` for local runs. See [VSAM data stores](systems--vsam-data-stores) and [Records](records).

## Optional modules

The modules live under `app/app-*/`, each with its own `cbl/`, `cpy/`, `bms/`, `csd/` and `jcl/` folders. They may use base copybooks but the base application must not depend on them, and they must not depend on each other; the linter enforces this. See [Optional modules](optional-modules).

## Local toolchain

```mermaid
graph TD
    MK["Makefile"] --> CD["tools/carddemo.py"]
    CD -->|"reads"| MAN["tools/batch-programs.toml"]
    CD -->|"cobc -std=ibm -fsign=EBCDIC"| BLD["build/release, build/trace"]
    CD -->|"shims for CEE3ABD, CEEDAYS, COBDATFT, MVSWAIT"| BLD
    CD -->|"DD_name env vars, sample data"| RUN["build/run/JOB"]
    TST["tests/run_tests.py"] -->|"runs jobs, compares"| ORA["tests/oracle.py"]
    TST -->|"-ftrace"| COV["tests/paracov.py coverage"]
    LNT["scripts/cobol_lint.py"] -->|"rules + cobc -fsyntax-only"| SRC["app/ sources"]
    CHK["make check (tools/check.py)"] --> LNT
    CHK --> TST
```

`tools/carddemo.py` compiles the 14 runnable batch programs listed in `tools/batch-programs.toml`, plus COBOL stand-ins in `tools/shims/` for LE and assembler routines that do not exist off z/OS, and the `tools/drivers/PARMRUN.cbl` driver that passes a JCL `PARM` to `CBACT04C`. It emulates JCL by mapping each DD name to a file through GnuCOBOL's `DD_<name>` environment variables, using the DD names from the real JCL. The test runner compares results with values `tests/oracle.py` computes independently from the copybook layouts. See [Local toolchain](systems--local-toolchain), [Testing](how-to-contribute--testing), [COBOL linter](systems--cobol-linter) and [CI and release](systems--ci-and-release).

## Key source files

| File | Purpose |
|:--|:--|
| `app/cpy/COCOM01Y.cpy` | Commarea shared by every online program |
| `app/csd/CARDDEMO.CSD` | CICS resource definitions for the base application |
| `app/cbl/COSGN00C.cbl` | Sign-on and routing to the user or admin menu |
| `app/cbl/CBTRN02C.cbl` | Daily transaction posting |
| `app/jcl/POSTTRAN.jcl` | JCL for posting |
| `app/scheduler/CardDemo.ca7` | CA7 schedule definitions |
| `tools/carddemo.py` | Local build and job runner |
| `tools/batch-programs.toml` | Build manifest: programs, shims, drivers, exclusions, datasets |
| `tests/oracle.py` | Independent model of expected batch results |
| `scripts/cobol_lint.py` | COBOL and JCL linter |
