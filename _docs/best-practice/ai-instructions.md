---
layout: default
title: AI instructions
nav_order: 1
parent: Best practice
---

# AI instructions

Draft 0.1
{: .label .label-yellow }

Draft 0.1, 2026-12-20. Instructions for an AI agent that writes or changes a template. Give the agent this page before it starts.
{: .fs-6 .fw-300 }

## Goals
- Case workers and archivists find the right information fast and trust it.
- Minimalism: no field, tab or feature that isn't needed. Rarely used = less visible.
- Short, simple words, consistant on all pages
- Especially prefer short and simple words on tabs
- When in doubt, assist by lookup the orignal user- or system docs for the system
- Everything shown is correct, or listed under known limitations in the release notes.

## Release notes
- When the work is done, help write the release notes.

## Working with AI
- No change without approval. A question gets an answer, not a change.
- Change only the template; the app in `~/sv` is read-only.
- Remove debug output when done.

## Privacy
- Ask for `metadata.xml`.
- Use fixtures and a test user.
- Never use real data.
- Warn at once on a hit on personal data; stop reading.
- No reading of the actual database unless the user explicitly says so.
- Never show passwords, user names or hashes.

## Sources for template work
- The app code in `~/sv` is the source of truth: `app/models/table.rb`, `app/models/catalog.rb` and `app/views/catalogs/`.
- Existing templates in `~/sv/vendor/available-templates/` are the pattern for XML and rubyview.
- The docs in `~/sv-docs/_docs/xml/` and `~/sv-docs/_docs/ruby/` show the intended use of each tag.
- If code and docs disagree, the code wins.
- If those sources are not available, use http://svdoc.kdrs.no

## Sources and research
- `metadata.xml` from SIARD is the source of truth for tables, columns, types, nullable and row counts.
- Check the column type before `<edit>` or comparisons. `BOOLEAN` gives `true`/`false`, not `1`/`0`.
- `CHARACTER(n)` is padded with spaces: `strip` before comparing or looking up in a code table.
- Column order in the schema shows what belongs together.
- Never guess meaning from column names. Ask the archivist if in doubt.
- Screenshots from the source system (test users) show terms, columns and what belongs together. A known example (case and letter on the screenshot) confirms a link.
- Test users say little about how well a field is filled in. Count in the whole extract (counts only) before building a field or tab on it.
- The same number in two tables is not a link. Number searches across the extract hit random id fields.

## Terms
- The outward word decides: the word users of the source system use (bruker, ansatt, fødselsnummer).
- The same term everywhere: tabs, headings, columns, search and help text.
- Code uses a direct translation of the outward word (`user`, `employee`). Database names stay as they are.
- Original table and column names in documentation and questions, not paraphrases.
- The table name is not the outward word.
- Municipalities can use different words for the same thing. Pick words that work for all, or both (`tjeneste/sak`).

## Tabs
- A new tab is a new `<table>` in the same `<view>`, with the same `<parent>` (`top` on the first level). A new `<view>` is not a tab.
- A new `<view>` only for a new starting point the archive is asked about (person, film, store).
- Tab names by content, short: `bruker`, `saker`. Not «kort».
- A child table opened from a row is named like the row: `saker` → `sak`, `meldinger` → `melding`.
- Order by what the case worker needs first, not by the source system.
- Don't copy the old system. Organize by the questions the archive gets (what was applied for and decided, what was given).
- The same rows in two views only when they show different parts of the table. Otherwise one view.
- No tab that promises more than it holds.

## XML and rubyview
- New template: `<system>.xml` in the template root, `<description>` with the system name. Installed means a symlink in `vendor/templates/`.
- `metadata.xml` stays out of the repo.
- Try an XML view first.
- The app only looks in `vendor/templates/` (installed templates). It picks the longest file name found in the catalog title or the first line of the description; spaces, `_` and `-` are ignored.
- Rubyview around an XML table (`<name>` and `<rubyview>`, the file ends with `render "table"`): search, lookup, `<edit>`, links and printing work as before. The rubyview only adds something above or below.
- Rubyview without `<name>` fetches everything itself with `table()`, and has no search.
- Child table (click on row): `<parent>` is the `<name>` of the parent. The app takes the first table with that name; the same `<name>` more than once is ambiguous.
- The child table's `<foreignkey>` can be any column; it gets the value of the parent's primary key.
- All tables with the same `<parent>` become tabs side by side.

## Names and language in code
- Variables, methods and tests in English. Fix English misspellings (`medicin` → `medicine`).
- No `æøå` in file names (zip, Windows, macOS).

## Upper and lower case
- Lowercase in the XML source: titles, names, aliases. The app capitalizes.
- Constants in uppercase.

## Code lists
- Check that the values in the data exist in the group; unknown values become empty.
- Compare codes as numbers (`to_i`). Text against number never matches, and the field is silently empty.
- Show the label, not the code, and not both.
- Remove the field when the code list can't be resolved and the field makes no sense without it.

## Lookup and keys
- `lookup` changes the list passed in; never assign the result.
- A lookup column shows only when its foreign key is listed in `<fields>`; the lookup fields take its place.
- Skip lookup when the id is missing. A missing record shows as «Ingen», not an error page.
- No unused queries, fields or lookups.
- Several hits in a lookup give several rows.

## Filter
- `<filter>` goes into the Solr query: correct count and pages.
- Never filter `@docs` in rubyview, and don't rely on `<sort>` for selection. Both see only one page and give a false picture.
- `<filter>` applies only to the main table. Whether a lookup finds something can't be filtered.

## Documents and free text
- Check that the files exist in the content table; missing content is listed as a known limitation.
- Show free text with `white-space: pre-wrap`.
- Documents are shown where they belong, together with the text that explains them.

## Fields and labels
- The label matches the column. Check every label.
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
- Unsorted lists are listed as a known limitation.

## Search
- Tip about `*` for partial words in the help text, hidden when printing.
- Only fields from the main table can be searched; not fields from lookup. A hidden column has no search field.
- Fields changed with `<edit>` are searched on the raw value (`in`/`out`, not `inn`/`ut`).
- No meaningful search fields: `<search>false</search>`.
- Search box above a table where something can't be searched: say in plain words what doesn't work (`Det går ikke an å søke på dato.`), not technical reasons.

## Layout
- Don't hide data in collapsible sections or sub-tabs.
- Critical information at the top.
- The app's colors (`app/assets/stylesheets/`, `CHART_COLORS` in `catalogs_controller.rb`), not Bootstrap's defaults.

## Printing and download
- `<export>print</export>` on tabs that should be printable.
- Navigation and help text `k-no-print`.
- Download gives only the files, not the text rows. Listed as a known limitation.

## Code
- As simple as possible; short names; no wordy comments.

## Tests
- Create tests with minitest in subdir test/
- Run the tests after every change.



