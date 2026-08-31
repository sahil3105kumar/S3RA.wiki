# S3RA Wiki

S3RA is an agentic RAG chatbot: an LLM agent decides, per query, whether to search a user's own uploaded documents, live web search, or neither — then checks its own answer against whatever it retrieved before sending it back.

Live app: **[s3ra.vercel.app](https://s3ra.vercel.app)**

### Where to start

| If you want to... | Go to |
|---|---|
| Run the project locally | [[Getting Started]] |
| Understand the system at a glance | [[Architecture Overview]] |
| Know what a specific backend file does | [[Backend File Guide]] |
| Know what a specific frontend file does | [[Frontend File Guide]] |
| Understand *why* something was built a certain way | [[Design Decisions]] |
| Add a feature or open a PR | [[Contributing]] |

### The one-sentence mental model

A request either needs an answer (`/chat`) or needs to store a document (`/upload`). Auth flows through Supabase, and Row Level Security enforces it at the database layer, not in application code. Everything in the backend exists to feed the `/chat` agentic loop good data, or to get a message to it and an answer back.
