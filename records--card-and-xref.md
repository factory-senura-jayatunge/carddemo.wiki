# Card and cross-reference

Active contributors: Abhijit Kshirsagar, Sanjay Rao, Arunkumar Selvam

The card record describes one physical card; the cross-reference record links a card number to its customer and account. Most programs that start from a card number, including transaction posting and the online transaction screens, go through the cross-reference.

## Purpose

`CARD-RECORD` (`app/cpy/CVACT02Y.cpy`) is the card master shown and edited by the card screens. `CARD-XREF-RECORD` (`app/cpy/CVACT03Y.cpy`) is a small lookup record with two access paths: by card number (primary key) and by account number (alternate index). `CC-WORK-AREAS` (`app/cpy/CVCRD01Y.cpy`) is not a file record; it is working storage that the online account and card programs share.

## Card record (`CVACT02Y`)

Copybook: `app/cpy/CVACT02Y.cpy`. Record length 150 (`RECLN 150`, `RECORDSIZE(150 150)` in `app/jcl/CARDFILE.jcl`).

| Level / name | PICTURE | Start | Length | Meaning |
|:--|:--|--:|--:|:--|
| 01 `CARD-RECORD` | group | 1 | 150 | |
| 05 `CARD-NUM` | `X(16)` | 1 | 16 | Card number. Primary key (`KEYS(16 0)`). Sensitive. |
| 05 `CARD-ACCT-ID` | `9(11)` | 17 | 11 | Owning account. Alternate key (`KEYS(11 16)`, `NONUNIQUEKEY`). |
| 05 `CARD-CVV-CD` | `9(03)` | 28 | 3 | Card verification value. Sensitive. |
| 05 `CARD-EMBOSSED-NAME` | `X(50)` | 31 | 50 | Name printed on the card. |
| 05 `CARD-EXPIRAION-DATE` | `X(10)` | 81 | 10 | Expiry date, `YYYY-MM-DD` (misspelling is in the source). |
| 05 `CARD-ACTIVE-STATUS` | `X(01)` | 91 | 1 | Active flag; `Y` in every sample row. |
| 05 `FILLER` | `X(59)` | 92 | 59 | Unused. |

Access paths:

- Batch: DD `CARDFILE`, read by `app/cbl/CBACT02C.cbl` (READCARD), `app/cbl/CBTRN01C.cbl`, `app/cbl/CBEXPORT.cbl` and written by `app/cbl/CBIMPORT.cbl` (DD `CARDOUT`).
- Online: CICS FILE `CARDDAT` (base cluster, by card number) and `CARDAIX` (path `AWS.M2.CARDDEMO.CARDDATA.VSAM.AIX.PATH`, by account). `COCRDLIC` browses `CARDDAT` with `STARTBR` and `READNEXT`; `COCRDSLC` and `COCRDUPC` read and rewrite single cards. See [Card management](features--card-management).

## Card cross-reference record (`CVACT03Y`)

Copybook: `app/cpy/CVACT03Y.cpy`. Record length 50 (`RECLN 50`, `RECORDSIZE(50 50)` in `app/jcl/XREFFILE.jcl`).

| Level / name | PICTURE | Start | Length | Meaning |
|:--|:--|--:|--:|:--|
| 01 `CARD-XREF-RECORD` | group | 1 | 50 | |
| 05 `XREF-CARD-NUM` | `X(16)` | 1 | 16 | Card number. Primary key (`KEYS(16 0)`). |
| 05 `XREF-CUST-ID` | `9(09)` | 17 | 9 | Customer that holds the card (`CUST-ID`). |
| 05 `XREF-ACCT-ID` | `9(11)` | 26 | 11 | Account the card belongs to (`ACCT-ID`). Alternate key (`KEYS(11,25)`, `NONUNIQUEKEY`). |
| 05 `FILLER` | `X(14)` | 37 | 14 | Unused. |

The 50 records in `app/data/ASCII/cardxref.txt` are 36 bytes long: the trailing filler is not stored. `tests/oracle.py` pads each record to the copybook length before reading it.

Access paths:

- Batch by card number, DD `XREFFILE` (`CARDXREF` in `app/cbl/CBTRN03C.cbl`): POSTTRAN (`app/cbl/CBTRN02C.cbl`) reads it for every daily transaction and rejects with reason 100 when the card is not found; TRANREPT reads it to print the account id.
- Batch by account: INTCALC (`app/cbl/CBACT04C.cbl`) declares `ALTERNATE RECORD KEY IS FD-XREF-ACCT-ID` and reads by account to find a card number for the interest transaction.
- Online: CICS FILE `CCXREF` (by card) and `CXACAIX` (path `AWS.M2.CARDDEMO.CARDXREF.VSAM.AIX.PATH`, by account). `COACTVWC` reads `CXACAIX` with the account id, then reads `ACCTDAT` and `CUSTDAT`; `COBIL00C` reads `CXACAIX` to find the card for a bill payment; `COTRN02C` uses both paths to validate an entered card or account.

