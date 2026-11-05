# Fun facts

A few things about CardDemo that are easy to miss when reading the code. Each one points at the file where you can check it. See [lore](lore) for the history and [by the numbers](by-the-numbers) for the statistics.

## The code is older than the repository

The first public commit is dated 2022-08-22, but 72 version stamps in the source say 2022-07-19. The last line of `app/cbl/COACTUPC.cbl` reads `Ver: CardDemo_v1.0-15-g27d6c6f-68 Date: 2022-07-19 23:12:32 CDT`, and `app/cpy/CSUSR01Y.cpy` has the same stamp a few minutes later. The stamps are `git describe` output from an earlier repository: the commit 27d6c6f does not exist in this one, and there are no tags here. The newest stamps, on `app/cbl/CBIMPORT.cbl` and `app/cpy/CVEXPORT.cpy`, say `CardDemo_v2.0-44-gb6e9c27-254 Date: 2025-10-16`.

## A batch program that walks z/OS control blocks from address 0

`app/cbl/CBSTM03A.CBL` (lines 235-284) declares a `POINTER` named `PSAPTR` that is never set, so it is null, and uses it as the address of the z/OS Prefixed Save Area. It reads the TCB pointer at offset 536 of the PSA, the TIOT pointer at offset 12 of the TCB, and then walks the Task I/O Table to display the job name, step name and every DD name with a valid or null UCB. On z/OS address 0 really is the PSA. Anywhere else it is a null pointer, which is why the [local toolchain](systems--local-toolchain) compiles CBSTM03A but marks it not runnable in `tools/batch-programs.toml` and tests its subprogram `app/cbl/CBSTM03B.CBL` instead.

## One program is a fifth of the online code

`app/cbl/COACTUPC.cbl`, the account update screen, has 4,236 lines, twice the next largest program and about 20% of all COBOL in `app/cbl/`. It has also been rewritten twice without anyone changing it: its line endings went from LF to CRLF in October 2022 and back to LF in August 2025, and each time every line showed up in the diff.

## ASCII data with mainframe signs

The files in `app/data/ASCII/` are plain text, but their signed numbers keep EBCDIC zoned-decimal overpunch. The first account in `app/data/ASCII/acctdata.txt` has a balance field `00000001940{`, where `{` means "last digit 0, positive". That is why the local build compiles with `-fsign=EBCDIC` (see the comment in `tools/batch-programs.toml`).

## Zero TODOs, two Hacketts

Searching `app/` for `TODO`, `FIXME` or `HACK` (case-insensitive) finds two matches, and neither is a code comment. Both are in `app/data/ASCII/dailytran.txt`: purchases at the synthetic merchants "Hackett-Kautzer" and "Pagac-Hackett". The application code has no to-do markers at all. It does have the typo "tractionsaction" in the header of `app/cbl/COBIL00C.cbl` (line 6), which the inventory generator copies faithfully into `docs/inventory.md`.

## AWS.M2 is the high-level qualifier

The data sets use the high-level qualifier `AWS.M2`: 122 of the 124 `DSN=` references in `app/jcl/` start with it (the other two point at `OEM.CICSTS` product libraries), the EBCDIC sample files are named like `app/data/EBCDIC/AWS.M2.CARDDEMO.ACCTDATA.PS`, and the README's install table uses `AWS.M2` as the HLQ. M2 is the common short name for AWS Mainframe Modernization, the service CardDemo was written to exercise; its runtime samples live in `samples/m2/`. And `app/cpy/UNUSED1Y.cpy`, the one copybook nobody copies, has the same 80-byte shape as the user security record in `app/cpy/CSUSR01Y.cpy` (8-byte id, two 20-byte names, 8-byte password, 1-byte type, 23 bytes of filler), with every field renamed `UNUSED-*`.
