# Configuration

CardDemo has two groups of settings. The local toolchain on the `agent-readiness-tooling` branch reads environment variables, the Makefile, two TOML files and a JSON lint configuration. The mainframe side has no configuration file: its settings are dataset names, JCL symbols and CICS resource definitions written directly into the JCL and CSD sources.

## Local overrides (`.env.example`)

`.env.example` documents every variable the Makefile and the Python tools read. Copy it to `.env` (git-ignored by `.gitignore`); the Makefile runs `-include .env` and `export`, so each value reaches `tools/carddemo.py` and `tests/run_tests.py`. Every default below is the value used when the variable is unset.

| Variable | Default | Read by | Effect |
|:--|:--|:--|:--|
| `PYTHON` | `python3` | `Makefile` | Interpreter for every Python tool (3.11 or newer). |
| `COBC` | `cobc` | `tools/carddemo.py` (`cobc_cmd`), `tools/package_release.py` | GnuCOBOL compiler, if `cobc` on `PATH` is a different version. |
| `CARDDEMO_BUSINESS_DATE` | `2022-07-06` | `tools/carddemo.py` (`business_date_setting`) | Becomes `COB_CURRENT_DATE` for every program run. Accepts `YYYY-MM-DD`, `YYYY-MM-DD HH:MM:SS` or `now` (system clock). A date without a time runs at 12:00:00. The tests' expected values assume the default. An explicit `COB_CURRENT_DATE` in the environment wins. |
| `CARDDEMO_BUILD_DIR` | `build` | `tools/carddemo.py` (`build_root`) | Build output, job work directories and test results. Relative paths resolve from the repository root. |
| `CARDDEMO_DATA_DIR` | `app/data/ASCII` | `tools/carddemo.py` (`data_dir`) | Directory with the ASCII sample files named in `[dataset.*] source`. |
| `PROGRAM` | `CBTRN02C` | `Makefile` | Job or program for `make run-batch`. |
| `CARDDEMO_TEST_JOBS` | `0` (one worker per CPU) | `tests/run_tests.py` `-j` | Parallel test workers. |
| `CARDDEMO_TEST_RETRIES` | `retries` in `tests/test-config.toml` (2) | `tests/run_tests.py` `--retries` | Extra attempts for a failing test. |
| `CARDDEMO_TEST_SEED` | `0` (new random seed) | `tests/run_tests.py` `--seed` | Test order seed; set it to the printed seed to repeat a run. |
| `CARDDEMO_TEST_TIMEOUT` | `program_timeout_seconds` (120) | `tests/support.py` | Seconds allowed per COBOL program run. |
| `CARDDEMO_COVERAGE_MIN` | `min_percent` (85) | `tests/run_tests.py` `--coverage-min` | Paragraph coverage minimum for a full run. |
| `CARDDEMO_FAIL_ON_FLAKY` | `0` | `tests/run_tests.py` `--fail-on-flaky` | `1` makes a test that passes only on retry fail the run. |
| `TEST_ARGS` | empty | `Makefile` | Extra `run_tests.py` arguments, for example `-k posttran`. |
| `LINT_ARGS` | empty | `Makefile` | Extra `scripts/lint.sh` arguments, for example `--no-baseline`. |

`.env.example` warns that make keeps the spaces before a trailing comment as part of the value, so comments must sit on their own lines.

### Other environment variables

These are not in `.env.example` because they are set by the tools themselves or by CI.

| Variable | Set or read by | Purpose |
|:--|:--|:--|
| `DD_<ddname>` | `tools/carddemo.py` | GnuCOBOL resolves a `SELECT ... ASSIGN TO` name through `DD_<name>`. The runner sets one per DD for each job and strips any inherited `DD_*` variables first (`base_env`). |
| `COB_LIBRARY_PATH` | `tools/carddemo.py` | Points at the build's module directory so dynamic `CALL`s find `CBSTM03B`, `CSUTLDTC` and the shims. |
| `CARDDEMO_TEST_VARIANT`, `CARDDEMO_TRACE_DIR` | `tests/run_tests.py`, `tests/support.py` | Internal: the build variant the tests use (`trace`) and where per-run `-ftrace` output goes. |
| `MAKE` | `tools/check.py` | make binary used by `make check` to run each step (default `make`). |
| `SOURCE_DATE_EPOCH` | `tools/package_release.py`, `.github/workflows/release.yml` | File timestamps inside release archives (default 0), so packages are reproducible. |
| `CARDDEMO_IMAGE` | `tools/ci-run.sh` | Docker image for CI commands (default `carddemo-dev:ci`). The script passes through `CI`, `CARDDEMO_TEST_SEED`, `CARDDEMO_FAIL_ON_FLAKY` and `SOURCE_DATE_EPOCH`. |

