# Pitfalls

These are the places where CardDemo behaves differently from what a contributor would expect. Each item says what happens, where it is, and how to avoid getting caught. Every item was checked against the source; items that would need a mainframe to confirm are marked as such.

Some of these are deliberate parts of a sample application, and some are defects. The page does not try to decide which; the [cleanup opportunities](cleanup-opportunities) page lists what could be removed or fixed, and [design decisions](background--design-decisions) explains the choices behind the tooling.

## Online programs

None of the online code is built or run locally, so no test catches a regression here. Changes need a CICS region to verify.

| Pitfall | Where | What happens | How to avoid it |
|:--|:--|:--|:--|
| Files are not recoverable | `app/csd/CARDDEMO.CSD` | All eight FILE definitions (ACCTDAT, CARDAIX, CARDDAT, CCXREF, CUSTDAT, CXACAIX, TRANSACT, USRSEC) have `RECOVERY(NONE)`. `EXEC CICS SYNCPOINT ROLLBACK` in `app/cbl/COACTUPC.cbl` (line 4100, after a failed customer rewrite) therefore cannot undo the account rewrite that preceded it. | Do not rely on rollback for multi-file updates unless you also change the CSD to `RECOVERY(BACKOUTONLY)` or similar on the mainframe. |
| Bill payment updates the balance after a failed write | `app/cbl/COBIL00C.cbl` lines 233-235 | `PERFORM WRITE-TRANSACT-FILE` is followed unconditionally by the balance subtraction and `PERFORM UPDATE-ACCTDAT-FILE`. A duplicate key or other write error sets the error flag and message, but the account rewrite still runs. | Check `WS-ERR-FLG` before the account update if you touch this flow. See [bill payment](features--bill-payment). |
| New transaction ids are not locked | `app/cbl/COTRN02C.cbl` lines 444-451 | The next id is the highest existing `TRAN-ID` (STARTBR with HIGH-VALUES, READPREV) plus one, with no enqueue. Two terminals adding at once can pick the same id; the second gets a duplicate-key error. The program also never updates the account balance. | Treat online-added transactions as unposted records; the balance changes only through batch. See [online transactions](features--online-transactions). |
| User type is overwritten | `app/cbl/COCRDLIC.cbl` (lines 320, 388, 466, 522, 550) | The card list sets `CDEMO-USRTYP-USER` to true in five places, including on first entry, so an admin's user type in the COMMAREA is replaced by the regular-user value. The header comment promises admin and user filtering, but no code tests the user type. | Do not trust `CDEMO-USER-TYPE` after a card or account screen. See [card management](features--card-management). |
| Admin-only menu flag never triggers | `app/cpy/COMEN02Y.cpy` | Every option's user-type flag is `'U'`, including the entry whose comment says "(Admin Only)". The header says "Admin Menu Options" but the copybook is the regular user's menu, used by `app/cbl/COMEN01C.cbl`. | Change the flag value, not the program, if you want an admin-only option. See [sign-on and menus](features--sign-on-and-menus). |
| Passwords are upper-cased at sign-on | `app/cbl/COSGN00C.cbl` lines 132-135 | Both the user id and password typed on the screen go through `FUNCTION UPPER-CASE` before the USRSEC lookup. A password stored in lower case by `app/cbl/COUSR01C.cbl` may never match. Whether the terminal folds input first depends on the CICS terminal definition (unverified). | Store passwords in upper case. See [user administration](features--user-administration). |
| User delete without a key | `app/cbl/COUSR03C.cbl` lines 305-310 | `DELETE-USER-SEC-FILE` issues `EXEC CICS DELETE DATASET(...)` with no `RIDFLD`, relying on the preceding `READ ... UPDATE`. That works only while the read's lock is held in the same task. | Keep the READ UPDATE and DELETE in the same task and paragraph sequence. |
| A transaction defined with no program | `app/csd/CARDDEMO.CSD` lines 211 and 388 | Transaction `CDV1` points at program `COCRDSEC`, which has no source in the repository. | Do not expect CDV1 to work after installing the CSD. |

## Batch jobs

