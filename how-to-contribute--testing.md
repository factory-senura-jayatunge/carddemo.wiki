# Testing

CardDemo's tests run the compiled batch programs on scratch copies of the sample data and compare their output with values that `tests/oracle.py` computes on its own from the copybooks. `tests/run_tests.py` runs them in parallel, in random order, and measures paragraph coverage from a `-ftrace` build; a full run fails below 85%.

## Layout

```text
tests/
  run_tests.py          runner: discovery, build, parallel run, retries, results, coverage
  test-config.toml      naming rules, retries, shuffle, timeout, coverage minimum
  support.py            CardDemoTestCase and build helpers
  oracle.py             independent model of record layouts and business rules
  paracov.py            paragraph coverage from -ftrace output
  unit/                 tool, manifest and subroutine tests (98 test methods)
    cobol/              COBOL test drivers (*_test.cbl)
  integration/          whole-job tests (16 test methods)
scripts/tests/
  test_cobol_lint.py    the linter's own tests (45), run by make lint
```

## Running tests

| Command | Runs | Coverage minimum |
|:--|:--|:--|
| `make test` | both suites | enforced, unless `TEST_ARGS` filters |
| `make coverage` | both suites, then prints the path of `build/test-results/coverage.json` | enforced, unless filtered |
| `make test-unit` | `--suite unit --coverage-min 0` | never |
| `make test-integration` | `--suite integration --coverage-min 0` | never |
| `make test-integration TEST_ARGS="-k posttran"` | tests whose id contains `posttran` | never |
| `python3 tests/run_tests.py --suite unit --coverage-min 0` | the runner directly | never |

The runner's options (`tests/run_tests.py:185-196`): `--suite unit|integration|all`, `-j/--jobs` (workers, default one per CPU), `--retries`, `--seed`, `--coverage-min`, `--fail-on-flaky`, `-k TEXT` (substring of the test id, such as `tests.integration.test_posttran.PostTranTest.test_...`) and `--results DIR`.

A measured full run of the snapshot on a 10-core Mac: 114 tests with 10 workers in 3.2 seconds of test time, 4.7 seconds for the whole `make test` including the trace build.

```text
running 114 tests (unit, integration) with 10 workers, seed 182141, retries 2
...
TESTS: 114 run, 113 passed, 1 failed, 0 skipped, 0 flaky in 3.2s (seed 182141)
COVERAGE: 189/215 program entries+paragraphs = 87.9% (minimum 85.0%) OK; 13/14 programs exercised
```

The one failure in that run is `tests.unit.test_changelog.CollectTest.test_runs_against_this_repository`, which calls `git tag` on the repository and fails when the tree is not a Git checkout (the snapshot is an export). In a clone it passes.

## How the runner works

```mermaid
graph TD
    A["tests/test-config.toml"] --> B["run_tests.py: naming checks"]
    B --> C["carddemo.build trace + support.build_drivers"]
    C --> D["discover unit and integration"]
    D --> E["filter -k, shuffle with seed"]
    E --> F["ThreadPoolExecutor: run_case with retries"]
    F --> G["trace files in temp dir"]
    G --> H["paracov: coverage report"]
    F --> I["junit.xml, timings.json, flaky.json"]
    H --> J["coverage.json, summary.json"]
```

1. **Naming checks.** `naming_violations` and `discover` (`tests/run_tests.py:58-99`) fail the run when a module in `tests/unit` or `tests/integration` does not match `test_*.py`, a class does not end in `Test`, a method does not start with `test_`, or a `.cbl` file under `tests/` is not at `*/cobol/*_test.cbl`. The only helper module allowed in a suite directory is `__init__.py`.
2. **Build.** It builds the `trace` variant (`build/trace`, programs compiled with `-ftrace`) and the COBOL drivers into `build/trace/tests/`. A build error exits with code 2.
3. **Order.** Tests are shuffled with a seed. The seed is printed; `CARDDEMO_TEST_SEED=<seed> make test` or `--seed` repeats the order.
4. **Parallel run.** Each test method runs in a thread pool. `run_once` builds a fresh instance of the test class for every attempt, and every `CardDemoTestCase` works in its own temporary directory, so tests share no files.
5. **Retries and flaky tests.** A failing test runs up to `retries + 1` times (default 2 retries). A test that fails and then passes is reported as `FLAKY` with the first failure's traceback, recorded in `flaky.json` and marked in the JUnit XML. It does not fail the run unless `--fail-on-flaky` or `CARDDEMO_FAIL_ON_FLAKY=1` is set. The `add-batch-test` skill says to fix flaky tests rather than raise the retries.
6. **Timeouts.** Every COBOL program run has a limit of `program_timeout_seconds` (120, overridden by `CARDDEMO_TEST_TIMEOUT`). A run that exceeds it raises `subprocess.TimeoutExpired`, which fails the test.
7. **Coverage.** Each program run writes its own trace file into a temporary directory (`WorkDir.add_trace_env` in `tools/carddemo.py:487-498`; libcob truncates `COB_TRACE_FILE` at program start, so runs cannot share one). After the run `paracov` turns them into the coverage report.
8. **Verdict.** The exit code is 0 only when nothing failed, there were no naming or inventory problems, coverage passed (or was not enforced), at least one test ran, and no flaky test was found under `--fail-on-flaky`.

