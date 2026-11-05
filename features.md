# Features

CardDemo's features split into online functions, which run as CICS transactions behind the sign-on screen, and batch functions, which run as JCL jobs. This page maps every feature page to its transactions or jobs and the programs that implement it.

Active contributors: Abhijit Kshirsagar, Arunkumar Selvam, Sanjay Rao

## Menu navigation

Every online session starts at the sign-on transaction `CC00`. It sends regular users (type `U`) to the main menu `CM00` and administrators (type `A`) to the admin menu `CA00`. The menus build their option lists from two copybook tables: `app/cpy/COMEN02Y.cpy` (11 options) and `app/cpy/COADM02Y.cpy` (6 options). Choosing an option hands control to the option's program with `EXEC CICS XCTL`. See [Sign-on and menus](features--sign-on-and-menus) for the details.

```mermaid
graph TD
    SGN["Sign-on CC00 (COSGN00C)"] -->|"user type U"| MEN["Main menu CM00 (COMEN01C)"]
    SGN -->|"user type A"| ADM["Admin menu CA00 (COADM01C)"]
    MEN -->|"1-2"| ACT["Account view/update"]
    MEN -->|"3-5"| CRD["Card list/view/update"]
    MEN -->|"6-8"| TRN["Transaction list/view/add"]
    MEN -->|"9"| RPT["Transaction reports"]
    MEN -->|"10"| BIL["Bill payment"]
    MEN -->|"11"| PAU["Pending authorizations (optional)"]
    ADM -->|"1-4"| USR["User list/add/update/delete"]
    ADM -->|"5-6"| TTY["Transaction types (optional Db2)"]
```

Main menu options, from `app/cpy/COMEN02Y.cpy`:

| No. | Option | Program |
|:--|:--|:--|
| 1 | Account View | `COACTVWC` |
| 2 | Account Update | `COACTUPC` |
| 3 | Credit Card List | `COCRDLIC` |
| 4 | Credit Card View | `COCRDSLC` |
| 5 | Credit Card Update | `COCRDUPC` |
| 6 | Transaction List | `COTRN00C` |
| 7 | Transaction View | `COTRN01C` |
| 8 | Transaction Add | `COTRN02C` |
| 9 | Transaction Reports | `CORPT00C` |
| 10 | Bill Payment | `COBIL00C` |
| 11 | Pending Authorization View | `COPAUS0C` (optional module) |

Admin menu options, from `app/cpy/COADM02Y.cpy`:

| No. | Option | Program |
|:--|:--|:--|
| 1 | User List (Security) | `COUSR00C` |
| 2 | User Add (Security) | `COUSR01C` |
| 3 | User Update (Security) | `COUSR02C` |
| 4 | User Delete (Security) | `COUSR03C` |
| 5 | Transaction Type List/Update (Db2) | `COTRTLIC` (optional module) |
| 6 | Transaction Type Maintenance (Db2) | `COTRTUPC` (optional module) |

## Online features

Transaction IDs come from the `DEFINE TRANSACTION` entries in `app/csd/CARDDEMO.CSD`.

| Feature | Transactions | Programs | Page |
|:--|:--|:--|:--|
| Sign-on and menus | `CC00`, `CM00`, `CA00` | `app/cbl/COSGN00C.cbl`, `app/cbl/COMEN01C.cbl`, `app/cbl/COADM01C.cbl` | [Sign-on and menus](features--sign-on-and-menus) |
| Account management | `CAVW`, `CAUP` | `app/cbl/COACTVWC.cbl`, `app/cbl/COACTUPC.cbl` | [Account management](features--account-management) |
| Card management | `CCLI`, `CCDL`, `CCUP` | `app/cbl/COCRDLIC.cbl`, `app/cbl/COCRDSLC.cbl`, `app/cbl/COCRDUPC.cbl` | [Card management](features--card-management) |
| Online transactions | `CT00`, `CT01`, `CT02` | `app/cbl/COTRN00C.cbl`, `app/cbl/COTRN01C.cbl`, `app/cbl/COTRN02C.cbl`, `app/cbl/CSUTLDTC.cbl` | [Online transactions](features--online-transactions) |
| Bill payment | `CB00` | `app/cbl/COBIL00C.cbl` | [Bill payment](features--bill-payment) |
| Transaction reports (request) | `CR00` | `app/cbl/CORPT00C.cbl` | [Transaction reports](features--transaction-reports) |
| User administration | `CU00`, `CU01`, `CU02`, `CU03` | `app/cbl/COUSR00C.cbl`, `app/cbl/COUSR01C.cbl`, `app/cbl/COUSR02C.cbl`, `app/cbl/COUSR03C.cbl` | [User administration](features--user-administration) |

## Batch features

Job names are the JCL members in `app/jcl/`. TRANVALD has no JCL in the repository; it exists only as a local job in `tools/carddemo.py`.

| Feature | Jobs | Programs | Page |
|:--|:--|:--|:--|
| Transaction posting | `POSTTRAN`, local `TRANVALD` | `app/cbl/CBTRN02C.cbl`, `app/cbl/CBTRN01C.cbl` | [Transaction posting](features--transaction-posting) |
| Interest calculation | `INTCALC` | `app/cbl/CBACT04C.cbl` | [Interest calculation](features--interest-calculation) |
| Statements | `COMBTRAN`, `CREASTMT` | `app/cbl/CBSTM03A.CBL`, `app/cbl/CBSTM03B.CBL` | [Statements](features--statements) |
| Transaction reports (batch) | `TRANREPT` | `app/cbl/CBTRN03C.cbl` | [Transaction reports](features--transaction-reports) |
| Data export and import | `CBEXPORT`, `CBIMPORT` | `app/cbl/CBEXPORT.cbl`, `app/cbl/CBIMPORT.cbl` | [Data export and import](features--data-export-import) |
| File utilities | `READACCT`, `READCARD`, `READXREF`, `READCUST`, `WAITSTEP`, `ESDSRRDS`, `FTPJCL`, `TXT2PDF1`, `INTRDRJ1`, `INTRDRJ2` | `app/cbl/CBACT01C.cbl`, `app/cbl/CBACT02C.cbl`, `app/cbl/CBACT03C.cbl`, `app/cbl/CBCUS01C.cbl`, `app/cbl/COBSWAIT.cbl` | [File utilities](features--file-utilities) |

## Optional features

Pending authorizations (main menu option 11), transaction type maintenance (admin options 5 and 6), and the MQ account and date inquiries ship as separate modules in `app/app-authorization-ims-db2-mq/`, `app/app-transaction-type-db2/` and `app/app-vsam-mq/`. The menus show their options even when a module is not installed and print a "not installed" message instead of failing. See [Optional modules](optional-modules).

## Related pages

- [Online CICS layer](systems--online-cics): the pseudo-conversational pattern, the shared commarea and BMS maps that every online feature uses.
- [Batch cycle](systems--batch-cycle): job order and scheduling for the batch features.
- [Local toolchain](systems--local-toolchain): which batch features run on a workstation.
