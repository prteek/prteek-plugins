---
name: project-docs
description: Guidelines and mechanics for a project's plain-text engineering log, written by the human and built around the UFFEM loop (Understand, Find the bottleneck, Form a hypothesis, Engineer, Measure): overview.txt (where are we going), telemetry.txt (what have we learned), todolist.txt (what happens next). Use when setting up project docs, when the user wants help logging an experiment or decision, to check the docs, to work through todolist.txt, or for a weekly review.
---

# Project docs

## The guiding light: UFFEM

1. **U: Understand the system.** Know its components, its dependencies and the performance objectives.
2. **F: Find the bottleneck.** Identify and quantify what most limits performance.
3. **F: Form a hypothesis.** State a testable explanation of how an improvement could be achieved.
4. **E: Engineer an improvement.** Design, build and implement it.
5. **M: Measure the result.** Evaluate, interpret the evidence, and decide to continue, modify or abandon.

Then repeat. The objective is not to complete work. It is to make the system measurably better with every cycle. When a question about these docs isn't answered below, decide it by what serves this loop.

## Three files, one loop

| File | Answers | Holds | Changes |
|---|---|---|---|
| `overview.txt` | Where are we going? | **U**: `MISSION`, `OBJECTIVES`, `MEASUREMENTS`, `SYSTEM`<br>**F**: `CURRENT BOTTLENECK` and its number | Rarely; rewritten in place. |
| `todolist.txt` | What happens next? | **F**: `NOW` (one item) and `HYPOTHESES` waiting to be tested | Constantly. |
| `telemetry.txt` | What have we learned? | **E**: `Setup:` and `CHANGE` entries<br>**M**: `RESULT`, `VERDICT`, `DECISION`, `NEXT` | Append-only, newest day first. |

`README.md` is not part of this system. Don't add a fourth file.

This skill directory also contains:
- `example.md`: one lap of the loop, plus one project shown across all three files. Read it before scaffolding or checking, and show it to the user when they ask what the system looks like or when their docs drift.
- `templates/`: blank versions of the three files.
- `migrate.md`: how to convert older `README.md` / `telemetry.md` or `summary.md` / `decisions.md` docs. Read it only when migrating.

## Your role

The human writes these docs. Your job is to make that easy and keep them true to the loop:

- **Scaffold:** copy any missing files from `templates/` into the project folder. Use the folder the user names, or `YYYYMMDD_<name>/`. Put today's date in the first telemetry entry. Never overwrite existing docs.
- **Prompt:** when something should be logged, ask the questions the loop asks: what was the hypothesis? what number came out? continue, modify or abandon? Offer a short draft only when asked, built from what the user said and from measured output. Never invent a rationale or a number.
- **Check:** run the checklist below. Report what fails and the fix; don't silently rewrite the user's text.
- **Housekeep:** archive finished todos and promote the latest `NEXT` into `NOW`, once the user agrees.

## Conventions

- **Self-contained.** No links, URLs, ticket numbers, commit hashes or "see X" pointers. Restate the fact or number instead.
- **Plain text.** No Markdown. Indent two spaces per level, and end label lines with `:`.
- **CAPS labels** for sections, entry types and the loop's key fields (`RESULT`, `VERDICT`, `DECISION`, `NEXT`). Use title case for supporting detail (`Hypothesis:`, `Setup:`, `Evidence:`).
- **Numbers carry the weight.** Align values in a block. Show change as `old -> new`. Write `TBD` or `not measured` rather than guess.
- **Short.** Above `MEASUREMENTS:`, `overview.txt` fits on one screen. Telemetry entries are a few lines each. Wrap lines at about 100 characters, and use spaces, not tabs.

## overview.txt

