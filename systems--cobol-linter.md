# COBOL linter

Active contributors: factory-senura-jayatunge

`scripts/cobol_lint.py` is a single-file, standard-library Python linter for the fixed-format COBOL programs, copybooks and JCL in CardDemo. It runs 35 static rules plus a GnuCOBOL `cobc -fsyntax-only` check, and it fails only on findings that are not already recorded in the shrink-only baseline `cobol-lint-baseline.json`. The full rule reference lives in `docs/linting.md`; this page explains how the tool is built and how the pieces fit together.

## Purpose

The upstream sources predate the linter and carry thousands of layout and style findings. The linter makes those existing findings visible without blocking work, and blocks any new finding in CI and in the pre-commit hook. It also encodes the repository's naming conventions and module boundaries (see [Patterns and conventions](how-to-contribute--patterns-and-conventions)) and the `sensitive-display` data-handling rule described on the [Security](security) page.

## Directory layout

```text
cobol-lint.json                      # paths, every rule's severity/thresholds, reasons
cobol-lint-baseline.json             # generated: accepted findings (path -> rule -> fingerprint -> count)
scripts/
  cobol_lint.py                      # the linter (1646 lines)
  lint.sh                            # entry point: exec python3 scripts/cobol_lint.py check "$@"
  tests/test_cobol_lint.py           # rule and workflow tests (unittest)
.githooks/pre-commit                 # cobol_lint.py check --staged --allow-missing-cobc --quiet-clean
docs/linting.md                      # rule reference
.factory/skills/fix-lint-finding/    # agent procedure for fixing a finding
```

## Key abstractions

| Name | File path | Description |
|:--|:--|:--|
| `RULES` | `scripts/cobol_lint.py` | Dict of every rule id and its one-line description. `load_config` refuses to run if `cobol-lint.json` lists a rule not in `RULES` or omits one. |
| `Finding` | `scripts/cobol_lint.py` | One result: path, line, rule, severity, message, fingerprint, `baselined` flag. Renders as `path:line: severity [rule-id] message`. |
| `Source` | `scripts/cobol_lint.py` | One file read as latin-1, with raw lines (for layout rules), tab-expanded `code_lines` (for structure), member name and module. Computes fingerprints. |
| `CobolModel` | `scripts/cobol_lint.py` | Tokenizer and structure of a fixed-format source: tokens from columns 8-72, comments, `EXEC ... END-EXEC` blocks, `COPY`/`EXEC SQL INCLUDE` members, `PROGRAM-ID`, paragraphs and sections, data items. |
| `Scanner` | `scripts/cobol_lint.py` | Walks one paragraph's statements with a scope stack (IF, EVALUATE, inline PERFORM, AT END-style phrases) to count decisions, collect PERFORM/GO TO targets, DISPLAY operands, CALLs, row drivers, and detect unreachable statements. |
| `Linter` | `scripts/cobol_lint.py` | Discovers sources and runs every rule family; `run()` returns the sorted findings. |
| `syntax_check` | `scripts/cobol_lint.py` | Runs `cobc -fsyntax-only` in a thread pool for each program that has no skipped EXEC kind. |
| `apply_baseline` / `write_baseline` | `scripts/cobol_lint.py` | Match findings against the baseline budget, or regenerate it. |
| `fix_file` | `scripts/cobol_lint.py` | The formatter behind `fix`. |

## How it works

```mermaid
graph TD
  CFG["cobol-lint.json"] --> DISC["Linter._discover (globs, extensions, excludes)"]
  DISC --> SRC["Source + CobolModel per file"]
  SRC --> RULES["Rule families: physical, size, JCL, structure, program, naming, dependencies, duplicates, large-file"]
  SRC --> SYN["syntax_check (cobc -fsyntax-only)"]
  RULES --> FIND["Findings with fingerprints"]
  SYN --> FIND
  BASE["cobol-lint-baseline.json"] --> APPLY["apply_baseline"]
  FIND --> APPLY
  APPLY --> OUT["Report new findings, summary table, exit code"]
```

### Source discovery

`Linter._discover` reads `paths` from `cobol-lint.json`. For each kind (`programs`, `copybooks`, `jcl`) it globs the configured patterns under the repository root and keeps files whose extension matches:

| Kind | Globs | Extensions |
|:--|:--|:--|
| program | `app/cbl/*`, `app/app-*/cbl/*`, `tools/shims/*`, `tools/drivers/*` | `.cbl` |
| copybook | `app/cpy/*`, `app/cpy-bms/*`, `app/app-*/cpy/*`, `app/app-*/cpy-bms/*`, `app/app-*/dcl/*` | `.cpy`, `.dcl` |
| jcl | `app/jcl/*`, `app/proc/*`, `app/app-*/jcl/*` | `.jcl`, `.prc` |

`paths.exclude` drops `tools/templates/*` (the `@PLACEHOLDER@` skeletons that `tools/carddemo.py` fills in) and `tests/unit/cobol/*_test.cbl` (test drivers whose names deliberately break member naming). `paths.generated` marks `cpy-bms` symbolic maps as generated, so `duplicate-block` skips them. The module of a file is the `app/app-*` directory it sits in, or `base` otherwise (`module_of`).

Structural analysis expands tabs with `tab_width` 4, because `app/cpy/CUSTREC.cpy` was written with 4-column tabs and CBSTM03A only compiles with `-ftab-width=4`. The physical-layout rules still see the raw lines.

### Rule families

`Linter.run` calls the rule methods in a fixed order. The categories and their counts below come from `RULES`; severities come from `cobol-lint.json`. See `docs/linting.md` for the per-rule table.

| Family | Method | Rules |
|:--|:--|:--|
| Physical layout (format) | `physical` | `crlf-line-ending`, `tab-character`, `trailing-whitespace` (an 80-column padded line is allowed), `line-too-long`, `text-past-column-72`, `invalid-indicator`, `sequence-area-text`, `continuation-area-a`, `missing-final-newline` |
| Size | `size`, `large_files` | `source-size` (3000 lines or 300000 bytes), `large-file` (any git-tracked file over 1 MiB, from `git ls-files`) |
| JCL | `jcl` | `jcl-statement-format`, `jcl-name-field`; in-stream data (`DD *`, `DD DATA`, `DLM=`) is detected and skipped |
| Structure | `cobol_common`, `program` | `unresolved-copy` (unless listed in `external_copybooks`: `DFH*`, `CMQ*`, `SQLCA`, `SQLDA`), `unterminated-exec`, `duplicate-paragraph`, `stop-run-in-cics` |
| Naming | `naming` | `program-name-format`, `program-id-mismatch`, `program-prefix` (a program with `EXEC CICS` must start with `CO`), `copybook-name-format`, `copybook-prefix`, `bms-copybook-name`, `paragraph-naming` (75% `NNNN-NAME` share triggers the numbered-style check) |
| Complexity | `program` | `paragraph-complexity` (max 20), `program-complexity` (max 150). Complexity is 1 plus IF, WHEN (not WHEN OTHER), UNTIL, AND, OR outside EXEC blocks. |
| Dead and duplicate code | `dead_code`, `duplicates` | `unreferenced-paragraph`, `unreachable-code`, `duplicate-block` (12 normalised procedure-division lines seen elsewhere) |
| Module boundaries | `dependencies`, `_boundary` | `batch-uses-cics-copybook`, `module-boundary` (base must not copy or CALL anything owned only by an `app/app-*` module; one module must not use another), `unused-copybook` |
| Tech debt | `marker` | `tech-debt-marker` (TODO, FIXME, HACK, XXX without `(#123)` or `(PROJ-123)`) |
| Performance | `n_plus_one` | `n-plus-one`: a per-row `EXEC SQL`/`EXEC DLI` call inside a loop that reads rows, followed through every paragraph the loop PERFORMs |
| Data handling | `sensitive`, `sensitive_names` | `sensitive-display` (error): a DISPLAY of a field matching `field_patterns`, or of a group that contains one, with COPY members spliced into the data items |
| cobc | `syntax_check` | `cobc-syntax`, `cobc-warning` |

### cobc syntax check

