# File utilities

Active contributors: Arunkumar Selvam, Abhijit Kshirsagar, Sanjay Rao, factory-senura-jayatunge

CardDemo ships a set of small batch programs and JCL jobs that read and print the master files, wait for a given time, define files, transfer data and submit jobs. They do no business processing. Most exist to give migration tooling a variety of file organizations, record formats, data types and z/OS utilities to convert.

## Purpose

These jobs cover cases that the core cycle does not: variable-length and array records, an assembler date routine called from COBOL, an assembler timer wait, ESDS and RRDS files, FTP, text-to-PDF conversion, the internal reader and GDG definitions. Four reader jobs and WAITSTEP run locally; the rest are JCL for a real mainframe. The core cycle itself is described in [Batch cycle](systems--batch-cycle).

## Directory layout

```
app/
  cbl/
    CBACT01C.cbl   READACCT: account master -> 3 extract files
    CBACT02C.cbl   READCARD: print card master
    CBACT03C.cbl   READXREF: print cross-reference
    CBCUS01C.cbl   READCUST: print customer master
    COBSWAIT.cbl   WAITSTEP: read centiseconds, call MVSWAIT
  asm/
    COBDATFT.asm   date format conversion called by CBACT01C
    MVSWAIT.asm    STIMER wait called by COBSWAIT
  cpy/CODATECN.cpy interface record for COBDATFT
  jcl/
    READACCT.jcl READCARD.jcl READXREF.jcl READCUST.jcl WAITSTEP.jcl
    ESDSRRDS.jcl FTPJCL.JCL TXT2PDF1.JCL INTRDRJ1.JCL INTRDRJ2.JCL
    PRTCATBL.jcl REPTFILE.jcl DEFCUST.jcl
tools/shims/
  COBDATFT.cbl     COBOL port of the assembler, for local runs
  MVSWAIT.cbl      COBOL port of the assembler, for local runs
```

## Key abstractions

| Name | File path | Description |
|:--|:--|:--|
| `OUT-ACCT-REC` | `app/cbl/CBACT01C.cbl` | 107-byte fixed extract of an account; cycle debit stored as `COMP-3`. |
| `ARR-ARRAY-REC` | `app/cbl/CBACT01C.cbl` | 110-byte record with `ARR-ACCT-BAL OCCURS 5 TIMES` (zoned balance plus `COMP-3` debit). |
| `VBRC-REC1`, `VBRC-REC2` | `app/cbl/CBACT01C.cbl` | Variable-length records of 12 and 39 bytes written to a `RECORDING MODE IS V` file, `FROM 10 TO 80 DEPENDING ON WS-RECD-LEN`. |
| `CODATECN-REC` | `app/cpy/CODATECN.cpy` | Input type (`1` = `YYYYMMDD`, `2` = `YYYY-MM-DD`), input date, output type (`1` = `YYYY-MM-DD`, `2` = `YYYYMMDD`), output date, error message. |
| `MVSWAIT-TIME` | `app/cbl/COBSWAIT.cbl` | `PIC 9(8) COMP` delay in hundredths of a second, passed to `MVSWAIT`. |

## Reader jobs

| Job | Program | Input DD | Output |
|:--|:--|:--|:--|
| READACCT | `app/cbl/CBACT01C.cbl` | `ACCTFILE` (account KSDS) | SYSOUT plus `OUTFILE` (`ACCTDATA.PSCOMP`, FB 107), `ARRYFILE` (`ACCTDATA.ARRYPS`, FB 110), `VBRCFILE` (`ACCTDATA.VBPS`, VB 84) |
| READCARD | `app/cbl/CBACT02C.cbl` | `CARDFILE` | SYSOUT, one line per card |
| READXREF | `app/cbl/CBACT03C.cbl` | `XREFFILE` | SYSOUT, one line per cross-reference |
| READCUST | `app/cbl/CBCUS01C.cbl` | `CUSTFILE` | SYSOUT, one line per customer |

CBACT02C, CBACT03C and CBCUS01C share one shape: open, read sequentially in key order until status `10`, `DISPLAY` each record, close. On `main`, CBACT03C and CBCUS01C displayed each record twice (once in the read paragraph and once in the main loop); the `agent-readiness-tooling` branch comments out the copy in the read paragraph. `app/jcl/READCUST.jcl` has `NOTIFY=&SYUID`, a typo for `&SYSUID`.

