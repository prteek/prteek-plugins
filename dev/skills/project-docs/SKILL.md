---
name: project-docs
description: Run a project's engineering log system: README.md (why, objectives, measurements, baseline, bottleneck), telemetry.md (dated development log of decisions, experiments and significant changes), todolist.txt (work and experiment backlog). Use when starting a new analysis or piece of work, when asked to "set up project docs", to work through items in todolist.txt, after finishing work or an experiment to log what changed and why, or for a weekly review of progress.
---

# Project docs

A small operating system for a project, not a pile of documents. Each file has one job, and the loop between them is the point:

> Understand the system → find the bottleneck → form a hypothesis → engineer an improvement → measure the result → log it → repeat.

| File | Job | Changes |
|---|---|---|
| `README.md` | **Race objective.** Why this exists, what "faster" means, how we measure it, where everything is. | Rarely; rewritten in place. |
| `telemetry.md` | **Logbook.** What we tried, decided and changed each day, why, and what the numbers showed. | Append-only, daily. |
| `todolist.txt` | **Development plan.** Work queue and experiment backlog, ranked by expected gain. | Constantly. |

Git records *what* changed in the code. `telemetry.md` records what git misses: architecture choices, analysis findings, data quirks, dead ends, and the reasoning behind each.

## README.md

Front matter `title:` and `updated:` (`YYYY-MM-DD`); bump `updated` on every edit. Sections, in order:

- **Why** — the problem and who it matters to, in one paragraph.
- **Objectives** — 1–3 outcomes, each with a target and what "done" means.
- **Measurements** — the metrics that track progress toward each objective: name, definition, how to compute it (script or query), and the evaluation protocol (holdout, segments, period). Fix these before chasing improvements, so results stay comparable.
- **Baseline** — the current reference result per metric, with date and the telemetry entry that set it. Update when a decision promotes a new baseline.
- **Current bottleneck** — the one thing most limiting performance now, and the evidence. Rewrite when it moves.
- **Out of scope** — what we deliberately won't chase.
- **Files** — one line per file or folder saying what it is.

Progress itself is not tracked here; it lives in `telemetry.md`.

## telemetry.md

Front matter `title:` and `updated:`. One `## YYYY-MM-DD` header per day worked, newest first. Under it, only the entry types that occurred:

```markdown
## 2026-12-01

### Experiment: cross-attention vs concatenation
- **Hypothesis:** cross-attention captures property×location interactions that concatenation misses.
- **Setup:** v0.1 vs LightGBM baseline; geographic + temporal holdout (`eval/run.py --split geo`).
- **Result:** RMSE 41.2k vs 43.0k baseline (−4%); no gain on rural segment.
- **Interpretation:** gain tracks parameter count; matched-capacity MLP gets −3.5%. Mostly capacity, not attention.
- **Decision:** Modify — test matched-capacity ablation before keeping attention.
- **Next:** one experiment, stated precisely.

### Decision: drop pre-2015 sales
- Rule, why, and the number that supports it. Supersedes 2026-11-20 "keep all years" if applicable.

### Change: switched geocoder to UPRN join
- What changed in architecture / data / analysis, why, and its measured effect (or "not measured").
```

- **Entry types:** `Experiment` (hypothesis → setup → result → interpretation → decision → next), `Decision` (a chosen rule and its evidence), `Change` (significant architecture, data or analysis change), `Finding` (something learned about the data or system, including failures and surprises), `Review` (weekly roll-up, see below).
- **Decisions are Continue / Modify / Abandon** for experiments. Abandoned ideas stay logged with why, so they aren't re-tried blind.
- **Append, don't rewrite.** Past days are history. To reverse a decision, log a new entry that names the one it supersedes (`Supersedes 2026-11-20 "<name>"`). Fix only factual typos in old entries.
- **Measured, not imagined.** Every result carries a number on the README's metrics and protocol, or says `not measured`. Note the commit hash or run id when one exists.
- **Skip the trivial.** Log what a future reader would need to understand why the project looks the way it does; leave routine edits to git.

## todolist.txt

Todo+ format: sections end in `:`, items `☐` pending, `✔` done, `✘` cancelled. Finished items move to `Archive:` (last section, newest first) as `✔ <task> (<result>) @done(YY-MM-DD HH:MM)`. Never invent a time; use `@done(YY-MM-DD)` if unknown.