## Makefile variables

| Variable | Default | Notes |
|:--|:--|:--|
| `PYTHON` | `python3` | Also used to build `CARDDEMO := $(PYTHON) tools/carddemo.py`. |
| `PROGRAM` | `CBTRN02C` | `make run-batch PROGRAM=POSTTRAN` accepts a job name or a program name. |
| `TEST_ARGS`, `LINT_ARGS` | empty | Appended to the test runner and lint commands. |
| `VERSION` | none | Required by `make package`; the target prints a usage line and fails without it. |
| `LINT_TOOL`, `LINT_TESTS`, `INVENTORY_TOOL` | `scripts/lint.sh`, `scripts/tests`, `scripts/gen_inventory.py` | Paths the `lint` and `docs-check` targets test for; when missing they print `NOT PRESENT` and fail instead of passing. |

`.DEFAULT_GOAL` is `help`, which prints every target that has a `## ` comment. The target list is in [Tooling](how-to-contribute--tooling).

## Build manifest (`tools/batch-programs.toml`)

The manifest drives `make build`, `make list` and the dataset loader. Section by section (details in [Build and manifest](systems--local-toolchain--build-and-manifest)):

| Section | Keys | Current values |
|:--|:--|:--|
| `[toolchain]` | `cobc_version`, `python_min`, `copybook_dirs`, `cobc_flags` | `"3.2"`, `"3.11"`, `["app/cpy"]`, `["-std=ibm", "-fsign=EBCDIC", "-ftab-width=4"]`. `-fsign=EBCDIC` reads the overpunch signs kept in the ASCII sample data; `-ftab-width=4` keeps the tab-indented `app/cpy/CUSTREC.cpy` inside column 72. |
| `[[program]]` | `name`, `source`, `type` (`executable` or `module`), `description`, optional `not_runnable` | 14 entries. Modules: `CBACT04C`, `CBSTM03B`, `CSUTLDTC`. `CBSTM03A` carries `not_runnable`. |
| `[[shim]]` | `name`, `source`, `replaces` | 4 entries in `tools/shims/`: `CEE3ABD`, `CEEDAYS`, `COBDATFT`, `MVSWAIT`. |
| `[[driver]]` | `name`, `source`, `purpose` | 1 entry: `PARMRUN` (`tools/drivers/PARMRUN.cbl`). |
| `[[exclude]]` | `reason`, `sources` | 4 groups: 17 online CICS programs, 8 authorization module programs, 3 transaction type module programs, 2 VSAM/MQ module programs. |
| `[dataset.NAME]` | `source`, `lrecl`, `organization` (`indexed` or `sequential`), `key = { offset, length }`, optional `alternate = [{ offset, length, duplicates }]` | 12 datasets. Offsets are 0-based like IDCAMS `KEYS(length offset)`. |

The datasets:

| Dataset | Source file | LRECL | Organization | Key (offset, length) |
|:--|:--|--:|:--|:--|
| `ACCTDATA` | `acctdata.txt` | 300 | indexed | 0, 11 |
| `CARDDATA` | `carddata.txt` | 150 | indexed | 0, 16 |
| `CUSTDATA` | `custdata.txt` | 500 | indexed | 0, 9 |
| `CARDXREF` | `cardxref.txt` | 50 | indexed | 0, 16; alternate 25, 11 with duplicates |
| `TCATBALF` | `tcatbal.txt` | 50 | indexed | 0, 17 |
| `DISCGRP` | `discgrp.txt` | 50 | indexed | 0, 16 |
| `TRANTYPE` | `trantype.txt` | 60 | indexed | 0, 2 |
| `TRANCATG` | `trancatg.txt` | 60 | indexed | 0, 6 |
| `DALYTRAN` | `dailytran.txt` | 350 | sequential | none |
| `TRANSACT` | created by jobs | 350 | indexed | 0, 16 |
| `TRXFL` | created by jobs | 350 | indexed | 0, 32 |
| `EXPORT` | created by jobs | 500 | indexed | 27, 4 |

Job definitions (DD names, PARM, SYSIN, chained pre-steps, allowed return codes) are Python code in `tools/carddemo.py`, not manifest entries; see [Job emulation](systems--local-toolchain--job-emulation).

