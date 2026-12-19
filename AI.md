# AI instructions

## Goals

- Case workers and archivists find the right information fast and trust it.
- Minimalism: no field, tab or feature that isn't needed. Rarely used = less visible.
- Short, simple words.
- Everything shown is correct, or listed under known limitations in the release notes.

## Working with AI

- Answer in Norwegian unless otherwise requested.
- One thing at a time: one finding, one proposal, with a recommendation.
- No change without approval. A question gets an answer, not a change.
- Change only the template; the app in `~/sv` is read-only.
- Show proposals as a real diff before changing.
- Remove debug output when done.
- Use `rg` for searches if available; recommend installing it if speed is needed.
- System-specific notes in `AI-<system>.md` (`AI-gerica.md`).
- Commit each approved change before starting the next.

## Privacy

- Ask for `metadata.xml`.
- Use fixtures and a test user.
- Never use real data.
- Warn at once on a hit on personal data; stop reading.
- No reading of the actual database unless the user explicitly says so.
- Never show passwords, user names or hashes.
- Systems without persons: the test user is a known record with data in every tab.

## Sources for template work

- The app code in `~/sv` is the source of truth: `app/models/table.rb`, `app/models/catalog.rb` and `app/views/catalogs/`.
- Existing templates in `~/sv/vendor/available-templates/` are the pattern for XML and rubyview.
- The docs in `~/sv-docs/_docs/xml/` and `~/sv-docs/_docs/ruby/` show the intended use of each tag.
- If code and docs disagree, the code wins.

## Sources and research

- `metadata.xml` from SIARD is the source of truth for tables, columns, types, nullable and row counts.
- Check the column type before `<edit>` or comparisons. `BOOLEAN` gives `true`/`false`, not `1`/`0`.
- `CHARACTER(n)` is padded with spaces: `strip` before comparing or looking up in a code table.
- Show `BOOLEAN` as `ja`/`nei`.
- Column order in the schema shows what belongs together (`NET_DATE` comes before the net incomes).
- Tables with `_ARC` and `_BAK` can hold older data the template doesn't show. Consider them.
- Never guess meaning from column names. Ask the archivist.
- Compare with the previous version side by side (git worktree with full path), on the same test user.
- Screenshots from the source system (test users) show terms, columns and what belongs together. A known example (case and letter on the screenshot) confirms a link.
- Test users say little about how well a field is filled in. Count in the whole extract (counts only) before building a field or tab on it.
- Count in `~/sv` on a machine with the app and Solr; print counts only:
  ```ruby
  c = Catalog.all.find { |catalog| catalog.config_file&.path&.end_with?("<system>.xml") }
  rows = (1..2).flat_map { |page| c.table("<table>", fields: "<column>", rows: MAX_ROWS, page: page) }
  puts rows.count { |row| row["<column>"].nil? }
  ```
  Run with `bin/rails runner <file>`.
- Row counts in `metadata.xml` reveal gaps: few rows in the content table against many in the header table means files missing from the extract.
- The same number in two tables is not a link. Number searches across the extract hit random id fields.
- Unclear link: temporary table in rubyview with raw ids and "exists in …" per row. Remove afterwards.

## Terms

- The outward word decides: the word users of the source system use (bruker, ansatt, fødselsnummer).
- The same term everywhere: tabs, headings, columns, search and help text.
- Code uses a direct translation of the outward word (`user`, `employee`). Database names stay as they are.
- Note name clashes.
- Original table and column names in documentation and questions, not paraphrases.
- The table name is not the outward word.
- Municipalities can use different words for the same thing. Pick words that work for all, or both (`tjeneste/sak`).

## Tabs

- A new tab is a new `<table>` in the same `<view>`, with the same `<parent>` (`top` on the first level). A new `<view>` is not a tab.
- A new `<view>` only for a new starting point the archive is asked about (person, film, store).
- Tab names by content, short: `bruker`, `medisin`, `saker`. Not «kort».
- A child table opened from a row is named like the row: `saker` → `sak`, `meldinger` → `melding`.
- Order by what the case worker needs first, not by the source system: person, cases, measures, journal, messages, medication, finances.
- A new order changes `ti` in links and bookmarks. Do it before release.
- Don't copy the old system. Organize by the questions the archive gets (what was applied for and decided, what was given).
- The same rows in two views only when they show different parts of the table. Otherwise one view.
- No tab that promises more than it holds (the «dokumenter» tab showed notes without content).

## XML and rubyview