### READACCT extracts

For each account, `app/cbl/CBACT01C.cbl` displays every field, then:

```mermaid
graph LR
    A["ACCTFILE record"] --> B["1300 copy fields to OUT-ACCT-REC"]
    B --> C["CALL COBDATFT: reissue date YYYY-MM-DD to YYYYMMDD"]
    C --> D["WRITE OUTFILE"]
    A --> E["1400 fill ARR-ARRAY-REC"]
    E --> F["WRITE ARRYFILE"]
    A --> G["1500 fill VBRC-REC1 and VBRC-REC2"]
    G --> H["WRITE VBRCFILE twice, 12 then 39 bytes"]
```

- `OUTFILE`: the account fields in order. The reissue date goes through `COBDATFT` (`app/asm/COBDATFT.asm`) with input and output type `2`, so a `YYYY-MM-DD` date becomes `YYYYMMDD` and the last two bytes of the 10-byte field stay blank. A zero `ACCT-CURR-CYC-DEBIT` is replaced by `2525.00`; on `main` a non-zero debit was never copied, and the branch adds the `ELSE` that copies it.
- `ARRYFILE`: slot 1 holds the current balance and debit `1005.00`, slot 2 the balance and `1525.00`, slot 3 `-1025.00` and `-2500.00`, slots 4 and 5 stay zero. The values are fixed test data, not derived from the account.
- `VBRCFILE`: record 1 is the account id and active status (12 bytes); record 2 is the id, current balance, credit limit and reissue year (39 bytes).

## WAITSTEP

`app/jcl/WAITSTEP.jcl` runs `app/cbl/COBSWAIT.cbl` with SYSIN `00003600` (36 seconds). COBSWAIT `ACCEPT`s the 8-character value, moves it to a binary field and calls `MVSWAIT`. `app/asm/MVSWAIT.asm` loads the value and issues the `ASMWAIT` macro (from `app/maclib/`), a timer wait in hundredths of a second. The Control-M definitions in `app/scheduler/CardDemo.controlm` include WAITSTEP as a job in the daily, weekly and monthly folders; see [Batch cycle](systems--batch-cycle).

## Mainframe-only utility jobs

| JCL | Programs | What it does |
|:--|:--|:--|
| `app/jcl/ESDSRRDS.jcl` | IEFBR14, IEBGENER, IDCAMS | Writes ten in-stream user security seed records (`ADMIN001` to `ADMIN005`, `USER0001` to `USER0005`) to a PS file, then defines `USRSEC.VSAM.ESDS` (`NONINDEXED`) and `USRSEC.VSAM.RRDS` (`NUMBERED`) and `REPRO`s the records into both. The seed records are the public demo users; see [User security](records--user-security). |
| `app/jcl/FTPJCL.JCL` | FTP | `PUT 'AWS.M2.CARDEMO.FTP.TEST' welcome.txt` to `MY.FTP.SERVER.COM`. On the tooling branch the login comes from the submitter's `NETRC` data set (`//NETRC DD DSN=&SYSUID..NETRC`), and the header explains the one-time setup. See [Security](security). |
| `app/jcl/TXT2PDF1.JCL` | IKJEFT1B (TSO batch) with the `TXT2PDF` REXX exec | Converts the text statement `AWS.M2.CARDDEMO.STATEMNT.PS` from [Statements](features--statements) to `STATEMNT.PS.PDF`. Needs the TXT2PDF libraries `AWS.M2.LBD.TXT2PDF.LOAD` and `.EXEC`, which are not in the repository. |
| `app/jcl/INTRDRJ1.JCL` | IDCAMS, IEBGENER | Copies `AWS.M2.CARDEMO.FTP.TEST` to `.BKUP`, then copies member `INTRDRJ2` of `AWS.M2.CARDDEMO.JCL` to `SYSOUT=(A,INTRDR)`, which submits it. |
| `app/jcl/INTRDRJ2.JCL` | IDCAMS | The job submitted by INTRDRJ1: `REPRO` of `.BKUP` to `.BKUP.INTRDR`. Its comment mentions IMS `DEMODB`, which does not match what it does. |
| `app/jcl/PRTCATBL.jcl` | IEFBR14, `REPROC` proc, SORT | Unloads the TCATBAL KSDS to `TCATBALF.BKUP(+1)` and sorts it into a printable `TCATBALF.REPT` with the balance edited as `TTTTTTTTT.TT`. Useful for checking [Transaction posting](features--transaction-posting) and [Interest calculation](features--interest-calculation). |
| `app/jcl/REPTFILE.jcl` | IDCAMS | Defines the GDG base `AWS.M2.CARDDEMO.TRANREPT` with `LIMIT(10)` for [Transaction reports](features--transaction-reports). |
| `app/jcl/DEFCUST.jcl` | IDCAMS | Deletes `AWS.CCDA.CUSTDATA.CLUSTER` and defines `AWS.CUSTDATA.CLUSTER` with `KEYS(10 0)`. The names do not use the `AWS.M2.CARDDEMO` prefix of the other jobs, and the key is 10 bytes while `CUST-ID` is 9; the `CUSTFILE` load job is the one the install steps use. |

