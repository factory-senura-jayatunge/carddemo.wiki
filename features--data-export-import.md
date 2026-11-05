# Data export and import

Active contributors: Arunkumar Selvam, Sanjay Rao, Abhijit Kshirsagar, factory-senura-jayatunge

CBEXPORT reads the five CardDemo master files and writes them into one multi-record export file, and CBIMPORT splits that file back into five sequential files. The business case in the program header is "Branch Migration Export": moving complete customer profiles between sites. The layout mixes display, `COMP` and `COMP-3` fields so that it also exercises data conversion in migration tooling.

## Purpose

The pair gives a self-contained round trip of the core data: customers, accounts, cross-references, transactions and cards. The repository also ships an EBCDIC copy of an export, `app/data/EBCDIC/AWS.M2.CARDDEMO.EXPORT.DATA.PS` (250,000 bytes, which is 500 records of 500 bytes), for uploading to a mainframe without running CBEXPORT first.

## Directory layout

```
app/
  cbl/
    CBEXPORT.cbl                 masters -> export KSDS
    CBIMPORT.cbl                 export KSDS -> five sequential files + errors
  cpy/CVEXPORT.cpy               EXPORT-RECORD, 500 bytes, five REDEFINES
  jcl/
    CBEXPORT.jcl                 IDCAMS define + CBEXPORT
    CBIMPORT.jcl                 CBIMPORT with six output DDs
  data/EBCDIC/AWS.M2.CARDDEMO.EXPORT.DATA.PS
tests/integration/test_export_import.py
```

## Key abstractions

| Name | File path | Description |
|:--|:--|:--|
| `EXPORT-RECORD` | `app/cpy/CVEXPORT.cpy` | Common header plus a 460-byte `EXPORT-RECORD-DATA` area redefined per record type. |
| `EXPORT-SEQUENCE-NUM` | `app/cpy/CVEXPORT.cpy` | `PIC 9(9) COMP` at offset 27, length 4. It is the record key of the export KSDS. |
| `EXPORT-OUT-SEQUENCE-KEY`, `EXPORT-IN-SEQUENCE-KEY` | `app/cbl/CBEXPORT.cbl`, `app/cbl/CBIMPORT.cbl` | `X(04)` fields at offset 27 of the FD record, used as `RECORD KEY`. |
| `WS-ERROR-RECORD` | `app/cbl/CBIMPORT.cbl` | 132-byte error line: timestamp, `|`, record type, `|`, 7-digit sequence, `|`, 50-character message. |
| `3000-VALIDATE-IMPORT` | `app/cbl/CBIMPORT.cbl` | Displays `Import validation completed` and `No validation errors detected`. It performs no checks. |

### Header fields

| Offset | Field | Picture | Value written by CBEXPORT |
|---:|:--|:--|:--|
| 0 | `EXPORT-REC-TYPE` | `X(1)` | `C`, `A`, `X`, `T` or `D` |
| 1 | `EXPORT-TIMESTAMP` | `X(26)` | `YYYY-MM-DD HH:MM:SS.00`, the same for every record of a run |
| 27 | `EXPORT-SEQUENCE-NUM` | `9(9) COMP` | 1, 2, 3, ... across all types |
| 31 | `EXPORT-BRANCH-ID` | `X(4)` | `0001` |
| 35 | `EXPORT-REGION-CODE` | `X(5)` | `NORTH` |
| 40 | `EXPORT-RECORD-DATA` | `X(460)` | Type-specific data |

### Record types

| Type | Redefinition | Source file and layout | Fields stored in binary or packed form |
|:--|:--|:--|:--|
| `C` | `EXPORT-CUSTOMER-DATA` | `CUSTFILE`, `app/cpy/CVCUS01Y.cpy` | `EXP-CUST-ID` `COMP`, `EXP-CUST-FICO-CREDIT-SCORE` `COMP-3` |
| `A` | `EXPORT-ACCOUNT-DATA` | `ACCTFILE`, `app/cpy/CVACT01Y.cpy` | Current balance and cash limit `COMP-3`, cycle debit `COMP`; credit limit and cycle credit stay zoned |
| `X` | `EXPORT-CARD-XREF-DATA` | `XREFFILE`, `app/cpy/CVACT03Y.cpy` | `EXP-XREF-ACCT-ID` `COMP` |
| `T` | `EXPORT-TRANSACTION-DATA` | `TRANSACT`, `app/cpy/CVTRA05Y.cpy` | `EXP-TRAN-AMT` `COMP-3`, `EXP-TRAN-MERCHANT-ID` `COMP` |
| `D` | `EXPORT-CARD-DATA` | `CARDFILE`, `app/cpy/CVACT02Y.cpy` | `EXP-CARD-ACCT-ID` and `EXP-CARD-CVV-CD` `COMP` |

Field layouts of the source records are on [Account and customer](records--account-and-customer), [Card and cross-reference](records--card-and-xref) and [Transactions](records--transactions).

## How it works

```mermaid
graph LR
    CU["CUSTFILE"] --> EX["CBEXPORT"]
    AC["ACCTFILE"] --> EX
    XR["XREFFILE"] --> EX
    TR["TRANSACT"] --> EX
    CA["CARDFILE"] --> EX
    EX --> K["EXPORT.DATA KSDS keyed by sequence"]
    K --> IM["CBIMPORT"]
    IM --> O1["CUSTOUT, ACCTOUT, XREFOUT"]
    IM --> O2["TRNXOUT, CARDOUT"]
    IM --> ER["ERROUT unknown types"]
```

### Export

