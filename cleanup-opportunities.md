# Cleanup opportunities

This page lists code, files and documentation in CardDemo that are unused, out of date or carry known lint debt, with the evidence for each. It is a starting point for cleanup work, not a list of approved changes: some items exist on purpose in a sample meant to exercise migration tools.

Figures come from the snapshot at commit b5e0139, `cobol-lint-baseline.json` and the output of `python3 scripts/cobol_lint.py report`. For behaviour that is wrong rather than unused, see [pitfalls](background--pitfalls). For size and activity figures, see [by the numbers](by-the-numbers).

## Dead ends

| Item | Where | Evidence | Suggested action |
|:--|:--|:--|:--|
| Unused copybook `UNUSED1Y` | `app/cpy/UNUSED1Y.cpy` | `docs/inventory.md` reports it "is not copied by any program or copybook". Its fields match `app/cpy/CSUSR01Y.cpy` one for one under different names (`UNUSED-ID` for `SEC-USR-ID` and so on). It carries the baseline's only `unused-copybook` finding and a `copybook-prefix` finding. | Delete, regenerate `docs/inventory.md` and the baseline. |
| CSD entry with no source | `app/csd/CARDDEMO.CSD` lines 211 and 388 | Program `COCRDSEC` and its transaction `CDV1` are defined, but there is no `COCRDSEC` source anywhere in the repository. `docs/inventory.md` lists `CDV1` with no function or mapset. | Remove both definitions, or add a note if the program exists only at some installations. |
| Stale CSD job | `app/jcl/CBADMCDJ.jcl` | The DFHCSDUP job defines programs that do not exist (`COACT00C`, `COACTDEC`, `COTRNVWC`, `COTRNVDC`, `COTRNATC`, `COADM00C`, `COTSTP1C` to `COTSTP4C`) and mapsets that do not exist (`COSGN00M`, `COACT00S`, `COACTDES`, `COTSTP1S` to `COTSTP4S` and others). `COACT00C`, `COACTVWC`, `COACTUPC`, `COACTDEC` and four mapsets are defined twice (for example lines 101 and 110). Only `COSGN00C`, `COACTVWC`, `COACTUPC`, `COTRN00C` and `COBIL00C` match real programs. `app/csd/CARDDEMO.CSD` is the current definition. | Regenerate the job from `app/csd/CARDDEMO.CSD`, or delete it. |
| Unused card AIX path | `app/cbl/COCRDSLC.cbl` lines 779-810 | `9150-GETCARD-BYACCT` is the only code that reads `CARDAIX` (through `LIT-CARDFILENAME-ACCT-PATH`), and no statement performs it. `app/cbl/COCRDLIC.cbl`, `app/cbl/COCRDUPC.cbl`, `app/cbl/COACTVWC.cbl` and `app/cbl/COACTUPC.cbl` declare the same `CARDAIX` literal and never use it. | Remove the paragraph and literals, or wire up the card-by-account lookup. The `CARDAIX` FILE in the CSD would then be unused too. |
| Duplicate control card | `app/app-transaction-type-db2/ctl/REPROCT.ctl` | Identical to `app/ctl/REPROCT.ctl` (`diff` finds no difference). The base copy is read by `app/proc/REPROC.prc` (`DSN=&CNTLLIB(REPROCT)`); nothing in the transaction-type module refers to either. | Delete the module copy. |
| Duplicate EBCDIC data set | `app/data/EBCDIC/AWS.M2.CARDDEMO.ACCDATA.PS` | Byte-identical to `app/data/EBCDIC/AWS.M2.CARDDEMO.ACCTDATA.PS`. Commit c5578b0 added the correctly named file without removing the old one. The README lists only `ACCTDATA`. | Delete `ACCDATA`. |
| Misspelled data set qualifier | `app/jcl/FTPJCL.JCL` line 52, `app/jcl/INTRDRJ1.JCL` lines 8-9, `app/jcl/INTRDRJ2.JCL` lines 9-10 | These jobs use `AWS.M2.CARDEMO.FTP.TEST` (one `D`), while every other job uses `AWS.M2.CARDDEMO`. `app/jcl/INTRDRJ1.JCL` mixes both: it reads `AWS.M2.CARDEMO.FTP.TEST` and submits a member of `AWS.M2.CARDDEMO.JCL`. | Rename to `AWS.M2.CARDDEMO.FTP.TEST` if the FTP and internal reader demos are kept. |
| Empty fees paragraph | `app/cbl/CBACT04C.cbl` lines 520-522 | `1400-COMPUTE-FEES` is performed but contains only `* To be implemented` and `EXIT`. | Implement fees or remove the paragraph and its `PERFORM`. |
| Placeholder validation | `app/cbl/CBIMPORT.cbl` lines 459-462 | `3000-VALIDATE-IMPORT` only displays that validation passed. | Implement checks or rename the paragraph so it does not claim to validate. |
| Legacy mainframe scripts | `scripts/remote_compile.sh`, `scripts/remote_refresh.sh`, `scripts/remote_submit.sh`, `scripts/run_full_batch.sh`, `scripts/run_interest_calc.sh`, `scripts/run_posting.sh`, `scripts/upld_module.sh` | They drive a real mainframe through an FTP tunnel. `AGENTS.md` says they "do not run locally", and the `Makefile` does not call them. | Keep if anyone still uses the tunnel; otherwise move to an archive folder. |
| Legacy local helpers | `scripts/local_compile.sh`, `scripts/git-addSrcVersionInfo.sh`, `scripts/pad.awk`, `scripts/markers/` (45 empty files), `scripts/compile_batch.jcl.template` | `AGENTS.md` calls the first four "legacy helpers that the local build does not use". `scripts/git-addSrcVersionInfo.sh` writes the `Ver:` stamps at the end of sources (see [lore](lore)). | Delete `scripts/markers/` if nothing outside the repository reads it; keep the stamp script only if stamps are still wanted. |
| Unread skill evals | `.factory/skills/add-batch-test/evals/trigger-tests.yaml`, `.factory/skills/fix-lint-finding/evals/trigger-tests.yaml`, `.factory/skills/run-batch-job/evals/trigger-tests.yaml` | No script, test or workflow in the repository reads them. They may be read by external skill tooling. | Leave, or document what consumes them. |

