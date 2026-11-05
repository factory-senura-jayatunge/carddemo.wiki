# Transactions

Active contributors: Abhijit Kshirsagar, Sanjay Rao, Arunkumar Selvam

Four copybooks describe transaction data: the daily input (`DALYTRAN`), the posted transaction file (`TRANSACT`), the per-category balance file (`TCATBAL`) and the print lines of the transaction report. The daily and posted records have the same 350-byte shape; POSTTRAN copies one into the other field by field.

## Purpose

Daily transactions arrive in a sequential file. POSTTRAN (`app/cbl/CBTRN02C.cbl`) validates each one, writes it to the TRANSACT KSDS, adds its amount to the account and to the matching category balance, and writes failures to DALYREJS. Online programs add and list transactions in the same TRANSACT file, INTCALC writes interest as transactions, and TRANREPT prints them. See [Transaction posting](features--transaction-posting) and [Online transactions](features--online-transactions).

## Transaction record (`CVTRA05Y`)

Copybook: `app/cpy/CVTRA05Y.cpy`. Record length 350 (`RECLN = 350`, `RECORDSIZE(350 350)` in `app/jcl/TRANFILE.jcl`).

| Level / name | PICTURE | Start | Length | Meaning |
|:--|:--|--:|--:|:--|
| 01 `TRAN-RECORD` | group | 1 | 350 | |
| 05 `TRAN-ID` | `X(16)` | 1 | 16 | Transaction id. Primary key (`KEYS(16 0)`). |
| 05 `TRAN-TYPE-CD` | `X(02)` | 17 | 2 | Transaction type (see [Reference data](records--reference-data)). |
| 05 `TRAN-CAT-CD` | `9(04)` | 19 | 4 | Category within the type. |
| 05 `TRAN-SOURCE` | `X(10)` | 23 | 10 | Origin, for example `POS TERM`, `OPERATOR`, `System`. |
| 05 `TRAN-DESC` | `X(100)` | 33 | 100 | Description. |
| 05 `TRAN-AMT` | `S9(09)V99` | 133 | 11 | Amount, zoned decimal with overpunch sign. |
| 05 `TRAN-MERCHANT-ID` | `9(09)` | 144 | 9 | Merchant number. |
| 05 `TRAN-MERCHANT-NAME` | `X(50)` | 153 | 50 | Merchant name. |
| 05 `TRAN-MERCHANT-CITY` | `X(50)` | 203 | 50 | Merchant city. |
| 05 `TRAN-MERCHANT-ZIP` | `X(10)` | 253 | 10 | Merchant zip. |
| 05 `TRAN-CARD-NUM` | `X(16)` | 263 | 16 | Card used. Join to the [cross-reference](records--card-and-xref). |
| 05 `TRAN-ORIG-TS` | `X(26)` | 279 | 26 | Origination timestamp. |
| 05 `TRAN-PROC-TS` | `X(26)` | 305 | 26 | Processing timestamp. Alternate key (`KEYS(26 304)`, `NONUNIQUEKEY`). |
| 05 `FILLER` | `X(20)` | 331 | 20 | Unused. |

Held in `AWS.M2.CARDDEMO.TRANSACT.VSAM.KSDS`, CICS FILE `TRANSACT`, batch DD `TRANFILE` (POSTTRAN, TRANVALD, TRANREPT) or `TRANSACT` (INTCALC, CBEXPORT). Who writes it:

- POSTTRAN (`2000-POST-TRANSACTION`) copies every `DALYTRAN-*` field into the matching `TRAN-*` field, keeps `DALYTRAN-ID` as `TRAN-ID`, and sets `TRAN-PROC-TS` to the current timestamp in DB2 format (`Z-GET-DB2-FORMAT-TIMESTAMP`).
- INTCALC (`app/cbl/CBACT04C.cbl`, `1300-B-WRITE-TX`) builds `TRAN-ID` from the PARM date and a running suffix, sets type `01`, category `05` (stored as `0005`, "Interest Amount"), source `System`, description `Int. for a/c ` plus the account id, and both timestamps to the current time.
- Online: `COTRN02C` (add transaction) and `COBIL00C` (bill payment, source `POS TERM`, merchant id `999999999`) write it with `EXEC CICS WRITE`.

