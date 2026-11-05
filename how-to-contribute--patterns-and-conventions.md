# Patterns and conventions

These are the coding patterns that recur across CardDemo's COBOL and the conventions that the linter and the tests enforce. The README says the sample mixes coding styles on purpose (`README.md`), so expect variation between programs. Match the style of the program you are changing.

## Source format

- **Fixed-format COBOL.** Columns 1-6 hold a sequence number, column 7 the indicator (`*` for a comment, `-` for a continuation), columns 8-72 the code. The compiler ignores columns 73-80. New and changed lines use LF line endings, no tabs and nothing past column 72 (`AGENTS.md`, "Conventions").
- **Legacy files break these rules.** Most existing findings in `cobol-lint-baseline.json` are trailing whitespace and tabs. `app/cpy/CUSTREC.cpy` is indented with tabs, which is why the build passes `-ftab-width=4` (`tools/batch-programs.toml`). `python3 scripts/cobol_lint.py fix FILE...` fixes the mechanical issues. Run it only on files you are already changing, so diffs stay reviewable.
- **Version stamps.** 106 files under `app/` end with a comment like `* Ver: CardDemo_v1.0-15-g27d6c6f-68 Date: 2022-07-19 23:15:57 CDT`. `scripts/git-addSrcVersionInfo.sh` wrote them on the mainframe side. The local build does not use them.

## Naming

`CONTRIBUTING.md` ("Naming conventions") is the source, and `scripts/cobol_lint.py` enforces it (rules in `docs/linting.md`):

| Item | Convention | Examples |
|:--|:--|:--|
| Member name | 1-8 characters, equals the file name without extension and the `PROGRAM-ID` | `CBTRN02C` in `app/cbl/CBTRN02C.cbl` |
| Online program | `CO` prefix; any program with `EXEC CICS` must start with `CO` | `COSGN00C`, `COACTUPC` |
| Batch program | `CB` prefix | `CBACT04C`, `CBEXPORT` |
| Callable utility | `CS` prefix | `CSUTLDTC` |
| Record layout copybook | `CV` prefix, usually ending in `Y` | `CVACT01Y`, `CVTRA05Y` |
| Shared service and message copybooks | `CS` prefix | `CSMSG01Y`, `CSDAT01Y` |
| Online commarea, menus, titles | `CO` prefix | `COCOM01Y`, `COMEN02Y`, `COTTL01Y` |
| Symbolic map | Same name as its mapset | `app/bms/COSGN00.bms` produces `app/cpy-bms/COSGN00.CPY` |
| Paragraph | `NNNN-DESCRIPTIVE-NAME`, with `NNNN-...-EXIT` for `PERFORM ... THRU`; older online programs use descriptive names only | `1000-DALYTRAN-GET-NEXT`, `PROCESS-ENTER-KEY` |

Use one paragraph style within a program. Names use hyphens and are at most 30 characters.

## Batch I/O and error handling

The batch programs share one shape: one paragraph per file operation, a status check after each, and an abend on anything unexpected.

```mermaid
graph LR
    OP["OPEN / READ / WRITE"] --> ST{"FILE STATUS"}
    ST -->|"'00'"| OK["APPL-RESULT = 0, continue"]
    ST -->|"'10' on READ"| EOF["APPL-RESULT = 16, end of file"]
    ST -->|other| ERR["APPL-RESULT = 12"]
    ERR --> DISP["9910-DISPLAY-IO-STATUS"]
    DISP --> ABEND["9999-ABEND-PROGRAM: CALL CEE3ABD, code 999"]
```

- Every `SELECT` names a `FILE STATUS` field, for example `DALYTRAN-STATUS` in `app/cbl/CBTRN02C.cbl` (lines 32-61).
- `APPL-RESULT` is a binary result code with the conditions `APPL-AOK` (0) and `APPL-EOF` (16). Error paths set it to 12 (`app/cbl/CBACT02C.cbl`, lines 61-151). The same pattern appears in CBACT01C-CBACT04C, CBCUS01C and the CBTRN programs.
- `9910-DISPLAY-IO-STATUS` prints the status as `FILE STATUS IS: NNNN`. It decodes the binary second byte of a `9x` VSAM status (`app/cbl/CBACT02C.cbl`, lines 161-174).
- `9999-ABEND-PROGRAM` displays `ABENDING PROGRAM` and calls LE `CEE3ABD` with abend code 999 (`app/cbl/CBACT02C.cbl`, lines 154-158). Locally, `tools/shims/CEE3ABD.cbl` ends the run with return code 16, so the tests can check abends (`tests/integration/test_abends.py`).
- Business rejects are not abends. POSTTRAN writes a reject record with a reason code and sets return code 4 (`app/cbl/CBTRN02C.cbl`). A not-found status `'23'` is sometimes expected, as when the TCATBAL record does not exist yet and is created.

## Online program structure

Every online program is pseudo-conversational and follows the same main-line flow. `app/cbl/COSGN00C.cbl` (lines 80-102) is the shortest example:

1. If `EIBCALEN = 0` (first entry), clear the output map, put the cursor on the first field (`MOVE -1 TO USERIDL`) and send the screen.
2. Otherwise copy `DFHCOMMAREA` into `CARDDEMO-COMMAREA` and `EVALUATE EIBAID`: `DFHENTER` processes the input, `DFHPF3` returns to the previous program or ends, and any other key shows `CCDA-MSG-INVALID-KEY` from `app/cpy/CSMSG01Y.cpy`.
3. End with `EXEC CICS RETURN TRANSID(...) COMMAREA(CARDDEMO-COMMAREA)`, so that the next key press starts the same transaction again.

