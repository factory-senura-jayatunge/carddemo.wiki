# Online transactions

Three CICS programs let a signed-on user browse, inspect and add card transactions in the TRANSACT VSAM KSDS: `COTRN00C` lists them ten per page, `COTRN01C` shows one in full, and `COTRN02C` adds a new one after validating every field. Date fields are checked through `CSUTLDTC`, a wrapper around the Language Environment service CEEDAYS.

Active contributors: Abhijit Kshirsagar, Arunkumar Selvam, Sanjay Rao, factory-senura-jayatunge

## Purpose

| Transaction | Program | Menu option | What it does |
|:--|:--|:--|:--|
| `CT00` | `app/cbl/COTRN00C.cbl` | 6, Transaction List | Pages through TRANSACT by transaction ID, 10 rows per page. `S` on a row opens it in `CT01`. |
| `CT01` | `app/cbl/COTRN01C.cbl` | 7, Transaction View | Reads one transaction by ID and shows every field. |
| `CT02` | `app/cbl/COTRN02C.cbl` | 8, Transaction Add | Validates input, resolves the account or card through the cross-reference, assigns the next transaction ID and writes the record. |

The transaction record is `TRAN-RECORD` in `app/cpy/CVTRA05Y.cpy` (350 bytes, key `TRAN-ID` PIC X(16)); see [Transactions](records--transactions).

## Directory layout

```text
app/
  cbl/
    COTRN00C.cbl    transaction list (CT00)
    COTRN01C.cbl    transaction view (CT01)
    COTRN02C.cbl    transaction add (CT02)
    CSUTLDTC.cbl    date validation through CEEDAYS
  cpy/
    CVTRA05Y.cpy    TRAN-RECORD layout
    CVACT03Y.cpy    CARD-XREF-RECORD layout (used by CT02)
  bms/
    COTRN00.bms, COTRN01.bms, COTRN02.bms
tools/shims/CEEDAYS.cbl            local stand-in for LE CEEDAYS
tests/unit/cobol/csutldtc_test.cbl COBOL driver for CSUTLDTC
tests/unit/test_date_routines.py   unit tests for CEEDAYS shim and CSUTLDTC
```

## Key abstractions

| Name | File | Description |
|:--|:--|:--|
| `CDEMO-CT00-INFO` | `app/cbl/COTRN00C.cbl` | Fields appended after `CARDDEMO-COMMAREA`: first and last transaction ID on the page, page number, next-page flag, selection flag and selected ID. `COTRN01C` and `COTRN02C` declare the same layout as `CDEMO-CT01-INFO` and `CDEMO-CT02-INFO`, which is how the selected ID reaches them. |
| `PROCESS-PAGE-FORWARD`, `PROCESS-PAGE-BACKWARD` | `app/cbl/COTRN00C.cbl` | Browse TRANSACT with `STARTBR` and `READNEXT` or `READPREV` to fill 10 rows. |
| `VALIDATE-INPUT-KEY-FIELDS` | `app/cbl/COTRN02C.cbl` | Requires an account ID or a card number and looks up the other one in the cross-reference. |
| `VALIDATE-INPUT-DATA-FIELDS` | `app/cbl/COTRN02C.cbl` | Checks that every data field is present and well formed and calls `CSUTLDTC` for both dates. |
| `ADD-TRANSACTION` | `app/cbl/COTRN02C.cbl` | Finds the highest transaction ID, adds 1 and writes the new record. |
| `CSUTLDTC` | `app/cbl/CSUTLDTC.cbl` | Callable date check. Takes a 10-byte date, a 10-byte format and returns an 80-byte result with severity, message number and text. |

## How it works

```mermaid
graph LR
    MEN["COMEN01C (CM00)"] -->|"option 6"| LST["COTRN00C (CT00)"]
    MEN -->|"option 7"| VW["COTRN01C (CT01)"]
    MEN -->|"option 8"| ADD["COTRN02C (CT02)"]
    LST -->|"S on a row"| VW
    VW -->|"PF5"| LST
    LST -->|"browse"| TX[("TRANSACT KSDS")]
    VW -->|"READ"| TX
    ADD -->|"READPREV, WRITE"| TX
    ADD -->|"READ"| XR[("CCXREF / CXACAIX")]
    ADD -->|"CALL"| DT["CSUTLDTC"]
    DT -->|"CALL"| CEE["CEEDAYS (LE)"]
```

