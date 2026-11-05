# Data models

This page lists every data structure in CardDemo in summary form: the VSAM and sequential file records of the base application, the DB2 tables and IMS segments of the optional modules, the MQ message layouts, and the multi-record export file. Field-level layouts live on the [Records](records) pages and the optional module pages; this page only says what exists, where it is defined and how it is keyed.

## File records

Keys are given as length at 0-based offset, as in IDCAMS `KEYS(length offset)`. Dataset names carry the `AWS.M2.CARDDEMO.` prefix. Values come from the `DEFINE CLUSTER` statements in the load jobs, `app/csd/CARDDEMO.CSD` and the `[dataset.*]` entries in `tools/batch-programs.toml`.

| Record | Dataset | Organization | Key | LRECL | Copybook | Field detail |
|:--|:--|:--|:--|--:|:--|:--|
| Account | `ACCTDATA.VSAM.KSDS` | KSDS | 11 at 0 (`ACCT-ID`) | 300 | `app/cpy/CVACT01Y.cpy` | [Account and customer](records--account-and-customer) |
| Customer | `CUSTDATA.VSAM.KSDS` | KSDS | 9 at 0 (`CUST-ID`) | 500 | `app/cpy/CVCUS01Y.cpy` (`app/cpy/CUSTREC.cpy` in `CBSTM03A`) | [Account and customer](records--account-and-customer) |
| Card | `CARDDATA.VSAM.KSDS`, AIX on account id | KSDS + AIX | 16 at 0 (`CARD-NUM`); AIX 11 at 16, non-unique | 150 | `app/cpy/CVACT02Y.cpy` | [Card and cross-reference](records--card-and-xref) |
| Card cross-reference | `CARDXREF.VSAM.KSDS`, AIX on account id | KSDS + AIX | 16 at 0 (`XREF-CARD-NUM`); AIX 11 at 25, non-unique | 50 | `app/cpy/CVACT03Y.cpy` | [Card and cross-reference](records--card-and-xref) |
| Posted transaction | `TRANSACT.VSAM.KSDS`, AIX on processed timestamp | KSDS + AIX | 16 at 0 (`TRAN-ID`); AIX 26 at 304, non-unique | 350 | `app/cpy/CVTRA05Y.cpy` | [Transactions](records--transactions) |
| Daily transaction | `DALYTRAN.PS` | Sequential FB | none | 350 | `app/cpy/CVTRA06Y.cpy` | [Transactions](records--transactions) |
| Category balance | `TCATBALF.VSAM.KSDS` | KSDS | 17 at 0 (account, type, category) | 50 | `app/cpy/CVTRA01Y.cpy` | [Transactions](records--transactions) |
| Disclosure group | `DISCGRP.VSAM.KSDS` | KSDS | 16 at 0 (group, type, category) | 50 | `app/cpy/CVTRA02Y.cpy` | [Reference data](records--reference-data) |
| Transaction type | `TRANTYPE.VSAM.KSDS` | KSDS | 2 at 0 | 60 | `app/cpy/CVTRA03Y.cpy` | [Reference data](records--reference-data) |
| Transaction category | `TRANCATG.VSAM.KSDS` | KSDS | 6 at 0 (type, category) | 60 | `app/cpy/CVTRA04Y.cpy` | [Reference data](records--reference-data) |
| Sign-on user | `USRSEC.VSAM.KSDS` | KSDS | 8 at 0 (`SEC-USR-ID`) | 80 | `app/cpy/CSUSR01Y.cpy` | [User security](records--user-security) |
| Statement work file | `TRXFL.VSAM.KSDS` | KSDS | 32 at 0 (card number + transaction id) | 350 | `app/cpy/COSTM01.CPY` | [Statements](features--statements) |
| Export file | `EXPORT.DATA` | KSDS | `KEYS(4 28)` in `app/jcl/CBEXPORT.jcl`; 4 at 27 locally | 500 | `app/cpy/CVEXPORT.cpy` | [Data export and import](features--data-export-import) |

### Output files without a copybook of their own

| File | LRECL | Layout source |
|:--|--:|:--|
| `DALYREJS` GDG | 430 | 350-byte transaction plus 80-byte validation trailer, `FD-REJS-RECORD` in `app/cbl/CBTRN02C.cbl` |
| `SYSTRAN` GDG | 350 | `app/cpy/CVTRA05Y.cpy`, written by `app/cbl/CBACT04C.cbl` |
| `TRANREPT` GDG | 133 | Print lines in `app/cpy/CVTRA07Y.cpy` |
| `STATEMNT.PS`, `STATEMNT.HTML` | 80, 100 | Lines built in `app/cbl/CBSTM03A.CBL` |
| `IMPORT.ERRORS` | 132 | `WS-ERROR-RECORD` in `app/cbl/CBIMPORT.cbl` |

All lengths, generations and producers are in [VSAM data stores](systems--vsam-data-stores).

