# Account management

Two CICS programs let a signed-on user look up an account and change it. `app/cbl/COACTVWC.cbl` (transaction CAVW) shows one account with its customer, and `app/cbl/COACTUPC.cbl` (transaction CAUP, 4236 lines, the largest program in the repository) edits the same account and customer data, asks for confirmation, and rewrites both VSAM records under a lock.

Active contributors: Abhijit Kshirsagar, Sanjay Rao, Arunkumar Selvam

## Purpose

- Account view (menu option 1, "Account View") reads the card cross-reference, account master and customer master for an 11-digit account number and displays them read-only.
- Account update (menu option 2, "Account Update") shows the same data in unprotected fields, validates every changed field, and writes the account and customer records back after the user presses PF5.

Both options are listed in the user menu table `app/cpy/COMEN02Y.cpy` with user type `U`. See [Sign-on and menus](features--sign-on-and-menus) for how the menu routes to them, and [Online CICS layer](systems--online-cics) for the pseudo-conversational pattern both programs follow.

## Directory layout

```text
app/
  cbl/
    COACTVWC.cbl      account view (CAVW)
    COACTUPC.cbl      account update (CAUP)
  bms/
    COACTVW.bms       mapset COACTVW, map CACTVWA
    COACTUP.bms       mapset COACTUP, map CACTUPA
  cpy-bms/
    COACTVW.CPY       symbolic map for CACTVWA
    COACTUP.CPY       symbolic map for CACTUPA
  cpy/
    COCOM01Y.cpy      shared commarea (CARDDEMO-COMMAREA)
    CVCRD01Y.cpy      work area: AID key, next program/map, CC-ACCT-ID
    CVACT01Y.cpy      ACCOUNT-RECORD
    CVACT03Y.cpy      CARD-XREF-RECORD
    CVCUS01Y.cpy      CUSTOMER-RECORD
    CSUTLDWY.cpy      date edit working storage
    CSUTLDPY.cpy      date edit paragraphs (EDIT-DATE-CCYYMMDD ...)
    CSLKPCDY.cpy      lookup tables: area codes, states, state+zip
    CSSETATY.cpy      template that turns an invalid field red
    CSSTRPFY.cpy      YYYY-STORE-PFKEY (maps EIBAID to CCARD-AID)
  csd/
    CARDDEMO.CSD      PROGRAM, TRANSACTION, MAPSET and FILE definitions
```

## Key abstractions

| Name | File path | Description |
|:--|:--|:--|
| `CARDDEMO-COMMAREA` | `app/cpy/COCOM01Y.cpy` | Shared commarea. These programs use `CDEMO-FROM-PROGRAM`, `CDEMO-FROM-TRANID`, `CDEMO-PGM-CONTEXT` (enter or reenter), `CDEMO-ACCT-ID`, `CDEMO-CUST-ID` and `CDEMO-CARD-NUM`. |
| `WS-THIS-PROGCOMMAREA` (update) | `app/cbl/COACTUPC.cbl:652-849` | Program-private state appended after the shared commarea: the state flag `ACUP-CHANGE-ACTION`, the values as fetched (`ACUP-OLD-DETAILS`) and the values as typed (`ACUP-NEW-DETAILS`). |
| `ACUP-CHANGE-ACTION` | `app/cbl/COACTUPC.cbl:654-668` | One-byte state: low-values or spaces (not fetched), `S` (show details), `E` (changes have errors), `N` (changes valid, not confirmed), `C` (committed), `L` (lock error), `F` (rewrite failed). |
| `CC-WORK-AREA` | `app/cpy/CVCRD01Y.cpy` | Per-task work area: `CCARD-AID` set from the AID key, `CC-ACCT-ID`, `CCARD-NEXT-PROG/MAPSET/MAP`, `CCARD-ERROR-MSG`. |
| `ACCT-UPDATE-RECORD`, `CUST-UPDATE-RECORD` | `app/cbl/COACTUPC.cbl` (working storage) | Layouts built from the new values and passed to `REWRITE`. Dates are rebuilt as `YYYY-MM-DD` and phone numbers as `(AAA)BBB-CCCC`. |
| `EDIT-DATE-CCYYMMDD` | `app/cpy/CSUTLDPY.cpy:18-331` | Reusable date edit: year, month, day, combination checks, then a call to `CSUTLDTC` (LE `CEEDAYS`). |
| `EDIT-DATE-OF-BIRTH` | `app/cpy/CSUTLDPY.cpy:341-372` | Rejects a date of birth that is not before today. |
| `VALID-US-STATE-CODE`, `VALID-US-STATE-ZIP-CD2-COMBO`, `VALID-GENERAL-PURP-CODE` | `app/cpy/CSLKPCDY.cpy` | 88-level lookup lists: US state codes, state plus the first two zip digits, and North American general-purpose area codes (from the NANPA list). |
| `CSSETATY` | `app/cpy/CSSETATY.cpy` | `COPY ... REPLACING` template, used about 40 times in `3300-SETUP-SCREEN-ATTRS`. If a field's flag is not-ok or blank on reentry, it sets the field colour to red and puts `*` in a blank field. |

