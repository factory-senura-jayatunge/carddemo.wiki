# How to contribute

This section explains how a change gets into CardDemo: where work comes from, what a pull request must contain, and the checks that decide when a change is done. The rules come from `AGENTS.md`, `CONTRIBUTING.md` and the files under `.github/`.

## Pages in this section

| Page | What it covers |
|:--|:--|
| [Development workflow](how-to-contribute--development-workflow) | The edit, lint, build, run, test and check cycle on a workstation or in the dev container. |
| [Testing](how-to-contribute--testing) | The test runner, the oracle, paragraph coverage and how to add a batch test. |
| [Debugging](how-to-contribute--debugging) | Work directories, return codes, abends, `-ftrace` builds and common errors. |
| [Patterns and conventions](how-to-contribute--patterns-and-conventions) | Fixed-format COBOL, naming, error handling and module boundaries. |
| [Tooling](how-to-contribute--tooling) | Every make target and the script behind it, the hooks and the project skills. |

For first-time setup, see [Getting started](overview--getting-started).

## Finding work

Work starts from a GitHub issue. `.github/ISSUE_TEMPLATE/config.yml` sets `blank_issues_enabled: false`, so every issue goes through one of three forms:

| Template | File | Labels it adds | Required fields |
|:--|:--|:--|:--|
| Bug report | `.github/ISSUE_TEMPLATE/bug_report.yml` | `bug`, `needs-triage` | Module, member names, environment, steps, expected and actual result (with abend code, file status, SQLCODE or compiler message ID) |
| Feature request | `.github/ISSUE_TEMPLATE/feature_request.yml` | `enhancement`, `needs-triage` | Module, problem or scenario, proposed change |
| Question | `.github/ISSUE_TEMPLATE/question.yml` | `question`, `needs-triage` | Module, environment, question |

The same `config.yml` adds two contact links: security problems go to the AWS vulnerability reporting page instead of a public issue, and questions about the managed runtime go to the AWS Mainframe Modernization documentation. The bug form also asks how sources were transferred (text, binary or a direct Git checkout), because line endings and code page cause many compile and load failures.

The label set is defined in `.github/labels.yml` and applied by `.github/workflows/label-sync.yml`. Besides the type labels it has priorities `P0` to `P3`, area labels (`area: base-online`, `area: base-batch`, `area: vsam`, `area: db2-trantype`, `area: ims-db2-mq-auth`, `area: vsam-mq`, `area: export-import`, `area: scheduler`, `area: tooling`) and the entry-level labels `good first issue` and `help wanted`. `CONTRIBUTING.md` points newcomers at `help wanted` issues.

`CONTRIBUTING.md` also asks contributors to work against the latest `main`, to check open and recently merged pull requests for the same fix, and to open an issue before any significant piece of work.

## Pull requests

`CONTRIBUTING.md` describes the fork-and-pull flow: fork, change only what the change needs (no mass reformatting), run the local tests, commit with clear messages, open the pull request and follow up on CI failures.

Every pull request uses `.github/pull_request_template.md`, which has these sections:

- **Description**, with the issue it fixes (for example `Fixes #64`).
- **Module**: base application, one of the three optional modules, data export/import and scheduler, or scripts/build/CI/docs only.
- **Affected members**: a table of changed programs, copybooks, BMS maps, JCL/PROC/control cards, CSD definitions, DB2 DDL/DCL and IMS DBD/PSB, and sample data. A copybook change must list every program that copies it and confirm record lengths still match the dataset definitions. The "Used by programs" rows in `docs/inventory.md` give that list.
- **Testing done**: lint, build (local GnuCOBOL or a mainframe or rehosting runtime), automated tests, and manual runs of the affected transactions or jobs.
- **Data handling**: no real customer data or secrets, and no new `DISPLAY` or report output of sensitive fields (see [Security](security)).
- **Context** for reviewers.

Reviewers come from `.github/CODEOWNERS`:

| Path | Owners |
|:--|:--|
| everything (`*`) | @snjarao, @arunkse, @kshiabhi |
| `/app/app-authorization-ims-db2-mq/`, `/app/app-transaction-type-db2/`, `/app/app-vsam-mq/`, `/app/scheduler/` | @arunkse, @snjarao |
| `/.github/` | @snjarao, @arunkse |

CI runs on every pull request: the `lint`, `docs-check` and `build-and-test` jobs in `.github/workflows/ci.yml` run the same make targets as a local `make check`. See [CI and release](systems--ci-and-release).

## Definition of done

`AGENTS.md` defines done as `make check` ending with the line `make check: OK`. `tools/check.py` runs `lint`, `docs-check`, `agents-md-check`, `build` and `test` in order, runs every step even after one fails, and prints a summary. A step whose tool is missing prints `NOT PRESENT:` and counts as "not run", which also fails the check.

On top of that gate:

1. **Tests for behaviour changes.** A change to what a batch program does comes with a test in `tests/` (the `add-batch-test` skill in `.factory/skills/add-batch-test/SKILL.md`). The full run fails below 85% paragraph coverage, set by `min_percent` in `tests/test-config.toml`. See [Testing](how-to-contribute--testing).
2. **No new lint findings.** Fix the cause. Never add findings to `cobol-lint-baseline.json` to get a change through; the baseline may only shrink (the `fix-lint-finding` skill in `.factory/skills/fix-lint-finding/SKILL.md`). See [COBOL linter](systems--cobol-linter).
3. **Inventory.** Adding, removing or renaming a program, copybook, mapset, CSD definition or JCL job means running `python3 scripts/gen_inventory.py` and committing `docs/inventory.md` with the change. `make docs-check` fails otherwise.
4. **AGENTS.md.** A change to a command, target, script or path that `AGENTS.md` mentions updates `AGENTS.md` too, and `python3 scripts/check_agents_md.py` must pass. See [Docs automation](systems--docs-automation).
5. **Build manifest.** Every COBOL source under `app/` appears in `tools/batch-programs.toml`, either as a `[[program]]` or in an `[[exclude]]` with the reason. `make list` prints the unclassified ones and `tests/unit/test_manifest.py` fails on them. See [Build and manifest](systems--local-toolchain--build-and-manifest).

Generated files are never edited by hand: `docs/inventory.md`, `CHANGELOG.md` (`make changelog`), `cobol-lint-baseline.json` (`python3 scripts/cobol_lint.py baseline`) and everything under `build/` and `dist/`.

## Commit conventions

From the Conventions section of `AGENTS.md`:

- Imperative subject line, for example `Add agent-readiness tooling: lint, build, tests, CI, docs`.
- A body that says why the change was made.
- One logical change per commit.
- Commits made by an AI agent carry a `Co-authored-by:` trailer. The tooling commit b5e0139 ends with `Co-authored-by: factory-droid[bot] <138933559+factory-droid[bot]@users.noreply.github.com>`.

`tools/changelog.py` sorts commits into changelog sections by their Conventional Commits type (`fix(batch): ...`) or, for plain subjects, by the first word (`Add ...`, `Fix ...`), so a clear first word puts the commit in the right section of `CHANGELOG.md`.

## Licensing and conduct

The project follows the Amazon Open Source Code of Conduct (`CODE_OF_CONDUCT.md`). `CONTRIBUTING.md` says maintainers will ask you to confirm the licensing of your contribution under `LICENSE`.