All three programs use the pseudo-conversational pattern described in [Online CICS layer](systems--online-cics): with `EIBCALEN` = 0 they transfer control to `COSGN00C`, and each screen ends with `EXEC CICS RETURN TRANSID(...) COMMAREA(...)`.

### Transaction list (CT00)

- On first entry `COTRN00C` runs `PROCESS-ENTER-KEY` straight away, so the first page appears without input.
- ENTER first looks for a non-blank selection field `SEL0001I` to `SEL0010I`. `S` or `s` stores the row's ID in `CDEMO-CT00-TRN-SELECTED` and transfers control to `COTRN01C`. Any other value gives "Invalid selection. Valid value is S".
- The "Tran ID" input field sets the browse start key. It must be numeric ("Tran ID must be Numeric ..."). Blank starts from `LOW-VALUES`, the top of the file.
- PF8 continues from `CDEMO-CT00-TRNID-LAST` when the next-page flag is set. PF7 goes back from `CDEMO-CT00-TRNID-FIRST` when the page number is above 1. At either end the program shows "You are already at the top of the page..." or "...bottom of the page...".
- `PROCESS-PAGE-FORWARD` reads one record ahead after filling the page to decide whether there is a next page.
- Each row shows ID, original date as MM/DD/YY (from `TRAN-ORIG-TS`), description and amount.
- The list covers the whole TRANSACT file. It is not filtered by the signed-on user's account or card.
- PF3 returns to `COMEN01C`.

### Transaction view (CT01)

- If the commarea carries a selected ID from `CT00`, `COTRN01C` reads and shows it on first entry. Otherwise the user types an ID; blank gives "Tran ID can NOT be empty...".
- `READ-TRANSACT-FILE` reads TRANSACT by `TRAN-ID` with the `UPDATE` option, although the program never rewrites the record. NOTFND gives "Transaction ID NOT found...".
- The screen shows card number, type and category codes, source, amount, description, original and processing timestamps, and merchant ID, name, city and ZIP.
- PF3 returns to the calling program (or `COMEN01C`), PF4 clears the screen, PF5 goes to the list `COTRN00C`.

### Transaction add (CT02)

`PROCESS-ENTER-KEY` runs both validation paragraphs and then looks at the Confirm field. Only `Y` or `y` adds the record. Blank or `N` asks "Confirm to add this transaction...", and any other value gives "Invalid value. Valid values are (Y/N)...".

Validation stops at the first error, because `SEND-TRNADD-SCREEN` in this program ends with its own `EXEC CICS RETURN`:

1. **Key fields.** If an account ID is entered it must be numeric, and `READ-CXACAIX-FILE` reads the alternate index CXACAIX by account ID to fill in the card number. Otherwise the card number must be numeric and `READ-CCXREF-FILE` reads CCXREF to fill in the account ID. With neither, the message is "Account or Card Number must be entered...".
2. **Required fields.** Type code, category code, source, description, amount, original date, processing date, merchant ID, name, city and ZIP must all be filled in.
3. **Formats.** Type and category codes must be numeric. The amount must look like `-99999999.99` or `+99999999.99`: sign, 8 digits, point, 2 digits. Both dates must look like `YYYY-MM-DD`. Merchant ID must be numeric.
4. **Real dates.** Each date goes to `CSUTLDTC` with the format `YYYY-MM-DD`. A result severity other than `0000` is an error unless the message number is `2513`.

`ADD-TRANSACTION` then generates the ID: it starts a browse at `HIGH-VALUES`, reads the previous record (the highest key), ends the browse and adds 1. On an empty file `READPREV` returns ENDFILE, the ID becomes 0 and the first transaction gets ID 1. The record is filled from the screen and written with `EXEC CICS WRITE`. The success message is "Transaction added successfully.  Your Tran ID is ...". DUPKEY or DUPREC gives "Tran ID already exist...". This read-highest-then-write scheme has no lock between the two steps; two users adding at the same moment can compute the same ID, and the second write then fails with the duplicate key message.

Other keys: PF4 clears the screen. PF5 (`COPY-LAST-TRAN-DATA`) copies the data fields of the last transaction in the file onto the screen and runs the ENTER logic again. PF3 returns to the caller.