## Files read and updated

Both programs use the CICS FILE names defined in `app/csd/CARDDEMO.CSD`. The record layouts are on [Account and customer](records--account-and-customer) and [Card and cross-reference](records--card-and-xref).

| CICS FILE | Data set (CSD `DSNAME`) | Key | View (`COACTVWC`) | Update (`COACTUPC`) |
|:--|:--|:--|:--|:--|
| `CXACAIX` | `AWS.M2.CARDDEMO.CARDXREF.VSAM.AIX.PATH` | account id (alternate index over the card xref) | `READ` in `9200-GETCARDXREF-BYACCT` to get customer id and card number | same `READ` |
| `ACCTDAT` | `AWS.M2.CARDDEMO.ACCTDATA.VSAM.KSDS` | account id | `READ` in `9300-GETACCTDATA-BYACCT` | `READ`, then `READ UPDATE` and `REWRITE` in `9600-WRITE-PROCESSING` |
| `CUSTDAT` | `AWS.M2.CARDDEMO.CUSTDATA.VSAM.KSDS` | customer id | `READ` in `9400-GETCUSTDATA-BYCUST` | `READ`, then `READ UPDATE` and `REWRITE` |

The programs never read `CCXREF` (the card-keyed base cluster) directly. They go through the account-keyed path `CXACAIX`, because the user types an account number. `COACTVWC` also declares `CARDDAT` and `CARDAIX` literals but does not read them.

## How it works

### Shared entry logic

Both programs start the same way, which is the pattern described in [Online CICS layer](systems--online-cics):

1. `EXEC CICS HANDLE ABEND LABEL(ABEND-ROUTINE)`.
2. If `EIBCALEN = 0`, or the caller is the menu `COMEN01C` and the context is not reenter, the commarea and the private state are initialized. Otherwise the first part of `DFHCOMMAREA` is copied into `CARDDEMO-COMMAREA` and the rest into `WS-THIS-PROGCOMMAREA`.
3. `YYYY-STORE-PFKEY` (from `app/cpy/CSSTRPFY.cpy`) converts `EIBAID` into `CCARD-AID`. A key the screen does not accept is treated as Enter.
4. PF3 returns to the caller: `CDEMO-FROM-PROGRAM`/`CDEMO-FROM-TRANID` if set, otherwise `COMEN01C`/`CM00`, by `EXEC CICS XCTL` with the commarea. `COACTUPC` issues `EXEC CICS SYNCPOINT` before the XCTL.
5. Every other path ends in `COMMON-RETURN`, which joins the two commarea parts into a 2000-byte `WS-COMMAREA` and issues `EXEC CICS RETURN TRANSID(...) COMMAREA(...)`.

### Account view (COACTVWC)

