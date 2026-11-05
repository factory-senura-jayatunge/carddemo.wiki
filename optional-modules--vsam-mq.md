# Account and date inquiry over MQ

The module in `app/app-vsam-mq/` adds two MQ-triggered CICS programs that answer request messages: `CODATE01` (transaction CDRD) replies with the CICS system date and time, and `COACCT01` (transaction CDRA) replies with an account record read from the base VSAM file ACCTDAT. It has no screens, no copybooks and no batch jobs.

Active contributors: Arunkumar Selvam, Sanjay Rao

## Purpose

The module shows the MQ request and reply pattern on top of the VSAM data the base application already owns. A client puts a request on a queue, MQ triggers the CICS transaction, and the program reads every waiting message and puts one reply per request. Nothing here builds or runs locally; see [Optional modules](optional-modules).

## Directory layout

```
app/app-vsam-mq/
├── README.md
├── cbl/   CODATE01.cbl  COACCT01.cbl
└── csd/   CRDDEMOM.csd
```

## Key abstractions

| Name | File | Description |
|:--|:--|:--|
| `CODATE01` (CDRD) | `app/app-vsam-mq/cbl/CODATE01.cbl` | Replies with `SYSTEM DATE : MM-DD-YYYY` and `SYSTEM TIME : HH:MM:SS` for each request. |
| `COACCT01` (CDRA) | `app/app-vsam-mq/cbl/COACCT01.cbl` | For an `INQA` request, reads ACCTDAT by account ID and replies with labelled account fields. |
| `REQUEST-MSG-COPY` | both programs | Request layout: `WS-FUNC PIC X(04)`, `WS-KEY PIC 9(11)`, then 985 bytes of filler (1000 bytes). |
| `WS-ACCT-RESPONSE` | `app/app-vsam-mq/cbl/COACCT01.cbl` | Reply layout: label and value pairs for the account fields. |
| `MQ-ERR-DISPLAY` | both programs | Error record: paragraph, message, condition code, reason code, queue name; put on the error queue. |
| CSD group | `app/app-vsam-mq/csd/CRDDEMOM.csd` | Programs and transactions CDRA and CDRD, and `LIBRARY(CARDDLIB)` over `AWS.M2.CARDDEMO.LOADLIB`. |

## How it works

Both programs have the same structure (`PROGRAM-ID ... IS INITIAL`, so working storage is fresh on each start):

1. `2100-OPEN-ERROR-QUEUE` opens `CARD.DEMO.ERROR` for output.
2. `EXEC CICS RETRIEVE INTO(MQTM)` reads the MQ trigger message. The input queue name is `MQTM-QNAME`; the reply queue name is hardcoded.
3. `2300-OPEN-INPUT-QUEUE` opens the input queue (`MQOO-INPUT-SHARED`, `MQOO-SAVE-ALL-CONTEXT`) and `2400-OPEN-OUTPUT-QUEUE` opens the reply queue.
4. `3000-GET-REQUEST` runs `MQGET` under syncpoint with a 5000 ms wait and `MQGMO-CONVERT`. On success it saves the message ID, correlation ID and reply-to queue and calls `4000-PROCESS-REQUEST-REPLY`. `MQRC-NO-MSG-AVAILABLE` ends the loop.
5. `4100-PUT-REPLY` puts the reply (1000 bytes, `MQFMT-STRING`) under syncpoint, setting the reply's message ID and correlation ID to the request's.
6. `4000-MAIN-PROCESS` takes `EXEC CICS SYNCPOINT`, which commits the get and the put together, then gets the next message.
7. `8000-TERMINATION` closes the open queues and returns.

```mermaid
sequenceDiagram
    participant C as MQ client
    participant IQ as Input queue (from trigger)
    participant P as CODATE01 or COACCT01
    participant A as VSAM ACCTDAT
    participant RQ as CARD.DEMO.REPLY.DATE or .ACCT
    participant EQ as CARD.DEMO.ERROR
    C->>IQ: PUT request
    IQ-->>P: MQ trigger starts CDRD or CDRA
    P->>IQ: MQGET under syncpoint
    P->>A: READ by account ID (COACCT01, INQA only)
    P->>RQ: MQPUT reply with request MsgId and CorrelId
    P->>P: EXEC CICS SYNCPOINT
    P-->>EQ: MQPUT error record on failure
```

### Queues

| Program | Input queue | Reply queue | Error queue |
|:--|:--|:--|:--|
| `CODATE01` | From the trigger message (`MQTM-QNAME`) | `CARD.DEMO.REPLY.DATE` | `CARD.DEMO.ERROR` |
| `COACCT01` | From the trigger message (`MQTM-QNAME`) | `CARD.DEMO.REPLY.ACCT` | `CARD.DEMO.ERROR` |

