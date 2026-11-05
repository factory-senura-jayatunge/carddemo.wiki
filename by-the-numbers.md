# By the numbers

Data collected on 2026-11-05 from branch agent-readiness-tooling (commit b5e0139).

CardDemo is about 30,000 lines of application COBOL plus copybooks, maps and JCL, with about 13,400 lines of local build, test, lint and documentation tooling added in one commit on top. The figures below come from `git ls-files`, `git log` and `wc -l` against the repository, from the generated `docs/inventory.md`, and from `cobol-lint-baseline.json`. For what the pieces do, see the [architecture](overview--architecture) page.

## Size

The branch tracks 417 files. Line counts by language (all tracked files with that extension, upper and lower case combined):

```mermaid
xychart-beta horizontal
    title "Lines by language"
    x-axis ["COBOL programs", "Copybooks", "Python", "BMS maps", "JCL", "Markdown", "CSD", "Schedules", "Procs", "Shell", "Control cards", "IMS DBD and PSB", "DCLGEN", "Assembler and macros", "DDL"]
    y-axis "Lines" 0 --> 32000
    bar [30623, 10650, 7105, 5756, 3402, 3046, 683, 662, 588, 425, 252, 223, 192, 156, 52]
```

| Language | Extensions | Files | Lines |
| :-- | :-- | --: | --: |
| COBOL programs | `.cbl`, `.CBL` | 53 | 30,623 |
| Copybooks | `.cpy`, `.CPY` | 62 | 10,650 |
| Python | `.py` | 37 | 7,105 |
| BMS mapsets | `.bms` | 21 | 5,756 |
| JCL | `.jcl`, `.JCL` | 55 | 3,402 |
| Markdown | `.md` | 21 | 3,046 |
| CSD definitions | `.csd`, `.CSD` | 4 | 683 |
| Schedules (CA7, Control-M) | `.ca7`, `.controlm` | 2 | 662 |
| Cataloged procedures | `.prc` | 6 | 588 |
| Shell | `.sh` | 11 | 425 |
| Control cards | `.ctl` | 8 | 252 |
| IMS DBD and PSB | `.dbd`, `.DBD`, `.psb`, `.PSB` | 8 | 223 |
| DB2 DCLGEN | `.dcl` | 3 | 192 |
| Assembler and macros | `.asm`, `.mac` | 4 | 156 |
| DB2 DDL | `.ddl` | 6 | 52 |

Of the 30,623 COBOL lines, 30,197 are the application in `app/`. The other 426 are the local toolchain's shims in `tools/shims/` (243), the PARM driver `tools/drivers/PARMRUN.cbl` (41) and the unit-test drivers in `tests/unit/cobol/` (142). All 7,105 Python lines belong to the toolchain; the largest files are `scripts/cobol_lint.py` (1,646), `tools/carddemo.py` (828) and `scripts/gen_inventory.py` (676).

### Files by type

| Type | Files | What counts |
| :-- | --: | :-- |
| Source | 253 | `app/` and `samples/` source (229), plus 24 toolchain source files in `tools/`, `scripts/` and `.githooks/` |
| Legacy markers | 45 | Empty files in `scripts/markers/`, one per program, copybook or job name |
| Test | 34 | `tests/` and `scripts/tests/` |
| Config | 24 | `.github/`, `.devcontainer/`, `Makefile`, `.gitignore`, `.env.example`, and the TOML, JSON, YAML and text configuration files |
| Data | 24 | `app/data/ASCII/`, `app/data/EBCDIC/`, `app/catlg/LISTCAT.txt` |
| Docs | 23 | Markdown, `LICENSE`, `NOTICE` |
| Diagrams | 12 | `diagrams/` PNGs and one draw.io file |
| Runtime archives | 2 | `samples/m2/mf/CardDemo_runtime.zip`, `samples/m2/unikix/UniKix_CardDemo_runtime_v1.zip` |

The sample data is small: 50 accounts, cards, cross-references and customers each, 300 daily transactions in `app/data/ASCII/dailytran.txt`, 51 disclosure group rows, 18 transaction categories and 7 transaction types.

### Programs

From the summary table in `docs/inventory.md`:

| Module | Online programs | Batch and subprograms | Transactions | Mapsets | JCL jobs | Copybooks |
| :-- | --: | --: | --: | --: | --: | --: |
| Core application (`app/`) | 17 | 16 | 18 | 17 | 38 | 47 |
| `app/app-authorization-ims-db2-mq/` | 4 | 4 | 3 | 2 | 5 | 12 |
| `app/app-transaction-type-db2/` | 2 | 1 | 2 | 2 | 3 | 6 |
| `app/app-vsam-mq/` | 2 | 0 | 2 | 0 | 0 | 0 |
| `samples/` | 0 | 0 | 0 | 0 | 9 | 0 |
| Total | 25 | 21 | 25 | 21 | 55 | 65 |

