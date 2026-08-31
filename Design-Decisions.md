# Design Decisions

Each of these was a deliberate trade-off, with a rejected alternative — knowing that means you won't accidentally "fix" something that was chosen on purpose.

### Row Level Security is the enforced boundary, not application code
Every user-triggered read or write goes through a per-request Supabase client built from the user's own JWT (`auth.get_authenticated_client`), never the `service_role` key.
**Rejected alternative:** using `service_role` everywhere and filtering by `user_id` in application code. That works until someone adds a query and forgets the filter — and the failure is silent, returning another user's data. With RLS as the boundary, the same mistake fails safe: Postgres returns nothing.

### `/chat` auth is optional, `/upload` auth is required
Letting anyone chat (web-search-only) costs nothing and keeps the product demoable with zero friction. Uploading writes data tied to an identity, so there's no meaningful "anonymous upload" to support — failing loudly and early there is correct.

### A confidence threshold on retrieval, not just top-k
`CONFIDENCE_THRESHOLD = 0.5` in `chat.py` drops retrieved chunks below that similarity, even if they're the best match available.
**Why:** the retrieval RPC always returns your *closest* rows even when none are actually relevant — top-k alone can't tell "great match" from "least-bad match." Without a floor, a query with no relevant documents still gets fed something as if it were relevant.
**Known limitation:** 0.5 is a starting value, not a tuned one. Revisit against real query logs before trusting it blindly.

### A second LLM call to fact-check the first one
After Groq drafts an answer from retrieved chunks, a second Groq call checks whether the draft is actually supported by those chunks and can revise it.
**Why:** retrieval quality and answer honesty are different failure modes — the model can retrieve the right chunks and still overstate what they say. This only runs when documents were used; web results are treated as already-current.

### Hugging Face's hosted inference API instead of a local embedding model
`embeddings.py` calls the HF Inference API rather than loading `sentence-transformers` locally.
**History:** this changed mid-project. Loading the model locally means bundling `torch`/`transformers` into the Docker image — multi-gigabyte, slow to build, heavy on a free-tier host. The model itself (`all-MiniLM-L6-v2`, 384-dim) didn't change, so this was a pure hosting decision with zero schema impact.
**Trade-off:** every embed call now depends on HF's uptime and adds network latency — an accepted cost of staying on free-tier infra.

### Chunking respects paragraphs and uses the real tokenizer
`chunk.py` never cuts mid-paragraph and sizes chunks by asking the actual tokenizer, not estimating from word count.
**Rejected alternative:** fixed word-count chunking — simpler, but cuts sentences in half and can overflow or waste the model's real max sequence length, since word-to-token ratio isn't constant.

### Near-duplicate filtering by embedding similarity, not exact text
`dedupe.py` compares chunk embeddings (cosine similarity ≥ 0.95) rather than raw text, catching PDF boilerplate that differs only in whitespace — which exact matching would miss. Free to add since embeddings are already computed for insertion.

### Tool calls degrade gracefully instead of raising
Both tools in `tools.py` catch their own exceptions and return an empty/friendly result. A flaky Supabase connection or a DuckDuckGo rate limit shouldn't take down an entire chat turn — the agent loop treats "no results" as a normal outcome it can reason about.

### Groq over a paid-tier LLM API
Free tier plus low inference latency — which matters because the agentic loop can make several sequential round-trips per message (tool selection → tool result → possibly another call → groundedness check). A slower model would make multi-tool queries noticeably sluggish.

### Docker layer ordering: dependencies before source
The `Dockerfile` installs from the lockfile before copying source, so the (slow) dependency layer only rebuilds when `pyproject.toml`/`uv.lock` actually change, not on every code edit.

## Related pages
- [[Architecture Overview]]
- [[Backend File Guide]]