## Export record

`app/cpy/CVEXPORT.cpy` defines one 500-byte `EXPORT-RECORD`: a 40-byte header (`EXPORT-REC-TYPE` X(1), `EXPORT-TIMESTAMP` X(26), `EXPORT-SEQUENCE-NUM` 9(9) COMP, `EXPORT-BRANCH-ID` X(4), `EXPORT-REGION-CODE` X(5)) followed by a 460-byte `EXPORT-RECORD-DATA` area that five `REDEFINES` reuse. Unlike the source masters, several numeric fields are `COMP` or `COMP-3`.

| Type | Redefinition | Written from | Paragraph in `app/cbl/CBEXPORT.cbl` |
|:--|:--|:--|:--|
| `C` | `EXPORT-CUSTOMER-DATA` | Customer master | `2200-CREATE-CUSTOMER-EXP-REC` |
| `A` | `EXPORT-ACCOUNT-DATA` | Account master | `3200-CREATE-ACCOUNT-EXP-REC` |
| `X` | `EXPORT-CARD-XREF-DATA` | Card cross-reference | `4200-CREATE-XREF-EXPORT-RECORD` |
| `T` | `EXPORT-TRANSACTION-DATA` | Posted transactions | `5200-CREATE-TRAN-EXP-REC` |
| `D` | `EXPORT-CARD-DATA` | Card master | `5700-CREATE-CARD-EXPORT-RECORD` |

`app/cbl/CBIMPORT.cbl` splits the file back into five sequential files by type. The field mapping is in [Data export and import](features--data-export-import).

## DB2 tables

Both DB2 schemas belong to the optional modules; the base application has no SQL. DDL is in `ddl/`, DCLGEN host-variable declarations in `dcl/`.

| Table | Module | Columns | Primary key | Index | DCLGEN | Used by |
|:--|:--|--:|:--|:--|:--|:--|
| `CARDDEMO.AUTHFRDS` | Authorization | 26 | `CARD_NUM`, `AUTH_TS` | `CARDDEMO.XAUTHFRD` unique on `CARD_NUM ASC, AUTH_TS DESC` | `app/app-authorization-ims-db2-mq/dcl/AUTHFRDS.dcl` | `COPAUS2C` (fraud marking) |
| `CARDDEMO.TRANSACTION_TYPE` | Transaction type | 2 (`TR_TYPE` CHAR(2), `TR_DESCRIPTION` VARCHAR(50)) | `TR_TYPE` | `CARDDEMO.XTRAN_TYPE` unique | `app/app-transaction-type-db2/dcl/DCLTRTYP.dcl` | `COTRTLIC`, `COTRTUPC`, `COBTUPDT` |
| `CARDDEMO.TRANSACTION_TYPE_CATEGORY` | Transaction type | 3 (`TRC_TYPE_CODE`, `TRC_TYPE_CATEGORY`, `TRC_CAT_DATA`) | `TRC_TYPE_CODE`, `TRC_TYPE_CATEGORY` | `CARDDEMO.X_TRAN_TYPE_CATG` unique | `app/app-transaction-type-db2/dcl/DCLTRCAT.dcl` | `COTRTUPC` (the only program that includes `DCLTRCAT`) |

`TRANSACTION_TYPE_CATEGORY.TRC_TYPE_CODE` is a foreign key to `TRANSACTION_TYPE.TR_TYPE` with `ON DELETE RESTRICT`, so a type with categories cannot be deleted. `AUTHFRDS` copies the columns of the IMS detail segment plus `ACCT_ID` and `CUST_ID`. The DB2 tables mirror the VSAM `TRANTYPE` and `TRANCATG` files, which `app/app-transaction-type-db2/jcl/TRANEXTR.jcl` refreshes from DB2. DDL files: `app/app-authorization-ims-db2-mq/ddl/AUTHFRDS.ddl`, `app/app-authorization-ims-db2-mq/ddl/XAUTHFRD.ddl`, `app/app-transaction-type-db2/ddl/TRNTYPE.ddl`, `app/app-transaction-type-db2/ddl/TRNTYCAT.ddl`, `app/app-transaction-type-db2/ddl/XTRNTYPE.ddl`, `app/app-transaction-type-db2/ddl/XTRNTYCAT.ddl`. More in [Transaction type management](optional-modules--transaction-type-db2).

## IMS databases and segments

The authorization module stores pending authorizations in IMS. Definitions are in `app/app-authorization-ims-db2-mq/ims/`.