## Card work areas (`CVCRD01Y`)

`app/cpy/CVCRD01Y.cpy` declares `CC-WORK-AREAS`, 213 bytes of working storage. It is not stored in any file.

| Level / name | PICTURE | Start | Length | Meaning |
|:--|:--|--:|--:|:--|
| 10 `CCARD-AID` | `X(5)` | 1 | 5 | Attention key pressed, with 88-levels `CCARD-AID-ENTER`, `CCARD-AID-CLEAR`, `CCARD-AID-PA1`, `CCARD-AID-PA2`, `CCARD-AID-PFK01` to `CCARD-AID-PFK12`. |
| 10 `CCARD-NEXT-PROG` | `X(8)` | 6 | 8 | Program to transfer to. |
| 10 `CCARD-NEXT-MAPSET` | `X(7)` | 14 | 7 | Mapset to send next. |
| 10 `CCARD-NEXT-MAP` | `X(7)` | 21 | 7 | Map to send next. |
| 10 `CCARD-ERROR-MSG` | `X(75)` | 28 | 75 | Error message for the screen. |
| 10 `CCARD-RETURN-MSG` | `X(75)` | 103 | 75 | Informational message; 88 `CCARD-RETURN-MSG-OFF` is low-values. |
| 10 `CC-ACCT-ID` | `X(11)` | 178 | 11 | Account id as entered; `CC-ACCT-ID-N` redefines it as `9(11)`. |
| 10 `CC-CARD-NUM` | `X(16)` | 189 | 16 | Card number as entered; `CC-CARD-NUM-N` redefines it as `9(16)`. |
| 10 `CC-CUST-ID` | `X(09)` | 205 | 9 | Customer id; `CC-CUST-ID-N` redefines it as `9(9)`. |

Several fields (`CCARD-LAST-PROG`, `CCARD-RETURN-TO-PROG`, `CCARD-RETURN-FLAG`, `CCARD-FUNCTION`) are commented out in the source. The copybook is used by `COACTUPC`, `COACTVWC`, `COCRDLIC`, `COCRDSLC`, `COCRDUPC` and, in the [transaction type module](optional-modules--transaction-type-db2), `COTRTLIC` and `COTRTUPC`.

## Relationships

```mermaid
graph LR
    CUST["CUSTOMER (CUST-ID)"]
    XREF["CARD-XREF (XREF-CARD-NUM)"]
    ACCT["ACCOUNT (ACCT-ID)"]
    CARD["CARD (CARD-NUM)"]
    DALY["DALYTRAN-CARD-NUM"]
    TRAN["TRAN-CARD-NUM"]
    XREF -->|"XREF-CUST-ID"| CUST
    XREF -->|"XREF-ACCT-ID, AIX CXACAIX"| ACCT
    XREF -.->|"same card number"| CARD
    CARD -->|"CARD-ACCT-ID, AIX CARDAIX"| ACCT
    DALY -->|"lookup"| XREF
    TRAN -->|"lookup"| XREF
```

Nothing in the code enforces that `CARD-ACCT-ID` and `XREF-ACCT-ID` agree for the same card number; the sample data and the load jobs keep them consistent.

## Programs that use these records

From the "Used by programs" column of `docs/inventory.md`:

| Copybook | Programs |
|:--|:--|
| `CVACT02Y` | CBACT02C, CBEXPORT, CBIMPORT, CBTRN01C, COACTVWC, COCRDLIC, COCRDSLC, COCRDUPC, COPAUS0C, COTRTLIC |
| `CVACT03Y` | CBACT03C, CBACT04C, CBEXPORT, CBIMPORT, CBSTM03A, CBTRN01C, CBTRN02C, CBTRN03C, COACTUPC, COACTVWC, COBIL00C, COPAUA0C, COPAUS0C, COTRN02C |
| `CVCRD01Y` | COACTUPC, COACTVWC, COCRDLIC, COCRDSLC, COCRDUPC, COTRTLIC, COTRTUPC |

Dataset definitions are in [VSAM data stores](systems--vsam-data-stores). Card numbers and CVVs are sensitive fields under the `sensitive-display` lint rule; see [Security](security).

## Key source files

| File | Purpose |
|:--|:--|
| `app/cpy/CVACT02Y.cpy` | Card layout |
| `app/cpy/CVACT03Y.cpy` | Cross-reference layout |
| `app/cpy/CVCRD01Y.cpy` | Online card and account work areas |
| `app/jcl/CARDFILE.jcl` | Defines the card KSDS, its account AIX and path |
| `app/jcl/XREFFILE.jcl` | Defines the cross-reference KSDS, its account AIX and path |
| `app/csd/CARDDEMO.CSD` | CICS FILEs `CARDDAT`, `CARDAIX`, `CCXREF`, `CXACAIX` |
| `app/cbl/CBACT02C.cbl`, `app/cbl/CBACT03C.cbl` | READCARD and READXREF print jobs |
