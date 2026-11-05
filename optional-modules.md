# Optional modules

CardDemo ships three optional extensions under `app/app-*` that add IBM DB2, IMS DB and IBM MQ to the VSAM and CICS base application. Each module is installed separately on a mainframe on top of the base application, and none of them is compiled or run by the local GnuCOBOL toolchain.

Active contributors: Arunkumar Selvam, Sanjay Rao

## Purpose

The base application uses only COBOL, CICS, VSAM, JCL and BMS (see [Online CICS layer](systems--online-cics) and [Batch cycle](systems--batch-cycle)). The optional modules show how the same application looks when it also uses the other common mainframe data and messaging products, so that migration and modernization tools can be tested against them:

- **Pending authorizations** (`app/app-authorization-ims-db2-mq/`) receives card authorization requests over MQ, decides approve or decline, stores pending authorizations in an IMS hierarchical database, and records fraud cases in a DB2 table.
- **Transaction type management** (`app/app-transaction-type-db2/`) keeps the transaction type reference data in DB2 tables, maintains it online and in batch, and extracts it back to the sequential files the base batch loads into VSAM.
- **Account and date inquiry over MQ** (`app/app-vsam-mq/`) answers MQ request messages with the system date or an account record read from VSAM.

## Directory layout

```
app/
├── app-authorization-ims-db2-mq/   bms/ cbl/ cpy/ cpy-bms/ csd/ data/ dcl/ ddl/ ims/ jcl/ README.md
├── app-transaction-type-db2/       bms/ cbl/ cpy/ cpy-bms/ csd/ ctl/ dcl/ ddl/ jcl/ README.md
└── app-vsam-mq/                    cbl/ csd/ README.md
```

## Module comparison

| Module | Technologies | Transactions | Batch jobs | Page |
|:--|:--|:--|:--|:--|
| `app/app-authorization-ims-db2-mq/` | CICS, MQ, IMS DB (HIDAM, GSAM), DB2, VSAM | CP00 (`COPAUA0C`), CPVS (`COPAUS0C`), CPVD (`COPAUS1C`, links to `COPAUS2C`) | CBPAUP0J (purge), LOADPADB, UNLDPADB, UNLDGSAM, DBPAUTP0 (IMS load and unload) | [Pending authorizations](optional-modules--authorization-ims-db2-mq) |
| `app/app-transaction-type-db2/` | CICS, DB2 (static SQL, cursors) | CTLI (`COTRTLIC`), CTTU (`COTRTUPC`) | CREADB21 (create and load DB2), MNTTRDB2 (`COBTUPDT`), TRANEXTR (extract to sequential files) | [Transaction type management](optional-modules--transaction-type-db2) |
| `app/app-vsam-mq/` | CICS, MQ, VSAM | CDRD (`CODATE01`), CDRA (`COACCT01`) | none | [Account and date inquiry over MQ](optional-modules--vsam-mq) |

The counts in the summary table of `docs/inventory.md` match: 4 online programs, 4 batch programs, 3 transactions, 2 mapsets, 5 JCL jobs and 12 copybooks for the authorization module; 2, 1, 2, 2, 3 and 6 for the transaction type module; 2 online programs and 2 transactions for the MQ module.

## How the base application reaches the modules

The base application never copies a module copybook or CALLs a module program. It reaches the online parts only through menu entries that hold a program name as data, followed by `EXEC CICS XCTL`. See [Sign-on and menus](features--sign-on-and-menus) for the menus themselves.

| Hook | Where | Behaviour when the module is not installed |
|:--|:--|:--|
| Main menu option 11, "Pending Authorization View", program `COPAUS0C`, user type `U` | `app/cpy/COMEN02Y.cpy` (`CDEMO-MENU-OPT-COUNT` is 11) | `app/cbl/COMEN01C.cbl` special-cases `COPAUS0C`: it runs `EXEC CICS INQUIRE PROGRAM(...) NOHANDLE` first and only XCTLs when `EIBRESP` is `NORMAL`. Otherwise it shows "This option Pending Authorization View is not installed..." in red. |
| Admin menu option 5, "Transaction Type List/Update (Db2)", program `COTRTLIC` | `app/cpy/COADM02Y.cpy` (count raised from 4 to 6, marked "Option added for Db2 release") | `app/cbl/COADM01C.cbl` registers `HANDLE CONDITION PGMIDERR(PGMIDERR-ERR-PARA)` and XCTLs directly. If the program is not defined, the PGMIDERR handler shows "This option is not installed ...". |
| Admin menu option 6, "Transaction Type Maintenance (Db2)", program `COTRTUPC` | `app/cpy/COADM02Y.cpy` | Same PGMIDERR handling as option 5. |

The README says the same thing from the user side: option 11 needs the authorization module, and admin options 5 and 6 need the transaction type module. The MQ module has no menu entry; its transactions are started by MQ triggers.

The modules, in turn, reuse the base application freely: shared commarea `app/cpy/COCOM01Y.cpy`, record layouts such as `app/cpy/CVACT01Y.cpy` (account), `app/cpy/CVACT03Y.cpy` (card cross-reference) and `app/cpy/CVCUS01Y.cpy` (customer), the VSAM files ACCTDAT, CUSTDAT, CCXREF and CXACAIX, and the title and message copybooks. See [Account and customer](records--account-and-customer).

