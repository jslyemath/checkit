# Roadmap

**The one list of what is still to do, for every repo.** It replaced
section 15 of the design document on 2026-11-17, and before that six
"Still open" sections had to be read together to find it. When an item is
done, move it to **Done** at the bottom with a date and the notes section
that records it -- do not leave it struck through here.

References: `DESIGN n.n` is a section of `checkit-printit/DESIGN.md`;
"notes, X" is a `##` section of `CODEBASE_NOTES.md`.

## Real work

| | what | repo | where written up | blocked on |
|---|---|---|---|---|
| 1 | **One real gradebook round-trip.** The export is built, rewritten against his own `apply_to_brightspace.py`, audited against the record, and byte-identical to the old CLI path on his 11-13 exports. What it has never had is an upload and a re-download to compare | printit | DESIGN 14.6, 18 | him, at the next grading |
| 2 | **A second way of working out the export.** His `apply_to_brightspace.py` worked out every mark two separate ways and refused if they disagreed. printit works it out once, then checks that the file it wrote matches that plan (`verify_export`, `changed_lines`) and that every cell agrees with the record (`audit_export`). A second, independent calculation would catch only a mistake both of those miss. My view (2026-12-15): not needed while he looks over each export before uploading; worth it only if the export ever runs unattended | printit | DESIGN 18 | **his call**: keep or drop |
| 3 | **Read marks in, one way**, to seed a record from an existing gradebook | printit | DESIGN 18 | a decision: what a mark with no printed paper behind it looks like on Progress |
| 20 | **A title and date already used: his look.** Built 2026-12-02. When Print job's title and date match an assessment already on Prior assessments, Build PDF becomes the grey outlined button. To check on Demo: title **Checkpoint B**, date **Nov 2** -- outlined, and a click asks "Replace Checkpoint B...?" with when it was built and how many papers it holds; title **Checkpoint A**, date **Oct 26**, which is graded -- Build does not run, and the list under it says to change the title or the date. If both behave so, close it | printit | DESIGN 36; notes, "A title and date already used" | **his eye** |
| 5 | **The Settings tab's boilerplate editor.** A form can be created or attached from the app; editing its fixed text cannot | printit | DESIGN 12.6 (stage 8h) | **31**, the redesign of that tab (his word, 2026-12-15) |
| 7 | **A corpus of real, masked crops** for the scan thresholds, so a change to one is checked against every stack so far rather than the latest | printit | notes, "The whole codebase, read by a different model" | masked crops from a second stack |
| 8 | **The re-scan glyph.** When a paper already graded comes back through Scans, it is marked twice: a "re-scanned" chip on that job's card, and a small icon beside the assessment's name in that paper's row. Both borrow the Prior assessments tab's own icon, `record` (a page with a circular arrow). The question: should it have one of its own, a circular arrow alone? Drawing one needs the measured harness (r >= 5.8 was solved at 21px; a chip draws at 18). Demo has no re-scanned paper to show | printit | -- | his eye |
| 28 | **The id grid on a printed and scanned page.** Since DESIGN 45 the grid is on a row of its own in the body, not beside the name's underline. `scans.id_grid` should still find it (crops are relative to the mark), and the tests that cut it from the PDF pass; a real page through a real scanner has not been tried | printit | DESIGN 45.7; notes, "The top of a printed page" | **him, at a printer**: print a spare from Demo, write an id, scan it back in |
| 29 | **One row height for every table, and controls in a row big enough to hit.** His words, 2026-12-15, looking at Prior assessments: "we really need to take a look at the table row sizes, and standardizing them across the app"; "those buttons for delisting and emailing are way too tiny" (measured on Demo: a 20px button holding a 13px glyph, in a 35px row). Measure every table's rows and the controls in them first, then a DESIGN section | printit | -- | nothing |
| 30 | **Tidy the home folder** (his ask, 2026-12-02). Nothing is mixed between courses; three things confuse: (a) builds land in `~/CheckItPrintIt/<course>/<run>/` while the course itself is `~/CheckItPrintIt/courses/<course>/`, two folders named after each course; (b) `~/CheckItPrintIt/jobs/` holds the job folders built before DESIGN 27 (24 on 2026-12-02), read by `printjob.find_job` and `course.newest_job`, never written; (c) the shared `email.toml` left behind by DESIGN 34, read only as a starting point. Every move touches his real files and paths the record holds, so each needs a DESIGN section and a dry run first, and nothing with marks behind it is moved without its record following | printit | notes, "One email template per course" | nothing |
| 12 | **The footer code names its course, not its format.** His direction, 2026-12-18: the code's leading `C1` is a format tag, and reworking the code's layout mid-semester should never be needed. Instead a course carries the version of printit that made its codes, so Scans knows how to read them, with older layouts kept as a legacy translation in the app; the leading slots name the course or bank the paper came from. Open for the DESIGN section: how a course is named in two or three characters, how the payload stays within 9mm at level M (at most 12 characters today), and how papers already printed with `C1-` keep reading | printit | DESIGN 14.10, 14.12 | a DESIGN section, with him |
| 31 | **Redesign the tabs he is unhappy with.** His words, 2026-12-15: "I am unhappy with the state of a few tabs." Settings is one (5 waits on it); which others is his to name | printit | -- | **him**: which tabs |

