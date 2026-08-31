# Architecture Overview

## The three tiers

| Tier | Where it runs | What it is |
|---|---|---|
| Client | Browser | Next.js app |
| Frontend | Vercel | The same Next.js app's static/serverless deploy |
| Backend | Railway | FastAPI app in a Docker container |
| External services | Supabase, Groq, Hugging Face, DuckDuckGo | Auth, vector DB, LLM inference, embeddings, web search |

Nothing is self-hosted beyond the FastAPI container itself — every other piece is a free tier of a managed service. This is the project's "$0-infrastructure" constraint, and it shaped several decisions below and in [[Design Decisions]].

## Request flow, top to bottom

```
Browser
  │  user sends a message
  ▼
Frontend — Vercel (Next.js)
  │  fetch() to the backend, with an Authorization header if logged in
  ▼
Backend — Railway (FastAPI)
  │  verifies the token (if present) against Supabase
  │  asks Groq which tool to use, if any
  ├──▶ Supabase        (auth verification, pgvector similarity search)
  ├──▶ Groq            (tool selection, drafting the answer, groundedness check)
  ├──▶ Hugging Face    (turning the query into an embedding)
  └──▶ DuckDuckGo      (live web search)
  │  cleans up the answer
  ▼
back up through Frontend → Browser
```

## Inside a single `/chat` call

1. **Receive the message** — `main.py`
2. **Verify login, if a token was sent** — `auth.py` calls Supabase; no token just means "anonymous," not an error
3. **Groq picks a tool** — `chat.py`'s agentic loop; an anonymous user is only ever offered web search, never document search
4. **Run the chosen tool** — `tools.py`; may loop back to step 3 if Groq wants to call another tool, up to a hard cap
5. **Check the answer against retrieved sources** — a second Groq call, only when documents were used
6. **Clean up and return** — strip formatting artifacts, send the response back

See [[Backend File Guide]] for exactly which file does each step, and [[Design Decisions]] for why the groundedness check and confidence threshold exist.

## Two request types, two auth rules

- `/chat` — auth is **optional**. No token means web-search-only.
- `/upload` — auth is **required**. A missing or invalid token is a hard 401 before any file processing starts.

## Related pages

- [[Backend File Guide]]
- [[Frontend File Guide]]
- [[Design Decisions]]
