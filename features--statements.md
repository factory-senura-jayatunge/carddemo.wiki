# Statements

Active contributors: Arunkumar Selvam, Abhijit Kshirsagar, vikas020487, Sanjay Rao, factory-senura-jayatunge

The CREASTMT job produces an account statement for every card in the cross-reference file, in plain text and in HTML. Its main program `app/cbl/CBSTM03A.CBL` was written to exercise modernization tooling on legacy constructs: it walks z/OS control blocks, uses `ALTER` and `GO TO`, mixes `COMP` and `COMP-3` fields, keeps a two-dimensional table, and does all file I/O through the called subroutine `app/cbl/CBSTM03B.CBL`. COMBTRAN, which merges system transactions into the transaction master, is documented here because it feeds the same data.

## Purpose

Statements turn the transaction master into per-customer documents. The header comment in `app/cbl/CBSTM03A.CBL` lists the features it exercises: "Mainframe Control block addressing", "Alter and GO TO statements", "COMP and COMP-3 variables", "2 dimensional array" and "Call to Subroutine". It is therefore also a test case for code converters, not only a business program.

## Directory layout

```
app/
  cbl/
    CBSTM03A.CBL       statement writer (text + HTML)
    CBSTM03B.CBL       file-access subroutine
  cpy/
    COSTM01.CPY        TRNX-RECORD: transaction keyed by card + tran id
    CVACT03Y.cpy       CARD-XREF-RECORD
    CUSTREC.cpy        CUSTOMER-RECORD
    CVACT01Y.cpy       ACCOUNT-RECORD
  jcl/
    CREASTMT.JCL       IDCAMS, SORT, REPRO, IEFBR14, CBSTM03A
    COMBTRAN.jcl       SORT + REPRO of TRANSACT backup and SYSTRAN
    TXT2PDF1.JCL       converts the text statement to PDF (see File utilities)
tests/unit/
  test_cbstm03b.py
  cobol/cbstm03b_test.cbl
```

## Key abstractions

| Name | File path | Description |
|:--|:--|:--|
| `TRNX-RECORD` | `app/cpy/COSTM01.CPY` | 350-byte transaction with `TRNX-KEY` = `TRNX-CARD-NUM X(16)` + `TRNX-ID X(16)`, then the rest of the transaction fields. |
| `WS-M03B-AREA` / `LK-M03B-AREA` | `app/cbl/CBSTM03A.CBL`, `app/cbl/CBSTM03B.CBL` | Request block: DD name `X(08)`, operation `X(01)`, return code `X(02)`, key `X(25)`, key length `S9(4)`, data `X(1000)`. |
| Operation codes | `app/cbl/CBSTM03B.CBL` | `O` open, `C` close, `R` sequential read, `K` keyed read. `W` (write) and `Z` (rewrite) are declared as 88-levels but not implemented. |
| `WS-TRNX-TABLE` | `app/cbl/CBSTM03A.CBL` | `WS-CARD-TBL OCCURS 51 TIMES`, each with `WS-TRAN-TBL OCCURS 10 TIMES`; `WS-TRN-TBL-CNTR` holds the per-card counts. |
| `STATEMENT-LINES` | `app/cbl/CBSTM03A.CBL` | 80-byte text lines `ST-LINE0` to `ST-LINE15`. |
| `HTML-LINES` | `app/cbl/CBSTM03A.CBL` | 100-byte HTML lines, most as 88-level constants of `HTML-FIXED-LN` set with `SET ... TO TRUE`. |
| `PSA-BLOCK`, `TCB-BLOCK`, `TIOT-BLOCK`, `TIOT-ENTRY` | `app/cbl/CBSTM03A.CBL` | Overlays used to walk from the PSA to the TIOT and list the step's DD names. |

## How it works

### CREASTMT job steps

