# Contributing

## Before you start
Read [[Architecture Overview]] and at least the file(s) you're touching in [[Backend File Guide]] or [[Frontend File Guide]]. If your change conflicts with something in [[Design Decisions]], raise it in the PR description rather than silently overriding it — those choices were made for a reason, but reasons can be revisited.

## Workflow
1. Branch off `main`.
2. Make your change.
3. Backend changes: `uv run pytest` and `uv run ruff check .` must pass locally before opening a PR.
4. Frontend changes: `npm run lint`, `tsc --noEmit`, and `npm run build` must pass locally before opening a PR.
5. Open a PR — CI (`.github/workflows/ci.yml`) runs the same checks automatically on every PR.

## Adding a new backend dependency
Add it to `backend/pyproject.toml` and run `uv sync` to update the lockfile. Commit the updated `uv.lock`.

## Adding a new tool the chat agent can call
Add the function to `tools.py` following the existing pattern in `search_internal_db`/`search_the_web`: catch your own exceptions and degrade gracefully rather than raising. Then wire it into `_build_tools` and `_build_system_prompt` in `chat.py` — the tool list and the system prompt text must stay in sync, or Groq will either hallucinate a call to a tool it doesn't have or ignore one it does.

## Testing changes to `chat.py`
Mock external calls at the names `chat.py` imports them under (see `tests/conftest.py` for the existing pattern) — no test should make a real Groq, Supabase, or DuckDuckGo call.

## Questions
If something in the codebase doesn't match what's described in this wiki, the wiki is what's out of date — open a PR to fix the wiki page alongside your code change.
