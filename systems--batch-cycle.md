# Batch cycle

Active contributors: Sanjay Rao, Arunkumar Selvam, Abhijit Kshirsagar, vikas020487

The batch side of CardDemo is 38 JCL members in `app/jcl/`, two cataloged procedures in `app/proc/`, one IDCAMS control card in `app/ctl/`, and job schedules for CA7 and Control-M in `app/scheduler/`. A batch run closes the CICS files, reloads or backs up the VSAM masters, posts the day's transactions, calculates interest, rebuilds the transaction master and its alternate index, produces statements, and reopens the files for CICS.

On a mainframe the jobs are submitted in order by hand, by a scheduler, or by the legacy FTP scripts. On a workstation the JCL is not executed; the [local toolchain](systems--local-toolchain) emulates the runnable jobs from their DD names.

## Purpose

This page explains how the jobs fit together. What each processing program computes is on the feature pages: [Transaction posting](features--transaction-posting), [Interest calculation](features--interest-calculation), [Statements](features--statements), [Transaction reports](features--transaction-reports), [Data export and import](features--data-export-import) and [File utilities](features--file-utilities). Restart and recovery steps are in [Operations](operations).

## Directory layout

```
app/
  jcl/        38 jobs: data loads, GDG definitions, processing, utilities
  proc/       REPROC.prc       IDCAMS REPRO with FILEIN/FILEOUT DDs
              TRANREPT.prc     unload, filter/sort, CBTRN03C report
  ctl/        REPROCT.ctl      REPRO INFILE(FILEIN) OUTFILE(FILEOUT)
  scheduler/  CardDemo.ca7     CA7 job listings with triggers
              CardDemo.controlm  Control-M folder definitions (XML)
scripts/
  run_full_batch.sh, run_posting.sh, run_interest_calc.sh   FTP-to-JES drivers
```

## Key abstractions

| Name | File | Description |
|:--|:--|:--|
| REPROC | `app/proc/REPROC.prc` | One IDCAMS step `PRC001` with `FILEIN`, `FILEOUT` (both `NULLFILE` by default) and `SYSIN` from `&CNTLLIB(REPROCT)`. Callers override `PRC001.FILEIN` and `PRC001.FILEOUT`. |
| REPROCT | `app/ctl/REPROCT.ctl` | The single control statement `REPRO INFILE(FILEIN) OUTFILE(FILEOUT)`. |
| TRANREPT procedure | `app/proc/TRANREPT.prc` | Unloads TRANSACT to `TRANSACT.BKUP(+1)`, sorts and filters it by processing date into `TRANSACT.DALY(+1)` with DFSORT symbols, then runs `CBTRN03C` to write `TRANREPT(+1)`. The PROC statement inside is named `REPROC`, not `TRANREPT`. |
| GDG bases | `app/jcl/DEFGDGB.jcl`, `app/jcl/DEFGDGD.jcl`, `app/jcl/DALYREJS.jcl` | Generation data groups with `LIMIT(5) SCRATCH` for backups, daily extracts, reports and rejects. |
| CLOSEFIL / OPENFIL | `app/jcl/CLOSEFIL.jcl`, `app/jcl/OPENFIL.jcl` | Run `PGM=SDSF` and send `/F CICSAWSA,'CEMT SET FIL(...) CLO'` (or `OPE`) to the CICS region. |
| Schedules | `app/scheduler/CardDemo.ca7`, `app/scheduler/CardDemo.controlm` | Trigger chains for the same jobs under CA7 and Control-M. |

## JCL conventions

The members in `app/jcl/` share these habits:

- Job card `CLASS=A,MSGCLASS=0,NOTIFY=&SYSUID` (several, such as `app/jcl/CREASTMT.JCL` and `app/jcl/DUSRSECJ.jcl`, use `MSGCLASS=H`). Dataset names start with the HLQ `AWS.M2.CARDDEMO`; `app/jcl/CBADMCDJ.jcl` sets it with `SET HLQ=AWS.M2.CARDDEMO`, most jobs hard-code it.
- Program steps load from `STEPLIB DD DSN=AWS.M2.CARDDEMO.LOADLIB`. Jobs that call a procedure use `JCLLIB ORDER=('AWS.M2.CARDDEMO.PROC')` and pass `CNTLLIB=AWS.M2.CARDDEMO.CNTL`.
- Load jobs follow delete, define, load: an IDCAMS `DELETE ... CLUSTER` followed by `IF MAXCC LE 08 THEN SET MAXCC = 0` so a missing cluster is not an error, a `DEFINE CLUSTER` step (guarded by `COND=(4,LT)` in `app/jcl/TRANBKP.jcl`), then `REPRO` from the `.PS` flat file. Jobs that define an alternate index add `DEFINE ALTERNATEINDEX`, `DEFINE PATH` and `BLDINDEX` steps.
- New sequential outputs are GDG generations allocated with `DISP=(NEW,CATLG,DELETE)` and `(+1)`; the next job reads them back as `(0)`.
- `app/jcl/CARDFILE.jcl`, `app/jcl/CUSTFILE.jcl` and `app/jcl/TRANFILE.jcl` close and reopen their own CICS files with in-job SDSF steps (`CLCIFIL`, `OPCIFIL`) instead of relying on CLOSEFIL/OPENFIL.

