# Reference data

Active contributors: Abhijit Kshirsagar, Sanjay Rao, Arunkumar Selvam

Three small lookup files give meaning to the type and category codes on every transaction and set the interest rate for each combination. They are loaded once from sample data and only read by the base application.

## Purpose

A transaction carries a 2-character type code (`TRAN-TYPE-CD`) and a 4-digit category code (`TRAN-CAT-CD`). TRANTYPE describes the type, TRANCATG describes the category within its type, and DISCGRP (disclosure group) gives an annual interest rate for each account group, type and category. INTCALC (`app/cbl/CBACT04C.cbl`) reads DISCGRP; TRANREPT (`app/cbl/CBTRN03C.cbl`) reads TRANTYPE and TRANCATG to print descriptions. The [transaction type module](optional-modules--transaction-type-db2) keeps a DB2 copy of the type data and can extract it back to VSAM.

## Disclosure group record (`CVTRA02Y`)

Copybook: `app/cpy/CVTRA02Y.cpy`. Record length 50 (`RECLN = 50`, `RECORDSIZE(50 50)` in `app/jcl/DISCGRP.jcl`). Held in `AWS.M2.CARDDEMO.DISCGRP.VSAM.KSDS`, DD `DISCGRP`.

| Level / name | PICTURE | Start | Length | Meaning |
|:--|:--|--:|--:|:--|
| 01 `DIS-GROUP-RECORD` | group | 1 | 50 | |
| 05 `DIS-GROUP-KEY` | group | 1 | 16 | Primary key (`KEYS(16 0)`). |
| 10 `DIS-ACCT-GROUP-ID` | `X(10)` | 1 | 10 | Account group, matched against `ACCT-GROUP-ID`. |
| 10 `DIS-TRAN-TYPE-CD` | `X(02)` | 11 | 2 | Transaction type. |
| 10 `DIS-TRAN-CAT-CD` | `9(04)` | 13 | 4 | Transaction category. |
| 05 `DIS-INT-RATE` | `S9(04)V99` | 17 | 6 | Annual interest rate in percent, zoned decimal. |
| 05 `FILLER` | `X(28)` | 23 | 28 | Unused. |

INTCALC builds the key from the account's `ACCT-GROUP-ID` and the category balance's type and category. If the read returns status 23 (not found), paragraph `1200-GET-INTEREST-RATE` replaces the group with `DEFAULT` and reads again. It then computes monthly interest as `TRAN-CAT-BAL * DIS-INT-RATE / 1200`, so a rate of 15.00 means 15% a year. See [Interest calculation](features--interest-calculation).

`app/data/ASCII/discgrp.txt` has 51 records: 17 type and category combinations for each of the groups `A000000000`, `DEFAULT` and `ZEROAPR`. A few rows:

| Raw record (first 22 bytes) | Group | Type | Category | Rate |
|:--|:--|:--|:--|--:|
| `A00000000001000100150{` | `A000000000` | 01 | 0001 | 15.00 |
| `DEFAULT   01000200250{` | `DEFAULT` | 01 | 0002 | 25.00 |
| `DEFAULT   02000100000{` | `DEFAULT` | 02 | 0001 | 0.00 |
| `DEFAULT   04000100150{` | `DEFAULT` | 04 | 0001 | 15.00 |
| `ZEROAPR   01000100000{` | `ZEROAPR` | 01 | 0001 | 0.00 |

The final `{` is the zoned-decimal overpunch for a positive last digit 0, so `00150{` is `+001500`, or 15.00 with two implied decimals (see [Pitfalls](background--pitfalls)). Every `ZEROAPR` rate is zero. `A000000000` and `DEFAULT` have the same rates except type 07 category 0001 (15.00 against 0.00). Every account in `app/data/ASCII/acctdata.txt` has a blank `ACCT-GROUP-ID`, so with the sample data INTCALC always falls back to `DEFAULT`.

## Transaction type record (`CVTRA03Y`)

Copybook: `app/cpy/CVTRA03Y.cpy`. Record length 60 (`RECLN = 60`, `RECORDSIZE(60 60)` in `app/jcl/TRANTYPE.jcl`). Held in `AWS.M2.CARDDEMO.TRANTYPE.VSAM.KSDS`, DD `TRANTYPE`.

| Level / name | PICTURE | Start | Length | Meaning |
|:--|:--|--:|--:|:--|
| 01 `TRAN-TYPE-RECORD` | group | 1 | 60 | |
| 05 `TRAN-TYPE` | `X(02)` | 1 | 2 | Type code. Primary key (`KEYS(2 0)`). |
| 05 `TRAN-TYPE-DESC` | `X(50)` | 3 | 50 | Description. |
| 05 `FILLER` | `X(08)` | 53 | 8 | Unused (zeros in the sample data). |