The INTRDR pair and the online report request in [Transaction reports](features--transaction-reports) are the two ways CardDemo submits a job from another job or transaction.

## Running it locally

`tools/carddemo.py` defines `READACCT`, `READCARD`, `READXREF`, `READCUST` and `WAITSTEP`. The local `WAITSTEP` passes SYSIN `00000050` (0.5 seconds) instead of 36 seconds. The assembler routines are replaced by `tools/shims/COBDATFT.cbl` (same type 1 and type 2 conversions, `INVALID INPUT` otherwise) and `tools/shims/MVSWAIT.cbl` (`CBL_GC_NANOSLEEP`). None of the mainframe-only jobs above run locally. See [Local toolchain](systems--local-toolchain).

## Entry points for modification

- Extract formats: `1300-POPUL-ACCT-RECORD`, `1400-POPUL-ARRAY-RECORD`, `1500-POPUL-VBRC-RECORD` in `app/cbl/CBACT01C.cbl`, together with the DCB `LRECL` values in `app/jcl/READACCT.jcl` and the `READACCT` job in `tools/carddemo.py`.
- Date conversion: any change to `app/asm/COBDATFT.asm` must be mirrored in `tools/shims/COBDATFT.cbl`, and the same for `MVSWAIT`.
- The `sensitive-display` lint rule forbids `DISPLAY` of card numbers and SSNs in new code; the reader programs predate it. See [COBOL linter](systems--cobol-linter).

## Tests

- `tests/integration/test_reader_jobs.py`: READCARD, READXREF and READCUST print each sample record exactly once in key order; READACCT writes the three extracts with the expected bytes, including both branches of the cycle debit rule; TRANVALD prints the expected lookup lines.
- `tests/integration/test_waitstep.py`: a 50-centisecond wait takes at least 0.5 s and a zero wait returns in under 0.45 s.
- `tests/integration/test_abends.py`: each batch program (CBACT01C to CBACT04C, CBCUS01C, CBTRN01C to CBTRN03C) abends with `FILE STATUS IS: NNNN0035`, `ABENDING PROGRAM` and `CEE3ABD: USER ABEND U0999` when its first input is missing.

More on the harness in [Testing](how-to-contribute--testing).

## Key source files

| File | Purpose |
|:--|:--|
| `app/cbl/CBACT01C.cbl` | Account reader with three extract formats |
| `app/cbl/CBACT02C.cbl` | Card reader |
| `app/cbl/CBACT03C.cbl` | Cross-reference reader |
| `app/cbl/CBCUS01C.cbl` | Customer reader |
| `app/cbl/COBSWAIT.cbl` | Wait driver |
| `app/asm/COBDATFT.asm` | Date conversion |
| `app/asm/MVSWAIT.asm` | Timer wait |
| `app/cpy/CODATECN.cpy` | COBDATFT interface |
| `tools/shims/COBDATFT.cbl`, `tools/shims/MVSWAIT.cbl` | Local ports of the assembler |
| `tests/integration/test_reader_jobs.py` | Reader job tests |
| `tests/integration/test_waitstep.py` | Wait tests |
| `tests/integration/test_abends.py` | Missing-input abend tests |
