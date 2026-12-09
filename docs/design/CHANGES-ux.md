# UX and interaction review: findings and changes

Date: 8 December 2026. Scope: the 41 screens in `project/`, plus `canvas.json`. One screen was added (`EditionEbook.dc.html`), so there are now 42. No screen was removed or renamed. Colour, type and decoration were left alone except where noted under "For the visual designer".

Severity: **High** means a task could not be finished by following links. **Medium** means the task could be finished, with a wrong first click, a dead end after the last step, or a failed accessibility pattern. **Low** means an inconsistency.

Counts: 24 findings repaired, 16 left open.

## 1. Findings and repairs, by task

### (a) Find a named book and say where it is

| # | Severity | Finding | Change | Files |
|---|---|---|---|---|
| 1 | High | The search box in the header had no control to run a search, so the first click of this task led nowhere. Search results were reachable only through the count tiles on Home. | A "Search" link was added inside the header search form. It opens Search results (SearchB in direction B). | The 34 screens that have the header search box |
| 2 | Low | The same series was held in different formats on different screens (Silverthorn as an ebook and audiobook on Series and To accession, as a printed book on Home, Work, Search, People and Shelves). | Series and To accession now agree with the other screens. | Series, Accession |

### (b) Say which formats of a work are held

| # | Severity | Finding | Change | Files |
|---|---|---|---|---|
| 3 | High | On the Work page, all three editions opened the printed edition. The audiobook edition page existed and was not linked from Work. | Each edition has its own link (`e.href` in `renderVals`). The audiobook opens EditionAudio. | Work, WorkB |
| 4 | High | There was no screen for an ebook edition. Every ebook link opened the printed edition. | New screen `EditionEbook.dc.html`, built from EditionAudio, with the facts FR-PAGE-02 lists for an ebook and "calibre" as the source of each. Added to `canvas.json` on the page "new" at x 3040, y 1300. | EditionEbook (new), canvas.json |
| 5 | Medium | Links to "an ebook" and "an audiobook" on the printed edition page pointed to the page itself. On the audiobook page "an ebook" was not a link. The phone work page, the Links page and History had the same fault. | The links open EditionEbook and EditionAudio. | Edition, EditionAudio, PhoneBook, Graph, History |

### (c) Find the next unread book of a series

| # | Severity | Finding | Change | Files |
|---|---|---|---|---|
| 6 | High | The Series page was not linked from Home or from Work. It was reachable only from the audiobook edition. | Home: the series name in "Series you are reading" opens the Series page. Work: "Open the series page" beside the reading-order heading. | Main, MainB, Work, WorkB |
| 7 | High | The Series page did not say what had been read, so the next unread work could not be found there. | A "Your reading" column in both tables, and a sentence under the title that names the work being read and the next work not read. | Series |

### (d) Find the books by a person in a given role

| # | Severity | Finding | Change | Files |
|---|---|---|---|---|
| 8 | Medium | A person's works were listed with the role as text, with no way to list one role. | A "Role" select above the Works list. It filters the list, and a status line says when no works are held in the chosen role. | People |

### (e) Decide one Review proposal

The route works: Review in the header, the card, a decision, the status line with Undo. One point is left open (section 3, item 4).

| # | Severity | Finding | Change | Files |
|---|---|---|---|---|
| 9 | Low | The radio button for "your own value" on the merge screen was smaller than 24 by 24 pixels and stands outside a label. | Sized to 24 by 24. | Merge |

### (f) Change the name of a bookcase

| # | Severity | Finding | Change | Files |
|---|---|---|---|---|
| 10 | Medium | "Save the changes" gave no status message (FR-EDIT-02, NFR-USE-03). | Selecting it shows a status message with a link to Shelves. | LibrarySettings |

## 2. Findings and repairs, other walks and checks

### First run, signing in, lending, shelf check

