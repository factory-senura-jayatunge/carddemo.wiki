# Debugging

When a batch job fails locally, the evidence is in four places: the job's work directory under `build/run/<JOB>`, the SYSOUT the runner prints, the return code, and (if you build with `-ftrace`) a paragraph trace. This page shows how to read each one and lists the errors contributors hit most often. Examples were produced by running the snapshot on macOS with GnuCOBOL 3.2.0.

## Where a run leaves its files

`make run-batch PROGRAM=POSTTRAN` (or `python3 tools/carddemo.py run POSTTRAN`) clears and recreates `build/run/POSTTRAN`, loads the sample data and runs the job. After a run the directory holds one file per DD:

```text
build/run/POSTTRAN/
  .carddemo-work           marker: "scratch data for tools/carddemo.py; safe to delete"
  ACCTDATA.ksds            input/updated indexed datasets (Berkeley DB)
  CARDXREF.ksds            (CARDXREF.ksds.1 is the Berkeley DB file for its alternate key)
  TCATBALF.ksds
  TRANSACT.ksds            new KSDS created by the step
  DALYTRAN.ps              input, fixed-length records, no newlines
  POSTTRAN.DALYREJS.ps     new FB output: <JOB>.<DD>.ps
```

Naming rules (`WorkDir.dataset_path` and `resolve_dd` in `tools/carddemo.py:430-522`): datasets from the manifest are `<DATASET>.ksds` or `<DATASET>.ps`; outputs a step creates are `<JOB>.<DD>.ps`; inline `DD *` input is `<JOB>.<DD>.in`. Chained jobs share the directory, so after `make run-batch PROGRAM=TRANREPT` you also find POSTTRAN's files.

There is no SYSOUT file. The runner captures the program's stdout and stderr and prints them between `---- <JOB> / <PROGRAM> SYSOUT ----` and the return-code line. Redirect the command's output if you need to keep it.

The runner refuses to clear a non-empty directory that lacks `.carddemo-work` (`<path> exists and is not a CardDemo work directory; refusing to clear it`), so `--workdir` must be empty or one it created. See [Job emulation](systems--local-toolchain--job-emulation) for the DD kinds.

## Reading the output

A real POSTTRAN run on the sample data (50 `TCATBAL record not found ... Creating.` lines trimmed):

```text
== job POSTTRAN: program CBTRN02C (JCL app/jcl/POSTTRAN.jcl) - RC=4 when any transaction is rejected
== work directory .../build/run/POSTTRAN

---- POSTTRAN / CBTRN02C SYSOUT ----
START OF EXECUTION OF PROGRAM CBTRN02C
TCATBAL record not found for key : 00000000020030001.. Creating.
...
TRANSACTIONS PROCESSED :000000300
TRANSACTIONS REJECTED  :000000038
END OF EXECUTION OF PROGRAM CBTRN02C
---- POSTTRAN / CBTRN02C RETURN-CODE 4 (max accepted 4) in 0.07s ----
  TRANFILE     262 records  TRANSACT.ksds
  DALYREJS      38 records  POSTTRAN.DALYREJS.ps
  reject reason 0102 OVERLIMIT TRANSACTION: 38

RESULT OK: CBTRN02C RETURN-CODE=4
```

The reject summary line is specific to POSTTRAN (`summarize_posttran`); the reason codes are explained in [Transaction posting](features--transaction-posting).

## Return codes

Each `Job` has a `max_rc` (default 0). A step is OK when `0 <= rc <= max_rc` (`step_ok`, `tools/carddemo.py:758-759`). POSTTRAN has `max_rc=4` because CBTRN02C sets 4 whenever it rejects a transaction; every other job must end with 0.

| What you see | Meaning |
|:--|:--|
| `RETURN-CODE 0` / `RESULT OK` | Normal end |
| `RETURN-CODE 4 (max accepted 4)` on POSTTRAN | Some transactions rejected; read `POSTTRAN.DALYREJS.ps` |
| `RETURN-CODE 16` | The program called CEE3ABD (an abend, see below) |
| negative code and `<PROGRAM> was killed by signal N` | The process died on a signal (for example a crash in the runtime) |
| `RESULT FAILED` with fewer steps than expected | A prerequisite job failed, so `run_chain` stopped before the job you asked for |

The `run` command exits 0 on `RESULT OK`; on failure it exits with the last step's return code if that is between 1 and 255, otherwise 1. Setup errors (`CardDemoError`) print `error: ...` and exit 2.

## Abends

