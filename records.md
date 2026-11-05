# Records

Active contributors: Abhijit Kshirsagar, Sanjay Rao, Arunkumar Selvam, vikas020487

CardDemo keeps its business data in fixed-length records whose layouts are COBOL copybooks in `app/cpy/`. This section documents each record layout as a domain object: its fields, byte offsets, keys, the file that holds it and the programs that copy it.

## Purpose

Every batch and online program that touches a VSAM file copies the same layout, so a copybook is the closest thing CardDemo has to a data model. Changing one changes every program in its "Used by programs" row of `docs/inventory.md`. The local test oracle (`tests/oracle.py`) parses these copybooks directly (`parse_copybook("CVACT01Y")` and so on) to compute expected results, so a layout change also changes the tests' expectations.

Offsets on these pages are 1-based byte positions, as in SORT control cards. IDCAMS `KEYS(length offset)` uses a 0-based offset, so `KEYS(11,25)` on the cross-reference alternate index starts at byte 26. Signed numeric fields such as `PIC S9(10)V99` are zoned decimal (one byte per digit, sign overpunched in the last byte), not packed. See [Pitfalls](background--pitfalls) for why the ASCII sample data keeps EBCDIC overpunch characters like `{`.

## Record relationships

```mermaid
graph LR
    CUST["CUSTOMER (CVCUS01Y, 500)"]
    XREF["CARD-XREF (CVACT03Y, 50)"]
    ACCT["ACCOUNT (CVACT01Y, 300)"]
    CARD["CARD (CVACT02Y, 150)"]
    DALY["DALYTRAN (CVTRA06Y, 350)"]
    TRAN["TRANSACT (CVTRA05Y, 350)"]
    TCAT["TCATBAL (CVTRA01Y, 50)"]
    DISC["DISCGRP (CVTRA02Y, 50)"]
    TTYP["TRANTYPE (CVTRA03Y, 60)"]
    TCATG["TRANCATG (CVTRA04Y, 60)"]
    USR["USRSEC (CSUSR01Y, 80)"]
    CUST -->|"XREF-CUST-ID"| XREF
    XREF -->|"XREF-ACCT-ID"| ACCT
    XREF -->|"XREF-CARD-NUM"| CARD
    CARD -->|"CARD-ACCT-ID"| ACCT
    DALY -->|"card number via XREF"| XREF
    DALY -->|"posted by POSTTRAN"| TRAN
    TRAN -->|"TRAN-CARD-NUM"| CARD
    ACCT -->|"account + type + category"| TCAT
    ACCT -->|"ACCT-GROUP-ID"| DISC
    TCAT -->|"type + category"| DISC
    TRAN -->|"TRAN-TYPE-CD"| TTYP
    TRAN -->|"type + category"| TCATG
```

The card cross-reference is the hub. A daily or online transaction carries only a card number; programs read `CARD-XREF-RECORD` by card number to find the account and customer. Batch interest calculation goes the other way and reads the cross-reference by account through its alternate index. `USRSEC` holds sign-on users and is not linked to customers or accounts.

## Record copybooks

