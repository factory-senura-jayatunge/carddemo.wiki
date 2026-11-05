# Lore

CardDemo has lived through four bursts of activity separated by long quiet spells: the 2022 launch and its community fixes, a handful of runtime samples in 2022 to 2024, a large feature drop in 2025, and the local toolchain in November 2026. This page walks through those eras from `git log`, oldest first. Figures for each era are on [by the numbers](by-the-numbers); the reasons behind the design are in [design decisions](background--design-decisions).

```mermaid
graph LR
    A["Jul 2022: code stamped v1.0"] --> B["Aug 2022: initial commit"]
    B --> C["Sep 2022: Release 1.0"]
    C --> D["Sep-Oct 2022: community fixes"]
    D --> E["Nov-Dec 2022: AWS M2 runtime"]
    E --> F["Jan 2023: statements via COBOL CALL"]
    F --> G["Sep 2024: UniKix runtime"]
    G --> H["Aug 2025: optional modules, v2.0"]
    H --> I["Sep-Oct 2025: CA7, Control-M, export/import"]
    I --> J["Nov 2026: agent-readiness tooling"]
```

## Prehistory (July 2022)

The code is older than the repository. Most core programs and copybooks end with a version stamp such as `Ver: CardDemo_v1.0-15-g27d6c6f-68 Date: 2022-07-19 23:12:32 CDT` (for example the last lines of `app/cbl/COACTUPC.cbl` and `app/cbl/COADM01C.cbl`). The format is `git describe` output from another repository: none of the stamped hashes (27d6c6f, d8e5ebf, bdcb6ea, b6e9c27) exist in this history, and this repository has no tags. `scripts/git-addSrcVersionInfo.sh`, added in August 2025, is the script that writes these stamps, with `app_version=v2.0`. 72 stamps carry the date 2022-07-19, a month before the first public commit.

## Launch (August to September 2022)

- **August 2022.** The initial commit (6c04f7b, 2022-08-22) came from the Amazon GitHub automation account and held only `LICENSE`, `NOTICE`, `README.md`, `CONTRIBUTING.md` and `CODE_OF_CONDUCT.md`.
- **September 2022.** "Release 1.0" (8c797e2, 2022-09-01) added the application in one commit: 143 files and 34,159 lines across `app/bms/`, `app/cbl/`, `app/cpy/`, `app/cpy-bms/`, `app/jcl/` and the ASCII and EBCDIC sample data. A second commit with the same message (1e816d0) added the screen and flow images in `diagrams/` and `diagrams/CARDDEMO-DataModel.drawio`.

## Community fixes (September to October 2022)

The busiest two months in the project's history (19 commits, six of them pull request merges). Outside contributors and the maintainers fixed small things found by the first users:

