# Online CICS layer

Active contributors: Sanjay Rao, Arunkumar Selvam, Abhijit Kshirsagar, vikas020487

The online half of CardDemo is 17 CICS COBOL programs in `app/cbl/` (the `CO*` programs except the batch wait program `app/cbl/COBSWAIT.cbl`). Every one of them is pseudo-conversational: it sends a BMS screen, ends the task with `EXEC CICS RETURN TRANSID(...) COMMAREA(...)`, and is started again by CICS when the user presses a key. State between screens travels in one shared commarea, `app/cpy/COCOM01Y.cpy`.

None of this runs on a workstation. GnuCOBOL has no CICS translator, so the [local toolchain](systems--local-toolchain) excludes these programs and the [linter](systems--cobol-linter) skips their cobc syntax check.

## Purpose

The CICS layer gives users and administrators 3270 screens to sign on, browse and update accounts and cards, list, view and add transactions, pay a bill, request a transaction report, and maintain users. The business behavior of each screen is on the feature pages, starting at [Features](features). This page covers the plumbing that all of them share.

## Directory layout

```
app/
  cbl/        CO*.cbl          17 online programs (plus COBSWAIT, a batch program)
  cpy/        COCOM01Y.cpy     shared commarea
              COTTL01Y.cpy     screen titles
              CSDAT01Y.cpy     date and time work areas
              CSMSG01Y.cpy     common messages
              CSMSG02Y.cpy     abend work area
              CSSTRPFY.cpy     YYYY-STORE-PFKEY paragraph (AID to PF key)
              CSUSR01Y.cpy     user security record (USRSEC)
              COMEN02Y.cpy     main menu options
              COADM02Y.cpy     admin menu options
              CVCRD01Y.cpy     card work areas, including CCARD-AID flags
  bms/        *.bms            17 BMS mapsets (DFHMSD/DFHMDI/DFHMDF macros)
  cpy-bms/    *.CPY            17 symbolic maps generated from the mapsets
  csd/        CARDDEMO.CSD     CICS resource definitions for group CARDDEMO
  jcl/        CBADMCDJ.jcl     DFHCSDUP job that defines CICS resources
```

`app/csd/` holds a single file, `app/csd/CARDDEMO.CSD`. The optional modules carry their own CSD files (`app/app-authorization-ims-db2-mq/csd/CRDDEMO2.csd`, `app/app-transaction-type-db2/csd/CRDDEMOD.csd`, `app/app-vsam-mq/csd/CRDDEMOM.csd`); see [Optional modules](optional-modules).

## Key abstractions