```mermaid
sequenceDiagram
    participant U as User
    participant V as "COACTVWC (CAVW)"
    participant X as CXACAIX
    participant A as ACCTDAT
    participant C as CUSTDAT
    U->>V: menu option 1 (XCTL from COMEN01C)
    V-->>U: SEND MAP CACTVWA, prompt for account
    U->>V: Enter with account number
    V->>V: 2210-EDIT-ACCOUNT (11 digits, non-zero)
    V->>X: READ by account id
    X-->>V: customer id, card number
    V->>A: READ by account id
    V->>C: READ by customer id
    V-->>U: SEND MAP with account and customer fields
    U->>V: PF3
    V->>U: XCTL back to caller or COMEN01C
```

- `0000-MAIN` (`app/cbl/COACTVWC.cbl:262-407`) accepts only Enter and PF3. On first entry (`CDEMO-PGM-ENTER`) it sends the empty map. On reentry it runs `2000-PROCESS-INPUTS` (receive and edit) and, if the edit passed, `9000-READ-ACCT`.
- `2210-EDIT-ACCOUNT` rejects a blank, non-numeric or all-zero account with "Account Filter must be a non-zero 11 digit number".
- `9000-READ-ACCT` stops at the first failed read. A `NOTFND` on any file sets an error message that names the file, and any other response formats `WS-FILE-ERROR-MESSAGE` with the RESP and RESP2 codes.
- `1200-SETUP-SCREEN-VARS` moves the record fields to the map. The SSN is shown as `NNN-NN-NNNN`; see [Security](security) for how the repository treats SSNs and card numbers.

### Account update (COACTUPC)

The update program is a state machine driven by `ACUP-CHANGE-ACTION`, which survives between screens in the private commarea. `0000-MAIN` (`app/cbl/COACTUPC.cbl:859-1020`) picks the path and `2000-DECIDE-ACTION` (`app/cbl/COACTUPC.cbl:2562-2645`) moves between states.

```mermaid
stateDiagram-v2
    [*] --> NotFetched: first entry or from menu
    NotFetched --> NotFetched: blank or invalid account, or read failed
    NotFetched --> ShowDetails: valid account, xref + account + customer read
    ShowDetails --> ShowDetails: Enter, no change detected
    ShowDetails --> ChangesNotOk: Enter, a field edit failed
    ChangesNotOk --> ChangesNotOk: Enter, still errors
    ShowDetails --> NotConfirmed: Enter, all edits passed
    ChangesNotOk --> NotConfirmed: Enter, all edits passed
    NotConfirmed --> Done: PF5, both REWRITEs normal
    NotConfirmed --> LockError: PF5, READ UPDATE failed
    NotConfirmed --> Failed: PF5, REWRITE failed
    NotConfirmed --> ShowDetails: PF5, record changed by someone else
    ShowDetails --> ShowDetails: PF12, re-read from files
    Done --> NotFetched: next Enter
    LockError --> NotFetched: next Enter
    Failed --> NotFetched: next Enter
```

The states map to `ACUP-CHANGE-ACTION` values: NotFetched is low-values or spaces, ShowDetails `S`, ChangesNotOk `E`, NotConfirmed `N`, Done `C`, LockError `L`, Failed `F`.

Allowed keys (`app/cbl/COACTUPC.cbl:905-916`): Enter, PF3, PF5 only in state `N`, and PF12 only after details were fetched. Any other key is treated as Enter. `3250-SETUP-INFOMSG` shows the matching prompt, for example "Enter or update id of account to update", "Update account details presented above.", "Changes validated.Press F5 to save", "Changes committed to database" or "Changes unsuccessful. Please try again".

`3300-SETUP-SCREEN-ATTRS` first protects every field (`3310-PROTECT-ALL-ATTRS`). Only the account number is unprotected while details are not fetched, and only the data fields (`3320-UNPROTECT-FEW-ATTRS`) are unprotected in states `S` and `E`. In states `N` and `C` everything stays protected, so the user can only confirm with PF5, cancel with PF12, or leave with PF3.