- **September 2022.** Typo fixes in the README (pull request #1), a typo in `app/jcl/DUSRSECJ.jcl` (issue #2) and a corrected JCL inventory in the README.
- **October 2022.** `app/catlg/LISTCAT.txt` (a catalog listing of the data sets), a fix to `app/cbl/COACTUPC.cbl`, the first mainframe compile samples (`samples/jcl/BMSCMP.jcl`, `samples/jcl/CICCMP.jcl`, and the procedures `samples/proc/BUILDBAT.prc`, `samples/proc/BUILDBMS.prc`, `samples/proc/BUILDONL.prc`, with `BATCMP.jcl` moved into `samples/jcl/`), a stray space removed from `CVTRA06Y`, a compile fix in `app/cbl/CBTRN01C.cbl`, and a renamed EBCDIC account data set `app/data/EBCDIC/AWS.M2.CARDDEMO.ACCTDATA.PS` (pull request #12).

## Runtime samples (November 2022 to December 2024)

- **November to December 2022.** `samples/m2/mf/CardDemo_runtime.zip` (2022-11-27, updated 2022-12-02), the application packaged for the AWS Mainframe Modernization (M2) Micro Focus runtime.
- **January 2023.** "COBOL to COBOL Call" (pull request #16, 2b89f39, 2023-01-09) added the statement job: `app/cbl/CBSTM03A.CBL`, its called subprogram `app/cbl/CBSTM03B.CBL`, the layout `app/cpy/COSTM01.CPY` and `app/jcl/CREASTMT.JCL`. It is the only feature contributed by a community pull request. See [statements](features--statements).
- **February 2023.** README update listing the copybook names. Then 19 months of silence.
- **September 2024.** `samples/m2/unikix/UniKix_CardDemo_runtime_v1.zip` (2024-09-17), a runtime for the UniKix rehosting platform, with its compile scripts changed on 2024-09-25.
- **December 2024.** A smaller replacement of `samples/m2/mf/CardDemo_runtime.zip`.

## Version 2.0 (August to October 2025)

- **August 2025.** "Add optional modules and enhanced functionality" (fb78417, 2025-08-03) is the largest change to the application since launch: 190 files, 155 of them new. It added the three [optional modules](optional-modules) under `app/app-authorization-ims-db2-mq/`, `app/app-transaction-type-db2/` and `app/app-vsam-mq/`; the assembler routines `app/asm/COBDATFT.asm` and `app/asm/MVSWAIT.asm` with their macros in `app/maclib/`; the wait program `app/cbl/COBSWAIT.cbl`; new JCL (`app/jcl/DEFGDGD.jcl`, `app/jcl/ESDSRRDS.jcl`, `app/jcl/FTPJCL.JCL`, `app/jcl/INTRDRJ1.JCL`, `app/jcl/INTRDRJ2.JCL`, `app/jcl/TXT2PDF1.JCL`, `app/jcl/WAITSTEP.jcl`); the first CA7 schedule `app/scheduler/CardDemo.ca7`; more compile samples (`samples/jcl/CICDBCMP.jcl`, `samples/jcl/IMSMQCMP.jcl`, `samples/jcl/RACFCMDS.jcl` and others); and the mainframe helper scripts in `scripts/` with the 45 empty files in `scripts/markers/`. Version stamps from this period say `CardDemo_v2.0`.
- **September 2025.** The CA7 schedule was rewritten (cf9d9d3, 532 lines added, 421 removed).
- **October 2025.** `app/scheduler/CardDemo.controlm` added a Control-M version of the schedule (2025-10-10), and the data export and import feature arrived on 2025-10-16 (59cc6c2): `app/cbl/CBEXPORT.cbl`, `app/cbl/CBIMPORT.cbl`, `app/cpy/CVEXPORT.cpy`, their JCL and a 250,000-byte EBCDIC export file. This is the last commit on `main`. See [data export and import](features--data-export-import).

## Agent-readiness tooling (November 2026)

After 13 months without commits, b5e0139 (2026-11-05) added a workstation toolchain on the `agent-readiness-tooling` branch: 103 files, 13,411 lines added, 88 new files. It was built in 61 commits on `readiness/*` branches the same day and squashed into one. It brought:

- A GnuCOBOL 3.2 build and job runner (`tools/carddemo.py`, `tools/batch-programs.toml`, shims in `tools/shims/`, the `tools/drivers/PARMRUN.cbl` driver, a `Makefile` and a dev container). See [local toolchain](systems--local-toolchain).
- A test suite with an independent oracle and paragraph coverage (`tests/`).
- A COBOL and JCL linter with a shrink-only baseline (`scripts/cobol_lint.py`, `cobol-lint-baseline.json`).
- The generated `docs/inventory.md`, runbooks, security docs, `AGENTS.md` and its checker, CI and release workflows, and project skills.
- Fixes to ten batch programs found by the new tests, for example `app/cbl/CBTRN03C.cbl` now totals the last account once, and `app/cbl/CBTRN01C.cbl` stops after the last daily record. `app/jcl/FTPJCL.JCL` now reads its FTP login from a NETRC data set.

## Longest-standing features

Everything in Release 1.0 is still here: the 17 online programs from sign-on (`app/cbl/COSGN00C.cbl`) to user administration, the batch jobs POSTTRAN, INTCALC, TRANREPT and the READ* jobs, and the VSAM record layouts in `app/cpy/CV*.cpy`. No file has ever been deleted on `main`: `git log --diff-filter=D` finds nothing, and the only rename is `BATCMP.jcl` moving into `samples/jcl/` in October 2022. Most core copybooks still carry their July 2022 stamp, so they have not been re-stamped since.

## Major rewrites

There are none in the sense of a redesigned program. The biggest diffs are line-ending changes: `app/cbl/COACTUPC.cbl` was converted from LF to CRLF in October 2022 (a71da67, with a five-line fix hidden inside 8,480 changed lines) and back to LF in August 2025 (fb78417). The August 2025 commit shows 6,944 deleted lines for the same reason. 14 tracked files still use CRLF, all from that commit or later, including `app/asm/COBDATFT.asm`, `app/jcl/WAITSTEP.jcl` and both schedules.

## Deprecated and unused

- `scripts/remote_compile.sh`, `scripts/remote_refresh.sh`, `scripts/remote_submit.sh`, `scripts/run_full_batch.sh`, `scripts/run_interest_calc.sh`, `scripts/run_posting.sh` and `scripts/upld_module.sh` drive a real mainframe over an FTP tunnel on port 2121 (`scripts/remote_compile.sh` checks for it and names the hosting provider). They do not run locally. `scripts/local_compile.sh`, `scripts/pad.awk`, `scripts/git-addSrcVersionInfo.sh` and the empty files in `scripts/markers/` are kept but unused by the new build.
- `app/cpy/UNUSED1Y.cpy` is copied by no program, as `docs/inventory.md` reports.
- CSD program `COCRDSEC` in `app/csd/CARDDEMO.CSD` has no source in the repository.
- `app/cbl/CBTRN01C.cbl` has no JCL; the local toolchain runs it as job TRANVALD.

The [cleanup opportunities](cleanup-opportunities) page discusses what to do with these.

## Growth trajectory

The application grew in two steps: about 34,000 lines at Release 1.0 in September 2022, then roughly 24,000 lines added (with about 7,000 of line-ending churn removed) in August 2025, plus 1,300 lines of export and import in October 2025. Between those steps it barely changed. The November 2026 tooling added 13,400 lines of build, test, lint and documentation without changing what the application does, apart from the batch fixes. The [maintainers](maintainers) page lists who owns each area.
