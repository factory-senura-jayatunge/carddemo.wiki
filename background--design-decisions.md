# Design decisions

This page collects the design choices that are visible in CardDemo's code and documentation, with the files that show each one. Where the repository states the reason, the page quotes it; where the reason is inferred from the code, the text says so.

The first group comes from the original mainframe application. The second group comes from the `agent-readiness-tooling` branch, which had to make the batch code run and test on a workstation. For the history behind both, see [lore](lore).

## Mainframe application

### Pseudo-conversational CICS with one shared COMMAREA

All 17 core online programs in `app/cbl/` test `EIBCALEN` to tell a first entry from a re-entry, end each interaction with `EXEC CICS RETURN TRANSID(...) COMMAREA(...)`, and move between screens with `EXEC CICS XCTL`. No task stays alive while the user reads a screen. State that must survive between screens lives in one layout, `app/cpy/COCOM01Y.cpy`: from and to transaction and program (`CDEMO-FROM-TRANID`, `CDEMO-TO-PROGRAM`), user id and type, a program context flag, customer, account and card ids, and the last map and mapset. `docs/inventory.md` shows `COCOM01Y` copied by 21 programs, including the screens in two optional modules.

The likely reason is the standard one for CICS: pseudo-conversational programs hold no resources between screens. The cost is that every program depends on the same layout, so a change to `app/cpy/COCOM01Y.cpy` touches every screen. See [online CICS layer](systems--online-cics).

### VSAM KSDS files with alternate indexes

Master data is in VSAM key-sequenced data sets defined by IDCAMS in the load jobs (for example `app/jcl/ACCTFILE.jcl`, `app/jcl/CARDFILE.jcl`, `app/jcl/XREFFILE.jcl`). Secondary access paths are alternate indexes with a `PATH`: card by account in `app/jcl/CARDFILE.jcl` (`KEYS(11 16)`), cross-reference by account in `app/jcl/XREFFILE.jcl`, and transactions by processing timestamp in `app/jcl/TRANFILE.jcl` and `app/jcl/TRANIDX.jcl`. CICS reaches the indexes through the `CARDAIX` and `CXACAIX` FILE definitions in `app/csd/CARDDEMO.CSD`. There is no relational database in the base application; DB2 appears only in the optional modules. See [VSAM data stores](systems--vsam-data-stores).

### Optional modules isolated from the base application

The three modules under `app/app-authorization-ims-db2-mq/`, `app/app-transaction-type-db2/` and `app/app-vsam-mq/` each carry their own `cbl/`, `cpy/`, `csd/` and `jcl/` folders and README. The base application never copies a module copybook or calls a module program, and the modules do not use each other. The tooling branch turned this into the `module-boundary` lint rule (severity error) in `docs/linting.md`, which says "These are the boundaries the code follows today." Modules may use base copybooks such as `app/cpy/CVACT01Y.cpy`. The inferred reason is that a site can install the base application without DB2, IMS or MQ. See [optional modules](optional-modules).

### Batch error handling through LE abends

Batch programs check `FILE STATUS` after each I/O, keep a result in `APPL-RESULT` (0 ok, 16 end of file, 12 error), and on failure perform `9910-DISPLAY-IO-STATUS` and `9999-ABEND-PROGRAM`, which calls the LE service `CEE3ABD` (for example `app/cbl/CBTRN02C.cbl`). A failed job therefore ends with an abend code that the scheduler and operators see, rather than a return code that a later step might ignore.

## Local toolchain

### ASCII data that keeps overpunch signs, compiled with `-fsign=EBCDIC`

The local sample data in `app/data/ASCII/` is the ASCII counterpart of the EBCDIC files in `app/data/EBCDIC/`, but signed zoned-decimal fields keep the mainframe overpunch characters: the first account in `app/data/ASCII/acctdata.txt` ends its balance fields with `{`. `tools/batch-programs.toml` compiles every program with `-std=ibm -fsign=EBCDIC -ftab-width=4`, and `AGENTS.md` states that `-fsign=EBCDIC` "is required because the ASCII sample data keeps mainframe zoned-decimal overpunch signs". The choice keeps the data files byte-for-byte meaningful to the unchanged COBOL. `-ftab-width=4` exists because `app/cpy/CUSTREC.cpy` is tab-indented and `app/cbl/CBSTM03A.CBL` only compiles with 4-column tabs (`docs/linting.md`).

### Shims instead of LE and assembler