| Step | Program | Effect |
|:--|:--|:--|
| `DELDEF01` | IDCAMS | Deletes `TRXFL.SEQ` and `TRXFL.VSAM.KSDS`, then defines `AWS.M2.CARDDEMO.TRXFL.VSAM.KSDS` with `KEYS(32 0)`, `RECORDSIZE(350 350)` |
| `STEP010` | SORT | Reads `TRANSACT.VSAM.KSDS`, `SORT FIELDS=(263,16,CH,A,1,16,CH,A)` (card number, then transaction id), `OUTREC FIELDS=(1:263,16,17:1,262,279:279,50)` moves the card number to the front, giving the `COSTM01` layout |
| `STEP020` | IDCAMS | `REPRO` of the sorted file into `TRXFL.VSAM.KSDS` |
| `STEP030` | IEFBR14 | Deletes the previous `STATEMNT.HTML` and `STATEMNT.PS` |
| `STEP040` | CBSTM03A | DDs `TRNXFILE`, `XREFFILE`, `ACCTFILE`, `CUSTFILE`, `STMTFILE` (`LRECL=80`), `HTMLFILE` (`LRECL=100`) |

The `STMTFILE` DD in `STEP040` has a damaged `SPACE` continuation line (`SPACE=(CYL,(1,1),RLSE), 00,RECFM=FB), ATA.VSAM.KSDS`). Because the parameter ends with a comma followed by a blank, JCL should treat the rest of that line as a comment and continue with the `DSN=` line, but the text looks like leftover editing and is worth cleaning up.

### Program flow

```mermaid
graph TD
    A["Walk PSA, TCB, TIOT; DISPLAY job, step, DD names"] --> B["OPEN STMTFILE, HTMLFILE"]
    B --> C["0000-START dispatch on WS-FL-DD"]
    C --> D["8100 open TRNXFILE, read all into 51 x 10 table"]
    D --> E["8200 open XREFFILE, 8300 CUSTFILE, 8400 ACCTFILE"]
    E --> F["1000-MAINLINE: read next XREF via CBSTM03B"]
    F --> G["Keyed read CUSTFILE and ACCTFILE via CBSTM03B"]
    G --> H["5000 write header, name, address, basic details"]
    H --> I["4000 write each table row for this card, then total"]
    I --> F
```

1. **Control blocks.** The program sets `PSA-BLOCK` at address 0 (`PSAPTR`), follows `TCB-POINT` and `TIOT-POINT`, displays `Running JCL : <job> Step <step>`, then steps through TIOT entries printing each DD name with `valid UCB` or `null UCB`.
2. **ALTER dispatch.** `0000-START` evaluates `WS-FL-DD`. For each file it runs `ALTER 8100-FILE-OPEN TO PROCEED TO 8x00-...-OPEN` and `GO TO 8100-FILE-OPEN`. Each open paragraph sets `WS-FL-DD` to the next name and jumps back to `0000-START`, in the order `TRNXFILE`, `READTRNX`, `XREFFILE`, `CUSTFILE`, `ACCTFILE`; the last one jumps to `1000-MAINLINE`.
3. **Load transactions.** `8100-TRNXFILE-OPEN` and `8500-READTRNX-READ` read the whole sorted file and group it by card into `WS-TRNX-TABLE`. There is no bounds check: more than 51 distinct cards or more than 10 transactions for one card overflow the table.
4. **One statement per cross-reference record.** `1000-MAINLINE` reads `XREFFILE` sequentially, reads the customer by `XREF-CUST-ID` and the account by `XREF-ACCT-ID`, and calls `5000-CREATE-STATEMENT` (text header, HTML header, name and address, account id, current balance, FICO score). `4000-TRNXFILE-GET` scans the table for the card, writes one line per transaction (`6000-WRITE-TRANS`: id, description, amount) in both formats, sums `TRNX-AMT` into the `COMP-3` field `WS-TOTAL-AMT`, and writes `Total EXP:` and the closing lines.