| Pitfall | Where | What happens | How to avoid it |
|:--|:--|:--|:--|
| POSTTRAN cannot be rerun in the same cycle | `app/cbl/CBTRN02C.cbl` line 256 | `TRANSACT-FILE` is opened `OUTPUT`, so the transaction master must be empty. If TRANBKP did not run first, the open fails and the job abends. The account and TCATBAL files are updated in place, so a rerun after a partial run could post some transactions to the balances twice. | Follow `docs/runbooks/batch-cycle-restart.md`. Locally, `make run-batch PROGRAM=POSTTRAN` always starts from fresh data in `build/run/POSTTRAN`. See [transaction posting](features--transaction-posting). |
| Reason 109 does not create a reject | `app/cbl/CBTRN02C.cbl` lines 546-560 | `2800-UPDATE-ACCOUNT-REC` sets reason 109 when the account `REWRITE` fails, but it runs inside `2000-POST-TRANSACTION`, after validation. The transaction is still written and no `DALYREJS` record appears. | Do not count on DALYREJS for rewrite failures. |
| Only one reject reason per record | `app/cbl/CBTRN02C.cbl` lines 403-420 | The over-limit check (102) and the expiry check (103) both run; if both fail, the record carries 103. The limit test uses cycle credit minus cycle debit plus the amount, not the current balance. | Read the reason code as "the last check that failed". |
| Fees are not computed | `app/cbl/CBACT04C.cbl` lines 520-522 | `1400-COMPUTE-FEES` contains only the comment `To be implemented` and `EXIT`. INTCALC produces interest transactions only. | See [interest calculation](features--interest-calculation) before relying on fee output. |
| CBIMPORT always reports success | `app/cbl/CBIMPORT.cbl` lines 459-462 | `3000-VALIDATE-IMPORT` displays "No validation errors detected" without checking anything. Only unknown record types reach `ERROUT`. | Validate imported files separately. See [data export and import](features--data-export-import). |
| `NEXT SENTENCE` in the report filter | `app/cbl/CBTRN03C.cbl` line 177 | For a record outside the date range, `NEXT SENTENCE` skips to after the next period, not just out of the `IF`. In practice the TRANREPT job sorts and filters by date first (`INCLUDE COND` in `app/proc/TRANREPT.prc`), so the program rarely sees such a record. | Do not remove the SORT filter without replacing `NEXT SENTENCE` with `CONTINUE` logic. |
| CREASTMT does not run locally | `app/cbl/CBSTM03A.CBL` | The program walks the PSA, TCB and TIOT from address 0 to find its DD names and dispatches file opens with `ALTER ... TO PROCEED TO` (lines 300-309). `tools/batch-programs.toml` marks it `not_runnable`. Only its subprogram `app/cbl/CBSTM03B.CBL` is tested. | Test statement logic through `app/cbl/CBSTM03B.CBL`, or on a mainframe. See [statements](features--statements). |
| One PROC name, two members | `app/proc/TRANREPT.prc` line 1 | The PROC statement is `//REPROC PROC`, the same name as `app/proc/REPROC.prc`, and the member itself calls `PROC=REPROC`. | Read `docs/inventory.md`, which lists the member and PROC statement names separately. |
| README describes CLOSEFIL and OPENFIL as IEFBR14 | `README.md` lines 366 and 371, `app/jcl/CLOSEFIL.jcl` | The JCL runs `PGM=SDSF` with `CEMT SET FIL(...) CLO` commands against region `CICSAWSA`, and only for TRANSACT, CCXREF, ACCTDAT, CXACAIX and USRSEC. CARDDAT and CUSTDAT stay open. | Edit the region name and file list for your site. See [operations](operations). |

## Data and copybooks

