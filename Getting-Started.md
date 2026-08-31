# Getting Started

## Prerequisites

- Python 3.12+ and [`uv`](https://docs.astral.sh/uv/)
- Node.js (for the Next.js frontend) and npm
- A Supabase project (free tier is enough) with `pgvector` enabled
- A Groq API key
- A Hugging Face access token (for the Inference API)

## 1. Clone

```bash
git clone https://github.com/sahil3105kumar/S3RA.git
cd S3RA
```

## 2. Backend setup

```bash
cd backend
uv sync
```

Create a `.env` file in `backend/` with the following (names come directly from `config.py` — all of these are required at import time, and the app will fail fast on startup if any are missing):

```
GROQ_API_KEY=
GROQ_MODEL=
HF_TOKEN=
SUPABASE_URL=
SUPABASE_SERVICE_ROLE_KEY=
SUPABASE_ANON_KEY=
FRONTEND_ORIGIN=http://localhost:3000
```

Run it:

```bash
uv run uvicorn main:app --reload
```

Health check: `GET http://localhost:8000/health`

## 3. Frontend setup

```bash
cd frontend
npm install
```

Create a `.env.local` file in `frontend/`:

```
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
NEXT_PUBLIC_API_URL=http://localhost:8000
```

Run it:

```bash
npm run dev
```

Open `http://localhost:3000`.

## 4. Supabase setup checklist

- Enable the `pgvector` extension
- Create the documents table with a vector column matching the embedding dimension (384, for `all-MiniLM-L6-v2`)
- Create the `match_documents` RPC function used by `tools.py`
- Enable Row Level Security and add the `authenticated_insert_own` policy (`auth.uid() = user_id`) used by `ingest.py`
- Enable Google and/or GitHub as OAuth providers (the frontend has no email/password form — see [[Frontend File Guide]])

## 5. Running tests

```bash
cd backend
uv run pytest
uv run ruff check .
```

All external calls (Groq, Supabase, DuckDuckGo) are mocked in the test suite — no real credentials are needed to run it, only placeholder values (see `.github/workflows/ci.yml` for exactly what CI sets).

## Next

Read [[Architecture Overview]] before diving into individual files.