| DBD | Access | Segments | Key field | Notes |
|:--|:--|:--|:--|:--|
| `DBPAUTP0` (`app/app-authorization-ims-db2-mq/ims/DBPAUTP0.dbd`) | HIDAM, VSAM, DD `DDPAUTP0` | `PAUTSUM0` root, 100 bytes; `PAUTDTL1` child, 200 bytes | `ACCNTID` (6 bytes packed) on the root; `PAUT9CTS` (8 bytes) on the child | Root layout `app/app-authorization-ims-db2-mq/cpy/CIPAUSMY.cpy`, child layout `app/app-authorization-ims-db2-mq/cpy/CIPAUDTY.cpy`. |
| `DBPAUTX0` (`app/app-authorization-ims-db2-mq/ims/DBPAUTX0.dbd`) | INDEX, VSAM, DD `DDPAUTX0` | `PAUTINDX`, 6 bytes | `INDXSEQ` | Primary index for the HIDAM root. |
| `PASFLDBD` (`app/app-authorization-ims-db2-mq/ims/PASFLDBD.DBD`) | GSAM, BSAM | records of 100 bytes | none | Summary unload file (DD `PASFILIP`/`PASFILOP`). |
| `PADFLDBD` (`app/app-authorization-ims-db2-mq/ims/PADFLDBD.DBD`) | GSAM, BSAM | records of 200 bytes | none | Detail unload file (DD `PADFILIP`/`PADFILOP`). |

The summary segment holds one row per account (limits, balances, approved and declined counts and amounts). The detail segment holds one authorization: its key is the date and time as `COMP-3` values, followed by the request fields, response code, match status (`P`, `D`, `E`, `M`) and fraud flag (`F`, `R`).

| PSB | PCBs | PROCOPT | Used by |
|:--|:--|:--|:--|
| `PSBPAUTB` (`app/app-authorization-ims-db2-mq/ims/PSBPAUTB.psb`) | `DBPAUTP0` | `AP` | Online programs (`COPAUA0C` schedules it) |
| `PSBPAUTL` (`app/app-authorization-ims-db2-mq/ims/PSBPAUTL.psb`) | `DBPAUTP0` | `L` (load) | Database load; generated with `LANG=ASSEM` |
| `PAUTBUNL` (`app/app-authorization-ims-db2-mq/ims/PAUTBUNL.PSB`) | `DBPAUTP0` | `GOTP` | Unload |
| `DLIGSAMP` (`app/app-authorization-ims-db2-mq/ims/DLIGSAMP.PSB`) | `DBPAUTP0` plus the two GSAM DBDs | `GOTP`, `LS` | Unload to GSAM files |

PCB masks for COBOL are `app/app-authorization-ims-db2-mq/cpy/PAUTBPCB.CPY`, `PASFLPCB.CPY` and `PADFLPCB.CPY`. A sample unloaded database is in `app/app-authorization-ims-db2-mq/data/EBCDIC/AWS.M2.CARDDEMO.IMSDATA.DBPAUTP0.dat`. Processing details are in [Pending authorizations](optional-modules--authorization-ims-db2-mq).

## MQ messages

| Message | Layout | Format | Used by |
|:--|:--|:--|:--|
| Authorization request | `app/app-authorization-ims-db2-mq/cpy/CCPAURQY.cpy` (`PA-RQ-*`, 18 fields) | Comma-separated text, split with `UNSTRING` | `COPAUA0C` (CP00) |
| Authorization reply | `app/app-authorization-ims-db2-mq/cpy/CCPAURLY.cpy` (`PA-RL-*`, 6 fields: card number, transaction id, auth id code, response code, reason, approved amount) | Comma-separated text | `COPAUA0C` |
| Authorization error log | `app/app-authorization-ims-db2-mq/cpy/CCPAUERY.cpy` (`ERROR-LOG-RECORD`) | Fixed record; written with `EXEC CICS WRITEQ TD QUEUE('CSSL')`, not to MQ | `COPAUA0C` |
| Date or account inquiry request | `REQUEST-MSG-COPY` inside `app/app-vsam-mq/cbl/CODATE01.cbl` and `app/app-vsam-mq/cbl/COACCT01.cbl` | 1000 bytes: `WS-FUNC` X(4), `WS-KEY` 9(11), filler | `CODATE01` (CDRD), `COACCT01` (CDRA) |
| Date reply | Built in `app/app-vsam-mq/cbl/CODATE01.cbl` | Text: `SYSTEM DATE : ` and `SYSTEM TIME : ` | `CODATE01` |
| Account reply | `WS-ACCT-RESPONSE` in `app/app-vsam-mq/cbl/COACCT01.cbl` | Label and value pairs over `app/cpy/CVACT01Y.cpy` fields | `COACCT01` |
| MQ error record | `MQ-ERR-DISPLAY` in both VSAM/MQ programs | Put on queue `CARD.DEMO.ERROR` | `CODATE01`, `COACCT01` |

Queue names and the request flow are in [Account and date inquiry over MQ](optional-modules--vsam-mq).

## Online working storage

Not stored data, but shared structures every online program copies: the commarea `app/cpy/COCOM01Y.cpy`, the card and account screen work area `app/cpy/CVCRD01Y.cpy`, and the BMS symbolic maps in `app/cpy-bms/`. See [Online CICS layer](systems--online-cics).