## Test configuration (`tests/test-config.toml`)

| Section | Key | Value | Meaning |
|:--|:--|:--|:--|
| `[naming]` | `python_module_pattern` | `test_*.py` | Test module file names. |
| | `class_suffix`, `method_prefix` | `Test`, `test_` | Test class and method names; the runner fails on files that break the rules. |
| | `cobol_driver_glob` | `*/cobol/*_test.cbl` | COBOL unit test drivers, compiled to `build/<variant>/tests/<stem>`. |
| | `suites` | `["unit", "integration"]` | Suite directories under `tests/`. |
| | `helpers` | `["__init__.py"]` | Non-test files allowed next to tests. |
| `[run]` | `retries` | `2` | Extra attempts; a pass on retry is reported as flaky. |
| | `shuffle` | `true` | Random order with a printed seed. |
| | `program_timeout_seconds` | `120` | Per program run. |
| `[coverage]` | `min_percent` | `85` | Paragraph coverage floor for a full, unfiltered run. The file records the measured value as 87.9% (189/215). |

`tests/run_tests.py` also takes `--suite {unit,integration,all}`, `-k TEXT` and `--results DIR` (default `build/test-results`). See [Testing](how-to-contribute--testing).

## Lint configuration (`cobol-lint.json`)

`scripts/cobol_lint.py` requires every rule to appear in `cobol-lint.json`. Top-level keys:

| Key | Value | Notes |
|:--|:--|:--|
| `record_length` | `80` | Fixed record length for line checks and `allow_record_padding`. |
| `tab_width` | `4` | Same reason as `-ftab-width=4`: `CUSTREC.cpy` was written with 4-column tabs. |
| `baseline` | `cobol-lint-baseline.json` | Accepted findings; may only shrink. |
| `paths` | `programs`, `copybooks`, `jcl` globs and extensions; `exclude`; `generated` | Programs include `tools/shims/*` and `tools/drivers/*`. `tools/templates/*` and `tests/unit/cobol/*_test.cbl` are excluded; `cpy-bms` members are marked generated. |
| `external_copybooks` | 12 members | `DFHAID`, `DFHBMSCA`, `DFHEIBLK`, `DFHCOMMAREA`, six `CMQ*`, `SQLCA`, `SQLDA`: supplied by CICS, MQ and the DB2 precompiler on the mainframe. |
| `syntax` | `cobc`, `std: ibm`, `flags: ["-fsign=EBCDIC"]`, `per_program_flags: {}`, `skip_exec_kinds: ["CICS", "SQL", "DLI"]` | Controls the cobc syntax check. |
| `rules` | 37 rules (21 errors, 16 warnings) | Each with `severity` (`error` or `warning`) and rule-specific thresholds such as `paragraph-complexity.max: 20`, `program-complexity.max: 150`, `source-size.max_lines: 3000`, `large-file.max_bytes: 1048576`, `duplicate-block.min_lines: 12`. |

Rule meanings are in [COBOL linter](systems--cobol-linter) and `docs/linting.md`. `python3 scripts/cobol_lint.py rules` prints the effective list.

## Dev container (`.devcontainer/`)

| Setting | File | Value |
|:--|:--|:--|
| Base image | `.devcontainer/Dockerfile` | `debian:trixie-20261027-slim` pinned by digest |
| Packages | `tools/apt-packages.txt` | `gnucobol3=3.2-3`, `python3`, `make`, `git`, `ca-certificates` |
| User | `.devcontainer/Dockerfile` (`ARG USERNAME=dev`, `ARG USER_UID=1000`) | `dev`, uid 1000 |
| Working directory | `.devcontainer/Dockerfile`, `.devcontainer/devcontainer.json` | `/workspace`, bind-mounted from the checkout |
| Default command | `.devcontainer/Dockerfile` | `make check` |
| Build context | `.devcontainer/devcontainer.json` | `..` (repository root, so the Dockerfile can copy `tools/apt-packages.txt`) |
| Post-create | `.devcontainer/devcontainer.json` | `make check-toolchain` |

## CI workflow settings (`.github/workflows/`)

None of the workflows define `workflow_dispatch` inputs; their behaviour is fixed by triggers and step settings.

