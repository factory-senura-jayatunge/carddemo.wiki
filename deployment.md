# Deployment

CardDemo is deployed by uploading its source and EBCDIC sample data to a z/OS system, loading the VSAM files with the shipped JCL, compiling with the sample procedures, and defining the CICS resources from `app/csd/CARDDEMO.CSD`. The repository also carries prebuilt runtime archives for AWS Mainframe Modernization (Micro Focus and UniKix), legacy scripts that drive a mainframe through an FTP tunnel, and a release workflow that packages the locally built batch programs.

The local GnuCOBOL toolchain is for development and testing only; it is not a deployment target. See [Getting started](overview--getting-started) and [Local toolchain](systems--local-toolchain) for that.

## Deployment targets

| Target | What gets deployed | Source in the repository |
|:--|:--|:--|
| z/OS with CICS, VSAM, JES (and optionally DB2, IMS, MQ) | Full application: online, batch, optional modules | `README.md` "Installation", `app/`, `samples/jcl/`, `samples/proc/` |
| AWS Mainframe Modernization, Micro Focus (Rocket) runtime | Compiled load modules, catalog, JCL, CSD and data | `samples/m2/mf/CardDemo_runtime.zip` |
| AWS Mainframe Modernization, UniKix (NTT DATA) runtime | Migrated source tree and build scripts | `samples/m2/unikix/UniKix_CardDemo_runtime_v1.zip` |
| Workstation (GnuCOBOL 3.2) | The 14 batch programs only, as a `.tar.gz` release | `tools/package_release.py`, `.github/workflows/release.yml` |

## Mainframe installation

```mermaid
graph TD
  A["Allocate PDS libraries under HLQ AWS.M2"] --> B["Upload source folders (text)"]
  B --> C["Upload app/data/EBCDIC files (binary)"]
  C --> D["Run data load jobs: DUSRSECJ ... TRANTYPE"]
  D --> E["DEFGDGB, DEFGDGD, DALYREJS (GDG bases)"]
  E --> F["Compile: BMSCMP, CICCMP, BATCMP (samples/jcl)"]
  F --> G["Define CICS resources: DFHCSDUP with app/csd/CARDDEMO.CSD"]
  G --> H["CEDA INSTALL GROUP(CARDDEMO), NEWCOPY"]
  H --> I["OPENFIL, then sign on with CC00"]
  I --> J["Optional modules: DB2, IMS, MQ setup"]
```

### 1. Allocate libraries

`README.md` lists seven FB/80 libraries under the HLQ `AWS.M2`: `CARDDEMO.JCL`, `CARDDEMO.PROC`, `CARDDEMO.CBL`, `CARDDEMO.CPY`, `CARDDEMO.BMS`, `CARDDEMO.ASM` and `CARDDEMO.MACLIB`. The shipped JCL and procedures also expect libraries that the README table does not list:

| Library | Referenced by |
|:--|:--|
| `AWS.M2.CARDDEMO.LOADLIB` | `STEPLIB` in every program step of `app/jcl/`; `LOADLIB` default in `samples/proc/BUILDBAT.prc` and `samples/proc/BUILDONL.prc`; `DEFINE LIBRARY(COM2DOLL)` in `app/csd/CARDDEMO.CSD` |
| `AWS.M2.CARDDEMO.LST` | `LISTING` default in `samples/proc/BUILDBAT.prc` and `samples/proc/BUILDONL.prc` (compile listings) |
| `AWS.M2.CARDDEMO.CNTL` | `CNTLLIB` passed to `app/proc/REPROC.prc` (holds `app/ctl/REPROCT.ctl`) |
| `AWS.M2.CARDDEMO.PRC.UTIL` | `JCLLIB ORDER=&HLQ..CARDDEMO.PRC.UTIL` in `samples/jcl/BATCMP.jcl`, `samples/jcl/CICCMP.jcl` and `samples/jcl/BMSCMP.jcl` (where the `samples/proc/` members go) |

`samples/jcl/CICDBCMP.jcl` sets `HLQ=AWS.M2.CARDDEMO` and looks for its procedure in `&HLQ..PROC.UTIL`, so it uses a different library name again. Pick one procedure library and edit the `JCLLIB` statements to match.

