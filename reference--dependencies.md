# Dependencies

CardDemo depends on IBM mainframe products to run, on a small local toolchain to build and test its batch programs off the mainframe, and on six pinned GitHub Actions for CI. Python code uses only the standard library, and there is no package manifest for any language.

## Mainframe runtime

The README lists the core technologies as COBOL, CICS, VSAM, JCL, RACF and assembler, and DB2, IMS DB and MQ as optional. The repository does not state product versions; the IMS library names in the authorization JCL (`OEMPP.IMS.V15R01MB.PROCLIB`, `SDFSRESL.V151`) point at IMS 15.1 on the system the JCL came from.

| Dependency | Needed for | Evidence in the repository |
|:--|:--|:--|
| z/OS with JES2 | Everything: JCL, catalogs, GDGs, internal reader | `app/jcl/`, TDQ `JOBS` on DD `INREADER` in `app/csd/CARDDEMO.CSD`, z/OS control blocks walked by `app/cbl/CBSTM03A.CBL` |
| Enterprise COBOL | All programs (`-std=ibm` is used locally to match it) | `PGM=IGYCRCTL` in `samples/proc/BUILDBAT.prc`, `samples/proc/BUILDONL.prc`, `samples/proc/BLDCIDB2.prc`, `samples/jcl/IMSMQCMP.jcl` |
| Language Environment | `CEE3ABD` abend and `CEEDAYS` date services | `CALL 'CEE3ABD'` in 11 batch programs in `app/cbl/`, `CALL "CEEDAYS"` in `app/cbl/CSUTLDTC.cbl` |
| High Level Assembler and binder | `app/asm/COBDATFT.asm`, `app/asm/MVSWAIT.asm`, BMS maps; link-edit | `PGM=ASMA90` in `samples/proc/BUILDBMS.prc`; `PGM=HEWL` or `IEWL` in the compile procs |
| CICS TS | 17 base online programs and the online parts of all three modules | `app/csd/*.CSD`, CICS translator `DFHECP1$` in `samples/proc/BLDCIDB2.prc` and `samples/jcl/IMSMQCMP.jcl`, `DFHCSDUP` in `app/jcl/CBADMCDJ.jcl`, `SET CICSHLQ=CICSTS` |
| VSAM and IDCAMS | All masters, AIXs, GDG bases, REPRO loads | 63 `PGM=IDCAMS` steps, the most used program in the JCL |
| SDSF | Closing and opening CICS files from batch, NEWCOPY after compiles | `PGM=SDSF` in `app/jcl/CLOSEFIL.jcl`, `app/jcl/OPENFIL.jcl`, `app/jcl/CARDFILE.jcl`, `app/jcl/CUSTFILE.jcl`, `app/jcl/TRANFILE.jcl`, `samples/jcl/BMSCMP.jcl`, `samples/jcl/CICCMP.jcl` |
| SORT (DFSORT or compatible) | Merging and filtering transactions | `PGM=SORT` in `app/jcl/COMBTRAN.jcl`, `app/jcl/CREASTMT.JCL`, `app/jcl/PRTCATBL.jcl`, `app/jcl/TRANREPT.jcl`, `app/proc/TRANREPT.prc`, `samples/jcl/SORTTEST.jcl` |
| IEBGENER, IEFBR14 | Copies and allocations | 16 and 11 steps |
| TSO batch (`IKJEFT01`, `IKJEFT1B`) | DB2 `DSN` commands, RACF commands, TXT2PDF REXX | `app/app-transaction-type-db2/jcl/CREADB21.jcl`, `MNTTRDB2.jcl`, `TRANEXTR.jcl`, `samples/jcl/RACFCMDS.jcl`, `app/jcl/TXT2PDF1.JCL` |
| RACF | Security definitions | `samples/jcl/RACFCMDS.jcl` |
| DB2 for z/OS | Optional authorization and transaction type modules | DB2 precompiler `DSNHPC` in `samples/proc/BLDCIDB2.prc`, subsystem `DAZ1`, plans `CARDDEMO` and `AWS01PLN`, `DSNTIAUL` unload in `TRANEXTR.jcl` |
| IMS DB | Optional authorization module | `PGM=DFSRRC00` in 5 jobs under `app/app-authorization-ims-db2-mq/jcl/`, DBDs and PSBs in `ims/` |
| IBM MQ | Optional authorization and VSAM/MQ modules | `CALL 'MQOPEN'`, `MQGET`, `MQPUT`, `MQCLOSE`; `CMQ*` copybooks listed as external in `cobol-lint.json` |
| z/OS FTP | Demonstration file transfer | `PGM=FTP` in `app/jcl/FTPJCL.JCL` |
| TXT2PDF | Report to PDF demonstration | `app/jcl/TXT2PDF1.JCL`, loaded from `AWS.M2.LBD.TXT2PDF.*` (not in the repository) |
| CA7 or Control-M | Scheduling the batch cycle (optional) | `app/scheduler/CardDemo.ca7` (571 lines), `app/scheduler/CardDemo.controlm` (93 lines) |

