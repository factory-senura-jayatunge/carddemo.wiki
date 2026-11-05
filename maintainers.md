# Maintainers

This page lists who owns and who has recently changed each part of CardDemo. Official owners come from `.github/CODEOWNERS`; recent contributors and last activity come from the git history of the default branch `main`. Bot accounts are left out.

## How ownership works

`.github/CODEOWNERS` has three kinds of entries:

| Pattern | Owners |
|:--|:--|
| `*` (everything not matched below) | @snjarao, @arunkse, @kshiabhi |
| `/app/app-authorization-ims-db2-mq/`, `/app/app-transaction-type-db2/`, `/app/app-vsam-mq/`, `/app/scheduler/` | @arunkse, @snjarao |
| `/.github/` | @snjarao, @arunkse |

The file's comments explain the choice: snjarao (Sanjay Rao) authored the most commits and merged most pull requests, arunkse (Arunkumar Selvam) added the optional modules and data export and import, and kshiabhi (Abhijit Kshirsagar, also shown as Abhijit K on merge commits) merged the first community pull requests. `.github/CODEOWNERS` itself exists only on the `agent-readiness-tooling` branch (commit b5e0139), not yet on `main`. Pull requests follow `.github/pull_request_template.md`; the process is in [How to contribute](how-to-contribute).

## Ownership by subsystem

"Recent contributors" lists everyone with a commit on `main` touching the path, most recent first. "Last activity" is the date of the newest such commit. `main` has 32 commits in total, so most paths have only a handful.

| Subsystem | Paths | Official owners (CODEOWNERS) | Recent contributors (main) | Last activity |
|:--|:--|:--|:--|:--|
| Online programs | `app/cbl/CO*` | @snjarao, @arunkse, @kshiabhi | Arunkumar Selvam, Sanjay Rao, Abhijit Kshirsagar | 2025-08-03 |
| Batch programs | `app/cbl/CB*`, `app/cbl/CS*` | @snjarao, @arunkse, @kshiabhi | Arunkumar Selvam, vikas020487, Sanjay Rao, Abhijit Kshirsagar | 2025-10-16 |
| Copybooks | `app/cpy/`, `app/cpy-bms/` | @snjarao, @arunkse, @kshiabhi | Arunkumar Selvam, vikas020487, Sanjay Rao, Abhijit Kshirsagar | 2025-10-16 |
| BMS and CSD | `app/bms/`, `app/csd/` | @snjarao, @arunkse, @kshiabhi | Abhijit Kshirsagar | 2022-09-01 |
| JCL, procs and control cards | `app/jcl/`, `app/proc/`, `app/ctl/` | @snjarao, @arunkse, @kshiabhi | Arunkumar Selvam, vikas020487, Sanjay Rao, Abhijit Kshirsagar | 2025-10-16 |
| Assembler | `app/asm/`, `app/maclib/` | @snjarao, @arunkse, @kshiabhi | Arunkumar Selvam | 2025-08-03 |
| Data and catalog | `app/data/`, `app/catlg/` | @snjarao, @arunkse, @kshiabhi | Arunkumar Selvam, ian, Abhijit Kshirsagar | 2025-10-16 |
| Scheduler | `app/scheduler/` | @arunkse, @snjarao | Arunkumar Selvam | 2025-10-10 |
| Pending authorizations module | `app/app-authorization-ims-db2-mq/` | @arunkse, @snjarao | Arunkumar Selvam | 2025-08-03 |
| Transaction type module | `app/app-transaction-type-db2/` | @arunkse, @snjarao | Arunkumar Selvam | 2025-08-03 |
| VSAM and MQ module | `app/app-vsam-mq/` | @arunkse, @snjarao | Arunkumar Selvam | 2025-08-03 |
| Samples and runtime archives | `samples/` | @snjarao, @arunkse, @kshiabhi | Arunkumar Selvam, Sanjay Rao | 2025-08-03 |
| Legacy scripts | `scripts/remote_*.sh`, `scripts/run_*.sh`, `scripts/upld_module.sh`, `scripts/local_compile.sh`, `scripts/git-addSrcVersionInfo.sh`, `scripts/pad.awk`, `scripts/markers/` | @snjarao, @arunkse, @kshiabhi | Arunkumar Selvam | 2025-08-03 |
| README and diagrams | `README.md`, `diagrams/` | @snjarao, @arunkse, @kshiabhi | Arunkumar Selvam, Sanjay Rao, vikas020487, Didier Durand, Abhijit Kshirsagar | 2025-08-03 |
| Local toolchain and tests | `tools/`, `tests/`, `Makefile`, `.devcontainer/`, `.env.example` | @snjarao, @arunkse, @kshiabhi | factory-senura-jayatunge (only on `agent-readiness-tooling`) | Not on `main`; 2026-11-05 on b5e0139 |
| Linter and docs automation | `scripts/cobol_lint.py`, `scripts/lint.sh`, `scripts/tests/`, `scripts/gen_inventory.py`, `scripts/check_agents_md.py`, `cobol-lint.json`, `cobol-lint-baseline.json`, `.githooks/`, `docs/`, `AGENTS.md`, `.factory/skills/` | @snjarao, @arunkse, @kshiabhi | factory-senura-jayatunge (only on `agent-readiness-tooling`) | Not on `main`; 2026-11-05 on b5e0139 |
| CI and repository policy | `.github/` | @snjarao, @arunkse | factory-senura-jayatunge (only on `agent-readiness-tooling`) | Not on `main`; 2026-11-05 on b5e0139 |

The project was published as "Release 1.0" by Abhijit Kshirsagar on 2022-09-01. Community fixes came from Didier Durand (README typos, 2022-09-06), ian (sample data file name, 2022-10-22) and vikas020487 (COBOL to COBOL call, 2023-01-09). Since 2024 almost every change on `main` is by Arunkumar Selvam: the UniKix runtime sample, the optional modules, the CA7 and Control-M schedules and data export and import. The history behind these changes is told in [Lore](lore); commit counts per period are in [By the numbers](by-the-numbers).

## Who to ask

- Changes to the base COBOL, JCL or data: any default owner; Sanjay Rao has merged most pull requests.
- Optional modules, scheduler files, export and import: Arunkumar Selvam.
- The local toolchain, tests, linter, docs automation and CI: these arrive with the `agent-readiness-tooling` branch, whose single commit is by factory-senura-jayatunge. After merge, CODEOWNERS routes them to the default owners, and `.github/` to @snjarao and @arunkse.

## Key source files

| File | Purpose |
|:--|:--|
| `.github/CODEOWNERS` | Official reviewers per path. |
| `.github/pull_request_template.md` | Pull request checklist. |
| `CONTRIBUTING.md` | Contribution rules and naming conventions. |
