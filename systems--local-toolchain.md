# Local toolchain

The local toolchain builds and runs the CardDemo batch programs on a workstation with GnuCOBOL 3.2, without a mainframe. One Python script, `tools/carddemo.py`, reads a TOML manifest, compiles the programs plus a few stand-ins for z/OS services, and emulates each batch job's JCL by mapping DD names to files in a scratch directory.

Active contributors: factory-senura-jayatunge

## Purpose

The original CardDemo runs only on z/OS (or an AWS Mainframe Modernization runtime). The toolchain makes the subset of batch programs that need no CICS, DB2, IMS or MQ compilable, runnable and testable on Linux or macOS, so that changes can be checked by `make check`. The tests described in [Testing](how-to-contribute--testing) drive the same runner. For first-time setup see [Getting started](overview--getting-started).

What it does not do: it never executes JCL, IDCAMS, SORT or SDSF. It reproduces only the effects the runnable jobs depend on (for example TRANREPT's REPRO and SORT pre-step). The real mainframe job stream is described in [Batch cycle](systems--batch-cycle).

## Sub-pages

| Page | Covers |
|:--|:--|
| [Build and manifest](systems--local-toolchain--build-and-manifest) | `tools/batch-programs.toml`, cobc flags, build variants, the generated KSDS utilities, incremental rebuilds |
| [Job emulation](systems--local-toolchain--job-emulation) | Job and DD definitions, scratch directories, data loading, chained jobs, return codes, the business date |
| [Shims and drivers](systems--local-toolchain--shims-and-drivers) | The COBOL stand-ins for CEE3ABD, CEEDAYS, COBDATFT, MVSWAIT and the PARMRUN driver |

## Directory layout

```text
tools/
  carddemo.py              build and job runner (subcommands below)
  batch-programs.toml      manifest: toolchain, programs, shims, driver, excludes, datasets
  templates/repro.cbl.in   template for the generated KSDS load/unload utilities
  shims/                   CEE3ABD.cbl, CEEDAYS.cbl, COBDATFT.cbl, MVSWAIT.cbl
  drivers/PARMRUN.cbl      passes a JCL PARM to a program
  apt-packages.txt         Debian packages for the dev container and CI
.devcontainer/
  Dockerfile               Debian 13 (trixie) image with gnucobol3=3.2-3
  devcontainer.json        mounts the repo at /workspace, runs make check-toolchain
.env.example               documented defaults for the Makefile and runner
.factory/skills/run-batch-job/SKILL.md   step-by-step procedure for running one job
build/                     output (git-ignored): release/, trace/, run/<JOB>/
```

## Subcommands

`tools/carddemo.py` exposes five subcommands (`main` in `tools/carddemo.py:794-824`). Each has a make target in `Makefile`.

| Subcommand | Make target | What it does |
|:--|:--|:--|
| `check-toolchain` | `make check-toolchain` | Checks Python against `python_min` (3.11), parses `cobc --version` and requires major.minor `3.2`, and requires an `indexed file handler` in `cobc --info` that is not disabled (BDB, LMDB or VBISAM). |
| `build [--variant release\|trace] [-j N]` | `make build`, `make build-trace` | Compiles shims, the driver, the programs and the generated KSDS utilities in parallel into `build/release` or `build/trace`. See [Build and manifest](systems--local-toolchain--build-and-manifest). |
| `run NAME [--workdir DIR] [--no-build]` | `make run-batch PROGRAM=NAME` | Runs one job, by job name (`POSTTRAN`) or program name (`CBTRN02C`), on fresh sample data. See [Job emulation](systems--local-toolchain--job-emulation). |
| `list` | `make list` | Prints the built programs and the excluded sources grouped by reason. Exits 1 and lists any COBOL file under `app/` that is in neither section. |
| `jobs` | `make jobs` | Prints every job with its program, JCL, PARM, `after` dependencies and DD mapping. |

Exit codes: a `CardDemoError` (missing cobc, wrong version, unknown job, unbuilt program) exits 2. `run` exits 0 on success, otherwise the program's return code when it is between 1 and 255, otherwise 1.

## How it works

The flow of `make run-batch PROGRAM=POSTTRAN`:

```mermaid
graph TD
    A["make run-batch PROGRAM=POSTTRAN"] --> B["make build: carddemo.py build (incremental)"]
    B --> C["carddemo.py run --no-build POSTTRAN"]
    C --> D["find_job: POSTTRAN runs CBTRN02C"]
    D --> E["WorkDir.fresh: clear build/run/POSTTRAN"]
    E --> F["resolve_dd: one file per DD name"]
    F --> G["ensure_dataset: app/data/ASCII text to fixed records"]
    G --> H["repro-NAME LOAD: build .ksds indexed files"]
    H --> I["env DD_ACCTFILE=..., COB_CURRENT_DATE=2022/07/06"]
    I --> J["build/release/bin/CBTRN02C"]
    J --> K["count outputs, unload TRANSACT.ksds"]
    K --> L["summarize_posttran: reject reasons"]
    L --> M["RESULT OK when RC is at most max_rc 4"]
```

The mechanism that makes this work is GnuCOBOL's runtime file mapping: a program that says `SELECT X ASSIGN TO ACCTFILE` opens the path held in the environment variable `DD_ACCTFILE`. The runner sets one such variable per DD, mirroring the JCL (`tools/carddemo.py:12-14`, `run_job` at `tools/carddemo.py:524-551`).

## Key abstractions

| Name | File | Description |
|:--|:--|:--|
| `Dataset` | `tools/carddemo.py:70-100` | A `[dataset.*]` entry: LRECL, organization (indexed or sequential), sample file, primary key and alternate keys. |
| `Unit` / `BuildLayout` | `tools/carddemo.py:157-189` | One compile (source, `-x` or `-m`, output, flags, role) and the `bin/`, `lib/`, `tools/`, `gen/` layout of a variant. |
| `DD` | `tools/carddemo.py:373-379` | One DD statement: an input dataset, a new FB/VB/KSDS output, a file left by a pre-step, or inline `DD *` text. |
| `Job` | `tools/carddemo.py:382-393` | Job name, program, DDs, JCL path, `parm`, `sysin`, `max_rc`, `after`, `pre` step and a note. |
| `WorkDir` | `tools/carddemo.py:406-561` | A scratch directory: materializes datasets, loads and unloads KSDS files, builds the environment, runs jobs and chains. |
| `StepResult` | `tools/carddemo.py:396-403` | Return code, SYSOUT, elapsed time and output record counts of one step. |
| `JOBS` | `tools/carddemo.py:631-691` | The table of the 11 runnable jobs. |

## Integration points

- `Makefile` wraps every subcommand and reads `.env` (copied from `.env.example`). `make run-batch` depends on `make build`, then calls `run --no-build`.
- The tests import `tools/carddemo.py` and run jobs through `WorkDir` against the `build/trace` variant to collect paragraph coverage. See [Testing](how-to-contribute--testing).
- `tests/unit/test_manifest.py` cross-checks the manifest against the sources, the JCL and the sample data (see [Build and manifest](systems--local-toolchain--build-and-manifest#enforcement)).
- CI builds `.devcontainer/Dockerfile` and runs the COBOL steps inside it. See [CI and release](systems--ci-and-release).
- `.factory/skills/run-batch-job/SKILL.md` is the agent procedure for running one job and reading its output.

## Dev container and packages

`.devcontainer/Dockerfile` starts from a digest-pinned `debian:trixie` slim image, installs every non-comment line of `tools/apt-packages.txt` (`gnucobol3=3.2-3`, `python3`, `make`, `git`, `ca-certificates`) and creates a `dev` user. Its default command is `make check`. `.devcontainer/devcontainer.json` mounts the repository at `/workspace` and runs `make check-toolchain` after creation. The `gnucobol3` pin matters because `check-toolchain` refuses any cobc other than 3.2, and Debian builds it with Berkeley DB, which supplies the INDEXED file handler.

## Environment variables

`.env.example` documents each variable with its default; `make` exports what `.env` sets. The ones the runner itself reads:

| Variable | Default | Effect |
|:--|:--|:--|
| `COBC` | `cobc` | Compiler command (`cobc_cmd`). |
| `CARDDEMO_BUILD_DIR` | `build` | Root for `release/`, `trace/` and `run/`. Relative paths resolve from the repo root. |
| `CARDDEMO_DATA_DIR` | `app/data/ASCII` | Directory holding the sample files named by each dataset's `source`. |
| `CARDDEMO_BUSINESS_DATE` | `2022-07-06` | Date the programs see, as `YYYY-MM-DD[ HH:MM:SS]` or `now`. See [Job emulation](systems--local-toolchain--job-emulation#business-date). |
| `PYTHON`, `PROGRAM` | `python3`, `CBTRN02C` | Makefile only: interpreter and default `run-batch` job. |

The test runner variables (`CARDDEMO_TEST_*`, `CARDDEMO_COVERAGE_MIN`, `CARDDEMO_FAIL_ON_FLAKY`, `TEST_ARGS`) and `LINT_ARGS` are listed in [Configuration](reference--configuration).

## Entry points for modification

- Add a runnable job: add a `Job(...)` to `JOBS` in `tools/carddemo.py` with the DD names from its JCL, then a test. `tests/unit/test_manifest.py` checks that the DDs match the program's `SELECT` clauses.
- Build a new batch program: add a `[[program]]` to `tools/batch-programs.toml`. A new COBOL file that is in neither `[[program]]` nor `[[exclude]]` makes `make list` and the manifest test fail.
- Add a dataset: add a `[dataset.NAME]` block; an indexed one gets its own `repro-name` utility on the next build.
- Replace another z/OS service: add a COBOL source under `tools/shims/` and a `[[shim]]` entry.

Pitfalls such as sign overpunch, tab characters and CBSTM03A's control-block walk are collected in [Pitfalls](background--pitfalls); troubleshooting a failed run is in [Debugging](how-to-contribute--debugging).

## Key source files

| File | Purpose |
|:--|:--|
| `tools/carddemo.py` | Toolchain check, build, job runner, `list` and `jobs`. |
| `tools/batch-programs.toml` | Manifest of programs, shims, driver, excludes and datasets. |
| `tools/templates/repro.cbl.in` | Template for the per-dataset KSDS load/unload utilities. |
| `tools/shims/CEE3ABD.cbl`, `tools/shims/CEEDAYS.cbl`, `tools/shims/COBDATFT.cbl`, `tools/shims/MVSWAIT.cbl` | Stand-ins for LE services and assembler routines. |
| `tools/drivers/PARMRUN.cbl` | Runs a module with a JCL-style PARM. |
| `tools/apt-packages.txt` | Pinned Debian packages. |
| `.devcontainer/Dockerfile`, `.devcontainer/devcontainer.json` | Dev and CI image. |
| `.env.example` | Local overrides with defaults. |
| `Makefile` | Make targets over the runner. |
| `.factory/skills/run-batch-job/SKILL.md` | Procedure for running and inspecting one job. |
| `tests/unit/test_carddemo_tool.py`, `tests/unit/test_manifest.py`, `tests/unit/test_parmrun.py` | Unit tests of the runner, the manifest and PARMRUN. |
