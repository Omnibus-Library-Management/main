# The Library: build brief for coding sessions

## What The Library is

The Library is a web application for one household. It is one catalogue of Nik's printed books, ebooks and audiobooks. Works are held in The Library. Editions stay where they are kept now: ebooks in calibre, audiobooks in the audio files that Emby plays, and printed books in The Library. A person finds a work, sees its editions by medium and is told where the copies are.

The system has three processes built from one codebase (the portal, the sync service and the workers) and one PostgreSQL 16 database with pgvector. calibre and Emby are used as they are. Nik is the product owner and the end user. What reaches him must install and run by numbered steps.

The repository is `main` in the GitHub organisation Omnibus-Library-Management. It is public, so catalogue data, addresses and secrets stay out of it, and test data is made up.

## Where things are

| What | Where |
| --- | --- |
| The plan: releases, work packages N01 to N25, gates, open decisions | https://claude.ai/artifact/HBJ3VKZM6BNbwDN32Y7usB |
| The build reference: requirements, architecture, stories, traceability | https://claude.ai/artifact/RBiEDfBMtDepC9z31KPRYV |
| Prototype of the screens | https://claude.ai/artifact/QYQmKk5tUhWzT1DfLpECgq |
| Design tokens for the palettes Iris, Jade and Ember, light and dark | `design/tokens.css` |
| State of the build | `BUILD-STATUS.md` |
| Threat model | `docs/threat-model.md` |
| Decision records | `docs/decisions/` |

Story text and acceptance criteria are in the build reference.

## Releases

| Release | Content | Written outside The Library |
| --- | --- | --- |
| 0 | Checks on Nik's systems, repository and pipeline, prototype trial | Nothing |
| 1 | Search and pages for ebooks and audiobooks, Review, sign-in, backups | Nothing |
| 2 | Tag writer, sync writing, keys and links in calibre and Emby, HTTPS | From any place |
| 3 | Migration, printed books, lending, curation tools, cut-over | From any place |
| 4 | Editing in the portal, the ontology in The Library, sharing | From any place |
| 5 | Search by meaning | From any place |
| Later | The NAS move, online libraries, Dutch, French and German | |

Work goes one work package at a time, in the order of the plan. Before a work package starts, the lead session checks that the work packages it depends on are done and that the decisions it needs are answered. A build agent works from a brief for each story, and a review agent checks the pull request. Nik installs and uses a release before the next one starts.

## Rules that must hold

1. Work test first. Every acceptance criterion has a named test, and the test was seen to fail before the code was written.
2. Nothing is written to calibre, to Emby or to the audio files before release 2. In release 1 the connectors read.
3. The real libraries are never used for experiments. The test copies are in the test folder named in the local settings. Tests in the pipeline run on recorded responses and made-up data.
4. `library.db`, the database of the current app, is never overwritten. The migration runs on a working copy made from a backup.
5. Audio tags are written by one tag writer under one lock, with a backup before the write, safe replacement and read-back. No other code writes tags.
6. A change is written to its source first and read back. The mirrors are updated after that, through the outbox.
7. Nothing is deleted on Nik's computer. Unwanted files are moved to a `_to_delete` folder beside them, and Nik is told.
8. Interface text, in British English, goes through the language process: the language standard, ISO 24495-1, then a review by an independent agent.
9. A new page passes axe-core at three widths in the light and dark themes, and its main task is completed with the keyboard alone (WCAG 2.2 AA).
10. Code is self-documenting: plain names, small functions, types, and comments that say why.
11. Documentation and decision records are updated in the same pull request as the code.
12. Secrets are kept in Windows Credential Manager and never written to the repository, the database, a log or a page.
13. Dependencies are locked with hashes, and Renovate proposes the updates.

## Definition of done for a story

A story is done when these are true:

- The tests for its acceptance criteria were written first and seen to fail, and they pass with the coverage floors met.
- The pipeline's checks pass on Windows and Linux, with the security scans.
- The pull request names the story and lists its criteria with their tests.
- New interface text has been through the language process, and new pages pass the accessibility checks.
- A review agent has checked the change against the story and its requirements.
- Documentation and decision records affected by the story are updated in the same pull request.

A work package is done when its stories are merged and its condition under Done when in the plan is met.

## When something is unclear

Stop and ask Nik. Do this when a criterion can be read in two ways, when the plan and the build reference disagree, when an open decision is needed, or when a rule above would have to be broken. Write the question in `BUILD-STATUS.md` in plain words, with the options and what each would change. Do not guess, and do not go on with work that depends on the answer.