The batch programs end abnormally by calling the LE service CEE3ABD, usually from a `9999-ABEND-PROGRAM` paragraph after `9910-DISPLAY-IO-STATUS` has printed the file status. Locally, `tools/shims/CEE3ABD.cbl` stands in for it: there is no abend under GnuCOBOL, so it writes `CEE3ABD: USER ABEND U<code>` to stderr, sets `RETURN-CODE` to 16 and stops the run unit. It accepts the call with or without arguments. See [Shims and drivers](systems--local-toolchain--shims-and-drivers).

A CBACT02C run with its input missing, run directly against the release build:

```text
$ COB_LIBRARY_PATH=build/release/lib DD_CARDFILE=/tmp/missing.dat build/release/bin/CBACT02C
START OF EXECUTION OF PROGRAM CBACT02C
ERROR OPENING CARDFILE
FILE STATUS IS: NNNN0035
ABENDING PROGRAM
CEE3ABD: USER ABEND U0999
rc=16
```

U0999 comes from `MOVE 999 TO ABCODE` in `9999-ABEND-PROGRAM` (`app/cbl/CBACT02C.cbl:154-158`). `tests/integration/test_abends.py` asserts the same output for every program that reads a dataset.

### FILE STATUS from 9910-DISPLAY-IO-STATUS

`9910-DISPLAY-IO-STATUS` (for example `app/cbl/CBACT02C.cbl:161-174`) prints the two-byte FILE STATUS as `FILE STATUS IS: NNNNxxxx`:

- A normal numeric status `ab` prints as `NNNN00ab`, for example `NNNN0035`.
- When the status is not numeric or its first byte is `9` (implementor-defined), it prints the first byte, then the second byte as a binary number in three digits, for example `NNNN9nnn`.

