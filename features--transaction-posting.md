# Transaction posting

Active contributors: Sanjay Rao, Arunkumar Selvam, Abhijit Kshirsagar, factory-senura-jayatunge

The POSTTRAN job runs `app/cbl/CBTRN02C.cbl` to post one day of card transactions. Each record in the daily transaction file is checked against the card cross-reference and the account master, then either posted (transaction master, account balances, category balances) or written to the daily rejects file with a reason code. `app/cbl/CBTRN01C.cbl` is an older validation-only program that performs the same lookups and posts nothing.

## Purpose

Posting is the first step of the nightly batch cycle (see [Batch cycle](systems--batch-cycle)). It turns the sequential input `AWS.M2.CARDDEMO.DALYTRAN.PS` into keyed transaction records that the online screens ([Online transactions](features--online-transactions)), the interest job ([Interest calculation](features--interest-calculation)), the transaction report ([Transaction reports](features--transaction-reports)) and the statements ([Statements](features--statements)) read later.

## Directory layout

```
app/
  cbl/
    CBTRN02C.cbl        POSTTRAN program: validate, post, reject
    CBTRN01C.cbl        validation-only variant (no JCL)
  cpy/
    CVTRA06Y.cpy        DALYTRAN-RECORD (daily input, 350 bytes)
    CVTRA05Y.cpy        TRAN-RECORD (transaction master, 350 bytes)
    CVTRA01Y.cpy        TRAN-CAT-BAL-RECORD (category balance, 50 bytes)
    CVACT01Y.cpy        ACCOUNT-RECORD
    CVACT03Y.cpy        CARD-XREF-RECORD
  jcl/
    POSTTRAN.jcl        runs CBTRN02C
    DALYREJS.jcl        defines the DALYREJS GDG base
docs/runbooks/daily-rejects.md
tests/
  integration/test_posttran.py
  oracle.py             expected_posting, expected_tcatbal
```

## Key abstractions

| Name | File path | Description |
|:--|:--|:--|
| `DALYTRAN-RECORD` | `app/cpy/CVTRA06Y.cpy` | Daily input record: id, type and category codes, source, description, amount `S9(09)V99`, merchant fields, card number, origin and processing timestamps. |
| `TRAN-RECORD` | `app/cpy/CVTRA05Y.cpy` | Transaction master record. Same field order and sizes as the daily record. |
| `TRAN-CAT-BAL-RECORD` | `app/cpy/CVTRA01Y.cpy` | Running balance per account, transaction type and category. The 17-byte key is `TRANCAT-ACCT-ID` + `TRANCAT-TYPE-CD` + `TRANCAT-CD`. |
| `REJECT-RECORD` | `app/cbl/CBTRN02C.cbl` | 430 bytes: the 350-byte daily record followed by an 80-byte trailer (`WS-VALIDATION-FAIL-REASON` 4 digits, description 76 characters). |
| `WS-VALIDATION-FAIL-REASON` | `app/cbl/CBTRN02C.cbl` | 0 when the record is valid, otherwise one of the reason codes below. |
| `1500-VALIDATE-TRAN` | `app/cbl/CBTRN02C.cbl` | Runs the cross-reference lookup and, if it passed, the account lookup and checks. The code ends with the comment `ADD MORE VALIDATIONS HERE`. |
| `2000-POST-TRANSACTION` | `app/cbl/CBTRN02C.cbl` | Builds `TRAN-RECORD`, then updates TCATBAL, rewrites the account and writes the transaction. |

### Files and DD names

| DD | Dataset (from `app/jcl/POSTTRAN.jcl`) | Organization and open mode in `CBTRN02C` |
|:--|:--|:--|
| `DALYTRAN` | `AWS.M2.CARDDEMO.DALYTRAN.PS` | Sequential, `OPEN INPUT` |
| `TRANFILE` | `AWS.M2.CARDDEMO.TRANSACT.VSAM.KSDS` | Indexed, random, `OPEN OUTPUT` |
| `XREFFILE` | `AWS.M2.CARDDEMO.CARDXREF.VSAM.KSDS` | Indexed, random by card number, `OPEN INPUT` |
| `DALYREJS` | `AWS.M2.CARDDEMO.DALYREJS(+1)`, `RECFM=F`, `LRECL=430` | Sequential, `OPEN OUTPUT` |
| `ACCTFILE` | `AWS.M2.CARDDEMO.ACCTDATA.VSAM.KSDS` | Indexed, random, `OPEN I-O` |
| `TCATBALF` | `AWS.M2.CARDDEMO.TCATBALF.VSAM.KSDS` | Indexed, random, `OPEN I-O` |

`TRANFILE` is opened `OUTPUT`, so on z/OS the transaction KSDS must be empty when POSTTRAN starts. A second run in the same cycle fails at that open; [Operations](operations) and `docs/runbooks/daily-rejects.md` describe how to feed rejects into the next cycle instead.

## How it works

The main loop in the `PROCEDURE DIVISION` of `app/cbl/CBTRN02C.cbl` opens all six files, reads `DALYTRAN` until status `10`, and for each record resets the reason to 0, runs `1500-VALIDATE-TRAN`, and either posts or rejects.