| Workflow | Triggers | Settings |
|:--|:--|:--|
| `.github/workflows/ci.yml` | push to `main`, pull requests, manual | `permissions: contents: read`; concurrency group `ci-<workflow>-<ref>` with cancel-in-progress; job timeouts 15 (lint), 10 (docs-check), 30 (build-and-test) minutes; runner `ubuntu-24.04`; image tag `carddemo-dev:ci` with GitHub Actions cache scope `devcontainer`; `test-results` artifact kept 14 days. |
| `.github/workflows/release.yml` | tags matching `v[0-9]+.[0-9]+.[0-9]+*` | Concurrency group `release-<ref>` without cancel; `fetch-depth: 0`; `SOURCE_DATE_EPOCH` from the last commit; `publish` job gets `contents: write` and uses `GH_TOKEN: ${{ github.token }}`. |
| `.github/workflows/label-sync.yml` | push to `main` or pull requests touching `.github/labels.yml` or the workflow, manual | `issues: write`; `dry-run` on pull requests; `skip-delete: true`. |
| `.github/workflows/agents-md.yml` | push to `main` or pull requests touching `AGENTS.md`, `Makefile`, `.factory/skills/**`, `scripts/**`, `tools/**`, `tests/**`, `docs/**` | Runs `python3 scripts/check_agents_md.py` on `ubuntu-latest` without the dev container. |

The pre-commit hook `.githooks/pre-commit` runs `scripts/cobol_lint.py check --staged --allow-missing-cobc --quiet-clean`; enable it with `git config core.hooksPath .githooks`. More in [CI and release](systems--ci-and-release).

## Mainframe settings

On z/OS the settings are literals in the sources. Changing the high-level qualifier, for example, means editing every JCL member that names it.

### Dataset high-level qualifier

| Setting | Where | Value |
|:--|:--|:--|
| Application HLQ | All data and load JCL in `app/jcl/`, `app/proc/`, CSD `DSNAME` values | `AWS.M2.CARDDEMO` (about 270 dataset name references across the JCL and procedure members in `app/` and `samples/`) |
| `SET HLQ=` symbol | `samples/jcl/BATCMP.jcl`, `samples/jcl/BMSCMP.jcl`, `samples/jcl/CICCMP.jcl`, `samples/jcl/IMSMQCMP.jcl` | `AWS.M2` |
| `SET HLQ=` symbol | `samples/jcl/CICDBCMP.jcl`, `app/jcl/CBADMCDJ.jcl`, `app/app-transaction-type-db2/jcl/TRANEXTR.jcl` | `AWS.M2.CARDDEMO` |
| Other symbols in `samples/jcl/IMSMQCMP.jcl` | `CICSHLQ`, `IMSHLQ`, `MQHLQ` | `CICSTS`, `IMS`, `MQ` |
| DB2 subsystem | `samples/jcl/CICDBCMP.jcl` (`SET SSID=`), `app/app-transaction-type-db2/jcl/MNTTRDB2.jcl` and `TRANEXTR.jcl` (`DSN SYSTEM(...)`) | `DAZ1` |
| IMS libraries | `app/app-authorization-ims-db2-mq/jcl/*.JCL` | Site names such as `OEMA.IMS.IMSP.SDFSRESL` and `OEM.IMS.IMSP.PSBLIB`; `CBPAUP0J.jcl` uses `IMS.SDFSRESL` instead. |

Three jobs use a misspelled qualifier, `AWS.M2.CARDEMO`: `app/jcl/FTPJCL.JCL`, `app/jcl/INTRDRJ1.JCL` and `app/jcl/INTRDRJ2.JCL`. `app/jcl/TXT2PDF1.JCL` loads TXT2PDF from `AWS.M2.LBD.*`.

### CICS resource definitions

All four CSD files define their resources in one group, `CARDDEMO`.

| CSD file | Resources |
|:--|:--|
| `app/csd/CARDDEMO.CSD` | 8 FILEs, 18 PROGRAMs, 17 MAPSETs, 18 TRANSACTIONs, TDQUEUE `JOBS`, LIBRARY `CARDDLIB` (enabled) and `COM2DOLL` (disabled), both over `AWS.M2.CARDDEMO.LOADLIB`. |
| `app/app-authorization-ims-db2-mq/csd/CRDDEMO2.csd` | 4 PROGRAMs, 2 MAPSETs, 3 TRANSACTIONs, DB2ENTRY `AWS01PLN` (plan `AWS01PLN`), DB2TRAN `CPVDTRAN`. |
| `app/app-transaction-type-db2/csd/CRDDEMOD.csd` | 2 PROGRAMs, 2 MAPSETs, 2 TRANSACTIONs, DB2ENTRY `CARDDEMO` (plan `CARDDEMO`, `THREADLIMIT(1)`), DB2TRAN `CTLITRAN` and `CTTUTRAN`. |
| `app/app-vsam-mq/csd/CRDDEMOM.csd` | 2 PROGRAMs, 2 TRANSACTIONs, LIBRARY `CARDDLIB`. |