| Copybook | Record (01 level) | Length | Description | Page |
|:--|:--|--:|:--|:--|
| `app/cpy/CVACT01Y.cpy` | `ACCOUNT-RECORD` | 300 | Account master: balances, limits, dates, disclosure group. | [Account and customer](records--account-and-customer) |
| `app/cpy/CVCUS01Y.cpy` | `CUSTOMER-RECORD` | 500 | Customer master: name, address, phones, SSN, FICO score. | [Account and customer](records--account-and-customer) |
| `app/cpy/CUSTREC.cpy` | `CUSTOMER-RECORD` | 500 | Older copy of the customer layout with tab characters, used only by `CBSTM03A`. | [Account and customer](records--account-and-customer) |
| `app/cpy/CVACT02Y.cpy` | `CARD-RECORD` | 150 | Card master: card number, account, CVV, embossed name, expiry. | [Card and cross-reference](records--card-and-xref) |
| `app/cpy/CVACT03Y.cpy` | `CARD-XREF-RECORD` | 50 | Card to customer and account cross-reference. | [Card and cross-reference](records--card-and-xref) |
| `app/cpy/CVCRD01Y.cpy` | `CC-WORK-AREAS` | 213 | Working storage for the online account and card screens (AID key, next program, messages, ids). Not a file record. | [Card and cross-reference](records--card-and-xref) |
| `app/cpy/CVTRA05Y.cpy` | `TRAN-RECORD` | 350 | Posted transaction (TRANSACT KSDS). | [Transactions](records--transactions) |
| `app/cpy/CVTRA06Y.cpy` | `DALYTRAN-RECORD` | 350 | Daily transaction input to POSTTRAN, same shape as `TRAN-RECORD`. | [Transactions](records--transactions) |
| `app/cpy/CVTRA07Y.cpy` | `REPORT-NAME-HEADER` and others | 133-byte lines | Print lines for the transaction detail report (TRANREPT). | [Transactions](records--transactions) |
| `app/cpy/CVTRA01Y.cpy` | `TRAN-CAT-BAL-RECORD` | 50 | Balance per account, transaction type and category (TCATBAL). | [Transactions](records--transactions) |
| `app/cpy/CVTRA02Y.cpy` | `DIS-GROUP-RECORD` | 50 | Disclosure group: interest rate per group, type and category. | [Reference data](records--reference-data) |
| `app/cpy/CVTRA03Y.cpy` | `TRAN-TYPE-RECORD` | 60 | Transaction type code and description. | [Reference data](records--reference-data) |
| `app/cpy/CVTRA04Y.cpy` | `TRAN-CAT-RECORD` | 60 | Transaction category per type, with description. | [Reference data](records--reference-data) |
| `app/cpy/CSUSR01Y.cpy` | `SEC-USER-DATA` | 80 | Sign-on user: id, names, password, type. | [User security](records--user-security) |
| `app/cpy/UNUSED1Y.cpy` | `UNUSED-DATA` | 80 | Field-for-field copy of `SEC-USER-DATA` with `UNUSED-` names. No program or copybook copies it (`docs/inventory.md` lists it as unreferenced). | [User security](records--user-security) |
| `app/cpy/COSTM01.CPY` | `TRNX-RECORD` | 350 | Transaction layout re-keyed by card number + transaction id, used by statements (`CBSTM03A`, `CBSTM03B`). | [Statements](features--statements) |
| `app/cpy/CVEXPORT.cpy` | `EXPORT-RECORD` | 500 | Multi-record export layout with `REDEFINES` per record type, COMP and COMP-3 fields. | [Data export and import](features--data-export-import) |

## Other copybooks in `app/cpy/`

These are not file records. They are shared working storage or procedure code for the online and batch programs.

| Copybook | Contents |
|:--|:--|
| `app/cpy/COCOM01Y.cpy` | `CARDDEMO-COMMAREA`, the commarea passed between every online program (see [Online CICS layer](systems--online-cics)). |
| `app/cpy/COMEN02Y.cpy`, `app/cpy/COADM02Y.cpy` | Main menu (11 options) and admin menu (6 options) tables. |
| `app/cpy/COTTL01Y.cpy` | Screen titles (`CCDA-SCREEN-TITLE`). |
| `app/cpy/CODATECN.cpy` | Date conversion parameter block for `COBDATFT`, used by `CBACT01C`. |
| `app/cpy/CSDAT01Y.cpy` | Current date and time work fields (`WS-DATE-TIME`). |
| `app/cpy/CSMSG01Y.cpy`, `app/cpy/CSMSG02Y.cpy` | Common screen messages; abend work area (`ABEND-DATA`). |
| `app/cpy/CSLKPCDY.cpy` | Lookup tables: North American phone area codes, US state codes, state plus zip prefix. |
| `app/cpy/CSSETATY.cpy`, `app/cpy/CSSTRPFY.cpy` | Field attribute setting and PF key storing code fragments. |
| `app/cpy/CSUTLDWY.cpy`, `app/cpy/CSUTLDPY.cpy` | Date validation working storage and paragraphs (`EDIT-DATE-CCYYMMDD`). |

## Where the records live

