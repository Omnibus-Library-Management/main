# The Library: design of the checklist rows answered on 9 December 2026

Version 2, after the independent review (`REVIEW-p6.md`), the language review (`LANGUAGE-REVIEW-p6.md`) and Nik's answers to the review questions (`checklist-answers.md`). It is the input for the architecture and the backlog.

For each row this document gives the screens, the data, the rules, the states, the release, and the requirements and stories. Requirement numbers are those of `requirements.txt`. A new requirement or story is listed without a number. Sample versions, counts in square brackets and passages of text on the screens are made up.

Terms used in this document and on the screens:

| Term | Meaning |
|---|---|
| Undo | Reversing a change. "The change was undone" |
| Put back | Returning a removed record, or tags and values from a backup after a failed read-back |
| Entry | A person, firm, subject, place, series or work in the lookup. "Entry in the accession register" names the register |
| Candidate | An entry offered in a bundle or in the first subject list |
| Pick | Choosing works or rows to act on. "Tick" is for a box that gives consent |
| Marker | The page kept for a removed record |
| Queue | A list of work that the library team shares: To catalogue, To shelve, To accession |
| Pile | A private list that is shown on Home |
| Passed, refused | The outcome of the check of a line or a field of a result file |
| Accepted | A proposal that a person accepted |
| Done, waiting, put back | The three states of a write to a source |
| Roles | Owner, library administrator, librarian (the library management role), reader |

## Row 16. Lookup before create (full design)

Screens: `Lookup.dc.html`; the column "In the catalogue" on `Add.dc.html`; the links from `EditRecord.dc.html`, `Subjects.dc.html`, `Copy.dc.html`, `Mappings.dc.html`, `LabelSort.dc.html`; the combo boxes on `Bulk.dc.html` and `OntologyStart.dc.html`.

### The rule

A subject, person, firm, place, series or work is made only after The Library has looked for an entry that exists. When a person is adding, the person sees what was found before the entry can be made. The same lookup runs for a name that arrives from calibre, from Emby, from the audio tags, from an import, from a bundle (row 23) or from the sorting of labels (row 15).

No screen makes an entry from inside a plain field. A field that takes a person, firm, subject, place, series or work is a combo box over the entries that exist, and a new entry is made on the lookup screen.

### What is searched

| Source of a match | How it is compared | Example |
|---|---|---|
| The name that is used | After normalising: lower case, accents removed, punctuation and extra spaces removed, "Surname, Forename" turned round, "&" read as "and", a leading article moved | "Feist, Raymond E." finds Raymond E. Feist |
| Other names recorded for the entry | The same normalising | "Sorcery" finds Magic |
| Close spellings | Edit distance of 2 or less for names of 5 letters or more, edit distance of 1 for names of 3 or 4 letters, or 85% of the words shared | "Raymond Fiest" |
| Other scripts | The other names of the entry, and a transliteration of the typed text to Latin letters | "Булгаков" finds Mikhail Bulgakov |
| Identifiers | ISBN-10 and ISBN-13 read as one number, VIAF, ISNI, ASIN, the calibre id, the Emby id, The Library's keys | An ISBN finds the work |
| Subjects in other lists | The approved mappings of row 14 | A calibre tag finds its subject |

### Kinds of result, and what a person can do

| Result | Meaning | What the person can do |
|---|---|---|
| Same | The normalised name, another name or an identifier is the same | Use the entry. A second entry with the same name can be made after the tick and a qualifier |
| Another name | The typed text is another name of an entry | A note says which name is used. Use the entry. A second entry needs the tick and a qualifier |
| Part of a name | The typed letters are inside a name | Use an entry, or go on typing. A new entry needs the tick |
| Close | A close spelling, with no entry that is the same | A warning names the close entry. A new entry needs the tick |
| None | Nothing was found by any of the routes | A note says so, and Make a new entry is offered without a tick |

The tick is "I have looked at the list, and … is a different …". It is asked whenever the list has one entry or more.

### Two entries with the same name

Two people, firms, places, series or works can have the same name: a father and a son, two works called "Poems", London in England and in Ontario. The second entry is made after the tick and a **qualifier**: dates, a place or a short note ("1802 to 1870", "the son", "Ontario"). The qualifier is shown beside the name wherever the name is shown, and it is searched.

### States on the screen

1. Fewer than two letters: the help line under the field.
2. Typing with possible matches: a list box under the field, with the reason for each match, the other names and the number of works or editions. Options have no controls inside them.
3. Another name: a note above the list.
4. Close spelling: a warning above the list.
5. Same name: the card "Another … with the same name", with the tick and the qualifier field.
6. No match: a note, and the button to make the entry.
7. Done: a status line with Undo and a link back.

Keyboard: the field is a combo box. Down and Up move through the list, Home and End go to the first and last entry, Enter uses the marked entry, and Escape leaves the list. A click on an entry marks it, and the button "Use …" under the list uses the marked entry. Tab goes on to the tick, the qualifier and the button. The marked entry is announced through `aria-activedescendant`, and the number of possible matches is in a status region. Changing the kind of entry keeps the typed text. After "Use" or "Make", focus moves to the status line, and the next Tab stop is the link back. The link back and the breadcrumb lead to the screen the person came from.

### The rule on the server

- The lookup returns a **token** bound to the kind, the normalised text and the list of results.
- A create request names the token, says whether the person ticked, and has the qualifier where one is needed.
- Inside the create transaction the server **runs the lookup again**. When the result differs from the one in the token (an entry was made by someone else in the meantime), the create is refused, and the person is shown the new list.
- The server refuses a create with a Same or Another name result that has no tick or no qualifier, and a create with a Part of a name or Close result that has no tick.
- There is **no unique index on the normalised name by itself**. The unique index is on kind, normalised name and normalised qualifier, with an empty qualifier counted as a value.

### Names that arrive without a person: sync, imports, bundles