- New template: `<system>.xml` in the template root, `<description>` with the system name. Installed means a symlink in `vendor/templates/`.
- `metadata.xml` stays out of the repo.
- Try an XML view first.
- The app only looks in `vendor/templates/` (installed templates). It picks the longest file name found in the catalog title or the first line of the description; spaces, `_` and `-` are ignored.
- Rubyview around an XML table (`<name>` and `<rubyview>`, the file ends with `render "table"`): search, lookup, `<edit>`, links and printing work as before. The rubyview only adds something above or below.
- Download renders the rubyview first, so changes to `@docs` are included.
- Rubyview without `<name>` fetches everything itself with `table()`, and has no search.
- Child table (click on row): `<parent>` is the `<name>` of the parent. The app takes the first table with that name; the same `<name>` more than once is ambiguous.
- The child table's `<foreignkey>` can be any column; it gets the value of the parent's primary key.
- All tables with the same `<parent>` become tabs side by side.

## Names and language in code

- Variables, methods and tests in English. Fix English misspellings (`medicin` → `medicine`).
- Exception: keys in code tables use formal names from the code list, lowercase and underscore. Variables for code lists are named like the key.
- Partials that show lists are plural (`_situations`, `_contacts`).
- No `æøå` in file names (zip, Windows, macOS).
- Language for files, folders and comments is not decided (Search & View #840).

## Upper and lower case

- Lowercase in the XML source: titles, names, aliases. The app capitalizes.
- Constants in uppercase.

## Code lists

- Check that the values in the data exist in the group; unknown values become empty.
- Compare codes as numbers (`to_i`). Text against number never matches, and the field is silently empty.
- Several groups in one query gives AND; fetch one group at a time.
- Show the label, not the code, and not both.
- Code tables are gathered in `common.rb`.
- Remove the field when the code list can't be resolved and the field makes no sense without it.

## Lookup and keys

- `lookup` changes the list passed in; never assign the result.
- A lookup column shows only when its foreign key is listed in `<fields>`; the lookup fields take its place.
- A name collision gives a new name (`label_planarea`); choose an alias.
- Shared tables are filtered on table name.
- Skip lookup when the id is missing. A missing person shows as «Ingen», not an error page.
- No unused queries, fields or lookups.
- Lookup removes the foreign key from the row; the lookup table's primary key comes back under its own name. Two lookups on the same key: list the field twice (`document_docheadid, document_docheadid as docheadid2`).
- Several hits in a lookup give several rows.

## Filter

- `<filter>` goes into the Solr query: correct count and pages.
- Never filter `@docs` in rubyview, and don't rely on `<sort>` for selection. Both see only one page and give a false picture.
- `<filter>` applies only to the main table. Whether a lookup finds something (file in `docrepo`) can't be filtered.
- An optional filter the user toggles on and off doesn't exist in the app.

## Documents and free text

- `<filename>` must point to a field in the main table; fields from lookup don't work (Search & View #841, #805).
- Check that the files exist in the content table; missing content is listed as a known limitation.
- An archive copy can be the same file as the original (compare checksum and PDF metadata). Show only one.
- Show free text with `white-space: pre-wrap`.
- Documents are shown where they belong (the case's journal), together with the text that explains them.

## Fields and labels

- The label matches the column. Check every label.
- Offer to translate fields into Norwegian.
- Two labels with the same column is a bug.
- Remove fields that are always empty or have no column.
- Remove headings without content.
- The same information only once per page.
- Fields with unclear meaning: leave out, or show raw data rather than a guessed interpretation.

## Dates and time

- Show `dd.mm.yyyy`.
- `TIMESTAMP`: `<edit>date.in_time_zone.strftime("%d.%m.%Y")</edit>`. `<sort>` then sorts the text, not the date.
- Sort on the raw value, not on the formatted date.

## Number of rows

- `table()` gives 20 rows by default: `rows: MAX_ROWS` on all lists.
- XML views with many rows: `<rows>500</rows>`, with pages.
- All lookups use `MAX_ROWS` and stop there without warning. Many hits per row: run the lookup on parts of the main list.

## Sorting

- Active first, then newest.
- Rubyview: `sort_by` on the raw value with `to_i`.
- XML view: `<sort>` runs after `<edit>` and only within one page (Search & View #837).
- `<sort>` fails silently when a field is `nil`.
- Unsorted lists are listed as a known limitation.

## Search

- `quote` turns spaces into AND.
- Tip about `*` for partial words in the help text, hidden when printing.
- Only fields from the main table can be searched; not fields from lookup. A hidden column has no search field.
- Fields changed with `<edit>` are searched on the raw value (`in`/`out`, not `inn`/`ut`).
- No meaningful search fields: `<search>false</search>`.
- Search box above a table where something can't be searched: say in plain words what doesn't work (`Det går ikke an å søke på dato.`), not technical reasons. Shared partial.

## Layout

- Name and national ID number at the top of all tabs about the user.
- Long pages: one line at the top with links only to tables far down, not to the section right below. No counts. Hidden when printing.
- CSS classes prefixed with the system name (`.gerica-nav`, `.sakila-store`).
- The links: black text with blue underline, in a shared style (`.<system>-nav a {text-decoration: underline; text-decoration-color: var(--bs-primary)}`). The app has `a {color: unset !important}`, also for visited links.
- Help text box: `alert alert-light k-table-small d-inline-block`, `padding: 8px`, no margin above and below. Same left edge as the table, no wider than the text.
- Free text about a record (information, reasoning, decision) in a card like the person card: `card-header` with title, `dl` rows, `max-width: 1100px`.
- Heading for part of a page in rubyview: `h3 text-secondary`.
- No line between the name card and the content; the same spacing on all tabs.
- Don't hide data in collapsible sections or sub-tabs.
- No italic text.
- No all black text. Follow other pages.
- Tables `w-auto`.
- Little space between cards; no empty rows.
- Critical information at the top (cave before medications).
- Left margin of a page in `vw`; sizes in px and cm.
- The app's font also in embedded views.
- The app's colors (`app/assets/stylesheets/`, `CHART_COLORS` in `catalogs_controller.rb`), not Bootstrap's defaults.
- Charts (Chartkick) only when they answer a question the archive gets. Build them on `table()` with `MAX_ROWS`, never on `@docs` (one page). Options as in `app/views/catalogs/statistics.html.erb`.

## Printing and download

- `<export>print</export>` on tabs that should be printable.
- Navigation and help text `k-no-print`.
- Download gives only the files, not the text rows. Listed as a known limitation.

## Code

- As simple as possible; short names; no wordy comments.
- No blank lines in Ruby blocks.
- Shared functions in `common.rb`.
- User id from `params`.
- No version number in XML; the version is the git tag.

## Tests

- Run the tests after every change.
- The test environment runs without the app; the app's partials (`catalogs/header`) need a stub.
- Delete tests and fixtures together with the feature.
- Rubyview that uses `render "table"` can't be tested in the test setup yet.

## Commits

- One commit per change; small similar changes can be combined.
- Short Norwegian message with the area as prefix: `medisinkort: …`, `refaktor: …` for invisible changes.
- Show the message and wait for approval.

## Release notes

- Keep the release notes for the next version in a file outside the repo; update it with every commit.
- Plain markdown in Norwegian, only level 2 headings, no version heading. One file per version.
- One short introductory line.
- Order: `Data: Byttet kodeverk`, `Data: Byttet felt`, `Data: Nye felt`, `Data: Tomme felt som nå har data`, `Nytt`, `Rettet feil`, `Kosmetisk`, `Fjernet`, `Under panseret`, `Kjente begrensninger`. Empty sections are left out.
- `Data: Byttet felt`: `- fane: felt` with sub-item `  - tabell.kolonne → tabell.kolonne`. No bold, diff colors or table (printing).
- `Data: Nye felt` and `Data: Tomme felt`: `- fane: felt – tabell.kolonne, kodegruppe`.
- Fields that were empty before belong under Tomme felt, even if the code list or column has changed.
- Other sections: short items, lowercase, area as prefix.
- `Under panseret`: main points from code changes, one line saying it isn't visible.
- `Kjente begrensninger`: row limits, sorting, search, download and unresolved fields, as facts.
- No questions, checkboxes or internal case numbers.
- Only changes since the previous release, nothing twice. Check all commits against the notes.

## Version number

- `x.y.z`.
- x: changes what the data shows (other columns, other code lists).
- y: new or removed functionality.
- z: pure bug fixes.
- Pre-release: tag `x.y.z-preview-n`.

## Release in Forgejo

- A new release on `main` tags the last pushed commit.
- Title and text are stored only in Forgejo; the app reads the tag.
- If the template needs a new app version: annotated tag with `app: x.y.z` in the message.
- After the final version: delete the preview release and the tag (`git push origin --delete <tag>`, `git tag -d <tag>`). The app sorts preview the same as the final version.
- No «Hent oppdateringer» while someone is using the app.
- Before tagging: check new pages in the app with a test user, one item at a time: values against the source system, click to child table, printing, case without data.

## Working with the archivist

- Questions with original table and column names, short, with our assessment.
- Open questions in the to-do list, not in the release notes.
- Decide what we can ourselves; ask only about what needs domain knowledge or real data.
- Meeting: old and new version side by side, a script page by page, start with the changed data basis.

## Issues in Search & View

- Short Norwegian title with prefix (`Mal:`, `Solr:`, `Table:`).
- Check for duplicates first.
- Issues live in `KDRS-SA/sv` on GitHub; use `gh`.
- XML tags in body text and comments in backticks (`` `<filename>` ``), otherwise they disappear. Never backticks or quotes in the title.
- Only what needs deciding, as a checklist.
