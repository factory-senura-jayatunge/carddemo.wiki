# Transaction type management

The transaction type module in `app/app-transaction-type-db2/` moves the transaction type reference data into two DB2 tables, lets administrators list, add, change and delete types from CICS, and maintains them in batch. A DB2 unload job writes the tables back out as the sequential files the base batch loads into the TRANTYPE and TRANCATG VSAM files.

Active contributors: Arunkumar Selvam, Sanjay Rao

## Purpose

The base application keeps transaction types and categories in VSAM KSDS files loaded from flat files (see [Reference data](records--reference-data)). This module shows the same data in DB2 with static embedded SQL: host variables from DCLGEN, forward and backward cursors for paging, insert, update and delete with SQLCODE handling, a foreign key with `ON DELETE RESTRICT`, and `EXEC CICS SYNCPOINT` after each change. It is reached from admin menu options 5 and 6 ([Optional modules](optional-modules) describes the hook). Nothing in it builds or runs locally.

## Directory layout

```
app/app-transaction-type-db2/
├── README.md
├── bms/       COTRTLI.bms (list), COTRTUP.bms (add/edit)
├── cpy-bms/   COTRTLI.cpy, COTRTUP.cpy
├── cbl/       COTRTLIC.cbl  COTRTUPC.cbl  COBTUPDT.cbl
├── cpy/       CSDB2RWY.cpy (working storage)  CSDB2RPY.cpy (procedure code)
├── csd/       CRDDEMOD.csd
├── ctl/       DB2CREAT DB2FREE DB2LTTYP DB2LTCAT DB2TEP41 DB2TIAD1 REPROCT
├── dcl/       DCLTRTYP.dcl  DCLTRCAT.dcl
├── ddl/       TRNTYPE.ddl  TRNTYCAT.ddl  XTRNTYPE.ddl  XTRNTYCAT.ddl
└── jcl/       CREADB21.jcl  MNTTRDB2.jcl  TRANEXTR.jcl
```

## Key abstractions

| Name | File | Description |
|:--|:--|:--|
| `COTRTLIC` (CTLI) | `app/app-transaction-type-db2/cbl/COTRTLIC.cbl` | Paged list of transaction types with filters; inline update and delete. |
| `COTRTUPC` (CTTU) | `app/app-transaction-type-db2/cbl/COTRTUPC.cbl` | Single transaction type: look up, add, change, delete. |
| `COBTUPDT` | `app/app-transaction-type-db2/cbl/COBTUPDT.cbl` | Batch maintenance from a flat file of add, update and delete records. |
| `CARDDEMO.TRANSACTION_TYPE` | `app/app-transaction-type-db2/ddl/TRNTYPE.ddl` | `TR_TYPE CHAR(2)` primary key, `TR_DESCRIPTION VARCHAR(50)`. |
| `CARDDEMO.TRANSACTION_TYPE_CATEGORY` | `app/app-transaction-type-db2/ddl/TRNTYCAT.ddl` | Key `(TRC_TYPE_CODE CHAR(2), TRC_TYPE_CATEGORY CHAR(4))`, `TRC_CAT_DATA VARCHAR(50)`; `TRC_TYPE_CODE` references `TRANSACTION_TYPE.TR_TYPE` with `ON DELETE RESTRICT`. |
| DCLGEN | `app/app-transaction-type-db2/dcl/DCLTRTYP.dcl`, `app/app-transaction-type-db2/dcl/DCLTRCAT.dcl` | `EXEC SQL DECLARE ... TABLE` and host structures (`DCL-TR-TYPE`, `DCL-TR-DESCRIPTION` with `-LEN` and `-TEXT`). |
| `CSDB2RWY` | `app/app-transaction-type-db2/cpy/CSDB2RWY.cpy` | Shared DB2 working storage: `WS-DISP-SQLCODE`, `WS-DB2-OK`/`WS-DB2-ERROR`, the `DSNTIAC` message buffer (10 lines of 72). |
| `CSDB2RPY` | `app/app-transaction-type-db2/cpy/CSDB2RPY.cpy` | Shared DB2 paragraphs: `9998-PRIMING-QUERY` (`SELECT 1 FROM SYSIBM.SYSDUMMY1`) and `9999-FORMAT-DB2-MESSAGE` (calls `DSNTIAC` to format the SQLCA into `WS-RETURN-MSG`). |

