# Card management

Three CICS programs handle credit cards: `app/cbl/COCRDLIC.cbl` (transaction CCLI) lists cards seven to a page, `app/cbl/COCRDSLC.cbl` (CCDL) shows one card, and `app/cbl/COCRDUPC.cbl` (CCUP) changes the embossed name, status and expiry date of one card. All three work on the card master, CICS FILE `CARDDAT`.

Active contributors: Abhijit Kshirsagar, Sanjay Rao, Arunkumar Selvam

## Purpose

- **Card list** (menu option 3, "Credit Card List"): browse the card file with optional account and card number filters, page with PF7 and PF8, and pick one row to view (`S`) or update (`U`).
- **Card view** (menu option 4, "Credit Card View"): show a card's embossed name, active status and expiry month and year for an account and card number pair.
- **Card update** (menu option 5, "Credit Card Update"): edit those fields, confirm with PF5, and rewrite the record under a lock.

All three options are in the user menu table `app/cpy/COMEN02Y.cpy` with user type `U`. [Sign-on and menus](features--sign-on-and-menus) explains how users reach them, and [Online CICS layer](systems--online-cics) covers the pseudo-conversational pattern. The account side of the same data is on [Account management](features--account-management).

## Directory layout

```text
app/
  cbl/
    COCRDLIC.cbl      card list (CCLI)
    COCRDSLC.cbl      card detail view (CCDL)
    COCRDUPC.cbl      card update (CCUP)
  bms/
    COCRDLI.bms       mapset COCRDLI, map CCRDLIA (7 selectable rows)
    COCRDSL.bms       mapset COCRDSL, map CCRDSLA
    COCRDUP.bms       mapset COCRDUP, map CCRDUPA
  cpy-bms/
    COCRDLI.CPY, COCRDSL.CPY, COCRDUP.CPY   symbolic maps
  cpy/
    COCOM01Y.cpy      shared commarea
    CVCRD01Y.cpy      AID key flags, CC-ACCT-ID, CC-CARD-NUM, next program/map
    CVACT02Y.cpy      CARD-RECORD
    CSSTRPFY.cpy      YYYY-STORE-PFKEY
    CSMSG01Y.cpy, CSMSG02Y.cpy   messages and abend work area
  csd/
    CARDDEMO.CSD      CCLI, CCDL, CCUP, the programs, mapsets and files
```

## Key abstractions

| Name | File path | Description |
|:--|:--|:--|
| `CC-WORK-AREA` | `app/cpy/CVCRD01Y.cpy` | Shared by all three programs: `CCARD-AID` (ENTER, PFK01-PFK12...), `CCARD-NEXT-PROG/MAPSET/MAP`, `CCARD-ERROR-MSG`, and the search keys `CC-ACCT-ID` (X(11) with a 9(11) redefine) and `CC-CARD-NUM` (X(16) with a 9(16) redefine). |
| `CARDDEMO-COMMAREA` | `app/cpy/COCOM01Y.cpy` | Passes `CDEMO-ACCT-ID` and `CDEMO-CARD-NUM` from the list to the view and update programs, plus the from-program, from-tranid and last-mapset fields used to route back. |
| `CARD-RECORD` | `app/cpy/CVACT02Y.cpy` | 150-byte record: card number, account id, CVV, embossed name, expiry date `YYYY-MM-DD`, active status. See [Card and cross-reference](records--card-and-xref). |
| List paging state | `app/cbl/COCRDLIC.cbl:229-260` | `WS-CA-FIRST-CARDKEY`, `WS-CA-LAST-CARDKEY`, `WS-CA-SCREEN-NUM` (page number), `WS-CA-NEXT-PAGE-IND`, and the 7-row `WS-SCREEN-ROWS` array (account, card number, status). |
| `CCUP-CHANGE-ACTION` | `app/cbl/COCRDUPC.cbl:276-290` | Update state, same codes as the account update: not fetched, `S`, `E`, `N`, `C`, `L`, `F`. |
| `CCUP-OLD-DETAILS`, `CCUP-NEW-DETAILS` | `app/cbl/COCRDUPC.cbl:291-313` | Card values as fetched (name upper-cased) and as typed, kept in the private commarea between screens. |

## Files used

