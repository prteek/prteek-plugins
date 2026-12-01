# dev Plugin

Developer utilities for Claude Code.

## Version

Current: `3.1.0`

## Features

### Skills

| Skill | Purpose |
|-------|---------|
| `project-docs` | Guidelines for a human-written, plain-text engineering log built on the UFFEM loop (Understand, Find the bottleneck, Form a hypothesis, Engineer, Measure): `overview.txt` (mission, objectives, system, baseline, bottleneck), `telemetry.txt` (dated log of experiments, decisions, changes), `todolist.txt` (`NOW` plus ranked hypotheses) |
| `duckdb` | Query CSV, Parquet, or DuckDB files locally or from URLs using SQL via the DuckDB CLI |
| `plot` | Create terminal-based plots from data using YouPlot |
| `blog-review` | Review a blog post draft for structure, tone, clarity and depth against the house style, with line-referenced suggestions |
| `teaching-questions` | Ask 3 conceptual questions about code just written before a commit (works with the teaching-questions hooks) |

### Commands

| Command | Purpose |
|---------|---------|
| `/dev:show-commands` | Display the commands used for the previous output, ready to copy and re-run |
| `/dev:copy-to-clipboard` | Copy previous results to the clipboard (tsv, csv, json, markdown) |

### Hooks

Declared in `hooks/hooks.json`. Hooks run in every project where the plugin is enabled, so install at `project` or `local` scope if you only want them in some repos.

The teaching-questions hooks block a Claude-run `git commit` until the user passes 3 conceptual questions. Opt-in per repo by adding this line to `CLAUDE.local.md` at the repo root (git-ignored by Claude Code convention):

```
Teaching questions: on
```

- **SessionStart:** tells Claude teaching questions are on and gives it the session id.
- **PreToolUse (Bash):** blocks a `git commit` run by Claude until the user passes. One pass allows one commit. Commits typed in a terminal are not checked.
- Say "teaching questions off" or "on" to switch for the current session. Markers live in `~/.claude/teaching-questions/`, so nothing is written into the repo.

The quarto-venv hook is always on: it blocks any `quarto ...` command run by Claude unless a Python virtual environment is active (`VIRTUAL_ENV` set). That env is assumed to have all necessary dependencies installed — generally the `.venv` in the working directory, so run `source .venv/bin/activate` before rendering.

The version-bump hook is always on: it blocks a `git push` run by Claude when the pushed range adds `dev/skills/`, `dev/commands/`, `dev/hooks/`, `dev/.claude-plugin/`, or `dev/.mcp.json` changes on top of the deployed version (`origin/main` on GitHub) without a version bump — commit the bump first, then re-push. Once the version is bumped ahead of main, further changes ride along with no re-increment. Docs-only and other non-functional changes pass through. It only matches this repo's `dev/` paths, so it never blocks pushes elsewhere.

### MCP Servers

#### MotherDuck (HTTP)

Cloud-hosted DuckDB for analytics and data querying, declared in `.mcp.json`.

**Endpoint**: `https://api.motherduck.com/mcp`

**Authentication**: `MOTHERDUCK_TOKEN` environment variable

## Installation

```
/plugin marketplace add prteek/prteek-plugins
/plugin install dev@prteek-plugins
```

Or from the shell, choosing a scope (`user` is the default; `project` writes `.claude/settings.json`, `local` writes `.claude/settings.local.json`):

```bash
claude plugin marketplace add prteek/prteek-plugins
claude plugin install dev@prteek-plugins --scope user
```

For local development, run Claude Code with the plugin loaded directly:

```bash
claude --plugin-dir ./dev
```

## Setup

```bash
export MOTHERDUCK_TOKEN="your_motherduck_token_here"
```

## Usage

Skills are picked up automatically, or invoke them directly:

```
/dev:duckdb SELECT * FROM read_csv('data.csv') LIMIT 10
/dev:plot
/dev:blog-review blog/index.qmd
```

After querying with `duckdb`, pipe to `plot` for terminal visualisation. After finishing analysis work, use `project-docs` to log the result, verdict and decision in `telemetry.txt` and promote the next hypothesis into `NOW`.

## Architecture