If you install under another HLQ, every hard-coded `AWS.M2.CARDDEMO` in `app/jcl/` has to change too; most jobs do not use a `SET HLQ` symbol (see [Batch cycle](systems--batch-cycle#jcl-conventions)).

### 2. Upload source and data

Upload the source folders in text mode (`$INDFILE` or any transfer tool). Upload the sample data from `app/data/EBCDIC/` in binary mode; the README still names the folder `main/-/data/EBCDIC/`. Each file is named after its target dataset, for example `app/data/EBCDIC/AWS.M2.CARDDEMO.ACCTDATA.PS` (FB 300, layout `CVACT01Y`). The full list with record lengths and copybooks is in the README table and on [VSAM data stores](systems--vsam-data-stores). The ASCII files in `app/data/ASCII/` are for local runs only.

### 3. Load the files

Run the initialization jobs from `app/jcl/` in the README order: DUSRSECJ, CLOSEFIL, ACCTFILE, CARDFILE, CUSTFILE, XREFFILE, (CREADB21), TRANFILE, (TRANEXTR), DISCGRP, TCATBALF, TRANCATG, TRANTYPE, OPENFIL, DEFGDGB, DEFGDGD. The two jobs in parentheses belong to the DB2 transaction type module. Most of them delete, define and `REPRO` a KSDS from its `.PS` file; [Batch cycle](systems--batch-cycle#initialization-sequence) describes the pattern.

Also run `app/jcl/DALYREJS.jcl` once. It defines the `DALYREJS` GDG base that POSTTRAN writes to, and the README's initialization table leaves it out (`docs/runbooks/batch-cycle-restart.md` calls this out as a one-time prerequisite).

Site values to change before the first run:

- The CICS region name `CICSAWSA` in `app/jcl/CLOSEFIL.jcl`, `app/jcl/OPENFIL.jcl`, the in-job SDSF steps of CARDFILE, CUSTFILE and TRANFILE, and the NEWCOPY steps of `samples/jcl/CICCMP.jcl` and `samples/jcl/BMSCMP.jcl`.
- Volumes `AWSHJ1` (most jobs) and `TSU023` (`app/jcl/CREASTMT.JCL`).
- The INTCALC date `PARM='2022071800'` in `app/jcl/INTCALC.jcl`.

### 4. Compile

`samples/jcl/` holds one compile job per program type, each calling a procedure from `samples/proc/`. Each job says "change BATCHPGM (or CICSPGMN, CICSMAP) to your program name everywhere".

| Job | Procedure | Steps | Used for |
|:--|:--|:--|:--|
| `samples/jcl/BMSCMP.jcl` | `samples/proc/BUILDBMS.prc` | `ASMA90` with `SYSPARM(MAP)` and a `HEWL` link for the physical map, `ASMA90` with `SYSPARM(DSECT)` for the symbolic map copybook, then SDSF `CEMT SET PROG(...) NEWCOPY` | `app/bms/*.bms` |
| `samples/jcl/CICCMP.jcl` | `samples/proc/BUILDONL.prc` | `IGYCRCTL` with `PARM=(CICS,...)` (integrated translator), copy `DFHEILID`, link with `HEWL` `AMODE(31) RMODE(ANY)`, then NEWCOPY | `CO*` programs in `app/cbl/` |
| `samples/jcl/BATCMP.jcl` | `samples/proc/BUILDBAT.prc` | `IGYCRCTL`, print the listing, link with `HEWL` | `CB*` and `CS*` programs |
| `samples/jcl/CICDBCMP.jcl` | `samples/proc/BLDCIDB2.prc` | DB2 precompile `DSNHPC`, CICS translator `DFHECP1$`, compile, link, `BIND PACKAGE` and `BIND PLAN` (`SSID=DAZ1`, `PLAN=CARDDEMO`) | CICS DB2 programs in the optional modules |
| `samples/jcl/IMSMQCMP.jcl` | none (in-line steps) | Translator with `PARM='CICS,DLI,COBOL3'`, compile, link with `DFHELII` and the MQ stub `CSQCSTUB` | CICS programs that use IMS and MQ |

The procedures default to `IGY.SIGYCOMP.V63` (Enterprise COBOL 6.3) and `OEM.CICSTS.V05R06M0` (CICS TS 5.6) library names. Compile the BMS maps before the CICS programs that copy their symbolic maps. Assembler routines (`app/asm/COBDATFT.asm`, `app/asm/MVSWAIT.asm`) have no sample job.

Other members of `samples/jcl/` are utilities, not compile jobs: `samples/jcl/LISTCAT.jcl` (IDCAMS catalog listing), `samples/jcl/REPRTEST.jcl` (REPROC test), `samples/jcl/SORTTEST.jcl` (SORT step test) and `samples/jcl/RACFCMDS.jcl` (see below).

### 5. Define and install CICS resources

`app/csd/CARDDEMO.CSD` is a set of `DEFINE` statements for group `CARDDEMO`: 18 transactions with their programs and mapsets, the files `ACCTDAT`, `CARDAIX`, `CARDDAT`, `CCXREF`, `CUSTDAT`, `CXACAIX`, `TRANSACT` and `USRSEC`, the libraries `CARDDLIB` and `COM2DOLL`, and the extra-partition TDQ `JOBS` (DD `INREADER`) that report requests use to submit jobs. The README's preferred method is to run `DFHCSDUP` with this file as `SYSIN`. The repository has no job that does exactly that. `app/jcl/CBADMCDJ.jcl` is a `DFHCSDUP` job (`DFHCSD DD DSN=OEM.CICSTS.DFHCSD`) with its own in-stream definitions, which differ from `app/csd/CARDDEMO.CSD` and name some programs that have no source. Use it as a template and replace its `SYSIN` with the CSD file.

The alternative is `CEDA DEFINE` by hand, as the README shows. Either way, install the group and refresh programs after each compile:

```
CEDA INSTALL GROUP(CARDDEMO)
CEMT SET PROG(COSGN00C) NEWCOPY
```

The README's own example installs single resources (`CEDA INSTALL TRANS(CCLI)`, `CEDA INSTALL FILE(CARDDAT)`). Every file is defined with `RECOVERY(NONE)`; [Online CICS layer](systems--online-cics) explains the consequences.

### 6. Security setup and first sign-on

`samples/jcl/RACFCMDS.jcl` runs TSO batch (`IKJEFT01`) with two sample commands: `RALT GCICSTRN CARD ADDMEM(CT02)` adds a transaction to a RACF grouped transaction profile, and `CONNECT AWSCODR GROUP(M2APPDEV)` connects a user to a group. It is an example, not a complete security setup; the CSD transactions are defined with `RESSEC(NO)` and `CMDSEC(NO)`. See [Security](security).

Start the application with transaction CC00. The seed users `ADMIN001` (admin) and `USER0001` (user) with password `PASSWORD` are public demo data; reset them before anyone else can reach the region.

## Optional modules

Each module has its own README and CSD file, all in group `CARDDEMO`. Install the base application first. Details are on [Optional modules](optional-modules).

| Module | Install steps from its README | Files |
|:--|:--|:--|
| Pending authorizations (IMS, DB2, MQ) | Create the HIDAM databases `DBPAUTP0` and `DBPAUTX0` and generate PSBs `PSBPAUTB` and `PSBPAUTL` from `ims/`; create table `AUTHFRDS` and index `XAUTHFRD` (DDL in the README and `ddl/`); set the DB2 schema in `COPAUS2C`; compile with the CICS-IMS, CICS-DB2, CICS-MQ and batch IMS JCL; define CP00, CPVS, CPVD and the DB2 entry; NEWCOPY | `app/app-authorization-ims-db2-mq/README.md`, `app/app-authorization-ims-db2-mq/csd/CRDDEMO2.csd`, `app/app-authorization-ims-db2-mq/jcl/` |
| Transaction type management (DB2) | Run `CREADB21` to create the DB2 objects; compile with the DB2 precompiler; define CTTU and CTLI; run `TRANEXTR` to extract types and categories to VSAM; admin menu options 5 and 6 then work | `app/app-transaction-type-db2/README.md`, `app/app-transaction-type-db2/csd/CRDDEMOD.csd`, `app/app-transaction-type-db2/jcl/` |
| Account and date inquiry (MQ) | Define queues `CARDDEMO.REQUEST.QUEUE` and `CARDDEMO.RESPONSE.QUEUE`; compile with MQ support; define CDRD and CDRA; define the CICS-MQ connection and queue resources | `app/app-vsam-mq/README.md`, `app/app-vsam-mq/csd/CRDDEMOM.csd` |

The module READMEs do not always match their code. The authorization README defines DB2 entry `DB201PLN` while its CSD file uses `AWS01PLN`, and the MQ module's `MQCONN` and `MQQUEUE` definitions appear in its README but not in its CSD file. Check the module pages before relying on a README name.

## AWS Mainframe Modernization runtime samples

`samples/m2/` holds two archives that package CardDemo for managed runtimes. Both were added by Arunkumar Selvam (2022 to 2024 on `main`).

**Micro Focus (Rocket) runtime: `samples/m2/mf/CardDemo_runtime.zip`.** A ready-to-deploy application for the AWS Mainframe Modernization Micro Focus engine:

| Path in the archive | Contents |
|:--|:--|
| `app_config.json` | Application definition (template version 2.0): S3 source location (`<s3-bucket-name>`, prefix `carddemo`), a TN3270 listener on port 7000, five batch initiators for classes A to Z and 0 to 9, JCL location `catalog/jcl`, CICS load modules in `loadlib`, resource definitions in `rdef`, SIT `CARDSIT`, and an XA resource `XASQL`. Database credentials are `secret-manager-arn` references, not values. |
| `import_dataset.json` | Dataset import definitions, for example `AWS.M2.CARDDEMO.ACCTDATA.VSAM.KSDS` as a KSDS with an 11-byte key and 300-byte records, loaded from `catalog/data/*.DAT` in S3. |
| `loadlib/` | Compiled programs (`*.so`) and BMS maps (`*.MOD`) for the online programs and the main batch programs. |
| `catalog/jcl/`, `catalog/proc/`, `catalog/ctl/`, `catalog/data/` | JCL, procedures (`REPROC.PRC`, `TRANREPT.PRC`), control cards and sample data. |
| `csd/CARDDEMO.CSD`, `rdef/dfhdrdat` | CICS resource definitions in source and runtime form. |
| `xa/` | PostgreSQL XA switch modules (`ESPGSQLXA64.so`, `ESPGSQLXA64_S.so`). |

The two `secret-manager-arn` entries contain the AWS account ID of the original deployment. Point them at secrets in your own account.

**UniKix runtime: `samples/m2/unikix/UniKix_CardDemo_runtime_v1.zip`.** Source and scripts for building CardDemo on NTT DATA UniKix (TPE for online, BPE for batch):

| Path in the archive | Contents |
|:--|:--|
| `bin/carddemo.env` | Environment: `$HOME/unikixdemo/carddemo` project root, TPE under `/opt/software/TPE`, BPE under `/opt/software/BPE`, COBOL under `/opt/software/COBOL`, license directory `/opt/unikix`. |
| `bin/create_project` | Creates the project tree (`jcl/jmvs`, `jcl/mvsp`, `loadlib`, `maps`, `vsam`, `seqfiles`, `parmlib/AWS.M2.CARDDEMO.CNTL`, ...). |
| `bin/compile`, `bin/compile.all`, `bin/compbms`, `bin/compbms.all` | Compile one or all COBOL programs or BMS maps. |
| `bin/deploy_app` | Copies JCL, procedures, control cards, sequential and VSAM data and the TPE resource definitions from `migrated_app/` into the project. |
| `migrated_app/` | `cbl/`, `cpy/`, `bms/`, `cpy-bms/`, `jcl/`, `proc/`, `ctl/`, `catlg/`, `data/`. |

The archive also contains macOS `__MACOSX/` metadata entries, and `bin/deploy_app` hard-codes `MIGAPP_DIR=/home/ec2-user/migrated_app`.

## Legacy FTP-tunnel scripts

These scripts in `scripts/` were used against a hosted mainframe through an SSH tunnel that forwards local port 2121 to the z/OS FTP server. They do not run in the local toolchain. Each one first checks `ps f` for a `2121:` forward and exits with "FTP Tunnel to Ensono not running." if there is none, then runs `tnftp localhost 2121`, which reads the login from the operator's `~/.netrc`.

| Script | What it does |
|:--|:--|
| `scripts/upld_module.sh PATH TYPE` | Pads the file to 80 columns with `scripts/pad.awk` (rewriting the local file in place), then `put`s it to `'AWS.M2.CARDDEMO.TYPE(MEMBER)'`. |
| `scripts/remote_compile.sh FILE EXT BASENAME` | Runs `make -f Makefile`, substitutes `ZZZZZZZZ` in `compile_batch.jcl.template` with the member name and submits it with `quote site filetype=JES`. Only `.cbl` files. |
| `scripts/remote_submit.sh FILE EXT` | Submits one `.jcl` file to JES. |
| `scripts/remote_refresh.sh` | Submits CLOSEFIL, the ten data refresh jobs and OPENFIL. |
| `scripts/run_full_batch.sh`, `scripts/run_posting.sh`, `scripts/run_interest_calc.sh` | Submit the batch chains listed on [Batch cycle](systems--batch-cycle#legacy-driver-scripts). |

Limits to know before reusing them:

- Submission is fire and forget. The scripts `sleep` a few seconds between jobs and never check a return code, so a failed job does not stop the chain.
- They assume different working directories. `scripts/upld_module.sh` uses `scripts/pad.awk` (repository root), the batch scripts `put jcl/CLOSEFIL.jcl` (a directory with `jcl/` in it, such as `app/`), and `scripts/remote_compile.sh` reads `./compile_batch.jcl.template`, which lives at `scripts/compile_batch.jcl.template`.
- `scripts/remote_compile.sh` calls `make -f Makefile`, which in the current repository is the local GnuCOBOL Makefile, not an upload step.
- `scripts/compile_batch.jcl.template` hard-codes `AWS.M2.CARDDEMO.*` libraries and a `LISTING` library rather than `LST`.

## Local release packages

The release workflow packages only the GnuCOBOL build of the batch programs; it does not deploy anything to a mainframe. Pushing a tag such as `v1.2.3` runs `.github/workflows/release.yml`: `make check` in the dev container, then `make package VERSION=<tag>` with `SOURCE_DATE_EPOCH` set from the last commit, then release notes from `tools/changelog.py --notes`, and finally a separate `publish` job that runs `gh release create --verify-tag` with the archive and `SHA256SUMS`.

`tools/package_release.py` writes `dist/carddemo-batch-<version>-<os>-<arch>.tar.gz` with `bin/`, `lib/` and `tools/` from `build/release`, the test results when `build/test-results/summary.json` exists, and `BUILDINFO.json`. The archive is reproducible (sorted entries, fixed owners, fixed mtime). The binaries link `libcob` dynamically, so they run only where the GnuCOBOL 3.2 runtime is installed, such as the dev container. See [CI and release](systems--ci-and-release#release-workflow) for the details.

To build a package by hand:

```sh
make package VERSION=v1.0.0   # runs make build first
```

## Key source files

| File | Purpose |
|:--|:--|
| `README.md` | Mainframe prerequisites, dataset tables, initialization job order, CEDA examples. |
| `app/csd/CARDDEMO.CSD` | CICS resource definitions for group `CARDDEMO`. |
| `app/jcl/CBADMCDJ.jcl` | Sample `DFHCSDUP` job with in-stream definitions. |
| `app/jcl/DUSRSECJ.jcl`, `app/jcl/ACCTFILE.jcl`, `app/jcl/DEFGDGB.jcl`, `app/jcl/DALYREJS.jcl` | Examples of the initialization jobs. |
| `samples/jcl/BATCMP.jcl`, `samples/jcl/CICCMP.jcl`, `samples/jcl/BMSCMP.jcl`, `samples/jcl/CICDBCMP.jcl`, `samples/jcl/IMSMQCMP.jcl` | Compile jobs. |
| `samples/proc/BUILDBAT.prc`, `samples/proc/BUILDONL.prc`, `samples/proc/BUILDBMS.prc`, `samples/proc/BLDCIDB2.prc` | Compile procedures. |
| `samples/jcl/RACFCMDS.jcl` | Sample RACF commands. |
| `samples/m2/mf/CardDemo_runtime.zip`, `samples/m2/unikix/UniKix_CardDemo_runtime_v1.zip` | AWS Mainframe Modernization runtime packages. |
| `scripts/upld_module.sh`, `scripts/remote_compile.sh`, `scripts/remote_submit.sh` | Legacy FTP-tunnel upload, compile and submit. |
| `tools/package_release.py`, `.github/workflows/release.yml` | Local release archive and GitHub release. |
