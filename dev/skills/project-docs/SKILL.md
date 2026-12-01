---
name: project-docs
description: Run a project's engineering log system in plain text: overview.txt (why, objectives, measurements, baseline, bottleneck), telemetry.txt (dated development log of decisions, experiments and significant changes), todolist.txt (work and experiment backlog). Use when starting a new analysis or piece of work, when asked to "set up project docs", to work through items in todolist.txt, after finishing work or an experiment to log what changed and why, or for a weekly review of progress.
---

# Project docs

A small operating system for a project, not a pile of documents. Each file has one job, and the loop between them is the point:

> Understand the system → find the bottleneck → form a hypothesis → engineer an improvement → measure the result → log it → repeat.

| File | Job | Changes |
|---|---|---|
| `overview.txt` | **Race objective.** Why this exists, what "faster" means, how we measure it, where everything is. | Rarely; rewritten in place. |
| `telemetry.txt` | **Logbook.** What we tried, decided and changed each day, why, and what the numbers showed. | Append-only, daily. |
| `todolist.txt` | **Development plan.** Work queue and experiment backlog, ranked by expected gain. | Constantly. |

Git records *what* changed in the code. `telemetry.txt` records what git misses: architecture choices, analysis findings, data quirks, dead ends, and the reasoning behind each.

`README.md` is not part of this system. It serves the repo's broader audience; don't create it, and don't move project-docs content into it.

## Self-contained, plain text

- **No references.** Don't link to or depend on other documents, URLs, tickets, notebooks, commit hashes or run ids for meaning. Write the fact, rule, number or definition inline, even if it repeats something stated elsewhere. Each file, and each entry, must make sense read on its own.
- **Plain text, not Markdown.** No `#` headers, `**bold**`, backticks or Markdown tables. Structure comes from indentation (two spaces per level) and section lines ending in `:`, the same convention as `todolist.txt`. Field labels are a word and a colon (`Result: ...`).

### Plain-text conventions

Use each convention only where it helps the reader. Keep one marker per meaning.

- **Aligned fields.** Line up values after the labels in a block, and right-align numbers so they can be compared by eye:
  ```
  Result:      RMSE 41.2k  (-4.2%)
  Baseline:    RMSE 43.0k
  ```
- **Small tables.** Use space-aligned columns with a dashed underline, at most about 5 columns, and keep them within 100 characters:
  ```
  Segment   RMSE    vs base
  -------   -----   -------
  urban     39.8k    -6.1%
  rural     47.5k    +0.2%
  ```
- **`->` for flow and change.** Write a moved number as `RMSE: 43.0k -> 41.2k (-4.2%)` and a moved bottleneck as `feature quality -> model capacity`. Write a pipeline as `raw sales -> dedupe -> geocode -> features -> model`.
- **Outcome markers** in `Review` entries: `+` helped, `-` hurt, `=` no effect, `?` unclear. For example, `+ UPRN join  - cross-attention  = date features`. In `todolist.txt`, use Todo+'s `☐ ✔ ✘` instead.
- **Callouts.** Start a line with `NOTE:` or `WARNING:` (both grep-able), or with `!!` for something a reader must not miss (`!! holdout leaked in v0.3; results before 2026-11-15 invalid`). Use caps only for these labels and for experiment verdicts.
- **Trees for `Files:`.** Show the folder tree with a short comment per entry:
  ```
  data/
    raw/          source extracts, never edited
    clean/        deduped, geocoded
  src/
    features.py   builds the 42 model features
  ```
- **Formulas and commands** go on their own line, indented 4 spaces deeper than the label. Write maths in ASCII (`sqrt`, `^`, `sum_i`), not LaTeX.
- **Separators.** Use a single `----` rule only if one is needed, e.g. between years in a long telemetry file. Otherwise blank lines and indentation are enough.
- **Layout.** Wrap at about 100 characters, and use spaces, never tabs, so alignment survives every viewer.

## overview.txt

First two lines `Title: <name>` and `Updated: YYYY-MM-DD`; bump `Updated` on every edit. Then these sections, in order, each a line ending in `:` with its content indented beneath:

- **Why:** the problem and who it matters to, in one paragraph.
- **Objectives:** 1–3 outcomes, each with a target and what "done" means.
- **Measurements:** the metrics that track progress toward each objective: name, definition, the calculation written out in full (formula or steps, inputs, filters), and the evaluation protocol (holdout, segments, period). Someone must be able to recompute each metric from this section alone. Fix these before chasing improvements, so results stay comparable.
- **Baseline:** the current reference result per metric, with its date, the setup that produced it, and the number. Update when a decision promotes a new baseline.
- **Current bottleneck:** the one thing most limiting performance now, and the evidence (the numbers, stated here). Rewrite when it moves.
- **Out of scope:** what we deliberately won't chase.
- **Files:** one line per file or folder saying what it is and what it contains.

Progress itself is not tracked here; it lives in `telemetry.txt`.

```
Title: Rent prediction v2
Updated: 2026-12-01

Why:
  ...

Measurements:
  RMSE (GBP/month): sqrt(mean((predicted_rent - achieved_rent)^2)) over lets agreed in the holdout
    Holdout: lets from 2026-07 onward, plus all postcode districts in the geographic hold-out list (E1, M14, LS6)

Baseline:
  RMSE 43.0k: LightGBM on 42 tabular features, geo + temporal holdout, set 2026-11-20
```

## telemetry.txt

First two lines `Title: <name>` and `Updated: YYYY-MM-DD`. One `YYYY-MM-DD:` line per day worked, newest first. Under it, indented, only the entry types that occurred, with fields indented one more level:

```
2026-12-01:
  Experiment: cross-attention vs concatenation
    Hypothesis: cross-attention captures property x location interactions that concatenation misses
    Setup: v0.1 vs LightGBM baseline (RMSE 43.0k); geographic + temporal holdout
    Result: RMSE 41.2k vs 43.0k baseline (-4%); no gain on rural segment
    Interpretation: gain tracks parameter count; matched-capacity MLP gets -3.5%. Mostly capacity, not attention.
    Decision: Modify - test matched-capacity ablation before keeping attention
    Next: one experiment, stated precisely

  Decision: drop pre-2015 sales
    Rule, why, and the number that supports it.
    Supersedes 2026-11-20 "keep all years" (was: keep every sale since 2005, because ...).

  Change: switched geocoder to UPRN join
    What changed in architecture / data / analysis, why, and its measured effect (or "not measured").
```

- **Entry types:** `Experiment` (hypothesis → setup → result → interpretation → decision → next), `Decision` (a chosen rule and its evidence), `Change` (significant architecture, data or analysis change), `Finding` (something learned about the data or system, including failures and surprises), `Review` (weekly roll-up, see below).
- **Decisions are Continue / Modify / Abandon** for experiments. Abandoned ideas stay logged with why, so they aren't re-tried blind.
- **Append, don't rewrite.** Past days are history. To reverse a decision, log a new entry that says `Supersedes <date> "<name>"` and restates the old rule (`was: ...`), so the reader needn't scroll back. Fix only factual typos in old entries.
- **Measured, not imagined.** Every result carries a number on the overview's metrics and protocol, or says `not measured`. State the setup and the baseline number it is compared against inside the entry.
- **Skip the trivial.** Log what a future reader would need to understand why the project looks the way it does; leave routine edits to git.

## todolist.txt

Todo+ format: sections end in `:`, items `☐` pending, `✔` done, `✘` cancelled. Finished items move to `Archive:` (last section, newest first) as `✔ <task> (<result>) @done(YY-MM-DD HH:MM)`. Never invent a time; use `@done(YY-MM-DD)` if unknown.