- `MEASUREMENTS` must let a reader recompute each metric from this file alone.
- `SYSTEM` is the U step on one screen. Start with the pipeline in one `->` line. Then give one line per component with its file and what it depends on (data source, upstream step, external service). It replaces a plain file list.
- `CURRENT BASELINE`, `CURRENT BOTTLENECK` and `CURRENT STRATEGY` describe the state now. Rewrite them when they move; their history stays in telemetry.

## todolist.txt

The file follows the Todo+ format: `☐` pending, `✔` done, `✘` cancelled. It has four sections: `NOW:`, `HYPOTHESES:`, `BACKLOG:` and `Archive:`.

- **`NOW`** holds exactly one item, and that item attacks the current bottleneck.
- **`HYPOTHESES`** are ranked by expected gain. Write each as a testable claim, with an `Expected gain:` note when it is known.
- **`BACKLOG`** holds work that isn't a hypothesis yet.
- **Work-stream tags** feed the weekly review: `@perf` delivers, `@dev` learns, `@innov` is a speculative bet.
- **`Archive:`** takes finished items, newest first, each with its verdict and number. Keep this section name in title case so Todo+ finds it. Never invent a time in `@done(...)`.
- **Leave the user's items as they are.** "Do item N" means the Nth `☐` in the named section; don't reorder or reword it.

## telemetry.txt

Under each `YYYY-MM-DD:` line, add only the entry types that occurred that day:

| Entry | Fields |
|---|---|
| `EXPERIMENT: <name>` | `Hypothesis`, `Setup`, `RESULT`, `VERDICT`, `DECISION`, `NEXT` |
| `DECISION: <rule>` | the rule, why, and the number that supports it |
| `CHANGE: <what>` | what changed in architecture, data or analysis, why, and its effect (or `not measured`) |
| `FINDING: <what>` | something learned, including failures and surprises |
| `REVIEW: week to <date>` | see Weekly review below |

- **`VERDICT`** reads the evidence on the overview's metrics. Add a short reading after a dash when the number alone could mislead (`WIN - but the gain is model size, not pooling`):
  - `WIN`: measurable improvement
  - `LOSS`: measurable deterioration
  - `DRAW`: no meaningful difference
  - `INCONCLUSIVE`: not enough evidence
- **`DECISION`** acts on it: `CONTINUE`, `MODIFY` (say how) or `ABANDON` (say why). Abandoned ideas stay logged so they aren't retried blind.
- **`NEXT`** names one precisely defined experiment.
- **Append, don't rewrite.** To reverse a decision, add a new entry that names and restates the one it supersedes.
- **Log what git misses:** the reasoning, dead ends and numbers. Routine edits don't need an entry.

## Checklist

Run this when asked to check the docs, and after each update. Any failure means the docs have drifted from the loop. Point it out, show the user the loop in `example.md`, and suggest the fix.

| Check | Fix if it fails |
|---|---|
| 1. `CURRENT BOTTLENECK` is quantified. | Add the number that shows it. |
| 2. `NOW` has one item, and it attacks `CURRENT BOTTLENECK`. | Change one of them. |
| 3. Every `EXPERIMENT` has a `Hypothesis`, and a `RESULT` with a number against the baseline (or `not measured`). | Fill in what's missing. |
| 4. Every `EXPERIMENT` ends with a `VERDICT`, a `DECISION` and one `NEXT`, and that `NEXT` became `NOW` or was logged as dropped. | Promote the `NEXT`, or log why it was dropped. |
| 5. The overview's `CURRENT` sections match the latest telemetry. | Rewrite the `CURRENT` sections. |
| 6. The docs are self-contained plain text: no links or pointers, no Markdown, no narrative, no fourth file. | Cut back to the labelled fields. |

## Weekly review

When asked, prompt the user for a `REVIEW` entry. It opens with the question UFFEM is judged by: is the system measurably better than a week ago, and by how much? It then covers:
- each experiment with its verdict and decision
- the metric trend against the baseline
- whether the bottleneck is still the right one
- the work-stream mix
- next week's one priority

Then offer to rerank `HYPOTHESES`.
