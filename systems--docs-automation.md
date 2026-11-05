# Docs automation

Active contributors: factory-senura-jayatunge

Three generators and checkers keep CardDemo's documentation in step with the code: `scripts/gen_inventory.py` writes `docs/inventory.md` from the sources, `scripts/check_agents_md.py` verifies that every command, option, path and link in AGENTS.md and the project skills still resolves, and `tools/changelog.py` writes `CHANGELOG.md` from the git history. Each has a check mode or a CI job, so stale docs fail the build instead of misleading a reader or an agent.

## Purpose

AGENTS.md tells contributors and AI agents to treat these files as generated and never edit them by hand. The inventory gives a cross-referenced view of a mainframe code base with no build system to ask (which JCL runs a program, which programs use a copybook). The AGENTS.md checker exists because agents follow AGENTS.md and the skills literally, so a renamed make target or script option there sends them down a dead end.

## Directory layout

```text
scripts/
  gen_inventory.py          # writes docs/inventory.md; --check for make docs-check
  check_agents_md.py        # checks AGENTS.md and .factory/skills/*/SKILL.md
tools/
  changelog.py              # writes CHANGELOG.md; --notes TAG for release.yml
docs/inventory.md           # generated (370 lines)
CHANGELOG.md                # generated
.github/workflows/agents-md.yml
tests/unit/test_check_agents_md.py
tests/unit/test_changelog.py
.factory/skills/<skill>/SKILL.md
.factory/skills/<skill>/evals/trigger-tests.yaml
```

## Key abstractions

| Name | File path | Description |
|:--|:--|:--|
| `Program`, `Copybook`, `CsdDef`, `Job`, `Mapset` | `scripts/gen_inventory.py` | Dataclasses for what the generator reads from `cbl/`, `asm/`, `cpy/`, `cpy-bms/`, `dcl/`, `csd/`, `jcl/`, `proc/` and `bms/` directories. |
| `build()` | `scripts/gen_inventory.py` | Loads everything, computes the cross-references and returns the Markdown text. |
| `step_targets`, `expand` | `scripts/gen_inventory.py` | Resolve what a JCL `EXEC` runs, including IMS and TSO batch indirection and cataloged procedures. |
| `scan` | `scripts/check_agents_md.py` | Yields inline code spans, Markdown links and shell command lines (skipping heredoc bodies) from a Markdown file. |
| `Checker` | `scripts/check_agents_md.py` | Checks make commands, interpreter commands, paths and links, and that every documented make target appears in AGENTS.md. |
| `Commit`, `Release` | `tools/changelog.py` | One commit classified into a section; one release (a `v*` tag or Unreleased) and its body. |

## How it works

```mermaid
graph LR
  SRC["app/ and samples/ sources"] --> GEN["scripts/gen_inventory.py"]
  GEN --> INV["docs/inventory.md"]
  INV --> DC["make docs-check (--check)"]
  AG["AGENTS.md + SKILL.md files"] --> CAM["scripts/check_agents_md.py"]
  MK["Makefile"] --> CAM
  CAM --> AMC["make agents-md-check / agents-md.yml"]
  GIT["git history + v* tags"] --> CL["tools/changelog.py"]
  CL --> CHG["CHANGELOG.md"]
  CL --> NOTES["release notes (--notes TAG)"]
```

### Inventory generator

`scripts/gen_inventory.py` (676 lines, standard library) scans every file whose parent directory has the expected name (`files_in`). A file's module is `samples` under `samples/`, the `app/app-*` directory for optional modules, or `core` otherwise. COBOL is reduced to the code area (columns 8-72) of non-comment lines, with `*>` inline comments cut, before any regex runs.