| CICS FILE | Data set (CSD `DSNAME`) | Used by |
|:--|:--|:--|
| `CARDDAT` | `AWS.M2.CARDDEMO.CARDDATA.VSAM.KSDS`, keyed by 16-digit card number | `COCRDLIC` (`STARTBR`, `READNEXT`, `READPREV`, `ENDBR`), `COCRDSLC` (`READ`), `COCRDUPC` (`READ`, `READ UPDATE`, `REWRITE`) |
| `CARDAIX` | `AWS.M2.CARDDEMO.CARDDATA.VSAM.AIX.PATH`, card file by account id | Declared in all three programs. Only `COCRDSLC` has a paragraph that reads it (`9150-GETCARD-BYACCT`), and nothing performs that paragraph. |
| `CCXREF`, `CXACAIX` | card cross-reference | Not used by the card programs. The account programs read `CXACAIX`. |

Because every read is by card number on `CARDDAT`, the account number typed with a card is a list filter in `COCRDLIC`, but in `COCRDSLC` and `COCRDUPC` it is only checked for format and is not compared with the card's `CARD-ACCT-ID`.

## How it works

```mermaid
graph TD
    MENU["COMEN01C (CM00)"] -->|option 3| LIST["COCRDLIC (CCLI)"]
    MENU -->|option 4| VIEW["COCRDSLC (CCDL)"]
    MENU -->|option 5| UPD["COCRDUPC (CCUP)"]
    LIST -->|"row marked S"| VIEW
    LIST -->|"row marked U"| UPD
    VIEW -->|PF3| LIST
    UPD -->|"PF3, or commit/failure when called from list"| LIST
    LIST -->|PF3| MENU
    VIEW -->|"PF3 when started from menu"| MENU
    UPD -->|"PF3 when started from menu"| MENU
    LIST -->|"STARTBR / READNEXT / READPREV"| CARD[(CARDDAT)]
    VIEW -->|READ| CARD
    UPD -->|"READ UPDATE / REWRITE"| CARD
```

All transfers are `EXEC CICS XCTL` with `CARDDEMO-COMMAREA`, and each screen ends with `EXEC CICS RETURN TRANSID(<own tranid>)` and a 2000-byte commarea made of the shared part plus the program's private part.

### Card list (COCRDLIC)

`0000-MAIN` (`app/cbl/COCRDLIC.cbl:298-620`):

1. With `EIBCALEN = 0`, or when entered from another program, it resets the paging state to the first page.
2. It receives and edits the screen only when the previous screen was its own (`CDEMO-FROM-PROGRAM = 'COCRDLIC'`). `2210-EDIT-ACCOUNT` and `2220-EDIT-CARD` accept a blank or zero filter, and reject a non-numeric one with "ACCOUNT FILTER,IF SUPPLIED MUST BE A 11 DIGIT NUMBER" or "CARD ID FILTER,IF SUPPLIED MUST BE A 16 DIGIT NUMBER".
3. `2250-EDIT-ARRAY` checks the seven selection fields `CRDSEL1`-`CRDSEL7`. Only `S` (view) and `U` (update) are valid, and only one row may be marked. Bad rows are flagged in `WS-ROW-CRDSELECT-ERROR`.
4. Valid keys are Enter, PF3, PF7 and PF8; anything else is treated as Enter.
5. The `EVALUATE` then picks one action:
   - PF3: `XCTL` to `COMEN01C`.
   - PF8 with `CA-NEXT-PAGE-EXISTS`: read forward from the last card on the screen and add 1 to the page number.
   - PF7 on a later page: read backward from the first card on the screen.
   - PF7 on page 1: re-read page 1.
   - Enter with `S`: put the row's account and card number into `CDEMO-ACCT-ID`/`CDEMO-CARD-NUM` and `XCTL` to `COCRDSLC`.
   - Enter with `U`: the same, but `XCTL` to `COCRDUPC`.
   - Otherwise: show the page that starts at the first card key.

`9000-READ-FORWARD` (`app/cbl/COCRDLIC.cbl:1123-1261`) issues `STARTBR ... GTEQ` on `CARDDAT` and `READNEXT` until seven records pass `9500-FILTER-RECORDS`. The filter drops records whose `CARD-ACCT-ID` or `CARD-NUM` differ from a supplied filter. After the seventh row it reads one more record to decide whether a next page exists. At end of file it sets "NO MORE RECORDS TO SHOW". `9100-READ-BACKWARDS` does the same with `READPREV` from the first key of the current page.

A filtered browse still reads the whole key range, because the account filter is applied after each `READNEXT` instead of browsing `CARDAIX` by account.

#### Admin and user filtering

