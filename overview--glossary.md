# Glossary

The mainframe, COBOL and project terms used across this wiki, in alphabetical order. Where a term maps to a file or program, the entry names it.

| Term | Meaning |
|:--|:--|
| ABEND | Abnormal end of a program or task. Batch programs here abend through `9999-ABEND-PROGRAM`, which calls LE `CEE3ABD` with code 999. Locally, `tools/shims/CEE3ABD.cbl` stands in for it. |
| AIX | Alternate index on a VSAM KSDS, used to read records by a second key. Examples are the card file by account (`CARDAIX`) and the cross-reference by account (`CXACAIX`). See [VSAM data stores](systems--vsam-data-stores). |
| ASCII sample data | The files in `app/data/ASCII/` that local runs load. They keep the mainframe zoned-decimal overpunch signs, which is why the build uses `-fsign=EBCDIC`. |
| AWS.M2 | The high-level qualifier (HLQ) for every CardDemo dataset in the JCL, for example `AWS.M2.CARDDEMO.ACCTDATA.PS`. |
| AWS Mainframe Modernization (M2) | The AWS service that CardDemo is a sample for. `samples/m2/` holds runtime archives for its Micro Focus and UniKix engines. |
| BMS | Basic Mapping Support, the CICS screen definition language. Mapsets are in `app/bms/`. |
| Business date | The date the batch programs see. Locally it is 2022-07-06, the posting day of the sample data, set by `CARDDEMO_BUSINESS_DATE` and passed to GnuCOBOL as `COB_CURRENT_DATE`. |
| CA7 | A CA (Broadcom) job scheduler. `app/scheduler/CardDemo.ca7` lists the jobs and their triggers. |
| Card cross-reference (xref) | The record linking a card number to its customer and account (`app/cpy/CVACT03Y.cpy`, file `CARDXREF`, CICS FILE `CCXREF`). See [Card and cross-reference](records--card-and-xref). |
| CEDA, CEMT, CECI | CICS supplied transactions to define resources, set their state (for example `NEWCOPY`) and run single commands. The README's install steps use them. |
| CEEDAYS | An LE service that converts a date to a Lilian day number. `app/cbl/CSUTLDTC.cbl` uses it to validate dates; locally `tools/shims/CEEDAYS.cbl` replaces it. |
| CICS | IBM's transaction server. It runs the online programs (`app/cbl/CO*.cbl`). See [Online CICS layer](systems--online-cics). |
| COMMAREA | The communication area passed between pseudo-conversational CICS tasks and programs. CardDemo's layout is `CARDDEMO-COMMAREA` in `app/cpy/COCOM01Y.cpy`. |
| COMP, COMP-3 | COBOL binary and packed-decimal storage. The export record (`app/cpy/CVEXPORT.cpy`) has both. |
| Control-M | A BMC job scheduler. `app/scheduler/CardDemo.controlm` holds its folders. |
| Copybook | A COBOL source fragment included with `COPY`. Record layouts are in `app/cpy/`, symbolic maps in `app/cpy-bms/`. See [Records](records). |
| CSD | The CICS system definition file. `app/csd/CARDDEMO.CSD` defines the programs, transactions, mapsets and files, and is installed with DFHCSDUP. |
| DALYREJS | The daily rejects file that POSTTRAN writes: each rejected transaction plus a reason code. See [Transaction posting](features--transaction-posting). |
| DALYTRAN | The daily transaction input file for POSTTRAN (`app/data/ASCII/dailytran.txt`, layout `app/cpy/CVTRA06Y.cpy`). |
| DB2 | IBM's relational database. Used by two optional modules. DCLGEN generates the COBOL declarations of its tables (`dcl/` directories). A plan binds a program's SQL. |
| DD name | The name a program uses for a file. The JCL binds it to a dataset. Locally `tools/carddemo.py` binds it with a `DD_<name>` environment variable. |
| Disclosure group | The interest rate group of an account (`app/cpy/CVTRA02Y.cpy`, file `DISCGRP`). INTCALC falls back to group `DEFAULT`. See [Reference data](records--reference-data). |
| EBCDIC | The mainframe character encoding. `app/data/EBCDIC/` holds the binary data files for upload. |
| ESDS, KSDS, RRDS | VSAM organizations: entry-sequenced, key-sequenced and relative-record. Most CardDemo masters are KSDS. |
| FILE STATUS | The two-character I/O result code of a COBOL file operation: `00` OK, `10` end of file, `23` record not found. `9910-DISPLAY-IO-STATUS` prints it. |
| GDG | Generation data group, a set of numbered versions of a dataset, for example the daily rejects and transaction backups. `DEFGDGB` defines the bases. |
| HLQ | High-level qualifier, the first part of a dataset name. Here it is `AWS.M2`. |
| IDCAMS, REPRO | The VSAM utility and its copy command. The data load jobs use it, and locally the `repro-*` utilities built from `tools/templates/repro.cbl.in` do the same job. |
| IEBGENER, IEFBR14, SORT, SDSF | z/OS utilities: copy a sequential file, do nothing (used to allocate or delete datasets), sort records, and query or command the system (CLOSEFIL and OPENFIL use SDSF to close and open CICS files). |
| IMS DB, DBD, PSB, PCB | IBM's hierarchical database. A DBD defines a database, a PSB defines a program's view of databases as PCBs, and a PCB mask is the COBOL layout of one PCB. The authorization module uses them (`app/app-authorization-ims-db2-mq/ims/`). |
| JCL | Job Control Language. It defines batch jobs and their files. `app/jcl/` has 38 jobs, `app/proc/` the cataloged procedures. |
| LE | Language Environment, the z/OS runtime with services such as CEEDAYS and CEE3ABD. |
| Lilian date | Days since 14 October 1582, the date format of CEEDAYS. |
| Lint baseline | `cobol-lint-baseline.json`, the accepted existing findings. It may only shrink. See [COBOL linter](systems--cobol-linter). |
| Mapset, symbolic map | A BMS source defines one or more maps (screens). The assembler generates a copybook with the fields, the symbolic map, in `app/cpy-bms/`. |
| MQ | IBM MQ messaging. Used by the authorization and VSAM/MQ modules. |
| Optional module | One of the three directories `app/app-*` that add DB2, IMS or MQ. The base application must not depend on them. See [Optional modules](optional-modules). |
| Oracle | `tests/oracle.py`, which computes the expected results of a job from the copybook layouts and the input data, independently of the COBOL program. |
| Overpunch | Zoned-decimal sign encoding in the last digit, for example `{` for +0 and `}` for -0. |
| Paragraph coverage | The share of program entries and paragraphs that the tests execute, measured from `-ftrace` output by `tests/paracov.py`. The minimum is 85%. |
| PARM | A parameter string that the JCL `EXEC` statement passes to a program. INTCALC (`app/cbl/CBACT04C.cbl`) takes the date as its PARM. |
| PARMRUN | `tools/drivers/PARMRUN.cbl`, a local driver that passes a JCL-style PARM to a program that expects one. |
| Pseudo-conversational | The CICS style in which a program sends a screen, ends its task with `RETURN TRANSID ... COMMAREA`, and is started again when the user presses a key. Every online program here works this way. |
| RACF | The z/OS security manager. CardDemo's own sign-on uses the USRSEC file instead; `samples/jcl/RACFCMDS.jcl` has sample RACF commands. |
| Shim | A COBOL stand-in for an LE service or assembler routine, in `tools/shims/` (CEE3ABD, CEEDAYS, COBDATFT, MVSWAIT). See [Shims and drivers](systems--local-toolchain--shims-and-drivers). |
| SYSOUT | A job step's printed output. Locally the runner captures it to the console and the job directory. |
| TCATBAL | Transaction category balance, the per-account balance by transaction type and category (`app/cpy/CVTRA01Y.cpy`). POSTTRAN updates it and INTCALC reads it. |
| TDQ | CICS transient data queue. The report request program writes JCL to the extra-partition TDQ `JOBS`, which is connected to the internal reader. |
| Transaction ID (TRANSID) | The 4-character CICS code that starts a program, for example `CC00` for sign-on and `CB00` for bill payment. `docs/inventory.md` lists them all. |
| USRSEC | The user security file with user IDs, names, passwords and types A (admin) or U (user), layout `app/cpy/CSUSR01Y.cpy`. See [User security](records--user-security). |
| VSAM | Virtual Storage Access Method, the z/OS file system for keyed and sequential files. Locally, GnuCOBOL INDEXED files with Berkeley DB stand in for KSDS. |
| XCTL | The CICS command that transfers control to another program without returning. The menus use it to reach each function. |

## Related pages

- [Architecture](overview--architecture) shows where each of these parts sits.
- [Records](records) has the field layouts behind the file names.
