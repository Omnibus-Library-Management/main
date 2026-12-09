# Nik's answers to the 41 rows of the design-practice checklist

Given on 9 December 2026. The rows and the recommendations are in the plan, under "P4: recommended answers for the 41 checklist rows". "Accepted" means the recommendation in the plan was accepted.

| Row | Answer | Addition or condition from Nik |
| --- | --- | --- |
| 1 to 5 | Accepted | |
| 6 | Accepted | A separate full-text search for ebooks is wanted. Whether The Library reads calibre's full-text index or builds its own is checked in release 0 |
| 7 | Accepted | To be implemented |
| 8 | Accepted | The screen is available to system administrators alone |
| 9 | Accepted | |
| 10 | Accepted | Prototype wanted |
| 11 | Accepted | |
| 12 | Accepted | Merges are proposed by a matching algorithm, and a person can also select several works and choose Merge |
| 13 | Accepted in part, as recommended | Scope notes, dated history and a comments field are prototyped |
| 14 | Accepted | Prototype wanted |
| 15 | Accepted | Task labels go to the Tasks list. Personal labels go to personal tag lists that a person can configure, in their own item of the menu, named "My Lists" |
| 16 | Accepted | Lookup before create is very important. Prototype and full design wanted |
| 17 | The recommendation is accepted: the ontology is held in The Library (D6) | The first ontology is mapped to the ontology already in Emby, or elements of it are deliberately replaced with revised ones from a merged ontology of all sources. Confirmed by Nik |
| 18 | Accepted | The inline history has the events a user cares about. The full audit trail is reached separately. Prototype wanted |
| 19, 20, 21 | Accepted | To be in the prototype |
| 22 | Accepted | A case has any number of shelves. Shelves are reordered in a case, and books are moved along a shelf, between shelves and between cases by dragging. Each drag also has a way that needs no dragging (WCAG 2.2, 2.5.7) |
| 23 | Accepted | A way to give the incoming content to a Claude session for classification, and then to take it into the accessioned collection. The way is a bundle that a person gives to the session. It includes the images, a session reaches it easily, and its structure is chosen for accuracy and low token use |
| 24 | Accepted in part, as recommended | One subject list and owner-only attributes are accepted. Ranking less important ebooks lower is kept out of the design for now |
| 25 | Accepted | Where a book is drawn as an object, its cover image is used when there is one |
| 26 to 28 | Accepted | |
| 29 | Accepted in part, as recommended | A person chooses one, two or three steps of links, and one step is the default |
| 30 to 34 | Accepted | |
| 35 | Accepted as recommended | Prototype wanted, with the list of kinds of problem that are logged |
| 36 | Accepted | |
| 37 | Accepted | |
| 38 | Accepted | The undo is complete, and no manual step is needed after it is started |
| 39 | Accepted | |
| 40, 41 | Accepted | |

## Answers to the review questions, 9 December 2026

| Subject | Answer |
| --- | --- |
| Row 8, who sees the Searches screen | The owner and the library administrator roles |
| Row 16, a new name from calibre or Emby that matches nothing | The Library makes the entry and marks it as made by sync. When a near match exists, the name goes to Review |
| Row 23, after a classified item is accepted | The Library does the full accession: tagging and the move to Tagged for an audiobook, the add to calibre for an ebook. These are writes outside The Library, so they start in release 2 |
| Rows 15 and 17, order of work | The first subject list, mapped to Emby's ontology, is made before the migration |
| Rows 18 and 19, source and version | The version is in the audit trail. An inline history line names the source and has no version |
| Row 15, the piles "To catalogue" and "To shelve" | Shared task queues, visible to the library management and administrator roles and to no other account |
| Row 38, undo after a later change | The later value is kept and listed. The undo is a new batch of reverse changes through the outbox |
| Row 12, what is contentious | The list in the design of row 12 is agreed |
| Row 21, what an entry of the accession register is | One entry for one item. An entry is linked to an accession lot, and the lot groups the items that came in together |
| Row 21, prices | The price of a lot is the price recorded for the lot. When none is recorded there, it is the sum of the prices of its items |
| Row 21, ebooks and audiobooks | They get entries. An entry has the recommended retail price by default. The price paid is blank unless the accessioner fills it in. Their lot is the date and time at which they were accessioned |
| Row 21, who makes entries | The Library makes them for printed books, ebooks and audiobooks |
| Row 21, existing holdings | One opening lot for each known purchase, and one lot "held before the register began" for the rest |
| Row 8, the search log | A logged search has no name of the person who searched |
| The accession register | Librarians can open it. The price paid and lot prices stay visible to the owner alone |
| A renamed audiobook folder | It is recognised by its MusicBrainz id or its audio fingerprint, and it is not marked as gone |
| What cannot be undone | The first import, an accession run and some fields cannot be undone. The page says so before the person starts |
| An empty fact at the first import | It gets no reason |
| Row 8, the search log, retention and start | A logged search is kept 12 months. Logging starts in release 1, and the Searches screen comes in release 5 |
| A recorded check as a kind of acceptance criterion | Accepted. A criterion that is an act on the owner's own systems, which no pipeline test can do, is a recorded check with a name, its steps, the expected result and the evidence |
| Work packages built at the same time | Agreed. Within a release, packages that the plan marks as independent may be built at the same time. The gate between releases stays |
| The public repository | Nothing that identifies the household or exposes its systems or its catalogue is written in it. That covers counts from the real catalogue, host names, paths, ports and installed versions |
| The shortest PIN | 4 characters |
| Who decides a safety stop | The administrator |