The program header in `app/cbl/COCRDLIC.cbl:4-7` and the inventory description say the list shows all cards to an admin with no context, and only the cards of the commarea account to a regular user. The code does not do this. No paragraph tests `CDEMO-USRTYP-ADMIN` or `CDEMO-USRTYP-USER`; the program only sets `CDEMO-USRTYP-USER` before each transfer. Filtering comes only from the account and card filters typed on the screen (`CC-ACCT-ID`, `CC-CARD-NUM`), and `CDEMO-ACCT-ID` from the commarea is not used as a filter. On first entry every user sees the first seven cards in the file.

### Card view (COCRDSLC)

`0000-MAIN` (`app/cbl/COCRDSLC.cbl:248-408`) accepts Enter and PF3.

- Coming from the list (`CDEMO-PGM-ENTER` and `CDEMO-FROM-PROGRAM = 'COCRDLIC'`), it copies `CDEMO-ACCT-ID` and `CDEMO-CARD-NUM` into the search keys, reads the card and shows it at once.
- Coming from the menu, it shows an empty screen with the account and card number fields unprotected.
- On reentry it edits both keys. Both are required here: a blank account gives "Account number not provided", a blank card number gives the card prompt, and both blank gives "No input received". Then `9100-GETCARD-BYACCTCARD` reads `CARDDAT` by card number. `NOTFND` shows "Did not find cards for this search condition".
- `1200-SETUP-SCREEN-VARS` shows the embossed name, expiry month and year, and status. The CVV and the expiry day are not shown.
- PF3 returns to `CDEMO-FROM-PROGRAM` (the list, when it called) or to `COMEN01C`.

### Card update (COCRDUPC)

The update program follows the same state machine as `COACTUPC`, described in detail on [Account management](features--account-management). Only the differences are listed here.

```mermaid
stateDiagram-v2
    [*] --> NotFetched: from menu
    [*] --> ShowDetails: from list, card read at once
    NotFetched --> ShowDetails: valid account and card, card found
    ShowDetails --> ChangesNotOk: Enter, an edit failed
    ShowDetails --> NotConfirmed: Enter, edits passed
    ChangesNotOk --> NotConfirmed: Enter, edits passed
    NotConfirmed --> Done: PF5, REWRITE normal
    NotConfirmed --> LockError: PF5, READ UPDATE failed
    NotConfirmed --> Failed: PF5, REWRITE failed
    NotConfirmed --> ShowDetails: PF5, record changed by someone else
    Done --> NotFetched: next Enter, started from menu
    Done --> [*]: next key, started from list (XCTL back)
```

- **Entry:** from the list it reads the card and goes straight to state `S`. From the menu it prompts "Please enter Account and Card Number".
- **Screen attributes:** `3300-SETUP-SCREEN-ATTRS` (`app/cbl/COCRDUPC.cbl:1168-1319`) unprotects the account and card number only while details are not fetched, and the name, status, expiry month and year only in states `S` and `E`. The expiry day field `EXPDAY` is dark and protected in `app/bms/COCRDUP.bms`, so the day is carried through unchanged.
- **Change detection:** the new card data is compared with the old one after `FUNCTION UPPER-CASE` (`app/cbl/COCRDUPC.cbl:680-683`).
- **Edits:**

  | Field | Paragraph | Rule |
  |:--|:--|:--|
  | Embossed name | `1230-EDIT-NAME` | Required; after converting all letters to spaces nothing may remain, so only letters and spaces are allowed. |
  | Active status | `1240-EDIT-CARDSTATUS` | Required, `Y` or `N`. |
  | Expiry month | `1250-EDIT-EXPIRY-MON` | Required, 1 to 12 (`VALID-MONTH`). |
  | Expiry year | `1260-EDIT-EXPIRY-YEAR` | Required, 1950 to 2099 (`VALID-YEAR`). |

- **Write:** `9200-WRITE-PROCESSING` (`app/cbl/COCRDUPC.cbl:1420-1496`) issues `READ FILE(CARDDAT) UPDATE`, then `9300-CHECK-CHANGE-IN-REC` compares CVV, upper-cased name, expiry date and status with `CCUP-OLD-DETAILS`. If another task changed the card, it copies the current values into `CCUP-OLD-DETAILS`, shows "Record changed by some one else. Please review" and returns to state `S`. Otherwise it builds `CARD-UPDATE-RECORD` and issues `REWRITE`.
- **Leaving:** PF3 issues `EXEC CICS SYNCPOINT` and `XCTL`s to the caller. When the program was started from the list (`CDEMO-LAST-MAPSET = 'COCRDLI'`), the first key after a commit or failure also returns to the list, and the account and card number in the commarea are cleared.