- Suggested sections: `Now:` (the current bottleneck's work, ideally one item), `Experiments:` (hypotheses not yet run), `Marginal gains:` (small improvements by area), `Backlog:`, `Archive:`.
- Tag area (`@data`, `@model`, `@eval`, `@infra`, `@comms`) and expected gain where known (`@gain(-2% RMSE)`), so the list can be ranked by value, not by how interesting it is.
- Tag work stream: `@perf` (deliver/improve the existing system), `@dev` (learn a new approach), `@innov` (speculative bet). The weekly review checks the mix so exploration doesn't crowd out delivery.
- Each item says what to do in full; don't point to a ticket or doc for the substance.

## Starting a new project

- Use the folder the user names, or a new `YYYYMMDD_<name>/` folder. If the docs already exist, extend them instead of overwriting.
- Create the three files with what is known; leave `TBD` where unknown. Ask for the objective and the primary metric if they can't be inferred — they anchor everything else.
- First telemetry entry: the baseline (even "no model yet; naive mean gives X") and the starting bottleneck.
- If the work will produce untracked outputs, add a `data/` folder plus `.gitignore` (`data/`, `*.csv`, `*.pdf`, `*.png`, `*.html`) — first check none are already tracked.

## Migrating older layouts

### From README.md / telemetry.md (project-docs 2.x)

1. Move README's `Why`, `Objectives`, `Measurements`, `Baseline`, `Current bottleneck`, `Out of scope` and `Files` sections into `overview.txt`. Leave any other README content in README.
2. Convert `telemetry.md` to `telemetry.txt`: `## YYYY-MM-DD` → `YYYY-MM-DD:`, `### Type: name` → indented `Type: name`, `- **Field:** text` → `Field: text` indented under it; drop remaining Markdown markup.
3. While converting, resolve references: replace links, commit hashes, run ids and "see X" pointers with the content they pointed to (the number, rule or definition). If it can't be recovered, write `(detail not recorded)` rather than keep the pointer.
4. Show the user the result. Delete `telemetry.md`, and the moved sections from README, only after they confirm; if README is left with nothing else, ask whether to delete it.

### From summary.md / decisions.md

Older projects used `summary.md` (current state) and `decisions.md` (choices). Both were rewritten in place, so the current files hold only the latest version of each decision. Git history has the rest, so rebuild the history from it before folding the files in:

1. **Recover history.** If the folder is in a git repo, list every commit that touched the files, oldest first, including renames:
   `git log --follow --reverse --format='%h %ad %s' --date=short -- <dir>/decisions.md` (same for `summary.md`).
   Then read each commit's change with `git log --follow --reverse -p --date=short -- <file>`, or `git show <hash> -- <file>` for one commit.
2. **Extract entries from each diff, dated by its commit:**
   - Added decision bullet → `Decision` entry on that date.
   - Changed bullet (a removed `-` line paired with an added `+` line on the same short name) → new `Decision` entry on that date that says `Supersedes <earlier date> "<name>"` and restates the old rule and number.
   - Removed bullet with no replacement → `Decision` entry noting it was dropped. Add the reason if the commit message gives one; otherwise write `reason not recorded`.
   - `summary.md` bullets that changed → `Finding` or `Change` entries, which capture progress and metric movements over time.
   - Commit messages and other files changed in the same commit (scripts, data, models) → context for the *why* and the evidence. Write that context into the entry itself.
3. **Prefer the dates in the files.** Use a date written in a bullet or the front-matter `updated:` over the commit date. Group same-day commits under one `YYYY-MM-DD:` line.
4. **Mark what was reconstructed.** End each migrated entry with `(migrated from decisions.md)` or `(migrated from summary.md)`. Don't invent a rationale the history doesn't contain.
5. **Check before replacing anything.** Every bullet in the current `decisions.md` must match the latest migrated entry for that name. Uncommitted changes count as today's entries (`git diff -- <file>`).
6. **Fold in and confirm.** Current-state bullets go to `overview.txt` `Baseline:` and `Current bottleneck:`. Show the user the new `telemetry.txt` and a count of the entries recovered. Delete `summary.md` and `decisions.md` only after they confirm; git keeps the old versions.

If there's no git history, migrate the current contents only: each decision goes under its own date if known, otherwise under a `<today>:` line with a `Migrated decisions` entry.

## Working

- **After each piece of work:** add today's telemetry entry, archive the todo with its result, update overview `Baseline:` / `Current bottleneck:` if they moved, and add new files to overview `Files:`.
- **Before starting work:** read overview `Current bottleneck:` and the latest telemetry `Next:`; check the task attacks the bottleneck. If it doesn't, say so.
- **One experiment at a time.** Each `Next:` names a single, precisely defined experiment. Finish (log a decision) before starting another.
- **Weekly review** (when asked, or when the newest `Review` is over 7 days old and the user asks for a status): add a `Review` entry — experiments run and their decisions, metric trend vs baseline (with the numbers), bottleneck still right?, work-stream mix, next week's one priority. Rerank `todolist.txt`.
- **Todo list as work queue:** "do item N" means the Nth pending `☐` in the named section. Don't reorder or reword the user's items. Prerequisites go above the item they block; out-of-scope findings become new items rather than silent fixes.
- **Keep it short, but complete:** one line per todo, a few lines per entry, the result plus the one number that proves it. Restate rather than refer: a short repeated fact beats a pointer the reader has to follow.
- **Human edits win:** re-read a file before editing and build on the user's version.