| Name | File | Description |
|:--|:--|:--|
| `CARDDEMO-COMMAREA` | `app/cpy/COCOM01Y.cpy` | The commarea passed on every RETURN and XCTL. Copied by all 17 online programs. |
| `CDEMO-PGM-CONTEXT` | `app/cpy/COCOM01Y.cpy` | `PIC 9(01)`: 0 = `CDEMO-PGM-ENTER` (first entry into a program), 1 = `CDEMO-PGM-REENTER` (the user answered this program's own screen). |
| `CCDA-SCREEN-TITLE` | `app/cpy/COTTL01Y.cpy` | The two header lines ("AWS Mainframe Modernization", "CardDemo") and a thank-you line. |
| `WS-DATE-TIME` | `app/cpy/CSDAT01Y.cpy` | Work areas that format `FUNCTION CURRENT-DATE` into `MM/DD/YY`, `HH:MM:SS` and a timestamp for screen headers. |
| `CCDA-COMMON-MESSAGES` | `app/cpy/CSMSG01Y.cpy` | `CCDA-MSG-THANK-YOU` and `CCDA-MSG-INVALID-KEY`. |
| `ABEND-DATA` | `app/cpy/CSMSG02Y.cpy` | Abend code, culprit, reason and message. Used by the account and card programs with `EXEC CICS HANDLE ABEND`. |
| `YYYY-STORE-PFKEY` | `app/cpy/CSSTRPFY.cpy` | A procedure-division copybook that maps `EIBAID` to `CCARD-AID-*` flags; PF13-PF24 fold onto PF1-PF12. |
| `SEC-USER-DATA` | `app/cpy/CSUSR01Y.cpy` | The USRSEC record (user id, name, password, type `A`/`U`). |
| Symbolic map | `app/cpy-bms/COSGN00.CPY` (one per mapset) | Input structure `xxxxAI` with a length (`...L`), flag and data (`...I`) field per screen field, and an output `xxxxAO` that redefines it. |

### Commarea layout

`app/cpy/COCOM01Y.cpy` groups the fields as follows:

| Group | Fields |
|:--|:--|
| `CDEMO-GENERAL-INFO` | `CDEMO-FROM-TRANID`, `CDEMO-FROM-PROGRAM`, `CDEMO-TO-TRANID`, `CDEMO-TO-PROGRAM`, `CDEMO-USER-ID`, `CDEMO-USER-TYPE` (88s `CDEMO-USRTYP-ADMIN` = `A`, `CDEMO-USRTYP-USER` = `U`), `CDEMO-PGM-CONTEXT` |
| `CDEMO-CUSTOMER-INFO` | `CDEMO-CUST-ID`, first, middle and last name |
| `CDEMO-ACCOUNT-INFO` | `CDEMO-ACCT-ID` (11 digits), `CDEMO-ACCT-STATUS` |
| `CDEMO-CARD-INFO` | `CDEMO-CARD-NUM` (16 digits) |
| `CDEMO-MORE-INFO` | `CDEMO-LAST-MAP`, `CDEMO-LAST-MAPSET` |

Several programs extend it by declaring their own fields after the `COPY COCOM01Y` line in working storage; for example `app/cbl/COTRN01C.cbl` reads `CDEMO-CT01-TRN-SELECTED`, the transaction id chosen on the list screen.

## How it works

### The pseudo-conversational pattern

Every online program follows the same shape in its main paragraph:

1. **First entry check.** `IF EIBCALEN = 0` means CICS started the transaction with no commarea. The sign-on program sends a fresh screen. The older-style programs (see below) set `CDEMO-TO-PROGRAM` to `COSGN00C` and transfer back to sign-on. The account and card programs instead `INITIALIZE CARDDEMO-COMMAREA` and their private commarea, and do the same when they arrive fresh from the menu.
2. **Restore state.** `MOVE DFHCOMMAREA(1:EIBCALEN) TO CARDDEMO-COMMAREA`. The account and card programs copy a second, program-specific area that follows `CARDDEMO-COMMAREA` in `DFHCOMMAREA`.
3. **Enter or reenter.** `IF NOT CDEMO-PGM-REENTER`, the program arrived here by XCTL from another program. It sets `CDEMO-PGM-REENTER`, clears the output map, and sends its screen. Otherwise the user pressed a key on this program's screen, so it runs `EXEC CICS RECEIVE MAP(...) MAPSET(...)` and acts on the key. Sixteen of the 17 programs use this flag; `app/cbl/COSGN00C.cbl` does not need it because it is always the first screen.
4. **Key handling.** `EVALUATE EIBAID` against the `DFHAID` constants: `DFHENTER` processes the input, `DFHPF3` goes back, and other PF keys page or clear (for example PF4 clears and PF5 returns to the transaction list in `app/cbl/COTRN01C.cbl`). Any other key sends the screen again with `CCDA-MSG-INVALID-KEY`. The account and card programs first normalize the key with `YYYY-STORE-PFKEY` from `app/cpy/CSSTRPFY.cpy`.
5. **Navigate.** To leave, a program moves its own tranid and name into `CDEMO-FROM-TRANID`/`CDEMO-FROM-PROGRAM`, resets `CDEMO-PGM-CONTEXT` to zero, and issues `EXEC CICS XCTL PROGRAM(CDEMO-TO-PROGRAM) COMMAREA(CARDDEMO-COMMAREA)`. PF3 usually returns to `CDEMO-FROM-PROGRAM`, falling back to the menu `COMEN01C` when it is blank.
6. **End the task.** The main paragraph ends with `EXEC CICS RETURN TRANSID(WS-TRANID) COMMAREA(CARDDEMO-COMMAREA)`, so the next key press restarts the same program with the saved commarea.

The menus pick the target program from a table. `app/cbl/COMEN01C.cbl` reads options from `app/cpy/COMEN02Y.cpy` and `app/cbl/COADM01C.cbl` from `app/cpy/COADM02Y.cpy`, then XCTL to `CDEMO-MENU-OPT-PGMNAME(WS-OPTION)` or `CDEMO-ADMIN-OPT-PGMNAME(WS-OPTION)`. Before it transfers to the optional authorization program `COPAUS0C`, `app/cbl/COMEN01C.cbl` runs `EXEC CICS INQUIRE PROGRAM(...) NOHANDLE` and only transfers when the program is installed, which keeps the base menu working without the optional module.

### Two coding styles

The programs come in two generations:

- `app/cbl/COSGN00C.cbl`, `app/cbl/COMEN01C.cbl`, `app/cbl/COADM01C.cbl`, `app/cbl/COTRN00C.cbl`-`COTRN02C.cbl`, `app/cbl/COUSR00C.cbl`-`COUSR03C.cbl`, `app/cbl/COBIL00C.cbl` and `app/cbl/CORPT00C.cbl` use a `MAIN-PARA` with descriptive paragraph names (`PROCESS-ENTER-KEY`, `SEND-...-SCREEN`, `RETURN-TO-PREV-SCREEN`), keep the file name in a `WS-...-FILE` variable and check `RESP` codes inline.
- `app/cbl/COACTVWC.cbl`, `app/cbl/COACTUPC.cbl`, `app/cbl/COCRDLIC.cbl`, `app/cbl/COCRDSLC.cbl` and `app/cbl/COCRDUPC.cbl` use numbered paragraphs, `LIT-...` constants for file names, `app/cpy/CSSTRPFY.cpy` for PF keys, `app/cpy/CVCRD01Y.cpy` work areas, and `EXEC CICS HANDLE ABEND` with `ABEND-DATA` from `app/cpy/CSMSG02Y.cpy`.

[Patterns and conventions](how-to-contribute--patterns-and-conventions) covers the naming rules in general.

### Walkthrough: sign-on

`app/cbl/COSGN00C.cbl` (transaction `CC00`, mapset `COSGN00`, map `COSGN0A`) shows the whole cycle. The demo users `ADMIN001` and `USER0001` with password `PASSWORD` are public seed data loaded by `app/jcl/DUSRSECJ.jcl`.

```mermaid
sequenceDiagram
  participant T as 3270 terminal
  participant C as CICS
  participant S as COSGN00C
  participant U as USRSEC file
  participant M as COMEN01C or COADM01C
  T->>C: Enter tranid CC00
  C->>S: Start, EIBCALEN = 0
  S->>T: SEND MAP COSGN0A (ERASE, CURSOR)
  S->>C: RETURN TRANSID(CC00) COMMAREA
  T->>C: User id + password, Enter
  C->>S: Start, EIBCALEN > 0, EIBAID = DFHENTER
  T->>S: RECEIVE MAP COSGN0A (user id, password)
  S->>U: READ DATASET(USRSEC) RIDFLD(user id)
  U-->>S: SEC-USER-DATA or RESP 13 (not found)
  alt password matches
    S->>M: XCTL with commarea (user id, type, context 0)
  else wrong password or unknown user
    S->>T: SEND MAP with error message
    S->>C: RETURN TRANSID(CC00) COMMAREA
  end
```

Details from the source:

- `PROCESS-ENTER-KEY` rejects a blank user id or password, then upper-cases both with `FUNCTION UPPER-CASE` before the lookup.
- `READ-USER-SEC-FILE` reads the USRSEC KSDS by user id. On `RESP` 0 with a matching password it fills `CDEMO-FROM-TRANID`, `CDEMO-FROM-PROGRAM`, `CDEMO-USER-ID`, `CDEMO-USER-TYPE`, sets `CDEMO-PGM-CONTEXT` to zero, and XCTLs to `COADM01C` for type `A` or `COMEN01C` otherwise. `RESP` 13 gives "User not found", anything else "Unable to verify the User".
- PF3 sends `CCDA-MSG-THANK-YOU` as plain text and issues a bare `EXEC CICS RETURN`, ending the conversation.
- `POPULATE-HEADER-INFO` fills the title, tranid, program name, date and time on every send, and uses `EXEC CICS ASSIGN APPLID` and `SYSID` for the header.

[Sign-on and menus](features--sign-on-and-menus) describes the user-visible behavior.

### BMS mapsets and symbolic maps

Each of the 17 mapsets in `app/bms/` has one map. `app/bms/COSGN00.bms` is typical: `DFHMSD` with `LANG=COBOL`, `MODE=INOUT`, `STORAGE=AUTO`, `TIOAPFX=YES`, `EXTATT=YES` and `CTRL=(ALARM,FREEKB)`, one `DFHMDI` map (`COSGN0A`), and `DFHMDF` fields. Assembling a mapset produces both the physical map (load module) and the symbolic map; the symbolic maps are checked in under `app/cpy-bms/` with upper-case `.CPY` names. A program copies its symbolic map by mapset name (`COPY COSGN00.`) and addresses fields as `USERIDI OF COSGN0AI` for input and `ERRMSGO OF COSGN0AO` for output. Moving `-1` to a length field such as `USERIDL` positions the cursor there when the map is sent with `CURSOR`.

The sample compile job for mapsets is in `samples/jcl/` (BMSCMP); see [Deployment](deployment).

### Transactions, programs and mapsets

From `app/csd/CARDDEMO.CSD` and `docs/inventory.md`:

| Tranid | Program | Mapset | CICS files used |
|:--|:--|:--|:--|
| `CC00` | `COSGN00C` | `COSGN00` | USRSEC |
| `CM00` | `COMEN01C` | `COMEN01` | none (menu) |
| `CA00` | `COADM01C` | `COADM01` | none (menu) |
| `CAVW` | `COACTVWC` | `COACTVW` | CXACAIX, ACCTDAT, CUSTDAT |
| `CAUP` | `COACTUPC` | `COACTUP` | CXACAIX, ACCTDAT, CUSTDAT |
| `CCLI` | `COCRDLIC` | `COCRDLI` | CARDDAT (browse) |
| `CCDL` | `COCRDSLC` | `COCRDSL` | CARDDAT, CARDAIX |
| `CCUP` | `COCRDUPC` | `COCRDUP` | CARDDAT |
| `CT00` | `COTRN00C` | `COTRN00` | TRANSACT (browse) |
| `CT01` | `COTRN01C` | `COTRN01` | TRANSACT |
| `CT02` | `COTRN02C` | `COTRN02` | CXACAIX, CCXREF, TRANSACT |
| `CB00` | `COBIL00C` | `COBIL00` | ACCTDAT, CXACAIX, TRANSACT |
| `CR00` | `CORPT00C` | `CORPT00` | TDQ `JOBS` |
| `CU00` | `COUSR00C` | `COUSR00` | USRSEC (browse) |
| `CU01` | `COUSR01C` | `COUSR01` | USRSEC (write) |
| `CU02` | `COUSR02C` | `COUSR02` | USRSEC (rewrite) |
| `CU03` | `COUSR03C` | `COUSR03` | USRSEC (delete) |

The CSD also defines transaction `CDV1` ("DEVELOPER TRANSACTION - 1") for program `COCRDSEC` ("CREDIT CARD SEARCH"); no `COCRDSEC` source exists in the repository.

`app/cbl/CORPT00C.cbl` builds JCL records and writes them with `EXEC CICS WRITEQ TD QUEUE('JOBS')`. The CSD defines `JOBS` as an extra-partition TDQ (`TYPE(EXTRA)`, `DDNAME(INREADER)`, `RECORDSIZE(80)`, "SUBMIT JOBS FROM CICS"), so the records go to the internal reader and run as the TRANREPT batch job. See [Transaction reports](features--transaction-reports).

### CICS resource definitions

`app/csd/CARDDEMO.CSD` is a DFHCSDUP extract for group `CARDDEMO`. It defines:

- 18 `PROGRAM`s, 17 `MAPSET`s and 18 `TRANSACTION`s: the 17 above plus program `COCRDSEC` and transaction `CDV1`.
- 8 `FILE`s: `ACCTDAT`, `CARDDAT`, `CARDAIX`, `CCXREF`, `CXACAIX`, `CUSTDAT`, `TRANSACT`, `USRSEC`. Each points at an `AWS.M2.CARDDEMO.*.VSAM.KSDS` cluster or `*.VSAM.AIX.PATH` with `ADD`, `BROWSE`, `DELETE`, `READ` and `UPDATE` all `YES`. See [VSAM data stores](systems--vsam-data-stores).
- TDQ `JOBS` and the libraries `CARDDLIB` and `COM2DOLL`, both on `AWS.M2.CARDDEMO.LOADLIB`.

`app/jcl/CBADMCDJ.jcl` runs `DFHCSDUP` against `OEM.CICSTS.DFHCSD` with in-stream `DEFINE` statements for group `CARDDEMO`. Its definitions do not match the current programs: it names programs and mapsets such as `COACT00C`, `COADM00C`, `COTRNVWC` and `COTSTP1C`-`COTSTP4C` that are not in `app/cbl/`, and defines some twice. The README's preferred install option is to run DFHCSDUP with the CSD file from `app/csd/`; see [Deployment](deployment).

## Integration points

- **VSAM.** Online programs read and write the same clusters as the batch jobs, through the CICS FILE names above. The batch cycle closes and reopens those files with `app/jcl/CLOSEFIL.jcl` and `app/jcl/OPENFIL.jcl`; see [Batch cycle](systems--batch-cycle).
- **Batch.** `CORPT00C` submits TRANREPT through TDQ `JOBS`.
- **Optional modules.** `COMEN01C` can transfer to `COPAUS0C` from `app/app-authorization-ims-db2-mq/` when it is installed. The admin menu options in `app/cpy/COADM02Y.cpy` include the DB2 transaction type programs `COTRTLIC` and `COTRTUPC`. See [Optional modules](optional-modules).
- **Records.** The record layouts read online (`CVACT01Y`, `CVACT02Y`, `CVACT03Y`, `CVCUS01Y`, `CVTRA05Y`, `CSUSR01Y`) are described in [Records](records).

## Entry points for modification

- **New screen.** Add a mapset in `app/bms/`, generate and commit its symbolic map in `app/cpy-bms/`, write the program in `app/cbl/` with the pattern above, add `PROGRAM`, `MAPSET` and `TRANSACTION` definitions to `app/csd/CARDDEMO.CSD`, add a menu entry in `app/cpy/COMEN02Y.cpy` or `app/cpy/COADM02Y.cpy`, list the source under `[[exclude]]` in `tools/batch-programs.toml`, and regenerate `docs/inventory.md` with `python3 scripts/gen_inventory.py`.
- **New commarea field.** Changing `app/cpy/COCOM01Y.cpy` changes the commarea length for all 17 programs; append fields at the end, or extend the commarea locally after the copy as `COTRN01C` does.
- **Lint.** Online programs are still linted for format, naming and the `sensitive-display` rule. See [COBOL linter](systems--cobol-linter).

## Key source files

| File | Purpose |
|:--|:--|
| `app/cbl/COSGN00C.cbl` | Sign-on; validates against USRSEC and routes to the user or admin menu. |
| `app/cbl/COMEN01C.cbl` | User main menu; table-driven XCTL, INQUIRE check for optional programs. |
| `app/cbl/COADM01C.cbl` | Admin menu. |
| `app/cbl/COTRN01C.cbl` | Small, readable example of the enter/reenter pattern. |
| `app/cbl/CORPT00C.cbl` | Writes JCL to TDQ `JOBS` to submit TRANREPT. |
| `app/cpy/COCOM01Y.cpy` | Shared commarea. |
| `app/cpy/COTTL01Y.cpy`, `app/cpy/CSDAT01Y.cpy`, `app/cpy/CSMSG01Y.cpy`, `app/cpy/CSMSG02Y.cpy` | Titles, date/time, messages, abend data. |
| `app/cpy/CSSTRPFY.cpy` | AID to PF key mapping paragraph. |
| `app/cpy/COMEN02Y.cpy`, `app/cpy/COADM02Y.cpy` | Menu option tables. |
| `app/bms/COSGN00.bms`, `app/cpy-bms/COSGN00.CPY` | Example mapset and its symbolic map. |
| `app/csd/CARDDEMO.CSD` | CICS resource definitions for group CARDDEMO. |
| `app/jcl/CBADMCDJ.jcl` | DFHCSDUP job with older in-stream definitions. |
| `docs/inventory.md` | Generated transaction, mapset and CSD cross-reference. |
