# Pending authorizations

The authorization module in `app/app-authorization-ims-db2-mq/` receives credit card authorization requests as MQ messages, approves or declines them against the account's available credit, replies over MQ, and keeps every authorization as a pending record in an IMS database. Online screens list and show those records and let a user mark one as fraud, which writes a row to a DB2 table; a batch job purges expired authorizations.

Active contributors: Arunkumar Selvam, Sanjay Rao

## Purpose

The module exercises the three optional technologies in one flow: MQ for the request and reply, IMS DB (HIDAM) for the pending authorization store, and DB2 for fraud records, together with the base VSAM files and CICS. It is the target of main menu option 11 ([Optional modules](optional-modules) describes the hook). Nothing in it builds or runs locally.

## Directory layout

```
app/app-authorization-ims-db2-mq/
├── README.md
├── bms/       COPAU00.bms (summary), COPAU01.bms (details)
├── cpy-bms/   COPAU00.cpy, COPAU01.cpy (symbolic maps)
├── cbl/       COPAUA0C.cbl  COPAUS0C.cbl  COPAUS1C.cbl  COPAUS2C.cbl
│              CBPAUP0C.cbl  PAUDBLOD.CBL  PAUDBUNL.CBL  DBUNLDGS.CBL
├── cpy/       CCPAURQY CCPAURLY CCPAUERY CIPAUSMY CIPAUDTY IMSFUNCS
│              PAUTBPCB PASFLPCB PADFLPCB
├── csd/       CRDDEMO2.csd
├── data/EBCDIC/AWS.M2.CARDDEMO.IMSDATA.DBPAUTP0.dat
├── dcl/       AUTHFRDS.dcl
├── ddl/       AUTHFRDS.ddl  XAUTHFRD.ddl
├── ims/       DBPAUTP0.dbd DBPAUTX0.dbd PASFLDBD.DBD PADFLDBD.DBD
│              PSBPAUTB.psb PSBPAUTL.psb PAUTBUNL.PSB DLIGSAMP.PSB
└── jcl/       CBPAUP0J.jcl DBPAUTP0.jcl LOADPADB.JCL UNLDPADB.JCL UNLDGSAM.JCL
```

## Key abstractions

| Name | File | Description |
|:--|:--|:--|
| `COPAUA0C` (CP00) | `app/app-authorization-ims-db2-mq/cbl/COPAUA0C.cbl` | MQ-triggered authorization decision program. Reads requests, decides, replies, writes IMS. |
| `COPAUS0C` (CPVS) | `app/app-authorization-ims-db2-mq/cbl/COPAUS0C.cbl` | Pending authorization summary screen for one account, five authorizations per page. |
| `COPAUS1C` (CPVD) | `app/app-authorization-ims-db2-mq/cbl/COPAUS1C.cbl` | Authorization details screen; PF5 toggles the fraud flag. |
| `COPAUS2C` | `app/app-authorization-ims-db2-mq/cbl/COPAUS2C.cbl` | Linked from `COPAUS1C`; inserts or updates the fraud row in `CARDDEMO.AUTHFRDS`. |
| `CBPAUP0C` | `app/app-authorization-ims-db2-mq/cbl/CBPAUP0C.cbl` | IMS BMP that deletes expired authorization details and empty summaries. |
| Request layout | `app/app-authorization-ims-db2-mq/cpy/CCPAURQY.cpy` | `PA-RQ-*` fields parsed from the comma-separated request. |
| Reply layout | `app/app-authorization-ims-db2-mq/cpy/CCPAURLY.cpy` | `PA-RL-*` fields built into the comma-separated reply. |
| Error log record | `app/app-authorization-ims-db2-mq/cpy/CCPAUERY.cpy` | `ERROR-LOG-RECORD`: date, time, program, location code, level (L/I/W/C), subsystem (A/C/I/D/M/F), two codes, message, event key. |
| Summary segment | `app/app-authorization-ims-db2-mq/cpy/CIPAUSMY.cpy` | `PAUTSUM0` root, one per account: limits, balances, approved and declined counts and amounts. |
| Detail segment | `app/app-authorization-ims-db2-mq/cpy/CIPAUDTY.cpy` | `PAUTDTL1` child, one per authorization: request fields, response, match status, fraud flag. |
| PCB masks | `app/app-authorization-ims-db2-mq/cpy/PAUTBPCB.CPY`, `PASFLPCB.CPY`, `PADFLPCB.CPY` | PCB layouts for the database and the two GSAM files, used by the `CBLTDLI` load and unload programs. |
| IMS function codes | `app/app-authorization-ims-db2-mq/cpy/IMSFUNCS.cpy` | `GU`, `GN`, `GNP`, `ISRT`, `REPL`, `DLET` and hold variants for `CBLTDLI` calls. |