### Results files

All under `build/test-results/` (or `--results`):

| File | Contents |
|:--|:--|
| `junit.xml` | One `testsuite` per module, one `testcase` per method with time and `attempts`, `flaky` and `suite` properties |
| `timings.json` | Seed, workers, build and wall seconds, per-test seconds, status and attempts |
| `flaky.json` | Each flaky test with its attempt statuses |
| `coverage.json` | Totals and, per program, units, covered, percent and the `missed` paragraph names |
| `summary.json` | Counts, coverage percent and units, minimum, whether it was enforced, wall seconds |

CI turns these into the job summary with `tools/ci_summary.py` (see [CI and release](systems--ci-and-release)).

## Configuration

`tests/test-config.toml` has three tables:

| Table | Key | Value |
|:--|:--|:--|
| `[naming]` | `python_module_pattern`, `class_suffix`, `method_prefix` | `test_*.py`, `Test`, `test_` |
| | `cobol_driver_glob` | `*/cobol/*_test.cbl` |
| | `suites`, `helpers` | `["unit", "integration"]`, `["__init__.py"]` |
| `[run]` | `retries`, `shuffle`, `program_timeout_seconds` | `2`, `true`, `120` |
| `[coverage]` | `min_percent` | `85` |

Environment variables override them (also settable in `.env`): `CARDDEMO_TEST_JOBS` (0 means one worker per CPU), `CARDDEMO_TEST_RETRIES`, `CARDDEMO_TEST_SEED` (0 means a new seed), `CARDDEMO_TEST_TIMEOUT`, `CARDDEMO_COVERAGE_MIN`, `CARDDEMO_FAIL_ON_FLAKY`. The business date matters too: the tests' expected values assume `CARDDEMO_BUSINESS_DATE` is the default 2022-07-06.

## Paragraph coverage

GnuCOBOL has no line coverage. `tests/paracov.py` measures paragraphs instead:

- `paragraphs(source)` reads each program's PROCEDURE DIVISION in fixed format and collects every label in area A (paragraphs and sections), skipping comment lines.
- `inventory` adds one `(entry)` unit per program, so a program counts as exercised even if it has no paragraphs.
- `reached(trace_files)` parses lines like `Program-Id:  CBACT02C         Paragraph: 1000-CARDFILE-GET-NEXT   Line:  92` and ignores labels cobc generates itself (`L$n`).
- `report` gives covered, total and `missed` per program. A traced name missing from the inventory is listed under `unknown_trace_names`, which the runner reports as an inventory error.

Coverage is measured over every `[[program]]` in `tools/batch-programs.toml`. The minimum applies only to a full run; a run filtered with `-k` or `--suite` prints `not enforced (filtered run)` (`coverage_verdict` in `tests/run_tests.py:203-219`). Measured coverage is 87.9% (189 of 215 units): every built program is at 100% except CBSTM03A at 0 of 26, because it reads z/OS control blocks and never runs locally.

## Writing tests

### support.py

`tests/support.py` provides `CardDemoTestCase`, a `unittest.TestCase` with a private temporary directory and these helpers:

| Helper | Use |
|:--|:--|
| `self.run_job("POSTTRAN")` | Runs a job from `JOBS` in `tools/carddemo.py` and the jobs it depends on; returns `(work, results)` |
| `self.new_work(name)` | A fresh `carddemo.WorkDir` in the test's temp directory, with the trace file and timeout set |
| `work.load_ksds(dataset, records)`, `work.unload_ksds(dataset)` | Replace or read an indexed dataset |
| `self.run_program(program, dd, work, stdin, parm)` | Runs one built program with explicit DD paths and no job definition; modules go through `PARMRUN` |
| `self.run_driver(stem, stdin)` | Runs a COBOL test driver; `END` is appended to stdin |
| `self.assert_rc(result, rc)` | Fails with the program's SYSOUT in the message |

`tests/integration/test_abends.py` shows `run_program`: it points each program's first input DD at a missing file and expects return code 16, `FILE STATUS IS: NNNN0035`, `ABENDING PROGRAM` and `CEE3ABD: USER ABEND U0999` on stderr.