## Integration points

- [Sign-on and menus](features--sign-on-and-menus): `COMEN01C` XCTLs to all three programs, and they return to it.
- [Account management](features--account-management): shares the state-machine design, the `CSSTRPFY` key handling and `CVCRD01Y`.
- [Transaction posting](features--transaction-posting): POSTTRAN validates daily transactions against the card cross-reference and account files, not `CARDDAT`, so a card status change made here does not affect posting.
- [Security](security): card numbers appear in full on the list and detail screens. The `sensitive-display` lint rule covers `DISPLAY` statements, not BMS output.

## Entry points for modification

- **Change the page size:** `WS-MAX-SCREEN-LINES` (7) in `app/cbl/COCRDLIC.cbl:177`, the `OCCURS 7` row array, the `CRDSEL1`-`CRDSEL7` rows in `app/bms/COCRDLI.bms` and the `PERFORM VARYING I ... UNTIL I > 7` loop in `2250-EDIT-ARRAY` must change together.
- **Implement admin and user filtering:** test `CDEMO-USRTYP-USER` in `COCRDLIC` and force `CC-ACCT-ID` from `CDEMO-ACCT-ID` before `9000-READ-FORWARD`, or browse `CARDAIX` by account. The programs reset the user type to `U` on every transfer, so that must be fixed first.
- **Add an editable card field:** add it to `CCUP-OLD-DETAILS`/`CCUP-NEW-DETAILS`, `1100-RECEIVE-MAP`, an edit paragraph called from `1200-EDIT-MAP-INPUTS`, `9300-CHECK-CHANGE-IN-REC`, `9200-WRITE-PROCESSING`, `3300-SETUP-SCREEN-ATTRS`, and the map `app/bms/COCRDUP.bms` with its symbolic map `app/cpy-bms/COCRDUP.CPY`.
- These are CICS programs, so they are excluded from the local build in `tools/batch-programs.toml` and cannot be run or tested locally. See [Local toolchain](systems--local-toolchain).

## Known quirks

- `CCUP-NEW-CVV-CD` is never filled from the screen or from the fetched record, so `9200-WRITE-PROCESSING` moves its initial spaces through `CARD-CVV-CD-N` into `CARD-UPDATE-CVV-CD`. The rewrite therefore probably does not keep the card's CVV. This was found by reading the code; it has not been run.
- `CARD-UPDATE-ACCT-ID` comes from the account number on the screen (`CC-ACCT-ID-N`), and the card is read by card number only. Updating a card with an account number that is not its own would move the card to that account.
- `9300-CHECK-CHANGE-IN-REC` ends with `END-IF EXIT` and leaves its range with `GO TO 9200-WRITE-PROCESSING-EXIT`.
- `COCRDLIC` has four `PERFORM 1000-SEND-MAP THRU 1000-SEND-MAP` statements (`app/cbl/COCRDLIC.cbl:436`, `:452`, `:480`, `:580`) that name the paragraph itself as the end of the range, not `1000-SEND-MAP-EXIT`.

## Key source files

| File | Purpose |
|:--|:--|
| `app/cbl/COCRDLIC.cbl` | Card list with filters, paging and row selection (CCLI). |
| `app/cbl/COCRDSLC.cbl` | Card detail view (CCDL). |
| `app/cbl/COCRDUPC.cbl` | Card update with confirm step and change check (CCUP). |
| `app/bms/COCRDLI.bms` | List screen: filters, page number, 7 rows of select, account, card number, status. |
| `app/bms/COCRDSL.bms` | Detail screen: account and card number inputs, name, status, expiry. |
| `app/bms/COCRDUP.bms` | Update screen, including the hidden `EXPDAY` field. |
| `app/cpy-bms/COCRDLI.CPY`, `app/cpy-bms/COCRDSL.CPY`, `app/cpy-bms/COCRDUP.CPY` | Generated symbolic maps. |
| `app/cpy/CVCRD01Y.cpy` | Work area with AID flags and the search keys. |
| `app/cpy/CVACT02Y.cpy` | Card record layout. |
| `app/cpy/COCOM01Y.cpy` | Shared commarea. |
| `app/cpy/CSSTRPFY.cpy` | AID key mapping. |
| `app/csd/CARDDEMO.CSD` | CCLI, CCDL and CCUP transactions, programs, mapsets and the `CARDDAT`/`CARDAIX` files. |