## Module boundary rules

Two rules hold today and the linter enforces them as the `module-boundary` rule (severity error), described in `docs/linting.md` and implemented in `scripts/cobol_lint.py`:

1. The base application (`app/cbl`, `app/cpy` and the other non-module directories) must not copy a copybook or CALL a program that exists only in an `app/app-*` module.
2. One module must not copy from or CALL into another module.

A module may use the base application. `module_of()` in `scripts/cobol_lint.py` assigns every path of the form `app/app-<name>/...` to module `app-<name>` and everything else to `base`. `_boundary()` accepts a dependency when the owner of the target is the source's own module or `base`, and reports any other owner. Because the menu hooks hold program names as literal data in `COMEN02Y` and `COADM02Y` and use XCTL rather than CALL, they are not dependencies in this sense and the rule does not flag them. See [COBOL linter](systems--cobol-linter).

## What runs locally

Nothing in the three modules is built or executed locally. `tools/batch-programs.toml` lists every module program in an `[[exclude]]` block with its reason, and `make list` prints them:

| Module | Excluded sources | Reason in `tools/batch-programs.toml` |
|:--|:--|:--|
| Authorization | `CBPAUP0C`, `COPAUA0C`, `COPAUS0C`, `COPAUS1C`, `COPAUS2C`, `DBUNLDGS`, `PAUDBLOD`, `PAUDBUNL` | Optional IMS/Db2/MQ authorization module (EXEC CICS, EXEC SQL and DL/I calls need CICS, Db2 and IMS) |
| Transaction type | `COBTUPDT`, `COTRTLIC`, `COTRTUPC` | Optional Db2 transaction-type module (EXEC SQL needs the Db2 precompiler; online parts need CICS) |
| VSAM and MQ | `COACCT01`, `CODATE01` | Optional VSAM/MQ module (EXEC CICS plus IBM MQ API calls) |

The linter still reads every module source for format, naming and boundary rules. Its cobc syntax check covers `app/app-*/cbl`, but skips and reports as skipped any program containing `EXEC CICS`, `EXEC SQL` or `EXEC DLI`. The IMS load and unload programs use `CALL 'CBLTDLI'` instead of `EXEC DLI`, so they are syntax-checked, although they cannot run. The IBM MQ copybooks (`CMQV`, `CMQODV`, `CMQMDV` and so on), `SQLCA`, `DFHAID` and `DFHBMSCA` are supplied by the products and are not in the repository.

## Integration points

- **VSAM files.** `COPAUA0C`, `COPAUS0C` and `COACCT01` read the base files ACCTDAT, CUSTDAT, CCXREF and CXACAIX through CICS file control. See [VSAM data stores](systems--vsam-data-stores).
- **Reference data.** `app/app-transaction-type-db2/jcl/TRANEXTR.jcl` recreates `AWS.M2.CARDDEMO.TRANTYPE.PS` and `AWS.M2.CARDDEMO.TRANCATG.PS`, the inputs of the base TRANTYPE and TRANCATG load jobs. See [Reference data](records--reference-data).
- **Scheduling and operations.** The authorization purge job CBPAUP0J appears in the CA7 definitions and has its own runbook. See [Operations](operations).

## Entry points for modification

- To add or remove a menu hook, edit the option table in `app/cpy/COMEN02Y.cpy` or `app/cpy/COADM02Y.cpy` and its count field. Keep the "not installed" handling in `app/cbl/COMEN01C.cbl` or `app/cbl/COADM01C.cbl` in mind.
- To add a new module, create `app/app-<name>/` with the same subdirectory names, list its programs in `tools/batch-programs.toml` (as `[[program]]` or `[[exclude]]` with a reason), and regenerate `docs/inventory.md` with `python3 scripts/gen_inventory.py`.

## Key source files

| File | Purpose |
|:--|:--|
| `app/cpy/COMEN02Y.cpy` | Main menu options, including option 11 for `COPAUS0C` |
| `app/cpy/COADM02Y.cpy` | Admin menu options, including options 5 and 6 for `COTRTLIC` and `COTRTUPC` |
| `app/cbl/COMEN01C.cbl` | Main menu; `INQUIRE PROGRAM` check before XCTL to `COPAUS0C` |
| `app/cbl/COADM01C.cbl` | Admin menu; `PGMIDERR` handler for missing programs |
| `tools/batch-programs.toml` | `[[exclude]]` entries and reasons for every module program |
| `scripts/cobol_lint.py` | `module_of()` and `_boundary()` implement the `module-boundary` rule |
| `docs/linting.md` | Description of the `module-boundary` rule |
| `docs/inventory.md` | Generated per-module counts of programs, transactions, mapsets, jobs and copybooks |
| `app/app-authorization-ims-db2-mq/README.md` | Installation guide for the authorization module |
| `app/app-transaction-type-db2/README.md` | Installation guide for the transaction type module |
| `app/app-vsam-mq/README.md` | Installation guide for the MQ inquiry module |
