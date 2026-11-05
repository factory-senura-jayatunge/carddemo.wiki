# Job emulation

`tools/carddemo.py run` stands in for JCL: each runnable job is a Python `Job` with the DD names from its JCL, and the runner turns every DD into a file in a scratch directory and passes it to the program through a `DD_<name>` environment variable. This page covers the job table, how datasets are prepared, chaining, return codes and the business date.

Active contributors: factory-senura-jayatunge

Part of [Local toolchain](systems--local-toolchain). For the mainframe job stream these jobs come from, see [Batch cycle](systems--batch-cycle).

## Job table

`JOBS` in `tools/carddemo.py:631-691` defines 11 jobs. `make jobs` prints the same information.

| Job | Program | JCL | Special settings |
|:--|:--|:--|:--|
| READACCT | CBACT01C | `app/jcl/READACCT.jcl` | Outputs OUTFILE (FB 107), ARRYFILE (FB 110), VBRCFILE (VB 84) |
| READCARD | CBACT02C | `app/jcl/READCARD.jcl` | CARDFILE only |
| READXREF | CBACT03C | `app/jcl/READXREF.jcl` | XREFFILE only |
| READCUST | CBCUS01C | `app/jcl/READCUST.jcl` | CUSTFILE only |
| POSTTRAN | CBTRN02C | `app/jcl/POSTTRAN.jcl` | `max_rc=4`; TRANFILE is a new KSDS (TRANSACT); DALYREJS is new FB 430 |
| TRANVALD | CBTRN01C | none | DDs taken from the program's `SELECT` clauses |
| INTCALC | CBACT04C | `app/jcl/INTCALC.jcl` | `parm="2022071800"`; TRANSACT is new FB 350 |
| TRANREPT | CBTRN03C | `app/jcl/TRANREPT.jcl` | `after=POSTTRAN`; `pre=pre_tranrept`; inline DATEPARM; TRANREPT is new FB 133 |
| CBEXPORT | CBEXPORT | `app/jcl/CBEXPORT.jcl` | `after=POSTTRAN`; EXPFILE is a new KSDS (EXPORT) |
| CBIMPORT | CBIMPORT | `app/jcl/CBIMPORT.jcl` | `after=CBEXPORT`; six new FB outputs |
| WAITSTEP | COBSWAIT | `app/jcl/WAITSTEP.jcl` | `sysin="00000050"` (0.5 s); the JCL uses `00003600` (36 s) |

What each job computes is covered in [Transaction posting](features--transaction-posting), [Interest calculation](features--interest-calculation), [Transaction reports](features--transaction-reports), [Data export and import](features--data-export-import) and [File utilities](features--file-utilities).

`find_job` accepts a job name or a program name, case-insensitively. A program name must map to exactly one job.

## DD kinds

A `DD` (`tools/carddemo.py:373-379`) has one of five shapes, resolved by `WorkDir.resolve_dd` (`tools/carddemo.py:500-522`):

| DD shape | File in the work directory | Behaviour |
|:--|:--|:--|
| `DD(dataset=X)` | `X.ksds` or `X.ps` | Input. Loaded from sample data on first use, or reused if an earlier job in the chain left it. |
| `DD(dataset=X, new="KSDS")` | `X.ksds` | Indexed output. Any existing `X.ksds*` files are deleted first. |
| `DD(new="FB"\|"VB", lrecl=N)` | `<JOB>.<DD>.ps` | Sequential output, deleted before the run. |
| `DD(file=F)` | `F` | A file a pre-step wrote. Missing file is an error. |
| `DD(inline=TEXT, lrecl=N)` | `<JOB>.<DD>.in` | `DD *` data written as fixed records (default LRECL 80). |

`.ps` files are fixed-length records with no newlines. `.ksds` files are Berkeley DB indexed files that only the generated `repro-<dataset>` utilities or the programs can read.

## Running one job

```mermaid
sequenceDiagram
    participant R as carddemo.py run
    participant W as WorkDir
    participant U as repro-NAME utility
    participant P as CardDemo program
    R->>W: fresh(build/run/JOB)
    W->>W: run_chain (after= jobs first)
    W->>W: pre step, if any
    W->>U: LOAD sample records into NAME.ksds
    W->>P: run with DD_* and COB_CURRENT_DATE
    P-->>W: return code, SYSOUT
    W->>U: UNLOAD new KSDS outputs to count records
    W-->>R: StepResult list
```

