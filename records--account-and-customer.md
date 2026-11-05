# Account and customer

Active contributors: Abhijit Kshirsagar, Sanjay Rao, Arunkumar Selvam

The account record holds balances, limits and dates for one credit card account; the customer record holds the person behind it. Accounts and customers are not linked directly: the [card cross-reference](records--card-and-xref) joins them.

## Purpose

`ACCOUNT-RECORD` (`app/cpy/CVACT01Y.cpy`) is updated by transaction posting and interest calculation and shown and edited online. `CUSTOMER-RECORD` (`app/cpy/CVCUS01Y.cpy`) is mostly read: by the account view and update screens, the statement program, the export job and the READCUST print job. Both live in KSDS files keyed by their id.

## Account record (`CVACT01Y`)

Copybook: `app/cpy/CVACT01Y.cpy`. Record length 300 (header comment `RECLN 300`, `RECORDSIZE(300 300)` in `app/jcl/ACCTFILE.jcl`).

| Level / name | PICTURE | Start | Length | Meaning |
|:--|:--|--:|--:|:--|
| 01 `ACCOUNT-RECORD` | group | 1 | 300 | |
| 05 `ACCT-ID` | `9(11)` | 1 | 11 | Account number. Primary key (`KEYS(11 0)`). |
| 05 `ACCT-ACTIVE-STATUS` | `X(01)` | 12 | 1 | Active flag; `Y` in every sample row. |
| 05 `ACCT-CURR-BAL` | `S9(10)V99` | 13 | 12 | Current balance, zoned decimal with overpunch sign. |
| 05 `ACCT-CREDIT-LIMIT` | `S9(10)V99` | 25 | 12 | Credit limit. |
| 05 `ACCT-CASH-CREDIT-LIMIT` | `S9(10)V99` | 37 | 12 | Cash advance limit. |
| 05 `ACCT-OPEN-DATE` | `X(10)` | 49 | 10 | Open date, `YYYY-MM-DD`. |
| 05 `ACCT-EXPIRAION-DATE` | `X(10)` | 59 | 10 | Expiration date (the misspelling is in the source). |
| 05 `ACCT-REISSUE-DATE` | `X(10)` | 69 | 10 | Card reissue date. |
| 05 `ACCT-CURR-CYC-CREDIT` | `S9(10)V99` | 79 | 12 | Credits posted in the current cycle. |
| 05 `ACCT-CURR-CYC-DEBIT` | `S9(10)V99` | 91 | 12 | Debits posted in the current cycle. |
| 05 `ACCT-ADDR-ZIP` | `X(10)` | 103 | 10 | Billing zip code. |
| 05 `ACCT-GROUP-ID` | `X(10)` | 113 | 10 | Disclosure group id, the first part of the `DIS-GROUP-KEY` (see [Reference data](records--reference-data)). |
| 05 `FILLER` | `X(178)` | 123 | 178 | Unused. |

How the fields are used:

- POSTTRAN (`app/cbl/CBTRN02C.cbl`, paragraph `2800-UPDATE-ACCOUNT-REC`) adds each posted amount to `ACCT-CURR-BAL`, and to `ACCT-CURR-CYC-CREDIT` when the amount is zero or positive or to `ACCT-CURR-CYC-DEBIT` when it is negative. Before posting it rejects with reason 102 when `ACCT-CREDIT-LIMIT` is below `ACCT-CURR-CYC-CREDIT - ACCT-CURR-CYC-DEBIT + amount`, and with 103 when `ACCT-EXPIRAION-DATE` is earlier than the first 10 characters of the transaction's origin timestamp. See [Transaction posting](features--transaction-posting).
- INTCALC (`app/cbl/CBACT04C.cbl`) moves `ACCT-GROUP-ID` into the disclosure group key to look up the rate. All 50 sample accounts in `app/data/ASCII/acctdata.txt` have a blank group id, so the read gets status 23 and the program retries with group `DEFAULT`. See [Interest calculation](features--interest-calculation).
- The online programs `COACTVWC` and `COACTUPC` read and rewrite it through CICS FILE `ACCTDAT`; `COBIL00C` (bill payment) rewrites it after a payment, and `COTRN02C` (add transaction) reads it. See [Account management](features--account-management).

## Customer record (`CVCUS01Y`)

Copybook: `app/cpy/CVCUS01Y.cpy`. Record length 500 (`RECLN 500`, `RECORDSIZE(500 500)` in `app/jcl/CUSTFILE.jcl`).

