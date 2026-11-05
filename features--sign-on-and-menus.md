# Sign-on and menus

Sign-on is the front door of the online application: `COSGN00C` checks a user ID and password against the USRSEC file and sends the user to one of two menus, depending on the user type stored in the record. The menus `COMEN01C` and `COADM01C` read their options from copybook tables and transfer control to the chosen program.

Active contributors: Abhijit Kshirsagar, Arunkumar Selvam, Sanjay Rao

## Purpose

- Authenticate a user against the USRSEC VSAM KSDS (record layout `app/cpy/CSUSR01Y.cpy`).
- Put the user ID and user type into the shared commarea (`app/cpy/COCOM01Y.cpy`) so later programs know who is signed on.
- Route regular users (`U`) to the main menu and administrators (`A`) to the admin menu.
- Present the numbered menus and start the selected function.

## Directory layout

```text
app/
  cbl/
    COSGN00C.cbl     sign-on, transaction CC00
    COMEN01C.cbl     main menu for regular users, transaction CM00
    COADM01C.cbl     admin menu, transaction CA00
  cpy/
    COCOM01Y.cpy     shared commarea (user id, user type, program context)
    COMEN02Y.cpy     main menu option table
    COADM02Y.cpy     admin menu option table
    CSUSR01Y.cpy     USRSEC record layout (SEC-USER-DATA)
  bms/
    COSGN00.bms      sign-on mapset (map COSGN0A)
    COMEN01.bms      main menu mapset (map COMEN1A)
    COADM01.bms      admin menu mapset (map COADM1A)
  cpy-bms/           generated symbolic maps for the mapsets above
diagrams/
  Signon-Screen.png, Main-Menu.png, Admin-Menu.png
  Application-Flow-User.png, Application-Flow-Admin.png
```

## Key abstractions

| Name | File | Description |
|:--|:--|:--|
| `COSGN00C` | `app/cbl/COSGN00C.cbl` | Sign-on program for transaction `CC00`. Reads USRSEC by user ID and compares passwords. |
| `COMEN01C` | `app/cbl/COMEN01C.cbl` | Main menu for transaction `CM00`. Lists the options in `CARDDEMO-MAIN-MENU-OPTIONS` and checks access by user type. |
| `COADM01C` | `app/cbl/COADM01C.cbl` | Admin menu for transaction `CA00`. Lists the options in `CARDDEMO-ADMIN-MENU-OPTIONS`. |
| `CARDDEMO-MAIN-MENU-OPTIONS` | `app/cpy/COMEN02Y.cpy` | Table of 11 entries: number, 35-character name, program name, and a user type flag. |
| `CARDDEMO-ADMIN-MENU-OPTIONS` | `app/cpy/COADM02Y.cpy` | Table of 6 entries: number, name, program name. No user type flag. |
| `SEC-USER-DATA` | `app/cpy/CSUSR01Y.cpy` | 80-byte USRSEC record: user ID (8), first name (20), last name (20), password (8), user type (1), filler (23). |
| `CARDDEMO-COMMAREA` | `app/cpy/COCOM01Y.cpy` | Commarea passed on every `XCTL` and `RETURN`. `CDEMO-USER-TYPE` has the 88-levels `CDEMO-USRTYP-ADMIN` (`A`) and `CDEMO-USRTYP-USER` (`U`). |

## How it works

### Sign-on

```mermaid
sequenceDiagram
    participant T as Terminal
    participant S as COSGN00C (CC00)
    participant U as USRSEC file
    participant M as COMEN01C or COADM01C
    T->>S: start CC00 (EIBCALEN = 0)
    S-->>T: send map COSGN0A, RETURN TRANSID(CC00)
    T->>S: ENTER with user ID and password
    S->>S: reject blank fields, upper-case both values
    S->>U: READ DATASET(USRSEC) RIDFLD(user ID)
    U-->>S: SEC-USER-DATA or RESP 13
    alt password matches
        S->>M: XCTL with commarea (user ID, user type, context 0)
    else wrong password or unknown user
        S-->>T: resend map with an error message
    end
```

`MAIN-PARA` in `app/cbl/COSGN00C.cbl` follows the pseudo-conversational pattern described in [Online CICS layer](systems--online-cics). When `EIBCALEN` is 0 it sends the blank sign-on map. On later inputs it evaluates `EIBAID`:

- ENTER runs `PROCESS-ENTER-KEY`. A blank user ID or password gives "Please enter User ID ..." or "Please enter Password ...". Otherwise both values go through `FUNCTION UPPER-CASE` and `READ-USER-SEC-FILE` reads USRSEC with the user ID as key.
- PF3 sends the "thank you" message from `CSMSG01Y` as plain text and ends the conversation with a bare `EXEC CICS RETURN`.
- Any other key shows the invalid key message.

`READ-USER-SEC-FILE` handles three outcomes. With RESP 0 and a matching `SEC-USR-PWD`, it fills `CDEMO-FROM-TRANID`, `CDEMO-FROM-PROGRAM`, `CDEMO-USER-ID` and `CDEMO-USER-TYPE`, sets `CDEMO-PGM-CONTEXT` to 0 and transfers control with `XCTL` to `COADM01C` when the type is `A`, otherwise to `COMEN01C`. A mismatched password gives "Wrong Password. Try again ...". RESP 13 (NOTFND) gives "User not found. Try again ...", and any other response gives "Unable to verify the User ...".

The password comparison is a plain equality test on the 8-byte field. See [Security](security) and [User security](records--user-security) for what that means for the demo data.

### Menus

Both menus share the same structure:

1. With `EIBCALEN` = 0 they transfer control back to `COSGN00C`, so a menu cannot be started without signing on.
2. On first entry (`CDEMO-PGM-REENTER` not set) they set the reenter flag and send the menu. `BUILD-MENU-OPTIONS` formats each table row as `NN. Name` into the map fields `OPTN001O` to `OPTN012O` (main menu) or `OPTN001O` to `OPTN010O` (admin menu).
3. On ENTER, `PROCESS-ENTER-KEY` right-trims the option field, pads it with zeros to two digits and rejects anything that is not numeric, zero, or larger than the option count, with "Please enter a valid option number...".
4. PF3 returns to the sign-on program.

The main menu then applies three rules:

- If the user is type `U` and the option's flag in `COMEN02Y` is `A`, it shows "No access - Admin Only option... ". All 11 entries currently carry `U`, so this check never fires with the shipped table. The Transaction Add label once read "Transaction Add (Admin Only)"; that line is now commented out in `app/cpy/COMEN02Y.cpy`.
- For `COPAUS0C` (option 11, pending authorizations) it first runs `EXEC CICS INQUIRE PROGRAM ... NOHANDLE`. If the program is not defined, it shows "This option ... is not installed..." in red instead of transferring control.
- Program names that start with `DUMMY` show "This option ... is coming soon ...". No current entry uses this.

The admin menu registers `EXEC CICS HANDLE CONDITION PGMIDERR(PGMIDERR-ERR-PARA)` at the start of `MAIN-PARA`. If the `XCTL` target does not exist, which is the case for options 5 and 6 when the Db2 transaction type module is not installed, control goes to `PGMIDERR-ERR-PARA`, which shows "This option is not installed ..." and returns with `TRANSID(CA00)`.

The admin menu has no entry for `COMEN01C`, so an administrator who signs on cannot reach the account, card, transaction, report or bill payment screens from the menus. Neither the main menu nor the user administration programs check `CDEMO-USER-TYPE` after sign-on, apart from the per-option flag described above.

### Screens

Screenshots of the three maps are in the repository at `diagrams/Signon-Screen.png`, `diagrams/Main-Menu.png` and `diagrams/Admin-Menu.png`. The user and admin navigation flows are drawn in `diagrams/Application-Flow-User.png` and `diagrams/Application-Flow-Admin.png`.

## Integration points

- **USRSEC file.** Defined as a CICS FILE in `app/csd/CARDDEMO.CSD` and loaded by `app/jcl/DUSRSECJ.jcl`. The same file is maintained online by [User administration](features--user-administration).
- **Commarea.** The user ID and type set here travel in `CARDDEMO-COMMAREA` to every function program. Function programs return to `COMEN01C` or `COADM01C` through `CDEMO-FROM-PROGRAM` or a hard-coded program name.
- **Function programs.** The main menu reaches [Account management](features--account-management), [Card management](features--card-management), [Online transactions](features--online-transactions), [Transaction reports](features--transaction-reports) and [Bill payment](features--bill-payment). The admin menu reaches [User administration](features--user-administration).
- **Optional modules.** Main menu option 11 and admin options 5 and 6 point to programs in the [optional modules](optional-modules).

## Entry points for modification

- **Add a main menu option.** Append a group of four `FILLER` fields (number, name, program, user type) to `CDEMO-MENU-OPTIONS-DATA` in `app/cpy/COMEN02Y.cpy` and raise `CDEMO-MENU-OPT-COUNT`. The table is redefined as `OCCURS 12 TIMES` and `BUILD-MENU-OPTIONS` fills at most 12 map fields, so a 13th option also needs a larger `OCCURS`, a new map field in `app/bms/COMEN01.bms` and a new `WHEN` branch in `app/cbl/COMEN01C.cbl`.
- **Add an admin option.** Same change in `app/cpy/COADM02Y.cpy` (`CDEMO-ADMIN-OPT-COUNT`, `OCCURS 9 TIMES`); the admin map has 10 option fields.
- **Restrict an option to administrators.** Set the fourth field of the entry in `COMEN02Y` to `A`. This only takes effect in `COMEN01C`; the target program does not check the user type itself.
- **New programs and transactions** also need `DEFINE PROGRAM` and `DEFINE TRANSACTION` entries in `app/csd/CARDDEMO.CSD`. After adding a program, copybook or mapset, regenerate `docs/inventory.md` with `python3 scripts/gen_inventory.py`.

These programs contain `EXEC CICS`, so they are excluded from the local build in `tools/batch-programs.toml` and only checked by the linter (see [Local toolchain](systems--local-toolchain)).

## Key source files

| File | Purpose |
|:--|:--|
| `app/cbl/COSGN00C.cbl` | Sign-on: validate input, read USRSEC, route by user type. |
| `app/cbl/COMEN01C.cbl` | Main menu: option list, access flag, installed-program check, `XCTL`. |
| `app/cbl/COADM01C.cbl` | Admin menu: option list, `PGMIDERR` handling, `XCTL`. |
| `app/cpy/COMEN02Y.cpy` | Main menu option table. Its header comment says "Admin Menu Options", a copy of the admin copybook's title. |
| `app/cpy/COADM02Y.cpy` | Admin menu option table, with the Db2 options marked as added for the Db2 release. |
| `app/cpy/CSUSR01Y.cpy` | USRSEC record layout. |
| `app/cpy/COCOM01Y.cpy` | Shared commarea. |
| `app/bms/COSGN00.bms`, `app/bms/COMEN01.bms`, `app/bms/COADM01.bms` | Mapsets for the three screens. |
| `app/csd/CARDDEMO.CSD` | Transactions `CC00`, `CM00`, `CA00` and the USRSEC file definition. |
