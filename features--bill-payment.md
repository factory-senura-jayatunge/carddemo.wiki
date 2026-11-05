# Bill payment

Bill payment (transaction `CB00`, program `COBIL00C`) pays off an account's whole current balance in one step. It records the payment as a new transaction in TRANSACT and sets the balance on the account record in ACCTDAT to zero.

Active contributors: Abhijit Kshirsagar, Arunkumar Selvam, Sanjay Rao

## Purpose

- Show the current balance of an account the user names.
- After confirmation, write a payment transaction for the full balance and subtract it from `ACCT-CURR-BAL`.
- Reached from main menu option 10 (`app/cpy/COMEN02Y.cpy`); see [Sign-on and menus](features--sign-on-and-menus).

There is no partial payment and no payment amount field: the amount is always the current balance.

## Directory layout

```text
app/
  cbl/COBIL00C.cbl    bill payment program (CB00)
  bms/COBIL00.bms     bill payment mapset (map COBIL0A)
  cpy/
    CVACT01Y.cpy      ACCOUNT-RECORD (ACCTDAT)
    CVACT03Y.cpy      CARD-XREF-RECORD (CXACAIX)
    CVTRA05Y.cpy      TRAN-RECORD (TRANSACT)
```

## Key abstractions

| Name | File | Description |
|:--|:--|:--|
| `PROCESS-ENTER-KEY` | `app/cbl/COBIL00C.cbl` | Validates the account ID and Confirm field, reads the account, and on confirmation builds and writes the payment. |
| `READ-ACCTDAT-FILE` | `app/cbl/COBIL00C.cbl` | `EXEC CICS READ ... UPDATE` of ACCTDAT by `ACCT-ID`. |
| `READ-CXACAIX-FILE` | `app/cbl/COBIL00C.cbl` | Reads the card cross-reference through the account-ID alternate index CXACAIX to find the card number for the transaction. |
| `GET-CURRENT-TIMESTAMP` | `app/cbl/COBIL00C.cbl` | `ASKTIME` and `FORMATTIME` into `YYYY-MM-DD HH:MM:SS` with zero microseconds. |
| `WRITE-TRANSACT-FILE` | `app/cbl/COBIL00C.cbl` | `EXEC CICS WRITE` of the payment to TRANSACT. |
| `UPDATE-ACCTDAT-FILE` | `app/cbl/COBIL00C.cbl` | `EXEC CICS REWRITE` of the account record with the reduced balance. |

## How it works

```mermaid
sequenceDiagram
    participant T as Terminal
    participant B as COBIL00C (CB00)
    participant A as ACCTDAT
    participant X as CXACAIX
    participant TX as TRANSACT
    T->>B: ENTER with account ID, Confirm blank
    B->>A: READ UPDATE by ACCT-ID
    B-->>T: show balance, "Confirm to make a bill payment..."
    T->>B: ENTER with Confirm = Y
    B->>A: READ UPDATE by ACCT-ID
    B->>X: READ by XREF-ACCT-ID (card number)
    B->>TX: STARTBR HIGH-VALUES, READPREV, ENDBR (highest ID)
    B->>TX: WRITE payment with ID + 1
    B->>A: REWRITE with ACCT-CURR-BAL - TRAN-AMT
    B-->>T: "Payment successful. Your Transaction ID is ..."
```

The program follows the pseudo-conversational pattern from [Online CICS layer](systems--online-cics). On first entry it sends an empty screen, unless the commarea extension `CDEMO-CB00-TRN-SELECTED` already holds a value, in which case it uses that value as the account ID and processes it at once.

`PROCESS-ENTER-KEY` works in this order:

1. A blank account ID gives "Acct ID can NOT be empty...".
2. The Confirm field decides the next step. `Y` or `y` sets `CONF-PAY-YES` and reads the account. Blank also reads the account, to show the balance. `N` or `n` clears the screen. Anything else gives "Invalid value. Valid values are (Y/N)...".
3. The balance is copied to the screen. If `ACCT-CURR-BAL` is zero or negative, the message is "You have nothing to pay...".
4. Without confirmation the message is "Confirm to make a bill payment...".
5. With confirmation the program builds the payment transaction and writes it, then updates the account.

### The payment transaction

