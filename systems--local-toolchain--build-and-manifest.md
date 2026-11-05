# Build and manifest

`tools/batch-programs.toml` lists everything the local toolchain compiles and every dataset it can create, and `tools/carddemo.py build` turns it into executables, loadable modules and generated KSDS utilities under `build/release` or `build/trace`. This page covers the manifest sections, the compiler flags and the incremental build.

Active contributors: factory-senura-jayatunge

Part of [Local toolchain](systems--local-toolchain).

## Manifest sections

| Section | Fields | Meaning |
|:--|:--|:--|
| `[toolchain]` | `cobc_version = "3.2"`, `python_min = "3.11"`, `copybook_dirs = ["app/cpy"]`, `cobc_flags` | Versions `check-toolchain` enforces, `-I` directories, base compiler flags. |
| `[[program]]` | `name`, `source`, `type`, `description`, optional `not_runnable` | A CardDemo program built locally. 14 entries. |
| `[[shim]]` | `name`, `source`, `replaces` | A local stand-in for an LE service or assembler routine. See [Shims and drivers](systems--local-toolchain--shims-and-drivers). |
| `[[driver]]` | `name`, `source`, `purpose` | PARMRUN, which passes a JCL PARM to a module. |
| `[[exclude]]` | `reason`, `sources` | Sources that cannot build under GnuCOBOL, grouped by reason. |
| `[dataset.NAME]` | `source`, `lrecl`, `organization`, `key`, `alternate` | Dataset shapes for loading sample data and generating KSDS utilities. |

### Programs

`type = "executable"` compiles with `cobc -x` into `bin/`. `type = "module"` compiles with `cobc -m` into `lib/`, loaded at run time by a dynamic `CALL` through `COB_LIBRARY_PATH`.

| Program | Type | Note |
|:--|:--|:--|
| CBACT01C, CBACT02C, CBACT03C, CBCUS01C | executable | READACCT, READCARD, READXREF, READCUST |
| CBACT04C | module | Interest calculator. `PROCEDURE DIVISION USING EXTERNAL-PARMS` (`app/cbl/CBACT04C.cbl:180`) takes a JCL PARM, so it runs through PARMRUN. |
| CBEXPORT, CBIMPORT | executable | Export and import of the migration file |
| CBSTM03A | executable | `not_runnable`: it reads z/OS control blocks (PSA/TCB/TIOT) starting at address 0 |
| CBSTM03B | module | File-access subroutine called by CBSTM03A; tested directly |
| CBTRN01C, CBTRN02C, CBTRN03C | executable | TRANVALD, POSTTRAN, TRANREPT |
| COBSWAIT | executable | Wait step, delay from SYSIN |
| CSUTLDTC | module | Date validation subroutine that calls CEEDAYS |

`run` refuses a `not_runnable` program with `CBSTM03A builds but cannot run locally: ...` (`find_job`, `tools/carddemo.py:694-705`). The features behind these programs are in [Transaction posting](features--transaction-posting), [Interest calculation](features--interest-calculation) and [Statements](features--statements).

### Excludes

Four `[[exclude]]` groups cover the 30 sources that need a subsystem: the 17 online CICS programs in `app/cbl/`, the 8 programs of `app/app-authorization-ims-db2-mq/cbl/`, the 3 of `app/app-transaction-type-db2/cbl/` and the 2 of `app/app-vsam-mq/cbl/`. Each reason names the missing translator, precompiler or runtime (CICS, Db2, IMS, MQ).

### Datasets

Offsets are 0-based, matching IDCAMS `KEYS(length offset)`. `source` names a file in `CARDDEMO_DATA_DIR`.

| Dataset | Source | LRECL | Organization | Key (offset, length) |
|:--|:--|--:|:--|:--|
| ACCTDATA | `acctdata.txt` | 300 | indexed | 0, 11 |
| CARDDATA | `carddata.txt` | 150 | indexed | 0, 16 |
| CUSTDATA | `custdata.txt` | 500 | indexed | 0, 9 |
| CARDXREF | `cardxref.txt` | 50 | indexed | 0, 16; alternate 25, 11 with duplicates |
| TCATBALF | `tcatbal.txt` | 50 | indexed | 0, 17 |
| DISCGRP | `discgrp.txt` | 50 | indexed | 0, 16 |
| TRANTYPE | `trantype.txt` | 60 | indexed | 0, 2 |
| TRANCATG | `trancatg.txt` | 60 | indexed | 0, 6 |
| DALYTRAN | `dailytran.txt` | 350 | sequential | none |
| TRANSACT | none (created by POSTTRAN) | 350 | indexed | 0, 16 |
| TRXFL | none | 350 | indexed | 0, 32 |
| EXPORT | none (created by CBEXPORT) | 500 | indexed | 27, 4 |