| # | Severity | Finding | Change | Files |
|---|---|---|---|---|
| 11 | Medium | Sign in was a dead end. | "Sign in" opens Home. | SignIn |
| 12 | Low | Setup says "You can leave and come back later" and had no link out. Home before printed books are moved in (MainR1) had no inbound link, and its own Home links opened the later Home. | Setup has "Leave setup and go to Home", which opens MainR1. MainR1 links to itself for Home. | Setup, MainR1 |
| 13 | Medium | Loans had no way back, and "Lend it" and "Cancel" led nowhere. No item was marked in the main navigation. | Breadcrumb "Shelves › Loans". Both controls return to the copy. Shelves is marked as the current section. | Loans |
| 14 | Medium | "Finish the check" on the phone was a dead end. | It returns to Shelves. | PhoneShelfCheck |

### Navigation and wiring

| # | Severity | Finding | Change | Files |
|---|---|---|---|---|
| 15 | High | To accession had no inbound link. | Add books and To accession share a menu under the page title, in the pattern of the Insight menu. Add is marked in the main navigation on To accession. | Add, Accession |
| 16 | High | Searches had no inbound link. | "Searches" is the fifth item of the Insight menu on all five screens. Insight has "See all searches" under its list of searches with no results. Insight is marked in the main navigation on Searches. | Insight, Tasks, Evidence, History, SearchLog |
| 17 | Low | Search results: other states had no inbound link. | The search "magican" in Searches opens it. | SearchLog |
| 18 | Low | The dark-theme results had no inbound link, and their own links left the theme. | Your settings has "See search results in the dark theme" under Appearance. Links inside SearchDark stay on it. | Settings, SearchDark |
| 19 | Medium | Direction B screens linked into the first direction, so the three could not be walked as a set. | Home, Search and Work links inside MainB, SearchB and WorkB stay in direction B. | MainB, SearchB, WorkB |
| 20 | Low | Places and journals had no way back to Browse and no item marked in the main navigation. | Breadcrumb "Browse › Places and journals". Browse is marked as the current section. | Places |
| 21 | Low | On Tasks, Dating tools, History and the merge screen, the parent item in the main navigation had `aria-current="page"`, though the page is a different one. | Changed to `aria-current="true"`. | Tasks, Evidence, History, Merge |
| 22 | Low | Bare `href="#"` where a screen or a button was meant. | To accession: the three kinds of item link to the screen itself, as Add does. "Add to To Obtain" on Series and Searches is a button, as on Work and Home. | Accession, Series, SearchLog |

### Interaction patterns (NFR-ACC-02 to 06)

| # | Severity | Finding | Change | Files |
|---|---|---|---|---|
| 23 | Medium | No skip link. A keyboard user passed 11 header controls on each page. | "Skip to the main content" is the first focusable element, shown on focus. `main` has `id="main"`. | The 39 screens with the main header |
| 24 | Medium | Seven tables had no caption. Stand-alone tick boxes were 18 by 18 pixels. Link-style buttons "Add to To Obtain" were under 24 pixels high. | Captions added (hidden from sight, read by screen readers). Tick boxes are 24 by 24. The buttons have a minimum height of 24 pixels. | Accounts, Add, People, Places, Subjects, Tasks; Add, Accounts, Search, SearchB, SearchDark; Work, WorkB, Series, SearchLog |

Checked and found in order: one `h1` on each screen, heading levels without gaps, `main`, `header` and labelled `nav` landmarks, a label or `aria-label` on each input, `scope` on column headers, `aria-hidden` or a text alternative on each drawing, a list beside the graph drawing, status messages on Search, Review, Work, Setup and Settings.

## 3. Left for a decision by the product owner