The transaction ID is generated the same way as in [Online transactions](features--online-transactions): browse TRANSACT from `HIGH-VALUES`, read the previous (highest) record, add 1. The fields are fixed except for the card number, amount and timestamps:

| Field | Value |
|:--|:--|
| `TRAN-TYPE-CD` | `02` (Payment in `app/data/ASCII/trantype.txt`) |
| `TRAN-CAT-CD` | `2` (type 02 category 0002 is "Electronic payment" in `app/data/ASCII/trancatg.txt`) |
| `TRAN-SOURCE` | `POS TERM` |
| `TRAN-DESC` | `BILL PAYMENT - ONLINE` |
| `TRAN-AMT` | the current `ACCT-CURR-BAL` |
| `TRAN-CARD-NUM` | `XREF-CARD-NUM` from CXACAIX |
| `TRAN-MERCHANT-ID` | `999999999` |
| `TRAN-MERCHANT-NAME` | `BILL PAYMENT` |
| `TRAN-MERCHANT-CITY`, `TRAN-MERCHANT-ZIP` | `N/A` |
| `TRAN-ORIG-TS`, `TRAN-PROC-TS` | current CICS time from `GET-CURRENT-TIMESTAMP` |

After the write, `COMPUTE ACCT-CURR-BAL = ACCT-CURR-BAL - TRAN-AMT` brings the balance to zero and `UPDATE-ACCTDAT-FILE` rewrites the record that `READ-ACCTDAT-FILE` locked. Only the current balance changes; `ACCT-CURR-CYC-CREDIT` and `ACCT-CURR-CYC-DEBIT` are not touched. The amount is stored as a positive number, the same sign as the balance it pays.

### Error handling

Each file paragraph turns a non-normal response into a message ("Account ID NOT found...", "Unable to lookup XREF AIX file...", "Tran ID already exist...", "Unable to Update Account...") and calls `SEND-BILLPAY-SCREEN`. In this program `SEND-BILLPAY-SCREEN` only sends the map; it does not end the task, so the paragraph that called it carries on. In the confirmed path, `COMPUTE` and `UPDATE-ACCTDAT-FILE` run after `WRITE-TRANSACT-FILE` without checking `WS-ERR-FLG`, so a failed transaction write is still followed by the balance update. All file changes happen inside one CICS task, and whether they are backed out together on an abend depends on the recoverability settings of the files, which `app/csd/CARDDEMO.CSD` controls.

PF3 returns to `CDEMO-FROM-PROGRAM` (normally `COMEN01C`), and PF4 clears the screen.

## Integration points

- **ACCTDAT**, **CXACAIX** and **TRANSACT** CICS files in `app/csd/CARDDEMO.CSD`. Layouts are on [Account and customer](records--account-and-customer), [Card and cross-reference](records--card-and-xref) and [Transactions](records--transactions).
- **Batch.** The payment row in TRANSACT is picked up by the [transaction report](features--transaction-reports) and by CBEXPORT. It does not go through [transaction posting](features--transaction-posting), so the transaction category balance file TCATBAL is not updated for online payments.

## Entry points for modification

- **Partial payments.** Add an amount field to `app/bms/COBIL00.bms` and use it instead of `ACCT-CURR-BAL` when setting `TRAN-AMT` in `PROCESS-ENTER-KEY`.
- **Write-then-rewrite ordering.** To stop the balance update after a failed write, test `ERR-FLG-ON` before the `COMPUTE` in `PROCESS-ENTER-KEY`.
- **Transaction codes.** The type, category, source and merchant values are literals in `PROCESS-ENTER-KEY`. Keep them consistent with the reference data described on [Reference data](records--reference-data).

The program contains `EXEC CICS`, so it is not built or tested locally (see [Local toolchain](systems--local-toolchain)).

## Key source files

| File | Purpose |
|:--|:--|
| `app/cbl/COBIL00C.cbl` | Bill payment logic. |
| `app/bms/COBIL00.bms` | Bill payment screen. |
| `app/cpy/CVACT01Y.cpy` | Account record, including `ACCT-CURR-BAL`. |
| `app/cpy/CVACT03Y.cpy` | Card cross-reference record. |
| `app/cpy/CVTRA05Y.cpy` | Transaction record. |
| `app/csd/CARDDEMO.CSD` | Transaction `CB00` and the file definitions. |