## How it works

```mermaid
graph LR
    ADM["COADM01C (CA00) options 5, 6"] --> LIC["COTRTLIC (CTLI)"]
    ADM --> UPC["COTRTUPC (CTTU)"]
    LIC -- PF2 --> UPC
    LIC --> T1["CARDDEMO.TRANSACTION_TYPE"]
    UPC --> T1
    B["COBTUPDT (MNTTRDB2)"] --> T1
    T2["CARDDEMO.TRANSACTION_TYPE_CATEGORY"] -- FK RESTRICT --> T1
    X["TRANEXTR (DSNTIAUL)"] --> F["TRANTYPE.PS, TRANCATG.PS"]
    T1 --> X
    T2 --> X
    F --> V["Base TRANTYPE, TRANCATG jobs to VSAM"]
```

### List, update and delete (CTLI)

`COTRTLIC` shows seven rows per page (`OCCURS 7`). Two cursors drive the paging:

- `C-TR-TYPE-FORWARD` selects `TR_TYPE, TR_DESCRIPTION` where `TR_TYPE >= :WS-START-KEY`, ordered ascending.
- `C-TR-TYPE-BACKWARD` selects where `TR_TYPE < :WS-START-KEY`, ordered descending.

Both apply optional filters: an exact type code when `WS-EDIT-TYPE-FLAG = '1'`, and `TR_DESCRIPTION LIKE TRIM(:WS-TYPE-DESC-FILTER)` when `WS-EDIT-DESC-FLAG = '1'`. `9100-CHECK-FILTERS` runs `SELECT COUNT(1)` with the same conditions first. PF7 and PF8 page backward and forward (`8100-READ-BACKWARDS`, `8000-READ-FORWARD`).

The user marks one row with `U` (and edits its description) or `D`. Enter validates the selection and asks for confirmation; PF10 commits. `9200-UPDATE-RECORD` runs `UPDATE CARDDEMO.TRANSACTION_TYPE SET TR_DESCRIPTION` and `9300-DELETE-RECORD` runs `DELETE`, each followed by `EXEC CICS SYNCPOINT` on SQLCODE 0. SQLCODE `+100` on update reports "Record not found. Deleted by others ?", `-911` reports "Deadlock. Someone else updating ?", and `-532` on delete (the foreign key from `TRANSACTION_TYPE_CATEGORY`) reports "Please delete associated child records first:". PF2 XCTLs to `COTRTUPC`; PF3 returns to the admin menu `COADM01C`.

### Add and edit (CTTU)

`COTRTUPC` keeps its state in a flag with values such as `TTUP-DETAILS-NOT-FETCHED`, `TTUP-SHOW-DETAILS`, `TTUP-DETAILS-NOT-FOUND`, `TTUP-CREATE-NEW-RECORD`, `TTUP-CHANGES-OK-NOT-CONFIRMED`, `TTUP-CONFIRM-DELETE` and `TTUP-DELETE-DONE`. The user enters a type code and `9100-GET-TRANSACTION-TYPE` reads it.

| Key | State | Action |
|:--|:--|:--|
| PF5 | Type not found | Start a new record |
| PF5 | Changes validated, not confirmed | `9600-WRITE-PROCESSING`: `UPDATE`; on `+100` it falls through to `9700-INSERT-RECORD` (`INSERT`). `SYNCPOINT` on success; `-911` sets a lock error. |
| PF4 | Details shown | Ask for delete confirmation |
| PF4 | Confirm delete | `9800-DELETE-PROCESSING`: `DELETE`, `SYNCPOINT`; `-532` reports that child category rows exist |
| PF12 | Editing or confirming | Cancel: `2000-DECIDE-ACTION` rereads the type and shows the stored values |
| PF3 | Any | Return to the calling transaction, or to CA00 when there is none |

### Batch maintenance (MNTTRDB2)