1. **To Obtain has no screen.** FR-BRW-04 asks for a link to the To Obtain lists. "Add to To Obtain" is a button with no result shown.
2. **"All series" on Home opens Search results.** There is no index of series.
3. **"How to search" on Search results links to the screen itself.** There is no help screen.
4. **After "Merge and send the changes" the person lands on the Work page.** In a queue of 388 proposals, a return to Review with a status line may suit better. The prototype cannot pass the result between two screens, so this needs one artboard for both or a decision on the target.
5. **Add books has no state after "Add".** The new copy, a status message and the next photograph are not sketched. "Add another copy of this edition" on Edition has no target either.
6. **Searches is placed under Insight.** FR-SRCH-19 says "under Tools". Insight already lists the searches with no results. Tools (Backups and updates) is an administration page.
7. **Work, Edition, Copy, Series, Links and Edit mark no item in the main navigation.** Their breadcrumbs start at Browse, and they are also reached from Search and Shelves. Marking Browse is one option.
8. **"Open in Emby", "Open the record in calibre" and "Open in calibre's web reader" keep `href="#"`.** They leave the application, and no screen exists for them.
9. **The phone work page has no inbound link**, and its back arrow opens the desktop Search results. No phone search screen exists.
10. **Sign in** shows the error message in its first state, and its `h1` is "The Library" and does not name the page.
11. **The form on Search results and the headers of Setup and the import preview** have no search control of their own. I left them as they are.
12. **Titles have no `lang` attribute from the record's language** (NFR-ACC-05). The sample titles are English, so nothing fails yet.
13. **Text inputs bound to `renderVals` values have no change handler** (bookcase names, merge values). Whether they accept typing in Play was not tested here.

## 4. For the visual designer

1. The "Search" link in the header search box (teal on the cream field, blue in direction B) is plain text. It needs a look that reads as the control of the box.
2. The skip link has a cream background and dark text when focused. Its style is in the `helmet` block of each screen (`.skip`).
3. The 24-pixel tick boxes in the Search rows, Add and Accounts, and the 24-pixel radio on the merge screen beside default-size radios.
4. The breadcrumb rows on Loans and Places, the menu under the title on Add and To accession, the "Your reading" column on Series, and the Role select on People were not checked in a rendered view. Nothing was rendered in this pass.
5. The Home screen before printed books are moved in (MainR1) has an empty left column.
6. Table rows have no row headers (`th scope="row"`). Adding them changes the weight of the first cell, so it is left to the visual pass.

## 5. Verification

Script: `/home/claude/tools/verify.py`. For each `.dc.html` it checks balanced tags before the script block, the `support.js` line, the script block and logic class, `data-props` as JSON, each `href="X.dc.html"` (markup and script) against the files, unique ids, `for`, `href="#id"` and `aria-*` references, one `h1`, one `main`, each placeholder against `renderVals`, and a caption in each table. For `canvas.json` it checks a file for each board, a board for each file, `order` against `boards`, and 80 pixels between boards on a page.

Result: 42 files, 42 boards, 0 failures. Each logic class was also run under Node, and `renderVals()` returned without error in all 42. One screen has no inbound link (PhoneBook, item 9 above).

# Second pass

Date: 8 December 2026, after the visual pass. Scope: the 14 points from the product owner. Six screens were added, so there are now 48. No screen was removed or renamed. New markup is built from the treatments in `CHANGES-visual.md` through `tools/lib.py`. Colour was left as it is.

The pass is made by scripts in `/home/claude/tools/p2/`. `build.sh s1_new_a s2_edits s3_b s6_tables s4_header s5_canvas` restores the state the visual designer left (`/home/claude/tools/orig2/`) and runs them in order. `shoot.py` opens a screen in the viewer, clicks controls and measures the content height.

## 1. The 14 points