| Result of the lookup | What happens |
|---|---|
| Same, or another name, with one entry | The edition is linked to the entry. No new entry |
| Same name, with two entries or more (qualified entries) | Goes to Review, which lists the entries |
| One close entry or more | The name goes to Review as "same person", "same subject" and so on. Until a person decides, the name is held as a **provisional entry** marked "not confirmed", and the edition is found under it |
| None | The Library makes the entry and marks it **"made by sync"** (Nik's answer). It is counted on Gaps until a person has seen it or a batch rule covers it |

This is the same for a single edit that arrives from calibre or Emby and for the first import. For the first import of about 23,000 ebooks the tier rules of Review apply to the close results (FR-REV-05). The import preview shows the counts: linked, made by sync, sent to Review.

### Data

| Table | Fields |
|---|---|
| `entry` (people, firms, subjects, places, series, works) | key, kind, qualifier, state (confirmed, not confirmed), origin (person, sync, import, bundle, migration), seen by a person (yes or no) |
| `entry_name` | entry, name, normalised name, script, language, whether it is the name that is used, source |
| `entry_identifier` | entry, scheme, value |
| `lookup_token` | token, kind, normalised text, hash of the result list, person or source, time. Kept 30 days as the record of what was shown |

### Release, requirements and stories

| | |
|---|---|
| Release | 1 for sync, imports, bundles and Review (people, series, works, the names of subjects as read). 3 for the lookup screen, Add books and the first subject list. 4 for editing in the portal |
| Touches | FR-REV-02, FR-REV-03, FR-REV-05, FR-SRCH-07, FR-EDIT-06, FR-MIG-04, NFR-ACC-02 |
| New requirements | (1) An entry of the six kinds is made only after a lookup. (2) The lookup covers other names, close spellings, other scripts and identifiers. (3) The create request names a lookup token, and the server runs the lookup again inside the create. (4) Two entries can have the same name when the second has a qualifier and a confirmation. (5) A name from sync or an import with no match is made and marked "made by sync"; with a close entry it goes to Review and is held as a provisional entry. (6) No field makes an entry without the lookup. (7) The import preview has the lookup counts |
| New stories | Add an entry with the lookup. Add a second entry with the same name. Lookup on sync and import. Confirm, or merge, entries made by sync. Lookup results on Add books |

## Row 23. Quick capture, classification by a Claude session, and the accession (full design)

Screens: `Capture.dc.html`, `PhoneCapture.dc.html`, `Handover.dc.html` (six steps on one artboard).

### Quick capture

A person puts a book on the queue **To catalogue** with a photograph, a few words, or both. Title, subject and shelf are not asked for. There is one target, the queue. A capture makes an item in the state "captured" and an entry in the accession register (row 21). "From whom" is text at capture, and the person or firm is looked up when the item is catalogued (rows 16 and 20). On a phone the screen has one button for the camera. Before HTTPS the phone screen has a file input, which opens the camera on a phone, and not the camera API.

To catalogue and To shelve are queues of the library team (row 15). The owner, library administrators and librarians see them. Other accounts do not.

### The route: a bundle

Nik chose the bundle. There is no connector for now. A connector would later write to the same proposal format.

A session reaches a bundle in two ways, and both are offered:

1. **One zip file.** Nik downloads it and attaches it to a Claude chat. The first message for the session is in the README and can be copied with one button. Steps for Nik: download, attach, bring one file back.
2. **A folder on the PC.** The Library writes the same files to `Bundles\<bundle number>` under a folder named in Application settings. A Claude session with access to that folder reads them and writes `result.jsonl` beside them. The Library finds the file and offers the preview. Steps for Nik: make the bundle, tell the session its number, open the preview. The folder is outside the repository, and The Library refuses a path inside one.

### What is in a bundle

| File | Content | Size proposed, and why |
|---|---|---|
| `README.md` | The task, the allowed values, the format of the result file, the rules (pick from the candidates before proposing a new entry; open a picture only when the text and the candidates do not decide; change nothing), and the first message | 400 words at most. It is read once for each batch |
| `bundle.json` | `"v":1` (version of the format), bundle number, date, version of The Library, number of items, batch size, checksum of each items file | |
| `items-01.jsonl` and so on | One line for each item, short keys, empty facts left out | About 200 to 350 tokens for an item with its candidates and subject shortlist |
| `vocab/subjects.csv` | Number, label, path ("Fiction > Fantasy > Magic"). The whole list, for a search by the session | About 10 tokens for a term, read only when the shortlist of an item does not fit |
| `vocab/languages.csv`, `bindings.csv`, `roles.csv`, `recordings.csv` | Number and label | Small |
| `images/` | Covers, title pages, spine or shelf photographs. JPEG, 1,280 pixels on the long edge, named `<item>-<kind>.jpg` | 1,280 pixels keeps the small print of a title page readable, at about 200 KB and about 1,500 tokens for a picture that is opened |
| `result-schema.json` | The format of the result file | |

A batch has **25 items** in a stable order. With 3 pictures for an item a batch is about 15 MB, which can be attached in one go, and a session that opens every picture uses about 110,000 tokens for them. A session that stops can go on at a line number, and result files can be brought back batch by batch. The attachment limit of the chat client is checked in release 0. If it is lower, the batch size goes down.

### A line of an items file

| Key | Meaning |
|---|---|
| `i` | Item number in the bundle, four digits |
| `k` | Kind: `p` printed book, `e` ebook, `a` audiobook |
| `t` | Text by source: `{"title":"…","spine":"…","typed":"…"}`. The keys of pictures are the names of the pictures, so the session knows which one to open |
| `f` | Files, for `e` and `a`: `[["name", size in bytes], …]` |
| `g` | Tags read from the files, for `e` and `a`: `{"album":"…","artist":"…"}` |
| `img` | The pictures that exist for the item |
| `c` | Candidates from the lookup of row 16, made when the bundle is made: `[{"f":"work","q":"Rienzi","m":[{"k":"w:2210","l":"Rienzi","s":0.96}]}]`. Up to 3 entries for each name |
| `s` | A shortlist of about 10 subjects, found from the words of the title and the candidate work: `[[112,"Historical fiction"],[340,"Rome"]]` |
| `rrp` | Whether a recommended retail price is wanted for the item (ebooks and audiobooks) |

Examples:

```
{"i":"0003","k":"p","t":{"title":"RIENZI THE LAST OF THE ROMAN TRIBUNES LONDON","spine":"RIENZI LYTTON"},"img":["title","spine"],
 "c":[{"f":"work","q":"Rienzi","m":[{"k":"w:2210","l":"Rienzi","s":0.96}]},{"f":"person","q":"Lytton","m":[{"k":"p:771","l":"Edward Bulwer-Lytton","s":0.91}]}],
 "s":[[112,"Historical fiction"],[340,"Rome"]]}
{"i":"0009","k":"a","f":[["01 - Chapter 1.mp3",48211004]],"g":{"album":"Silverthorn","artist":"[author]"},"img":["cover"],
 "c":[{"f":"work","q":"Silverthorn","m":[{"k":"w:8842","l":"Silverthorn","s":0.98}]}],"s":[[205,"Epic fantasy"]],"rrp":true}
```

### The result file

The first line is a header. Each other line is for one item.

```
{"bundle":"2026-12-09-01","v":1,"items_checksum":"…","batch":1}
{"i":"0003","work":{"v":"w:2210","c":0.95,"r":"title page","e":"title"},
 "edition":{"v":"new","publisher":{"v":"new","text":"Routledge","c":0.6,"r":"foot of title page","e":"title"},
   "year_work":{"v":1835,"c":0.7,"r":"known first publication"},"year_edition":{"v":null,"why":"not stated","c":0.9,"r":"no date on title page"},"year_copy":{"v":null,"why":"not stated","c":0.9,"r":"no printing line"},
   "language":{"v":[1,"English"],"c":0.99,"r":"title page"},"binding":{"v":[4,"Hardback, cloth"],"c":0.7,"r":"spine photograph","e":"spine"},"title_printed":{"v":"Rienzi, the Last of the Roman Tribunes","c":0.9,"r":"title page","e":"title"}},
 "subjects":{"v":[[112,"Historical fiction"],[340,"Rome"]],"c":0.8,"r":"historical novel, Rome"},
 "people":[{"v":"p:771","role":[3,"Author"],"c":0.9,"r":"spine","e":"spine"}]}
```

| Part | Fields |
|---|---|
| Each field | `v` value, `c` confidence from 0 to 1, `r` reason in a few words, `e` the picture used (optional) |
| A value | A key from the candidates; a pair of number and label from a vocabulary file; a plain value (a year, a title); `null` with `why`; or `"new"` with `text` |
| `work` | Key or `new` with `text` |
| `edition` | `publisher`, the three years of D18 (`year_work`, `year_edition`, `year_copy`), `language`, `binding` (printed books), `narrator` and `recording` (audiobooks), `abridged`, `series` and `position`, `title_printed`, `isbn`, `rrp` (`amount`, `currency`, `date`, `source`) |
| `people` | For each person: key or `new` with `text`, and `role` |
| `subjects` | Pairs of number and label |

### The check on import

The Library checks the file and reports line by line what it refused.

| Check | When it fails |
|---|---|
| The first line names an open bundle, the version of the format and the checksum of the items file | The file is refused, with the reason |
| A line is JSON that follows the schema, with no unknown keys | The line is refused |
| The item is in this bundle | The line is refused |
| A key exists among the candidates or in the catalogue | The field is refused, and the other fields are kept |
| A pair of number and label agrees with the vocabulary file | The field is refused, and the other fields are kept |
| `new` is used although a candidate had a score of 0.90 or more | The field passes and goes to Review with the candidate beside it |
| Confidence is a number from 0 to 1 | The field is refused |
| Text is within its length limit and has no markup | The field is refused |
| A `new` name is run through the lookup of row 16 | A close or same entry is put beside it for Review |

Text in the result file is data. Links, commands and instructions in it are not followed, and it is shown escaped.

Other outcomes of this step: the file names a closed bundle (refused); the checksum does not agree (refused); the file has some of the batches (those are previewed, and the others can follow); the file was found in the bundle folder; no items are waiting, so no bundle can be made.

### The gate: which proposals can be accepted in the preview

The session's confidence does not make a proposal acceptable. It can only send a proposal to Review. The gate is made of facts that The Library can check.

A proposal **can be accepted in the preview** when all of these hold:

1. No field was refused.
2. The work and each person, firm, series and subject is an entry that exists, taken from the candidates with a score of 0.90 or more, or matched by an identifier.
3. Each other value is a pair that agrees with a vocabulary file, or a plain value.
4. Where an ISBN was read from a picture or a tag, it agrees with the candidate work or edition.
5. No field has a confidence under 0.60.

A new **edition** of a work that exists can be accepted when 1 to 5 hold, because an edition of an item that came in is new by its nature. A proposal with a new work, person, firm, series or subject goes to Review. So does a proposal with a refused field or a low confidence.

The person accepts the group in the preview. When the group has more than 20 proposals, The Library first shows 20 picked at random, as for a tier in Review (FR-REV-05).

### After acceptance: the accession

Nik's answer: The Library does the whole accession. The writes outside The Library start in release 2.

| Medium | What The Library does | Source after the accession |
|---|---|---|
| Printed book | Makes the work (if new), the edition and the copy, and puts the copy on To shelve | The Library |
| Audiobook | A job for the tag writer: backup of the tags, write, rename the folder to the convention, move it to Tagged, read back. Then the edition is read from the tags | The audio files |
| Ebook | Adds the file to calibre through calibredb with the accepted facts, and reads the record back | calibre |

States of the accession of one item:

| State | Meaning | What the person sees |
|---|---|---|
| Waiting | The write cannot be made now: a tagging session has the lock, calibre is closed, or the write is planned for tonight's batch | The reason, and that The Library tries again. Waiting is not a failure |
| Done | Written and read back | Where the item is now |
| Failed | The write was refused, or it was read back with another value. The tags were put back from the backup, and the folder or file is where it was | The reason, and "Try again" |

In **release 1** the flow ends at step 5: the accepted proposals are kept, and the items are marked "Accepted, waiting for accession" on To accession. From release 2 step 6 runs for them, including those accepted earlier.

An item leaves To accession when its accession is done (FR-ACC-04). The entry in the accession register stays.

### Steps on the screen

1. Choose the items, and tick the private facts to include. 2. Make the bundle, and choose the zip or the folder. 3. Bring the result back: the check, line by line. 4. Preview the proposals, with what The Library checked and what happens. 5. Outcome: accepted, in Review. 6. Accession of the accepted items, with the three states.

Sample on the screen: 17 items; 17 lines for items and 1 line for an item that is not in the bundle (refused); 5 can be accepted and 12 go to Review; of the 5 accepted, 3 are done, 1 is waiting and 1 failed.

### What stays out

Loans, reading records, names of household members, addresses, passwords and keys are not put in a bundle. From whom an item came, prices paid, notes typed at capture, and photographs of bookplates and inscriptions (which can show names) are left out unless Nik ticks them for that bundle. Audio and ebook files are listed by name, size and tags and are not copied.

A bundle stays open for 30 days. Then it is closed, and its folder is moved to `_to_delete` beside it (CON-07).

### Release, requirements and stories

| | |
|---|---|
| Release | 1: the bundle, the check, the preview and accepted proposals for audiobooks in Incoming and ebooks waiting for calibre. 2: the accession of audiobooks and ebooks. 3: quick capture and the accession of printed books |
| Touches | FR-ACC-01 to FR-ACC-05, FR-REV-01, FR-REV-02, FR-REV-05, CON-04, CON-07, CON-08, CON-10 |
| New requirements | (1) Quick capture to the queue To catalogue without classification. (2) A bundle in the format above, as a zip and as a folder. (3) Candidates and a subject shortlist are made for each item when the bundle is made. (4) A result file with a header, a value, confidence, reason and evidence for each field, and the facts of a new edition. (5) The check of a result file, line by line. (6) The gate for "can be accepted". (7) Private facts are in a bundle only after a tick. (8) The accession by The Library for the three media, with the states waiting, done and failed. (9) A bundle closes after 30 days |
| New stories | Capture on a phone. Capture at a desk. Make a bundle. Read and check a result file. Preview and accept proposals. Accession of an audiobook. Accession of an ebook. Accession of a printed book. Try a failed accession again |

## Row 22. Shelves, boxes and stacks: moving by dragging and without (full design)

Screen: `ShelfArrange.dc.html` (works: shelves and books move, with Undo).

### Data

| Table | Fields |
|---|---|
| `bookcase` | key, short name, descriptive name, room, position among the bookcases |
| `shelf` | key, bookcase (empty for a box or stack), position, name, kind (shelf, box, stack) |
| `copy` | shelf, position on the shelf |

A bookcase has any number of shelves. Boxes and stacks are shelves of another kind. They are a group of their own on the screen, and a book is moved out of them and into them in the same way.

### Rules

- A shelf is moved within its bookcase. A book is moved along its shelf, to another shelf, to another bookcase, or to a box or stack.
- A shelf, box or stack can be removed when no books are on it. The button says why when it is not available.
- A move is one event in the history of the copy (row 18). It can be undone from the status line and for 30 days from History.
- A book moved to another shelf goes to its right-hand end unless it is dropped on a place.
- Positions are whole numbers and are renumbered on the shelf after a move, in one transaction.
- Choosing a place in the "Move to" list changes nothing. The "Move" button beside it makes the move (WCAG 3.2.2).

### Each drag has another way (WCAG 2.2, 2.5.7)

| Action | By dragging | Without dragging |
|---|---|---|
| Reorder a shelf in its bookcase | Drag the shelf row | Move up and Move down buttons |
| Move a book along the shelf | Drag the book row | One place to the left, one place to the right; or a place number and "Put there" |
| Move a book to another shelf, bookcase, box or stack | Drag the book onto a row in the left column | The "Move to" list and the "Move" button |
| Move many books | | Pick them in the search results, then Change the picked works, Move to a shelf, box or stack (row 38) |

Acceptance criteria for focus: after a move, focus stays on the same control of the moved row, and the status line says where the book is now. The buttons are 32 by 32 pixels and have names that include the book or shelf.

### States

Start; a shelf chosen; after a move (status line with Undo); an empty shelf; a shelf that cannot be removed. Reordering bookcases and picking on the Shelves page are not in this design.

### Release, requirements and stories

| | |
|---|---|
| Release | 3 |
| Touches | FR-BRW-02 (it names four cases and should say "the bookcases, boxes and stacks"), FR-BRW-03, FR-ADM-08, FR-EDIT-03, NFR-ACC-02, NFR-ACC-06 |
| New requirements | (1) A bookcase has any number of shelves. (2) Boxes and stacks are places of the same kind as shelves. (3) Each drag has a way without dragging. (4) A select does not act on change. (5) A move can be undone |
| New stories | Arrange shelves. Move a book along a shelf. Move a book to another place. Move many books |

## Row 18. History in two places, markers, reasons for a missing fact (full design)

Screens: the History section on `Work.dc.html` and `Copy.dc.html`; `Audit.dc.html`; `Tombstone.dc.html`; "Remove this record" on `Copy.dc.html`; the reason select on `EditRecord.dc.html`; `NotAllowed.dc.html`.

### One store, two views

Events are written once, to an audit table that is added to and not changed (FR-ADM-16).

| | History on a record | Audit trail under Administration |
|---|---|---|
| Who sees it | Anyone who can see the record | The owner and library administrators |
| Events | Changes to facts by people and by sources, loans, moves, merges, the first import, removal | All of these, and sign-in, changes to accounts and roles, connections, checks, backups, exports, batches |
| Source | Named in words: "Nik, in The Library", "Changed in calibre". **No version** | A column with the source system and its version (row 19) |
| Form | A short list, newest first, in sentences | A table with filters (kind, period or two dates, who, source system, batch, text) and an export |
| Undo | A link to undo a change | None |
| Link to the other | "All events of this record, in the audit trail" is shown to the owner and library administrators only | |
| Private facts | Prices paid are shown to the owner only. Reading records are shown to the person | The same rules, on the page and in the export |

States of the audit trail: rows; "No events match these filters"; loading; and, for another account, the page "You cannot open this page".

### An audit row

| Field | Content |
|---|---|
| When | Time, to the second |
| Who or what | A person, the sync service, a worker, or a source |
| Event | What was done: "Changed a fact", "Moved a copy", "Changed a role", "Refused a sign-in" |
| Record | Key and kind, or none |
| Field, before, after | For a change to a fact. A missing value is written as its reason |
| Reason | The decision or note, where one was given |
| Source system and version | Row 19 |
| Batch | The number of a bulk change, an undo, an import, an accession run or a tagging batch |

### Removed records

A person removes a record from the record page ("Remove this record"), with a reason and, optionally, the record to use from now on. A marker is kept: the key, the kind, the title at the time, who removed it, when, the reason, where it was removed, and the record to use. The key is not given to another record. The address of the removed record leads to the marker, whose breadcrumb is that of the record. The marker offers "Put the record back". The facts of the record stay in the audit trail.

A marker is made in the same way when an ebook is removed in calibre or an audiobook leaves Tagged ("Removed in calibre"). A work that was merged into another has no marker: its address leads to the work that stayed.

### A reason where a fact is missing

A fact with no value has a reason. The reasons are one list in Library settings, and each fact that can be empty has the same control.

| Reason | Meaning |
|---|---|
| Not looked up yet | Nobody has tried |
| Not examined yet | It can be read from the book, and the book has not been examined |
| Not stated in the source | The book, the tags or the record do not say |
| Not known | It was looked for and not found |
| Does not apply | The fact has no meaning for this record |
| Illegible | It is there and cannot be read |

A value and a reason exclude each other. A change of reason is an event. On a page the reason is written where the value would be. A fact that is empty with no reason is counted on Gaps (row 35).

### Release, requirements and stories

| | |
|---|---|
| Release | 1 for the audit trail, history on records and the "cannot open" page. 3 for removal by a person, loans and moves. 4 for edits in the portal |
| Touches | FR-ADM-04, FR-ADM-16, FR-ADM-17, FR-EDIT-02, FR-EDIT-03, NFR-USE-03, CON-07 |
| New requirements | (1) A history on each record page, with the source named and no version. (2) An audit trail with filters, a batch filter and an export, for the owner and library administrators. (3) Removal of a record with a reason, a marker, and Put back. (4) A marker for a record removed at its source. (5) A reason for each missing fact, from one list. (6) A page for an account that may not open a page |
| New stories | See the history of a record. Search and export the audit trail. Remove a record and put it back. Give a reason for a missing fact. Be told that a page cannot be opened |
| Open | The History page under Insight lists changes across records with Undo, for librarians. It stays as it is. It could become a view of the audit trail later |

## Row 12. Merging works, proposed and by hand (full design)

Screens: `Review.dc.html` (score, signals, and a line when the pair is contentious), `Search.dc.html` and `Browse.dc.html` (pick works, then "Merge into one work"), `Merge.dc.html`, `ReviewMerged.dc.html`.

### The two routes to the comparison

| Route | Start | Then |
|---|---|---|
| Proposed | The matching rules find two works that may be the same. A card is in Review with the evidence and a score | "Same work, choose what to keep" opens the comparison |
| By hand | A person picks two works or more in the search results or in Browse | "Merge into one work" opens the same comparison |

With three works or more, the person first chooses the work that stays. The editions of the other works move to it. For each fact the comparison has one value for each picked work. After the merge the person is back where they started: in Review at the next proposal, or in the search results.

### Matching signals

| Signal | How it is compared | Weight |
|---|---|---|
| Shared identifier | Equal | Decides by itself: 0.95 or more |
| Title | Normalised as in row 16, subtitle apart, edit distance | 0.40 |
| Authors | The people linked after the lookup of row 16, as a set | 0.30 |
| Year of first publication | The same, one apart, more apart | 0.10 |
| Series and position | The same series and position | 0.10 |
| Language of the original | The same | 0.05 |
| Length | Pages against hours, within a wide band | 0.05 |

The weights are a first proposal and are tuned on the 180 pairs that Nik has confirmed.

### Thresholds

| Score | Tier (FR-REV-03) | What happens |
|---|---|---|
| 0.95 or more | A | Proposed in Review. A batch rule is possible after Nik has checked 20 (FR-REV-05) |
| 0.80 to 0.94 | B | Proposed in Review. A batch rule is possible |
| 0.70 to 0.79 | C | Proposed in Review, one by one |
| 0.60 to 0.69 | M | Proposed in Review, one by one |
| Under 0.60 | | Not proposed |

### What is contentious (agreed by Nik)

A pair with one of these goes to Review one by one, whatever its score. No batch rule covers it, and the card says why.

- The authors differ as sets, or one side has no author.
- The titles are generic ("Poems", "Complete Works", "Selected Letters").
- The languages differ, which may mean a translation.
- The years are more than one apart.
- One side is abridged, an adaptation, a radio drama or a part of a set.
- More than two records are candidates for the same work.
- A person rejected the same pair before. That pair is not proposed again.

Nothing is merged without a person, except under a batch rule that Nik accepted for a tier.

### What a merge writes, and its undo

In release 1 a merge is kept only in The Library, and the button is "Merge". From release 2 the facts of the work that have a source outside are sent, source first, and the button is "Merge and send the changes".

A merge is one batch. Its undo is a new batch of reverse changes, as in row 38: both works are there again with their keys, editions, facts, lists and To Obtain entries, and the reverse field changes are sent through the outbox. A value that was changed again after the merge is kept and listed for the person.

### Release, requirements and stories

| | |
|---|---|
| Release | 1 for proposals in Review across ebooks and audiobooks, kept in The Library. 2 for sending. 3 for printed books and merging by hand |
| Touches | FR-REV-03 to FR-REV-06, FR-EDIT-06, FR-EDIT-03 |
| New requirements | (1) A score and the signals on each match card. (2) The list of what is contentious, shown on the card. (3) Merging by hand from two or more picked works, with the choice of the work that stays. (4) An undo of a merge as a batch of reverse changes |
| New stories | Pick works and merge them. Merge three works or more. See the evidence and the score. Undo a merge |

## Row 35. Gaps, by kind of problem (full design)

Screen: `Insight.dc.html`. `Health.dc.html` (row 21) has the state of the books and files.

### How a problem is logged

A check finds a problem and writes a row: kind, record, first seen, last seen, state (open, not a problem, solved), and the reason when a person marked it "not a problem". A problem that is no longer found is closed by the next check. One marked "not a problem" is not counted again unless the record changes. That control is in the list behind a kind.

### The kinds

| Group | Kind of problem | How it is detected | What a person can do |
|---|---|---|---|
| Differs between systems | A record differs between The Library and calibre, the audio tags or Emby | At each check, the facts are compared with their sources | Decide in Review |
| | Editions of a work disagree on the series or position | Compared when an edition changes | Decide in Review |
| | Editions of a work spell the author differently | The name forms lead to different people or to none | Decide in Review |
| | Audio tags differ from the catalogue | A tag was changed outside The Library since the last check | Decide in Review |
| | A value cannot be stored in the other system | The write was refused or changed on reading back | See the value and decide |
| | A write is waiting for more than a day | An outbox row is older than a day | Open Status |
| Missing facts | No year | Empty, with no reason | See them, make tasks |
| | No subject | No subject on the work or its editions | Add a subject to all (row 38) |
| | No cover or photograph | No cover in calibre or the files, no photograph of the copy | Make tasks |
| | No narrator | The tag is empty | See them |
| | No description of a person | The person has works | Make tasks |
| | No language, publisher or ISBN where one is expected | Empty, with no reason | See them |
| | No recommended retail price | "Not looked up yet" on an entry in the accession register | See them |
| | A fact that is empty with no reason | Row 18 | Give a reason for all |
| Duplicates and records with no link | Works that may be the same | The match score of row 12 is 0.60 or more | Decide in Review |
| | People, firms or subjects that may be the same | The lookup of row 16 finds a close entry | Decide in Review |
| | An entry made by sync that nobody has seen | Row 16 | Confirm or merge |
| | A provisional entry that is not confirmed | Row 16 | Decide in Review |
| | An edition with no work | No work could be made or matched at import | Decide in Review |
| | A work with no edition | The last edition was removed | See them |
| | A subject not in the subject list | A tag has no approved mapping (row 14) | Open Mappings |
| Files, shelves and loans | A file is missing | The file in the catalogue was not found at the last check | Open Status |
| | A file is in the folders and not in the catalogue | Found at a check | Open To accession |
| | An accepted item whose accession failed | Row 23 | Try again |
| | A printed book is not on a shelf | The copy is in a box, a stack or a queue | See the boxes and stacks |
| | A copy was not found at the last shelf check | Not ticked, and not on loan | Open Shelves |
| | A loan is overdue | The due date has passed | See the loan |
| | A shelf was not checked in 12 months | Date of the last check | Check the shelf |

The kinds about shelves, loans and files are also on Collection health, and both pages read one count. The screen shows 18 of these kinds.

### On the page

A group has a heading. A kind has its count, its name as a link to the records, one line on how it is found, and one action. Kinds with a count of 0 are shown, so that a person sees that the check ran. The block "Searches with no results" is shown to the owner and library administrators only (row 8).

### Release, requirements and stories

| | |
|---|---|
| Release | 1 for the kinds about ebooks, audiobooks, sync and differences between systems. 3 for printed books, shelves and loans |
| Touches | FR-BRW-01, FR-REV-01, FR-REV-02, FR-ADM-17, FR-SRCH-06 |
| New requirements | (1) The list of kinds of problem, each with its detection. (2) A log of problems with first seen, last seen and state. (3) "Not a problem" with a reason |
| New stories | See the gaps by kind. Mark a problem as not a problem. Make tasks from a kind |

## Row 38. Bulk changes (full design, after Nik's answer on undo)

Screen: `Bulk.dc.html` (six states), reached from picked works in the search results or in Browse, and from a list.

### States on the screen

| State | What the person sees |
|---|---|
| Choose | The picked works, the kind of change, and the value, chosen in a combo box over the entries that exist (row 16) |
| Preview | What changes on each work, and a row for each place the change is written to, with the count and how it is undone. Nothing is written yet. A list or a move to a shelf has one row, The Library |
| In progress | A progress bar with text. The person can leave the page, or stop after the current work |
| Stopped by you | "7 of 11 works are done. 4 were not started", with Go on, Undo and Leave it |
| Outcome | The count of works that are done, waiting and put back, a table with the reason for each work that is not done, "Try again" for a work that was put back, and "Undo the change" |
| Undone | What was undone, the values that were kept and why, and that nothing is left to do by hand |

### The three states of a work

| State | Meaning |
|---|---|
| Done | The change is in The Library and in each source, and it was read back |
| Waiting | A source cannot be written now: calibre is closed, the tag lock is held, or the file writes are planned for tonight. The write is in the outbox and is sent when the source is free. Waiting is not a failure, and the person has nothing to do |
| Put back | A write was refused or was read back with another value. The tags or values of that work were put back from the backup made before the write, and the work is as it was |

A work is done, waiting or put back. No work is left half written.

### How a bulk change is written

- The change is one **batch**, announced by The Library before the writes (the safety stop counts announced batches as planned).
- For each work the source is written first and read back. Then the outbox rows for the mirrors are added (rule 6).
- Tag writes go through the one tag writer, one audiobook at a time, under the lock, with a backup before the write (rule 5, CON-08).
- Above a number of audiobooks that is measured in release 0, the file writes are planned for that night's batch, which can be cancelled on Status. The works are "waiting" until then.
- Emby follows the files: it reads the tags at its next scan. A collection or a genre that the plugin holds is written through the plugin, as an outbox row of its own.

### Undo (Nik's answer)

- Undo is a **new batch of reverse field changes**, for the fields that the batch changed. It is sent through the outbox, source first with read-back, like any change.
- A value that was **changed again** after the batch is kept. The outcome lists each such value with who changed it and when.
- A write of the batch that is still waiting is withdrawn.
- Backups are used only for a write that failed its read-back. They are not used for undo.
- No manual step is left. The undo has the same three states for a work. Undo is offered for 30 days. After that the button is not shown, and the page says why.

Other states, each a short message on the Outcome page: a work was changed by someone else between the preview and the run (the preview is made again for that work, and it is not written until the person agrees); the person may not change these records; the safety stop held the batch (a link to Status); the undo is waiting for a source.

### Release, requirements and stories

| | |
|---|---|
| Release | 3 for changes kept only in The Library (lists, moves to a shelf). 4 for facts with a source outside The Library (subjects, series). The outbox, the batch and the three states exist from release 2 |
| Touches | FR-EDIT-03, FR-EDIT-04, CON-06, CON-08, rules 5 and 6 |
| New requirements | (1) A preview with a row for each place. (2) The three states done, waiting and put back for each work. (3) A stop by the person. (4) Undo as a batch of reverse changes, with later values kept and listed. (5) A bulk change is an announced batch |
| New stories | Change picked works. Stop a bulk change. See the outcome. Undo a bulk change. See the values that were kept |

## Short designs

### Row 6. Search inside the text of ebooks

Screen: `SearchText.dc.html`, and the "Search in" choice on `Search.dc.html`.

A second place to search, chosen under the search field: "The catalogue" or "The text of the ebooks". It is not mixed into the catalogue results, because a result here is a passage in an edition and not a work, and because it has an address that can be bookmarked (row 7). The search field in the top bar searches the catalogue.

A result is an ebook edition (a level-two heading) with its passages. A passage has the place in the book (chapter, and how far through), the words around the hit with the hit marked, and a control named with the chapter that opens calibre's web reader at that place. The ebooks that are searched can be narrowed by author, subject, series and language. The other fields and filters of the catalogue do not apply.

States: passages found; no passages (with a link to search the catalogue); the index is being made (a count of ebooks done, and results from those); calibre is closed (passages from the text read earlier, and the reader cannot be opened); an ebook with no text that can be read is counted in the note.

calibre has its own full-text index. Whether The Library reads that index or builds one is checked in release 0 (agreed by Nik). The design needs the passages, the place and a way to open the book there, whichever is chosen. The release is fixed after the check. New requirements: full-text search of ebooks as a second place to search; a passage result with its place; the four states.

### Row 7. Search state in the address

Accepted. The query, the filters, the sort, the page, the view (list or covers) and the place to search are in the address (FR-SRCH-04).

### Row 8. Searches, for the owner and library administrators

Screens: `SearchLog.dc.html`, `NotAllowed.dc.html`.

The Searches screen is open to the owner and to library administrators (Nik's answer). Other accounts have no route to it: the item is not in their menus, and the address gives the page "You cannot open this page", which names the page and the roles that can open it (FR-ADM-04). The block "Searches with no results" on Gaps follows the same rule. FR-SRCH-19 says "for Nik under Tools" and should name the two roles and Administration.

### Row 10. Work page: the editions compared

Screen: `Work.dc.html`, "The editions compared". A table with a column for each edition and a row for each fact: year of the edition, publisher, language, translator, narrator, length, abridged or not, where the copies are, and the person's reading. A missing fact has its reason. Below 720 pixels the same facts are one card for each edition, and the table has `display: none`, so a screen reader meets one of the two. Release 1. FR-PAGE-07 gains translator, abridged, where the copies are and the reading.

### Row 13. Subjects: scope note, history of a term, comments

Screens: `Subjects.dc.html`, `Browse.dc.html`. A subject has a scope note, a dated history and comments. The history has lines that The Library writes and lines that a librarian adds with a date. Librarians can comment. Another name is looked up before it is added (row 16). Release 3 for the first lines of the history (row 17), release 4 for editing.

### Row 14. Typed mappings

Screen: `Mappings.dc.html`. A mapping records how a term in one list relates to a term in another: exact, close, broader, narrower, related or none. The lists are the calibre tags, the audio tags, the subject list, and the genres, tags and collections of Emby through the plugin. A mapping is proposed with its evidence, and Nik approves or declines, one by one or in bulk for the exact ones. The trial on matched pairs applies the approved mappings to the 180 works held as ebook and audiobook and compares the subjects from both sides. A tag with no fitting subject leads to "Add a subject" (row 16). A mapping changes nothing in calibre or Emby. Release 4. At 390 pixels the table is read as stacked rows.

### Row 15. Personal and task labels: My Lists and the queues

Screens: `Lists.dc.html`, `ListOne.dc.html`, `LabelSort.dc.html`, the side bar item "My Lists", `Main.dc.html`, `Tasks.dc.html`.

- **My Lists** are the lists of a person. A person makes, renames, reorders and retires lists, and each change has Undo. A retired list keeps its works and can be brought back. A list is private unless the person shares it with named people, who can see it or also change it. Lists shared by others are in a block "Shared with you". Lists are not offered as subject filters.
- **A pile** is a list with "Show on Home as a pile" ticked. "Reading now" is one.
- **To catalogue and To shelve are queues**, not lists (Nik's answer). They are shared by the library team: the owner, library administrators and librarians see them, and no other account does. They are on Home for those roles, under Tasks, and they are where Quick capture and the accession put books.
- **Task labels** become tasks, one for each book that had the label.
- **At the migration** each label of the current app goes to the subject list, to Tasks or to a list, with a proposal and the reason. The first subject list exists by then (row 17), so labels are sorted once against it. A label that would make a new subject is accepted one by one after the lookup, and is not part of "Accept the proposals". Labels with no proposal stay on their books.

Data: `list` (owner, name, position, shown on Home, retired), `list_item`, `list_share` (person, can change), `queue_item` (queue, copy or item, added). Release 3. Touches FR-BRW-11, FR-ADM-10, FR-SRCH-16, FR-ACC-02. Open: Undo after "Take off the list" on a list page is stated and not drawn.

### Row 17. The first subject list

Screen: `OntologyStart.dc.html`. Confirmed by Nik: the ontology is held in The Library, and its first version is mapped to the one in Emby or deliberately replaces parts of it from a merged ontology. It is made **before the migration**.

Procedure: (1) the genres, tags and collections are read from Emby with the hierarchy of the plugin; (2) the terms of calibre, the audio tags and the workbook are merged into one list of candidates; (3) a decision is proposed for each element of Emby, with the evidence; (4) Nik decides; (5) the list is made in The Library, and Emby is not changed; (6) later the changes can be sent to Emby with a preview and an undo.

| Decision | For | Result |
|---|---|---|
| Kept | An element of Emby | A subject with the same name |
| Replaced by | An element of Emby | A subject with the revised name, chosen from the candidates. The old name is another name |
| Merged into | An element of Emby | Another name of the chosen subject |
| New | A candidate that Emby lacks | A subject, with its broader term chosen |
| Not a subject | An element of Emby that is a kind of recording, a franchise collection or a series | Goes to the kinds of recording, stays a collection in Emby, or becomes a series |
| Not decided | | The list cannot be made while one is left |

The term is chosen in a combo box over the candidates and the terms already decided. A term that is not found is a decision "New". Release 3, before the migration. After the list is made, the screen is read-only as "How the list was made".

### Row 19. Source system and version

Each audit row names the system the event came from and its version at that time: The Library, calibre, Emby, the Media Ontology plugin, the tag writer. The versions are read at each check. They are a column of the audit trail. A line of the history on a record names the source in words ("Changed in calibre") and has no version (Nik's answer).

### Row 20. Former owners, booksellers, binders and donors

Screens: `Copy.dc.html` ("People and firms with a role on this copy"), `People.dc.html` ("Roles on copies"). A person or firm has a role on a copy (former owner, bookseller, binder, donor), with dates and the evidence. It is added through the lookup of row 16. The seller of an accession lot (row 21) is the same link. Release 3.

### Row 21. Accession register and collection health

Screens: `Register.dc.html`, `Health.dc.html`.

**Entries and lots (Nik's answers).**

| Rule | |
|---|---|
| Entry | One entry for one item, with its own number (year and running number). The Library makes it: for a printed book at capture, for an audiobook when its folder is found in Incoming, for an ebook when it is added to calibre or found waiting |
| Lot | Groups the items that came in together. A purchase is a lot. For ebooks and audiobooks the lot is the date and time of the accession run |
| Lot price | The price recorded for the lot. When none is recorded there, the sum of the prices paid for its items. When both exist, the lot price counts and the difference from the sum is shown. Nothing is divided over the items automatically |
| Recommended retail price | On the entry of an ebook or an audiobook, with currency and the date it was looked up. Empty with the reason "Not looked up yet" until it is filled in, from a bundle (row 23) or later from a shop connector. Shown to each account |
| Price paid | Empty unless the person who does the accession fills it in. Shown to the owner only, as are lot prices |
| Existing holdings | One opening lot for each known purchase, and one lot "Held before the register began" for the rest |

Data: `accession_lot` (number, kind: purchase, gift, accession run, opening, before the register; date and time; from whom, as a link through row 20; price, currency), `accession_entry` (number, lot, item or copy or edition, date, rrp amount, currency, date looked up, source; price paid, currency; reason where a price is empty).

**Collection health** lists measures of the books and files (condition recorded, not on a shelf, shelves not checked, copies not found, loans overdue, files missing, the last backup), with a table by bookcase. The measures for files and backups exist from release 1, and those for shelves and loans from release 3.

Release: 1 for entries and lots of ebooks and audiobooks, 3 for printed books and opening lots. New requirements: the register with entries and lots; the lot price rule; the recommended retail price; who sees which price; opening lots; the health page.

### Row 25. Covers

Screens: the Covers view on `Search.dc.html` and `Browse.dc.html`; slips on `Main.dc.html`; `ListOne.dc.html`; `PhoneBook.dc.html`. Where a book is drawn as a book, the cover image is used when there is one, and the placeholder when there is none. The covers in the sketch are drawn stand-ins. Spines on shelves stay spines. The text alternative of a cover names its source (NFR-ACC-03). Release 1.

### Row 29. Links around a work

Screen: `Graph.dc.html`. A person chooses one, two or three steps, and one is the default. Shelf links stay off by default. The list has each link and the step at which it is reached. The drawing has 40 links at most: the lower step first, then the stronger kind of link. When there are more, a line says how many are drawn of how many, and the list stays complete, in pages.

### Row 24

The ranking of less important ebooks is out of the design for now.

## Decided for Nik, to be confirmed

1. Row 16: the tick is asked whenever the lookup list has an entry. The qualifier is free text. The unique index is on kind, name and qualifier.
2. Row 16: a name from sync with a close entry is held as a provisional entry, so that the edition can be found until Review decides.
3. Row 23: the gate for "can be accepted" (the five conditions), and the sample of 20 for a group of more than 20.
4. Row 23: batch of 25, pictures of 1,280 pixels, about 10 subjects in the shortlist, a bundle closes after 30 days.
5. Row 23: photographs of bookplates and inscriptions are left out of a bundle unless ticked.
6. Row 21: entry numbers are the year and a running number; holdings from before the register have the year 0000.
7. Row 21: a purchase lot is made at capture from the same source within an hour; the person can move an entry to another lot.
8. Row 12: the weights and the four thresholds.
9. Row 18: the History page under Insight stays as it is.
10. Row 22: a moved book goes to the right-hand end of the target shelf.
11. Row 29: 40 links at most in the drawing.
12. Row 15: a person shares a list with named people, to see or also to change.
13. Release labels: the bundle in release 1, its accession in release 2, capture and the first subject list in release 3.