The baseline also records 21 `unreferenced-paragraph` findings, paragraphs that nothing performs or jumps to. The largest groups are in `app/cbl/COACTVWC.cbl` (4), `app/cbl/COCRDLIC.cbl` (4), `app/cbl/COCRDSLC.cbl` (2, including `9150-GETCARD-BYACCT`), `app/app-authorization-ims-db2-mq/cbl/COPAUA0C.cbl` (2) and `app/app-transaction-type-db2/cbl/COTRTLIC.cbl` (2). `python3 scripts/cobol_lint.py check --no-baseline --rule unreferenced-paragraph` lists them with line numbers.

## Lint debt

`cobol-lint-baseline.json` holds 2,626 findings in 115 files, all accepted when the [COBOL linter](systems--cobol-linter) was introduced. `python3 scripts/cobol_lint.py report` on the snapshot shows the same 2,626, none of them new.

| Rule | Findings | Notes |
|:--|--:|:--|
| `trailing-whitespace` | 1,341 | Mechanical; `python3 scripts/cobol_lint.py fix FILE` removes it |
| `tab-character` | 1,051 | 1,033 in `app/cpy/CSLKPCDY.cpy`, 17 in `app/cpy/CUSTREC.cpy`, 1 in `app/app-transaction-type-db2/cbl/COTRTLIC.cbl` |
| `duplicate-block` | 99 | Repeated blocks of 12 or more normalised procedure lines, in one program or across programs |
| `paragraph-naming` | 45 | Names over 30 characters or with `_`, or non-`NNNN-NAME` paragraphs in programs that mostly use that style |
| `unreferenced-paragraph` | 21 | See above |
| `paragraph-complexity` | 18 | Cyclomatic complexity over 20 |
| `text-past-column-72` | 16 | Columns 73-80 hold text that is not a sequence number or change tag, usually code running off the code area |
| `sensitive-display` | 8 | Error-severity rule: `app/cbl/CBTRN01C.cbl` (3), `app/cbl/CBTRN03C.cbl` (2), `app/cbl/CBACT02C.cbl`, `app/cbl/CBACT03C.cbl`, `app/cbl/CBCUS01C.cbl` (1 each) display records with card or customer data |
| `n-plus-one` | 5 | Database calls inside a read loop, in `app/app-transaction-type-db2/cbl/COBTUPDT.cbl` (3) and `app/app-authorization-ims-db2-mq/cbl/CBPAUP0C.cbl` (2) |
| `crlf-line-ending` | 5 | |
| `program-complexity`, `cobc-warning` | 4 each | Complexity over 150 in `app/cbl/COACTUPC.cbl`, `app/cbl/COCRDUPC.cbl`, `app/app-transaction-type-db2/cbl/COTRTLIC.cbl`, `app/app-transaction-type-db2/cbl/COTRTUPC.cbl`; GnuCOBOL warnings in `DBUNLDGS`, `PAUDBLOD`, `PAUDBUNL` and the copybook `IMSFUNCS` of the authorization module |
| `missing-final-newline` | 3 | |
| `copybook-prefix` | 2 | `app/cpy/UNUSED1Y.cpy`, `app/app-authorization-ims-db2-mq/dcl/AUTHFRDS.dcl` |
| `sequence-area-text`, `source-size`, `duplicate-paragraph`, `unused-copybook` | 1 each | `source-size` is `app/cbl/COACTUPC.cbl` |

About half of the findings are in seven files:

| File | Findings |
|:--|--:|
| `app/cpy/CSLKPCDY.cpy` | 1,053 |
| `app/cbl/CBEXPORT.cbl` | 80 |
| `app/cbl/CBIMPORT.cbl` | 52 |
| `app/cbl/CSUTLDTC.cbl` | 43 |
| `app/cbl/COACTUPC.cbl` | 40 |
| `app/cbl/COACTVWC.cbl` | 39 |
| `app/cbl/CBTRN02C.cbl` | 33 |

