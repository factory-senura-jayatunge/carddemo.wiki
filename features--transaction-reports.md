# Transaction reports

The transaction report has an online half and a batch half. The CICS program `CORPT00C` (transaction `CR00`) works out a date range, builds a job stream in memory and writes it to the extra-partition transient data queue `JOBS`, which feeds the JES internal reader. The submitted job runs the `TRANREPT` procedure, whose last step `CBTRN03C` prints the transaction detail report with account, page and grand totals.

Active contributors: Abhijit Kshirsagar, Arunkumar Selvam, Sanjay Rao, factory-senura-jayatunge

## Purpose

- Let a user request a monthly, yearly or custom-range report from the main menu (option 9, `app/cpy/COMEN02Y.cpy`).
- Submit the batch job from CICS without operator involvement.
- Produce a 133-byte print file listing each transaction in the range, grouped by card, with type and category descriptions.

## Directory layout

```text
app/
  cbl/
    CORPT00C.cbl     report request screen (CR00), writes JCL to TDQ JOBS
    CBTRN03C.cbl     report program (STEP10R)
    CSUTLDTC.cbl     date validation used for custom ranges
  bms/CORPT00.bms    report request mapset (map CORPT0A)
  cpy/CVTRA07Y.cpy   report header, detail and total line layouts
  jcl/TRANREPT.jcl   stand-alone job with fixed dates
  proc/TRANREPT.prc  cataloged procedure used by the online request
  proc/REPROC.prc    REPRO unload procedure called by step STEP01R
  csd/CARDDEMO.CSD   TDQUEUE(JOBS), TRANSACTION(CR00)
tools/carddemo.py                  local emulation of the TRANREPT job
tests/integration/test_tranrept.py integration test against the oracle
```

## Key abstractions

| Name | File | Description |
|:--|:--|:--|
| `JOB-DATA` | `app/cbl/CORPT00C.cbl` | In-storage job stream: a JOB card `TRNRPT00`, `JCLLIB ORDER=('AWS.M2.CARDDEMO.PROC')`, `EXEC PROC=TRANREPT`, an override of `STEP05R.SYMNAMES` with the start and end dates, an in-stream `STEP10R.DATEPARM`, and a closing `/*EOF`. |
| `SUBMIT-JOB-TO-INTRDR` | `app/cbl/CORPT00C.cbl` | Checks the Confirm field and writes the job lines one at a time. |
| `WIRTE-JOBSUB-TDQ` | `app/cbl/CORPT00C.cbl` | `EXEC CICS WRITEQ TD QUEUE('JOBS')` of one 80-byte line. The paragraph name is spelled this way in the source. |
| `TDQUEUE(JOBS)` | `app/csd/CARDDEMO.CSD` | Extra-partition, output, 80-byte fixed records, `DDNAME(INREADER)`, description "SUBMIT JOBS FROM CICS". |
| `TRANREPT` procedure | `app/proc/TRANREPT.prc` | Steps `STEP01R` (REPRO unload), `STEP05R` (SORT and filter), `STEP10R` (`CBTRN03C`). |
| `REPORT-NAME-HEADER`, `TRANSACTION-DETAIL-REPORT`, `REPORT-*-TOTALS` | `app/cpy/CVTRA07Y.cpy` | Report line layouts. |
| `pre_tranrept` | `tools/carddemo.py` | Python stand-in for the REPRO and SORT steps in local runs. |

## How it works

```mermaid
graph TD
    U["User at CR00 screen"] --> R["CORPT00C"]
    R -->|"CALL for custom dates"| D["CSUTLDTC"]
    R -->|"WRITEQ TD, 80-byte lines"| Q["TDQ JOBS (DD INREADER)"]
    Q --> J["JES internal reader"]
    J --> P["TRANREPT.prc"]
    P --> S1["STEP01R REPRO TRANSACT to BKUP(+1)"]
    S1 --> S2["STEP05R SORT by card, filter proc date"]
    S2 --> S3["STEP10R CBTRN03C"]
    S3 --> O["TRANREPT(+1) report, LRECL 133"]
```

### Online request (CR00)

The screen has three choices: Monthly, Yearly and Custom. `PROCESS-ENTER-KEY` in `app/cbl/CORPT00C.cbl` takes the first one that is filled in:

| Choice | Start date | End date |
|:--|:--|:--|
| Monthly | first day of the current month | last day of the current month, computed as the first of next month minus one day with `FUNCTION INTEGER-OF-DATE` and `DATE-OF-INTEGER` |
| Yearly | January 1 of the current year | December 31 of the current year |
| Custom | entered month, day and year | entered month, day and year |