| Pitfall | Where | What happens | How to avoid it |
|:--|:--|:--|:--|
| Shared record layouts | `app/cpy/CVACT01Y.cpy`, `app/cpy/CVACT03Y.cpy`, `app/cpy/CVTRA05Y.cpy`, `app/cpy/COCOM01Y.cpy` | `docs/inventory.md` ("Used by programs") lists 14 programs for the account and cross-reference layouts, 11 for the transaction layout and 21 for the COMMAREA. Several users are online or optional-module programs (for example `COACCT01` and `COPAUA0C` copy `CVACT01Y`), which the local tests never compile. | Check the inventory row before changing a copybook, and treat a green `make test` as covering only the batch users. See [records](records). |
| Overpunch signs in ASCII data | `app/data/ASCII/*.txt` | Signed zoned fields end in characters such as `{` (positive zero) rather than digits. Programs compiled without `-fsign=EBCDIC` read them as different values. | Use the flags in `tools/batch-programs.toml`; edit data files with a tool that understands overpunch, such as `tests/oracle.py`. |
| Tabs in copybooks | `app/cpy/CUSTREC.cpy`, `app/cpy/CSLKPCDY.cpy` | These copybooks contain tab characters (17 and 1,033 baselined `tab-character` findings). `app/cpy/CUSTREC.cpy` relies on 4-column tabs for its fields to land in the right columns, which is why the build uses `-ftab-width=4`. | Keep `-ftab-width=4`. If you change these files, `python3 scripts/cobol_lint.py fix FILE` expands the tabs. |
| Duplicate EBCDIC account file | `app/data/EBCDIC/AWS.M2.CARDDEMO.ACCDATA.PS`, `app/data/EBCDIC/AWS.M2.CARDDEMO.ACCTDATA.PS` | The two files are byte-identical (both 15,000 bytes, `cmp` finds no difference). Commit c5578b0 ("rename ACCTDATA file to the correct name") added `ACCTDATA` without deleting `ACCDATA`. | Upload `ACCTDATA`, the name the README and JCL use. |
| Export sort key | `app/jcl/CBEXPORT.jcl` line 32 | The IDCAMS definition uses `KEYS(4 28)`, a 4-byte key at offset 28. In `app/cpy/CVEXPORT.cpy` the 4-byte `EXPORT-SEQUENCE-NUM` starts at offset 27 (after the 1-byte type and 26-byte timestamp), so the key looks one byte off (unverified on z/OS). | Check the key offset against the copybook before reusing this JCL. |

## Tooling

| Pitfall | Where | What happens | How to avoid it |
|:--|:--|:--|:--|
| The business date is fixed | `tools/carddemo.py` line 564 | Programs see 2022-07-06 unless `CARDDEMO_BUSINESS_DATE` is set. Setting it to `now` changes expiry checks and report windows, and the tests' expectations stop matching. | Leave the default for tests. See [design decisions](background--design-decisions). |
| Lint skips most of the code | `scripts/cobol_lint.py`, `docs/linting.md` | The cobc syntax check skips every program containing `EXEC CICS`, `EXEC SQL` or `EXEC DLI` and lists it as skipped. A syntax error in an online program passes `make lint`. | Read the skipped list in the lint output; compile online code on a mainframe. |
| Baseline growth is not blocked | `cobol-lint-baseline.json` | `python3 scripts/cobol_lint.py baseline` rewrites the file from current findings, including new ones. The shrink-only policy in `AGENTS.md` is enforced only by review. | Check the baseline diff in every pull request. See [COBOL linter](systems--cobol-linter). |
| JCL changes are not tested | `tools/carddemo.py` | Jobs are emulated from DD names copied out of the JCL. Editing a `.jcl` file changes nothing locally, and editing a job definition in `tools/carddemo.py` does not change the JCL. | Keep both in step by hand. See [job emulation](systems--local-toolchain--job-emulation). |
| Inventory must be regenerated | `docs/inventory.md` | Adding, removing or renaming a program, copybook, mapset, CSD definition or job without running `python3 scripts/gen_inventory.py` fails `make docs-check` and CI. | Regenerate and commit the file with the change. |

## Optional modules

The module READMEs and the code disagree in places. Trust the code.

| Pitfall | Where | What happens |
|:--|:--|:--|
| DB2 entry name | `app/app-authorization-ims-db2-mq/README.md` lines 177-187, `app/app-authorization-ims-db2-mq/csd/CRDDEMO2.csd` line 69 | The README defines `DB2ENTRY(DB201PLN)`; the CSD defines `AWS01PLN`. |
| PSB roles | `app/app-authorization-ims-db2-mq/README.md` line 265 | The README lists `PSBPAUTL` as the online PSB. Every IMS program in the module, online and batch, names `PSBPAUTB`, and `PSBPAUTL.psb` is a load PSB. |
| MQ queue names | `app/app-vsam-mq/README.md` lines 51-72, `app/app-vsam-mq/cbl/CODATE01.cbl` line 147, `app/app-vsam-mq/cbl/COACCT01.cbl` line 198 | The README defines `CARDDEMO.REQUEST.QUEUE` and `CARDDEMO.RESPONSE.QUEUE` and MQCONN and MQQUEUE resources. The programs are trigger-started listeners that read the input queue name from the trigger message and hardcode reply queues `CARD.DEMO.REPLY.DATE`, `CARD.DEMO.REPLY.ACCT` and `CARD.DEMO.ERROR`. `app/app-vsam-mq/csd/CRDDEMOM.csd` has no MQCONN or MQQUEUE definitions. |

See [optional modules](optional-modules) for what each module does.