The core "batch and subprograms" count of 16 includes the two assembler routines `app/asm/COBDATFT.asm` and `app/asm/MVSWAIT.asm` and the COBOL subprograms `app/cbl/CBSTM03B.CBL` and `app/cbl/CSUTLDTC.cbl`. Of the core programs, 14 are compiled by the [local toolchain](systems--local-toolchain) (listed in `tools/batch-programs.toml`); everything that uses CICS, DB2, IMS or MQ is excluded.

## Activity

### Commits per year

The repository has 94 commits across all local refs. The current branch has 33: the 32 commits of `origin/main` (identical to `upstream/main`, the aws-samples original) plus the single tooling commit b5e0139. That commit is a squash of 61 commits made on the `readiness/*` and `agent-readiness` branches on the same day, which is why 2026 dominates the all-refs count.

```mermaid
xychart-beta
    title "Commits per year on the current branch"
    x-axis ["2022", "2023", "2024", "2025", "2026"]
    y-axis "Commits" 0 --> 25
    bar [23, 2, 3, 4, 1]
```

| Year | Current branch | All refs |
| :-- | --: | --: |
| 2022 | 23 | 23 |
| 2023 | 2 | 2 |
| 2024 | 3 | 3 |
| 2025 | 4 | 4 |
| 2026 | 1 | 62 |

### Commits per month

Only 13 months in four years have any commit. Months not listed had none.

| Month | Commits | Month | Commits |
| :-- | --: | :-- | --: |
| 2022-08 | 1 | 2024-09 | 2 |
| 2022-09 | 8 | 2024-12 | 1 |
| 2022-10 | 11 | 2025-08 | 1 |
| 2022-11 | 1 | 2025-09 | 1 |
| 2022-12 | 2 | 2025-10 | 2 |
| 2023-01 | 1 | 2026-11 | 1 (62 on all refs) |
| 2023-02 | 1 | | |

The long quiet periods are February 2023 to September 2024 (19 months with no commits), December 2024 to August 2025 (8 months) and October 2025 to November 2026 (about 13 months). Six of the 33 commits on the branch are pull request merges, all from 2022. The [lore](lore) page describes what each burst of activity added.

In the last 90 days (since 2026-08-07) the branch has exactly one commit, b5e0139, the agent-readiness tooling.

### Most changed files and directories

Counted as the number of commits on the current branch that touch the path:

| File | Commits |
| :-- | --: |
| `README.md` | 11 |
| `app/cbl/CBTRN01C.cbl` | 4 |
| `samples/m2/mf/CardDemo_runtime.zip` | 3 |
| `app/jcl/DUSRSECJ.jcl` | 3 |
| `app/cbl/COACTUPC.cbl` | 3 |
| `app/cbl/CBTRN02C.cbl`, `app/cbl/CBTRN03C.cbl`, `app/cbl/CBACT01C.cbl`, `app/cbl/CBACT03C.cbl`, `app/cbl/CBACT04C.cbl`, `app/cbl/CBCUS01C.cbl` | 3 each |

| Directory | File changes |
| :-- | --: |
| `app/cbl` | 56 |
| `app/jcl` | 46 |
| `scripts/markers` | 45 (all in one commit) |
| `app/app-authorization-ims-db2-mq` | 40 |
| `app/cpy` | 34 |
| `app/app-transaction-type-db2` | 27 |
| `app/data` | 26 |

Most files were added once and never touched again. The batch programs reach three commits because they were changed in Release 1.0, in the August 2025 optional-modules commit and in the tooling commit, which fixed defects in ten of them.

## Bot-attributed commits

- On `origin/main` (32 commits): one commit has a bot author. The initial commit 6c04f7b (2022-08-22) was made by the "Amazon GitHub Automation" account when the repository was created; it added `LICENSE`, `NOTICE`, `README.md`, `CONTRIBUTING.md` and `CODE_OF_CONDUCT.md`. No commit carries a `Co-authored-by` bot trailer.
- On the current branch (33 commits): the same bot-authored initial commit, plus b5e0139, which has a `Co-authored-by: factory-droid[bot]` trailer. That is 2 of 33 commits with bot attribution.
- Across all local refs (94 commits): 62 commits carry the `factory-droid[bot]` co-author trailer, b5e0139 and the 61 side-branch commits it squashes.