```mermaid
graph TD
    A["Read DALYTRAN record"] --> B{"Card in XREFFILE?"}
    B -- no --> R100["Reason 100 INVALID CARD NUMBER FOUND"]
    B -- yes --> C{"Account in ACCTFILE?"}
    C -- no --> R101["Reason 101 ACCOUNT RECORD NOT FOUND"]
    C -- yes --> D["Check credit limit, then expiration date"]
    D -- "limit exceeded only" --> R102["Reason 102 OVERLIMIT TRANSACTION"]
    D -- "expired (overrides 102)" --> R103["Reason 103 TRANSACTION RECEIVED AFTER ACCT EXPIRATION"]
    D -- "both pass" --> P1["2700 add amount to TCATBAL (create key if new)"]
    P1 --> P2["2800 update account balances and REWRITE"]
    P2 --> P3["2900 WRITE TRAN-RECORD to TRANFILE"]
    R100 --> W["2500 WRITE 430-byte record to DALYREJS"]
    R101 --> W
    R102 --> W
    R103 --> W
```

### Validation rules

`1500-A-LOOKUP-XREF` reads `XREFFILE` by `DALYTRAN-CARD-NUM`. `1500-B-LOOKUP-ACCT` runs only when the card was found; it reads `ACCTFILE` by `XREF-ACCT-ID` and then runs two checks one after the other:

| Code | Description written | Condition in the code |
|---:|:--|:--|
| 100 | `INVALID CARD NUMBER FOUND` | `READ XREF-FILE` takes `INVALID KEY` |
| 101 | `ACCOUNT RECORD NOT FOUND` | `READ ACCOUNT-FILE` takes `INVALID KEY` |
| 102 | `OVERLIMIT TRANSACTION` | `ACCT-CURR-CYC-CREDIT - ACCT-CURR-CYC-DEBIT + DALYTRAN-AMT` is greater than `ACCT-CREDIT-LIMIT` |
| 103 | `TRANSACTION RECEIVED AFTER ACCT EXPIRATION` | `ACCT-EXPIRAION-DATE` is less than `DALYTRAN-ORIG-TS (1:10)` (a character comparison of `YYYY-MM-DD` strings) |
| 109 | `ACCOUNT RECORD NOT FOUND` | `REWRITE FD-ACCTFILE-REC` takes `INVALID KEY` in `2800-UPDATE-ACCOUNT-REC` |

Details that matter when changing these rules:

- The limit check uses the cycle credit and debit, not `ACCT-CURR-BAL`.
- Checks 102 and 103 both run. If both fail, the second `MOVE` wins and the record carries 103.
- The account's balances are read once per record from the file, so earlier postings on the same account during the run count toward the limit (the account is rewritten after each posting).
- Code 109 is set after the transaction is already accepted. `2000-POST-TRANSACTION` does not test it: TCATBAL has already been updated, the transaction is still written to `TRANFILE`, no reject record is produced and the reject count is not incremented.
- `WS-TEMP-BAL` is `PIC S9(11)V99` on the `agent-readiness-tooling` branch. On `main` it is `S9(09)V99`, which drops high-order digits of a large sum; the comment above `WS_TEMP_BAL_DIGITS` in `tests/oracle.py` records why it was widened.

### Posting

`2000-POST-TRANSACTION` moves spaces to `TRAN-RECORD`, copies every daily field into it, and sets `TRAN-PROC-TS` from `FUNCTION CURRENT-DATE` in the DB2 timestamp format `YYYY-MM-DD-HH.MM.SS.hh0000` (`Z-GET-DB2-FORMAT-TIMESTAMP`). It then performs three steps in this order:

1. `2700-UPDATE-TCATBAL` reads `TCATBALF` by the account id from the cross-reference plus the daily type and category codes. On status `23` it displays `TCATBAL record not found for key : <key>.. Creating.` and `2700-A-CREATE-TCATBAL-REC` writes a new record with the amount as its balance. Otherwise `2700-B-UPDATE-TCATBAL-REC` adds the amount and rewrites.
2. `2800-UPDATE-ACCOUNT-REC` adds the amount to `ACCT-CURR-BAL`, and adds it to `ACCT-CURR-CYC-CREDIT` when it is zero or positive or to `ACCT-CURR-CYC-DEBIT` when it is negative, then rewrites the account.
3. `2900-WRITE-TRANSACTION-FILE` writes the record keyed by `TRAN-ID`, which is the original `DALYTRAN-ID`.

### Rejects and return code

`2500-WRITE-REJECT-REC` writes the original 350 bytes followed by the trailer. The `DALYREJS` job in `app/jcl/DALYREJS.jcl` defines the GDG base `AWS.M2.CARDDEMO.DALYREJS` with `LIMIT(5) SCRATCH`, so five generations are kept. At the end the program displays

```
TRANSACTIONS PROCESSED :nnnnnnnnn
TRANSACTIONS REJECTED  :nnnnnnnnn
```

