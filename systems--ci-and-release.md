# CI and release

Active contributors: factory-senura-jayatunge, Sanjay Rao, Arunkumar Selvam

CardDemo's GitHub Actions run the same make targets a contributor runs locally: `ci.yml` runs lint, the docs checks and the build and tests on every push to `main` and every pull request, and `release.yml` turns a `v*` tag into a GitHub release with a reproducible archive, checksums and notes from the git history. COBOL steps run inside the dev container image, so CI uses the same GnuCOBOL 3.2 as local development.

## Purpose

The definition of done in AGENTS.md is `make check` ending with `make check: OK`. CI splits that gate into parallel jobs, publishes a readable test summary on the job page, and keeps the test results as an artifact. The release workflow reruns the full gate before it packages anything. Supporting workflows sync the label taxonomy and check AGENTS.md, and Dependabot keeps the pinned actions and the dev container base image current.

## Directory layout

```text
.github/
  workflows/
    ci.yml              # lint, docs-check, build-and-test
    release.yml         # release-build, publish (on v* tags)
    label-sync.yml      # .github/labels.yml -> repository labels
    agents-md.yml       # scripts/check_agents_md.py (see Docs automation)
  labels.yml            # label taxonomy
  dependabot.yml        # github-actions and docker updates
.devcontainer/Dockerfile # image used by every COBOL step
tools/
  ci-run.sh             # docker run wrapper for the dev container image
  ci_summary.py         # Markdown test summary for $GITHUB_STEP_SUMMARY
  check.py              # the make check runner and summary
  package_release.py    # dist/ archive + SHA256SUMS
tests/unit/
  test_workflows.py  test_ci_summary.py  test_package_release.py
  test_check_tool.py test_changelog.py
```

## Key abstractions

| Name | File path | Description |
|:--|:--|:--|
| `lint`, `docs-check`, `build-and-test` jobs | `.github/workflows/ci.yml` | The three CI jobs; they run in parallel with no `needs`. |
| `release-build`, `publish` jobs | `.github/workflows/release.yml` | Full check plus packaging, then a separate job with write permission that creates the release. |
| `tools/ci-run.sh` | `tools/ci-run.sh` | Runs a command in `carddemo-dev:ci` (override with `CARDDEMO_IMAGE`) with the checkout mounted at `/workspace`. |
| `Step`, `summary()` | `tools/check.py` | One make target's exit code, time and output, and the final table. |
| `render()` | `tools/ci_summary.py` | Builds the CI job summary from `build/test-results`. |
| `package()` | `tools/package_release.py` | Writes the deterministic `.tar.gz` and updates `SHA256SUMS`. |

## How it works

### CI workflow

```mermaid
graph TD
  EV["push to main / pull_request / workflow_dispatch"] --> L["lint"]
  EV --> D["docs-check"]
  EV --> B["build-and-test"]
  L --> IMG1["buildx: build .devcontainer/Dockerfile (gha cache)"]
  IMG1 --> ML["tools/ci-run.sh make lint"]
  D --> MD["make docs-check"]
  MD --> MA["make agents-md-check"]
  B --> IMG2["buildx: build .devcontainer/Dockerfile (gha cache)"]
  IMG2 --> T["ci-run.sh: check-toolchain, build, test"]
  T --> S["tools/ci_summary.py to step summary"]
  T --> A["upload test-results artifact"]
```

`ci.yml` has `permissions: contents: read` and a concurrency group per workflow and ref with `cancel-in-progress: true`, so a new push cancels the older run on the same branch.

| Job | Timeout | Steps |
|:--|:--|:--|
| `lint` | 15 min | Checkout, `docker/setup-buildx-action`, `docker/build-push-action` building `.devcontainer/Dockerfile` as `carddemo-dev:ci` with `load: true` and the GitHub Actions cache (`cache-from`/`cache-to: type=gha,scope=devcontainer`, `mode=max`), then `tools/ci-run.sh make lint`. See [COBOL linter](systems--cobol-linter). |
| `docs-check` | 10 min | Checkout, `make docs-check`, `make agents-md-check`. Runs on the runner directly, because both need only Python, make and git. See [Docs automation](systems--docs-automation). |
| `build-and-test` | 30 min | The same image build, then `tools/ci-run.sh make check-toolchain`, `make build` and `make test` (unit and integration with the coverage minimum). Two steps run unless the run was cancelled, even after a failure: `python3 tools/ci_summary.py >> "$GITHUB_STEP_SUMMARY"` and `actions/upload-artifact` of `build/test-results/` as `test-results` (`if-no-files-found: error`, 14-day retention). |