## Complexity

### Largest programs

| Program | Lines |
| :-- | --: |
| `app/cbl/COACTUPC.cbl` | 4,236 |
| `app/app-transaction-type-db2/cbl/COTRTLIC.cbl` | 2,098 |
| `app/app-transaction-type-db2/cbl/COTRTUPC.cbl` | 1,702 |
| `app/cbl/COCRDUPC.cbl` | 1,560 |
| `app/cbl/COCRDLIC.cbl` | 1,459 |
| `app/app-authorization-ims-db2-mq/cbl/COPAUS0C.cbl` | 1,032 |
| `app/app-authorization-ims-db2-mq/cbl/COPAUA0C.cbl` | 1,026 |
| `app/cbl/COACTVWC.cbl` | 941 |
| `app/cbl/CBSTM03A.CBL` | 924 |
| `app/cbl/COCRDSLC.cbl` | 887 |

The largest are all online update and list screens. `app/cbl/COACTUPC.cbl` alone is a fifth of the core COBOL. The largest copybook is `app/cpy/CSLKPCDY.cpy` (1,318 lines), a lookup table of North American phone area codes and US state and ZIP prefixes.

### Average lines per program

| Directory | Programs | Lines | Average |
| :-- | --: | --: | --: |
| `app/cbl` | 31 | 20,672 | 667 |
| `app/app-authorization-ims-db2-mq/cbl` | 8 | 4,344 | 543 |
| `app/app-transaction-type-db2/cbl` | 3 | 4,037 | 1,346 |
| `app/app-vsam-mq/cbl` | 2 | 1,144 | 572 |
| `tools/shims` | 4 | 243 | 61 |

### Copybook fan-in

Number of programs that copy each copybook, from the "Used by programs" column of `docs/inventory.md`:

| Copybook | Programs | Role |
| :-- | --: | :-- |
| `COCOM01Y` (`app/cpy/COCOM01Y.cpy`) | 21 | Shared online COMMAREA |
| `COTTL01Y` (`app/cpy/COTTL01Y.cpy`) | 21 | Screen titles |
| `CSDAT01Y` (`app/cpy/CSDAT01Y.cpy`) | 21 | Current date and time |
| `CSMSG01Y` (`app/cpy/CSMSG01Y.cpy`) | 21 | Common messages |
| `CSUSR01Y` (`app/cpy/CSUSR01Y.cpy`) | 14 | User security record |
| `CVACT01Y` (`app/cpy/CVACT01Y.cpy`) | 14 | Account record |
| `CVACT03Y` (`app/cpy/CVACT03Y.cpy`) | 14 | Card cross-reference record |
| `CVTRA05Y` (`app/cpy/CVTRA05Y.cpy`) | 11 | Transaction record |
| `CVACT02Y` (`app/cpy/CVACT02Y.cpy`) | 10 | Card record |
| `CVCUS01Y` (`app/cpy/CVCUS01Y.cpy`) | 10 | Customer record |

The four copybooks at 21 are copied by every online program in the core application and in the two optional modules with screens. The CICS-supplied `DFHAID` and `DFHBMSCA`, which are not in the repository, are copied by the same 21 programs. `app/cpy/UNUSED1Y.cpy` is copied by nothing.

### Lint baseline

`cobol-lint-baseline.json` records the findings accepted when the [COBOL linter](systems--cobol-linter) was introduced: 2,626 findings in 115 files. Counted from the file without running the linter:

| Rule | Findings |
| :-- | --: |
| `trailing-whitespace` | 1,341 |
| `tab-character` | 1,051 |
| `duplicate-block` | 99 |
| `paragraph-naming` | 45 |
| `unreferenced-paragraph` | 21 |
| `paragraph-complexity` | 18 |
| `text-past-column-72` | 16 |
| `sensitive-display` | 8 |
| `n-plus-one` | 5 |
| `crlf-line-ending` | 5 |
| `program-complexity`, `cobc-warning` | 4 each |
| `missing-final-newline` | 3 |
| `copybook-prefix` | 2 |
| `sequence-area-text`, `source-size`, `duplicate-paragraph`, `unused-copybook` | 1 each |

Whitespace and tabs make up 91% of the baseline. `app/cpy/CSLKPCDY.cpy` alone has 1,053 findings, followed by `app/cbl/CBEXPORT.cbl` (80) and `app/cbl/CBIMPORT.cbl` (52). By directory, `app/cpy` has 1,206, `app/cbl` 662 and `app/jcl` 413. The baseline is shrink-only; the [cleanup opportunities](cleanup-opportunities) page lists what could be fixed.
