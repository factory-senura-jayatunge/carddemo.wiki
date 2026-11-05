# Security

CardDemo is a demo application with demo security: an application-level sign-on against a VSAM file of clear-text passwords, a user/admin flag that only the menus look at, and synthetic but realistic PII and card data. This page maps the trust boundaries, lists what the code does and does not enforce, and summarizes the repository's policies for sensitive data, secrets, vulnerability reports and CI.

The policies themselves are in `docs/security/secrets.md` and `docs/security/data-handling.md`. Treat the gaps below as reasons to run CardDemo only in a private test region.

## Trust boundaries

```mermaid
graph LR
  T["3270 terminal"] -->|"CC00"| SG["COSGN00C sign-on"]
  SG -->|"READ by user id"| U[("USRSEC VSAM, clear-text passwords")]
  SG -->|"type A: XCTL"| AM["COADM01C admin menu"]
  SG -->|"type U: XCTL"| MM["COMEN01C main menu"]
  AM --> UA["COUSR00C-03C user admin"]
  MM --> FN["Account, card, transaction, bill pay programs"]
  MM --> RP["CORPT00C report request"]
  RP -->|"WRITEQ TD JOBS"| IR["JES internal reader"]
  B["Batch jobs (JES user)"] --> V[("VSAM masters, GDGs, SYSOUT")]
  FN --> V
```

| Boundary | What protects it | Where |
|:--|:--|:--|
| Terminal to CICS | Whatever the site's CICS and RACF setup provides. The CSD defines all 18 transactions with `RESSEC(NO)` and `CMDSEC(NO)`. `samples/jcl/RACFCMDS.jcl` shows one sample `RALT GCICSTRN` and one `CONNECT` command. | `app/csd/CARDDEMO.CSD`, `samples/jcl/RACFCMDS.jcl` |
| CICS to the application | `COSGN00C` checks a user ID and password against `USRSEC`. This is application logic, not a CICS or RACF sign-on. | `app/cbl/COSGN00C.cbl` |
| User to admin functions | The user type in the COMMAREA decides which menu `COSGN00C` transfers to. Nothing after that checks it. | `app/cpy/COCOM01Y.cpy`, `app/cbl/COADM01C.cbl` |
| Online to batch | `CORPT00C` writes JCL to the extra-partition TDQ `JOBS` (`DDNAME(INREADER)`, "SUBMIT JOBS FROM CICS"), so a signed-on user can cause a batch job to be submitted. | `app/cbl/CORPT00C.cbl`, `app/csd/CARDDEMO.CSD` |
| Batch to data | Dataset access is up to the site's security manager. `docs/security/data-handling.md` recommends a RACF dataset profile on `AWS.M2.CARDDEMO.**`. | `app/jcl/` |

## Sign-on and user types

`COSGN00C` (transaction CC00) receives the sign-on map, upper-cases the user ID and the password with `FUNCTION UPPER-CASE`, reads `USRSEC` by user ID, and compares `SEC-USR-PWD` with the entered value byte for byte (`app/cbl/COSGN00C.cbl:132-136`, `:223`). On a match it copies `SEC-USR-TYPE` into `CDEMO-USER-TYPE` and transfers control with `XCTL` to `COADM01C` when the type is `A` (88-level `CDEMO-USRTYP-ADMIN`) or to `COMEN01C` otherwise (`:227-240`). Distinct messages for "User not found" (RESP 13) and "Wrong Password" let a caller find out which user IDs exist.

There is no hashing, lockout, expiry or audit trail. The record layout `SEC-USER-DATA` is in `app/cpy/CSUSR01Y.cpy`; see [User security](records--user-security) for the layout and [Sign-on and menus](features--sign-on-and-menus) for the flow.

### Demo seed users

`README.md` documents `ADMIN001` (admin) and `USER0001` (user), both with password `PASSWORD`. `docs/security/secrets.md` lists all ten seed users (ADMIN001-ADMIN005, USER0001-USER0005, all `PASSWORD`) and where they appear: the in-stream data of `app/jcl/DUSRSECJ.jcl` and `app/jcl/ESDSRRDS.jcl`, `app/data/EBCDIC/AWS.M2.CARDDEMO.USRSEC.PS`, and the user data inside both `samples/m2/` archives. They are public demo data. A real deployment deletes or replaces them before the region is reachable, ideally moving authentication to RACF.

## Missing authorization checks

These come from reading the code; none of them is covered by a test, because the online programs cannot run locally.