The program declares `WS-ACCTDAT-FILE` and copies the account layout `CVACT01Y`, but never reads ACCTDAT. Adding a transaction online does not change the account balance. Balances change in the batch [transaction posting](features--transaction-posting) job, which reads the daily transaction file, not TRANSACT, and online in [Bill payment](features--bill-payment).

### CSUTLDTC and CEEDAYS

`app/cbl/CSUTLDTC.cbl` copies the date and format into variable-length strings, calls `CEEDAYS` to convert the date to a Lilian day number and maps the 12-byte feedback code to a short text such as "Date is valid", "Datevalue error", "Invalid month" or "Unsupp. Range". It returns a message laid out as severity (4 characters), "Mesg Code:", message number (4), result text, the tested date and the mask, and sets `RETURN-CODE` to the severity.

The `2513` that `COTRN02C` and `CORPT00C` tolerate is the message number in `FC-UNSUPP-RANGE` (feedback token `X'000309D1...'`, and hex `09D1` is 2513). An "unsupported range" result therefore does not block the transaction.

On z/OS, `CEEDAYS` is the Language Environment callable service. Locally, `tools/shims/CEEDAYS.cbl` stands in for it, and `CSUTLDTC` is one of the programs built by `make build`. `tests/unit/test_date_routines.py` drives both through `tests/unit/cobol/csutldtc_test.cbl` and `tests/unit/cobol/ceedays_test.cbl`. See [Local toolchain](systems--local-toolchain). The three `CO*` programs themselves contain `EXEC CICS` and are not built locally.

## Integration points

- **Files.** TRANSACT (browse, read, write), CCXREF and its alternate index CXACAIX (read), all defined as CICS FILEs in `app/csd/CARDDEMO.CSD`. Record layouts are on [Transactions](records--transactions) and [Card and cross-reference](records--card-and-xref).
- **Menus.** Reached from main menu options 6, 7 and 8 in `app/cpy/COMEN02Y.cpy` ([Sign-on and menus](features--sign-on-and-menus)).
- **Batch.** The POSTTRAN job writes TRANSACT (`app/cbl/CBTRN02C.cbl` opens it `OUTPUT`), and TRANREPT and CBEXPORT read it. Because TRANREPT unloads the whole KSDS, a transaction added online is included in the next [transaction report](features--transaction-reports) when its processing date falls inside the report's date range.

## Entry points for modification

- **Page size.** The list uses 10 hard-coded rows (`SEL0001I` to `SEL0010I` in the map, `WHEN 1` to `WHEN 10` in `POPULATE-TRAN-DATA` and `INITIALIZE-TRAN-DATA`). Changing it means editing `app/bms/COTRN00.bms` and those paragraphs together.
- **Filtering the list by account.** The browse key is `TRAN-ID` only. Filtering by card or account would need a check inside the `READNEXT` loop or an alternate index on TRANSACT.
- **Validation rules for new transactions.** Edit `VALIDATE-INPUT-DATA-FIELDS` in `app/cbl/COTRN02C.cbl`. The type and category codes are only checked for being numeric, not against the TRANTYPE or TRANCATG reference files ([Reference data](records--reference-data)).
- **Date validation.** Change `app/cbl/CSUTLDTC.cbl`; it is shared with `CORPT00C`. Run `make test-unit TEST_ARGS="-k date"` to exercise it locally.

## Key source files

| File | Purpose |
|:--|:--|
| `app/cbl/COTRN00C.cbl` | Transaction list with forward and backward paging. |
| `app/cbl/COTRN01C.cbl` | Single transaction view. |
| `app/cbl/COTRN02C.cbl` | Transaction add: validation, cross-reference lookup, ID generation, write. |
| `app/cbl/CSUTLDTC.cbl` | Date validation wrapper around CEEDAYS. |
| `app/cpy/CVTRA05Y.cpy` | TRANSACT record layout. |
| `app/bms/COTRN00.bms`, `app/bms/COTRN01.bms`, `app/bms/COTRN02.bms` | Screen definitions. |
| `tools/shims/CEEDAYS.cbl` | Local CEEDAYS replacement used by the GnuCOBOL build. |
| `tests/unit/test_date_routines.py` | Unit tests for CEEDAYS and CSUTLDTC. |
