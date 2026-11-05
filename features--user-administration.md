# User administration

Four CICS programs let an administrator maintain the sign-on users stored in the USRSEC VSAM KSDS: `COUSR00C` lists them, `COUSR01C` adds one, `COUSR02C` updates one and `COUSR03C` deletes one. The batch job `app/jcl/DUSRSECJ.jcl` creates the file and loads the initial ten demo users.

Active contributors: Abhijit Kshirsagar, Arunkumar Selvam, Sanjay Rao

## Purpose

| Transaction | Program | Admin menu option | What it does |
|:--|:--|:--|:--|
| `CU00` | `app/cbl/COUSR00C.cbl` | 1, User List (Security) | Pages through USRSEC, 10 users per page. `U` or `D` on a row opens update or delete. |
| `CU01` | `app/cbl/COUSR01C.cbl` | 2, User Add (Security) | Writes a new user record. |
| `CU02` | `app/cbl/COUSR02C.cbl` | 3, User Update (Security) | Reads a user, lets the administrator change names, password and type, and rewrites the record. |
| `CU03` | `app/cbl/COUSR03C.cbl` | 4, User Delete (Security) | Reads a user, shows it, and deletes it on PF5. |

The options come from `app/cpy/COADM02Y.cpy` and are only offered on the admin menu, which sign-on shows to users of type `A` ([Sign-on and menus](features--sign-on-and-menus)).

## Directory layout

```text
app/
  cbl/
    COUSR00C.cbl   user list (CU00)
    COUSR01C.cbl   user add (CU01)
    COUSR02C.cbl   user update (CU02)
    COUSR03C.cbl   user delete (CU03)
  cpy/CSUSR01Y.cpy SEC-USER-DATA, the USRSEC record
  bms/
    COUSR00.bms, COUSR01.bms, COUSR02.bms, COUSR03.bms
  jcl/DUSRSECJ.jcl define USRSEC and load the seed users
  csd/CARDDEMO.CSD FILE(USRSEC), TRANSACTION(CU00) to (CU03)
```

## Key abstractions

| Name | File | Description |
|:--|:--|:--|
| `SEC-USER-DATA` | `app/cpy/CSUSR01Y.cpy` | 80-byte record: `SEC-USR-ID` X(8) (the key), `SEC-USR-FNAME` X(20), `SEC-USR-LNAME` X(20), `SEC-USR-PWD` X(8), `SEC-USR-TYPE` X(1), filler X(23). See [User security](records--user-security). |
| `CDEMO-CU00-INFO` | `app/cbl/COUSR00C.cbl` | Commarea extension with the first and last user ID on the page, page number, next-page flag, selection flag and selected user ID. `COUSR02C` and `COUSR03C` declare the same layout as `CDEMO-CU02-INFO` and `CDEMO-CU03-INFO` and read the selected ID from it. |
| `PROCESS-PAGE-FORWARD`, `PROCESS-PAGE-BACKWARD` | `app/cbl/COUSR00C.cbl` | `STARTBR`, `READNEXT` or `READPREV`, `ENDBR` over USRSEC by `SEC-USR-ID`. |
| `WRITE-USER-SEC-FILE` | `app/cbl/COUSR01C.cbl` | `EXEC CICS WRITE` keyed by `SEC-USR-ID`. |
| `UPDATE-USER-INFO` | `app/cbl/COUSR02C.cbl` | Validates the fields, re-reads the record for update, compares field by field and rewrites only if something changed. |
| `DELETE-USER-INFO` | `app/cbl/COUSR03C.cbl` | Reads the record for update and deletes it. |

## How it works

```mermaid
graph TD
    ADM["COADM01C (CA00)"] -->|"option 1"| LST["COUSR00C (CU00)"]
    ADM -->|"option 2"| ADD["COUSR01C (CU01)"]
    ADM -->|"option 3"| UPD["COUSR02C (CU02)"]
    ADM -->|"option 4"| DEL["COUSR03C (CU03)"]
    LST -->|"U on a row"| UPD
    LST -->|"D on a row"| DEL
    LST -->|"browse"| F[("USRSEC KSDS")]
    ADD -->|"WRITE"| F
    UPD -->|"READ UPDATE, REWRITE"| F
    DEL -->|"READ UPDATE, DELETE"| F
    J["DUSRSECJ.jcl"] -->|"IDCAMS DEFINE, REPRO"| F
```

All four programs follow the pseudo-conversational pattern in [Online CICS layer](systems--online-cics). With `EIBCALEN` = 0 they transfer control to `COSGN00C`. PF3 returns to the admin menu `COADM01C` (or, in `COUSR02C` and `COUSR03C`, to `CDEMO-FROM-PROGRAM` when it is set).

### List (CU00)

The list works like the transaction list on [Online transactions](features--online-transactions). It browses USRSEC from the user ID typed in the search field, or from the start of the file when that field is blank, and fills ten rows with user ID, first name, last name and user type. PF7 and PF8 page backward and forward. On ENTER the first row with a non-blank selection field decides the action: `U` or `u` transfers control to `COUSR02C`, `D` or `d` to `COUSR03C`, with the user ID in `CDEMO-CU00-USR-SELECTED`. Any other value gives "Invalid selection. Valid values are U and D".

### Add (CU01)

`PROCESS-ENTER-KEY` in `app/cbl/COUSR01C.cbl` requires first name, last name, user ID, password and user type, in that order, with messages such as "User ID can NOT be empty...". It then moves the screen fields into `SEC-USER-DATA` and writes the record. DUPKEY or DUPREC gives "User ID already exist..."; success gives "User ... has been added ..." and clears the screen. PF4 clears the screen.