Both image-building jobs use the same cache scope, so whichever builds first warms the cache for the other. `tools/ci-run.sh` runs `docker run --rm` as the caller's uid and gid with `HOME=/tmp`, so `build/` and `dist/` stay owned by the runner user, and passes through `CI`, `CARDDEMO_TEST_SEED`, `CARDDEMO_FAIL_ON_FLAKY` and `SOURCE_DATE_EPOCH`.

`tools/ci_summary.py` reads `summary.json`, `coverage.json` and `timings.json` from `build/test-results` (written by `tests/run_tests.py`; see [Testing](how-to-contribute--testing)). It prints a pass or FAILED heading, a counts table (tests, passed, failed, skipped, flaky, coverage and minimum, build and test seconds), the seed and worker count, paragraph coverage per program, any failed or flaky tests, and the ten slowest tests. A run fails the heading when any test failed, or when coverage is below the minimum and the minimum was enforced. If any of the three files is missing it prints "no results" and exits 1, so a test step that never finished is visible.

### make check

`make check` runs `python3 tools/check.py lint docs-check agents-md-check build test`. `tools/check.py` runs each target with `make --no-print-directory`, streams its output, and keeps going after a failure. A step whose output has a line starting with `NOT PRESENT:` is "not run" and counts as a failure, which is how the Makefile reports a missing lint or inventory tool. The summary lists each step's status, seconds and detail (the `TESTS:` and `COVERAGE:` lines from the test runner, or the exit code), then `make check: OK` or `make check: FAILED (failed: ...; not run: ...)`. It exits 2 with no targets.

CI runs the same targets as separate jobs; `tests/unit/test_workflows.py` checks that every target `make check` runs appears in `ci.yml` as `make <target>`.

### Release workflow

```mermaid
sequenceDiagram
  participant Dev as Maintainer
  participant GH as GitHub
  participant RB as release-build
  participant PB as publish
  Dev->>GH: push tag v1.2.3
  GH->>RB: start with read permission and full history
  RB->>RB: build dev container image
  RB->>RB: ci-run.sh make check
  RB->>RB: ci_summary.py to step summary
  RB->>RB: make package VERSION=tag, SOURCE_DATE_EPOCH from last commit
  RB->>RB: changelog.py --notes tag to dist/RELEASE_NOTES.md
  RB->>GH: upload artifact "release" (dist/)
  GH->>PB: start with write permission
  PB->>GH: download artifact, gh release create --verify-tag
```

`release.yml` triggers on tags matching `v[0-9]+.[0-9]+.[0-9]+*`. Its concurrency group is per ref with `cancel-in-progress: false`, so a release is never cancelled halfway. The checkout uses `fetch-depth: 0` so `tools/changelog.py` sees tags and history. Only the `publish` job has `contents: write`; it runs `gh release create "$GITHUB_REF_NAME" --verify-tag --title ... --notes-file dist/RELEASE_NOTES.md dist/*.tar.gz dist/SHA256SUMS`.

`make package VERSION=v1.0.0` depends on `make build` and runs `tools/package_release.py`. The version must look like `v1.2.3` (optional pre-release suffix) and `build/release/bin/` must exist. The archive `dist/carddemo-batch-<version>-<os>-<arch>.tar.gz` holds `bin/`, `lib/` and `tools/` from `build/release`, the four test-result files when `build/test-results/summary.json` exists, and `BUILDINFO.json` (version, commit, `cobc --version` first line, platform, and the cobc flags from `build/release/build-flags.json` with the repository path stripped). Entries are sorted and written with uid and gid 0, empty owner names and `SOURCE_DATE_EPOCH` (default 0) as mtime, and the gzip header uses the same mtime, so the same build gives a byte-identical archive. `SHA256SUMS` is updated in place: an older line for the same archive name is replaced and the lines are sorted by file name. The binaries link libcob dynamically and need the GnuCOBOL 3.2 runtime, for example the dev container. Release packages from the deployment side are covered on [Deployment](deployment).

### Labels and Dependabot