`syntax_check` looks up `cobc` on `PATH`. For each program it intersects the program's EXEC kinds with `syntax.skip_exec_kinds` (`CICS`, `SQL`, `DLI`). A match is reported as `skipped <path>: contains EXEC CICS (GnuCOBOL has no precompiler for it)` and never counted as passed. Every other program is compiled with `cobc -fsyntax-only -std=ibm -ftab-width=4 -fsign=EBCDIC`, with `-I` for the program's own module copybook directories first and then the base copybook directories. cobc errors become `cobc-syntax`, warnings become `cobc-warning`, and a copybook problem is reported once even when several programs copy it. The `-fsign=EBCDIC` flag matches the build flags in `tools/batch-programs.toml`; see [Local toolchain](systems--local-toolchain).

If cobc is missing, `check` and `syntax` exit 2 unless `--allow-missing-cobc` is passed; `lint` only warns.

### Fingerprints and the baseline

`Source.fingerprint` hashes the rule id with the normalised code of the finding's line: columns 7-72 for COBOL (sequence and identification areas dropped), columns 1-72 for JCL, whitespace collapsed, SHA-1 truncated to 12 hex characters. File-level findings use a fixed text (`"file"`, `"lines"`, `"bytes"`), and cobc findings hash the compiler message. Because line numbers are not part of the key, a known finding stays known when code above it moves.

`cobol-lint-baseline.json` stores `findings` as path, then rule, then fingerprint, then count. `apply_baseline` turns that into a budget and marks each matching finding as baselined until the budget for its key is used up. A second identical finding on another line is therefore new. Unused budget is reported as `note: N baseline entries no longer occur; run python3 scripts/cobol_lint.py baseline to prune them` (only on a full, unfiltered run).

The policy is shrink-only: fix the cause, then regenerate the baseline to drop entries that no longer occur, and never regenerate it to absorb a new finding. The `fix-lint-finding` skill includes a script that compares the new baseline with `HEAD` and must print `none` for added or grown entries. `baseline` refuses to write when cobc is missing, so a regenerated file always includes syntax findings.

#### Current baseline