## Decisions that are his

| | question | where written up |
|---|---|---|
| 13 | **What a hand-written bank's skill list looks like.** MAT 206 may be rebuilt with exercises written by hand rather than generated. printit keeps a bank's `Skill Descriptions.tex` in step with its `bank.xml`; the question is whether a hand-written bank's `bank.xml` needs a different shape. Nothing to decide until that rebuild starts, and it belongs with that work | DESIGN 11.4 |

## Never run, so not known to work

- **`wrapper.sage`** was changed to match the Python wrapper (RV-11) and
  has never been run: there is no Sage on this machine.
- **The wheel.** `appsscript/` is listed as package data (RV-9) but no
  wheel has been built to check it is inside. In `checkit-printit`:
  `pip wheel . --no-deps --wheel-dir dist`, then look in the `.whl` (a zip) for
  `appsscript/`. Needs a `setuptools` download.

## Small, known, not urgent

- **Sorting widens the column sorted on**: the rank ("# ↑ 2") takes
  room, so the columns to its right move under the pointer (Print's Sec
  moved 11px on 2026-11-28). The reset no longer does (notes, "The
  roadmap, worked through"). Not a plain fix: the room can be kept for
  the mark on every heading, which widens every sortable column for
  good (Progress has one per skill), or the mark can sit over the
  padding and its neighbour. His look to pick (2026-12-15).
- **Version letters can share an exercise.** `choose_seeds` keeps a
  skill's letters on different seeds, and in mat-106 many seeds hold the
  same exercise: printable seeds against distinct exercises, D1-E 600 to
  2, W4-E 300 to 2 and 5, W1-E 600 to 10, R1 150 to 12-18 a variant
  (counted 2026-11-30). With three versions D1-E always repeats one. May
  be intended for some skills; his to say, then a DESIGN section before
  any change, which must not alter a past run's draw (notes, "Students
  and keys as separate PDFs", last paragraph).
- **D4's stock problem** (the original type): the full stop after its
  percent wraps alone onto the next line on the site; it says "his
  phone" then "their investment"; and by hand it asks for things like
  47.3% of $812.56, heavier than the four types beside it. His to say
  whether the numbers are meant to be that heavy (notes, "D4: four more
  problem types").
- **A paper saved as absent is not offered for a sheet matched by hand**
  when the stack is read again: a settled paper is not asked about, and
  the match offers only papers in the table. Mark it on Progress, or
  match the sheet before saving the absence (notes, "Matched by hand,
  kept on a re-read and undoable"). Not a plain fix: offering it means a
  hand match would undo a saved absence, which changes the record. His
  decision first (2026-12-15).
- **A page that overflows onto a second sheet prints a grading box
  there** unless its template sets `\thispagestyle{skillcontinued}`, and
  Scans then suggests "Not yet" for that sheet. Only FCP starts a second
  sheet today, and it sets the style (notes, "Scanned to emailed, in one
  test").
- **One course's pseudonym can be another vault's real value.**
  `privacy.mask` runs every vault in turn, and Demo's invented students
  are drawn from the same pool of names as every vault's fakes. One MAT
  106 pseudonym is a Demo student's name, so Demo's vault masks it a
  second time and `vault unmask -c "MAT 106"` gives back a Demo
  pseudonym in that spot (counted 2026-11-29). Nothing real shows; one
  name unmasks wrongly. Fix in `_invent`'s choice, across vaults (notes,
  "A seat invented a second student"). Mending the existing case means
  re-inventing one pseudonym in MAT 106's real vault: ask him first.
## Waiting on the world, not on work

- **Nobody but its author has driven the Scans tab.** The save path, the
  re-match and the clash warning are tested and have run against real
  pages, but not in someone else's hands.
- **Four calibration numbers**, each fitted to one stack off one copier,
  each wrong on a different one. They want a second scanner or a second
  term's stack, not another guess:
  - `INK_FLOOR` (0.005) -- below it, a page with no code is blank rather
    than unreadable. Made against simulated scans.
  - `BESIDE_MAX` (0.60) -- more ink beside the box than this is working,
    not his `?`. Fitted to the 62 pages of 2026-10-26.
  - `digits.ACCEPT` (-4.5) and `digits.MARGIN` (2.3) -- the id grid's
    floor and lead. Four pages, two pens, thirty-six digits.
  - `scans.ID_INK` (240) -- paper versus printed rule when finding the
    grid. His copier: rules 205-235, paper 250-255.

## Look and feel, parked deliberately

Each is his call, and each was parked for a reason (DESIGN 13.8).

- **Section bands vanish under any sort that is not by section**, so the
  820/830 split goes invisible. The trade of the design; not ruled on.
- **Section header treatment.** Six tried, six rejected; to be judged
  against a whole tab on screen.
- **The rail folds to icons below 900px**, so a narrow window never shows
  labels. The right threshold is unknown until used at a real size.
- **A thin top strip, or none.** Nothing replaced the top bar.
- **The glyph pass** (opened 2026-11-08): the Settings gear, the door and
  the Runs glyph are done. Ask him whether the pass continues.
- **The Roster's "remaining comments"** were never enumerated (2026-10-20)
  and are not recoverable. The items above are what he could react to
  instead; do not go looking for a list that does not exist.

## Stretch

- **(6) Make the four renderers agree** -- put here, the most distant
  part of the list, by him on 2026-12-18. Each exercise is written once,
  in SpaTeXt, and four separate programs turn it into what people see:
  the student page (Svelte), the instructor view (`html.xsl`), print
  (`latex.xsl`) and the LMS export (`pretext.xsl`). On four rarely used
  constructions they disagree: a hint (a knowl) with both text and
  sub-parts; several closing notes (outtros -- print keeps the first);
  formatting inside maths (an element in `<m>` -- the stylesheets keep
  the first text only); italics (`<em>`) in a title. Proposed ruling:
  show everything, everywhere. MAT 106 uses none of them, and `checkit
  check` reports any exercise that does (`dropped`, `nested-in-m`), so no
  student sees a difference today. Touches upstream code and what
  students see; the student page has no JS tests, so it is checked in a
  browser (notes, "The renderer check").
- Drive folders and student emails. Explicitly last.

## Done

Newest first. Older work is in the notes; search them by date.

- **2026-12-15** -- The send panel has the email card's pills (DESIGN 49, his yes to 19): Settings' `fieldChips` beside Subject and Body, one `insertTag` for both cards. Five small fixes: Seating's page ends at the window's edge (DESIGN 48.12); `drop_columns` copies a line above the header as written; `checkit check` skips a field in a section that does not draw; EX3 uses SpaTeXt's list; the dead `Jumbotron.svelte` is gone, so `svelte-check` passes. His answers: a page with no code goes to the blank or unreadable pile and needs nothing else (10); the scan's thresholds are the app's, the passes each skill needs the course's (11). Notes, "His answers on the roadmap, and five small fixes".
- **2026-12-15** -- his look: the mail glyph on Prior assessments is right (15). Emailing students is done end to end.
- **2026-12-15** -- Seating read from across a room (DESIGN 48): the surname semibold under a bold first name at most 26px, the mode bar 13px at 600 with 22px icons, one grey for a control at rest, the `...` centred, a dropped card sliding from where it was let go, one icon size in every corner and the square icons redrawn. Notes, "Seating, read from across a room".
- **2026-12-15** -- The flat look (DESIGN 47.8-47.11, his answers): every control a fill (`--surface-3`), no grey frame round a control or a box, a text field outlined at 3:1; Seating's second line never under 10px; Demo built as an instructor builds a course, names through `roster import`. Notes, "The flat look".
- **2026-12-15** -- One button: 32px, 13px text, 8px corners, written once for a plain, primary, `.pbtn` and `.pdate` button (DESIGN 47.1; it was 36.5, 34 and 32px). 8px on every control's corner (47.2). "LMS export" a section heading like the others: nothing styled a bare `h3` (47.3). Notes, "One button".
- **2026-12-15** -- Weight by one rule, every tab (DESIGN 46.3); the track a recess with no border (46.4, his A); Seating's section switch sized to its island (46.6), and every "pick one" checked against the track. Notes, "Weight by one rule".
- **2026-12-11** -- A table is as tall as its rows, up to the room, and keeps no blank strip for a scrollbar it does not have (DESIGN 46.1). The version letters measured centred (46.2). Notes, "A table its own height".
- **2026-12-11** -- The top of a printed page (DESIGN 45): two header rows on a skill's first sheet when the paper has an id field, one row everywhere else; the skill header one row, the slug in a block as wide as itself. `\setname`, `\setsect`, `\setsid` read a value, `Blank` or nothing alike; Print names, Print IDs, Write-in IDs and Scan code on the Print tab; `[noqrcode]`, unknown options refused; an older bank theme refused before compiling. FCP's long title in the description's grey (his pick; Red was 3.1:1). Installed into mat-106 and published. Notes, "The top of a printed page".
- **2026-12-11** -- The email card as he picked it (T1, C1, menu below): folder tabs Template / Preview, the fields as words in pills grouped Student / Assessment / You with the tag as the only hover, the date's formats in a menu under Date (hold, arrow, or Down), the preview in the app's face with To and Subject. Print's menu became the app's one menu. Notes, "The email card, as he picked it".
- **2026-12-11** -- Seating's last two rules in capitals (the room note and the projector bar) are gone, and the no-capitals test now reads every stylesheet rather than only `style.css`. Nothing visible changed. Notes, "The last capitals, in Seating's own stylesheet".

- **2026-12-06** -- his look: MAT 106's Roster with First and Last split (DESIGN 22) is right, the one compound surname included; the Print tab's glyphs at their real size are fine (DESIGN 23); and Build keeps both the amber outline and the word Rebuild when a run would be replaced (DESIGN 36, 37). Notes, "Preferred names, and the registrar's in two columns", "The Print job tab, redesigned".

- **2026-12-06** -- the push check no longer prints Click's deprecation warning: `names check --push` reads git's refs with `sys.stdin.read()` instead of `click.get_text_stream`, and that path has its first command-line test. Notes, "A push without a warning".

- **2026-12-06** -- he is good with the Print tab's Build (DESIGN 37), Scans' four kinds of paper (DESIGN 38 to 41), headings without capitals and "Checking" (DESIGN 42, 37.7), the rail and 4.5:1 text (DESIGN 43), and one left edge in a table (DESIGN 44). No app server was running that day, so the next start loads all of it. Two questions they raised are rows 26 and 27. Notes, "Build shows its progress and then its files", "A paper that is no one's" to "A spare matched at an earlier save", "Headings without capitals", "The rail, and text that can be read", "One left edge in a table".

- **2026-12-03** -- the pull request for Steven is settled: he fixed
  the XSLT break his own way (xslt-polyfill, upstream 0.2.10), so ours
  is not his to update. We keep our precomputed formats and do not take
  the polyfill. Notes, "Steven's own XSLT fix".

- **2026-12-02** -- one email template per course (DESIGN 34); the
  old shared one is only a starting point. Notes, "One email template
  per course".

- **2026-12-02** -- the Print tab pulls by itself, behind a refresh
  button; a name for papers and one for emails (DESIGN 33). Notes, "The
  Print tab pulls by itself; two instructor names".

- **2026-12-02** -- connecting to Google, calmly (DESIGN 32): the
  script ends a grant on its own "All set" page instead of Google's
  "Error"; Settings lists what Google will show before he goes, names
  the account signed in, and notices each step itself. Notes,
  "Connecting to Google, calmly".

- **2026-12-01** -- the mail permission: Update the script ends on the
  grant card until mail is allowed (Google refuses `MailApp` alone, so a
  ping had said "ready"). Notes, "The mail permission: Google refuses
  mail only".

- **2026-12-01** -- sheets matched by hand survive a re-read and can
  be unmatched (DESIGN 31.6, 31.7); the server no longer remembers a
  stack's old corrections over the record's. Notes, "Matched by hand,
  kept on a re-read and undoable".

- **2026-12-01** -- a paper of several sheets is one row on Scans
  (DESIGN 31): a missing sheet is a warning, a paper without its first
  sheet shows the next, a sheet matched by hand joins its paper, and the
  viewer scrolls through every page, on Scans and Progress. Found on the
  way: a lost second sheet was recorded, and would have been emailed, as
  absent. Notes, "A paper of several sheets is one row on Scans".

- **2026-12-01** -- scanning to emailing tested as one chain
  (`tests/test_mail_from_scan.py`): a real build, a copier's stack,
  Scans' save, the saved template, a send and a second send, each email
  judged by the names printed on its pages. It found two ways an email
  lost pages -- a later save emptied the stack's other pages, and a
  sheet matched by hand was never attached -- both fixed. Notes,
  "Scanned to emailed, in one test".

- **2026-11-30** -- D4 has five problem types, not one: sale price plus
  tax, the amount before a change, a percent of a percent, two parts in
  one overall percent, beside the stock problem. Numbers for hand work;
  no wrong method lands on the answer. Regenerated and republished.
  Notes, "D4: four more problem types".

- **2026-11-30** -- the student copies and the keys as PDFs of their own,
  the keys 1, 2 or 4 to a page, skills kept whole; buttons to open each
  on the card and the run page; a setting of this computer to open them
  after a build; `checkit-printit split`. printit DESIGN 30; notes,
  "Students and keys as separate PDFs".

- **2026-11-29** -- a paper's skills print in bank order (R1 and R2 were
  landing wherever "add for everyone" put them). DESIGN 28; notes, "A
  paper's skills print in bank order".

- **2026-11-29** -- a seat no longer invents a second student: a bare
  name is whoever the vault already masked under it, and a nameless
  entry (taught by a gradebook export) takes the first name a file
  gives. MAT 106's vault repaired. DESIGN 29; notes, "A seat invented a
  second student".

- **2026-11-28** -- a job folder belongs to its course (was 18): new jobs
  are written under `courses/<name>/jobs/`, and an old run's job is read
  from the shared folder only if it names this course or none. Nothing
  moved; all 14 of MAT 106's runs still find theirs. DESIGN 27; notes,
  "A job folder belongs to its course".

- **2026-11-28** -- masking finished: no pseudonym is invented that the
  folder already holds, and every twin must unmask back to its source
  exactly (another session's work of 11-27, taken over); a later
  student can no longer be drawn the fake already standing for an
  earlier one's preferred surname. Notes, "A pseudonym that was already
  in the file, finished".

- **2026-11-28** -- the roadmap worked through: the suite has its own
  home (was 9); a course with no `availability.toml` gets an empty Skills
  view and can save; a course with no seating chart is refused in a
  sentence; Print's sort reset on the leading name, in room every
  labelled heading keeps for it; the old Print styles gone; the viewer's
  old-bank advice without `-r`. The seam between Print's tick and the
  name: reproduced by neither of us after the frozen-block work, so
  closed. Stale entries corrected (15 to 17 are committed; the row
  height and the Roster's old Name column were settled). Notes, "The
  roadmap, worked through".

- **2026-11-28** -- his choices on the frozen block: a cap of a third
  of the scroller, thawing from the right but never the leading name,
  and a 140px limit on each name part. The track a rounded rectangle;
  Print's skills headed Individual and Everyone. DESIGN 26.10; notes,
  "The frozen block's width".

- **2026-11-28** -- the second pass: one heading and one cell for every
  table (Print's bold names and cut-off headings gone), Prior
  assessments' four tables and the gradebook's on `makeTable`, `#` out of
  Print's frozen block, Per student on one line, one dropdown (`psel`)
  and one choice control (`makeTrack`) everywhere. DESIGN 26; notes,
  "One table, second pass".

- **2026-11-28** -- one table for every tab (`makeTable`), the Roster's
  name columns everywhere, one roominess (35px rows), one scrollbar,
  and side panels that shut to a rail; enforced by
  `tests/test_one_copy.py`. DESIGN 24, 25; notes, "One table, built".

- **2026-11-20** -- F5-E published: the 29th skill, a missing-value
  problem with a fictional student's work to analyse, online and ready
  to print. His three questions from 11-18 (the skill statement, the mix
  of kinds, the mixed-number answer): decided, no change this semester. Notes,
  "F5-E: analysing a student's proportional reasoning", last subsection.

- **2026-11-17** -- git hooks in all three repos refuse a commit or push
  that adds a real student's name, id or address. Notes, "The name
  guard".
- **2026-11-17** -- the documents reorganised: house rules in one shared
  file, this roadmap, printit's map cut from 2,191 lines to a map, the
  design document moved into the repo it describes. Notes, "The documents,
  reorganised".
- **2026-11-17** -- pseudonyms in everything printit's command line
  prints, switched on for these repos. Notes, "Pseudonyms in everything
  the command line prints".
- **2026-11-17** -- `checkit check` reports SpaTeXt the stylesheets drop
  (`dropped`), over every version, print-only ones included. Notes, "The
  renderer check".
- **2026-11-17** -- prose escaped in `latex.xsl`; the review's "from
  reading" list and duplication table. Notes, "Prose escaping, and the
  review's smaller items".
- **2026-11-17** -- RV-1 to RV-14, all fixed and break-checked; mat-106
  republished (R1 had been stale five weeks); W7 in maths; figures in the
  viewer's assessments. Notes, "Fixing what the review found" and "His
  answers, and what was done with them".
- **2026-11-16** -- the whole codebase reviewed by a different model.
  Notes, "The whole codebase, read by a different model".
- **2026-11-10** -- Progress opens section-then-surname; the section band
  pins left; each table keeps its own name order.
- **2026-11-09 to 11-13** -- the gradebook profile, `gradebook map` and
  `gradebook export`; the import file cut to what Brightspace reads.
  Matching is on `OSW_ID`, so no LMS ids need importing; printit never
  replaces a pass; Brightspace recalculates the subtotals itself.
- **2026-11-08** -- `checkit-printit vault`, and `vault mask-course`.
- **2026-11-03** -- the handwritten id; the Scans tab rebuilt.
- **2026-10-22 to 10-27** -- stage 4, Runs, the page marks, Scans,
  Progress.
- Struck as not wanted: a section filter on Progress (a misreading of the
  table sorting, which is built).