| Level / name | PICTURE | Start | Length | Meaning |
|:--|:--|--:|--:|:--|
| 01 `CUSTOMER-RECORD` | group | 1 | 500 | |
| 05 `CUST-ID` | `9(09)` | 1 | 9 | Customer number. Primary key (`KEYS(9 0)`). |
| 05 `CUST-FIRST-NAME` | `X(25)` | 10 | 25 | First name. |
| 05 `CUST-MIDDLE-NAME` | `X(25)` | 35 | 25 | Middle name. |
| 05 `CUST-LAST-NAME` | `X(25)` | 60 | 25 | Last name. |
| 05 `CUST-ADDR-LINE-1` | `X(50)` | 85 | 50 | Address line 1. |
| 05 `CUST-ADDR-LINE-2` | `X(50)` | 135 | 50 | Address line 2. |
| 05 `CUST-ADDR-LINE-3` | `X(50)` | 185 | 50 | Address line 3 (the account update screen treats it as the city). |
| 05 `CUST-ADDR-STATE-CD` | `X(02)` | 235 | 2 | State code. |
| 05 `CUST-ADDR-COUNTRY-CD` | `X(03)` | 237 | 3 | Country code. |
| 05 `CUST-ADDR-ZIP` | `X(10)` | 240 | 10 | Zip code. |
| 05 `CUST-PHONE-NUM-1` | `X(15)` | 250 | 15 | Primary phone. |
| 05 `CUST-PHONE-NUM-2` | `X(15)` | 265 | 15 | Secondary phone. |
| 05 `CUST-SSN` | `9(09)` | 280 | 9 | Social Security number. Sensitive. |
| 05 `CUST-GOVT-ISSUED-ID` | `X(20)` | 289 | 20 | Government id number. Sensitive. |
| 05 `CUST-DOB-YYYY-MM-DD` | `X(10)` | 309 | 10 | Date of birth, `YYYY-MM-DD`. |
| 05 `CUST-EFT-ACCOUNT-ID` | `X(10)` | 319 | 10 | Bank account for electronic payments. |
| 05 `CUST-PRI-CARD-HOLDER-IND` | `X(01)` | 329 | 1 | Primary card holder flag. |
| 05 `CUST-FICO-CREDIT-SCORE` | `9(03)` | 330 | 3 | FICO score. |
| 05 `FILLER` | `X(168)` | 333 | 168 | Unused. |

The sample file `app/data/ASCII/custdata.txt` (50 records) is synthetic, but the layout carries an SSN and a government id, which `docs/security/data-handling.md` classifies as sensitive. The `sensitive-display` lint rule rejects any `DISPLAY` of these fields. See [Security](security).

## Legacy customer layout (`CUSTREC`)

`app/cpy/CUSTREC.cpy` declares the same `CUSTOMER-RECORD` with the same 500 bytes and field sizes. Two differences:

- The date of birth field is named `CUST-DOB-YYYYMMDD` (no hyphens between the parts) instead of `CUST-DOB-YYYY-MM-DD`.
- The lines from `CUST-FIRST-NAME` to `CUST-FICO-CREDIT-SCORE` are indented with tab characters.

Only the statement program `app/cbl/CBSTM03A.CBL` copies it. The tabs are why `tools/batch-programs.toml` compiles with `-ftab-width=4`, and they are the `tab-character` findings recorded for this file in `cobol-lint-baseline.json`. See [Statements](features--statements) and [COBOL linter](systems--cobol-linter).

## Relationships

- An account has one or more cards (`CARD-ACCT-ID`) and one or more cross-reference rows (`XREF-ACCT-ID`); a customer appears in the cross-reference through `XREF-CUST-ID`. See [Card and cross-reference](records--card-and-xref).
- An account owns category balances keyed by `TRANCAT-ACCT-ID` (see [Transactions](records--transactions)) and points at a disclosure group through `ACCT-GROUP-ID` (see [Reference data](records--reference-data)).
- `ACCT-ADDR-ZIP` duplicates the customer zip; nothing in the code keeps the two in sync.

## Programs that use these records

From the "Used by programs" column of `docs/inventory.md`:

| Copybook | Programs |
|:--|:--|
| `CVACT01Y` | CBACT01C, CBACT04C, CBEXPORT, CBIMPORT, CBSTM03A, CBTRN01C, CBTRN02C, COACCT01, COACTUPC, COACTVWC, COBIL00C, COPAUA0C, COPAUS0C, COTRN02C |
| `CVCUS01Y` | CBCUS01C, CBEXPORT, CBIMPORT, CBTRN01C, COACTUPC, COACTVWC, COCRDSLC, COCRDUPC, COPAUA0C, COPAUS0C |
| `CUSTREC` | CBSTM03A |

`COACCT01` belongs to the [VSAM and MQ module](optional-modules--vsam-mq); `COPAUA0C` and `COPAUS0C` belong to the [authorization module](optional-modules--authorization-ims-db2-mq).

## Key source files

| File | Purpose |
|:--|:--|
| `app/cpy/CVACT01Y.cpy` | Account layout |
| `app/cpy/CVCUS01Y.cpy` | Customer layout |
| `app/cpy/CUSTREC.cpy` | Legacy customer layout for `CBSTM03A` |
| `app/jcl/ACCTFILE.jcl` | Defines and loads the account KSDS |
| `app/jcl/CUSTFILE.jcl` | Defines and loads the customer KSDS |
| `app/data/ASCII/acctdata.txt`, `app/data/ASCII/custdata.txt` | Sample data, 50 records each |
| `app/cbl/CBACT01C.cbl`, `app/cbl/CBCUS01C.cbl` | READACCT and READCUST print jobs |