Counted from `cobol-lint-baseline.json` at commit b5e0139: 2626 findings (the file's `total`) across 115 files and 18 rules.

| Rule | Baselined findings | Files |
|:--|--:|--:|
| `trailing-whitespace` | 1341 | 91 |
| `tab-character` | 1051 | 3 |
| `duplicate-block` | 99 | 29 |
| `paragraph-naming` | 45 | 15 |
| `unreferenced-paragraph` | 21 | 12 |
| `paragraph-complexity` | 18 | 9 |
| `text-past-column-72` | 16 | 4 |
| `sensitive-display` | 8 | 5 |
| `n-plus-one` | 5 | 2 |
| `crlf-line-ending` | 5 | 5 |
| `cobc-warning` | 4 | 4 |
| `program-complexity` | 4 | 4 |
| `missing-final-newline` | 3 | 3 |
| `copybook-prefix` | 2 | 2 |
| `sequence-area-text` | 1 | 1 |
| `source-size` | 1 | 1 |
| `duplicate-paragraph` | 1 | 1 |
| `unused-copybook` | 1 | 1 |

```mermaid
xychart-beta
  title "Baselined findings by rule (top 8)"
  x-axis ["trailing-ws", "tab", "dup-block", "para-naming", "unref-para", "para-cc", "past-col-72", "sens-display"]
  y-axis "Findings" 0 --> 1400
  bar [1341, 1051, 99, 45, 21, 18, 16, 8]
```

Two mechanical rules account for 91% of the baseline. The 8 baselined `sensitive-display` findings are existing DISPLAYs of PII or card fields in the upstream code; the rule is an error, so any new one fails.

### Subcommands and options

| Subcommand | Runs | Notes |
|:--|:--|:--|
| `check [FILES]` | lint rules and cobc syntax check | What `scripts/lint.sh`, CI and the hook call. |
| `lint [FILES]` | lint rules only | A missing cobc is a warning. |
| `syntax [FILES]` | cobc check only | |
| `report` | both, plus the 10 most complex paragraphs and programs and tech-debt marker counts | Always exits 0. |
| `rules` | lists each rule, severity (or `disabled`) and thresholds | |
| `fix FILE... [--check]` | formatter: CRLF to LF, tab expansion outside literals, trailing whitespace (keeping 80-column padding), final newline | Leaves a tab in a literal, or a line that expansion would push past column 72, for manual review. `--check` writes nothing and exits 1 if a file would change. |
| `baseline` | regenerates `cobol-lint-baseline.json` from lint plus syntax findings | |

Options for `check`, `lint`, `syntax` and `report`: `--no-baseline`, `--rule ID` (repeatable), `--staged`, `--allow-missing-cobc`, `--quiet` (summary only), `--quiet-clean` (no output when nothing is new). Global options `--config` and `--root` let the tests lint a temporary repository.

Exit codes: `0` no new findings, `1` new findings or `fix --check` would change a file, `2` usage or configuration error, a path outside the repository, an unknown `--rule`, or a missing cobc for `check`/`syntax`.

When paths or `--staged` limit the run, findings are filtered to those files, and the cobc check also covers every program that copies a named copybook.

### Pre-commit hook

`.githooks/pre-commit` is enabled per clone with `git config core.hooksPath .githooks`. It runs `cobol_lint.py check --staged --allow-missing-cobc --quiet-clean`. `staged_files` uses `git diff --cached --name-only --diff-filter=ACMR`, and in staged mode the `large-file` rule uses the staged blob size from `git cat-file -s` instead of the working tree. Other rules read the working-tree copy, so a partially staged file can lint differently from what is committed. Without cobc the hook warns and skips the syntax check, which CI then runs.

## Integration points

- `make lint` runs `sh scripts/lint.sh $(LINT_ARGS)` and then `python3 -m unittest discover -s scripts/tests`. If either is missing it prints a `NOT PRESENT:` line that `tools/check.py` reports as "not run". See [CI and release](systems--ci-and-release).
- The CI `lint` job runs `make lint` inside the dev container image, so cobc 3.2 is present and the syntax check always runs.
- `docs/linting.md` documents every rule; `scripts/check_agents_md.py` verifies that the lint commands in AGENTS.md and the skill still parse (see [Docs automation](systems--docs-automation)).
- The make target map is on the [Tooling](how-to-contribute--tooling) page.

## Tests

`scripts/tests/test_cobol_lint.py` (516 lines) builds a throwaway repository per test with a copy of the real `cobol-lint.json`, writes small sources with the `card()` and `program()` helpers, and runs the CLI with `--root`.

- `RuleTests`: one test per rule or rule pair (CRLF, tabs, padding, column 72, indicators, unresolved copy, naming, complexity above and below threshold, large file, fall-through and THRU reachability, conditional vs unconditional transfers, duplicate blocks, module boundaries, n-plus-one in out-of-line and inline loops, sensitive display, tabbed copybooks, JCL rules). The two cobc tests are skipped when cobc is absent.
- `WorkflowTests`: the baseline only fails on new findings and survives a moved line; `fix` normalises and is idempotent and keeps literal tabs; `--staged` ignores unstaged files and applies the staged size to `large-file`; a config that omits a rule exits 2.

## Entry points for modification

- New rule: add the id to `RULES`, an entry to `cobol-lint.json` (the loader requires both), the check in the relevant `Linter` method, a row in `docs/linting.md` and a test in `scripts/tests/test_cobol_lint.py`. Then regenerate and review the baseline.
- Threshold or exemption change: edit the rule in `cobol-lint.json` and give the reason in its `reason` field, as the skill requires.
- Fixing a finding: follow `.factory/skills/fix-lint-finding/SKILL.md` (run, look up the rule, narrow with a path and `--rule`, fix, verify with `--quiet`, prune the baseline, check that it only shrank, then `make lint` and `make check`). Its trigger prompts are in `.factory/skills/fix-lint-finding/evals/trigger-tests.yaml`.

## Key source files

| File | Purpose |
|:--|:--|
| `scripts/cobol_lint.py` | Linter, formatter, baseline and CLI. |
| `scripts/lint.sh` | Shell entry point that execs `cobol_lint.py check`. |
| `cobol-lint.json` | Paths, excludes, external copybooks, cobc flags and every rule's configuration with reasons. |
| `cobol-lint-baseline.json` | Generated list of accepted findings. |
| `.githooks/pre-commit` | Staged-file lint on commit. |
| `scripts/tests/test_cobol_lint.py` | Tests for the rules and workflows. |
| `docs/linting.md` | Rule reference. |
| `.factory/skills/fix-lint-finding/SKILL.md` | Step-by-step fix procedure and baseline policy. |
