# Shims and drivers

The batch programs call a few z/OS services that do not exist under GnuCOBOL: two Language Environment callable services and two assembler routines. The toolchain replaces each with a small COBOL module in `tools/shims/`, and adds one driver, `tools/drivers/PARMRUN.cbl`, to pass a JCL `PARM` to programs that expect one.

Active contributors: factory-senura-jayatunge

Part of [Local toolchain](systems--local-toolchain). The shims are listed under `[[shim]]` and the driver under `[[driver]]` in `tools/batch-programs.toml` (see [Build and manifest](systems--local-toolchain--build-and-manifest)). They are not part of CardDemo and are built only locally.

## How a call reaches a shim

```mermaid
graph LR
    A["CBTRN02C and other batch programs"] -->|"CALL 'CEE3ABD'"| S1["lib/CEE3ABD"]
    B["CBACT01C"] -->|"CALL 'COBDATFT'"| S3["lib/COBDATFT"]
    C["COBSWAIT"] -->|"CALL 'MVSWAIT'"| S4["lib/MVSWAIT"]
    D["CSUTLDTC"] -->|"CALL CEEDAYS"| S2["lib/CEEDAYS"]
    P["bin/PARMRUN"] -->|"CALL program USING parm"| E["lib/CBACT04C"]
```

Shims compile as modules into `build/<variant>/lib/`. The runner sets `COB_LIBRARY_PATH` to that directory, so a dynamic `CALL 'NAME'` loads the shim at run time just as z/OS would load the real service.

## Shims

| Shim | Replaces | Callers | Local behaviour |
|:--|:--|:--|:--|
| `tools/shims/CEE3ABD.cbl` | LE CEE3ABD (abnormal termination) | CBACT01C-04C, CBCUS01C, CBTRN01C-03C, CBEXPORT, CBIMPORT, CBSTM03A | Prints `CEE3ABD: USER ABEND Unnnn` on stderr and ends the run unit with RC 16. Accepts the `USING ABCODE, TIMING` form and the no-argument form used by CBEXPORT, CBIMPORT and CBSTM03A. |
| `tools/shims/CEEDAYS.cbl` | LE CEEDAYS (date to Lilian day number, 15 Oct 1582 = day 1) | `app/cbl/CSUTLDTC.cbl` | Parses picture strings built from `YYYY`, `MM`, `DD` and separators. Returns the Lilian day via `FUNCTION INTEGER-OF-DATE + 6653`, shifting years before 1601 by 400 years. On error it fills a 12-byte LE feedback token with severity 3, the message number (2507, 2508, 2513, 2517, 2518, 2520), flags `X'59'` and facility `CEE` in EBCDIC, which is what CSUTLDTC compares. |
| `tools/shims/COBDATFT.cbl` | `app/asm/COBDATFT.asm` (date format conversion) | `app/cbl/CBACT01C.cbl` | Uses `app/cpy/CODATECN.cpy`. Type 1 converts `YYYYMMDD` to `YYYY-MM-DD`, type 2 the reverse. Other combinations set `INVALID INPUT`. Like the assembler, it changes only the converted bytes of the output. |
| `tools/shims/MVSWAIT.cbl` | `app/asm/MVSWAIT.asm` (`STIMER WAIT,BINTVL=`) | `app/cbl/COBSWAIT.cbl` | Multiplies the centisecond argument by 10,000,000 and calls `CBL_GC_NANOSLEEP`. |

CSUTLDTC is called by the online programs CORPT00C and COTRN02C, which are not built locally; it and CEEDAYS are exercised by unit tests (see [Testing](how-to-contribute--testing)). The assembler originals are described in [Batch cycle](systems--batch-cycle) and [File utilities](features--file-utilities).

## PARMRUN driver

On z/OS, `EXEC PGM=CBACT04C,PARM='2022071800'` passes the program a halfword binary length followed by the text. `app/cbl/CBACT04C.cbl` reads it through `PROCEDURE DIVISION USING EXTERNAL-PARMS` with `PARM-LENGTH PIC S9(04) COMP`. A GnuCOBOL executable gets command-line arguments instead, so CBACT04C is built as a module and started through PARMRUN:

```text
build/release/bin/PARMRUN CBACT04C 2022071800
```

`tools/drivers/PARMRUN.cbl`:

1. Reads the argument count. With no arguments it prints `usage: PARMRUN <program> [<parm>]` and returns 16.
2. Takes the program name (up to 8 characters) and the optional PARM text (up to 100 characters), and sets the halfword length to the text length without trailing spaces (0 when absent).
3. Does `CALL WS-PROGRAM USING WS-PARM-AREA`. If the module is not found in `COB_LIBRARY_PATH` it prints an error and returns 16.
4. Ends with `STOP RUN`, so the called program's `RETURN-CODE` becomes the process exit status.

The runner uses PARMRUN for every `[[program]]` with `type = "module"` that a job names (`run_job`, `tools/carddemo.py:533-536`); today only INTCALC does. `tests/unit/test_parmrun.py` checks the usage and unknown-program paths.

## Entry points for modification

- A new LE service or assembler routine: write a COBOL module with the same `PROGRAM-ID` and linkage, add a `[[shim]]` with `replaces`, and test it. Keep the linkage identical to what callers pass, as CEEDAYS does with its feedback token.
- A new program that takes a PARM: give it `type = "module"` in `tools/batch-programs.toml` and set `parm=` on its `Job`.

## Key source files

| File | Purpose |
|:--|:--|
| `tools/shims/CEE3ABD.cbl` | Abend stand-in, RC 16. |
| `tools/shims/CEEDAYS.cbl` | Lilian date conversion with LE feedback codes. |
| `tools/shims/COBDATFT.cbl` | COBOL port of the date-format assembler routine. |
| `tools/shims/MVSWAIT.cbl` | COBOL port of the STIMER wait routine. |
| `tools/drivers/PARMRUN.cbl` | Passes a halfword-length PARM to a module. |
| `tests/unit/test_parmrun.py` | PARMRUN error-path tests. |