## GDG bases

| Job | GDG base | Written by |
|:--|:--|:--|
| `app/jcl/DEFGDGB.jcl` | `AWS.M2.CARDDEMO.TRANSACT.BKUP` | TRANBKP, TRANREPT procedure |
| | `AWS.M2.CARDDEMO.TRANSACT.DALY` | TRANREPT procedure (filtered, sorted by card) |
| | `AWS.M2.CARDDEMO.TRANREPT` | `CBTRN03C` report |
| | `AWS.M2.CARDDEMO.TCATBALF.BKUP` | PRTCATBL (`app/jcl/PRTCATBL.jcl`), before it sorts the balances into `TCATBALF.REPT` |
| | `AWS.M2.CARDDEMO.SYSTRAN` | INTCALC system transactions |
| | `AWS.M2.CARDDEMO.TRANSACT.COMBINED` | COMBTRAN |
| `app/jcl/DEFGDGD.jcl` | `TRANTYPE.BKUP`, `TRANCATG.PS.BKUP`, `DISCGRP.BKUP` | DEFGDGD itself (first generation by IEBGENER), for the DB2 transaction type module |
| `app/jcl/DALYREJS.jcl` | `AWS.M2.CARDDEMO.DALYREJS` | POSTTRAN rejects (LRECL 430) |

Each `DEFINE GENERATIONDATAGROUP` in DEFGDGB is followed by `IF LASTCC=12 THEN SET MAXCC=0`, so rerunning it when the bases already exist ends cleanly.

## How it works

### Initialization sequence

The README's installation steps run these jobs once, in order: DUSRSECJ, CLOSEFIL, ACCTFILE, CARDFILE, CUSTFILE, XREFFILE, CREADB21 (optional DB2 module), TRANFILE, TRANEXTR (optional DB2 module), DISCGRP, TCATBALF, TRANCATG, TRANTYPE, OPENFIL, DEFGDGB, DEFGDGD. TRANFILE seeds the transaction KSDS from `AWS.M2.CARDDEMO.DALYTRAN.PS.INIT` and builds its alternate index. The dataset each load job creates is listed in [VSAM data stores](systems--vsam-data-stores).

### Full batch sequence

The README lists the full batch process in this order:

```mermaid
graph TD
  A["CLOSEFIL (SDSF CEMT CLO)"] --> B["Refresh masters: ACCTFILE, CARDFILE, XREFFILE, CUSTFILE"]
  B --> C["TRANBKP (backup and redefine TRANSACT)"]
  C --> D["Reference data: TRANEXTR*, TRANCATG, TRANTYPE, DISCGRP, TCATBALF"]
  D --> E["DUSRSECJ (USRSEC)"]
  E --> F["POSTTRAN (CBTRN02C)"]
  F --> G["INTCALC (CBACT04C, PARM date)"]
  G --> H["TRANBKP (backup TRANSACT to BKUP(+1))"]
  H --> I["COMBTRAN (SORT BKUP(0) + SYSTRAN(0), REPRO)"]
  I --> J["CREASTMT (CBSTM03A)"]
  J --> K["TRANIDX (AIX on TRANSACT)"]
  K --> L["OPENFIL (SDSF CEMT OPE)"]
  L --> M["WAITSTEP (COBSWAIT)"]
  M --> N["CBPAUP0J*"]
```

Jobs marked `*` belong to optional modules (TRANEXTR to the DB2 transaction type module, CBPAUP0J to the authorization module).

What the main steps do, from the JCL:

- **POSTTRAN** (`app/jcl/POSTTRAN.jcl`) runs `CBTRN02C` with `DALYTRAN` (the sequential daily file), `TRANFILE` (the TRANSACT KSDS), `XREFFILE`, `ACCTFILE` and `TCATBALF`, and writes rejects to `DALYREJS(+1)`.
- **INTCALC** (`app/jcl/INTCALC.jcl`) runs `CBACT04C` with `PARM='2022071800'` against `TCATBALF`, `XREFFILE`, the xref AIX path (`XREFFIL1`), `ACCTFILE` and `DISCGRP`, and writes interest transactions to `SYSTRAN(+1)`.
- **TRANBKP** (`app/jcl/TRANBKP.jcl`) copies TRANSACT to `TRANSACT.BKUP(+1)` with REPROC, deletes the cluster and its AIX, and defines an empty cluster (`KEYS(16 0)`, `RECORDSIZE(350 350)`).
- **COMBTRAN** (`app/jcl/COMBTRAN.jcl`) sorts `TRANSACT.BKUP(0)` concatenated with `SYSTRAN(0)` by transaction id into `TRANSACT.COMBINED(+1)`, then REPROs it into the empty TRANSACT KSDS. This is how INTCALC's interest charges reach the online transaction file.
- **CREASTMT** (`app/jcl/CREASTMT.JCL`) defines a work KSDS `TRXFL` keyed on card number plus transaction id (`KEYS(32 0)`), fills it with a SORT/OUTREC of TRANSACT, deletes the previous statements with IEFBR14, and runs `CBSTM03A` to write `STATEMNT.PS` and `STATEMNT.HTML`.
- **TRANIDX** (`app/jcl/TRANIDX.jcl`) defines `TRANSACT.VSAM.AIX` on the 26-byte processed timestamp at offset 304 (`KEYS(26 304) NONUNIQUEKEY UPGRADE`), its path, and runs `BLDINDEX`.
- **TRANREPT** is not part of the README sequence. It is submitted from CICS by `CORPT00C` through TDQ `JOBS`, or run as `app/jcl/TRANREPT.jcl`. That job codes the same unload, SORT and `CBTRN03C` steps in-line (calling only REPROC) rather than calling `app/proc/TRANREPT.prc`.

### CLOSEFIL and OPENFIL

The batch jobs open the same VSAM clusters that CICS has open, so the cycle starts by closing them and ends by opening them. `app/jcl/CLOSEFIL.jcl` and `app/jcl/OPENFIL.jcl` are single SDSF steps that issue operator commands to the region `CICSAWSA` for `TRANSACT`, `CCXREF`, `ACCTDAT`, `CXACAIX` and `USRSEC`. `CARDDAT`, `CARDAIX` and `CUSTDAT` are not in these two jobs; their load jobs close and open them. The README's batch components table lists CLOSEFIL and OPENFIL under `IEFBR14`, but the JCL runs `PGM=SDSF`. The [CICS VSAM files runbook](operations) covers doing this by hand.

### Schedulers

`app/scheduler/CardDemo.ca7` is a set of CA7 `LJOB,LIST=ALL` listings. Each job lists the jobs it triggers on completion, which gives these chains:

| Schedule id | Chain |
|:--|:--|
| 030 | CLOSEFIL, CBPAUP0J, POSTTRAN, WAITSTEP, OPENFIL |
| 030 / 031 / 032 | CLOSEFIL, TRANTYPE, WAITSTEP, which triggers CLOSEFIL1 (031) and CLOSEFIL2 (032); CLOSEFIL1 triggers TRANCATG and CLOSEFIL2 triggers TCATBALF, each followed by WAITSTEP and CLOSEFIL |
| 030 | CLOSEFIL, READACCT, READCARD, READCUST, READXREF, WAITSTEP, OPENFIL |
| 030 then 031 | CLOSEFIL, CREASTMT, TXT2PDF1, WAITSTEP, OPENFIL, then CLOSEFIL, PRTCATBL, WAITSTEP, OPENFIL |

`CLOSEFIL1` and `CLOSEFIL2` have no JCL members in `app/jcl/`.

`app/scheduler/CardDemo.controlm` is a Control-M XML export with application `CARD-DEMO`. Jobs are chained with `INCOND`/`OUTCOND` conditions:

| Folder | Runs | Jobs |
|:--|:--|:--|
| `DAILY-TransactionBackup` | every day (`DAYS="ALL"`) | CLOSEFIL, TRANBKP, WAITSTEP, OPENFIL |
| `WEEKLY-TransactionTypesDBRefresh` | no `DAYS` set on the folder | MNTTRDB2 |
| `WEEKLY-DisclosureGroupsRefresh` (smart folder) | Saturdays (`DAYS="SA"`), after MNTTRDB2 | CLOSEFIL, DISCGRP, WAITSTEP, OPENFIL |
| `WEEKLY-TransactionTypesDBRefresh` (smart folder) | Saturdays, after MNTTRDB2 | TRANEXTR |
| `MONTHLY-InterestCalculation` | no `DAYS` set | CLOSEFIL, INTCALC, COMBTRAN, WAITSTEP, OPENFIL |