- Suggested sections: `Now:` (the current bottleneck's work, ideally one item), `Experiments:` (hypotheses not yet run), `Marginal gains:` (small improvements by area), `Backlog:`, `Archive:`.
- Tag area (`@data`, `@model`, `@eval`, `@infra`, `@comms`) and expected gain where known (`@gain(−2% RMSE)`), so the list can be ranked by value, not by how interesting it is.
- Tag work stream: `@perf` (deliver/improve the existing system), `@dev` (learn a new approach), `@innov` (speculative bet). The weekly review checks the mix so exploration doesn't crowd out delivery.

## Starting a new project

- Use the folder the user names, or a new `YYYYMMDD_<name>/` folder. If docs already exist, extend them instead of overwriting (keep a stub README's text and grow it).
- Create the three files with what is known; leave `TBD` where unknown. Ask for the objective and the primary metric if they can't be inferred — they anchor everything else.
- First telemetry entry: the baseline (even "no model yet; naive mean gives X") and the starting bottleneck.
- If the work will produce untracked outputs, add a `data/` folder plus `.gitignore` (`data/`, `*.csv`, `*.pdf`, `*.png`, `*.html`) — first check none are already tracked.

## Migrating from summary.md / decisions.md

Older projects used `summary.md` (current state) and `decisions.md` (choices). Both were rewritten in place, so the current files hold only the latest version of each decision. Git history has the rest, so rebuild the history from it before folding the files in:

1. **Recover history.** If the folder is in a git repo, list every commit that touched the files, oldest first, including renames:
   `git log --follow --reverse --format='%h %ad %s' --date=short -- <dir>/decisions.md` (same for `summary.md`).
   Then read each commit's change with `git log --follow --reverse -p --date=short -- <file>`, or `git show <hash> -- <file>` for one commit.
2. **Extract entries from each diff, dated by its commit:**
   - Added decision bullet → `Decision` entry on that date.
   - Changed bullet (a removed `-` line paired with an added `+` line on the same short name) → new `Decision` entry on that date that says `Supersedes <earlier date> "<name>"` and keeps the old rule and number.
   - Removed bullet with no replacement → `Decision` entry noting it was dropped. Add the reason if the commit message gives one; otherwise write `reason not recorded`.
   - `summary.md` bullets that changed → `Finding` or `Change` entries, which capture progress and metric movements over time.
   - Commit messages and other files changed in the same commit (scripts, data, models) → context for the *why* and the evidence. Note the commit hash on each entry.
3. **Prefer the dates in the files.** Use a date written in a bullet or the front-matter `updated:` over the commit date. Group same-day commits under one `## YYYY-MM-DD` header.
4. **Mark what was reconstructed.** End each migrated entry with `(migrated from decisions.md @ <hash>)`. Don't invent a rationale the history doesn't contain.
5. **Check before replacing anything.** Every bullet in the current `decisions.md` must match the latest migrated entry for that name. Uncommitted changes count as today's entries (`git diff -- <file>`).
6. **Fold in and confirm.** Current-state bullets go to README `Baseline` and `Current bottleneck`. Show the user the new `telemetry.md` and a count of the entries recovered. Delete `summary.md` and `decisions.md` only after they confirm; git keeps the old versions.

If there's no git history, migrate the current contents only: each decision goes under its own date if known, otherwise under a `## <today>` header with a `### Migrated decisions` entry.

## Working

- **After each piece of work:** add today's telemetry entry, archive the todo with its result, update README `Baseline` / `Current bottleneck` if they moved, and add new files to README `Files`.
- **Before starting work:** read README `Current bottleneck` and the latest telemetry `Next:`; check the task attacks the bottleneck. If it doesn't, say so.
- **One experiment at a time.** Each `Next:` names a single, precisely defined experiment. Finish (log a decision) before starting another.
- **Weekly review** (when asked, or when the newest `Review` is over 7 days old and the user asks for a status): add a `### Review` entry — experiments run and their decisions, metric trend vs baseline, bottleneck still right?, work-stream mix, next week's one priority. Rerank `todolist.txt`.
- **Todo list as work queue:** "do item N" means the Nth pending `☐` in the named section. Don't reorder or reword the user's items. Prerequisites go above the item they block; out-of-scope findings become new items rather than silent fixes.
- **Keep it short:** one line per todo, a few bullets per entry, the result plus the one number that proves it. Link rather than repeat.
- **Human edits win:** re-read a file before editing and build on the user's version.
