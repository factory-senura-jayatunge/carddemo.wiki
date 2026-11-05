# Operations

Operating CardDemo on a mainframe means running the batch cycle around the CICS region, handing VSAM files between CICS and batch, reviewing the daily rejects and, with the authorization module, purging old authorizations. Four runbooks in `docs/runbooks/` cover these tasks; this page says when to use each one, what it tells you to do, and which code it is based on.

The runbooks are written for z/OS. Locally, `make run-batch PROGRAM=<job>` runs a job on fresh sample data and needs none of them (see the `.factory/skills/run-batch-job` skill and [Job emulation](systems--local-toolchain--job-emulation)).

## Which runbook

```mermaid
graph TD
  S["Something went wrong"] --> Q1{"A cycle job abended or failed?"}
  Q1 -->|"POSTTRAN, INTCALC, TRANBKP, COMBTRAN, CREASTMT, TRANIDX"| R1["batch-cycle-restart.md"]
  Q1 -->|"open error, file status 93, DELETE in use"| R2["cics-vsam-files.md"]
  S --> Q2{"POSTTRAN ended with RC 4?"}
  Q2 --> R3["daily-rejects.md"]
  S --> Q3{"CBPAUP0J ran or failed?"}
  Q3 --> R4["authorization-purge.md"]
  S --> Q4{"Online NOTOPEN or DISABLED after batch?"}
  Q4 --> R2
```

| Runbook | Use it when |
|:--|:--|
| `docs/runbooks/batch-cycle-restart.md` | A job in the POSTTRAN, INTCALC, TRANBKP, COMBTRAN, CREASTMT, TRANIDX sequence fails. |
| `docs/runbooks/cics-vsam-files.md` | Batch cannot open or delete a VSAM file, or online transactions fail after batch. |
| `docs/runbooks/daily-rejects.md` | POSTTRAN ends with return code 4, or `DALYREJS` needs review. |
| `docs/runbooks/authorization-purge.md` | Running or recovering `CBPAUP0J` in the optional IMS/DB2/MQ module. |

The index is `docs/runbooks/README.md`. The runbooks live in the repository, next to the code they describe.

## Facts every runbook relies on

From `docs/runbooks/README.md`, checked against the code:

- **Abends.** The base batch programs end through `9999-ABEND-PROGRAM`, which calls `CEE3ABD` with code 999, so the job log shows user abend `U0999`. Just before it, SYSOUT has the failing operation (for example `ERROR OPENING ACCOUNT MASTER FILE`) and `FILE STATUS IS: NNNN`.
- **No checkpoint or restart.** `app/cbl/CBTRN02C.cbl` (POSTTRAN) and `app/cbl/CBACT04C.cbl` (INTCALC) update VSAM in place and take no checkpoints. Restarting means restoring the files first, never resubmitting on top of a partial run.
- **GDGs.** `app/jcl/DEFGDGB.jcl` and `app/jcl/DALYREJS.jcl` define bases with `LIMIT(5) SCRATCH`. A generation is cataloged when its step ends without an abend, even with a non-zero return code.
- **Region name.** CLOSEFIL, OPENFIL and the file refresh jobs send CEMT commands to region `CICSAWSA` through SDSF.
- **Schedulers.** `app/scheduler/CardDemo.ca7` and `app/scheduler/CardDemo.controlm` hold the same jobs for CA7 and Control-M. Their chains are listed on [Batch cycle](systems--batch-cycle#schedulers).

## Batch cycle failure and restart

`docs/runbooks/batch-cycle-restart.md` gives the cycle order (CLOSEFIL, data refresh, POSTTRAN, INTCALC, TRANBKP, COMBTRAN, CREASTMT, TRANIDX, OPENFIL), what each job reads and writes, and a symptom table per job.

One-time prerequisites it lists, which show up as JCL errors rather than abends:

- `DEFGDGB` and `DALYREJS` have run. The README's initialization table omits `DALYREJS`.
- `TRANSACT.VSAM.KSDS` is empty when POSTTRAN starts, because `CBTRN02C` opens it `OUTPUT` and the cluster has no `REUSE`. TRANBKP empties it.
- INTCALC's `PARM` is the prefix of every interest transaction ID, so set it to the cycle date each run.
- Volumes `AWSHJ1` and `TSU023` exist at your site.

Restart procedure, in short:

1. From the job log, note the step, return or abend code, and the `ERROR ...` and `FILE STATUS IS:` lines. Hold downstream jobs. List the GDGs and write down the absolute generation names.
2. **POSTTRAN** failing at open changes nothing; fix and resubmit. Failing after records were processed leaves `ACCTDATA` and `TCATBALF` updated and `TRANSACT` partly written: restore both masters (rerun ACCTFILE and TCATBALF for demo data, or restore your own backups), rerun TRANBKP to empty `TRANSACT`, fix the cause and resubmit.
3. **INTCALC** failing part way leaves interest on some balances while `SYSTRAN(+1)` is deleted. Restore `ACCTDATA` to its post-POSTTRAN state before resubmitting; CardDemo has no job that backs it up, so the runbook suggests adding an IDCAMS `REPRO` between POSTTRAN and INTCALC.
4. **TRANBKP**: `STEP05` has no `COND`, so a non-abending backup failure still deletes the cluster. Do not run COMBTRAN; redefine `TRANSACT` and `REPRO` the last good backup.
5. **COMBTRAN**: a SORT failure changes nothing. A REPRO failure needs `TRANSACT` deleted and redefined in a separate IDCAMS job. Rerunning TRANBKP would back up the partial file and shift `TRANSACT.BKUP(0)`.
6. **CREASTMT** can be rerun from the top. **TRANIDX** needs the AIX deleted before a rerun.
7. Finish with OPENFIL, release the held jobs and record the generations.

The runbook's "Known defect: last account" section describes open issue #64, where INTCALC never rewrote the last account in `TCATBALF`. On the `agent-readiness-tooling` branch this is fixed: `app/cbl/CBACT04C.cbl` performs `1050-UPDATE-ACCOUNT` once more after the read loop when at least one record was processed (lines 221-222). The section is stale on that branch and still applies to `main`. See [Interest calculation](features--interest-calculation).

## VSAM files left open by CICS

CICS and batch share the clusters (`SHAREOPTIONS(2 3)`), so a batch job cannot update, delete or redefine a file CICS has open. `docs/runbooks/cics-vsam-files.md` covers:

- **Coverage of CLOSEFIL and OPENFIL.** They close and open `TRANSACT`, `CCXREF`, `ACCTDAT`, `CXACAIX` and `USRSEC` with `/F CICSAWSA,'CEMT SET FIL(...) CLO'` (or `OPE`). `CARDDAT`, `CARDAIX` and `CUSTDAT` are handled only by their own load jobs (CARDFILE, CUSTFILE).
- **Symptoms.** `ERROR OPENING ...` with file status 93 then U0999; an IDCAMS `DELETE` failing because the cluster is in use, followed by a duplicate-name `DEFINE`; online `NOTOPEN` or `DISABLED` after the cycle.
- **Diagnosis.** `CEMT INQUIRE FILE(*)`, the `CMDOUT` and `ISFOUT` sysouts of CLOSEFIL or OPENFIL, a wrong region name, missing SDSF `MODIFY` authority, or a task still using the file.
- **Fix.** `CEMT SET FILE(...) CLOSED` before batch and `OPEN ENABLED` after, or resubmit the job, then sign on with CC00 and open Account View (CAVW) to confirm.
- **Prevention.** Keep CLOSEFIL first and OPENFIL last in every chain, and do not run jobs that redefine files while users are signed on.

## Daily transaction rejects

POSTTRAN validates each record of `DALYTRAN.PS` and writes failures to `DALYREJS(+1)`. How the validation works is on [Transaction posting](features--transaction-posting). `docs/runbooks/daily-rejects.md` covers the operational side:

- **Detection.** SYSOUT ends with `TRANSACTIONS PROCESSED :` and `TRANSACTIONS REJECTED  :`. When rejects are above zero, `CBTRN02C` sets return code 4. The posted transactions are complete and the cycle continues.
- **Record format.** `RECFM=F`, `LRECL=430`: the 350-byte `DALYTRAN-RECORD` (`CVTRA06Y`), a 4-digit reason code at bytes 351-354 and a 76-byte description. The record carries the full card number, so treat the file as cardholder data.
- **Reason codes** from `1500-VALIDATE-TRAN`: 100 invalid card number, 101 account not found, 102 over limit, 103 transaction after account expiration. When both 102 and 103 fail, the record carries 103. Code 109 (account rewrite failed) is set after posting and writes no reject.
- **Review.** IDCAMS `PRINT INFILE(REJS) CHARACTER` on `DALYREJS(0)`, and an ICETOOL `OCCUR ... ON(351,4,CH)` count per reason code. Mask card numbers in anything you share.
- **Reprocessing.** Fix the reference data, strip the 80-byte trailer with a SORT `OUTREC FIELDS=(1,350)` into `DALYTRAN.REPROC`, and feed it into the next cycle's POSTTRAN by concatenating it on the `DALYTRAN` DD. Never run POSTTRAN twice in one cycle, because `TRANSACT` is no longer empty. Keep the `DALYTRAN-ID` values.
- **Escalation.** Many 100 or 101 rejects after a fresh load mean the shipped sample files disagree.

With the shipped sample data, POSTTRAN processes 300 transactions, posts 262 and rejects 38, all with reason 102, and ends with return code 4. The local run (`make run-batch PROGRAM=POSTTRAN`) shows the same counts, as stated in `README.md`.

## Expired authorization purge

`docs/runbooks/authorization-purge.md` applies only with the [pending authorizations module](optional-modules--authorization-ims-db2-mq). `app/app-authorization-ims-db2-mq/jcl/CBPAUP0J.jcl` runs `CBPAUP0C` as an IMS BMP (`PARM='BMP,CBPAUP0C,PSBPAUTB'`) against database `DBPAUTP0`. In the CA7 schedule, CLOSEFIL triggers `CBPAUP0J`, which triggers POSTTRAN.

Points to act on:

- **Placeholder library.** Replace the `XXXXXXXX.PROD.LOADLIB` `STEPLIB` before the first run.
- **Parameters.** SYSIN has expiry days (columns 1-2), checkpoint frequency (4-8), checkpoint display frequency (10-14) and a debug flag (16). The shipped expiry `00` deletes every pending authorization, and debug `Y` writes a line per read and delete. Set something like `05,00100,00010,N` before running against data you care about.
- **Known behaviour.** The summary-delete test checks the approved count twice and never the declined count, adjusted counts are never written back, and the age is a difference of `YYDDD` values, so authorizations from late December look old on 1 January.
- **Checking a run.** The job ends with four `#` count lines (summaries read and deleted, details read and deleted). Return code 0 means it completed.
- **Failures.** On an IMS error the program displays the call and status, sets return code 16 and ends with `GOBACK`, not an abend. IMS then commits every delete made so far, so a rerun is safe. Make sure the scheduler treats 16 as a failure.

## Batch schedule

The jobs run in the order on [Batch cycle](systems--batch-cycle#full-batch-sequence). The two scheduler files wrap every chain in CLOSEFIL and OPENFIL. The Control-M folders group them by frequency: a daily transaction backup, weekly transaction type and disclosure group refreshes, and a monthly interest calculation. Every job there has `TIMETO="23:00"` and `MAXRERUN="5"`. Before rerunning POSTTRAN or INTCALC from the scheduler, restore the files as described above; neither program detects that it already ran.

## Related pages

- [Deployment](deployment) for installation and the data load jobs.
- [Security](security) for handling the reject file, statements and exports.
- [Debugging](how-to-contribute--debugging) for reading SYSOUT and return codes in local runs.

## Key source files

| File | Purpose |
|:--|:--|
| `docs/runbooks/README.md` | Runbook index and shared facts. |
| `docs/runbooks/batch-cycle-restart.md` | Cycle order, per-job failure symptoms and restart steps. |
| `docs/runbooks/cics-vsam-files.md` | Closing and opening CICS files around batch. |
| `docs/runbooks/daily-rejects.md` | Reading and reprocessing `DALYREJS`. |
| `docs/runbooks/authorization-purge.md` | Running and recovering `CBPAUP0J`. |
| `app/jcl/CLOSEFIL.jcl`, `app/jcl/OPENFIL.jcl` | SDSF CEMT close and open of the CICS files. |
| `app/cbl/CBTRN02C.cbl` | POSTTRAN, the source of rejects and return code 4. |
| `app/cbl/CBACT04C.cbl` | INTCALC. |
| `app/app-authorization-ims-db2-mq/cbl/CBPAUP0C.cbl` | Expired authorization purge. |
| `app/scheduler/CardDemo.ca7`, `app/scheduler/CardDemo.controlm` | Schedules. |