The program does not check the content of the fields. Any one-character value is accepted as user type, although sign-on only distinguishes `A` (admin menu) from everything else (main menu). Fields are stored as typed, while `COSGN00C` upper-cases the entered user ID and password before it reads the file and compares. A user stored with lower-case letters may therefore be unable to sign on, unless the terminal already folds input to upper case.

### Update (CU02)

1. ENTER (or arrival from the list with a selected ID) reads the user with `READ ... UPDATE` and fills first name, last name, password and type. The message is "Press PF5 key to save your updates ...". NOTFND gives "User ID NOT found...".
2. PF5 runs `UPDATE-USER-INFO`: it checks that all five fields are filled in, reads the record again, copies each screen field that differs from the stored value and sets `USR-MODIFIED-YES`. If anything changed, `UPDATE-USER-SEC-FILE` issues `EXEC CICS REWRITE`; otherwise the message is "Please modify to update ..." in red.
3. PF3 also runs `UPDATE-USER-INFO` before it leaves, so leaving with PF3 saves pending changes. PF12 returns to the admin menu without saving, and PF4 clears the screen.

The user ID itself cannot be changed: it is the key, and the program always rewrites the record it read with that key.

### Delete (CU03)

ENTER (or arrival from the list) reads the user and shows first name, last name and type, without the password, with "Press PF5 key to delete this user ...". PF5 runs `DELETE-USER-INFO`, which reads the record again with `UPDATE` and issues `EXEC CICS DELETE DATASET(USRSEC)` without a key, deleting the record held by that read. The success message is "User ... has been deleted ...". For unexpected responses the message reads "Unable to Update User...", reused from the update program. There is no second confirmation and no check that prevents deleting the signed-on administrator.

### Initial load (DUSRSECJ)

`app/jcl/DUSRSECJ.jcl` runs four steps:

1. `PREDEL` (IEFBR14) deletes the old sequential copy `AWS.M2.CARDDEMO.USRSEC.PS`.
2. `STEP01` (IEBGENER) writes ten 80-byte in-stream records to that data set: `ADMIN001` to `ADMIN005` with type `A` and `USER0001` to `USER0005` with type `U`.
3. `STEP02` (IDCAMS) deletes and defines the KSDS `AWS.M2.CARDDEMO.USRSEC.VSAM.KSDS` with `KEYS(8,0)` and `RECORDSIZE(80,80)`.
4. `STEP03` (IDCAMS) copies the sequential data set into the KSDS with `REPRO`.

All ten seed users have the password `PASSWORD`. The repository README documents `ADMIN001` and `USER0001` with that password as public demo credentials. USRSEC has no ASCII sample file in `app/data/ASCII/` and no local batch job, so the local toolchain does not load it.

## Security notes

- Passwords are stored in clear text in `SEC-USR-PWD` and compared with a plain equality test at sign-on. There is no hashing, expiry, lockout or audit trail.
- The password fields in `app/bms/COUSR01.bms` and `app/bms/COUSR02.bms` have the `DRK` attribute, so they are not shown on the screen. `COUSR02C` still moves the stored password into its map field when it reads a user, so the value is sent to the terminal.
- None of the four programs checks `CDEMO-USER-TYPE`. Access control depends on sign-on sending only type `A` users to the admin menu.

See [Security](security) for the repository's security policy and how to treat this demo data.

## Integration points

- **USRSEC** is read by [sign-on](features--sign-on-and-menus) on every log-in. Changes made here take effect at the next sign-on.
- **CICS resources** are `FILE(USRSEC)`, transactions `CU00` to `CU03`, the four programs and their mapsets in `app/csd/CARDDEMO.CSD`.
- The user record layout is shared through `app/cpy/CSUSR01Y.cpy` with `COSGN00C`, `COMEN01C` and `COADM01C`. Check its "Used by programs" row in `docs/inventory.md` before changing it.

## Entry points for modification

- **Validate the user type.** Add a check for `A` or `U` in `PROCESS-ENTER-KEY` of `app/cbl/COUSR01C.cbl` and `UPDATE-USER-INFO` of `app/cbl/COUSR02C.cbl`.
- **Store passwords differently.** `SEC-USR-PWD` is 8 bytes in `app/cpy/CSUSR01Y.cpy`, with 23 bytes of filler after the type. A hashed password needs a layout change, matching changes in `COSGN00C`, `COUSR01C` and `COUSR02C`, and a reload of USRSEC through `app/jcl/DUSRSECJ.jcl`.
- **Change the seed users.** Edit the in-stream records in `STEP01` of `app/jcl/DUSRSECJ.jcl`. Each record is the `SEC-USER-DATA` layout written out in fixed columns.

The `CO*` programs contain `EXEC CICS` and are not built or tested locally; see [Local toolchain](systems--local-toolchain).

## Key source files

| File | Purpose |
|:--|:--|
| `app/cbl/COUSR00C.cbl` | User list with paging and row selection. |
| `app/cbl/COUSR01C.cbl` | Add user. |
| `app/cbl/COUSR02C.cbl` | Update user. |
| `app/cbl/COUSR03C.cbl` | Delete user. |
| `app/cpy/CSUSR01Y.cpy` | USRSEC record layout. |
| `app/bms/COUSR00.bms`, `app/bms/COUSR01.bms`, `app/bms/COUSR02.bms`, `app/bms/COUSR03.bms` | Screen definitions. |
| `app/jcl/DUSRSECJ.jcl` | Defines USRSEC and loads the ten seed users. |
| `app/csd/CARDDEMO.CSD` | File and transaction definitions. |
