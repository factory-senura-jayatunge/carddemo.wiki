# Getting started

This page takes you from a fresh clone to a built toolchain, one batch job run on the sample data, and a green `make check`. Only the batch programs run on a workstation. To run the whole application, CICS screens included, you need a mainframe; see [Deployment](deployment).

## Prerequisites

| Tool | Version | Why |
|:--|:--|:--|
| GnuCOBOL (`cobc`) | 3.2, built with Berkeley DB | Compiles the batch programs. BDB provides INDEXED files, which stand in for VSAM KSDS. |
| Python | 3.11 or newer, standard library only | `tools/carddemo.py`, the tests and the linter. They read TOML with `tomllib`, which arrived in 3.11. |
| GNU make | any | The entry points in `Makefile`. |
| git | any | History-based tools such as `tools/changelog.py`. |

`make check-toolchain` checks all of them and prints one line:

```text
cobc 3.2.0 (required 3.2.x), indexed handler BDB, python 3.14.7: OK
```

The version pins live in `tools/batch-programs.toml` (`[toolchain]`). On macOS, `brew install gnucobol` gives a 3.2 build with BDB. On Debian or Ubuntu, install the packages in `tools/apt-packages.txt` (`gnucobol3=3.2-3` and friends).

### Dev container

If you don't want to install anything, open the repository in the dev container. `.devcontainer/devcontainer.json` builds `.devcontainer/Dockerfile`, a pinned Debian 13 (trixie) image with the packages from `tools/apt-packages.txt`. It mounts the clone at `/workspace` and runs `make check-toolchain` after creation. CI runs the COBOL steps in the same image, so a run there behaves like a run in CI. See [CI and release](systems--ci-and-release).

## First run

```sh
git clone https://github.com/factory-senura-jayatunge/carddemo.git
cd carddemo
git config core.hooksPath .githooks   # once per clone: lint staged COBOL before each commit
make check-toolchain
make build                            # 14 programs, shims, PARMRUN and KSDS utilities into build/release
make run-batch PROGRAM=POSTTRAN       # post the sample day's transactions
```

`make build` compiles only the programs that `make list` shows as built. The online CICS programs and the three optional modules are excluded, and `make list` prints each excluded file with the reason. The flags come from `tools/batch-programs.toml`: `-std=ibm -fsign=EBCDIC -ftab-width=4`. The build is incremental, so a second `make build` only recompiles what changed.

`make run-batch` copies the ASCII sample data from `app/data/ASCII/` into a fresh scratch directory, `build/run/POSTTRAN/`, and runs the job with the DD names from `app/jcl/POSTTRAN.jcl`. The end of the output looks like this:

```text
TRANSACTIONS PROCESSED :000000300
TRANSACTIONS REJECTED  :000000038
END OF EXECUTION OF PROGRAM CBTRN02C
---- POSTTRAN / CBTRN02C RETURN-CODE 4 (max accepted 4) in 0.17s ----
  TRANFILE     262 records  TRANSACT.ksds
  DALYREJS      38 records  POSTTRAN.DALYREJS.ps
  reject reason 0102 OVERLIMIT TRANSACTION: 38

RESULT OK: CBTRN02C RETURN-CODE=4
```

Return code 4 is expected: POSTTRAN sets it when any transaction is rejected, and the job definition accepts up to 4. Before the summary, the program prints one `TCATBAL record not found ... Creating.` line for each new category balance record. [Transaction posting](features--transaction-posting) explains the reject reasons.

`make jobs` lists the runnable jobs and their DD mappings: READACCT, READCARD, READXREF, READCUST, POSTTRAN, TRANVALD, INTCALC, TRANREPT, CBEXPORT, CBIMPORT and WAITSTEP. Some jobs run their upstream job first: TRANREPT and CBEXPORT run POSTTRAN, and CBIMPORT runs CBEXPORT. The `run-batch-job` skill (`.factory/skills/run-batch-job/SKILL.md`) explains how to read each job's outputs. [Job emulation](systems--local-toolchain--job-emulation) describes how the runner maps JCL DDs to files.

## Tests and the full gate

```sh
make test                                       # unit + integration, enforces 85% paragraph coverage
make test-integration TEST_ARGS="-k posttran"   # just the tests whose id contains "posttran"
make check                                      # lint, docs-check, agents-md-check, build, test
```

On a laptop the full suite takes a few seconds: 114 tests, 87.9% paragraph coverage (189 of 215 program entries and paragraphs). `make check` runs every step even after one fails, and ends with a summary:

```text
check summary:
  lint             ok          5.3s
  docs-check       ok          0.2s
  agents-md-check  ok          1.6s
  build            ok          0.8s
  test             ok          4.2s  TESTS: 114 run, 114 passed, ...
make check: OK
```

`make check: OK` is the definition of done for every change. See [How to contribute](how-to-contribute) and [Testing](how-to-contribute--testing).

## Changing defaults

Copy `.env.example` to `.env` (git-ignored); the root `Makefile` reads it. The most useful settings are:

| Variable | Default | Effect |
|:--|:--|:--|
| `CARDDEMO_BUSINESS_DATE` | `2022-07-06` | The date the programs see (`COB_CURRENT_DATE`). The tests assume the default. |
| `CARDDEMO_BUILD_DIR` | `build` | Where build output and job directories go. |
| `CARDDEMO_DATA_DIR` | `app/data/ASCII` | The sample data that each run starts from. |
| `CARDDEMO_TEST_SEED` | `0` (new seed each run) | Repeats a test order. The seed is printed at the start of each run. |
| `CARDDEMO_TEST_TIMEOUT` | `120` | Seconds allowed per COBOL program run. |

[Configuration](reference--configuration) lists every setting.

## What you can't run locally

| Part | Why not | What you get instead |
|:--|:--|:--|
| Online CICS programs (`app/cbl/CO*.cbl`) | No CICS translator or region | Lint, including the module-boundary rules, and the cross-reference in `docs/inventory.md` |
| CBSTM03A (CREASTMT) | Reads z/OS control blocks from address 0 | Compiles. Its subroutine CBSTM03B is unit-tested. |
| Optional DB2, IMS and MQ modules | No precompilers or subsystems | Lint only |
| JCL utilities (IDCAMS, SORT, SDSF, IEBGENER) | JCL is not executed | Each runnable job is emulated in `tools/carddemo.py` |

## Next steps

- [Architecture](overview--architecture) for how the parts fit together
- [Development workflow](how-to-contribute--development-workflow) for the edit, lint, build and test loop
- [Debugging](how-to-contribute--debugging) when a job ends with an unexpected return code
- [Glossary](overview--glossary) for mainframe terms