1. **Scratch directory.** `WorkDir.fresh` (`tools/carddemo.py:418-427`) uses `--workdir` or `build/run/<JOB>`. It deletes and recreates the directory and writes a `.carddemo-work` marker. It refuses to clear a non-empty directory that lacks the marker, so `--workdir` must be empty or one the runner created.
2. **Sample data.** `ensure_dataset` reads the dataset's `source` from `CARDDEMO_DATA_DIR` (default `app/data/ASCII`), drops empty lines and trailing carriage returns, pads each line to the LRECL and fails if a line is longer. Sequential datasets are written as fixed records; indexed ones go through `load_ksds`, which writes a temporary `.NAME.load.ps` and runs `repro-<name> LOAD` with `DD_LSFILE` and `DD_KSFILE` set. This replaces the IDCAMS DEFINE and REPRO steps of the data load JCL.
3. **Environment.** `base_env` copies the caller's environment without any `DD_*`, `COB_TRACE*` or `COB_SET_TRACE` variables, sets `COB_LIBRARY_PATH` to the variant's `lib/` and sets `COB_CURRENT_DATE` from the business date. `run_job` then adds `DD_<ddname>=<path>` for every DD and, for traced test runs, a new `COB_TRACE_FILE` per program run because libcob truncates the trace file when a program starts.
4. **Command.** An executable runs as `build/release/bin/<PROGRAM>`. A module runs as `bin/PARMRUN <PROGRAM> <parm>` (see [Shims and drivers](systems--local-toolchain--shims-and-drivers)). `sysin` is fed on stdin. The working directory is the scratch directory, and an optional per-run timeout applies (used by the tests).
5. **Outputs.** FB outputs are counted by dividing the file size by the LRECL, VB outputs by walking GnuCOBOL's 4-byte record headers (`read_vb`), and new KSDS outputs by unloading them.

## Chained jobs and pre-steps

`run_chain` (`tools/carddemo.py:553-561`) runs each `after` job recursively in the same work directory before the requested job, so CBIMPORT runs POSTTRAN, then CBEXPORT, then CBIMPORT. If a prior step fails, the chain stops and the run reports `FAILED`.

`pre_tranrept` (`tools/carddemo.py:621-626`) replaces TRANREPT's REPRO and DFSORT steps: it unloads TRANSACT, keeps records whose processing date (bytes 304-313) falls between `2022-01-01` and `2022-07-06` (the JCL's `PARM-START-DATE` and `PARM-END-DATE`), sorts them by card number (bytes 262-277) and writes `TRANSACT.DALY.ps`. The same dates go into the inline `DATEPARM` DD.

## Return codes and output

`step_ok` accepts `0 <= rc <= max_rc`. `max_rc` is 0 except for POSTTRAN, which ends with RC 4 when any transaction is rejected. A negative return code means the program was killed by a signal. The CEE3ABD shim ends a program with RC 16, which counts as a failure.

For each step `cmd_run` prints the SYSOUT, `RETURN-CODE n (max accepted m)` with the elapsed time, one line per output DD with its record count and file name, then any job summary. The last line is `RESULT OK: <program> RETURN-CODE=<rc>` or `RESULT FAILED: ...`. `SUMMARIES` has one entry: `summarize_posttran` reads `POSTTRAN.DALYREJS.ps` (430-byte records: the 350-byte transaction, a 4-byte reason code at offset 350 and a 76-byte description) and prints a count per reason. On the sample data `.factory/skills/run-batch-job/SKILL.md` shows 300 transactions processed, 38 rejected, 262 records in TRANSACT and the single reason `0102 OVERLIMIT TRANSACTION`.

## Business date

The programs stamp records with `FUNCTION CURRENT-DATE`, and TRANREPT selects a fixed date window, so the runner pins the clock. `business_date_setting` (`tools/carddemo.py:567-583`) converts `CARDDEMO_BUSINESS_DATE` (default `2022-07-06`, the sample data's posting day) from `YYYY-MM-DD[ HH:MM:SS]` to the libcob `COB_CURRENT_DATE` format `YYYY/MM/DD HH:MM:SS`, using 12:00:00 when no time is given. The value `now` leaves the system clock. A `COB_CURRENT_DATE` already set in the environment wins. The test expectations assume the default date.

## Inspecting results

`.factory/skills/run-batch-job/SKILL.md` gives a Python snippet that imports `tools/carddemo.py`, opens `WorkDir(Path("build/run/POSTTRAN").resolve())` and uses `read_fixed` and `unload_ksds`. The path must be absolute; with a relative path the unload fails with FILE STATUS 35. For failed runs see [Debugging](how-to-contribute--debugging).

## Key source files

| File | Purpose |
|:--|:--|
| `tools/carddemo.py` | `DD`, `Job`, `WorkDir`, `JOBS`, `pre_tranrept`, `summarize_posttran`, `cmd_run`, `business_date_setting`. |
| `tools/templates/repro.cbl.in` | Source of the LOAD and UNLOAD utilities used for indexed datasets. |
| `app/data/ASCII/` | Sample data loaded into each work directory. |
| `.factory/skills/run-batch-job/SKILL.md` | Run-and-inspect procedure with expected POSTTRAN output. |
| `tests/unit/test_carddemo_tool.py` | Tests of record handling, work directories, `find_job`, `step_ok`, the business date and the TRANREPT pre-sort. |
