# Migrating older project docs

Show the user the result before deleting anything. Delete old files only after they confirm.

## From README.md + telemetry.md (project-docs 2.x)

1. Move README's project sections (Why, Objectives, Measurements, Baseline, Current bottleneck, Out of scope, Files; Files becomes SYSTEM) into `overview.txt`, under the labels in `templates/overview.txt`. Leave any other README content where it is.
2. Convert `telemetry.md` to `telemetry.txt`:
   - `## YYYY-MM-DD` → `YYYY-MM-DD:`
   - `### Type: name` → indented `TYPE: name`
   - `- **Field:** text` → `Field: text`, indented under its entry
   - Drop any remaining Markdown.
3. Replace links, commit hashes and run ids with the content they pointed to. If that content can't be recovered, write `(detail not recorded)`.

## From summary.md + decisions.md

Both files were rewritten in place, so git holds their history. Rebuild it:

1. Read the history of each file, oldest first: `git log --follow --reverse -p --date=short -- <file>`.
2. Turn each diff into entries dated by its commit:
   - an added bullet → a `DECISION`
   - a changed bullet → a `DECISION` that supersedes the earlier one and restates it
   - a removed bullet → a `DECISION` noting it was dropped; give the commit message's reason, or write `reason not recorded`
   - `summary.md` changes → `FINDING` or `CHANGE` entries
3. When a bullet carries its own date, use that instead of the commit date. Group same-day commits under one date line.
4. End each rebuilt entry with `(migrated)`. Don't invent a reason the history doesn't contain.
5. Check that the latest migrated entries match the current `decisions.md`. Treat uncommitted changes (`git diff -- <file>`) as today's entries.
6. Move the current-state bullets into the overview's `CURRENT BASELINE` and `CURRENT BOTTLENECK`.
