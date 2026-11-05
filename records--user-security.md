# User security

Active contributors: Abhijit Kshirsagar, Sanjay Rao, Arunkumar Selvam

The user security record holds the sign-on users of the online application: an 8-character user id, names, an 8-character password and a user type. It lives in the USRSEC KSDS, is created by `app/jcl/DUSRSECJ.jcl`, and is read and maintained only by CICS programs.

## Purpose

`SEC-USER-DATA` (`app/cpy/CSUSR01Y.cpy`) is the only authentication data in CardDemo. Sign-on (`COSGN00C`) reads it to check the password and decide between the admin menu and the user menu; the admin functions (`COUSR00C` to `COUSR03C`) list, add, update and delete records. See [Sign-on and menus](features--sign-on-and-menus) and [User administration](features--user-administration).

## Record layout (`CSUSR01Y`)

Copybook: `app/cpy/CSUSR01Y.cpy`. Record length 80 (`RECORDSIZE(80,80)` in `app/jcl/DUSRSECJ.jcl`; the README lists `AWS.M2.CARDDEMO.USRSEC.PS` as FB 80).

| Level / name | PICTURE | Start | Length | Meaning |
|:--|:--|--:|--:|:--|
| 01 `SEC-USER-DATA` | group | 1 | 80 | |
| 05 `SEC-USR-ID` | `X(08)` | 1 | 8 | User id. Primary key (`KEYS(8,0)`). |
| 05 `SEC-USR-FNAME` | `X(20)` | 9 | 20 | First name. |
| 05 `SEC-USR-LNAME` | `X(20)` | 29 | 20 | Last name. |
| 05 `SEC-USR-PWD` | `X(08)` | 49 | 8 | Password, in clear text. |
| 05 `SEC-USR-TYPE` | `X(01)` | 57 | 1 | `A` admin or `U` user. |
| 05 `SEC-USR-FILLER` | `X(23)` | 58 | 23 | Unused. |

The user type is copied into `CDEMO-USER-TYPE` of the commarea (`app/cpy/COCOM01Y.cpy`), whose 88-levels are `CDEMO-USRTYP-ADMIN` (`A`) and `CDEMO-USRTYP-USER` (`U`).

`app/cpy/UNUSED1Y.cpy` repeats this layout field for field as `UNUSED-DATA` (`UNUSED-ID`, `UNUSED-FNAME`, `UNUSED-LNAME`, `UNUSED-PWD`, `UNUSED-TYPE`, `UNUSED-FILLER`, 80 bytes). No program or copybook copies it.

## The USRSEC file

`app/jcl/DUSRSECJ.jcl` builds the file in three steps:

1. `STEP01` (IEBGENER) copies ten in-stream records to the sequential dataset `AWS.M2.CARDDEMO.USRSEC.PS` (`LRECL=80,RECFM=FB`).
2. `STEP02` (IDCAMS) deletes and defines the cluster `AWS.M2.CARDDEMO.USRSEC.VSAM.KSDS` with `KEYS(8,0)`, `RECORDSIZE(80,80)`, `INDEXED`.
3. `STEP03` (IDCAMS) runs `REPRO INFILE(IN) OUTFILE(OUT)` from the sequential file to the KSDS.

CICS reaches it as FILE `USRSEC` in `app/csd/CARDDEMO.CSD`; each program names it through `WS-USRSEC-FILE` with value `'USRSEC  '`. There is no batch program for USRSEC and no ASCII sample file in `app/data/ASCII/`; the EBCDIC copy is `app/data/EBCDIC/AWS.M2.CARDDEMO.USRSEC.PS`. See [VSAM data stores](systems--vsam-data-stores).

### Seed users

The in-stream data in `app/jcl/DUSRSECJ.jcl` defines five admins and five regular users. These are public demo values documented in the README.

| User ids | Type | Password |
|:--|:--|:--|
| `ADMIN001` to `ADMIN005` | `A` | `PASSWORD` |
| `USER0001` to `USER0005` | `U` | `PASSWORD` |

## How the programs use it

| Program | CICS command on `USRSEC` | What it does with the record |
|:--|:--|:--|
| `COSGN00C` | `READ` by `SEC-USR-ID` | Upper-cases the entered id and password, compares `SEC-USR-PWD` byte for byte, then XCTLs to `COADM01C` for type `A` or `COMEN01C` otherwise. Response 13 shows "User not found". |
| `COUSR00C` | `STARTBR`, `READNEXT`, `READPREV` | Pages through users for the user list. |
| `COUSR01C` | `WRITE` | Adds a user with the typed password and type. |
| `COUSR02C` | `READ`, `REWRITE` | Updates a user; moves the stored `SEC-USR-PWD` into the screen's `PASSWD` field, which `app/bms/COUSR02.bms` defines as `DRK` (not displayed). |
| `COUSR03C` | `READ`, `DELETE` | Deletes a user. |

The inventory also lists `CSUSR01Y` as copied by `COACTUPC`, `COACTVWC`, `COADM01C`, `COCRDLIC`, `COCRDSLC`, `COCRDUPC`, `COMEN01C` and, in the transaction type module, `COTRTLIC` and `COTRTUPC`.

## Security implications

- `SEC-USR-PWD` is stored and compared in clear text, with no hashing or salt, and is limited to 8 characters.
- `COSGN00C` upper-cases the entered password before comparing, while `COUSR01C` writes the password as typed. A password stored with lowercase letters cannot match at sign-on unless the terminal also upper-cases input.
- `COUSR02C` sends the stored password to the terminal, hidden only by the `DRK` attribute.
- Every seed user has the password `PASSWORD`. Change or remove them before using the application anywhere shared.

`docs/security/secrets.md` and `docs/security/data-handling.md` cover these points and the recommended fixes; see [Security](security).

## Key source files

| File | Purpose |
|:--|:--|
| `app/cpy/CSUSR01Y.cpy` | User security layout |
| `app/cpy/UNUSED1Y.cpy` | Unreferenced copy of the same layout |
| `app/jcl/DUSRSECJ.jcl` | Creates the seed users and the USRSEC KSDS |
| `app/cbl/COSGN00C.cbl` | Sign-on, password check |
| `app/cbl/COUSR00C.cbl`, `app/cbl/COUSR01C.cbl`, `app/cbl/COUSR02C.cbl`, `app/cbl/COUSR03C.cbl` | List, add, update and delete users |
| `app/csd/CARDDEMO.CSD` | CICS FILE `USRSEC` |
