# Backend File Guide

Suggested reading order: `config.py` → `auth.py` → `preprocessing/` (in the order listed) → `embeddings.py` → `ingest.py` → `tools.py` → `chat.py` → `main.py` → `tests/`. Each file below assumes you've read the ones above it.

### `main.py`
The only HTTP surface. Three routes: `GET /health`, `POST /upload`, `POST /chat`. No business logic lives here — it parses the request, resolves the caller's identity via `auth.py`, and hands off to `chat.py` or `ingest.py`. CORS is locked to a single `FRONTEND_ORIGIN` rather than `"*"`, required because both routes accept credentials.

### `config.py`
Loads and validates environment variables at import time: `GROQ_API_KEY`, `GROQ_MODEL`, `HF_TOKEN`, `SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY`, `SUPABASE_ANON_KEY`, `FRONTEND_ORIGIN`. Missing anything critical fails fast at startup rather than on the first request.

### `auth.py`
- `get_user_id(authorization)` — verifies a bearer token via Supabase Auth; returns `None` on anything invalid instead of raising.
- `require_user_id(authorization)` — same, but raises a 401 for routes where login is mandatory.
- `get_authenticated_client(token)` — builds a **per-request** Supabase client authenticated as that specific user (anon key + their token), not the service-role key. This is what makes Postgres Row Level Security actually apply — see [[Design Decisions]].

### `preprocessing/extract.py`
File → list of `PageText`. `.txt` becomes one page; `.pdf` (via `pypdf`) becomes one entry per real page, preserving accurate page numbers for later citation.

### `preprocessing/headings.py`
One shared heuristic for "does this line look like a heading?" — used by both `clean.py` and `chunk.py` so a line is never a heading in one stage and body text in the other.

### `preprocessing/clean.py`
Strips repeated running headers/footers, strips standalone page-number lines, rejoins hard PDF line-wraps into real paragraphs, and NFKC-normalizes unicode.

### `preprocessing/chunk.py`
Splits cleaned text into embedding-ready chunks that respect paragraph boundaries, tags each chunk with its nearest heading as `section`, sizes chunks against the real tokenizer (not a word-count guess), and carries a small token-overlap tail between consecutive chunks.

### `preprocessing/dedupe.py`
Drops near-identical chunks by embedding cosine similarity (threshold 0.95) — catches PDF boilerplate that differs only in whitespace, which exact-text matching would miss.

### `embeddings.py`
Text → 384-dim vectors via the Hugging Face Inference API (`all-MiniLM-L6-v2`). Originally ran the model locally via `sentence-transformers`; moved to a hosted call to avoid bundling `torch`/`transformers` into the container. See [[Design Decisions]].

### `ingest.py`
Orchestrates the upload pipeline: `extract → clean → chunk → embed → dedupe → insert`. The final insert goes through `auth.get_authenticated_client`, so Row Level Security rejects any mismatch between the authenticated user and the target `owner_id`.

### `tools.py`
The two functions the chat agent can call:
- `search_internal_db(query, token)` — embeds the query, then queries the `match_documents` Postgres RPC through an authenticated (RLS-scoped) client.
- `search_the_web(query)` — wraps `DDGS().text()` (DuckDuckGo).

Both swallow their own exceptions and degrade to an empty/friendly result rather than raising — a flaky external call shouldn't kill a chat turn.

### `chat.py`
The core of the project. Read function-by-function in this order:
1. `_build_tools(user_id)` — anonymous users are only ever offered `search_the_web`.
2. `_build_system_prompt(user_id)` — must match the tool list exactly.
3. `_run_agentic_loop` — sends the message + tools to Groq; loops on tool calls up to `MAX_TOOL_ROUNDS = 5`.
4. `_execute_tool_call` — enforces `CONFIDENCE_THRESHOLD = 0.5` on retrieved chunks and a redundant ownership check on top of RLS.
5. `_groundedness_check` — a second Groq call that verifies the draft answer against retrieved chunks (only runs when documents were used).
6. `_postprocess_answer` — cleans formatting artifacts and normalizes LaTeX delimiters for the frontend's renderer.
7. `run_chat` — the public entry point; chains all of the above.

### `tests/`
Groq, Supabase, and DuckDuckGo calls are mocked at the names `chat.py` imports them under — no real network calls happen in CI. Read `test_chat.py`'s anonymous-user test closely: it asserts `search_internal_db` is never even offered to Groq for a logged-out request, which is the auth boundary made concrete.

### `Dockerfile`
Installs dependencies from the lockfile via `uv` before copying source, so Docker's layer cache survives code changes. `CMD` reads `$PORT` at runtime since Railway assigns it dynamically.

## Related pages
- [[Architecture Overview]]
- [[Frontend File Guide]]
- [[Design Decisions]]