The CARDXREF alternate key mirrors the mainframe AIX `AWS.M2.CARDDEMO.CARDXREF.VSAM.AIX` (`KEYS(11,25) NONUNIQUEKEY`). TRXFL is CREASTMT's sorted copy of TRANSACT, read by CBSTM03B as `TRNXFILE`; no runnable job uses it. The VSAM files themselves are described in [VSAM data stores](systems--vsam-data-stores).

## Compiler flags

`cobc_flags = ["-std=ibm", "-fsign=EBCDIC", "-ftab-width=4"]`, with the reasons recorded in the manifest:

- `-std=ibm`: IBM Enterprise COBOL dialect (binary truncation, reserved words).
- `-fsign=EBCDIC`: the ASCII sample data keeps mainframe zoned-decimal overpunch signs (`{` = +0, `}` = -0, `A`..`I` positive, `J`..`R` negative). GnuCOBOL's ASCII default (`p`..`y`) would misread every signed amount.
- `-ftab-width=4`: `app/cpy/CUSTREC.cpy` contains tab characters (17 lines). At the default width of 8 its PICTURE clauses run past column 72.

`build_units` (`tools/carddemo.py:225-250`) adds `-I app/cpy` to every unit. The `trace` variant adds `-ftrace` to the CardDemo programs only, not to shims, PARMRUN or the KSDS utilities. See [Pitfalls](background--pitfalls) for more on overpunch and tabs.

## Build output

```text
build/<variant>/          variant = release | trace
  bin/        executables: the programs and PARMRUN
  lib/        modules (.so or COB_MODULE_EXT): shims, CBACT04C, CBSTM03B, CSUTLDTC
  gen/        generated repro-<dataset>.cbl sources
  tools/      compiled repro-<dataset> utilities
  build-flags.json   flags per unit from the last successful build
  build-times.json   wall time and per-unit compile seconds
```

## Generated KSDS utilities

There is no IDCAMS locally, so for each indexed dataset `generate_repro` (`tools/carddemo.py:196-222`) fills `tools/templates/repro.cbl.in` with the dataset's LRECL, a record layout that places `KS-KEY` and each `KS-ALTn` at their offsets with `FILLER` between them, and one `ALTERNATE RECORD KEY` clause per alternate (`WITH DUPLICATES` when set). Overlapping key segments raise an error. The result is `gen/repro-<dataset>.cbl`, compiled to `tools/repro-<dataset>`.

Each utility takes `LOAD` or `UNLOAD` on the command line. `LOAD` copies the record-sequential `LSFILE` into the indexed `KSFILE`; `UNLOAD` reads `KSFILE` in key order back to `LSFILE`. Any file status other than `00` prints the operation and status to stderr and ends with return code 12. `LSFILE` is record sequential rather than line sequential because records may hold binary data. A duplicate primary key fails the load (`test_ksds_load_rejects_duplicate_keys`).

## Incremental build

`build` (`tools/carddemo.py:273-318`):

1. Runs `check_toolchain` and reads `COB_MODULE_EXT` from `cobc --info`.
2. Regenerates each `gen/repro-*.cbl`, writing it only when the text changed.
3. Rebuilds every unit when `build-flags.json` is missing or differs from the current flags (for example after switching flags in the manifest).
4. Otherwise rebuilds a unit when its output is missing or older than its own source or the newest shared input: the manifest, `tools/carddemo.py`, the template or any file in a copybook directory.
5. Compiles the pending units in a thread pool (`-j`, default one per CPU) and writes `build-times.json`. On failure it prints each failing unit's compiler output and exits 2 without updating `build-flags.json`.

On macOS, the clang warning `ld: warning: -undefined suppress is deprecated` printed for every `cobc -m` link is filtered out.

## Enforcement

`tests/unit/test_manifest.py` checks that every COBOL source under `app/` is built or excluded but not both, that listed sources exist, that excluded sources really contain CICS, Db2, IMS or MQ code and built ones do not, that each job's DDs match the program's `SELECT` clauses and the JCL, that sample records fit the dataset LRECLs, that copybook record lengths match those LRECLs, and that the installed cobc matches the pinned version. `make list` exits 1 on any unclassified source.

## Key source files

| File | Purpose |
|:--|:--|
| `tools/batch-programs.toml` | The manifest. |
| `tools/carddemo.py` | `check_toolchain`, `build_units`, `generate_repro`, `build`, `classify_sources`. |
| `tools/templates/repro.cbl.in` | KSDS load/unload template. |
| `tests/unit/test_manifest.py` | Manifest consistency tests. |
| `tests/unit/test_carddemo_tool.py` | Tests of key placement, overlapping keys and KSDS round trips. |