Every job has `TIMETO="23:00"` and `MAXRERUN="5"`. WAITSTEP (`COBSWAIT` calling the `MVSWAIT` assembler routine) pauses for the interval in its SYSIN before the chain reopens the files.

### Legacy driver scripts

`scripts/run_full_batch.sh`, `scripts/run_posting.sh` and `scripts/run_interest_calc.sh` check for an FTP tunnel on port 2121, then use `tnftp` with `quote site filetype=JES` to `put` JCL members, which submits them to JES, with `sleep` between jobs:

- `scripts/run_full_batch.sh`: CLOSEFIL, ACCTFILE, CARDFILE, XREFFILE, CUSTFILE, TRANBKP, DISCGRP, TCATBALF, TRANTYPE, DUSRSECJ, POSTTRAN, INTCALC, TRANBKP, COMBTRAN, TRANIDX, OPENFIL.
- `scripts/run_posting.sh`: CLOSEFIL, ACCTFILE, TCATBALF, TRANBKP, POSTTRAN, TRANIDX, OPENFIL.
- `scripts/run_interest_calc.sh`: CLOSEFIL, INTCALC, TRANBKP, COMBTRAN, TRANIDX, OPENFIL.

The scripts do not wait for job completion or check return codes, and they do not run locally. See [Deployment](deployment).

## Integration points

- **CICS.** CLOSEFIL/OPENFIL and the in-job SDSF steps coordinate with the [online CICS layer](systems--online-cics); `CORPT00C` submits TRANREPT.
- **Data.** Every job reads or writes the clusters in [VSAM data stores](systems--vsam-data-stores).
- **Local emulation.** `tools/carddemo.py` defines READACCT, READCARD, READXREF, READCUST, POSTTRAN, TRANVALD, INTCALC, TRANREPT, CBEXPORT, CBIMPORT and WAITSTEP with the DD names from these JCL members, and runs prerequisite jobs first (TRANREPT and CBEXPORT after POSTTRAN, CBIMPORT after CBEXPORT). See [Local toolchain](systems--local-toolchain).
- **Optional modules.** CREADB21, TRANEXTR, MNTTRDB2 and CBPAUP0J live in the module directories; see [Optional modules](optional-modules).

## Entry points for modification

- **Changing a job's DD names** affects the local emulation too: update the matching `Job(...)` definition in `tools/carddemo.py` and run the integration tests.
- **Adding or renaming a job** requires `python3 scripts/gen_inventory.py` so `docs/inventory.md` stays current.
- **Changing the interest date** means editing `PARM='2022071800'` in `app/jcl/INTCALC.jcl`; the local job uses the same value.
- **Changing the report window** means editing `PARM-START-DATE`/`PARM-END-DATE` in `app/proc/TRANREPT.prc`.

## Key source files

| File | Purpose |
|:--|:--|
| `app/jcl/POSTTRAN.jcl` | Daily transaction posting (`CBTRN02C`). |
| `app/jcl/INTCALC.jcl` | Interest calculation (`CBACT04C`, PARM date). |
| `app/jcl/TRANBKP.jcl` | Back up TRANSACT to a GDG and redefine it empty. |
| `app/jcl/COMBTRAN.jcl` | Merge backup and system transactions back into TRANSACT. |
| `app/jcl/TRANIDX.jcl` | Rebuild the TRANSACT alternate index. |
| `app/jcl/CREASTMT.JCL` | Build the TRXFL work file and produce statements. |
| `app/jcl/TRANREPT.jcl`, `app/proc/TRANREPT.prc` | Transaction detail report. |
| `app/jcl/CLOSEFIL.jcl`, `app/jcl/OPENFIL.jcl` | Close and open CICS files through SDSF. |
| `app/jcl/DEFGDGB.jcl`, `app/jcl/DEFGDGD.jcl`, `app/jcl/DALYREJS.jcl` | GDG base definitions. |
| `app/proc/REPROC.prc`, `app/ctl/REPROCT.ctl` | Reusable IDCAMS REPRO procedure and control card. |
| `app/scheduler/CardDemo.ca7`, `app/scheduler/CardDemo.controlm` | CA7 and Control-M schedules. |
| `scripts/run_full_batch.sh` | Legacy FTP submission of the full cycle. |