`app/app-transaction-type-db2/jcl/MNTTRDB2.jcl` runs `COBTUPDT` under TSO batch (`IKJEFT01`, `DSN SYSTEM(DAZ1)`, `RUN PROGRAM(COBTUPDT) PLAN(CARDDEMO)`). It reads DD `INPFILE`, whose records are a 1-byte action, a 2-byte type code and a 50-byte description:

| Action | SQL |
|:--|:--|
| `A` | `INSERT INTO CARDDEMO.TRANSACTION_TYPE` |
| `U` | `UPDATE ... SET TR_DESCRIPTION WHERE TR_TYPE` (`+100` is an error) |
| `D` | `DELETE ... WHERE TR_TYPE` (`+100` is an error) |
| `*` | Comment, ignored |

On an error, `9999-ABEND` displays the message and sets `RETURN-CODE` to 4, then processing continues with the next record. The JCL's `INPFILE` DD names a placeholder data set `INPFILE`.

### Create and load the database (CREADB21)

`app/app-transaction-type-db2/jcl/CREADB21.jcl` (job name `CREADB2`, DB2 subsystem `DAZ1`) reads its control cards from members of `AWS.M2.CARDDEMO.CNTL`, which correspond to the files in `app/app-transaction-type-db2/ctl/`:

| Step | Program | Control cards | Effect |
|:--|:--|:--|:--|
| FREEPLN | `IKJEFT01` | `DB2FREE` | `FREE PLAN(CARDDEMO)`, `FREE PLAN(COTRTLIC)`, `FREE PACKAGE(COTRTLIC.*)` |
| CRCRDDB | `IKJEFT01` running `DSNTIAD` | `DB2TIAD1`, `DB2CREAT` | Creates database `CARDDEMO`, table spaces `CARDSPC1` and `CARDSTTC`, both tables and indexes, the foreign key, and grants to PUBLIC |
| LDTTYPE | `IEFBR14` | none | Placeholder step |
| RUNTEP2 | `IKJEFT01` running `DSNTEP4` | `DB2TEP41`, `DB2LTTYP` | Inserts types 01 to 07 (PURCHASE, PAYMENT, CREDIT, AUTHORIZATION, REFUND, REVERAL, ADJUSTMENT) |
| LDTCCAT | `IKJEFT01` running `DSNTEP4` | `DB2TEP41`, `DB2LTCAT` | Inserts 18 type and category rows, for example `01/0001 REGULAR SALES DRAFT` and `06/0001 FRAUD REVERSAL` |

The job card has `TYPRUN=SCAN`, so as shipped the job is only checked for JCL errors and no step runs. `app/app-transaction-type-db2/ctl/REPROCT.ctl` holds an IDCAMS `REPRO INFILE(FILEIN) OUTFILE(FILEOUT)` card, the same statement as the base `app/ctl/REPROCT.ctl`; no JCL in this module references it.

### Extract to the base batch (TRANEXTR)

`app/app-transaction-type-db2/jcl/TRANEXTR.jcl` refreshes the flat files that the base jobs `app/jcl/TRANTYPE.jcl` and `app/jcl/TRANCATG.jcl` REPRO into VSAM:

1. STEP10 and STEP20 (`IEBGENER`) back up `AWS.M2.CARDDEMO.TRANTYPE.PS` and `AWS.M2.CARDDEMO.TRANCATG.PS` to new GDG generations (`TRANTYPE.BKUP(+1)`, `TRANCATG.PS.BKUP(+1)`, LRECL 60).
2. STEP30 (`IEFBR14`) deletes the two files.
3. STEP40 and STEP50 run `DSNTIAUL` with `PARMS('SQL')` to unload each table into a new file. The SELECTs build 60-byte records that match the base layouts: `TR_TYPE` plus the description cast to `CHAR(50)` plus eight `'0'` characters for `app/cpy/CVTRA03Y.cpy` (2 + 50 + 8 filler), and type code plus category plus `CHAR(50)` description plus four `'0'` characters for `app/cpy/CVTRA04Y.cpy` (2 + 4 + 50 + 4 filler).

