# Development workflow

A change to CardDemo goes through the same loop every time: edit a fixed-format source, lint it, build, run the affected job, test, and finish with `make check`. This page walks through that loop and the setup it needs; the commands come from `AGENTS.md`, the `Makefile` and the project skills in `.factory/skills/`.

## The cycle

```mermaid
graph TD
    A["Clone and enable hooks"] --> B["Edit fixed-format source"]
    B --> C["Lint changed files"]
    C --> D["make build"]
    D --> E["make run-batch PROGRAM=JOB"]
    E --> F["Add or update a test"]
    F --> G["make test-integration TEST_ARGS=-k ..."]
    G --> H["Regenerate inventory if members changed"]
    H --> I["make check"]
    I -->|"make check: OK"| J["Commit (pre-commit lint) and open PR"]
    I -->|FAILED| B
```

## 1. Set up once

Clone the repository, then pick one of two environments.

**Local toolchain.** You need GnuCOBOL 3.2 built with an INDEXED file handler (Berkeley DB, LMDB or VBISAM), Python 3.11 or newer and GNU make. Check them:

```sh
make check-toolchain
```

It prints one line such as `cobc 3.2.0 (required 3.2.x), indexed handler BDB, python 3.14.7: OK`, or an error naming what is missing (see [Debugging](how-to-contribute--debugging#toolchain-errors)).

**Dev container.** `.devcontainer/devcontainer.json` builds `.devcontainer/Dockerfile`, a pinned Debian 13 (trixie) image that installs the packages in `tools/apt-packages.txt` (`gnucobol3=3.2-3`, `python3`, `make`, `git`, `ca-certificates`). It mounts the checkout at `/workspace`, runs as user `dev` and runs `make check-toolchain` after creation. CI builds the same image and runs the COBOL steps inside it through `tools/ci-run.sh`, so a pass in the container matches CI.

**Local overrides.** Copy `.env.example` to `.env` (git-ignored by `.gitignore`); the `Makefile` reads it with `-include .env` and exports every value. The variables, all commented out with their defaults:

| Variable | Default | Effect |
|:--|:--|:--|
| `PYTHON` | `python3` | Interpreter for the tools |
| `COBC` | `cobc` | Compiler, if the one on `PATH` is not 3.2 |
| `CARDDEMO_BUSINESS_DATE` | `2022-07-06` | Date the programs see; `now` uses the clock. Tests assume the default. |
| `CARDDEMO_BUILD_DIR` | `build` | Build output and job work directories |
| `CARDDEMO_DATA_DIR` | `app/data/ASCII` | Sample data files |
| `PROGRAM` | `CBTRN02C` | Default job for `make run-batch` |
| `CARDDEMO_TEST_JOBS`, `CARDDEMO_TEST_RETRIES`, `CARDDEMO_TEST_SEED`, `CARDDEMO_TEST_TIMEOUT`, `CARDDEMO_COVERAGE_MIN`, `CARDDEMO_FAIL_ON_FLAKY` | see [Testing](how-to-contribute--testing#configuration) | Test runner settings |
| `TEST_ARGS`, `LINT_ARGS` | empty | Extra arguments for `tests/run_tests.py` and `scripts/lint.sh` |

`.env.example` warns that make keeps the spaces before a trailing comment in a value, so comments go on their own lines.

**Pre-commit hook.** Enable it once per clone:

```sh
git config core.hooksPath .githooks
```

`.githooks/pre-commit` runs `python3 scripts/cobol_lint.py check --staged --allow-missing-cobc --quiet-clean`. It lints the staged COBOL, copybook and JCL files, runs the cobc syntax check on staged programs and on programs that copy a staged copybook, and rejects staged files over the large-file limit. Only findings missing from `cobol-lint-baseline.json` block the commit. The hook reads the working-tree copy of each staged file, so stage whole files (or stash unstaged edits). `--allow-missing-cobc` turns a missing cobc into a warning, so the hook still works on a machine without GnuCOBOL; CI then runs the syntax check.

## 2. Edit

CardDemo sources are fixed format: columns 1-6 sequence number, column 7 indicator, columns 8-72 code, 73-80 ignored. New and changed lines use LF endings, no tabs and nothing past column 72. Naming, prefixes and module boundaries are covered in [Patterns and conventions](how-to-contribute--patterns-and-conventions).

Before changing a copybook in `app/cpy/`, read its "Used by programs" row in `docs/inventory.md`; record layouts are shared by many programs, and the pull request template asks you to list them.

To fix layout problems in a file you are already changing:

```sh
python3 scripts/cobol_lint.py fix app/cbl/CBACT02C.cbl --check   # preview
python3 scripts/cobol_lint.py fix app/cbl/CBACT02C.cbl
```

`fix` rewrites the whole file (CRLF to LF, tabs, trailing whitespace, final newline). `AGENTS.md` says to run it only on files you are changing anyway, never on whole directories, so diffs stay reviewable.

## 3. Lint

```sh
python3 scripts/cobol_lint.py check app/cbl/CBACT02C.cbl   # one file
scripts/lint.sh                                            # whole repository
```

New findings print as `path:line: severity [rule-id] message`, then a per-rule table of total, baselined and new counts. On the snapshot the full run takes about 0.5 seconds and reports 2,626 findings, all baselined. The [COBOL linter](systems--cobol-linter) page explains the rules and the baseline; the `fix-lint-finding` skill (`.factory/skills/fix-lint-finding/SKILL.md`) is the step-by-step procedure, including the check that the baseline only shrank.

## 4. Build and run

```sh
make build                          # build/release
make run-batch PROGRAM=POSTTRAN     # build, then run on fresh sample data
```

`make build` is incremental; a full build of the 30 units (14 programs, 4 shims, 1 driver, 11 KSDS utilities) took 0.8 seconds on a 10-core machine. `make run-batch` clears `build/run/<JOB>`, loads the ASCII sample data, runs the job and any job it depends on, and prints the SYSOUT, the return code, the output record counts and `RESULT OK` or `RESULT FAILED`. You can name a job (`POSTTRAN`) or its program (`CBTRN02C`); `make jobs` lists them. The `run-batch-job` skill (`.factory/skills/run-batch-job/SKILL.md`) covers reading the outputs, and [Job emulation](systems--local-toolchain--job-emulation) explains how DDs become files.

To keep a run apart from the default directory:

```sh
python3 tools/carddemo.py run POSTTRAN --workdir /tmp/posttran-run
```

## 5. Test

Add a test for any behaviour change (the `add-batch-test` skill), run just that test, then the full suite:

```sh
make test-integration TEST_ARGS="-k posttran"
make test
```

`test-unit` and `test-integration` never apply the coverage minimum, so a filtered run passes or fails on the selected tests alone. See [Testing](how-to-contribute--testing).

## 6. Regenerate generated files

| When | Command | File |
|:--|:--|:--|
| A program, copybook, mapset, CSD definition or JCL job was added, removed or renamed | `python3 scripts/gen_inventory.py` | `docs/inventory.md` |
| A command, target, script or path in `AGENTS.md` changed | edit `AGENTS.md`, then `python3 scripts/check_agents_md.py` | `AGENTS.md` |
| Lint findings were fixed and `note: N baseline entries no longer occur` appeared | `python3 scripts/cobol_lint.py baseline` | `cobol-lint-baseline.json` |
| Preparing a release | `make changelog` | `CHANGELOG.md` |

## 7. Check, commit, open the pull request

```sh
make check
```

It runs `lint`, `docs-check`, `agents-md-check`, `build` and `test`, keeps going after a failure, and ends with a summary and either `make check: OK` or `make check: FAILED (failed: ...; not run: ...)`. Only `make check: OK` counts as done.

Then commit (the pre-commit hook lints the staged files) with an imperative subject and a body that says why, add a `Co-authored-by:` trailer if an AI agent made the change, and open the pull request with the template. Bypassing the hook with `git commit --no-verify` only moves the failure to CI. The pull request rules are in [How to contribute](how-to-contribute#pull-requests).