Each program saves the request's `MQMD-REPLYTOQ` in `SAVE-REPLY2Q`, but never uses it: replies always go to the hardcoded queue.

### Message formats

Request (both programs read the first 15 bytes):

| Bytes | Field | Content |
|:--|:--|:--|
| 1-4 | `WS-FUNC` | `INQA` for an account inquiry; ignored by `CODATE01` |
| 5-15 | `WS-KEY` | Account ID, 11 digits; ignored by `CODATE01` |

`CODATE01` reply: `SYSTEM DATE : ` followed by the date from `FORMATTIME MMDDYYYY DATESEP('-')`, then `SYSTEM TIME : ` followed by `TIME ... TIMESEP`. Every request gets the same kind of reply regardless of its content.

`COACCT01` reply, when `WS-FUNC = 'INQA'`, `WS-KEY > 0` and the account exists: `WS-ACCT-RESPONSE` with the labels `ACCOUNT ID : `, `ACCOUNT STATUS : `, `BALANCE : `, `CREDIT LIMIT : `, `CASH LIMIT : `, `OPEN DATE : `, `EXPR DATE : `, `REIS DATE : `, `CREDIT BAL : `, `DEBIT BAL : ` and `GROUP ID : `, each followed by the corresponding field of `app/cpy/CVACT01Y.cpy`. The amounts are unedited `S9(10)V99` display fields, so they carry no decimal point and have an overpunched sign. Other cases:

| Case | Reply or action |
|:--|:--|
| Account not found (`NOTFND`) | `INVALID REQUEST PARAMETERS ACCT ID : <key>` |
| Function not `INQA` or key zero | `INVALID REQUEST PARAMETERS ACCT ID : <key>FUNCTION : <func>` |
| Other READ response | Error record `ERROR WHILE READING ACCTFILE` to `CARD.DEMO.ERROR`, then termination |

### Differences from the README

`app/app-vsam-mq/README.md` describes CDRD and CDRA as the requesters, with "a listener program" answering, queues `CARDDEMO.REQUEST.QUEUE` and `CARDDEMO.RESPONSE.QUEUE`, and request records with a 4-byte type and 8-byte request ID. The code differs:

- `CODATE01` and `COACCT01` are the listeners. Neither sends a request or displays anything.
- The queue names in the code are `CARD.DEMO.REPLY.DATE`, `CARD.DEMO.REPLY.ACCT` and `CARD.DEMO.ERROR`; the input queue is whatever queue triggered the transaction.
- There is no request ID field; the program correlates by copying the request's message ID and correlation ID to the reply.
- The README's `MQCONN` and `MQQUEUE` definitions are not in `app/app-vsam-mq/csd/CRDDEMOM.csd`, which only holds the two programs, the two transactions and the `LIBRARY`.

The CSD describes both programs as `DESCRIPTION(LIST CARDS)`, which matches neither.

## Integration points

- **VSAM:** `COACCT01` reads file `ACCTDAT` with the base account layout `app/cpy/CVACT01Y.cpy`. See [Account and customer](records--account-and-customer) and [VSAM data stores](systems--vsam-data-stores).
- **CICS:** the transactions are defined in group `CARDDEMO` alongside the base resources; there is no menu entry. See [Online CICS layer](systems--online-cics).
- **IBM MQ:** the MQ copybooks (`CMQGMOV`, `CMQPMOV`, `CMQMDV`, `CMQODV`, `CMQV`, `CMQTML`) come with MQ and are not in the repository. Setting up the trigger (initiation queue, process definition naming CDRD or CDRA) is not covered by any file in the repository.

## Entry points for modification

- **New inquiry function:** add a `WHEN` on `WS-FUNC` in `4000-PROCESS-REQUEST-REPLY` of `app/app-vsam-mq/cbl/COACCT01.cbl`, and a reply layout next to `WS-ACCT-RESPONSE`.
- **Reply to the requester's queue:** use `SAVE-REPLY2Q` instead of the literal `REPLY-QUEUE-NAME` set after `RETRIEVE` in `1000-CONTROL`, and open the output queue per message.
- **Formatted amounts:** move the `S9(10)V99` fields to edited pictures before building the reply.

## Key source files

| File | Purpose |
|:--|:--|
| `app/app-vsam-mq/cbl/CODATE01.cbl` | CDRD: system date and time reply |
| `app/app-vsam-mq/cbl/COACCT01.cbl` | CDRA: account inquiry reply from ACCTDAT |
| `app/app-vsam-mq/csd/CRDDEMOM.csd` | CICS programs, transactions and load library |
| `app/app-vsam-mq/README.md` | Installation steps and the intended message formats |
| `app/cpy/CVACT01Y.cpy` | Account record layout used by `COACCT01` |