The quickest win is the whitespace and tab findings (91% of the baseline): fixing `app/cpy/CSLKPCDY.cpy` alone removes 40% of it. The highest-value fix is the eight `sensitive-display` findings, because that rule exists to keep card numbers and SSNs out of job logs (see [security](security)). After any fix, run `python3 scripts/cobol_lint.py baseline` and confirm the diff only removes entries; the `fix-lint-finding` skill in `.factory/skills/fix-lint-finding/SKILL.md` describes the procedure.

## Complexity hotspots

From `python3 scripts/cobol_lint.py report` (complexity as defined in `docs/linting.md`: 1 plus each `IF`, `WHEN`, `UNTIL`, `AND` and `OR`) and `wc -l`:

| Program | Lines | Program complexity | Most complex paragraph |
|:--|--:|--:|:--|
| `app/cbl/COACTUPC.cbl` | 4,236 | 438 | `1100-RECEIVE-MAP` (93), `3300-SETUP-SCREEN-ATTRS` (92) |
| `app/app-transaction-type-db2/cbl/COTRTLIC.cbl` | 2,098 | 226 | `0000-MAIN` (69) |
| `app/app-transaction-type-db2/cbl/COTRTUPC.cbl` | 1,702 | 218 | `0000-MAIN` (41) |
| `app/cbl/COCRDUPC.cbl` | 1,560 | 180 | `3300-SETUP-SCREEN-ATTRS` (45) |
| `app/cbl/COCRDLIC.cbl` | 1,459 | 134 | `0000-MAIN` (35) |
| `app/cbl/COUSR00C.cbl` | 695 | 107 | |
| `app/cbl/COTRN00C.cbl` | 699 | 106 | |
| `app/cbl/COTRN02C.cbl` | 783 | 82 | `VALIDATE-INPUT-DATA-FIELDS` (46) |

`app/cbl/COACTUPC.cbl` is a fifth of the core COBOL by lines and twice as complex as the next program. Most of its weight is field-by-field screen validation and attribute setting, and it copies `app/cpy/CSLKPCDY.cpy` (1,318 lines of area-code and state lookups). Splitting the validation into a callable module would shrink it, but none of the online programs can be compiled or tested locally, so any refactor needs a CICS region to verify. See [account management](features--account-management).

## Documentation drift

| Topic | Documentation | Code |
|:--|:--|:--|
| CLOSEFIL and OPENFIL | `README.md` lines 366 and 371 list them as `IEFBR14` jobs | `app/jcl/CLOSEFIL.jcl` runs `PGM=SDSF` with CEMT commands for five files |
| Card list filtering | Header of `app/cbl/COCRDLIC.cbl` (and its row in `docs/inventory.md`) says admins see all cards and users only their account's | No code tests the user type |
| Menu copybook | `app/cpy/COMEN02Y.cpy` header says "Admin Menu Options" | It is the regular user's menu, copied only by `app/cbl/COMEN01C.cbl` |
| Bill payment header | `app/cbl/COBIL00C.cbl` line 6, "tractionsaction" | Typo, repeated in `docs/inventory.md` because the inventory copies headers |
| DB2 entry | `app/app-authorization-ims-db2-mq/README.md` uses `DB201PLN` | `app/app-authorization-ims-db2-mq/csd/CRDDEMO2.csd` defines `AWS01PLN` |
| Online PSB | `app/app-authorization-ims-db2-mq/README.md` line 265 says `PSBPAUTL` is for online processing | The online programs use `PSBPAUTB` |
| MQ queues | `app/app-vsam-mq/README.md` defines `CARDDEMO.REQUEST.QUEUE`, `CARDDEMO.RESPONSE.QUEUE` and MQCONN/MQQUEUE resources | `app/app-vsam-mq/cbl/CODATE01.cbl` and `app/app-vsam-mq/cbl/COACCT01.cbl` hardcode `CARD.DEMO.REPLY.*` and `CARD.DEMO.ERROR`; `app/app-vsam-mq/csd/CRDDEMOM.csd` has no MQ resources |
| TRANREPT procedure | Member `app/proc/TRANREPT.prc` | Its PROC statement is named `REPROC` |

Header comments flow into `docs/inventory.md` through `scripts/gen_inventory.py`, so fixing a header and regenerating the inventory fixes both.

## Tech-debt markers

There are no `TODO`, `FIXME` or `HACK` comments in `app/`, and `python3 scripts/cobol_lint.py report` ends with "tech-debt markers: none". The only comment of that kind is `* To be implemented` in `app/cbl/CBACT04C.cbl` line 521, which the `tech-debt-marker` rule does not look for (it matches `TODO`, `FIXME`, `HACK` and `XXX`). Debt in this repository has to be found by reading the code, which is why this page and [pitfalls](background--pitfalls) exist.

## Tooling gaps

| Gap | Evidence |
|:--|:--|
| No direct test for the inventory generator | No file under `tests/` refers to `scripts/gen_inventory.py`; only `make docs-check` exercises it |
| Shrink-only baseline is policy, not a check | `python3 scripts/cobol_lint.py baseline` rewrites the file from current findings; no script compares it with the previous version |