### Receiving the screen

`1100-RECEIVE-MAP` (`app/cbl/COACTUPC.cbl:1039-1426`) receives `CACTUPA` into `CACTUPAI` and copies each input field into `ACUP-NEW-DETAILS`. A field that contains `*` or spaces becomes low-values, so the `*` that `CSSETATY` writes into a blank required field is not taken as data. Money fields go through `FUNCTION TEST-NUMVAL-C` and `NUMVAL-C`, so input such as `1,000.00` is accepted. Dates arrive as separate year, month and day fields, the SSN as three parts and each phone number as area code, prefix and line number.

### Change detection

`1205-COMPARE-OLD-NEW` (`app/cbl/COACTUPC.cbl:1681-1779`) compares every new field with the value fetched earlier. Text fields are compared after `FUNCTION UPPER-CASE` and `FUNCTION TRIM`, so a change in case or trailing spaces alone counts as no change. If nothing changed, `1200-EDIT-MAP-INPUTS` skips all field edits and the screen shows "No change detected with respect to values fetched."

### Field edits

When something changed, `1200-EDIT-MAP-INPUTS` (`app/cbl/COACTUPC.cbl:1429-1680`) sets state `E` and runs every edit in order. Each edit sets a per-field flag (valid, not ok, or blank) that `CSSETATY` later uses to colour the field, and the first failing edit writes its message into `WS-RETURN-MSG`. Later edits do not overwrite it, because they check `WS-RETURN-MSG-OFF` first. If no edit set `INPUT-ERROR`, the state becomes `N`.

| Field | Paragraph | Rule |
|:--|:--|:--|
| Account status, primary card holder | `1220-EDIT-YESNO` | Required, `Y` or `N`. |
| Open, expiry and reissue dates | `EDIT-DATE-CCYYMMDD` (`app/cpy/CSUTLDPY.cpy`) | Century must be 19 or 20, month 1-12, day valid for the month including February and leap years, then `CSUTLDTC` must return severity 0. |
| Credit limit, cash credit limit, current balance, cycle credit, cycle debit | `1250-EDIT-SIGNED-9V2` | Required, must pass `TEST-NUMVAL-C` (a signed amount, commas allowed). |
| SSN | `1265-EDIT-US-SSN` | Three parts of 3, 2 and 4 digits, each numeric and non-zero (through `1245-EDIT-NUM-REQD`). The first part must not be 000, 666 or 900-999. |
| Date of birth | `EDIT-DATE-CCYYMMDD`, then `EDIT-DATE-OF-BIRTH` | Valid date and earlier than the current date. |
| FICO score | `1245-EDIT-NUM-REQD`, then `1275-EDIT-FICO-SCORE` | Three digits between 300 and 850 (`FICO-RANGE-IS-VALID`). |
| First name, last name | `1225-EDIT-ALPHA-REQD` | Required, letters and spaces only. |
| Middle name | `1235-EDIT-ALPHA-OPT` | Optional, letters and spaces only. |
| Address line 1 | `1215-EDIT-MANDATORY` | Required. Address line 2 is not edited. |
| State | `1225-EDIT-ALPHA-REQD`, then `1270-EDIT-US-STATE-CD` | Two letters in `VALID-US-STATE-CODE`. |
| Zip | `1245-EDIT-NUM-REQD` | First five characters required, numeric and not zero. |
| City (address line 3), country | `1225-EDIT-ALPHA-REQD` | Required, letters only. |
| Phone numbers 1 and 2 | `1260-EDIT-US-PHONE-NUM` | An all-blank number is accepted. Otherwise the area code must be 3 non-zero digits in `VALID-GENERAL-PURP-CODE`, the prefix 3 non-zero digits and the line number 4 non-zero digits. |
| EFT account id | `1245-EDIT-NUM-REQD` | Ten digits, not zero. |
| State and zip together | `1280-EDIT-US-STATE-ZIP-CD` | When both are valid, state plus the first two zip digits must be in `VALID-US-STATE-ZIP-CD2-COMBO`, otherwise "Invalid zip code for state". |