## How it works

### Authorization request flow

`COPAUA0C` is started with an MQ trigger message: `1000-INITIALIZE` runs `EXEC CICS RETRIEVE INTO(MQTM)` and takes the request queue name from `MQTM-QNAME`. It opens that queue and loops in `2000-MAIN-PROCESS` until `MQGET` returns `MQRC-NO-MSG-AVAILABLE` (it waits 5000 ms per get) or more than 500 messages (`WS-REQSTS-PROCESS-LIMIT`) have been processed. After each message it takes `EXEC CICS SYNCPOINT`.

```mermaid
sequenceDiagram
    participant C as MQ client
    participant RQ as Request queue
    participant P as COPAUA0C (CP00)
    participant V as VSAM CCXREF, ACCTDAT, CUSTDAT
    participant I as IMS DBPAUTP0
    participant RP as Reply queue
    C->>RQ: PUT CSV request with ReplyToQ and CorrelId
    RQ-->>P: MQ trigger starts CP00
    P->>RQ: MQGET (wait 5 s)
    P->>V: READ CCXREF by card number
    P->>V: READ ACCTDAT and CUSTDAT
    P->>I: GU PAUTSUM0 WHERE ACCNTID
    P->>P: 6000-MAKE-DECISION
    P->>RP: MQPUT1 CSV reply with saved CorrelId
    P->>I: REPL or ISRT PAUTSUM0, ISRT PAUTDTL1
    P->>P: EXEC CICS SYNCPOINT
```

Step by step, per message:

1. **Parse** (`2100-EXTRACT-REQUEST-MSG`). `UNSTRING ... DELIMITED BY ','` splits the message into the 18 `PA-RQ-*` fields in this order: auth date, auth time, card number, auth type, card expiry date, message type, message source, processing code, transaction amount, merchant category code, acquirer country code, POS entry mode, merchant ID, name, city, state, ZIP, transaction ID. The amount is converted with `FUNCTION NUMVAL`.
2. **Look up** (`5000-PROCESS-AUTH`). It schedules PSB `PSBPAUTB` (`EXEC DLI SCHD`, retrying once after `TERM` on status `TC`), reads `CCXREF` by card number, then `ACCTDAT` by account ID and `CUSTDAT` by customer ID from the cross-reference, then the IMS summary segment with `GU PAUTSUM0 WHERE (ACCNTID = PA-ACCT-ID)`. `5600-READ-PROFILE-DATA` is an empty placeholder (`CONTINUE`).
3. **Decide** (`6000-MAKE-DECISION`). If a summary exists, available credit is `PA-CREDIT-LIMIT - PA-CREDIT-BALANCE`; otherwise, if the account was found, it is `ACCT-CREDIT-LIMIT - ACCT-CURR-BAL`; otherwise the request is declined. A transaction amount above available credit is declined. The authorization ID code is the request's auth time.
4. **Reply** (`7100-SEND-RESPONSE`). The reply string is `card number, transaction ID, auth ID code, response code, reason code, approved amount,` and goes by `MQPUT1` to the queue named in the request's `MQMD-REPLYTOQ`, with the request's correlation ID, message type `MQMT-REPLY`, non-persistent, expiry 50 and format `MQFMT-STRING`.
5. **Store** (`8000-WRITE-AUTH-TO-DB`, only when the card was found in the cross-reference). `8400-UPDATE-SUMMARY` copies the account limits into the summary, adds an approved authorization to the approved count, approved amount and `PA-CREDIT-BALANCE`, or adds a decline to the declined count and amount, then `REPL`s or `ISRT`s `PAUTSUM0`. `8500-INSERT-AUTH` builds the detail segment and inserts `PAUTDTL1` under the account's summary.

Response and reason codes set by `COPAUA0C`:

| Response | Reason | When |
|:--|:--|:--|
| `00` | `0000` | Approved; approved amount equals the requested amount |
| `05` | `3100` | Card not in cross-reference, or account or customer not found |
| `05` | `4100` | Insufficient funds |
| `05` | `9000` | Any other decline |

The program also declares reasons `4200` (card not active), `4300` (account closed), `5100` (card fraud) and `5200` (merchant fraud), and `COPAUS1C` has display texts for those plus `4400` (exceeded daily limit) and `5300` (lost card), but no code path in `COPAUA0C` sets them.