and sets `RETURN-CODE` to 4 when the reject count is above zero. RC 4 means the posted records are complete and the cycle can continue. Any unexpected file status goes through `9910-DISPLAY-IO-STATUS` and `9999-ABEND-PROGRAM`, which calls `CEE3ABD` with abend code 999.

### Sample result

With the shipped ASCII sample data and the business date 2022-07-06, `make run-batch PROGRAM=POSTTRAN` reads 300 daily transactions, posts 262 and rejects 38, all with reason 102, and ends with RC 4 (README, "Build and run"). `tools/carddemo.py` defines the job with `max_rc=4` and `summarize_posttran` prints the reject counts per reason. The local runner creates `TRANSACT` as a new KSDS for each run; see [Local toolchain](systems--local-toolchain).

## TRANVALD: validation only

`app/cbl/CBTRN01C.cbl` has no JCL in `app/jcl/`. The local runner defines a job named `TRANVALD` for it, with DD names taken from its `SELECT` clauses (`DALYTRAN`, `CUSTFILE`, `XREFFILE`, `CARDFILE`, `ACCTFILE`, `TRANFILE`). It opens every file for input. For each daily record it displays the record, reads the cross-reference (`2000-LOOKUP-XREF`) and, for a known card, the account (`3000-READ-ACCOUNT`). Unknown cards produce `CARD NUMBER ... COULD NOT BE VERIFIED. SKIPPING TRANSACTION ID-...` and missing accounts produce `ACCOUNT ... NOT FOUND`. It writes nothing and always ends with RC 0. `CUSTFILE`, `CARDFILE` and `TRANFILE` are opened and closed but never read.

## Integration points

- Inputs come from the data load jobs and the online screens. Bill payment ([Bill payment](features--bill-payment)) and Add Transaction write directly to the transaction master online; POSTTRAN handles the batch feed.
- The category balances it updates are the input of INTCALC ([Interest calculation](features--interest-calculation)).
- TRANREPT and CBEXPORT run POSTTRAN first in the local runner because they need a populated `TRANSACT`.
- Record layouts: [Transactions](records--transactions), [Account and customer](records--account-and-customer), [Card and cross-reference](records--card-and-xref).
- Reject handling on the mainframe: `docs/runbooks/daily-rejects.md`, summarized in [Operations](operations).

## Entry points for modification

- New validation: add a paragraph after the account lookup in `1500-VALIDATE-TRAN`, set a new code in `WS-VALIDATION-FAIL-REASON` and a description. Add the code to `REASONS` in `tests/integration/test_posttran.py`, to `expected_posting` in `tests/oracle.py`, and to the table in `docs/runbooks/daily-rejects.md`.
- Posting arithmetic: `2800-UPDATE-ACCOUNT-REC` and `2700-*`. Keep `expected_posting` and `expected_tcatbal` in `tests/oracle.py` in step; they model the rules independently and the tests compare against them, never against captured output.
- Error handling for 109: today it is silently ignored. A fix would need to decide whether to roll back the TCATBAL update, which the program cannot do in one unit of work.
- Follow the `add-batch-test` skill and [Testing](how-to-contribute--testing) for any behaviour change.

## Tests

`tests/integration/test_posttran.py` (class `PostTranTest`):

- `test_sample_day_posts_and_rejects_like_the_model` runs the sample day, expects 262 posted and 38 rejected, and checks the RC, both SYSOUT counters, every reject record byte for byte, the set of `TRAN-ID` keys in `TRANSACT`, the first 304 bytes of each transaction, the `TRAN-PROC-TS` format against the business date, the account cycle balances, unchanged account dates, every TCATBAL balance, and the number of `Creating.` messages.
- `test_each_rejection_rule` builds six daily records (valid positive, unknown card, card whose account is missing, expired, over limit, valid negative of type 03) and expects reasons `[100, 101, 103, 102]` with two postings.

`tests/integration/test_reader_jobs.py::test_tranvald_verifies_cards_and_accounts` checks the exact SYSOUT lines of TRANVALD.

## Key source files

| File | Purpose |
|:--|:--|
| `app/cbl/CBTRN02C.cbl` | POSTTRAN: validate, post, reject, RC 4 |
| `app/cbl/CBTRN01C.cbl` | Validation-only variant (local job TRANVALD) |
| `app/jcl/POSTTRAN.jcl` | Job with the six DDs |
| `app/jcl/DALYREJS.jcl` | IDCAMS `DEFINE GENERATIONDATAGROUP` for rejects, `LIMIT(5) SCRATCH` |
| `app/cpy/CVTRA06Y.cpy` | Daily transaction layout |
| `app/cpy/CVTRA05Y.cpy` | Transaction master layout |
| `app/cpy/CVTRA01Y.cpy` | Category balance layout |
| `docs/runbooks/daily-rejects.md` | Reading, counting and reprocessing rejects on z/OS |
| `tests/integration/test_posttran.py` | Integration tests |
| `tests/oracle.py` | `expected_posting`, `expected_tcatbal`, `cobol_store` |
| `tools/carddemo.py` | `POSTTRAN` and `TRANVALD` job definitions, `summarize_posttran` |