| # | Point | What was done | Files |
|---|---|---|---|
| 1 | To Obtain | New screen `ToObtain.dc.html`: the entries wanted and not held, a filter by format wanted, where each entry came from, and the actions Mark as obtained and Remove. Both work, show a status line with Undo, and an obtained entry is said to be under To accession. "To Obtain" is an item of the main navigation, between Add and Insight. The six "Add to the To Obtain list" controls are links to the screen. The series index links to it for a position that is not held. | ToObtain (new), Series, SearchLog, Work, WorkB, Main, MainB, all headers |
| 2 | Series index | New screen `SeriesIndex.dc.html`: series with works, held, held and not read, not held. Linked from Browse, from the Series refiner on Search results (A, B and dark), from "All series" on Home, and from the series page. | SeriesIndex (new), Browse, Search, SearchB, SearchDark, Main, MainB, Series |
| 3 | Search help | New screen `SearchHelp.dc.html`: plain words, phrases, the fields used most, `has:` and `missing:`, OR, NOT and brackets, ranges, linked works, and going straight to a record, with examples that open Search results. "How to search" opens it. | SearchHelp (new), Search, SearchB, SearchDark |
| 4 | Merge | "Merge and send the changes" opens `ReviewMerged.dc.html`: Review with a status line that names what was merged, a link to the work, Undo, and the next proposal in view. The status line of Review is now at the top of the proposal, for all decisions. Two artboards cannot share state, so ReviewMerged is Review with a different first state, written by `s2_edits.py`. | ReviewMerged (new), Review, Merge |
| 5 | Add books | "Add" shows a status line that names the record made, with "Open the new copy", "Add the next photograph" and Undo. Photo 141 is taken out of Waiting to be checked, and Photo 142 is next. | Add |
| 6 | Searches | "Searches" is in the Application settings menu, after Backups and updates, on the nine screens with that menu. It was taken out of the Insight menu. Insight keeps "See all searches, under Application settings". Administration is the current item on Searches. | SearchLog, Insight, Tasks, Evidence, History, 8 administration screens |
| 7 | Current item on record pages | One rule, held in `s4_header.py`: Browse is current on Work, the three edition pages, Copy, Series, the series index, Links, Edit and Places. Search results, their other states and the help have no current item. `aria-current` is `page` on the screen a navigation item opens and `true` on the screens under it. | all headers |
| 8 | Work on a phone | Each row of the phone shelf check has a link that opens the work on a phone, and the back arrow there returns to the shelf check. The canvas title is "Work on a phone: the phone layout of the Work page". | PhoneShelfCheck, PhoneBook, canvas.json |
| 9 | Your settings | The one-option "English" group is gone. The heading and the sentence stay. | Settings |
| 10 | To accession | The three filters are buttons with `aria-pressed` in `role="group"`. | Accession |
| 11 | Searches, text | "The list does not name the person who searched." | SearchLog |
| 12 | Header | Two rows on every screen with the main navigation, in A, B and dark. Row 1: name, search box, Administration, account. Row 2: navigation. Measured in the viewer: the search box is 652 px wide at 1440 (531 px for typing), 497 px at 1024 and the full row of 326 px at 390, where the navigation wraps to three lines. The header is 105 px high at 1440 (90 px in B) and 268 px at 390. | 45 screens |
| 13 | Direction B | `EditionB.dc.html` (printed edition) and `ReviewB.dc.html`, in the treatments of WorkB, on the page "look". The five B screens link to each other. | EditionB, ReviewB (new), WorkB |
| 14 | Other open items | See section 2. | |

## 2. Other open items settled

| Item | From | What was done |
|---|---|---|
| "Add another copy of this edition" had no target | UX 3.5 | It opens Add books (Edition, EditionB). |
| Search results form had no control to run the search | UX 3.11 | A Search button beside the field (Search, SearchB, SearchDark). Setup and the import preview stay without a header search, because the catalogue is empty at that point. |
| Sign in: error in the first state, page not named | UX 3.10 | `h1` is "Sign in to The Library". The error is a second state behind a "Sketch only" switch, as on Status. |
| Controls did not act in Play | UX 3.13 | Checked in the viewer: the status lines of Review, LibrarySettings, Add, To Obtain and Sign in appear when the control is used. |
| Audiobook edition: is there a calibre record | Visual, not applied | The copy row says that calibre has a record with no files, as the import preview already states. The note now says that a fact is changed in the tags, or in Emby for a fact that is not in the tags (CON-02). It named calibre before. |
| Audiobook and ebook editions: no cover | Visual, not applied | A cover figure with its source in the text alternative and caption (NFR-ACC-03). The sample data has no cover, so the picture is a placeholder marked [cover]. |
| Home: the sentence about Krondor’s Sons | Visual, not applied | "The next series is Krondor’s Sons. Book 2, The King’s Buccaneer, is not held in any format." |
| Wide tables at phone width | found in this pass | The tables on Series, Searches, To accession, the two edition pages and the three new screens scroll in a box and keep a minimum width. |
| Board heights | visual rule | Each desktop board is as high as its content measured at 1440 px, rounded up to 20 px, with room for a status line where one appears. Rows keep 160 px between them. |

## 3. Still open

For the product owner:

1. **To Obtain in the main navigation.** It is the eighth item. The other place considered was the menu under Add.
2. **Search help: three facts are not known and are in square brackets.** They are the difference between `medium:` and `held:`, the way a range is written, and the meaning of `near:`, `like:` and `refs:`. FR-SRCH-06 names them and does not define them. The current app's `search.py` has the answer.
3. **"Open in Emby" and "Open the record in calibre"** are quiet buttons. In the build they are links that leave The Library.
4. **Titles have no `lang` attribute** (NFR-ACC-05). The sample titles are English, so the sketch cannot show it.
5. **The sample counts on the series index and the dates on To Obtain** are in square brackets where the workbook has no figure.

For the next visual pass:

1. The header is 42 px higher than before at 1440. At 390 px it is 268 px high. A menu button for the navigation at phone width would shorten it.
2. On the ebook edition page the cover is taller than the text beside it, which leaves an empty area. The facts table could stand beside the cover.
3. SearchStates keeps several `role="status"` and one `role="alert"` on one board, because each box is a state of the results page.
4. The items in section 7 of `CHANGES-visual.md` other than the header (link height, drawn tick boxes, the left stripe, the phone screens, fonts, menus against view tabs) are untouched.
5. ReviewMerged and the two B screens repeat the logic of Review and Edition. When Review changes, `p2/build.sh` writes them again.

## 4. Verification

`/home/claude/tools/verify.py`: 48 files, 48 boards, 0 failures, and no screen without an inbound link. Each logic class ran under Node. In the viewer, 46 desktop screens rendered with no console errors and no horizontal overflow at 1440 px. The header was looked at with the page narrowed to 1024 and 390 px, on To Obtain, Series, Home, MainB and Search help. The viewer would not open Play at a narrower window, so those two widths were made by narrowing the page body.

# Third pass

Date: 9 December 2026. Script: `/home/claude/tools/p3.py`. New markup uses the custom properties of the screen it is in, and no hex colour was added.

1. **Search help.** The three bracketed unknowns are replaced by what the current app does. "Numbers, ranges and comparisons" has `year:1925`, `year:1920..1930`, `year:1890..`, `year:..1910` and `year:>1960`. "Records linked to a record" explains `near:399/2`, `refs:399` and `like:399`. The `has:` and `missing:` examples are `has:isbn` and `missing:year`. The minus sign is explained with `-format:paperback`. The row for `medium:` is gone, and `held:` is described as the same choice as Held as. `medium:` was in no other screen as a search field. The `#medium` column on the import preview is a calibre column and stays.
2. **Your settings.** The link "See search results in the dark theme" is removed. SearchDark is still linked from MainDark and WorkDark. `verify.py` now lists comparison boards (page "look", title starting "Example:") apart from screens that lack an inbound link, so MainP2 and MainP3 are reported as intended.
3. **Appearance text.** "Palette" is now "Colours", and "Theme" is "Light or dark", which names the choice. The scheme names Iris, Jade and Ember were invented labels that say nothing to a reader, so the options are "Indigo", "Green" and "Orange", each beside its swatch. The design system and the canvas titles keep Iris, Jade and Ember, and the canvas note gives both. "Light", "Dark" and "The same as this device" are unchanged. For the product owner: say if the three names should stay in the interface.

Verification: `verify.py`, 52 files, 52 boards, 0 failures, no screen without an inbound link.

# Fourth pass

Date: 9 December 2026, after Nik's answers to the checklist. The design of each row is in `DESIGN-P4.md`. The state before the pass is in `p6-start/`.

The pass is made by `/home/claude/tools/p6/` (`run.py`: `a_sidebar`, `n_lookup`, `n_static`, `n_lists`, `n_work`, `e_edits`, `z_canvas`). `tools/v2/build.py` calls it after `p3.py`, so the build chain gives the whole project. New markup has custom properties and no hex colour. 16 screens were added, so there are 68.