The detail key `PA-AUTHORIZATION-KEY` is stored inverted, `PA-AUTH-DATE-9C = 99999 - YYDDD` and `PA-AUTH-TIME-9C = 999999999 - HHMMSSmmm`, so the IMS sequence field `PAUT9CTS` returns the newest authorization first. Approved details get match status `P` (pending), declined ones `D`; the copybook also defines `E` (expired) and `M` (matched with a transaction).

Errors go to the CICS transient data queue `CSSL` as an `ERROR-LOG-RECORD` from `9500-LOG-ERROR`, with location codes such as `M001` (request queue open), `A001` (card not in cross-reference), `C001` (cross-reference read error), `I002` (summary read) and `I004` (detail insert). A critical error runs `9990-END-ROUTINE`, which terminates the PSB, closes the queue and returns.

### Online screens

`COPAUS0C` (CPVS, mapset `COPAU00`) is pseudo-conversational like the base screens and shares `app/cpy/COCOM01Y.cpy`. When entered from the menu it takes the account ID from the commarea; the user can also type one. It reads the card cross-reference by account through the alternate index `CXACAIX`, then `ACCTDAT` and `CUSTDAT`, then the IMS summary (`GU`) and the details (`GNP PAUTDTL1`) five at a time. PF7 and PF8 page back and forward (repositioning with `GNP ... WHERE (PAUT9CTS = key)`), PF3 returns to `COMEN01C`, and `S` next to a row XCTLs to `COPAUS1C` with the selected key in the commarea.

`COPAUS1C` (CPVD, mapset `COPAU01`) reads the summary and the selected detail and shows it with the reason code decoded from its table. PF8 shows the next authorization, PF3 returns to `COPAUS0C`, and PF5 toggles fraud:

1. If the detail is already `F` (fraud confirmed) it becomes `R` (fraud removed); otherwise it becomes `F`.
2. `EXEC CICS LINK PROGRAM('COPAUS2C')` passes account ID, customer ID, the detail record and the action.
3. `COPAUS2C` rebuilds the authorization timestamp from `PA-AUTH-ORIG-DATE` and the inverted time and runs `INSERT INTO CARDDEMO.AUTHFRDS ... FRAUD_RPT_DATE = CURRENT DATE`. On SQLCODE `-803` (duplicate key) it runs `UPDATE ... SET AUTH_FRAUD, FRAUD_RPT_DATE WHERE CARD_NUM AND AUTH_TS` instead.
4. If DB2 succeeded, `COPAUS1C` `REPL`s the detail segment and takes `SYNCPOINT`, which commits IMS and DB2 together; otherwise it runs `SYNCPOINT ROLLBACK`.

### Batch purge

`app/app-authorization-ims-db2-mq/jcl/CBPAUP0J.jcl` runs `CBPAUP0C` as a BMP (`PARM='BMP,CBPAUP0C,PSBPAUTB'`). It walks every summary with `GN` and its details with `GNP`, deletes details at least `P-EXPIRY-DAYS` old, deletes the summary when its approved count is zero or less, and checkpoints with `CHKP`. The shipped SYSIN `00,00001,00001,Y` sets the expiry to zero days, which deletes everything. The parameters, the known defects (the summary test checks the approved count twice, adjusted totals are never written back, `YYDDD` arithmetic across a year end) and restart steps are in the authorization purge runbook linked from [Operations](operations).

### IMS database, load and unload

| Object | File | Definition |
|:--|:--|:--|
| `DBPAUTP0` | `app/app-authorization-ims-db2-mq/ims/DBPAUTP0.dbd` | HIDAM over VSAM, DD `DDPAUTP0`. Root `PAUTSUM0` (100 bytes, key `ACCNTID`, 6-byte packed); child `PAUTDTL1` (200 bytes, key `PAUT9CTS`, 8 bytes). |
| `DBPAUTX0` | `app/app-authorization-ims-db2-mq/ims/DBPAUTX0.dbd` | Primary index, segment `PAUTINDX`, DD `DDPAUTX0`. |
| `PASFLDBD`, `PADFLDBD` | `app/app-authorization-ims-db2-mq/ims/PASFLDBD.DBD`, `PADFLDBD.DBD` | GSAM files for unloaded roots (100 bytes) and children (200 bytes). |
| `PSBPAUTB` | `app/app-authorization-ims-db2-mq/ims/PSBPAUTB.psb` | PCB `PAUTBPCB`, `PROCOPT=AP`; used by the CICS programs, `CBPAUP0C` and `PAUDBLOD`. |
| `PSBPAUTL` | `app/app-authorization-ims-db2-mq/ims/PSBPAUTL.psb` | Load PSB, `PROCOPT=L`. |
| `PAUTBUNL`, `DLIGSAMP` | `app/app-authorization-ims-db2-mq/ims/PAUTBUNL.PSB`, `DLIGSAMP.PSB` | Read-only (`PROCOPT=GOTP`) PSBs for unload; `DLIGSAMP` adds the two GSAM PCBs. |

