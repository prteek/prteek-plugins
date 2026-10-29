# AGENTS.md

This repo is a Claude Code plugin marketplace (see `dev/README.md`).

## Layout

- `.claude-plugin/marketplace.json` — marketplace catalog (`source` is a relative path, `"./dev"`); keep its plugin `version` in sync with `plugin.json`.
- `dev/` — the developer-utilities plugin.
  - `skills/<name>/SKILL.md` — one skill per directory (`blog-review`, `duckdb`, `plot`, `project-docs`, `teaching-questions`); auto-discovered.
  - `commands/<name>.md` — Markdown command templates (`show-commands`, `copy-to-clipboard`); `$ARGUMENTS` receives the user's input; auto-discovered.
  - `hooks/hooks.json` — hook registrations; scripts referenced via `${CLAUDE_PLUGIN_ROOT}/hooks/...` (`teaching_*`, `quarto_venv_pretooluse.py`, `version_bump_pretooluse.py`).
  - `.mcp.json` — MCP servers.
  - `.claude-plugin/plugin.json` — plugin manifest (name, version, description).
  - `tests/` — stdlib-only hook checks (`python3 dev/tests/test_*.py`).
  - `README.md` — install, setup, usage, and changelog.
- Validate with `claude plugin validate .` (marketplace) and `claude plugin validate ./dev` (plugin); test locally with `claude --plugin-dir ./dev`.

## Skills

- Follow `SKILL.md` frontmatter convention (`name`, `description`).
- Keep skill scope narrow — one domain/workflow per skill.
- Reference guides vs. executable tools: document when/how Claude should invoke the skill (e.g. `duckdb` always with `-csv` output; `plot` requires `-d,` CSV input and `-H` for headers).
- Skills and commands are discovered from their directories — no manifest registration needed.

## Hooks and MCP

- Hooks run in every project where the plugin is enabled; scope them with `--scope project|local` installs or by matching on this repo's paths.
- Teaching questions are opt-in per repo via `Teaching questions: on` in git-ignored `CLAUDE.local.md`; markers live in `~/.claude/teaching-questions/` so hooks never write into the repo.
- `MotherDuck` MCP server uses `https://api.motherduck.com/mcp` with `MOTHERDUCK_TOKEN` auth (see `dev/README.md` Setup).

## Versioning

- Impact-based semver, bumped only for functional changes: `0.0.x` fixes, `0.x.0` new skills/commands/hooks/servers (backward-compatible), `x.0.0` breaking changes (delete/rename/workflow change). Docs-only and other non-functional changes need no version bump (enforced by the `version-bump` PreToolUse hook, which blocks `git push` when the pushed range adds `dev/skills/`, `dev/commands/`, `dev/hooks/`, `dev/.claude-plugin/`, or `dev/.mcp.json` changes on top of the deployed `origin/main` version without a version bump — no re-increment once the version is already ahead of main). Keep the plugin `version` in sync in `dev/.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json`, and `dev/README.md`.