The base VSAM files are not updated by this job; run TRANTYPE and TRANCATG afterwards. See [Batch cycle](systems--batch-cycle).

### CICS resources

`app/app-transaction-type-db2/csd/CRDDEMOD.csd` defines mapsets `COTRTLI` and `COTRTUP`, programs `COTRTLIC` and `COTRTUPC`, transactions CTLI and CTTU, `DB2ENTRY(CARDDEMO)` for plan `CARDDEMO` (`THREADLIMIT(1)`, `THREADWAIT(YES)`), and `DB2TRAN` entries `CTLITRAN` and `CTTUTRAN` that bind CTLI and CTTU to that entry.

## Integration points

- **Admin menu:** options 5 and 6 in `app/cpy/COADM02Y.cpy`; PF3 from both programs returns to `COADM01C` (CA00). See [Sign-on and menus](features--sign-on-and-menus).
- **Base copybooks:** both online programs use `app/cpy/COCOM01Y.cpy`, `COTTL01Y`, `CSDAT01Y`, `CSMSG01Y`, `CSUSR01Y`, `CVCRD01Y` and `CSSTRPFY`; `COTRTUPC` also uses `CSUTLDWY`, `CSMSG02Y` and `CSSETATY`. See [Online CICS layer](systems--online-cics).
- **Reference data files:** `TRANTYPE.PS` and `TRANCATG.PS`, loaded into VSAM by the base jobs. See [Reference data](records--reference-data) and [VSAM data stores](systems--vsam-data-stores).

## Entry points for modification

- **New column or table:** change the DDL in `ddl/` and `ctl/DB2CREAT.ctl` together, regenerate the DCLGEN in `dcl/`, and keep the `TRANEXTR.jcl` SELECTs producing 60-byte records that match `CVTRA03Y` and `CVTRA04Y`.
- **Paging or filters:** the two `DECLARE CURSOR` statements in the working storage of `COTRTLIC.cbl` and the count in `9100-CHECK-FILTERS` must keep the same WHERE conditions.
- **DB2 error text:** `9999-FORMAT-DB2-MESSAGE` in `cpy/CSDB2RPY.cpy` is shared by both online programs through `EXEC SQL INCLUDE`.
- **Seed data:** `ctl/DB2LTTYP.ctl` and `ctl/DB2LTCAT.ctl`. The type `06` description is spelled `REVERAL` there.

## Key source files

| File | Purpose |
|:--|:--|
| `app/app-transaction-type-db2/cbl/COTRTLIC.cbl` | CTLI list, filter, page, update, delete |
| `app/app-transaction-type-db2/cbl/COTRTUPC.cbl` | CTTU add, edit, delete one type |
| `app/app-transaction-type-db2/cbl/COBTUPDT.cbl` | Batch maintenance program |
| `app/app-transaction-type-db2/jcl/MNTTRDB2.jcl` | Runs `COBTUPDT` |
| `app/app-transaction-type-db2/jcl/CREADB21.jcl` | Creates and loads the DB2 database |
| `app/app-transaction-type-db2/jcl/TRANEXTR.jcl` | Unloads DB2 to `TRANTYPE.PS` and `TRANCATG.PS` |
| `app/app-transaction-type-db2/ctl/DB2CREAT.ctl` | DDL for database, table spaces, tables, indexes, grants |
| `app/app-transaction-type-db2/ddl/TRNTYPE.ddl` | `TRANSACTION_TYPE` table |
| `app/app-transaction-type-db2/ddl/TRNTYCAT.ddl` | `TRANSACTION_TYPE_CATEGORY` table with foreign key |
| `app/app-transaction-type-db2/dcl/DCLTRTYP.dcl` | DCLGEN for `TRANSACTION_TYPE` |
| `app/app-transaction-type-db2/cpy/CSDB2RWY.cpy` | Shared DB2 working storage |
| `app/app-transaction-type-db2/cpy/CSDB2RPY.cpy` | Shared DB2 paragraphs |
| `app/app-transaction-type-db2/csd/CRDDEMOD.csd` | CICS programs, transactions, DB2ENTRY and DB2TRAN |
| `app/app-transaction-type-db2/README.md` | Installation and usage |