| Row | New screens | Changed screens |
|---|---|---|
| 6 | SearchText | Search, SearchDark (Search in) |
| 8 | | SearchLog, Insight |
| 10 | | Work, WorkDark (The editions compared) |
| 12 | | Review, ReviewMerged (score, signals), Search, Browse (pick, Merge into one work), Merge |
| 13 | | Subjects, Browse |
| 14 | Mappings | Administration menu |
| 15 | Lists, ListOne, LabelSort | Side bar (My Lists) on all screens with the menu, Tasks, ImportPreview |
| 16 | Lookup | EditRecord, Subjects, Copy |
| 17 | OntologyStart | Administration menu |
| 18, 19 | Audit, Tombstone | Work, WorkDark, Copy (History), EditRecord (reasons) |
| 20 | | Copy, People |
| 21 | Register, Health | Add menu, Insight menu |
| 22 | ShelfArrange | Shelves, LibrarySettings |
| 23 | Capture, PhoneCapture, Handover | Accession |
| 25 | | Search, SearchDark, Browse (Covers view), Main and its three examples (slips), PhoneBook, ListOne |
| 29 | | Graph |
| 35 | | Insight |
| 38 | Bulk | Search, Browse, ListOne |

Checks: `verify.py` 68 files, 68 boards, 0 failures. In the viewer, 63 screens rendered with no console errors; contrast of the rendered text had 0 failures in the six combinations of palette and theme; the 63 screens fit 390 px. Each logic class ran under Node with its handlers called.

# Fix pass on the fourth pass

Date: 9 December 2026. Inputs: `REVIEW-p6.md`, `LANGUAGE-REVIEW-p6.md`, Nik's answers in `checklist-answers.md`, and the visual designer's note on wide tables. The state before the pass is in `p8-start/`. The scripts as they were are in `/home/claude/tools/p6-before-p8/`.

The changes are in the p6 scripts, with one new step, `f_fixes.py`, between `e_edits.py` and `z_canvas.py`. `tools/v2/polish.py` runs after them as before. `python3 tools/v2/build.py` builds 69 screens.

| Subject | What changed | Screens |
|---|---|---|
| Lookup before create | Options with no controls inside, a "Use" button under the list, Home and End, the text kept on a change of kind; a second entry with the same name after a tick and a qualifier; the rule for names from sync | Lookup |
| | The result of the lookup beside each line that was read | Add |
| | No entry made from a plain field | EditRecord, Bulk, OntologyStart, LabelSort, Mappings, Subjects |
| Bundle and accession | Six steps; consistent sample; the check line by line with a first line that names the bundle; the gate for "can be accepted"; the accession with waiting, done and failed | Handover |
| Queues and lists | To catalogue and To shelve are queues of the library team; Reading now is a list; sharing a list; lists shared with you | Capture, PhoneCapture, Main and its examples, Tasks, Lists, ListOne |
| Accession register | One entry for one item, lots, the lot price rule, recommended retail price for all, price paid for the owner | Register |
| Bulk change | Done, waiting, put back; a stop by the person; undo as a batch of reverse changes with later values kept | Bulk |
| Merging | Three works or more; the route back; release 1 wording; a line on the card when a pair is contentious; the picked count in a live region of its own | Merge, Review, ReviewMerged, Search, Browse |
| History and audit | No version in the history on a record; batch and date filters; the export rule; removing a record with a reason; the marker's breadcrumb | Work, Copy, Audit, Tombstone |
| Who may open a page | Searches and the audit trail are for the owner and library administrators; the page for another account | SearchLog, Insight, Audit, NotAllowed (new) |
| Shelves | A Move button beside the Move to list; a place number; boxes and stacks | ShelfArrange |
| Text search | Four states; a button named with the chapter; level-two headings; filters by author, subject, series and language | SearchText |
| First subject list | "Not a subject"; the term chosen from the candidates; a broader term for a new subject; made before the migration | OntologyStart |
| Wide tables at 390 px | Read as stacked rows | Mappings, Audit, LabelSort, OntologyStart, Register |

Language review: 134 findings were checked. The replacements were applied to the scripts and to the design. Where a text was rewritten for Nik's answers (the register, the hand-over, the bulk change, capture), the term list was followed in the new text. The term list was applied across this round's texts.

Checks: the build runs clean; `verify.py` 69 files, 69 boards, 0 failures; 64 default screens render with no console errors; contrast 0 failures in the six combinations; the screens fit 390 and 1024 px.