TRANREPT (`app/cbl/CBTRN03C.cbl`) selects records whose `TRAN-PROC-TS (1:10)` falls between the start and end dates of its `DATEPARM` input. See [Transaction reports](features--transaction-reports).

## Daily transaction record (`CVTRA06Y`)

Copybook: `app/cpy/CVTRA06Y.cpy`. Record length 350 (`RECLN = 350`). Every field has the same picture and position as `TRAN-RECORD`, with the prefix `DALYTRAN-` instead of `TRAN-`: `DALYTRAN-ID` (1, 16), `DALYTRAN-TYPE-CD` (17, 2), `DALYTRAN-CAT-CD` (19, 4), `DALYTRAN-SOURCE` (23, 10), `DALYTRAN-DESC` (33, 100), `DALYTRAN-AMT` (133, 11), `DALYTRAN-MERCHANT-ID` (144, 9), `DALYTRAN-MERCHANT-NAME` (153, 50), `DALYTRAN-MERCHANT-CITY` (203, 50), `DALYTRAN-MERCHANT-ZIP` (253, 10), `DALYTRAN-CARD-NUM` (263, 16), `DALYTRAN-ORIG-TS` (279, 26), `DALYTRAN-PROC-TS` (305, 26), `FILLER` (331, 20).

The file is sequential (`AWS.M2.CARDDEMO.DALYTRAN.PS`, DD `DALYTRAN`), read by `app/cbl/CBTRN01C.cbl` (TRANVALD) and `app/cbl/CBTRN02C.cbl` (POSTTRAN). The sample `app/data/ASCII/dailytran.txt` has 300 records: 250 with type `01` category `0001` from source `POS TERM`, and 50 with type `03` category `0001` from source `OPERATOR`.

### Reject record

POSTTRAN writes rejected transactions to DD `DALYREJS` as a 430-byte record declared inline in `app/cbl/CBTRN02C.cbl` (no copybook): `REJECT-TRAN-DATA` `X(350)` holding the daily record unchanged, then an 80-byte `VALIDATION-TRAILER` made of `WS-VALIDATION-FAIL-REASON` `9(04)` and `WS-VALIDATION-FAIL-REASON-DESC` `X(76)`. Reason codes are 100 (invalid card), 101 (account not found), 102 (over limit), 103 (after account expiration) and 109 (account rewrite failed). See the [daily rejects runbook](operations).

## Category balance record (`CVTRA01Y`)

Copybook: `app/cpy/CVTRA01Y.cpy`. Record length 50 (`RECLN = 50`, `RECORDSIZE(50 50)` in `app/jcl/TCATBALF.jcl`).

| Level / name | PICTURE | Start | Length | Meaning |
|:--|:--|--:|--:|:--|
| 01 `TRAN-CAT-BAL-RECORD` | group | 1 | 50 | |
| 05 `TRAN-CAT-KEY` | group | 1 | 17 | Primary key (`KEYS(17 0)`). |
| 10 `TRANCAT-ACCT-ID` | `9(11)` | 1 | 11 | Account id. |
| 10 `TRANCAT-TYPE-CD` | `X(02)` | 12 | 2 | Transaction type. |
| 10 `TRANCAT-CD` | `9(04)` | 14 | 4 | Transaction category. |
| 05 `TRAN-CAT-BAL` | `S9(09)V99` | 18 | 11 | Balance for this account, type and category. |
| 05 `FILLER` | `X(22)` | 29 | 22 | Unused. |

Held in `AWS.M2.CARDDEMO.TCATBALF.VSAM.KSDS`, DD `TCATBALF`; no CICS FILE is defined for it. POSTTRAN (`2700-UPDATE-TCATBAL`) builds the key from `XREF-ACCT-ID`, `DALYTRAN-TYPE-CD` and `DALYTRAN-CAT-CD`, adds the amount to an existing record, or creates one when the read returns status 23. INTCALC reads the file sequentially, and for each record computes `TRAN-CAT-BAL * DIS-INT-RATE / 1200` as that category's monthly interest. The sample `app/data/ASCII/tcatbal.txt` has one zero-balance record per account for type `01` category `0001`. See [Interest calculation](features--interest-calculation).

