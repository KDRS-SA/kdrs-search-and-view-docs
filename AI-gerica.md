# AI instructions: Gerica

Applies on top of `AI.md`.

## Terms

- `usertbl` is employees; `bruker` and `clientid` are the service recipient.
- Rows in `TJENESTE` are called «Sak» in the program; the services are in `PLANACTI`.
- `…employeeid` does not point to `usertbl`.

## Code lists

- Find the group number in `codehead` with `gr = -1`, and in `levarea`.

## Lookup and keys

- Shared tables are filtered on table name (`comm` with `tablename`, `textclm` with `tablename:"JOURNAL"`).
- Long texts in `textclm` (3999 characters per row) become several rows; join them yourself in rubyview by `recordnumber`.

## Documents and free text

- Free text in `textclm`: `tablename`, `id1int`, `columnname`, `recordnumber`.
- Few rows in `DOCREPO` against many in `DOCHEAD` means files missing from the extract.

## Dates and time

- Clarion date: days since 28.12.1800. Time: hundredths of a second.
- Empty date (0) is an empty cell.
- Search on Clarion dates doesn't work (Search & View #839).
