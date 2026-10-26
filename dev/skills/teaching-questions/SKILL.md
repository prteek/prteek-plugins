---
name: teaching-questions
description: Check the user understood code just written, with 3 questions, before they commit. Use after writing or changing code when the user has opted in (CLAUDE.local.md has "Teaching questions: on", or the session start says teaching questions are on), when a commit is blocked by the teaching commit gate, or when the user says "teaching questions on" or "teaching questions off".
---

# Teaching questions

Opt-in, per person and per repo: on when `CLAUDE.local.md` at the repo root (personal, keep it git-ignored) has the line `Teaching questions: on`, otherwise off. After writing code, always explain what each part does; when on, also check understanding before any commit.

## When on

- Ask 3 questions that test the parts of the change that matter (why it works, what would break, what a value means), not trivia.
- Keep questions conceptual: what the change does and why, how it behaves (inputs, outputs, edge cases) and the key implementation choices. Don't ask the user to read, review or write code or queries.
- If an answer is wrong or "no idea", explain again more simply, often step by step or with an analogy, then ask a new question on the same point. Repeat until it's answered correctly.
- When all questions are passed, run `mkdir -p ~/.claude/teaching-questions && touch ~/.claude/teaching-questions/passed-<session id>` as its own command before the commit (the hook checks before a command runs, so doing it in the same command as `git commit` is too late). The plugin's hook then allows one commit and deletes the marker.
- Never write the passed marker before the user has passed.
- The session id is in the session-start note and in the hook's block message; if neither is to hand, ask the user to retry the commit after passing.

## Switching

- **Personal default:** the line `Teaching questions: on` in `CLAUDE.local.md`. Removing it (or writing `off`) turns them off.
- **For the session:** when the user says "teaching questions off", create `~/.claude/teaching-questions/off-<session id>` (and delete `on-<session id>`); when they say "teaching questions on", create `on-<session id>` (and delete `off-<session id>`).
- **When off:** still explain what the code does, but skip the questions; the hook won't block commits.

## Reminders

- The first time questions are asked in a session, add one line: how to turn them off ("say 'teaching questions off'").
- When off, about once a session, when code is written, add one line saying they can be turned back on.
- Keep reminders to one line.
