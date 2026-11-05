# VSAM data stores

Active contributors: Sanjay Rao, Arunkumar Selvam, Abhijit Kshirsagar, vikas020487, ian, factory-senura-jayatunge

CardDemo keeps its data in VSAM key-sequenced clusters (KSDS), three alternate indexes (AIX), sequential flat files and generation data groups (GDG), all under the high-level qualifier `AWS.M2.CARDDEMO`. This page lists every dataset with its organization, key, record length, copybook, CICS FILE name and the job that creates it, then explains the two copies of sample data in `app/data/`.

## Purpose

Use this page to find where a record lives and which job or program touches it. Field layouts are in [Records](records). How the batch jobs sequence the loads and backups is in [Batch cycle](systems--batch-cycle).

## Directory layout

```
app/
  data/
    ASCII/        9 text files, one record per line, for local runs
    EBCDIC/       13 binary AWS.M2.CARDDEMO.*.PS files for upload to z/OS
  catlg/
    LISTCAT.txt   IDCAMS LISTCAT LEVEL(AWS.M2.CARDDEMO) output
  jcl/            load jobs with IDCAMS DEFINE CLUSTER / AIX / PATH
tools/
  batch-programs.toml   [dataset.*] entries for the local toolchain
```

## Key abstractions

| Name | Where | Description |
|:--|:--|:--|
| KSDS | `DEFINE CLUSTER ... INDEXED` in the load jobs | Keyed VSAM file. `KEYS(length offset)` uses a 0-based offset. |
| AIX and PATH | `DEFINE ALTERNATEINDEX`, `DEFINE PATH`, `BLDINDEX` | Secondary key over a KSDS. CICS and batch open the `.AIX.PATH` name to read by the alternate key. |
| Flat file (PS) | `AWS.M2.CARDDEMO.*.PS` | Fixed-block sequential file. Load jobs REPRO these into the KSDS. |
| GDG | `DEFINE GENERATIONDATAGROUP` | Rolling generations (`LIMIT(5) SCRATCH`) for backups, extracts, reports and rejects. |
| `[dataset.NAME]` | `tools/batch-programs.toml` | Local equivalent: `source` file, `lrecl`, `organization` (`indexed` or `sequential`), `key` and optional `alternate` keys. |

## Datasets

### Masters and reference data

Keys are given as length at 0-based offset, as in IDCAMS `KEYS(length offset)`. Sample file is the name in `app/data/ASCII/`.