The edit uses the variable name in `WS-EDIT-VARIABLE-NAME` to build messages such as "Phone Number 1: Area code must be A 3 digit number." or "SSN: First 3 chars: should not be 000, 666, or between 900 and 999".

### Confirm and write

On PF5 in state `N`, `9600-WRITE-PROCESSING` (`app/cbl/COACTUPC.cbl:3888-4107`) does the update with optimistic concurrency control:

1. `EXEC CICS READ FILE(ACCTDAT) UPDATE` by account id. A non-normal response sets "Could not lock account record for update" (state `L`).
2. `EXEC CICS READ FILE(CUSTDAT) UPDATE` by customer id. A failure sets "Could not lock customer record for update". `2000-DECIDE-ACTION` only maps the account lock message to state `L`, so a customer lock failure ends in state `C` with the error message shown.
3. `9700-CHECK-CHANGE-IN-REC` compares the locked records with `ACUP-OLD-DETAILS`, the values shown to the user. If another task changed any field since the fetch, it sets "Record changed by some one else. Please review" and the state goes back to `S` without writing.
4. It builds `ACCT-UPDATE-RECORD` and `CUST-UPDATE-RECORD` from the new values and issues `REWRITE FILE(ACCTDAT)`, then `REWRITE FILE(CUSTDAT)`. If either rewrite fails the state becomes `F`. After a failed customer rewrite the program also issues `EXEC CICS SYNCPOINT ROLLBACK`. Every FILE in `app/csd/CARDDEMO.CSD` is defined with `RECOVERY(NONE)`, so as shipped the rollback releases the locks but does not undo an account rewrite that already succeeded. The two records can then disagree until the user retries.

On the success path the program issues no explicit `SYNCPOINT`. The locks are released when the task ends at `EXEC CICS RETURN`.

After a commit, a lock error or a failed rewrite, the next Enter clears the private state and `CDEMO-ACCT-ID` and shows the empty search screen again.

### Returning to the menu

PF3 from either program sets `CDEMO-FROM-PROGRAM` to itself, `CDEMO-PGM-ENTER`, the last map and mapset, and `XCTL`s to the caller, which is `COMEN01C` when no caller was recorded. Both programs also set `CDEMO-USRTYP-USER` before leaving. This overwrites the user type even when an admin signed on, so code that later checks the user type cannot rely on it after a visit to these screens.

## Integration points

- [Sign-on and menus](features--sign-on-and-menus): `COMEN01C` XCTLs to `COACTVWC` and `COACTUPC` from the options in `app/cpy/COMEN02Y.cpy`.
- [Card management](features--card-management): `COACTVWC` and `COACTUPC` declare literals for `COCRDLIC`, `COCRDSLC` and `COCRDUPC` but never transfer to them; the card screens are reached from the menu.
- `CSUTLDTC` (`app/cbl/CSUTLDTC.cbl`) is called from `EDIT-DATE-LE` for the final date check. `app/cbl/COTRN02C.cbl` and `app/cbl/CORPT00C.cbl` call it directly; see [Online transactions](features--online-transactions) and [Transaction reports](features--transaction-reports). The local toolchain tests this module with a shim for `CEEDAYS`; see [Local toolchain](systems--local-toolchain).
- The batch jobs that change the same files, [Transaction posting](features--transaction-posting) and [Interest calculation](features--interest-calculation), update `ACCT-CURR-BAL` and the cycle totals. The CICS files must be closed while they run; see [Operations](operations).

## Entry points for modification

