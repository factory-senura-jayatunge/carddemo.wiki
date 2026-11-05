# Interest calculation

Active contributors: Arunkumar Selvam, Abhijit Kshirsagar, Sanjay Rao, factory-senura-jayatunge

The INTCALC job runs `app/cbl/CBACT04C.cbl` to compute monthly interest. It reads every transaction category balance, looks up the annual rate for the account's disclosure group, writes one system-generated interest transaction per balance with a non-zero rate, and adds the total interest to each account's current balance.

## Purpose

Interest is computed from the category balances that [Transaction posting](features--transaction-posting) maintains. The interest transactions go to a new generation of `AWS.M2.CARDDEMO.SYSTRAN`, which COMBTRAN later merges into the transaction master (see [Statements](features--statements) and [Batch cycle](systems--batch-cycle)).

## Directory layout

```
app/
  cbl/CBACT04C.cbl      INTCALC program (takes a JCL PARM)
  jcl/INTCALC.jcl       PARM='2022071800'
  cpy/
    CVTRA01Y.cpy        TRAN-CAT-BAL-RECORD (input)
    CVTRA02Y.cpy        DIS-GROUP-RECORD (rates)
    CVACT01Y.cpy        ACCOUNT-RECORD (ACCT-GROUP-ID, balances)
    CVACT03Y.cpy        CARD-XREF-RECORD (card number for the transaction)
    CVTRA05Y.cpy        TRAN-RECORD (output)
tools/drivers/PARMRUN.cbl  local stand-in for EXEC PGM=...,PARM=
tests/integration/test_intcalc.py
```

## Key abstractions

| Name | File path | Description |
|:--|:--|:--|
| `EXTERNAL-PARMS` | `app/cbl/CBACT04C.cbl` | Linkage area: halfword `PARM-LENGTH` then `PARM-DATE PIC X(10)`. The PARM becomes the prefix of every generated `TRAN-ID`. |
| `DIS-GROUP-RECORD` | `app/cpy/CVTRA02Y.cpy` | 50 bytes. Key `DIS-ACCT-GROUP-ID X(10)` + `DIS-TRAN-TYPE-CD X(02)` + `DIS-TRAN-CAT-CD 9(04)`; rate `DIS-INT-RATE S9(04)V99` (annual percent). |
| `WS-LAST-ACCT-NUM`, `WS-TOTAL-INT` | `app/cbl/CBACT04C.cbl` | Control-break state: the account being accumulated and its interest so far. |
| `1200-GET-INTEREST-RATE` | `app/cbl/CBACT04C.cbl` | Rate lookup with the `DEFAULT` group fallback. |
| `1300-COMPUTE-INTEREST`, `1300-B-WRITE-TX` | `app/cbl/CBACT04C.cbl` | Monthly interest and the interest transaction. |
| `1400-COMPUTE-FEES` | `app/cbl/CBACT04C.cbl` | Empty paragraph (`EXIT.` only). Fees are not implemented. |
| `1050-UPDATE-ACCOUNT` | `app/cbl/CBACT04C.cbl` | Adds the total to `ACCT-CURR-BAL`, zeroes both cycle fields, rewrites. |

### Files and DD names

| DD | Dataset (from `app/jcl/INTCALC.jcl`) | Use |
|:--|:--|:--|
| `TCATBALF` | `AWS.M2.CARDDEMO.TCATBALF.VSAM.KSDS` | Read sequentially in key order |
| `XREFFILE` | `AWS.M2.CARDDEMO.CARDXREF.VSAM.KSDS` | Read by the alternate key `FD-XREF-ACCT-ID` |
| `XREFFIL1` | `AWS.M2.CARDDEMO.CARDXREF.VSAM.AIX.PATH` | The AIX path behind the alternate key |
| `ACCTFILE` | `AWS.M2.CARDDEMO.ACCTDATA.VSAM.KSDS` | Random read and rewrite (`OPEN I-O`) |
| `DISCGRP` | `AWS.M2.CARDDEMO.DISCGRP.VSAM.KSDS` | Random read |
| `TRANSACT` | `AWS.M2.CARDDEMO.SYSTRAN(+1)`, `RECFM=F`, `LRECL=350` | Sequential output |

## How it works

Because `TCATBALF` is keyed by account id first, all balances for one account arrive together. The main loop treats a change of `TRANCAT-ACCT-ID` as a control break.

```mermaid
graph TD
    A["Read next TCATBAL record"] --> B{"New account id?"}
    B -- yes --> C["1050 rewrite previous account (not on first record)"]
    C --> D["1100 read ACCOUNT, 1110 read XREF by account id"]
    B -- no --> E["Build DISCGRP key: ACCT-GROUP-ID + type + category"]
    D --> E
    E --> F{"DISCGRP key found?"}
    F -- "no (status 23)" --> G["Retry with group DEFAULT"]
    F -- yes --> H{"DIS-INT-RATE = 0?"}
    G --> H
    H -- no --> I["Interest = TRAN-CAT-BAL x rate / 1200"]
    I --> J["Write interest TRAN-RECORD to SYSTRAN"]
    H -- yes --> A
    J --> A
```

### Rate lookup

