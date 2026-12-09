# Threat model for release 0

Written on 9 December 2026 from the architecture of the build reference and the plan. Nothing in it has been checked on Nik's PC. It is reviewed at every gate (E01-007, E02-018). Statements marked (assumption) could not be confirmed from the files.

## Assets

| Asset | Why it matters |
| --- | --- |
| The audio files and their tags | The source of audiobook metadata. A bad write is hard to undo |
| calibre's library and metadata.db | The source of ebook metadata |
| Emby's database | Links, collections and played state. Music, TV and films must stay unchanged |
| The Library's database | The catalogue, accounts, PIN hashes, the change log and the audit trail |
| `library.db` of the current app | Nik's printed-book catalogue until the cut-over |
| The keys for calibre and Emby, the DNS token | Kept in Windows Credential Manager |
| The release path | A signed installer, and an updater on Nik's PC |
| The test copies, in the test folder named in the local settings | A small number of calibre records and audiobooks copied from the real libraries, for trials |

## Entry points

| Entry point | Who can reach it |
| --- | --- |
| The portal, on port 8000 until HTTPS, then Caddy on 443 | Devices on the home network, and Tailscale devices from release 2 |
| Edits made in calibre, Emby or the files | Anyone with a writing account in those applications, and any program on the PC |
| The local job endpoint for tag writes | Programs on the PC (assumption: it listens on 127.0.0.1) |
| Uploaded photographs, and HTML from calibre and enrichment sources | Nik, and outside services |
| The public repository, its workflows and dependencies | Anyone on the internet |
| The updater | The release workflow |

## Threats, controls and gaps

| # | STRIDE | Threat | Existing controls | Gap |
| --- | --- | --- | --- | --- |
| T1 | Information disclosure, spoofing | Before HTTPS, in release 1, the portal is reached over plain HTTP. A PIN or a session cookie can be read by another device on the home network | Review, Send and connection settings work on the PC alone until HTTPS (E12-007). The firewall port is open on the private profile | Accepted for release 1. Open: whether sign-in from other devices is also refused until HTTPS |
| T2 | Tampering, repudiation | From release 2, an edit made in calibre, Emby or the files is applied to the source and the mirrors without review (Nik, 8 December). A wrong or unwanted edit spreads | Contentious kinds wait in Review (FR-SYN-05). The safety stop. Preview before Send, one book first. An append-only change log with undo for 30 days. Backups before writes | An edit from the applications counts as made with the edit grant, and no person is named in the log. The roles and groups in calibre and Emby are reviewed before anyone other than Nik is given access. Until then Nik alone has writing accounts (assumption) |
| T3 | Tampering, denial of service | Two writers on the audio files damage files or lose tags | One tag writer under one lock, a backup for every book, safe replacement, read-back and restore | A program outside The Library can still write tags. The next check finds this and does not prevent it |
| T4 | Elevation of privilege | A household reader reaches Review, editing or settings | Grants checked on the server for every request. Probes without a session and as a reader in the pipeline | None known |
| T5 | Spoofing | A PIN is guessed | PBKDF2-HMAC-SHA256 with 600,000 rounds, a lock after five wrong PINs, server-side sessions | A PIN is short. Acceptable on a home network that is not reachable from the internet |
| T6 | Tampering | Cross-site request forgery, or script in a calibre description | Anti-forgery tokens. A strict Content-Security-Policy. HTML cleaned on the server with nh3 | None known |
| T7 | Information disclosure | Catalogue data, an address or a secret is committed to the public repository | A guard in the pipeline, gitleaks over the whole history, made-up test data | The test copies hold real records and must stay outside the repository. The guard reads the name of the test folder from the local settings |
| T8 | Tampering | A compromised action or dependency reaches a release | Workflows with `permissions: {}`, actions pinned to commit SHAs, Harden-Runner, the seven-day rule, hashes, and signatures verified by the updater | The repository settings are made by hand in release 0 and are not yet checked by script |
| T9 | Information disclosure | The keys for calibre and Emby, or the DNS token, are read | Windows Credential Manager through keyring, read when used. Scans of the logs. Never in the database, a log or a page | A program that runs as Nik's Windows user can read them. The Emby key and the calibre account should be made for The Library, with the rights it needs (assumption: both can be limited) |
| T10 | Tampering | An experiment is run on the real libraries, or `library.db` is overwritten | Release 1 reads. The migration runs on a working copy made from a backup. Emby is tried on a test library | The rule is a working rule. No check yet stops a session from opening the real paths |

## Accepted risks at release 0

T1 for the length of release 1, T5, and the first gap of T9. Nik confirms them at gate 1.

## To do in release 0

- Confirm the assumptions on Nik's PC and correct this file.
- Decide the open point of T1.
- Add the checks named under T7, T8 and T10 to stories, or record the gaps as accepted.