| Record | Dataset (VSAM) | Primary key | Alternate index | CICS FILE | Batch DD names |
|:--|:--|:--|:--|:--|:--|
| Account | `AWS.M2.CARDDEMO.ACCTDATA.VSAM.KSDS` | `ACCT-ID` (11) | none | `ACCTDAT` | `ACCTFILE` |
| Customer | `AWS.M2.CARDDEMO.CUSTDATA.VSAM.KSDS` | `CUST-ID` (9) | none | `CUSTDAT` | `CUSTFILE` |
| Card | `AWS.M2.CARDDEMO.CARDDATA.VSAM.KSDS` | `CARD-NUM` (16) | `CARD-ACCT-ID`, non-unique | `CARDDAT`, `CARDAIX` | `CARDFILE` |
| Card xref | `AWS.M2.CARDDEMO.CARDXREF.VSAM.KSDS` | `XREF-CARD-NUM` (16) | `XREF-ACCT-ID`, non-unique | `CCXREF`, `CXACAIX` | `XREFFILE`, `CARDXREF` |
| Transaction | `AWS.M2.CARDDEMO.TRANSACT.VSAM.KSDS` | `TRAN-ID` (16) | `TRAN-PROC-TS`, non-unique | `TRANSACT` | `TRANFILE`, `TRANSACT` |
| Category balance | `AWS.M2.CARDDEMO.TCATBALF.VSAM.KSDS` | `TRAN-CAT-KEY` (17) | none | none | `TCATBALF` |
| Disclosure group | `AWS.M2.CARDDEMO.DISCGRP.VSAM.KSDS` | `DIS-GROUP-KEY` (16) | none | none | `DISCGRP` |
| Transaction type | `AWS.M2.CARDDEMO.TRANTYPE.VSAM.KSDS` | `TRAN-TYPE` (2) | none | none | `TRANTYPE` |
| Transaction category | `AWS.M2.CARDDEMO.TRANCATG.VSAM.KSDS` | `TRAN-CAT-KEY` (6) | none | none | `TRANCATG` |
| User security | `AWS.M2.CARDDEMO.USRSEC.VSAM.KSDS` | `SEC-USR-ID` (8) | none | `USRSEC` | none (loaded by `DUSRSECJ`) |
| Daily transaction | `AWS.M2.CARDDEMO.DALYTRAN.PS` (sequential) | none | none | none | `DALYTRAN` |

Keys and record sizes come from the IDCAMS `DEFINE CLUSTER` and `DEFINE ALTERNATEINDEX` statements in `app/jcl/ACCTFILE.jcl`, `app/jcl/CUSTFILE.jcl`, `app/jcl/CARDFILE.jcl`, `app/jcl/XREFFILE.jcl`, `app/jcl/TRANFILE.jcl`, `app/jcl/TCATBALF.jcl`, `app/jcl/DISCGRP.jcl`, `app/jcl/TRANTYPE.jcl`, `app/jcl/TRANCATG.jcl` and `app/jcl/DUSRSECJ.jcl`. CICS FILE names come from `app/csd/CARDDEMO.CSD`. Dataset definitions and load jobs are covered in [VSAM data stores](systems--vsam-data-stores); a one-table summary is in [Data models](reference--data-models).

## Entry points for modification

- Check the "Used by programs" row in `docs/inventory.md` before changing a layout; `CVACT01Y`, `CVACT03Y` and `CVTRA05Y` are each copied by 11 to 14 programs.
- Keep the record length. The VSAM clusters are defined with fixed `RECORDSIZE(n n)`, the README lists the same lengths for the sample datasets, and the sample files in `app/data/ASCII/` are fixed-width. Add fields by taking bytes from the trailing `FILLER`.
- A layout change shows up in the oracle automatically, because `tests/oracle.py` reads the copybooks; tests that build records by field name keep working, tests that rely on old positions do not.

## Key source files

| File | Purpose |
|:--|:--|
| `app/cpy/CVACT01Y.cpy` | Account record |
| `app/cpy/CVCUS01Y.cpy` | Customer record |
| `app/cpy/CVACT02Y.cpy` | Card record |
| `app/cpy/CVACT03Y.cpy` | Card cross-reference record |
| `app/cpy/CVTRA05Y.cpy` | Transaction record |
| `app/cpy/CVTRA01Y.cpy` | Category balance record |
| `app/cpy/CSUSR01Y.cpy` | User security record |
| `docs/inventory.md` | Generated list of which programs copy each copybook |
| `tests/oracle.py` | Parses the copybooks into field offsets for the tests |