`app/jcl/CBEXPORT.jcl` `STEP01` deletes and defines the cluster `AWS.M2.CARDDEMO.EXPORT.DATA` (`INDEXED`, `RECORDSIZE(500 500)`, `KEYS(4 28)`). `STEP02` runs CBEXPORT with DDs `CUSTFILE`, `ACCTFILE`, `XREFFILE`, `TRANSACT`, `CARDFILE` and `EXPFILE`.

`0000-MAIN-PROCESSING` in `app/cbl/CBEXPORT.cbl` builds the timestamp, opens all files, then exports each master in full, in this order: customers (`2000`), accounts (`3000`), cross-references (`4000`), transactions (`5000`), cards (`5500`). Each `*-CREATE-*` paragraph runs `INITIALIZE EXPORT-RECORD`, fills the header, increments `WS-SEQUENCE-COUNTER`, moves the fields one by one into the redefinition, and writes. Because the sequence is the key, records stay in that type order in the KSDS. `6000-FINALIZE` displays a count per type and the total. Any open, read or write error displays the status and abends.

### Import

`app/jcl/CBIMPORT.jcl` reads `EXPFILE` and catalogs six new files: `CUSTDATA.IMPORT` (`LRECL=500`), `ACCTDATA.IMPORT` (300), `CARDXREF.IMPORT` (50), `TRANSACT.IMPORT` (350), `CARDDATA.IMPORT` (150) and `IMPORT.ERRORS` (132). `app/cbl/CBIMPORT.cbl` reads the KSDS sequentially. `2200-PROCESS-RECORD-BY-TYPE` dispatches on `EXPORT-REC-TYPE` to `2300` (customer), `2400` (account), `2500` (xref), `2600` (transaction) or `2650` (card), each of which clears the target record, maps the fields back, and writes it. Any other type goes to `2700-PROCESS-UNKNOWN-RECORD`, which writes one error line with the message `Unknown record type encountered`. Processing continues after an unknown record.

Validation on import is limited to that record-type check. `3000-VALIDATE-IMPORT` is a placeholder; there are no checks of keys, references between record types, or numeric content. The job ends with RC 0 even when errors were written; the SYSOUT counters `Errors Written` and `Unknown Record Types` are the only signal.

### Changes on the tooling branch

On `main`, both programs declared `RECORD KEY IS EXPORT-SEQUENCE-NUM`, a working-storage field outside the file's record, and the FD record was a plain `X(500)`. GnuCOBOL requires the key inside the record, so the `agent-readiness-tooling` branch adds an `X(04)` key field at offset 27 in each FD. The branch also adds `MOVE SPACES` before each `INITIALIZE` in CBIMPORT so that filler bytes are spaces, and adds the missing `CARDOUT` DD to `app/jcl/CBIMPORT.jcl`.

### Key offset mismatch

`KEYS(4 28)` in `app/jcl/CBEXPORT.jcl` gives a zero-based offset of 28, while `EXPORT-SEQUENCE-NUM` starts at offset 27 (1 byte type plus 26 bytes timestamp). The local manifest `tools/batch-programs.toml` defines the `EXPORT` dataset with `key = { offset = 27, length = 4 }`, matching the programs. The mainframe definition has not been checked on z/OS.

## Running it locally

The local runner defines `CBEXPORT` with `after=("POSTTRAN",)` so that `TRANSACT` has data, and `CBIMPORT` with `after=("CBEXPORT",)`. `make run-batch PROGRAM=CBIMPORT` therefore runs POSTTRAN, CBEXPORT and CBIMPORT in one scratch directory. See [Local toolchain](systems--local-toolchain).

## Integration points

- Reads the same KSDS masters as the online application ([VSAM data stores](systems--vsam-data-stores)).
- The export carries SSNs, government ids and card numbers in clear text. Handle the file as cardholder data; see [Security](security).

## Entry points for modification

- New record type: add a redefinition to `app/cpy/CVEXPORT.cpy`, an export paragraph to CBEXPORT, a `WHEN` and output file to CBIMPORT, a DD to both the JCL and the `CBIMPORT` job in `tools/carddemo.py`, and the type to the `Counter` in `tests/integration/test_export_import.py`.
- Real import validation: fill in `3000-VALIDATE-IMPORT` or validate per record in `2300` to `2650`, writing failures through `2750-WRITE-ERROR`.
- `app/cpy/CVEXPORT.cpy` is used by both programs; [Patterns and conventions](how-to-contribute--patterns-and-conventions) covers how shared copybooks are tracked.

## Tests

`tests/integration/test_export_import.py`:

- `test_round_trip_reproduces_every_source_file` runs the POSTTRAN, CBEXPORT, CBIMPORT chain, checks the export record count equals the total of the five masters, that keys ascend, that the count per type matches each master, that each import output equals its source KSDS byte for byte, and that `ERROUT` is empty.
- `test_unknown_record_type_goes_to_errout` appends a type `Z` record with the next sequence number and checks one error line with the exact format, that every known record is still imported, and the SYSOUT counters.

`tests/integration/test_abends.py` checks that a missing `CUSTFILE` stops CBEXPORT and a missing `EXPFILE` stops CBIMPORT with status 35 and a user abend.

## Key source files

| File | Purpose |
|:--|:--|
| `app/cbl/CBEXPORT.cbl` | Export program |
| `app/cbl/CBIMPORT.cbl` | Import program |
| `app/cpy/CVEXPORT.cpy` | Multi-record layout |
| `app/jcl/CBEXPORT.jcl` | Define cluster and export |
| `app/jcl/CBIMPORT.jcl` | Import with six outputs |
| `app/data/EBCDIC/AWS.M2.CARDDEMO.EXPORT.DATA.PS` | EBCDIC sample export |
| `tests/integration/test_export_import.py` | Round trip and error file tests |
