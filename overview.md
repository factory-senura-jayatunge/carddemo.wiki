# CardDemo overview

CardDemo is an AWS sample mainframe application that simulates a credit card management system. It is written in COBOL for CICS and batch, keeps its data in VSAM files, and runs its batch cycle through JCL. Its purpose is to give mainframe migration and modernization tools a realistic target to analyze, transform, test and migrate.

## What it does

A cardholder or an administrator signs on to a CICS terminal application (transaction `CC00`, program `app/cbl/COSGN00C.cbl`). Regular users can view and update accounts, list and update credit cards, browse and add transactions, request transaction reports, and pay a bill. Administrators manage the sign-on users. A nightly batch cycle posts the day's transactions, calculates interest, combines and backs up transaction files, and prints statements and reports.

Three optional modules extend the base application with other mainframe technologies:

| Module | Adds | Page |
|:--|:--|:--|
| `app/app-authorization-ims-db2-mq/` | Card authorization requests over MQ, pending authorizations in IMS DB, fraud flags in DB2 | [Pending authorizations](optional-modules--authorization-ims-db2-mq) |
| `app/app-transaction-type-db2/` | Transaction type maintenance in DB2 tables, online and batch | [Transaction type management](optional-modules--transaction-type-db2) |
| `app/app-vsam-mq/` | System date and account inquiry over MQ request/reply | [Account and date inquiry over MQ](optional-modules--vsam-mq) |

The README says the code "intentionally incorporates various coding styles and patterns" so that analysis tools meet the variety they would find in a real estate (`README.md`). Expect older descriptive paragraph names next to numbered ones, and different error-handling styles between programs.

## Who uses it

- Teams evaluating mainframe modernization tooling (discovery, refactoring, replatforming, testing). The `samples/m2/` folder has runtime archives for AWS Mainframe Modernization with Micro Focus and UniKix.
- Developers and AI agents working on this fork. The `agent-readiness-tooling` branch adds a local GnuCOBOL toolchain, a test suite, a linter, CI and documentation, so the batch programs can be built and tested on a laptop. See [Local toolchain](systems--local-toolchain).

## What runs where

| Part | On a mainframe | On a workstation (this fork) |
|:--|:--|:--|
| Batch programs without CICS, DB2, IMS or MQ | Compiled with the sample procs in `samples/proc/`, run by JCL in `app/jcl/` | Built and run with GnuCOBOL 3.2 by `tools/carddemo.py`; CBSTM03A compiles but does not run |
| CICS online programs and BMS maps | CICS region with `app/csd/CARDDEMO.CSD` | Not built; linted only |
| Optional modules | CICS with DB2, IMS DB and MQ | Not built; linted only |

## Quick links

- [Architecture](overview--architecture): how the online, batch, data and tooling parts fit together
- [Getting started](overview--getting-started): install the toolchain, build, run a job, run the tests
- [Glossary](overview--glossary): mainframe and project terms
- [Features](features): every user-visible function, online and batch
- [Records](records): the record layouts that define the data model
- [How to contribute](how-to-contribute): definition of done and workflow
- Repository docs: `AGENTS.md` (commands and conventions), `docs/inventory.md` (generated cross-reference of programs, transactions, mapsets, jobs and copybooks), `docs/runbooks/README.md`, `docs/security/secrets.md`

## Key source files

| File | Purpose |
|:--|:--|
| `README.md` | Installation on a mainframe, job sequences, application inventory, screens |
| `AGENTS.md` | Setup, commands, definition of done and conventions for the local toolchain |
| `docs/inventory.md` | Generated inventory of every program, transaction, mapset, CSD definition, JCL job and copybook |
| `app/cbl/COSGN00C.cbl` | Sign-on program, the entry point of the online application |
| `app/jcl/POSTTRAN.jcl` | The core batch job that posts daily transactions |
| `tools/carddemo.py` | Local build and batch runner |