### CBSTM03B

`app/cbl/CBSTM03B.CBL` selects the file by `LK-M03B-DD` (`TRNXFILE`, `XREFFILE`, `CUSTFILE`, `ACCTFILE`; anything else returns at once without touching the area). It runs the requested operation and returns the two-byte file status in `LK-M03B-RC`. `TRNXFILE` and `XREFFILE` are sequential KSDS reads; `CUSTFILE` and `ACCTFILE` are random reads that take the key from `LK-M03B-KEY (1:LK-M03B-KEY-LN)`. Records come back in `LK-M03B-FLDT`. CBSTM03A treats `00` as success (and `04` on open), `10` as end of file, and anything else as an abend.

## COMBTRAN

`app/jcl/COMBTRAN.jcl` has two steps. `STEP05R` sorts the concatenation of `AWS.M2.CARDDEMO.TRANSACT.BKUP(0)` and `AWS.M2.CARDDEMO.SYSTRAN(0)` (the interest transactions from [Interest calculation](features--interest-calculation)) by `TRAN-ID` into `TRANSACT.COMBINED(+1)`. `STEP10` loads that file into `TRANSACT.VSAM.KSDS` with `REPRO`. The job order around it is in [Batch cycle](systems--batch-cycle).

## Running it locally

`tools/batch-programs.toml` lists `CBSTM03A` with `not_runnable = "it reads z/OS control blocks (PSA/TCB/TIOT) starting at address 0"`. It compiles in `make build` but `tools/carddemo.py` refuses to run it. `CBSTM03B` is built as a module and tested directly: `tests/unit/test_cbstm03b.py` builds the `TRXFL` dataset the way `STEP010` would (`statement_transactions`), and drives the subroutine through `tests/unit/cobol/cbstm03b_test.cbl` with request lines. The tests cover sequential reads in key order then status `10`, sequential cross-reference reads, keyed reads with found (`00`) and not found (`23`) keys, an unknown DD name that leaves the area untouched, an unsupported operation, and status `47` when reading a file that was never opened. COMBTRAN and CREASTMT's SORT steps are not emulated. See [Local toolchain](systems--local-toolchain) and [Testing](how-to-contribute--testing).

## Integration points

- Input: the transaction master after [Transaction posting](features--transaction-posting) and COMBTRAN.
- Masters: [Card and cross-reference](records--card-and-xref), [Account and customer](records--account-and-customer).
- Output: `STATEMNT.PS` can be converted to PDF by `app/jcl/TXT2PDF1.JCL` ([File utilities](features--file-utilities)).

## Entry points for modification

- Statement content: `STATEMENT-LINES` and `HTML-LINES` in `app/cbl/CBSTM03A.CBL`, and paragraphs `5000`, `5100`, `5200`, `6000`.
- Table limits: `OCCURS 51` and `OCCURS 10` in `WS-TRNX-TABLE`. Raising them needs no other change, but adding a bounds check in `8500-READTRNX-READ` would prevent silent overflow.
- New file access: add a `WHEN` in `0000-START` of `app/cbl/CBSTM03B.CBL` and extend `tests/unit/test_cbstm03b.py`.
- Keep the control-block walk and `ALTER` if the goal is to keep the sample useful for tooling tests.

## Key source files

| File | Purpose |
|:--|:--|
| `app/cbl/CBSTM03A.CBL` | Statement writer |
| `app/cbl/CBSTM03B.CBL` | File-access subroutine |
| `app/cpy/COSTM01.CPY` | Card-keyed transaction layout |
| `app/jcl/CREASTMT.JCL` | Statement job |
| `app/jcl/COMBTRAN.jcl` | Merge TRANSACT backup and SYSTRAN, reload KSDS |
| `tests/unit/test_cbstm03b.py` | Subroutine tests |
| `tests/unit/cobol/cbstm03b_test.cbl` | COBOL driver for the subroutine |