`label-sync.yml` runs `crazy-max/ghaction-github-labeler` with `.github/labels.yml` on pushes to `main` and pull requests that change either file. On pull requests it is a dry run that only reports changes, and `skip-delete: true` keeps labels that exist on GitHub but not in the file. The job has `issues: write`. `.github/labels.yml` defines type labels (the GitHub defaults plus `type: typo`, `type: build`, `type: data`, `dependencies`, `security`), priorities `P0` to `P3`, area labels for each part of the application (`area: base-online`, `area: base-batch`, `area: vsam`, the three optional modules, `area: export-import`, `area: scheduler`, `area: tooling`) and triage labels such as `needs-triage`.

`.github/dependabot.yml` checks two ecosystems weekly, each grouped into one pull request with a 7-day cooldown after an upstream release, labelled `dependencies` and `area: tooling`: `github-actions` at `/` (commit prefix `ci`) and `docker` at `/.devcontainer` (commit prefix `build`).

### Pinned actions

Every `uses:` line pins a 40-character commit SHA followed by a `# vX.Y.Z` comment, for example `actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1`. Actions in use: `actions/checkout` v7.0.1, `docker/setup-buildx-action` v4.4.1, `docker/build-push-action` v7.4.0, `actions/upload-artifact` v7.0.2, `actions/download-artifact` v8.0.2 and `crazy-max/ghaction-github-labeler` v6.0.0. `tests/unit/test_workflows.py` enforces the format and that one action uses the same pin in every workflow.

## Integration points

- Every make target used here is described on the [Tooling](how-to-contribute--tooling) page; the dev container and the build are on [Local toolchain](systems--local-toolchain).
- Environment variables and the `.env` file that the Makefile reads are on [Configuration](reference--configuration).
- `.github/CODEOWNERS` assigns `.github/` to `@snjarao @arunkse`.

## Tests

All run as part of `make test` (unit suite):

| Test | What it checks |
|:--|:--|
| `tests/unit/test_workflows.py` | Actions pinned to a SHA with a version comment; the same pin everywhere; job ids are exactly `lint`, `docs-check`, `build-and-test` in `ci.yml` and `release-build`, `publish` in `release.yml`; both default to `contents: read` and only the release has one `contents: write`; every `make <target>` and `tools/` or `scripts/` script named in a workflow exists; `tools/ci-run.sh` is executable; CI runs every `make check` target. |
| `tests/unit/test_ci_summary.py` | Passing run, failed and flaky tests listed, low coverage failing only when enforced, missing results exiting 1. |
| `tests/unit/test_package_release.py` | Archive contents (programs, modules, results, `BUILDINFO.json`), checksums matching and byte-identical output, bad versions and missing builds rejected. |
| `tests/unit/test_check_tool.py` | All passing steps exit 0; a `NOT PRESENT:` step is "not run" and fails; failed and not-run steps both listed; every target runs after a failure; no targets is a usage error. |
| `tests/unit/test_changelog.py` | Release notes classification and ranges used by `release.yml` (see [Docs automation](systems--docs-automation)). |

## Entry points for modification

- New CI step: add a make target first, then call it in `ci.yml` (through `tools/ci-run.sh` if it needs cobc). If it belongs in the gate, add it to the `tools/check.py` argument list in the Makefile's `check` target; `test_workflows.py` then requires it in `ci.yml`.
- New action: pin it to a full SHA with a `# vX.Y.Z` comment, reusing the existing pin if the action is already used.
- Release archive contents: `PARTS` and `TEST_RESULTS` in `tools/package_release.py`, with a case in `tests/unit/test_package_release.py`.
- Job summary layout: `render()` in `tools/ci_summary.py`.

## Key source files

| File | Purpose |
|:--|:--|
| `.github/workflows/ci.yml` | Lint, docs checks, build and tests on pushes and pull requests. |
| `.github/workflows/release.yml` | Tag-triggered check, package, notes and GitHub release. |
| `.github/workflows/label-sync.yml` | Syncs labels from `.github/labels.yml`. |
| `.github/workflows/agents-md.yml` | Runs the AGENTS.md checker. |
| `.github/labels.yml` | Label taxonomy. |
| `.github/dependabot.yml` | Weekly grouped updates for actions and the dev container image. |
| `tools/ci-run.sh` | Runs a command in the dev container image. |
| `tools/ci_summary.py` | Test summary for the job page. |
| `tools/check.py` | `make check` runner and summary. |
| `tools/package_release.py` | Reproducible release archive and `SHA256SUMS`. |
| `tests/unit/test_workflows.py` | Workflow structure and pin checks. |