The batch programs call `CEE3ABD`, `CEEDAYS` (from `app/cbl/CSUTLDTC.cbl`), the assembler date routine `app/asm/COBDATFT.asm` and the wait routine `app/asm/MVSWAIT.asm`. None of these exist outside z/OS. Instead of editing the callers, the toolchain links COBOL stand-ins from `tools/shims/` (`CEE3ABD.cbl`, `CEEDAYS.cbl`, `COBDATFT.cbl`, `MVSWAIT.cbl`), declared as `[[shim]]` entries in `tools/batch-programs.toml`. `app/cbl/CBACT04C.cbl` reads a JCL `PARM`, which GnuCOBOL does not supply, so it runs through the driver `tools/drivers/PARMRUN.cbl`. The application source stays as it would be on the mainframe. See [shims and drivers](systems--local-toolchain--shims-and-drivers).

### JCL emulation instead of execution

JCL is never interpreted. `tools/carddemo.py` defines each runnable job (READACCT, READCARD, READXREF, READCUST, POSTTRAN, TRANVALD, INTCALC, TRANREPT, CBEXPORT, CBIMPORT, WAITSTEP) with the DD names from its JCL, copies fresh sample data into `build/run/<JOB>`, and passes each DD as an environment variable. Dependencies are explicit: TRANREPT and CBEXPORT run POSTTRAN first, and CBIMPORT runs CBEXPORT first. The trade-off is that utility steps (IDCAMS, SORT, IEBGENER) and JCL-level conditions are not exercised. See [job emulation](systems--local-toolchain--job-emulation).

### An independent oracle instead of golden output

Integration tests do not compare against captured program output. `tests/oracle.py` says its layouts "come from parsing the copybooks in app/cpy (not from the programs or from tools/carddemo.py)" and decodes zoned decimals with the overpunch convention, "so tests can compare program output with expectations computed straight from the source data." A golden file would have frozen whatever the program did, including its bugs. Computing expectations from the data instead means a test can disagree with the program, which is presumably how the tooling commit found the batch defects it fixed. See [testing](how-to-contribute--testing).

### Paragraph coverage from `-ftrace`

GnuCOBOL has no line coverage, as `tests/paracov.py` notes. `make build-trace` compiles with `-ftrace` (`tools/carddemo.py` line 231), each run writes one trace line per paragraph entered, and `tests/paracov.py` counts the share of program entries and paragraphs reached. A full `make test` fails below `min_percent = 85` in `tests/test-config.toml`. Paragraphs are the smallest unit the compiler reports, which is why coverage is measured in paragraphs rather than lines.

### A shrink-only lint baseline

When the linter arrived, the sources already had 2,626 findings. `docs/linting.md` explains that `cobol-lint-baseline.json` records them by path, rule and a fingerprint of the normalised line ("A known finding therefore stays known when lines move"), and that `check`, CI and the pre-commit hook fail only on findings that are not in the baseline. The shrink-only rule ("The baseline may only shrink") is a policy in `AGENTS.md` and `.factory/skills/fix-lint-finding/SKILL.md`; no script rejects a baseline that grows, so reviewers have to check the diff. This let the linter be strict for new code without reformatting the legacy sources. See [COBOL linter](systems--cobol-linter).

### A generated inventory

`docs/inventory.md` is produced by `scripts/gen_inventory.py` from the sources: programs, transactions, mapsets, CSD definitions, JCL jobs, procedures and copybooks, with "Used by" cross-references. `make docs-check` runs `python3 scripts/gen_inventory.py --check`, and the `docs-check` job in `.github/workflows/ci.yml` fails when the file is stale. A hand-written inventory (the README has one) drifts; the generated one cannot be merged out of date. See [docs automation](systems--docs-automation).

### Business date pinned to 2022-07-06

`tools/carddemo.py` sets `DEFAULT_BUSINESS_DATE = "2022-07-06"` and passes it to the programs as `COB_CURRENT_DATE`, overridable with `CARDDEMO_BUSINESS_DATE` (`now` uses the system clock). `AGENTS.md` calls it "the sample data's posting day", and the TRANREPT report window in `tools/carddemo.py` ends on the same date. Without the pin, expiry checks in `app/cbl/CBTRN02C.cbl` and date-dependent output would change every day and the oracle's expectations would drift.

## Related pages

- [Pitfalls](background--pitfalls): what these decisions mean in practice
- [Local toolchain](systems--local-toolchain)
- [Architecture](overview--architecture)