Every FILE in `app/csd/CARDDEMO.CSD` uses `RLSACCESS(NO)`. FILE names map to datasets as follows: `ACCTDAT`, `CARDDAT`, `CUSTDAT`, `CCXREF`, `TRANSACT`, `USRSEC` to their `.VSAM.KSDS` clusters, and `CARDAIX`, `CXACAIX` to the card and cross-reference `.VSAM.AIX.PATH` paths. TDQUEUE `JOBS` is an extra-partition output queue on DD `INREADER` with `RECORDSIZE(80)`; `CORPT00C` writes JCL to it to submit jobs.

### CICS transaction IDs

| Transaction | Program | Source of definition |
|:--|:--|:--|
| CC00 | `COSGN00C` | `app/csd/CARDDEMO.CSD` |
| CM00 | `COMEN01C` | `app/csd/CARDDEMO.CSD` |
| CA00 | `COADM01C` | `app/csd/CARDDEMO.CSD` |
| CAVW | `COACTVWC` | `app/csd/CARDDEMO.CSD` |
| CAUP | `COACTUPC` | `app/csd/CARDDEMO.CSD` |
| CCLI | `COCRDLIC` | `app/csd/CARDDEMO.CSD` |
| CCDL | `COCRDSLC` | `app/csd/CARDDEMO.CSD` |
| CCUP | `COCRDUPC` | `app/csd/CARDDEMO.CSD` |
| CT00 | `COTRN00C` | `app/csd/CARDDEMO.CSD` |
| CT01 | `COTRN01C` | `app/csd/CARDDEMO.CSD` |
| CT02 | `COTRN02C` | `app/csd/CARDDEMO.CSD` |
| CB00 | `COBIL00C` | `app/csd/CARDDEMO.CSD` |
| CR00 | `CORPT00C` | `app/csd/CARDDEMO.CSD` |
| CU00 | `COUSR00C` | `app/csd/CARDDEMO.CSD` |
| CU01 | `COUSR01C` | `app/csd/CARDDEMO.CSD` |
| CU02 | `COUSR02C` | `app/csd/CARDDEMO.CSD` |
| CU03 | `COUSR03C` | `app/csd/CARDDEMO.CSD` |
| CDV1 | `COCRDSEC` (no source in the repository) | `app/csd/CARDDEMO.CSD` |
| CP00 | `COPAUA0C` | `app/app-authorization-ims-db2-mq/csd/CRDDEMO2.csd` |
| CPVS | `COPAUS0C` | `app/app-authorization-ims-db2-mq/csd/CRDDEMO2.csd` |
| CPVD | `COPAUS1C` | `app/app-authorization-ims-db2-mq/csd/CRDDEMO2.csd` |
| CTLI | `COTRTLIC` | `app/app-transaction-type-db2/csd/CRDDEMOD.csd` |
| CTTU | `COTRTUPC` | `app/app-transaction-type-db2/csd/CRDDEMOD.csd` |
| CDRD | `CODATE01` | `app/app-vsam-mq/csd/CRDDEMOM.csd` |
| CDRA | `COACCT01` | `app/app-vsam-mq/csd/CRDDEMOM.csd` |

How the online programs use these is covered in [Online CICS layer](systems--online-cics); how to install them is in [Deployment](deployment).

## Key source files

| File | Purpose |
|:--|:--|
| `.env.example` | Documented local overrides and their defaults. |
| `Makefile` | Targets and Makefile variables; reads `.env`. |
| `tools/batch-programs.toml` | Build and dataset manifest. |
| `tests/test-config.toml` | Test naming, retries, timeout and coverage floor. |
| `cobol-lint.json` | Lint paths, syntax check settings and rule thresholds. |
| `.devcontainer/Dockerfile`, `.devcontainer/devcontainer.json`, `tools/apt-packages.txt` | Dev container and CI image. |
| `.github/workflows/ci.yml`, `.github/workflows/release.yml` | CI and release settings. |
| `app/csd/CARDDEMO.CSD` | Base CICS resource definitions. |