| Column | How it is derived |
|:--|:--|
| Kind | *Online (CICS)* if the code has `EXEC CICS`; *Subprogram* if another program calls it by literal name (`CALL 'NAME'`) and no JCL runs it; otherwise *Batch*. |
| Uses | `EXEC CICS`, `EXEC SQL` (DB2), `CBLTDLI`, `AIBTDLI` or `EXEC DLI` (IMS), and `CALL 'MQ...'` (MQ). |
| Function | The `Function :` field of the program's header comment block in its first 40 lines, with continuation lines joined. |
| Transactions | `DEFINE TRANSACTION` entries in `csd/*.csd` whose `PROGRAM(...)` attribute names the program. |
| Mapsets | Copied copybooks that resolve to a `cpy-bms` symbolic map. |
| Run by JCL | Jobs whose steps name the program in `EXEC PGM=`, in a `DFSRRC00` `PARM=(BMP\|DLI\|DBB\|ULU\|UDR\|MPP,NAME...)`, in an `IKJEFT*` `RUN PROGRAM(NAME)` either in-stream or in a `SYSTSIN` control-card member from `ctl/`, or through a cataloged procedure (`expand` recurses into `proc/*.prc`). |
| Called by | Programs with a literal `CALL` to it. |
| Copybook "Used by programs" / "Copied by copybooks" | `COPY` and `EXEC SQL INCLUDE` names, resolved first in the user's own module and then in core (`resolve`). |

The page has sections for the summary per module, programs, CICS transactions, mapsets, other CSD definitions (files, TDQs, libraries and so on with `DSNAME`, `PLAN`, `TYPE` and similar attributes), JCL jobs and cataloged procedures, copybooks, copybooks referenced but not in the repository (expected from `SYSLIB`: CICS, DB2, MQ), and cross-reference findings. The findings list facts such as a `PROGRAM-ID` that differs from the file name, a PROC statement name that differs from its member, a CSD program with no source, a CICS program with no `DEFINE PROGRAM`, mapsets missing from either side, batch programs no JCL runs, unused copybooks and duplicate copybook names. At b5e0139 it lists seven, including CSD program `COCRDSEC` with no source, `CBTRN01C` not run by any JCL (the local job TRANVALD covers it; see [Local toolchain](systems--local-toolchain)) and the unused `app/cpy/UNUSED1Y.cpy`.

`--check` builds the text in memory and compares it with the committed file. When they differ it prints up to 200 lines of unified diff to stderr and `docs/inventory.md is stale. Run: python3 scripts/gen_inventory.py`, and exits 1. Without `--check` it rewrites the file.

### AGENTS.md checker

`scripts/check_agents_md.py` (400 lines) reads `AGENTS.md` and every `.factory/skills/*/SKILL.md` (or only the files given as arguments). From inline code spans, Markdown links and lines in shell code fences (`sh`, `bash`, `shell`, `console` or no language), it checks:

- Paths: a span that looks like a path must exist, with `<placeholder>` segments treated as wildcards and bare file names allowed to match anywhere in the tree. Git-ignored outputs such as `build/run/<JOB>` count as present (`git check-ignore --no-index`).
- Links: relative targets must exist, and a `#anchor` on a Markdown target must match a GitHub-style heading slug in that file.
- `make TARGET VAR=value`: the target must be defined in the Makefile and each variable must be used there as `$(VAR)` or `${VAR}`. Then `make -n` must succeed, and every Python command make would run is checked like a direct command.
- `python3 SCRIPT ...`: the script must exist. If it uses argparse, each subcommand and option must appear in `SCRIPT --help` and `SCRIPT SUBCOMMAND --help`. A shell wrapper that ends in `exec python3 X.py ... "$@"` (such as `scripts/lint.sh`) is checked through the Python script. Scripts without argparse are never executed.
- Coverage: every Makefile target with a `## ` help comment must be mentioned as a `make` command in AGENTS.md.

Nothing is built; the only processes it starts are `make -n`, `--help` and `git check-ignore`. It prints each problem as `file:line: message`, then `check_agents_md: N file(s), C commands, P paths, L links: OK` or the problem count. Exit codes are 0, 1 for problems, and 2 when a named file does not exist.

`make agents-md-check` runs it, `make check` includes it, the CI `docs-check` job runs it, and `.github/workflows/agents-md.yml` runs it on its own for pushes to `main` and pull requests that touch `AGENTS.md`, the `Makefile`, `.factory/skills/**`, `scripts/**`, `tools/**`, `tests/**`, `docs/**` or the workflow. That workflow uses only the runner's Python, make and git, with `contents: read` permission.

### Changelog generator