"Current" is `FUNCTION CURRENT-DATE` in the CICS region. For a custom range each of the six fields must be filled in, is normalized with `FUNCTION NUMVAL-C`, and is range-checked (month up to 12, day up to 31, year numeric). Both dates are then passed to `CSUTLDTC` with the format `YYYY-MM-DD`; as in [Online transactions](features--online-transactions), a non-zero severity is an error unless the message number is `2513`. The program does not check that the start date is before the end date. With no choice made the message is "Select a report type to print report...".

`SUBMIT-JOB-TO-INTRDR` requires confirmation. A blank Confirm field gives "Please confirm to print the ... report...", `N` clears the screen, and any value other than `Y` or `N` is rejected. On `Y` the program loops over `JOB-LINES`, writing each 80-byte line to the queue `JOBS` and stopping after the line that is `/*EOF` or blank, so the `/*EOF` line itself is also written. A `WRITEQ TD` failure shows "Unable to Write TDQ (JOBS)...". On success the screen shows "Monthly report submitted for printing ..." (or Yearly, Custom).

The dates are placed twice in the job stream: as `PARM-START-DATE` and `PARM-END-DATE` symbols for the SORT `INCLUDE`, and as a `DATEPARM` record (`start end`, separated by one space) for `CBTRN03C`.

The queue definition in `app/csd/CARDDEMO.CSD` names the DD `INREADER`. The CICS region's startup JCL, which is not in this repository, has to point that DD at the JES internal reader for the job to be submitted. The jobs `app/jcl/INTRDRJ1.JCL` and `app/jcl/INTRDRJ2.JCL` show the same internal-reader technique from batch with `SYSOUT=(A,INTRDR)` (see [File utilities](features--file-utilities)).

### Batch job (TRANREPT)

`app/proc/TRANREPT.prc` runs three steps:

1. **STEP01R** calls the `REPROC` procedure to unload the TRANSACT KSDS (`AWS.M2.CARDDEMO.TRANSACT.VSAM.KSDS`) to the generation data group `AWS.M2.CARDDEMO.TRANSACT.BKUP(+1)`, LRECL 350.
2. **STEP05R** sorts the backup by `TRAN-CARD-NUM` (position 263, length 16) and keeps records whose `TRAN-PROC-DT` (position 305, length 10) is between `PARM-START-DATE` and `PARM-END-DATE`. Output goes to `AWS.M2.CARDDEMO.TRANSACT.DALY(+1)`.
3. **STEP10R** runs `CBTRN03C` with DD names `TRANFILE` (the sorted file), `CARDXREF`, `TRANTYPE`, `TRANCATG`, `DATEPARM` and output `TRANREPT` (`AWS.M2.CARDDEMO.TRANREPT(+1)`, LRECL 133).

`app/jcl/TRANREPT.jcl` is a stand-alone version with the same steps written inline and the dates fixed at `2022-01-01` to `2022-07-06`. In that member both the REPRO step and the SORT step are named `STEP05R`, and `DATEPARM` points at the cataloged data set `AWS.M2.CARDDEMO.DATEPARM` instead of in-stream data. The batch scheduling of this job is covered in [Batch cycle](systems--batch-cycle).

### Report program (CBTRN03C)

`app/cbl/CBTRN03C.cbl` opens its six files, reads the single `DATEPARM` record into `WS-START-DATE` and `WS-END-DATE`, and loops over `TRANFILE`:

- For each record it displays the record on SYSOUT, then looks up the card in `CARDXREF` (to get `XREF-ACCT-ID`), the type in `TRANTYPE` and the type plus category in `TRANCATG`. A missing key in any of the three files abends the program through `9999-ABEND-PROGRAM`, which calls `CEE3ABD`.
- When the card number changes it writes an "Account Total" line for the previous group. The groups follow the card number even though the line is labeled per account.
- Every 20 lines (`WS-PAGE-SIZE`, counted with `FUNCTION MOD` over a line counter that includes header lines) it writes a "Page Total" line and repeats the headers.
- At end of file it writes the last account total, the last page total and a "Grand Total". The grand total is the sum of the page totals.

The detail line from `TRANSACTION-DETAIL-REPORT` in `app/cpy/CVTRA07Y.cpy` holds transaction ID, account ID, type code and description (15 characters), category code and description (29 characters), source and an edited amount `-ZZZ,ZZZ,ZZZ.ZZ`. The first header line reads `DALYREPT`, "Daily Transaction Report" and "Date Range: start to end".