`1200-GET-INTEREST-RATE` reads `DISCGRP` with the account's `ACCT-GROUP-ID`, the balance's type code and category code. A status of `23` displays `DISCLOSURE GROUP RECORD MISSING` and `TRY WITH DEFAULT GROUP CODE`, moves `'DEFAULT'` into the group id and reads again in `1200-A-GET-DEFAULT-INT-RATE`. If the `DEFAULT` record is also missing, the program abends. Any other non-zero status abends as well.

### Interest arithmetic

`1300-COMPUTE-INTEREST` computes

```
WS-MONTHLY-INT = (TRAN-CAT-BAL * DIS-INT-RATE) / 1200
```

that is, the annual percentage rate divided by 12 months and by 100. `COMPUTE` has no `ROUNDED`, so the result is truncated to two decimals (`WS-MONTHLY-INT PIC S9(09)V99`); the test models this with `ROUND_DOWN`. The amount is added to `WS-TOTAL-INT` for the account.

### Interest transaction

`1300-B-WRITE-TX` fills `TRAN-RECORD` (`app/cpy/CVTRA05Y.cpy`):

| Field | Value |
|:--|:--|
| `TRAN-ID` | `PARM-DATE` followed by a 6-digit counter `WS-TRANID-SUFFIX`, for example `2022071800000001` |
| `TRAN-TYPE-CD`, `TRAN-CAT-CD` | `01` and `05` (stored as `0005`) |
| `TRAN-SOURCE` | `System` |
| `TRAN-DESC` | `Int. for a/c ` followed by the account id |
| `TRAN-AMT` | The monthly interest |
| `TRAN-MERCHANT-ID` | 0; merchant name, city and zip are spaces |
| `TRAN-CARD-NUM` | `XREF-CARD-NUM` from the alternate-key read |
| `TRAN-ORIG-TS`, `TRAN-PROC-TS` | Both the current timestamp in DB2 format |

### Account update

At each account break and once after end of file, `1050-UPDATE-ACCOUNT` adds `WS-TOTAL-INT` to `ACCT-CURR-BAL`, moves 0 to `ACCT-CURR-CYC-CREDIT` and `ACCT-CURR-CYC-DEBIT`, and rewrites the account. Resetting the cycle fields starts a new billing cycle, which also resets the limit check in POSTTRAN.

On `main`, the update for the last account sat in an `ELSE` branch of the loop that never runs once end of file is reached, so the final account was not rewritten. The `agent-readiness-tooling` branch moves it after `END-PERFORM` behind `IF WS-FIRST-TIME NOT = 'Y'` and adds `MOVE SPACES TO TRAN-RECORD` before each interest record so that the filler is spaces. Read `git diff origin/main -- app/cbl/CBACT04C.cbl` for the exact change.

### Error handling

Every open, read, rewrite and write is followed by a status check. A missing account (`ACCOUNT NOT FOUND: ...`) or cross-reference still leaves a non-`00` status, so the program abends through `9999-ABEND-PROGRAM` (`CEE3ABD`, code 999). INTCALC has no reject file.

## Running it locally

`CBACT04C` takes its `PARM` through the `PROCEDURE DIVISION USING EXTERNAL-PARMS` linkage, which a plain GnuCOBOL executable cannot receive. The local runner therefore calls it through `tools/drivers/PARMRUN.cbl`, which builds the halfword length and text and `CALL`s the program as a module. The `INTCALC` job in `tools/carddemo.py` passes `parm="2022071800"`, the value in the JCL, and writes `TRANSACT` as a new 350-byte fixed file. See [Local toolchain](systems--local-toolchain).

## Integration points

- Input balances: [Transaction posting](features--transaction-posting) and the `TCATBALF` load job.
- Rates: `DISCGRP` sample data and layout in [Reference data](records--reference-data).
- Output: the `SYSTRAN` GDG, merged into the transaction master by `app/jcl/COMBTRAN.jcl` ([Statements](features--statements)).
- Account layout: [Account and customer](records--account-and-customer).

## Entry points for modification

- Fees: implement `1400-COMPUTE-FEES`, which is already called after each interest computation.
- Rounding or rate rules: `1300-COMPUTE-INTEREST`, and the expectation loop in `tests/integration/test_intcalc.py`.
- Transaction id format: `1300-B-WRITE-TX`. The 10-character PARM plus 6-digit suffix fills the 16-byte `TRAN-ID`; a longer PARM would overflow it.

## Tests

`tests/integration/test_intcalc.py::InterestCalcTest::test_interest_transactions_and_account_updates_follow_the_rates` runs POSTTRAN first (RC 4), computes the expected interest per balance from the sample `discgrp.txt` with the `DEFAULT` fallback, runs INTCALC (RC 0), and checks the count and every field of the written transactions (id, type, category, source, description, filler, amount, card, merchant id, timestamps) and each account's new balance and zeroed cycle fields. Accounts with no balances must be unchanged. `tests/integration/test_abends.py` checks that a missing `TCATBALF` abends with U999.

## Key source files

| File | Purpose |
|:--|:--|
| `app/cbl/CBACT04C.cbl` | Interest computation and account update |
| `app/jcl/INTCALC.jcl` | Job, `PARM='2022071800'`, SYSTRAN GDG output |
| `app/cpy/CVTRA02Y.cpy` | Disclosure group (rate) layout |
| `app/cpy/CVTRA01Y.cpy` | Category balance layout |
| `tools/drivers/PARMRUN.cbl` | Local PARM driver |
| `tests/integration/test_intcalc.py` | Integration test |
