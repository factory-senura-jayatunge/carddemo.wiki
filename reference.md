# Reference

This section collects lookup material for CardDemo: every configuration surface with its keys and defaults, a one-table summary of every data structure, and the dependencies the code needs on the mainframe, on a workstation and in CI. For the generated cross-reference of programs, copybooks, mapsets, CSD definitions and jobs, read `docs/inventory.md`, which `python3 scripts/gen_inventory.py` regenerates and `make docs-check` keeps current.

## Pages

| Page | Contents |
|:--|:--|
| [Configuration](reference--configuration) | `.env.example` variables, Makefile variables, `tools/batch-programs.toml` sections, `tests/test-config.toml`, `cobol-lint.json`, the dev container, workflow settings, and the mainframe-side settings (HLQ, CSD groups, CICS transaction IDs, DB2 plans). |
| [Data models](reference--data-models) | One table of every VSAM and sequential file record, plus the DB2 tables, IMS segments, MQ message layouts and the export record. Links to [Records](records) for field detail. |
| [Dependencies](reference--dependencies) | Mainframe products and utilities, the local toolchain (GnuCOBOL 3.2, Python 3.11, make), the dev container base image, and the pinned GitHub Actions with Dependabot policy. |

## Generated inventory

`docs/inventory.md` is the authoritative list of which program copies which copybook, which job runs which program and which CSD group defines which resource. It is produced by `scripts/gen_inventory.py` (see [Docs automation](systems--docs-automation)); never edit it by hand. Check a copybook's "Used by programs" row there before changing a layout.

## Related pages

- [Glossary](overview--glossary) for mainframe terms such as HLQ, KSDS, PSB and DCLGEN.
- [Local toolchain](systems--local-toolchain) for how the configuration files are used at build and run time.
- [Maintainers](maintainers) for who owns each part of the repository.