The CICS programs address the database PCB as number 1; `CBPAUP0C` runs as a BMP and uses PCB number 2, because the I/O PCB comes first.

| Job | Program | What it does |
|:--|:--|:--|
| `app/app-authorization-ims-db2-mq/jcl/UNLDPADB.JCL` | `PAUDBUNL` (DLI, PSB `PAUTBUNL`) | Deletes and recreates two flat files: roots to `OUTFIL1` (LRECL 100) and children to `OUTFIL2` (LRECL 206: the 6-byte packed root key followed by the 200-byte segment). |
| `app/app-authorization-ims-db2-mq/jcl/LOADPADB.JCL` | `PAUDBLOD` (BMP, PSB `PSBPAUTB`) | Reads the same two files from `INFILE1` and `INFILE2`; inserts roots, then for each child does `GU` on its root and `ISRT`s the child. Status `II` (duplicate) is tolerated. |
| `app/app-authorization-ims-db2-mq/jcl/UNLDGSAM.JCL` | `DBUNLDGS` (DLI, PSB `DLIGSAMP`) | Same unload as `PAUDBUNL`, but writes to the GSAM files `PASFILOP` and `PADFILOP`. |
| `app/app-authorization-ims-db2-mq/jcl/DBPAUTP0.jcl` | IMS utility `DFSURGU0` | HD reorganization unload of `DBPAUTP0` to `AWS.M2.CARDDEMO.IMSDATA.DBPAUTP0`, the data set behind `app/app-authorization-ims-db2-mq/data/EBCDIC/AWS.M2.CARDDEMO.IMSDATA.DBPAUTP0.dat`. |

These three programs call IMS through `CALL 'CBLTDLI'` with `ENTRY 'DLITCBL'` and the function codes in `IMSFUNCS`, while `CBPAUP0C` and the CICS programs use `EXEC DLI`.

### DB2 and CICS resources

`app/app-authorization-ims-db2-mq/ddl/AUTHFRDS.ddl` creates `CARDDEMO.AUTHFRDS` with primary key `(CARD_NUM, AUTH_TS)` and the detail fields plus `AUTH_FRAUD`, `FRAUD_RPT_DATE`, `ACCT_ID` and `CUST_ID`. `app/app-authorization-ims-db2-mq/ddl/XAUTHFRD.ddl` creates the unique index `XAUTHFRD` on `(CARD_NUM ASC, AUTH_TS DESC)`. `app/app-authorization-ims-db2-mq/dcl/AUTHFRDS.dcl` is the DCLGEN that `COPAUS2C` includes with `EXEC SQL INCLUDE AUTHFRDS`.

`app/app-authorization-ims-db2-mq/csd/CRDDEMO2.csd` defines mapsets `COPAU00` and `COPAU01`, programs `COPAUA0C`, `COPAUS0C`, `COPAUS1C` and `COPAUS2C`, transactions CP00, CPVS and CPVD, `DB2ENTRY(AWS01PLN)` with plan `AWS01PLN`, and `DB2TRAN(CPVDTRAN)` mapping CPVD to that entry. `COPAUS2C` has no transaction of its own; it runs inside the CPVD task.

## Integration points