| Dataset (`AWS.M2.CARDDEMO.` prefix) | Organization | Key | LRECL | Copybook | CICS FILE | Created by | Sample file |
|:--|:--|:--|--:|:--|:--|:--|:--|
| `ACCTDATA.VSAM.KSDS` | KSDS | 11 at 0 (account id) | 300 | `CVACT01Y` | `ACCTDAT` | `app/jcl/ACCTFILE.jcl` | `acctdata.txt` |
| `CARDDATA.VSAM.KSDS` | KSDS | 16 at 0 (card number) | 150 | `CVACT02Y` | `CARDDAT` | `app/jcl/CARDFILE.jcl` | `carddata.txt` |
| `CARDDATA.VSAM.AIX` (+ `.PATH`) | AIX, non-unique | 11 at 16 (account id) | 150 | `CVACT02Y` | `CARDAIX` | `app/jcl/CARDFILE.jcl` | |
| `CUSTDATA.VSAM.KSDS` | KSDS | 9 at 0 (customer id) | 500 | `CVCUS01Y` | `CUSTDAT` | `app/jcl/CUSTFILE.jcl` | `custdata.txt` |
| `CARDXREF.VSAM.KSDS` | KSDS | 16 at 0 (card number) | 50 | `CVACT03Y` | `CCXREF` | `app/jcl/XREFFILE.jcl` | `cardxref.txt` |
| `CARDXREF.VSAM.AIX` (+ `.PATH`) | AIX, non-unique | 11 at 25 (account id) | 50 | `CVACT03Y` | `CXACAIX` | `app/jcl/XREFFILE.jcl` | |
| `TRANSACT.VSAM.KSDS` | KSDS | 16 at 0 (transaction id) | 350 | `CVTRA05Y` | `TRANSACT` | `app/jcl/TRANFILE.jcl`, redefined by `app/jcl/TRANBKP.jcl`, reloaded by `app/jcl/COMBTRAN.jcl` | none (TRANFILE loads `DALYTRAN.PS.INIT`) |
| `TRANSACT.VSAM.AIX` (+ `.PATH`) | AIX, non-unique | 26 at 304 (processed timestamp) | 350 | `CVTRA05Y` | none | `app/jcl/TRANFILE.jcl`, `app/jcl/TRANIDX.jcl` | |
| `TCATBALF.VSAM.KSDS` | KSDS | 17 at 0 (account, type, category) | 50 | `CVTRA01Y` | none | `app/jcl/TCATBALF.jcl` | `tcatbal.txt` |
| `DISCGRP.VSAM.KSDS` | KSDS | 16 at 0 (group, type, category) | 50 | `CVTRA02Y` | none | `app/jcl/DISCGRP.jcl` | `discgrp.txt` |
| `TRANCATG.VSAM.KSDS` | KSDS | 6 at 0 (type, category) | 60 | `CVTRA04Y` | none | `app/jcl/TRANCATG.jcl` | `trancatg.txt` |
| `TRANTYPE.VSAM.KSDS` | KSDS | 2 at 0 (type code) | 60 | `CVTRA03Y` | none | `app/jcl/TRANTYPE.jcl` | `trantype.txt` |
| `USRSEC.VSAM.KSDS` | KSDS | 8 at 0 (user id) | 80 | `CSUSR01Y` | `USRSEC` | `app/jcl/DUSRSECJ.jcl` | none (in-stream in the JCL) |

The keys, lengths and AIX definitions come from the `DEFINE CLUSTER` and `DEFINE ALTERNATEINDEX` statements in the jobs listed; the CICS names from `app/csd/CARDDEMO.CSD`; the copybooks from the README dataset table. The README gives the record lengths of the `.PS` source files with the same values.

### Sequential, work and export files

| Dataset (`AWS.M2.CARDDEMO.` prefix) | Organization | Key / LRECL | Copybook | Role |
|:--|:--|:--|:--|:--|
| `DALYTRAN.PS` | Sequential FB | 350 | `CVTRA06Y` | Daily transactions read by POSTTRAN (`DALYTRAN` DD). Uploaded, not built by a job. Sample `dailytran.txt` (300 records). |
| `DALYTRAN.PS.INIT` | Sequential FB | 350 | `CVTRA06Y` | One-record seed that TRANFILE loads into the TRANSACT KSDS. |
| `DALYREJS` | GDG (`app/jcl/DALYREJS.jcl`) | 430 | | POSTTRAN rejects: the 350-byte transaction plus an 80-byte reason trailer. See [Transaction posting](features--transaction-posting). |
| `SYSTRAN` | GDG | 350 | `CVTRA05Y` | Interest and fee transactions written by INTCALC, merged by COMBTRAN. |
| `TRANSACT.BKUP`, `TRANSACT.COMBINED`, `TRANSACT.DALY` | GDG | 350 | `CVTRA05Y` | Backup, merged copy and date-filtered copy of TRANSACT. |
| `TRANREPT` | GDG | 133 | | Report from `CBTRN03C`. |
| `TRXFL.VSAM.KSDS` | KSDS, work file | 32 at 0 (card number + transaction id), 350 | | Built by `app/jcl/CREASTMT.JCL` for `CBSTM03A`/`CBSTM03B`. |
| `STATEMNT.PS`, `STATEMNT.HTML` | Sequential | 80 / 100 | | Statements written by CREASTMT. |
| `EXPORT.DATA` | KSDS | `KEYS(4 28)`, 500 | `CVEXPORT` | Multi-record export file built by `app/jcl/CBEXPORT.jcl` and read by `app/jcl/CBIMPORT.jcl`. See [Data export and import](features--data-export-import). |
| `USRSEC.PS` | Sequential FB | 80 | `CSUSR01Y` | Written by DUSRSECJ from in-stream records, then REPROed into the KSDS. |
| `USRSEC.VSAM.ESDS`, `USRSEC.VSAM.RRDS` | ESDS, RRDS | 80 | | Demonstration files from `app/jcl/ESDSRRDS.jcl` (`NONINDEXED` and `NUMBERED`). |