## Report lines (`CVTRA07Y`)

`app/cpy/CVTRA07Y.cpy` holds the print lines for TRANREPT. Each one is moved into the 133-byte `FD-REPTFILE-REC` of `app/cbl/CBTRN03C.cbl`.

| 01 level | Bytes | Contents |
|:--|--:|:--|
| `REPORT-NAME-HEADER` | 115 | `DALYREPT`, `Daily Transaction Report`, `Date Range: ` with `REPT-START-DATE` and `REPT-END-DATE`. |
| `TRANSACTION-DETAIL-REPORT` | 114 | Transaction id (16), account id (11), type code and 15-byte description, category code and 29-byte description, source (10), and `TRAN-REPORT-AMT` edited as `-ZZZ,ZZZ,ZZZ.ZZ`. |
| `TRANSACTION-HEADER-1` | 114 | Column headings. |
| `TRANSACTION-HEADER-2` | 133 | A rule of `-` characters. |
| `REPORT-PAGE-TOTALS`, `REPORT-ACCOUNT-TOTALS`, `REPORT-GRAND-TOTALS` | 112 | Label, dot leader and a total edited as `+ZZZ,ZZZ,ZZZ.ZZ`. |

The type and category descriptions on each detail line come from the TRANTYPE and TRANCATG files (see [Reference data](records--reference-data)); the account id comes from the cross-reference.

## How the records flow

```mermaid
graph LR
    DALY["DALYTRAN (CVTRA06Y)"]
    POST["CBTRN02C (POSTTRAN)"]
    REJ["DALYREJS (430 bytes)"]
    TRAN["TRANSACT (CVTRA05Y)"]
    TCAT["TCATBAL (CVTRA01Y)"]
    ACCT["ACCOUNT (CVACT01Y)"]
    INT["CBACT04C (INTCALC)"]
    REPT["CBTRN03C (TRANREPT)"]
    LINES["Report lines (CVTRA07Y)"]
    ONL["COTRN02C, COBIL00C"]
    DALY --> POST
    POST --> REJ
    POST --> TRAN
    POST --> TCAT
    POST --> ACCT
    TCAT --> INT
    INT --> TRAN
    ONL --> TRAN
    TRAN --> REPT
    REPT --> LINES
```

## Programs that use these records

From the "Used by programs" column of `docs/inventory.md`:

| Copybook | Programs |
|:--|:--|
| `CVTRA05Y` | CBACT04C, CBEXPORT, CBIMPORT, CBTRN01C, CBTRN02C, CBTRN03C, COBIL00C, CORPT00C, COTRN00C, COTRN01C, COTRN02C |
| `CVTRA06Y` | CBTRN01C, CBTRN02C |
| `CVTRA01Y` | CBACT04C, CBTRN02C |
| `CVTRA07Y` | CBTRN03C |

The statement programs use a re-keyed copy of the transaction layout, `TRNX-RECORD` in `app/cpy/COSTM01.CPY`, with the card number and transaction id moved to the front as the key; see [Statements](features--statements).

## Key source files

| File | Purpose |
|:--|:--|
| `app/cpy/CVTRA05Y.cpy` | Posted transaction layout |
| `app/cpy/CVTRA06Y.cpy` | Daily transaction layout |
| `app/cpy/CVTRA01Y.cpy` | Category balance layout |
| `app/cpy/CVTRA07Y.cpy` | Transaction report lines |
| `app/jcl/TRANFILE.jcl` | Defines the TRANSACT KSDS, its processing-timestamp AIX and path |
| `app/jcl/TCATBALF.jcl` | Defines and loads the TCATBAL KSDS |
| `app/cbl/CBTRN02C.cbl` | POSTTRAN, including the inline reject layout |
| `app/data/ASCII/dailytran.txt`, `app/data/ASCII/tcatbal.txt` | Sample daily transactions and category balances |
