# Systems

Active contributors: Sanjay Rao, Arunkumar Selvam, Abhijit Kshirsagar, vikas020487, factory-senura-jayatunge

CardDemo has two groups of systems. The mainframe systems (CICS online layer, batch cycle, VSAM data) are the application itself. The workstation systems (local toolchain, linter, docs automation, CI) exist only on the `agent-readiness-tooling` branch and let you build, run, test and check the batch half of the application without a mainframe.

## Purpose

Use this section when you need to know how a layer of the application works as a whole, rather than how one business feature behaves. Feature behavior lives in [Features](features). Field-level record layouts live in [Records](records).

## How the systems relate

```mermaid
graph LR
  User["3270 user"] --> CICS["Online CICS layer"]
  CICS --> VSAM["VSAM data stores"]
  CICS -->|"TDQ JOBS submits TRANREPT"| Batch["Batch cycle"]
  Batch --> VSAM
  Sched["CA7 / Control-M"] --> Batch
  Data["app/data/ASCII"] --> Tool["Local toolchain"]
  Tool -->|"compiles and runs batch COBOL"| Batch
  Lint["COBOL linter"] -->|"checks sources"| CICS
  Lint --> Batch
  Docs["Docs automation"] -->|"docs/inventory.md"| CICS
  CI["CI and release"] --> Tool
  CI --> Lint
  CI --> Docs
```

The online layer and the batch cycle share the same VSAM clusters, which is why the batch cycle closes the CICS files before it rewrites them and opens them again at the end. The local toolchain emulates the batch side only; nothing on a workstation runs the CICS programs.

## Pages

| Page | Summary |
|:--|:--|
| [Online CICS layer](systems--online-cics) | The 17 core pseudo-conversational CICS programs, the shared commarea `app/cpy/COCOM01Y.cpy`, BMS mapsets in `app/bms/`, symbolic maps in `app/cpy-bms/`, and the CICS resource definitions in `app/csd/CARDDEMO.CSD`. Includes a walkthrough of the sign-on program `app/cbl/COSGN00C.cbl`. |
| [Batch cycle](systems--batch-cycle) | The 38 JCL jobs in `app/jcl/`, the procedures `app/proc/REPROC.prc` and `app/proc/TRANREPT.prc`, GDG bases, the initialization and full batch sequences, CLOSEFIL/OPENFIL, the CA7 and Control-M schedules in `app/scheduler/`, and the legacy FTP driver scripts. |
| [VSAM data stores](systems--vsam-data-stores) | Every dataset: organization (KSDS, AIX, sequential, GDG), key, record length, copybook, CICS FILE name and load job, plus the difference between the ASCII and EBCDIC sample data in `app/data/`. |
| [Local toolchain](systems--local-toolchain) | `tools/carddemo.py` and the manifest `tools/batch-programs.toml`: GnuCOBOL build, LE and assembler shims, the PARMRUN driver, and the JCL job emulation used by `make run-batch` and the tests. |
| [COBOL linter](systems--cobol-linter) | `scripts/cobol_lint.py` and `scripts/lint.sh`: format, naming, module-boundary, sensitive-display and complexity rules, the shrink-only baseline `cobol-lint-baseline.json`, and the cobc syntax check. |
| [Docs automation](systems--docs-automation) | `scripts/gen_inventory.py`, which generates `docs/inventory.md`, and `scripts/check_agents_md.py`, which checks the commands and paths in `AGENTS.md` and the skills. |
| [CI and release](systems--ci-and-release) | The workflows in `.github/workflows/`: lint, docs-check, build-and-test in the dev container image, tagged releases with `make package`, label sync and the AGENTS.md check. |

## Related pages

- [Architecture](overview--architecture) for the application-level picture.
- [Optional modules](optional-modules) for the DB2, IMS and MQ extensions, which add their own CICS programs, CSD files and batch jobs.
- [Operations](operations) for the runbooks that cover the batch cycle and CICS files on a mainframe.
- [Deployment](deployment) for installing the application on a mainframe.