- **Admin programs check only for a COMMAREA.** `app/cbl/COADM01C.cbl` and the user administration programs `app/cbl/COUSR00C.cbl` to `app/cbl/COUSR03C.cbl` start with `IF EIBCALEN = 0` and send the user to sign-on when there is no COMMAREA. None of them tests `CDEMO-USRTYP-ADMIN`. A grep of `app/cbl/` finds the only user type tests in `COSGN00C` (routing) and `COMEN01C`.
- **The main menu's admin-only flag never fires.** `COMEN01C` refuses an option when the user is type `U` and the option's `CDEMO-MENU-OPT-USRTYPE` is `A` (`app/cbl/COMEN01C.cbl:136-142`), but all 11 options in `app/cpy/COMEN02Y.cpy` are `'U'`.
- **User type is overwritten.** The account and card programs (`app/cbl/COACTVWC.cbl`, `app/cbl/COACTUPC.cbl`, `app/cbl/COCRDLIC.cbl`, `app/cbl/COCRDSLC.cbl`, `app/cbl/COCRDUPC.cbl`) `SET CDEMO-USRTYP-USER TO TRUE` before they transfer control, so an admin who goes through them comes back as a user.
- **No data-level filtering.** The card list header comment in `app/cbl/COCRDLIC.cbl` describes admin and user filtering, but the program filters only by the account or card number typed on the screen. The account and card programs do not restrict which account or card a signed-on user can open.
- **User type is not validated on add or update.** `app/cbl/COUSR01C.cbl` rejects a blank user type but stores any other character (`:142-158`); `app/cbl/COUSR02C.cbl` does the same on update.

More online defects with a security angle (no locking on the next transaction ID, bill pay rewriting the account even when the transaction write fails) are on [Pitfalls](background--pitfalls).

## Passwords in clear text

- `SEC-USR-PWD` is `PIC X(08)` in clear text in `USRSEC`.
- `app/cbl/COUSR01C.cbl` writes the typed password unchanged (`:157`). Because sign-on upper-cases the entered password, a password stored with lower-case letters may never match. Whether the terminal already folds input to upper case depends on the terminal definition, so this is not verified.
- `app/cbl/COUSR02C.cbl` moves the stored password into the `PASSWD` field of map COUSR02 (`:169`). The field is `ATTRB=(DRK,FSET,UNPROT)` in `app/bms/COUSR02.bms`, so it is invisible on screen but still sent in the 3270 data stream.

`docs/security/secrets.md` asks a modernized sign-on to store salted hashes and never send stored passwords to a screen.

## Sensitive data handling

The record layouts carry the same kinds of data a production card system holds: SSN, government ID, date of birth, name and address, phone numbers, EFT account ID and FICO score (`CVCUS01Y`, `CUSTREC`), card numbers (`CVACT02Y`, `CVACT03Y`, `CVTRA05Y`, `CVTRA06Y`), the CVV (`CARD-CVV-CD` in `CVACT02Y`), and the same fields again in the export layout `CVEXPORT` and the authorization module's IMS and MQ layouts. All bundled data is synthetic.

`docs/security/data-handling.md` has the full field inventory, where the data surfaces today (account screens show the full SSN, card screens the full card number, the READ* jobs display whole records, `DALYREJS` and `EXPORT.DATA` carry card numbers and the CVV), and the rules for changes:

- Never DISPLAY, log or trace a CVV, password, SSN or government ID, and never DISPLAY a whole record or group that contains one.
- Mask card numbers to the last four digits in messages, screens and reports.
- Extracts that leave the system carry only the fields the receiver needs.
- Use synthetic test data only.

It also covers retention (GDGs keep five generations; master files, `AUTHFRDS` and exports have no purge), the deletion path for one customer's data, and GDPR, CCPA and PCI DSS points for real deployments. PCI DSS forbids storing the CVV after authorization, and CardDemo stores it in the card master and copies it into the export file.

### The sensitive-display lint rule

`scripts/cobol_lint.py` enforces the DISPLAY rules with the `sensitive-display` rule, severity `error` in `cobol-lint.json`. Its 14 regular expressions under `rules.sensitive-display.field_patterns` are matched against upper-case data names; a group item that contains a matching field counts too. The existing violations are recorded in `cobol-lint-baseline.json` for five programs: `app/cbl/CBACT02C.cbl`, `app/cbl/CBACT03C.cbl`, `app/cbl/CBCUS01C.cbl`, `app/cbl/CBTRN01C.cbl` and `app/cbl/CBTRN03C.cbl`. Any new finding fails `scripts/lint.sh`, the pre-commit hook and CI. The baseline may only shrink. See [COBOL linter](systems--cobol-linter).

```sh
python3 scripts/cobol_lint.py lint --rule sensitive-display --no-baseline
```

## Secrets policy

From `docs/security/secrets.md` and the repository configuration:

| Item | Rule |
|:--|:--|
| Real credentials, hosts, keys | Never in source, JCL, data or docs. The only credential values in the tree are the demo passwords. |
| `app/jcl/FTPJCL.JCL` | Placeholder host `MY.FTP.SERVER.COM`; the login comes from the `NETRC` DD (`&SYSUID..NETRC`), a data set readable only by its owner (`ADDSD 'userid.NETRC' UACC(NONE)`). Earlier revisions in git history had an in-stream server, user ID and password for the original demo site; rotate them if they were ever valid for a server you run. |
| Legacy FTP scripts in `scripts/` | `tnftp` reads `~/.netrc`, kept outside the repository with mode 0600. |
| `.env` | Git-ignored (`.env`, `.env.*`, with `!.env.example`). `.env.example` holds only variable names and defaults (business date, build and data directories, test runner settings). See [Configuration](reference--configuration). |
| `.gitignore` | Also ignores `.netrc`, `*.netrc`, `*.pem` and `*.key`. |
| `samples/m2/mf/CardDemo_runtime.zip` | `app_config.json` refers to database credentials through `secret-manager-arn` entries (AWS Secrets Manager). The ARNs contain the original AWS account ID; point them at your own secrets. |
| `app/scheduler/CardDemo.controlm` | Jobs carry the original author's user ID in `CREATED_BY` and `RUN_AS`. Change `RUN_AS` to your scheduler ID. |
| A committed secret | Rotate it first, then remove it, then ask a maintainer in `.github/CODEOWNERS` whether history must be rewritten. |

## Reporting vulnerabilities

Report security issues through the AWS vulnerability reporting page (https://aws.amazon.com/security/vulnerability-reporting/), not in a public GitHub issue. `CONTRIBUTING.md` ("Security issue notifications"), `README.md` and `docs/security/secrets.md` all say this. There is no `SECURITY.md` file.

## CI and supply chain

The workflows are described on [CI and release](systems--ci-and-release). Their security-relevant settings:

- **Least-privilege tokens.** Every workflow sets `permissions: contents: read` at the top. Only the `publish` job of `.github/workflows/release.yml` gets `contents: write`, and only the `sync` job of `.github/workflows/label-sync.yml` gets `issues: write`. The release is created with `github.token`; label sync uses `secrets.GITHUB_TOKEN`. No other secrets are used.
- **Pinned actions.** Every `uses:` line pins a full 40-character commit SHA with a `# vX.Y.Z` comment. `tests/unit/test_workflows.py` fails if an action is pinned to a tag or uses different pins in different workflows.
- **Separated build and publish.** The release builds and tests with read-only permission and passes `dist/` to the publish job as an artifact. `gh release create --verify-tag` refuses a tag that does not exist on the remote. The archive is reproducible and has a `SHA256SUMS` file.
- **Dependabot.** `.github/dependabot.yml` checks GitHub Actions and the dev container base image weekly, grouped into one pull request each, with a 7-day cooldown before proposing a new release.
- **Pinned toolchain.** `.devcontainer/Dockerfile` pins the Debian 13 (trixie) base image by digest, and `tools/apt-packages.txt` pins `gnucobol3=3.2-3`. The Python tooling uses only the standard library, so there are no Python dependencies to audit.
- **Label sync on pull requests** runs as a dry run, and `skip-delete: true` keeps labels that are not in `.github/labels.yml`.

## Key source files

| File | Purpose |
|:--|:--|
| `docs/security/secrets.md` | Credentials in the repository, FTP NETRC setup, CI and leak handling. |
| `docs/security/data-handling.md` | Sensitive field inventory, display and extract rules, retention, privacy law notes. |
| `app/cbl/COSGN00C.cbl` | Sign-on against `USRSEC` and routing by user type. |
| `app/cpy/CSUSR01Y.cpy` | `SEC-USER-DATA` layout with the clear-text password. |
| `app/cpy/COCOM01Y.cpy` | COMMAREA with `CDEMO-USER-TYPE` (`A` or `U`). |
| `app/cbl/COADM01C.cbl`, `app/cbl/COUSR00C.cbl`-`app/cbl/COUSR03C.cbl` | Admin menu and user administration, with no admin check. |
| `app/csd/CARDDEMO.CSD` | Transactions with `RESSEC(NO)` and `CMDSEC(NO)`, TDQ `JOBS`. |
| `samples/jcl/RACFCMDS.jcl` | Sample RACF commands. |
| `app/jcl/FTPJCL.JCL` | FTP job that takes its login from NETRC. |
| `cobol-lint.json`, `cobol-lint-baseline.json` | `sensitive-display` patterns and the recorded findings. |
| `.gitignore`, `.env.example` | Ignored secret files and the committed environment template. |
| `.github/workflows/*.yml`, `.github/dependabot.yml`, `tests/unit/test_workflows.py` | CI permissions, pins and their test. |