```
dev/
├── .claude-plugin/
│   └── plugin.json          # Plugin manifest (version 3.1.0)
├── .mcp.json                # MotherDuck MCP server
├── commands/
│   ├── show-commands.md        # Repeat previous commands for copying
│   └── copy-to-clipboard.md    # Copy results to clipboard (tsv/csv/json/markdown)
├── hooks/
│   ├── hooks.json                 # Hook registrations
│   ├── teaching_sessionstart.py   # SessionStart: announce teaching questions
│   ├── teaching_pretooluse.py     # PreToolUse: gate git commit
│   ├── quarto_venv_pretooluse.py  # PreToolUse: require active venv for quarto
│   └── version_bump_pretooluse.py # PreToolUse: require version bump for functional changes
├── skills/
│   ├── blog-review/
│   ├── duckdb/
│   ├── plot/
│   ├── project-docs/
│   └── teaching-questions/
├── tests/
│   ├── test_quarto_venv_hook.py   # Checks for the quarto venv gate
│   └── test_version_bump_hook.py  # Checks for the version-bump gate
└── README.md                # This file
```

## Changelog

### 3.1.0
- `project-docs` is rebuilt around the UFFEM loop (Understand, Find the bottleneck, Form a hypothesis, Engineer, Measure) and a human-written log. The skill gives conventions and mechanics (scaffold, prompt, check, housekeep) instead of authoring the text.
- Dashboard-style labels: `CURRENT BASELINE`, `CURRENT BOTTLENECK`, `CURRENT STRATEGY`, `NOW`, `RESULT`; experiments end with a `VERDICT` (`WIN` / `LOSS` / `DRAW` / `INCONCLUSIVE`), a `DECISION` (`CONTINUE` / `MODIFY` / `ABANDON`) and one `NEXT`.
- `todolist.txt` sections are `NOW` (one item), `HYPOTHESES`, `BACKLOG` and `Archive`, with work-stream tags only. No `UPDATED` or `STATUS` header lines.
- `overview.txt` gains `SYSTEM` (pipeline, components and dependencies) in place of `FILES`; the weekly review opens with whether the system is measurably better. One checklist detects drift from the loop. The skill now ships `example.md` (one lap of the loop plus a worked project), blank `templates/`, and `migrate.md`.

### 3.0.0
- **Breaking:** `project-docs` is now plain text and self-contained. `overview.txt` replaces the project-docs sections of `README.md` (README is no longer part of the system), and `telemetry.md` becomes `telemetry.txt` with indented `YYYY-MM-DD:` / `Type: name` / `Field: text` structure instead of Markdown, plus plain-text conventions (aligned fields, small tables, `->` for moved numbers, review outcome markers, callouts, file trees). Entries restate facts, numbers and definitions inline instead of linking to docs, commits or run ids. Adds a migration path from the 2.x layout.

### 2.0.0
- **Breaking:** `project-docs` replaces `summary.md` and `decisions.md` with one append-only `telemetry.md` (dated `## YYYY-MM-DD` entries: experiments, decisions, changes, findings, weekly reviews). `README.md` now holds why, objectives, measurements, baseline and current bottleneck; `todolist.txt` gains experiment/marginal-gains sections and area, gain and work-stream tags. Migration rebuilds dated entries from the git history and diffs of the old files.

### 1.1.0
- Skill: `blog-review`, a reviewer for blog post drafts (structure, tone, clarity, depth) based on the published Hugging Face posts.

### 1.0.0
- **Breaking:** migrated from a Muse plugin (`muse-dev`) to a Claude Code plugin named `dev`. Manifests moved to `.claude-plugin/plugin.json` and the root `.claude-plugin/marketplace.json`; hooks registered in `hooks/hooks.json`; MCP server in `.mcp.json`.
- Teaching-questions opt-in moved from `MUSE.local.md` to `CLAUDE.local.md`; markers from `~/.muse/teaching-questions/` to `~/.claude/teaching-questions/`.
- MotherDuck token env var renamed from `MUSE_MOTHERDUCK_TOKEN` to `MOTHERDUCK_TOKEN`.
- Version-bump hook now watches `dev/` paths, including `dev/.mcp.json`.
- Skill: `teaching-questions` (from `da-dev`), the companion to the teaching-questions hooks.

### 0.4.0
- Version-bump hook (`PreToolUse` on `git push`): blocks the push when the pushed range adds functional changes on top of the deployed `origin/main` version without a version bump.

### 0.3.0
- Quarto-venv hook (`PreToolUse`): blocks agent-run `quarto` commands unless a Python virtual environment is active.

### 0.2.0
- Commands: `show-commands` and `copy-to-clipboard`.

### 0.1.0
- MotherDuck MCP server, teaching-questions hooks, and skills `project-docs`, `duckdb`, `plot`.