All 7 rows of `app/data/ASCII/trantype.txt`:

| Code | Description |
|:--|:--|
| 01 | Purchase |
| 02 | Payment |
| 03 | Credit |
| 04 | Authorization |
| 05 | Refund |
| 06 | Reversal |
| 07 | Adjustment |

## Transaction category record (`CVTRA04Y`)

Copybook: `app/cpy/CVTRA04Y.cpy`. Record length 60 (`RECLN = 60`, `RECORDSIZE(60 60)` in `app/jcl/TRANCATG.jcl`). Held in `AWS.M2.CARDDEMO.TRANCATG.VSAM.KSDS`, DD `TRANCATG`.

| Level / name | PICTURE | Start | Length | Meaning |
|:--|:--|--:|--:|:--|
| 01 `TRAN-CAT-RECORD` | group | 1 | 60 | |
| 05 `TRAN-CAT-KEY` | group | 1 | 6 | Primary key (`KEYS(6 0)`). |
| 10 `TRAN-TYPE-CD` | `X(02)` | 1 | 2 | Type code, from TRANTYPE. |
| 10 `TRAN-CAT-CD` | `9(04)` | 3 | 4 | Category within the type. |
| 05 `TRAN-CAT-TYPE-DESC` | `X(50)` | 7 | 50 | Description. |
| 05 `FILLER` | `X(04)` | 57 | 4 | Unused. |

`app/data/ASCII/trancatg.txt` has 18 rows. Some of them:

| Type | Category | Description |
|:--|:--|:--|
| 01 | 0001 | Regular Sales Draft |
| 01 | 0002 | Regular Cash Advance |
| 01 | 0005 | Interest Amount |
| 02 | 0001 | Cash payment |
| 02 | 0002 | Electronic payment |
| 03 | 0001 | Credit to Account |
| 04 | 0001 | Zero dollar authorization |
| 06 | 0001 | Fraud reversal |
| 07 | 0001 | Sales draft credit adjustment |

Category 01/0005 "Interest Amount" is the code INTCALC puts on the interest transactions it writes. The names `TRAN-TYPE-CD` and `TRAN-CAT-CD` are also used in `TRAN-RECORD` (`app/cpy/CVTRA05Y.cpy`), so `app/cbl/CBTRN03C.cbl`, which copies both, qualifies them (`TRAN-TYPE-CD OF TRAN-RECORD`).

## Relationships

```mermaid
graph LR
    TT["TRANTYPE (TRAN-TYPE)"]
    TC["TRANCATG (type + category)"]
    DG["DISCGRP (group + type + category)"]
    TR["TRANSACT and DALYTRAN"]
    TB["TCATBAL (account + type + category)"]
    AC["ACCOUNT (ACCT-GROUP-ID)"]
    TC -->|"TRAN-TYPE-CD"| TT
    TR -->|"TRAN-TYPE-CD"| TT
    TR -->|"type + category"| TC
    TB -->|"type + category"| DG
    AC -->|"group"| DG
```

No program checks that a transaction's codes exist in TRANTYPE or TRANCATG when it is posted. POSTTRAN validates only the card, account, credit limit and expiry.

## Programs that use these records

| Copybook | Programs (from `docs/inventory.md`) |
|:--|:--|
| `CVTRA02Y` | CBACT04C |
| `CVTRA03Y` | CBTRN03C |
| `CVTRA04Y` | CBTRN03C |

Load jobs `app/jcl/DISCGRP.jcl`, `app/jcl/TRANTYPE.jcl` and `app/jcl/TRANCATG.jcl` define the clusters and REPRO the sample data into them; see [VSAM data stores](systems--vsam-data-stores).

## Key source files

| File | Purpose |
|:--|:--|
| `app/cpy/CVTRA02Y.cpy` | Disclosure group layout |
| `app/cpy/CVTRA03Y.cpy` | Transaction type layout |
| `app/cpy/CVTRA04Y.cpy` | Transaction category layout |
| `app/data/ASCII/discgrp.txt`, `app/data/ASCII/trantype.txt`, `app/data/ASCII/trancatg.txt` | Sample reference data |
| `app/cbl/CBACT04C.cbl` | Reads disclosure groups, with the `DEFAULT` fallback |
| `app/cbl/CBTRN03C.cbl` | Reads types and categories for the report |