- **Add or change an account field edit:** add a flag group in the `WS-NON-KEY-FLAGS` area, call an edit from `1200-EDIT-MAP-INPUTS`, add the field to `1205-COMPARE-OLD-NEW` and `9700-CHECK-CHANGE-IN-REC`, move it in `9600-WRITE-PROCESSING`, and add a `COPY CSSETATY REPLACING` block in `3300-SETUP-SCREEN-ATTRS`. A new screen field also needs `app/bms/COACTUP.bms` and the symbolic map `app/cpy-bms/COACTUP.CPY`.
- **Change state, zip or area code rules:** edit the 88-level lists in `app/cpy/CSLKPCDY.cpy`. `COACTUPC` is the only program under `app/` that copies it, and the only one that copies `app/cpy/CSUTLDPY.cpy`.
- **Change date rules:** `app/cpy/CSUTLDPY.cpy` and `app/cpy/CSUTLDWY.cpy`. `EDIT-YEAR-CCYY` accepts only centuries 19 and 20 on purpose; the comment there says so.
- **Change a record layout:** `app/cpy/CVACT01Y.cpy` and `app/cpy/CVCUS01Y.cpy` are shared with batch programs; check their "Used by programs" rows in `docs/inventory.md` first.
- These programs contain `EXEC CICS`, so they are not built or run locally and the lint syntax check skips them. Changes can only be tested on a CICS region; see [Deployment](deployment).

## Known quirks

- In `1260-EDIT-US-PHONE-NUM` (`app/cbl/COACTUPC.cbl:2234-2239`), the third test of the "all blank" check compares `WS-EDIT-US-PHONE-NUMA` with spaces where `NUMC` was probably meant. A number with a blank area code and prefix is accepted as blank whatever the line number holds.
- `9700-CHECK-CHANGE-IN-REC` leaves its `PERFORM` range with `GO TO 9600-WRITE-PROCESSING-EXIT`. It works because both ranges end together, but it is easy to break when reordering paragraphs.
- A customer lock failure is reported with a message but leaves the state as committed (`C`), as described in the write steps above.
- With `RECOVERY(NONE)` files, `SYNCPOINT ROLLBACK` after a failed customer rewrite cannot restore the account record.
- After "Record changed by some one else", `COACTUPC` does not refresh `ACUP-OLD-DETAILS` from the locked records (`COCRDUPC` does), so pressing PF12 to re-read is the way to pick up the other user's values.

## Key source files

| File | Purpose |
|:--|:--|
| `app/cbl/COACTVWC.cbl` | Account view program, transaction CAVW. |
| `app/cbl/COACTUPC.cbl` | Account update program, transaction CAUP. |
| `app/bms/COACTVW.bms` | View screen; only `ACCTSID` is unprotected. |
| `app/bms/COACTUP.bms` | Update screen with split date, SSN and phone fields and hidden `FKEY05`/`FKEY12` labels. |
| `app/cpy-bms/COACTVW.CPY`, `app/cpy-bms/COACTUP.CPY` | Generated symbolic maps (`CACTVWAI/O`, `CACTUPAI/O`). |
| `app/cpy/COCOM01Y.cpy` | Shared commarea. |
| `app/cpy/CVCRD01Y.cpy` | AID key flags and the search key work fields. |
| `app/cpy/CVACT01Y.cpy`, `app/cpy/CVACT03Y.cpy`, `app/cpy/CVCUS01Y.cpy` | Account, card xref and customer record layouts. |
| `app/cpy/CSUTLDWY.cpy`, `app/cpy/CSUTLDPY.cpy` | Date edit storage and paragraphs. |
| `app/cpy/CSLKPCDY.cpy` | Area code, state and state-zip lookup lists. |
| `app/cpy/CSSETATY.cpy` | Error highlighting template. |
| `app/cpy/CSSTRPFY.cpy` | AID key to `CCARD-AID` mapping. |
| `app/cpy/CSMSG01Y.cpy`, `app/cpy/CSMSG02Y.cpy` | Common messages and abend work area. |
| `app/csd/CARDDEMO.CSD` | Definitions of CAVW, CAUP, the programs, mapsets and files. |
