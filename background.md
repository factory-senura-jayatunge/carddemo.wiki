# Background

CardDemo exists to give mainframe migration and modernization tools a realistic target, and this fork adds a workstation toolchain so that part of it can be built and tested without a mainframe. This section explains why the code looks the way it does and where it tends to bite.

## Sub-pages

| Page | What it covers |
|:--|:--|
| [Design decisions](background--design-decisions) | Choices visible in the code and docs, from pseudo-conversational CICS to the pinned business date, with the evidence for each |
| [Pitfalls](background--pitfalls) | Behaviour that surprises contributors in the online programs, batch jobs, data and tooling, and how to avoid it |

The [cleanup opportunities](cleanup-opportunities) page lists dead code, lint debt and documentation drift that could be removed.

## A sample for modernization tooling

The `README.md` describes CardDemo as a mainframe application "designed to test and showcase AWS and partner technology for mainframe migration and modernization use-cases", covering discovery, migration, performance testing and service enablement. It also says the code "intentionally incorporates various coding styles and patterns to exercise analysis, transformation, and migration tooling". That intent explains a lot of what follows: older programs use descriptive paragraph names while newer ones use numbered `NNNN-NAME` paragraphs, `app/cbl/CBSTM03A.CBL` uses `ALTER` and `GO TO`, and the three optional modules under `app/app-*/` bring in DB2, IMS DB and MQ so tools meet those technologies too (see [optional modules](optional-modules)).

The repository also ships two runtime archives for AWS Mainframe Modernization: `samples/m2/mf/CardDemo_runtime.zip` for the Micro Focus runtime and `samples/m2/unikix/UniKix_CardDemo_runtime_v1.zip` for UniKix. The [lore](lore) page dates them, and [deployment](deployment) covers how the application is installed on a mainframe.

## Why the agent-readiness tooling exists

On `main`, nothing in the repository can be compiled or run without a z/OS system with CICS, VSAM and the compile procedures in `samples/proc/`. The `agent-readiness-tooling` branch (commit b5e0139) adds a local path for the part that does not need those subsystems. `AGENTS.md` ("What runs locally, and what does not") draws the line:

| Category | What it means |
|:--|:--|
| Built and run | Batch programs with no CICS, DB2, IMS or MQ, compiled by GnuCOBOL 3.2 with `-std=ibm -fsign=EBCDIC -ftab-width=4` from `tools/batch-programs.toml` |
| Built, not run | `app/cbl/CBSTM03A.CBL`, which reads z/OS control blocks from address 0; its subprogram `app/cbl/CBSTM03B.CBL` is tested directly |
| Not built | Online CICS programs and every program in the optional modules; the linter checks them, and its syntax check reports them as skipped |
| Replaced by shims | The LE services CEE3ABD and CEEDAYS and the assembler routines COBDATFT and MVSWAIT, as COBOL stand-ins in `tools/shims/` |
| Emulated JCL | Jobs are defined in `tools/carddemo.py` with the DD names from their JCL; JCL itself is never executed |

With that line drawn, the branch adds the pieces a contributor or an AI agent needs to change batch code with confidence: a build and job runner (`tools/carddemo.py`, see [local toolchain](systems--local-toolchain)), tests with an independent oracle and paragraph coverage (`tests/`), a COBOL and JCL linter (`scripts/cobol_lint.py`, see [COBOL linter](systems--cobol-linter)), a generated `docs/inventory.md` (see [docs automation](systems--docs-automation)), and CI that runs all of it (`.github/workflows/ci.yml`, see [CI and release](systems--ci-and-release)). A single gate, `make check`, runs lint, the docs check, the AGENTS.md check, the build and the tests.

The tests that came with the tooling also found defects in ten batch programs, which the same commit fixed; the [lore](lore) page lists examples. Online and optional-module code got no such check, so the [pitfalls](background--pitfalls) page has more online findings than batch ones.