The statuses you will meet most often are standard COBOL ones: `35` (file not found at OPEN, usually a missing or wrong `DD_` path), `23` (record not found on a keyed READ), `22` (duplicate key on WRITE), `10` (end of file) and `39` (file attributes do not match the program's SELECT/FD, for example a KSDS built with a different key). The programs also keep their own result in `APPL-RESULT` (8 before each operation, then 0 ok, 16 end of file, 12 error) and abend when it is neither 0 nor 16.

## Tracing paragraphs with -ftrace

`make build-trace` compiles every program with `-ftrace` into `build/trace`. The release build has no trace code, and `make run-batch` always uses the release build, so to trace a job run it through the runner's `WorkDir` with the trace variant:

```sh
make build-trace
python3 - <<'EOF'
import sys
from pathlib import Path
sys.path.insert(0, "tools")
import carddemo
work = carddemo.WorkDir.fresh(Path("/tmp/readcard-trace"), variant="trace",
                              trace_file=Path("/tmp/readcard.trace"))
print("rc", work.run_job(carddemo.JOBS["READCARD"]).rc)
EOF
```

Each program run writes its own file, named from the `trace_file` stem with a run number (`/tmp/readcard-1.trace`):

```text
Source: '.../app/cbl/CBACT02C.cbl'
Program-Id:  CBACT02C
Program-Id:  CBACT02C             Entry: CBACT02C                        Line:     71
Program-Id:  CBACT02C         Paragraph: 0000-CARDFILE-OPEN              Line:    118
Program-Id:  CBACT02C         Paragraph: 1000-CARDFILE-GET-NEXT          Line:     92
```

Under the hood `add_trace_env` sets `COB_SET_TRACE=Y` and `COB_TRACE_FILE`; you can set them yourself when running a `build/trace/bin` program directly, with `COB_LIBRARY_PATH=build/trace/lib` and one `DD_<name>` variable per file. The same trace lines feed the paragraph coverage in [Testing](how-to-contribute--testing#paragraph-coverage).

## Inspecting datasets

`.ps` files are fixed-length records with no newlines; split them by the LRECL that `make jobs` shows (`carddemo.read_fixed(path, lrecl)`). Variable-length outputs such as READACCT's `VBRCFILE` use GnuCOBOL's 4-byte record header (`read_vb`).

`.ksds` files are Berkeley DB files and cannot be read directly. The build generates one load/unload utility per indexed dataset (`build/release/tools/repro-<dataset>`, from `tools/templates/repro.cbl.in`, an IDCAMS REPRO stand-in), and `WorkDir.unload_ksds` drives it. The `run-batch-job` skill (`.factory/skills/run-batch-job/SKILL.md`) has a complete script; the short form, from the repository root:

```sh
python3 - <<'EOF'
import sys
from pathlib import Path
sys.path.insert(0, "tools")
import carddemo
work = carddemo.WorkDir(Path("build/run/POSTTRAN").resolve())
trans = work.unload_ksds("TRANSACT")
print(len(trans), "records, first id", trans[0][:16].decode())
EOF
```

Pass an absolute path to `WorkDir` (hence `.resolve()`): with a relative path the unload fails with FILE STATUS 35. Field offsets come from the copybooks named in the program's `COPY` statements, for example `app/cpy/CVTRA05Y.cpy` for TRANSACT (see [Transactions](records--transactions)). `tests/oracle.py` can decode them with `parse_copybook` and `records_of`.

## Common errors

### Toolchain errors

| Message | Cause and fix |
|:--|:--|
| `cobc not found on PATH; install GnuCOBOL 3.2` | Install GnuCOBOL 3.2, set `COBC` in `.env`, or use the dev container |
| `GnuCOBOL 3.2.x required, found ...` | Another cobc version is first on `PATH`; point `COBC` at a 3.2 build |
| `this cobc build has no INDEXED file handler (need BDB, LMDB or VBISAM)` | cobc was built without an indexed handler; the KSDS files need one. Debian's `gnucobol3` uses Berkeley DB |
| `Python 3.11+ required, found ...` | `tomllib` needs 3.11; set `PYTHON` in `.env` |
| `.../bin/<PROGRAM> is not built; run make build` | You ran `tools/carddemo.py run --no-build` before building |
| `CBSTM03A builds but cannot run locally: ...` | CBSTM03A reads z/OS control blocks; test `CBSTM03B` instead |
| `no job for 'X'; choose one of: ...` | Not a job or program name from `make jobs` |
| `FAILED <unit> (<source>):` then `N of M compile(s) failed` | cobc errors, printed in full on stderr |

### Wrong numbers: overpunch signs and -fsign=EBCDIC

The ASCII sample data keeps the mainframe zoned-decimal overpunch signs: the last digit of a signed field is `{` for +0, `A` to `I` for +1 to +9, `}` for -0 and `J` to `R` for -1 to -9. GnuCOBOL's ASCII default expects `p` to `y` instead and would misread every signed amount, so `cobc_flags` in `tools/batch-programs.toml` include `-fsign=EBCDIC`. If you compile a program by hand, use the same flags, or balances and amounts come out wrong without any error.

### Tabs and -ftab-width=4

`app/cpy/CUSTREC.cpy` contains tab characters. At cobc's default tab width of 8 its PICTURE clauses run past column 72; at width 4 they fit, so the build and the lint syntax check both use `-ftab-width=4`. Never add tabs to new lines: the `tab-character` lint rule flags them, and `python3 scripts/cobol_lint.py fix FILE` replaces them.

### CR line endings

Sources must use LF. The `crlf-line-ending` lint rule is an error because CRLF breaks the upload and compile on the mainframe; `cobol_lint.py fix` converts it. The sample data loader is lenient: `read_text_records` strips a trailing CR from each line of the `app/data/ASCII` files. A sample line longer than the dataset's LRECL fails with `<file>:<line>: record is N bytes, LRECL is M`, and a fixed-length file whose size is not a multiple of its LRECL fails with `size N is not a multiple of LRECL M` when read.

### Business date

Programs stamp records with `FUNCTION CURRENT-DATE`, which the runner pins to 2022-07-06 through `COB_CURRENT_DATE`. TRANREPT selects transactions processed between 2022-01-01 and 2022-07-06, so with `CARDDEMO_BUSINESS_DATE=now` the report and several test expectations change. Unset it before comparing with the tests.

## Lint failures

`scripts/lint.sh` and `python3 scripts/cobol_lint.py check` exit 0 when there are no new findings, 1 when there are new findings, and 2 for a configuration error or a missing cobc. Findings print as `path:line: severity [rule-id] message`. Programs with `EXEC CICS`, `EXEC SQL` or `EXEC DLI` are listed as `skipped` by the syntax check, never as passed. To see everything, including baselined findings, run `scripts/lint.sh --no-baseline`. The fix procedure is in the `fix-lint-finding` skill; the rules are in [COBOL linter](systems--cobol-linter).

## When make check fails

`tools/check.py` prints one summary line per step with its status (`ok`, `FAILED` or `not run`), time and detail (the `TESTS:` and `COVERAGE:` lines for the test step). Rerun only the failing target (`make lint`, `make docs-check`, `make agents-md-check`, `make build`, `make test`) to iterate, then rerun `make check`. Test failures are covered in [Testing](how-to-contribute--testing).
