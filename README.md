# prteek-plugins

Claude Code plugin marketplace. Currently ships one plugin:

- [`dev`](dev/README.md) — developer utilities: `blog-review`, `duckdb`, `plot`, `project-docs`, and `teaching-questions` skills, `show-commands` and `copy-to-clipboard` commands, workflow guard hooks (teaching questions, quarto venv, version bump), and a MotherDuck MCP server.

## Install

Inside Claude Code:

```
/plugin marketplace add prteek/prteek-plugins
/plugin install dev@prteek-plugins
```

Or from the shell (`--scope user|project|local`; `user` is the default and applies to every project):

```bash
claude plugin marketplace add prteek/prteek-plugins
claude plugin install dev@prteek-plugins --scope project
```

From a local clone, add the folder as the marketplace instead: `claude plugin marketplace add ./prteek-plugins`.

## Setup

```bash
export MOTHERDUCK_TOKEN="your_motherduck_token_here"
```

## Usage

```
/dev:duckdb SELECT * FROM read_csv('data.csv') LIMIT 10
/dev:plot
/dev:blog-review blog/index.qmd
/dev:show-commands
/dev:copy-to-clipboard tsv
```

See [`dev/README.md`](dev/README.md) for skills, hooks, MCP details, and changelog.