`tools/changelog.py` lists `v*` tags merged into `HEAD`, newest first, and treats commits after the newest tag as "Unreleased" (dropped when empty). Merge commits are skipped, and history up to `UPSTREAM_BASE` (59cc6c2, the upstream AWS CardDemo import) is excluded when that commit is present; a shallow clone without it lists everything. A Conventional Commits subject (`fix(batch): ...`) is placed by its type, with the scope prefixed and `!` rendered as `**Breaking:**`. A plain subject is placed by its first word (`Add` to Added, `Fix` to Fixed, `Remove` to Removed, `Document` to Documentation), defaulting to Changed. Sections render in the order Added, Changed, Fixed, Removed, Security, Documentation, Build and CI, Tests.

`python3 tools/changelog.py` (`make changelog`) rewrites `CHANGELOG.md`, `--stdout` prints it, and `--notes TAG` prints one release's body, which `release.yml` uses for the GitHub release notes (see [CI and release](systems--ci-and-release)). The committed `CHANGELOG.md` has one Unreleased section with 51 entries, which reference the commits of the tooling work before they were combined into b5e0139.

### Skill trigger evals

Each project skill has `.factory/skills/<skill>/evals/trigger-tests.yaml` with `should_trigger` and `should_not_trigger` prompt lists (five each for `fix-lint-finding`). They describe when the skill's `description` should and should not route a request to it. No script or test in the repository reads these files; they are inputs for skill routing evaluation outside the repository's own checks.

## Integration points

- `make docs-check` runs `python3 scripts/gen_inventory.py --check` and prints a `NOT PRESENT:` line if the script is missing, which `tools/check.py` reports as "not run".
- AGENTS.md's definition of done requires running `python3 scripts/gen_inventory.py` and committing `docs/inventory.md` when a program, copybook, mapset, CSD definition or JCL job is added, removed or renamed, and passing `python3 scripts/check_agents_md.py` when a documented command or path changes.
- The make target map is on the [Tooling](how-to-contribute--tooling) page; generated-file conventions are on [Patterns and conventions](how-to-contribute--patterns-and-conventions).

## Tests

- `tests/unit/test_check_agents_md.py` builds a small fixture repository (Makefile, AGENTS.md, one skill, argparse and plain scripts, a shell wrapper, a guide with a heading) in a temporary directory and runs the checker as a subprocess with `--root`. It covers a consistent tree passing, scripts without an option parser never being run, unknown make targets and variables, unknown options (direct, through a make variable and through a shell wrapper), unknown subcommands, missing scripts, paths, link targets and anchors, a Makefile target missing from AGENTS.md, a missing path in a skill, a renamed option, git-ignored output counting as present, named-file mode, and a missing file exiting 2. It is skipped without make and git.
- `tests/unit/test_changelog.py` covers Conventional and plain-subject classification, splitting at tags with the upstream base excluded, dropping an empty Unreleased section, shallow clones, section ordering, and a run against this repository.
- No test exercises `scripts/gen_inventory.py` directly; its guard is `make docs-check` in CI.

## Entry points for modification

- New inventory column or section: add the derivation in `build()` and its explanation in the "How each column is derived" list that `build()` writes, then regenerate `docs/inventory.md` in the same commit.
- A new way JCL runs a program: extend `step_targets` (for example another driver program like `DFSRRC00` or `IKJEFT01`).
- New command style for the AGENTS.md checker: `split_commands`, `is_command_span` and `INTERPRETERS` in `scripts/check_agents_md.py`, with a case in `tests/unit/test_check_agents_md.py`.
- Changelog sections: `SECTIONS`, `TYPES` and `VERBS` in `tools/changelog.py`.

## Key source files

| File | Purpose |
|:--|:--|
| `scripts/gen_inventory.py` | Generates and checks `docs/inventory.md`. |
| `docs/inventory.md` | Generated inventory of programs, transactions, mapsets, CSD definitions, jobs and copybooks. |
| `scripts/check_agents_md.py` | Verifies commands, options, paths, links and make targets in AGENTS.md and the skills. |
| `.github/workflows/agents-md.yml` | Runs the checker on relevant pushes and pull requests. |
| `tests/unit/test_check_agents_md.py` | Fixture-tree tests for the checker. |
| `tools/changelog.py` | Generates `CHANGELOG.md` and per-release notes. |
| `CHANGELOG.md` | Generated changelog. |
| `tests/unit/test_changelog.py` | Tests for commit classification and release ranges. |
| `.factory/skills/*/evals/trigger-tests.yaml` | Routing prompts for each project skill. |