The program repeats the date filter itself (`TRAN-PROC-TS (1:10)` against the DATEPARM dates). For an out-of-range record the `ELSE` branch uses `NEXT SENTENCE`, whose target is the period after the main `END-PERFORM`. Because STEP05R has already removed out-of-range records, this branch is not reached in the normal job flow; a caller that passes an unfiltered file to `CBTRN03C` should not rely on it.

### Local runs

The online half cannot run on a workstation. The batch half can: `make run-batch PROGRAM=TRANREPT` (or `python3 tools/carddemo.py run TRANREPT`) runs POSTTRAN first to build TRANSACT, then `pre_tranrept` in `tools/carddemo.py` unloads the KSDS, keeps records with a processing date between `REPORT_START` (`2022-01-01`) and `REPORT_END` (`2022-07-06`), sorts them by the card number bytes and writes `TRANSACT.DALY.ps`. `DATEPARM` is supplied in-line as `2022-01-01 2022-07-06`, the dates from `app/jcl/TRANREPT.jcl`. The default business date 2022-07-06 keeps the POSTTRAN timestamps inside that window. See [Local toolchain](systems--local-toolchain).

`tests/integration/test_tranrept.py` runs the job and checks the report against `tests/oracle.py`: the header line, every detail line (ID, account, type and category descriptions, source, amount), one account total per card group that matches the sum of its details, page totals that add up to the grand total, and the grand total itself.

## Integration points

- **Input files.** TRANSACT (written by [transaction posting](features--transaction-posting) and by the online [add transaction](features--online-transactions) and [bill payment](features--bill-payment) functions), CARDXREF, TRANTYPE and TRANCATG. Layouts are on [Transactions](records--transactions), [Card and cross-reference](records--card-and-xref) and [Reference data](records--reference-data).
- **CICS resources.** Transaction `CR00`, program `CORPT00C`, mapset `CORPT00` and the queue `JOBS` in `app/csd/CARDDEMO.CSD` ([Online CICS layer](systems--online-cics)).
- **Data set names.** The procedure library `AWS.M2.CARDDEMO.PROC` and load library `AWS.M2.CARDDEMO.LOADLIB` are hard-coded in `JOB-DATA` and the procedure. Changing the high-level qualifier means editing `app/cbl/CORPT00C.cbl` as well as the JCL (see [Deployment](deployment)).

## Entry points for modification

- **New report period.** Add a field to `app/bms/CORPT00.bms` and a `WHEN` branch in `PROCESS-ENTER-KEY` that sets `WS-START-DATE`, `WS-END-DATE` and the `PARM-*` fields, then performs `SUBMIT-JOB-TO-INTRDR`.
- **Job stream changes.** Edit the `FILLER` lines of `JOB-DATA` in `app/cbl/CORPT00C.cbl`. Step names in the overrides (`STEP05R.SYMNAMES`, `STEP10R.DATEPARM`) must match `app/proc/TRANREPT.prc`.
- **Report layout.** Edit `app/cpy/CVTRA07Y.cpy` and the paragraphs `1100-WRITE-TRANSACTION-REPORT` to `1120-WRITE-DETAIL` in `app/cbl/CBTRN03C.cbl`. Update the column offsets in `tests/integration/test_tranrept.py` in the same change, and run `make test-integration TEST_ARGS="-k tranrept"`.
- **Local date window.** `REPORT_START` and `REPORT_END` in `tools/carddemo.py` mirror the JCL. If you change the business date outside that window, the report has no detail lines, and the test expects exactly that.

## Key source files

| File | Purpose |
|:--|:--|
| `app/cbl/CORPT00C.cbl` | Report request screen and job submission through TDQ `JOBS`. |
| `app/cbl/CBTRN03C.cbl` | Transaction detail report program. |
| `app/cpy/CVTRA07Y.cpy` | Report line layouts. |
| `app/proc/TRANREPT.prc` | Procedure run by the online request. |
| `app/jcl/TRANREPT.jcl` | Stand-alone job with fixed dates. |
| `app/proc/REPROC.prc` | REPRO unload procedure used by the first step. |
| `app/csd/CARDDEMO.CSD` | `TDQUEUE(JOBS)` and `TRANSACTION(CR00)`. |
| `tools/carddemo.py` | `pre_tranrept`, `REPORT_START`, `REPORT_END` and the `TRANREPT` job definition. |
| `tests/integration/test_tranrept.py` | Integration test for the report. |