Programs called from a menu use `CDEMO-PGM-CONTEXT` to tell first display (`CDEMO-PGM-ENTER`) from re-entry (`CDEMO-PGM-REENTER`), as in `app/cbl/COBIL00C.cbl` (lines 107-122). Navigation uses `EXEC CICS XCTL PROGRAM(CDEMO-TO-PROGRAM) COMMAREA(...)`, after setting `CDEMO-FROM-PROGRAM` and `CDEMO-FROM-TRANID` so that PF3 can return.

The commarea (`app/cpy/COCOM01Y.cpy`) carries the from and to transaction and program, the user ID and type (`CDEMO-USRTYP-ADMIN` 'A' or `CDEMO-USRTYP-USER` 'U'), the program context, the selected customer, account and card, and the last map and mapset. Change it with care: every online program copies it.

CICS commands use `RESP` and `RESP2` and are followed by an `EVALUATE` on `DFHRESP(...)`. `app/cbl/COBIL00C.cbl` (lines 345-372) is typical:

- `NORMAL` continues.
- `NOTFND` sets `WS-ERR-FLG`, moves a user message to `WS-MESSAGE`, puts the cursor on the field in error and re-sends the screen.
- `OTHER` displays the codes and shows a generic message.

The numbered-paragraph programs (account and card view and update) use the same commands in a different structure. [Online CICS layer](systems--online-cics) compares the two styles.

### Shared online copybooks

| Copybook | Contents |
|:--|:--|
| `app/cpy/COCOM01Y.cpy` | `CARDDEMO-COMMAREA` |
| `app/cpy/COTTL01Y.cpy` | Screen titles |
| `app/cpy/CSDAT01Y.cpy` | Current date and time work fields |
| `app/cpy/CSMSG01Y.cpy`, `app/cpy/CSMSG02Y.cpy` | Common messages |
| `app/cpy/CSUSR01Y.cpy` | User security record |
| `app/cpy/CSSTRPFY.cpy` | Mapping of AID keys to PF key flags |
| `app/cpy/COMEN02Y.cpy`, `app/cpy/COADM02Y.cpy` | Main and admin menu option tables |

COCOM01Y, COTTL01Y, CSDAT01Y and CSMSG01Y are each copied by 21 programs ([By the numbers](by-the-numbers)). Check the "Used by programs" row in `docs/inventory.md` before changing any copybook.

## Module boundaries

The base application (`app/cbl`, `app/cpy`, `app/cpy-bms` and the other `app/` directories outside `app/app-*`) must not copy a copybook from, or CALL a program in, an optional module. A module may use the base application but not another module. Batch programs must not copy CICS or BMS copybooks (`DFHAID`, `DFHBMSCA`, `DFHEIBLK`). The `module-boundary` lint rule reports these as errors (`docs/linting.md`). The menus reach the optional programs only by name, through `XCTL` and data in `app/cpy/COMEN02Y.cpy` and `app/cpy/COADM02Y.cpy`, which the rule allows. See [Optional modules](optional-modules).

## Sensitive data

The sample data is synthetic, but the code handles card numbers, CVVs, SSNs, names, addresses and passwords. Never `DISPLAY` such a field, or a group that contains one. The `sensitive-display` rule is an error, and its field patterns are in `cobol-lint.json` (`docs/linting.md`). Use masked or derived values in diagnostics. See [Security](security) and `docs/security/data-handling.md`.

## Python tooling

- **Standard library only.** `tools/carddemo.py`, `tests/`, `scripts/cobol_lint.py`, `scripts/gen_inventory.py` and `scripts/check_agents_md.py` need nothing beyond Python 3.11.
- **Configuration is data.** The build and jobs are described in `tools/batch-programs.toml`, the test settings in `tests/test-config.toml`, and the lint rules in `cobol-lint.json`. Change these files rather than the code when you can.
- **Exit codes:** 0 for success, 1 for findings or failures, 2 for a usage or configuration error. `scripts/lint.sh`, `scripts/cobol_lint.py check` and `scripts/check_agents_md.py` follow this.
- **Generated files** are never edited by hand: `docs/inventory.md`, `CHANGELOG.md`, `cobol-lint-baseline.json` and everything under `build/` and `dist/`.

## Tests

- Test files are `test_*.py`, classes end in `Test`, methods start with `test_` (`tests/test-config.toml`).
- Integration tests compare program output with what `tests/oracle.py` computes from the input data and copybook layouts. They never compare it with output captured from an earlier run. A test that only replays old output can't catch a bug that was already there.
- Tests run in parallel in random order. A test must not depend on another test's files; each job runs in its own fresh directory.
- Behaviour changes to a batch program need a test, and the full run must stay above 85% paragraph coverage. See [Testing](how-to-contribute--testing) and the `add-batch-test` skill (`.factory/skills/add-batch-test/SKILL.md`).

## Commits and pull requests

- Imperative subject line, a body that says why, one logical change per commit (`AGENTS.md`).
- Commits made by an AI agent carry a `Co-authored-by:` trailer, as commit b5e0139 does.
- Pull requests use `.github/pull_request_template.md`. `.github/CODEOWNERS` assigns the reviewers.
- The lint baseline may only shrink. Never add a finding to `cobol-lint-baseline.json` to get a change through. See the `fix-lint-finding` skill (`.factory/skills/fix-lint-finding/SKILL.md`).

## Related pages

- [Development workflow](how-to-contribute--development-workflow) puts these conventions into the edit, lint, build and test loop.
- [COBOL linter](systems--cobol-linter) has every rule that enforces them.
- [Pitfalls](background--pitfalls) lists where existing code departs from them.