### The oracle

`tests/oracle.py` models the data without reading the programs or `tools/carddemo.py`. It parses the copybooks in `app/cpy` into field offsets (`parse_copybook`), decodes zoned decimals with the mainframe overpunch convention (`zoned`, `to_zoned`), unpacks COMP-3 (`unpack_comp3`), builds and patches records (`build_record`, `set_fields`, `records_of`, `sample`, `keyed`) and models business rules: `expected_posting` for POSTTRAN's validation and reject codes and `expected_tcatbal` for category balances, with `cobol_store` truncating values the way a COBOL MOVE into a PIC does. `tests/unit/test_oracle.py` tests those storage rules.

The rule in `AGENTS.md` is that integration tests compare program output with values the oracle computes, never with output captured from the program. A test written from captured output would pass on a bug.

### COBOL drivers

Subroutines and shims have no job, so `tests/unit/cobol/` holds small COBOL programs that read one request per SYSIN line, call the routine and print the result:

| Driver | Tests | Used by |
|:--|:--|:--|
| `tests/unit/cobol/cbstm03b_test.cbl` | `app/cbl/CBSTM03B.CBL` requests (operation codes O, C, R, K, W, Z, as CBSTM03A builds them) | `tests/unit/test_cbstm03b.py` |
| `tests/unit/cobol/ceedays_test.cbl` | the CEEDAYS shim (Lilian day and feedback token) | `tests/unit/test_date_routines.py` |
| `tests/unit/cobol/cobdatft_test.cbl` | the COBDATFT shim with an 80-byte `CODATECN-REC` | `tests/unit/test_date_routines.py` |
| `tests/unit/cobol/csutldtc_test.cbl` | `app/cbl/CSUTLDTC.cbl` date validation | `tests/unit/test_date_routines.py` |

`support.build_drivers` compiles them with the manifest's `cobc_flags` and copybook directories, and rebuilds one only when its source is newer than the executable.

### What exists

| File | Covers |
|:--|:--|
| `tests/integration/test_posttran.py` | POSTTRAN against `oracle.expected_posting` |
| `tests/integration/test_intcalc.py` | INTCALC through PARMRUN after a POSTTRAN cycle |
| `tests/integration/test_tranrept.py` | TRANREPT report for the posted day |
| `tests/integration/test_export_import.py` | CBEXPORT then CBIMPORT round trip, unknown record to ERROUT |
| `tests/integration/test_reader_jobs.py` | READACCT, READCARD, READXREF, READCUST and TRANVALD |
| `tests/integration/test_abends.py` | Missing-input abends for every program |
| `tests/integration/test_waitstep.py` | WAITSTEP with the MVSWAIT stand-in |
| `tests/unit/test_manifest.py` | Every COBOL source is classified; manifest matches the JCL and programs |
| `tests/unit/test_carddemo_tool.py`, `test_parmrun.py` | `tools/carddemo.py` and the PARMRUN driver |
| `tests/unit/test_check_tool.py`, `test_ci_summary.py`, `test_changelog.py`, `test_package_release.py`, `test_run_tests.py` | The helpers in `tools/` and the runner itself |
| `tests/unit/test_check_agents_md.py`, `test_workflows.py`, `test_dev_environment.py` | AGENTS.md checker, pinned workflow actions, dev container consistency |

The linter's tests are separate: `make lint` runs `python3 -m unittest discover -s scripts/tests` after the lint itself (45 tests, about 5 seconds). There is no direct test for `scripts/gen_inventory.py`; `make docs-check` exercises it.

## Adding a batch test

The `add-batch-test` skill (`.factory/skills/add-batch-test/SKILL.md`) is the procedure:

1. Run `make coverage` and read the `missed` lists in `build/test-results/coverage.json`.
2. Find the job's test file (`grep -rl '"CBIMPORT"' tests/integration`) or add `tests/integration/test_<job>.py`.
3. Write the test on `CardDemoTestCase`, deriving expected values from the copybook or the rule.
4. Run only it: `make test-integration TEST_ARGS="-k <text>"`.
5. Run `make coverage` and confirm the targeted paragraphs left `missed` and the total did not drop.
6. Finish with `make check`.

A new program also needs a `[[program]]` entry in `tools/batch-programs.toml` (coverage counts it from then on), and a new job a `Job(...)` in `JOBS` in `tools/carddemo.py`. See [Build and manifest](systems--local-toolchain--build-and-manifest) and [Job emulation](systems--local-toolchain--job-emulation). For failures, see [Debugging](how-to-contribute--debugging).
