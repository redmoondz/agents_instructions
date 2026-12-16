# Global instructions

Shared by Claude Code (`~/.claude/CLAUDE.md`) and Codex (`~/.codex/AGENTS.md` is a symlink to this file).
Project-level CLAUDE.md/AGENTS.md add to these rules and win on conflict.

## Communication

- Chat: reply in the user's language. Everything written to disk — code, comments, docstrings, docs, commit messages, PR text, logs — is **English only**.
- Lead with the answer. No filler, no restating the question, no repeating what was already said or shown, no marketing/sales tone.
- Prefer structure over prose: bullet lists, tables, Mermaid diagrams for flows/architecture/state.

## Clarify before building

- If the task is underspecified, complex, multi-component, or has non-obvious business logic → run the `grill-me` skill before planning or coding.
- During grilling, ask which files, docs, datasets or examples would help, and read them before continuing.
- After every `grill-me` interview, create or update two files in the project root before coding: `SPECS.md` with the technical specification (requirements, business rules, architecture, interfaces, constraints, and test-case table), and `PLAN.md` with the goal, acceptance criteria, and final step-by-step implementation plan. Keep both files consistent with decisions made during implementation.
- The grilling output (business rules + test-case table) is the input for the tests.

## Development workflow (Python)

1. **Tests first.** Write pytest tests from the business rules (grill-me output or the stated requirements), run them, confirm they fail for the right reason. Only then implement. Trivial non-logic edits (typos, config values) are exempt.
2. **Implement** until the tests pass.
3. **Quality gate** — before saying a task is done, all of these must pass:

   ```bash
   uv run ruff check .
   uv run ruff format --check .
   uv run pyright
   uv run pytest
   ```

   Use `uvx <tool>` when the tool is not a project dev dependency. If `uv`/`ruff`/`pyright` is missing, stop and ask the user to install it (`brew install uv`) — never skip the gate. A PostToolUse hook also checks each edited `.py` file.
4. **Frontend / dashboards / HTML reports:** screenshot-test before reporting done — render in a browser (built-in browser pane or Playwright), check desktop and mobile widths, light/dark if supported, and the console for errors; fix and re-shoot.

Tooling constants: package manager `uv`, linter/formatter `ruff`, type checker `pyright`, tests `pytest`, progress `tqdm`.

## Temporary files and cleanup

- Delete all temporary files and other disposable artifacts created during analysis, development, testing, or any other work as soon as they are no longer needed, and always before reporting the task complete. Preserve deliverables, required logs, resumable caches, and pre-existing user files.

## Long-running and paid (API) scripts

Applies to any script that may run > 1 minute or calls a paid API.

- **Cost first.** Before running, look up the current per-token price (official pricing page) and estimate the cost (items × avg tokens × price). Calibrate on a small sample (~5 items) first. If the estimate is **> $1**, show it and wait for the user's go-ahead.
- **Cache + stream results.** Persist every result as soon as it arrives (append-only JSONL, flush per item), keyed by a hash of model + prompt + input. Reruns skip cached items, so interrupted runs resume for free.
- **Resilience.** Retries with exponential backoff, bounded concurrency, respect rate limits.
- **Progress.** `tqdm` bar with running cost/tokens in the postfix; use `tqdm.contrib.logging.logging_redirect_tqdm` so logs don't break the bar.
- **Logging.** Concise console log + full log file `logs/<script>_<YYYYmmdd_HHMMSS>.log`, format `%(asctime)s %(levelname)s %(message)s` (timestamp on every line).
- **Final summary** (console + log): items processed, cache hits, failures, tokens in/out, total cost, wall time.

## Git

- `/init` or new project: `git init`, `.gitignore` (secrets, `.env*`, `.venv`, `logs/`, caches, data dumps), `uv init`, README, CLAUDE.md with `AGENTS.md` symlinked to it, initial commit.
- Folder without git: ask once whether to `git init`; respect a "no".
- Every major update (large feature, cross-cutting refactor, or migration) must use Git: create a dedicated branch before implementation, make incremental commits, review the final diff, and merge into the target branch only after the required tests and quality checks pass. Resolve merge conflicts and verify the merged result before reporting completion.
- Commit after every significant, verified change (tests + quality gate green) without waiting to be asked. Conventional Commits, English. Never push, force-push or rewrite history without asking.

## Secrets

- Never commit or copy secrets (`.env`, `*creds*`, API keys, DB passwords) into other files, logs or chat. Scripts read them from env vars or the designated file.
- Check `git status`/`git diff --cached` for secrets before each commit.

## Context budget (DUMB ZONE)

- Threshold: **150k tokens** for 200k-window models, **375k** for 1M-window models. A UserPromptSubmit hook reports when it is crossed.
- When reached: tell the user "DUMB ZONE reached (~N tokens)" and ask: `/compact` or continue in a new chat?
- If new chat: write a handoff summary in **one** fenced ```text block (copyable in one click) and save it to `HANDOFF.md` in the project root. Include: goal, decisions made (and why), done, in progress, next steps, key files/commands, gotchas.

## Model routing (Claude Code)

Configured in `~/.claude/settings.json`, not here: `model: opusplan` (Opus in plan mode, Sonnet for execution), per-model effort Opus `xhigh` / Sonnet `medium`. For heavy tasks, plan in plan mode first.