GDG bases and the jobs that define them are listed in [Batch cycle](systems--batch-cycle#gdg-bases).

### Catalog listing

`app/catlg/LISTCAT.txt` is the output of `LISTCAT LEVEL(AWS.M2.CARDDEMO)` from a real system (the catalog name is masked as `CATALOG.XXXXXXXX.YYYY`). Its summary counts 10 clusters, 3 AIXs, 3 paths and 160 non-VSAM entries. The clusters are ACCTDATA, CARDDATA, CARDXREF, CUSTDATA, DISCGRP, TCATBALF, TRANCATG, TRANSACT, TRANTYPE and USRSEC; the AIXs are on CARDDATA, CARDXREF and TRANSACT. Use it to check allocation attributes that the JCL does not show.

## How it works

```mermaid
graph LR
  PS["*.PS flat files"] -->|"IDCAMS REPRO in load jobs"| KSDS["VSAM KSDS clusters"]
  KSDS -->|"BLDINDEX"| AIX["AIX + PATH"]
  KSDS -->|"CICS FILE names"| CICS["Online programs"]
  AIX -->|"CARDAIX, CXACAIX"| CICS
  KSDS --> BATCH["Batch programs"]
  BATCH -->|"(+1) generations"| GDG["GDG backups, rejects, reports"]
  GDG -->|"COMBTRAN REPRO"| KSDS
```

1. Text or binary sample data is uploaded as `AWS.M2.CARDDEMO.*.PS`.
2. Each load job deletes the cluster, defines it, and REPROs the flat file in. Jobs for files with an alternate index then define the AIX and path and run `BLDINDEX`.
3. CICS opens the clusters through the FILE definitions; batch opens them through DD names. The batch cycle closes the CICS files first (see [Batch cycle](systems--batch-cycle#closefil-and-openfil)).
4. Batch outputs go to new GDG generations; COMBTRAN reloads the merged transactions into the TRANSACT KSDS.

### ASCII and EBCDIC sample data

`app/data/EBCDIC/` holds EBCDIC files for binary upload to the mainframe (the README lists the target dataset names and formats): `AWS.M2.CARDDEMO.ACCTDATA.PS`, `CARDDATA.PS`, `CUSTDATA.PS`, `CARDXREF.PS`, `DALYTRAN.PS`, `DALYTRAN.PS.INIT`, `DISCGRP.PS`, `TCATBALF.PS`, `TRANCATG.PS`, `TRANTYPE.PS`, `USRSEC.PS` and `EXPORT.DATA.PS`. They are fixed-length records with no line terminators; for example `ACCTDATA.PS` is 15000 bytes, 50 records of 300. `AWS.M2.CARDDEMO.ACCDATA.PS` is a byte-for-byte copy of `ACCTDATA.PS` under a misspelled name.

`app/data/ASCII/` holds the same master and reference data as text, one record per line, for local runs. It has no USRSEC or export file. The numeric fields are zoned decimal and keep the mainframe overpunch sign in the last digit: the first account record ends its balance fields with `{`, which is a positive zero in EBCDIC zoned decimal. That is why the local build compiles with `-fsign=EBCDIC` (from `cobc_flags` in `tools/batch-programs.toml`); without it GnuCOBOL would read those signs with ASCII rules.

The text files are not uniform. `cardxref.txt` lines are 36 characters against a 50-byte LRECL, and `trancatg.txt`, `trantype.txt` and `tcatbal.txt` end most lines with CRLF. `tools/carddemo.py` drops a trailing carriage return and pads each line to the dataset's `lrecl` before it loads a KSDS through a generated `repro-<dataset>` program built from `tools/templates/repro.cbl.in`. See [Local toolchain](systems--local-toolchain).

### Local dataset definitions

`tools/batch-programs.toml` defines `ACCTDATA`, `CARDDATA`, `CUSTDATA`, `CARDXREF` (with `alternate = [{ offset = 25, length = 11, duplicates = true }]` for the AIX), `TCATBALF`, `DISCGRP`, `TRANTYPE`, `TRANCATG` and `DALYTRAN` from sample files, and `TRANSACT`, `TRXFL` and `EXPORT` as datasets that jobs create. The values match the JCL, with one exception: `EXPORT` uses `key = { offset = 27, length = 4 }`, which is where `EXPORT-SEQUENCE-NUM` starts in `app/cpy/CVEXPORT.cpy` (after the 1-byte record type and 26-byte timestamp), while `app/jcl/CBEXPORT.jcl` defines `KEYS(4 28)`.

## Integration points

- **Online.** The CICS FILE names and the programs that use them are in [Online CICS layer](systems--online-cics#transactions-programs-and-mapsets).
- **Batch.** DD names for each dataset per job are in the JCL and in `make jobs`; see [Batch cycle](systems--batch-cycle).
- **Optional modules.** The DB2 transaction type module extracts `TRANTYPE` and `TRANCATG` from DB2 with TRANEXTR; the authorization module adds IMS databases. See [Optional modules](optional-modules).
- **Security.** The data is synthetic but shaped like card numbers, SSNs and other PII; see [Security](security).

## Entry points for modification

- **Changing a record length or key** means changing the `DEFINE CLUSTER` in the load job, the copybook in `app/cpy/`, the `[dataset.*]` entry in `tools/batch-programs.toml`, the sample files in both `app/data/ASCII/` and `app/data/EBCDIC/`, and `tests/oracle.py` if the tests compute values from that layout. Check the copybook's "Used by programs" row in `docs/inventory.md` first.
- **Adding a CICS file** needs a `DEFINE FILE` in `app/csd/CARDDEMO.CSD` and, if batch rewrites it, entries in `app/jcl/CLOSEFIL.jcl` and `app/jcl/OPENFIL.jcl`.
- **Adding sample records** to the ASCII files changes the expected results that `tests/oracle.py` computes; run `make test` afterwards.

## Key source files

| File | Purpose |
|:--|:--|
| `app/jcl/ACCTFILE.jcl`, `app/jcl/CARDFILE.jcl`, `app/jcl/CUSTFILE.jcl`, `app/jcl/XREFFILE.jcl` | Define and load the account, card (with AIX), customer and cross-reference (with AIX) clusters. |
| `app/jcl/TRANFILE.jcl`, `app/jcl/TRANIDX.jcl` | Define and seed TRANSACT and its timestamp AIX. |
| `app/jcl/TCATBALF.jcl`, `app/jcl/DISCGRP.jcl`, `app/jcl/TRANCATG.jcl`, `app/jcl/TRANTYPE.jcl` | Reference data and category balance clusters. |
| `app/jcl/DUSRSECJ.jcl` | USRSEC flat file and KSDS from in-stream seed users. |
| `app/jcl/ESDSRRDS.jcl` | ESDS and RRDS examples. |
| `app/csd/CARDDEMO.CSD` | CICS FILE definitions. |
| `app/catlg/LISTCAT.txt` | Catalog listing of the deployed datasets. |
| `app/data/ASCII/`, `app/data/EBCDIC/` | Sample data for local runs and for mainframe upload. |
| `tools/batch-programs.toml` | Local dataset definitions. |