- **Base VSAM files** CCXREF, CXACAIX, ACCTDAT and CUSTDAT, through the layouts `app/cpy/CVACT03Y.cpy`, `app/cpy/CVACT01Y.cpy` and `app/cpy/CVCUS01Y.cpy`. See [Account and customer](records--account-and-customer) and [VSAM data stores](systems--vsam-data-stores).
- **Main menu** option 11 in `app/cpy/COMEN02Y.cpy`, and PF3 from CPVS back to `COMEN01C`. See [Sign-on and menus](features--sign-on-and-menus).
- **MQ client.** The README states that the client which sends requests is not included; any MQ client that sends the CSV format with a reply-to queue can be used. The README names the queues `AWS.M2.CARDDEMO.PAUTH.REQUEST` and `AWS.M2.CARDDEMO.PAUTH.REPLY`, but the code hardcodes neither: the request queue comes from the trigger message and the reply queue from the request's `MQMD-REPLYTOQ`.
- **Scheduler.** `app/scheduler/CardDemo.ca7` contains CBPAUP0J. See [Batch cycle](systems--batch-cycle) and [Operations](operations).
- **Diagrams** referenced by the README: `diagrams/auth_flow.png`, `diagrams/ims_model.png`, `diagrams/db2_model.png`, `diagrams/auth_summary.png`, `diagrams/auth_details.png`, `diagrams/auth_fraud.png`.

## Entry points for modification

- **Decision rules:** `6000-MAKE-DECISION` in `app/app-authorization-ims-db2-mq/cbl/COPAUA0C.cbl`. The unused decline flags (`CARD-NOT-ACTIVE`, `ACCOUNT-CLOSED`, `CARD-FRAUD`, `MERCHANT-FRAUD`) and the empty `5600-READ-PROFILE-DATA` are where further rules would go.
- **Message formats:** `2100-EXTRACT-REQUEST-MSG` and the `STRING` at the end of `6000-MAKE-DECISION`, together with `CCPAURQY.cpy` and `CCPAURLY.cpy`.
- **Segment layouts:** `CIPAUSMY.cpy` and `CIPAUDTY.cpy` are fixed at 100 and 200 bytes by `DBPAUTP0.dbd` (each ends with a `FILLER`), and the unload, load and GSAM file record lengths depend on them.
- **DB2 schema:** the README asks you to change the schema name in `COPAUS2C`; the SQL there uses `CARDDEMO.AUTHFRDS` directly.

Points to check before relying on the code:

- In `8400-UPDATE-SUMMARY`, a decline adds `PA-TRANSACTION-AMT` to the declined amount, but that field belongs to the detail segment, which `8500-INSERT-AUTH` fills only afterwards. The value added is the one left from the previous message.
- `COPAUS1C` contains `DISPLAY 'RPT DT: ' PA-FRAUD-RPT-DATE` in `UPDATE-AUTH-DETAILS`, a debug line in a CICS program.
- The README shows `DB201PLN` as the DB2 entry name; `CRDDEMO2.csd` defines `AWS01PLN`.
- The README's PSB table describes the load PSB `PSBPAUTL` as "For online processing"; the online programs schedule `PSBPAUTB`.

## Key source files

| File | Purpose |
|:--|:--|
| `app/app-authorization-ims-db2-mq/cbl/COPAUA0C.cbl` | CP00: MQ request processing, decision, reply, IMS writes |
| `app/app-authorization-ims-db2-mq/cbl/COPAUS0C.cbl` | CPVS: authorization summary screen |
| `app/app-authorization-ims-db2-mq/cbl/COPAUS1C.cbl` | CPVD: authorization details and fraud toggle |
| `app/app-authorization-ims-db2-mq/cbl/COPAUS2C.cbl` | Fraud insert or update in `CARDDEMO.AUTHFRDS` |
| `app/app-authorization-ims-db2-mq/cbl/CBPAUP0C.cbl` | Batch purge of expired authorizations |
| `app/app-authorization-ims-db2-mq/cbl/PAUDBUNL.CBL` | Unload IMS database to flat files |
| `app/app-authorization-ims-db2-mq/cbl/PAUDBLOD.CBL` | Load IMS database from flat files |
| `app/app-authorization-ims-db2-mq/cbl/DBUNLDGS.CBL` | Unload IMS database to GSAM files |
| `app/app-authorization-ims-db2-mq/jcl/CBPAUP0J.jcl` | Purge job (BMP) |
| `app/app-authorization-ims-db2-mq/ims/DBPAUTP0.dbd` | HIDAM database definition |
| `app/app-authorization-ims-db2-mq/ims/PSBPAUTB.psb` | PSB used online and by the purge |
| `app/app-authorization-ims-db2-mq/ddl/AUTHFRDS.ddl` | DB2 fraud table |
| `app/app-authorization-ims-db2-mq/csd/CRDDEMO2.csd` | CICS programs, transactions, mapsets, DB2 entry and transaction |
| `app/app-authorization-ims-db2-mq/README.md` | Installation steps and message formats |
| `docs/runbooks/authorization-purge.md` | Purge parameters, defects and restart (via [Operations](operations)) |
