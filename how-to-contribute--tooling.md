# Tooling

Every developer task in CardDemo has a make target, and every target is a thin wrapper over one Python or shell tool in `tools/`, `tests/` or `scripts/`. This page maps the targets to those tools and lists the hooks, skills and helper scripts; the systems pages explain how each tool works inside.

## Make targets

The root `Makefile` includes `.env` if present (`-include .env`) and exports its values. `make` with no target runs `help`, which prints every target that has a `## ` comment.

| Target | Runs | Details |
|:--|:--|:--|
| `make help` | `awk` over the `Makefile` | Lists targets with their help text |
| `make check-toolchain` | `python3 tools/carddemo.py check-toolchain` | cobc 3.2 with an INDEXED handler, Python 3.11+ |
| `make build` | `python3 tools/carddemo.py build` | Incremental build into `build/release` |
| `make build-trace` | `python3 tools/carddemo.py build --variant trace` | Same with `-ftrace` into `build/trace` |
| `make run-batch PROGRAM=<job>` | `build`, then `python3 tools/carddemo.py run --no-build <job>` | Default `PROGRAM` is `CBTRN02C` |
| `make jobs` | `python3 tools/carddemo.py jobs` | Runnable jobs with program, JCL, PARM, prerequisites and DDs |
| `make list` | `python3 tools/carddemo.py list` | Built and excluded sources; exits 1 on an unclassified source |
| `make test` | `python3 tests/run_tests.py $(TEST_ARGS)` | Both suites; coverage minimum on a full run |
| `make coverage` | the same, then prints `coverage report: build/test-results/coverage.json` | |
| `make test-unit` | `python3 tests/run_tests.py --suite unit --coverage-min 0` | No coverage minimum |
| `make test-integration` | `python3 tests/run_tests.py --suite integration --coverage-min 0` | No coverage minimum |
| `make lint` | `sh scripts/lint.sh $(LINT_ARGS)`, then `python3 -m unittest discover -s scripts/tests` | Lint rules, cobc syntax check, linter tests |
| `make docs-check` | `python3 scripts/gen_inventory.py --check` | Fails when `docs/inventory.md` is stale |
| `make agents-md-check` | `python3 scripts/check_agents_md.py` | Commands and paths in `AGENTS.md` and the skills |
| `make check` | `python3 tools/check.py lint docs-check agents-md-check build test` | The single gate; ends with `make check: OK` |
| `make package VERSION=v1.0.0` | `build`, then `python3 tools/package_release.py $(VERSION)` | Archive and `SHA256SUMS` in `dist/` |
| `make changelog` | `python3 tools/changelog.py` | Rewrites `CHANGELOG.md` |
| `make clean` | `rm -rf build dist` | |

Variables the `Makefile` reads: `PYTHON` (default `python3`), `PROGRAM`, `TEST_ARGS`, `LINT_ARGS` and `VERSION`. The `lint` and `docs-check` targets first check that `scripts/lint.sh`, `scripts/tests` and `scripts/gen_inventory.py` exist and otherwise print `NOT PRESENT: ...` and fail; `tools/check.py` reports such a step as "not run" rather than passed. The guard dates from when the lint and docs work arrived on separate branches; all three files are present on this branch.

## Direct commands

`AGENTS.md` lists the tool calls behind the targets, useful when you need options make does not pass:

| Command | Use |
|:--|:--|
| `python3 tools/carddemo.py run POSTTRAN --workdir DIR` | Run a job in another directory, without the build step |
| `python3 tests/run_tests.py --suite unit --coverage-min 0 -k TEXT --seed N -j N` | Runner options (see [Testing](how-to-contribute--testing#running-tests)) |
| `scripts/lint.sh --no-baseline` | Every finding, including baselined ones |
| `python3 scripts/cobol_lint.py check [--rule ID] FILE...` | Lint selected files or rules |
| `python3 scripts/cobol_lint.py fix FILE... [--check]` | Mechanical fixes on files you are changing |
| `python3 scripts/cobol_lint.py rules` / `report` / `baseline` | Rule list, findings report, baseline rewrite |
| `python3 scripts/gen_inventory.py [--check]` | Regenerate or check `docs/inventory.md` |
| `python3 scripts/check_agents_md.py [FILE...]` | Check `AGENTS.md`, the skills, or given Markdown files |
| `python3 tools/changelog.py --stdout` / `--notes vX.Y.Z` | Print the changelog or one release's notes |

## How the gate is assembled

```mermaid
graph LR
    A["make check"] --> B["tools/check.py"]
    B --> C["make lint"]
    B --> D["make docs-check"]
    B --> E["make agents-md-check"]
    B --> F["make build"]
    B --> G["make test"]
    C --> H["scripts/cobol_lint.py"]
    D --> I["scripts/gen_inventory.py"]
    E --> J["scripts/check_agents_md.py"]
    F --> K["tools/carddemo.py"]
    G --> L["tests/run_tests.py"]
```

`tools/check.py` runs each target as a subprocess with `make --no-print-directory`, streams its output, and keeps going after a failure. The summary has one line per step (status `ok`, `FAILED` or `not run`, seconds, and for the test step its `TESTS:` and `COVERAGE:` lines) and exits 0 only when every step passed. CI runs the same targets in separate jobs; see [CI and release](systems--ci-and-release).

## Git hooks

`.githooks/pre-commit` is the only hook. Enable it once per clone with `git config core.hooksPath .githooks`. It runs `python3 scripts/cobol_lint.py check --staged --allow-missing-cobc --quiet-clean`: lint plus the cobc syntax check on the staged files and on programs that copy a staged copybook, a large-file check, and silence when nothing new is found. It reads the working-tree copy of each staged file, so stage whole files. `git commit --no-verify` skips it, but CI runs the same checks. Details are in [COBOL linter](systems--cobol-linter#pre-commit-hook).

## Project skills

Three skills in `.factory/skills/` give AI agents (and people) step-by-step procedures. `scripts/check_agents_md.py` checks every command and path in them, so they fail the gate when they go stale.

| Skill | File | Use it for |
|:--|:--|:--|
| `run-batch-job` | `.factory/skills/run-batch-job/SKILL.md` | Run one job on fresh data and read its counts, return code, outputs and rejects |
| `add-batch-test` | `.factory/skills/add-batch-test/SKILL.md` | Add a test for a changed batch program and keep coverage above the minimum |
| `fix-lint-finding` | `.factory/skills/fix-lint-finding/SKILL.md` | Fix and verify a lint finding and keep the baseline shrink-only |

Each skill also has `evals/trigger-tests.yaml` with prompts that should and should not activate it; see [Docs automation](systems--docs-automation#skill-trigger-evals).

## tools/

| File | Purpose |
|:--|:--|
| `tools/carddemo.py` | Build, run, list and jobs for the local batch toolchain |
| `tools/batch-programs.toml` | Build manifest: toolchain, cobc flags, programs, shims, driver, excludes, datasets |
| `tools/shims/CEE3ABD.cbl`, `CEEDAYS.cbl`, `COBDATFT.cbl`, `MVSWAIT.cbl` | COBOL stand-ins for LE services and assembler routines |
| `tools/drivers/PARMRUN.cbl` | Passes a JCL `PARM` to a CALLed program (CBACT04C) |
| `tools/templates/repro.cbl.in` | Template for the generated KSDS load/unload utilities |
| `tools/check.py` | The `make check` aggregate and summary |
| `tools/ci-run.sh` | Runs a command in the dev container image (`carddemo-dev:ci` by default) with the caller's uid |
| `tools/ci_summary.py` | Markdown job summary from `build/test-results` |
| `tools/changelog.py` | `CHANGELOG.md` and release notes from git history |
| `tools/package_release.py` | Reproducible release archive with `SHA256SUMS` |
| `tools/apt-packages.txt` | Debian packages for the dev container (`gnucobol3=3.2-3`, `python3`, `make`, `git`, `ca-certificates`) |

The first five are explained in [Local toolchain](systems--local-toolchain); the rest in [CI and release](systems--ci-and-release) and [Docs automation](systems--docs-automation).

## scripts/

| File | Purpose | Used locally |
|:--|:--|:--|
| `scripts/cobol_lint.py`, `scripts/lint.sh` | Linter and its wrapper | yes |
| `scripts/tests/test_cobol_lint.py` | Linter tests | yes, by `make lint` |
| `scripts/gen_inventory.py` | Generates `docs/inventory.md` | yes |
| `scripts/check_agents_md.py` | Checks `AGENTS.md` and the skills | yes |
| `scripts/remote_compile.sh`, `remote_refresh.sh`, `remote_submit.sh`, `run_full_batch.sh`, `run_interest_calc.sh`, `run_posting.sh`, `upld_module.sh`, `scripts/compile_batch.jcl.template` | Drive a real mainframe through an FTP tunnel | no |
| `scripts/local_compile.sh`, `git-addSrcVersionInfo.sh`, `pad.awk`, `scripts/markers/` | Legacy helpers | no |

The mainframe scripts are covered in [Deployment](deployment).

## Dev container

`.devcontainer/devcontainer.json` and `.devcontainer/Dockerfile` build the Debian 13 image with the packages above, run as user `dev` in `/workspace`, and run `make check-toolchain` on creation; the image's default command is `make check`. `tests/unit/test_dev_environment.py` keeps the container, `tools/apt-packages.txt` and `.env.example` consistent with the build. See [Development workflow](how-to-contribute--development-workflow#1-set-up-once).