Counts of `PGM=` steps cover `app/jcl/`, `app/proc/`, the optional module `jcl/` directories, `samples/jcl/` and `samples/proc/`. Copybooks supplied by these products and not stored here: `DFHAID`, `DFHBMSCA`, `DFHEIBLK`, `DFHCOMMAREA`, `CMQV`, `CMQODV`, `CMQMDV`, `CMQPMOV`, `CMQGMOV`, `CMQTML`, `SQLCA`, `SQLDA` (12, from `external_copybooks` in `cobol-lint.json`).

For AWS Mainframe Modernization, `samples/m2/mf/CardDemo_runtime.zip` (Micro Focus) and `samples/m2/unikix/UniKix_CardDemo_runtime_v1.zip` (UniKix) package the application for those runtimes. See [Deployment](deployment).

## Local toolchain

Three tools, checked by `make check-toolchain` (`tools/carddemo.py check-toolchain`):

| Dependency | Version | Why | Checked by |
|:--|:--|:--|:--|
| GnuCOBOL (`cobc`) | 3.2 exactly (major.minor) | Compiles the 14 batch programs, 4 shims, the PARMRUN driver and the generated KSDS utilities | `cobc_version = "3.2"` in `tools/batch-programs.toml`; fails if `cobc --version` differs |
| GnuCOBOL INDEXED handler | Berkeley DB (BDB, LMDB or VBISAM accepted) | KSDS files are `ORGANIZATION INDEXED` | `check-toolchain` fails with "no INDEXED file handler" otherwise |
| Python | 3.11 or newer | `tomllib` reads the TOML configuration | `python_min = "3.11"` |
| GNU make | any | `Makefile` targets | not version-checked |
| git | any | `tools/changelog.py`, `scripts/check_agents_md.py`, the pre-commit hook | not version-checked |
| Docker | any | Only for the dev container and `tools/ci-run.sh` | not checked |

The Python tools in `tools/`, `tests/` and `scripts/` import only standard library modules (`argparse`, `tomllib`, `subprocess`, `concurrent`, `xml`, `tarfile`, `hashlib` and so on); there is no `requirements.txt` or `pyproject.toml`.

### Dev container image

`.devcontainer/Dockerfile` builds the image that local developers and CI share:

| Item | Value |
|:--|:--|
| Base image | `debian:trixie-20261027-slim@sha256:f6b08b09a05725f9431502d3b5714f5c4576e82c1a84fa1debe0c24a7e0c3ec4` |
| Packages (`tools/apt-packages.txt`, 5) | `gnucobol3=3.2-3` (pinned), `python3`, `make`, `git`, `ca-certificates` |

Debian builds `gnucobol3` with Berkeley DB, which provides the INDEXED support. Setup steps are in [Getting started](overview--getting-started).

## GitHub Actions

Every third-party action is pinned to a full commit SHA with the version in a comment. 6 actions are used 16 times across 4 workflows.

| Action | Pinned SHA | Version | Used in |
|:--|:--|:--|:--|
| `actions/checkout` | `3d3c42e5aac5ba805825da76410c181273ba90b1` | v7.0.1 | all 4 workflows (6 uses) |
| `docker/setup-buildx-action` | `f87e5991a6d7451dcb8d9637bfbc97413f497069` | v4.4.1 | `ci.yml` (2), `release.yml` (1) |
| `docker/build-push-action` | `c3c9e263c25d99ce0380d002d59b67737d91b0dc` | v7.4.0 | `ci.yml` (2), `release.yml` (1) |
| `actions/upload-artifact` | `cf430e030ddbb5b0abf93d22962f4752f3646cd9` | v7.0.2 | `ci.yml`, `release.yml` |
| `actions/download-artifact` | `9000827ccba6bdab643e8b6fd33ac0654aef8333` | v8.0.2 | `release.yml` |
| `crazy-max/ghaction-github-labeler` | `548a7c3603594ec17c819e1239f281a3b801ab4d` | v6.0.0 | `label-sync.yml` |

Runners: `ubuntu-24.04` for the five jobs in `.github/workflows/ci.yml` and `.github/workflows/release.yml`; `ubuntu-latest` for `.github/workflows/label-sync.yml` and `.github/workflows/agents-md.yml`. The `publish` job in `release.yml` also uses the `gh` CLI preinstalled on the runner.

### Dependabot

`.github/dependabot.yml` has 2 update entries:

| Ecosystem | Directory | Schedule | Cooldown | Group | Labels | Commit prefix |
|:--|:--|:--|:--|:--|:--|:--|
| `github-actions` | `/` | weekly | 7 days | `github-actions` (all) | `dependencies`, `area: tooling` | `ci` |
| `docker` | `/.devcontainer` | weekly | 7 days | `devcontainer-images` (all) | `dependencies`, `area: tooling` | `build` |

Dependabot does not track the `gnucobol3` apt pin; that version is held to 3.2 on purpose by the manifest. How CI uses these actions is in [CI and release](systems--ci-and-release).

## Key source files

| File | Purpose |
|:--|:--|
| `tools/batch-programs.toml` | Required cobc and Python versions. |
| `tools/apt-packages.txt` | Debian packages for the image. |
| `.devcontainer/Dockerfile` | Pinned base image. |
| `.github/workflows/*.yml` | Pinned actions and runners. |
| `.github/dependabot.yml` | Update policy for actions and the base image. |
| `cobol-lint.json` | Product-supplied copybooks (`external_copybooks`). |
| `README.md` | Core and optional mainframe technologies. |
