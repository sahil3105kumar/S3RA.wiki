# Frontend File Guide

Suggested reading order: `lib/supabaseClient.ts` → `hooks/useSession.ts` → `lib/api.ts` → `lib/types.ts` → `app/page.tsx` → `components/ChatWindow.tsx` → `components/ChatInput.tsx` → `components/UploadPanel.tsx` → `components/LoginButtons.tsx` → `app/auth/callback/page.tsx`.

### `lib/supabaseClient.ts`
The one Supabase connection in the browser — a singleton built from the public URL and **anon** key (safe to expose; it has no privileges without a user token attached). `persistSession: true` keeps you logged in across refreshes; `detectSessionInUrl: true` is what silently completes the OAuth handshake after a redirect, without needing a server-side callback route to do the token exchange manually.

### `hooks/useSession.ts`
The single source of truth for "is anyone logged in." Reads whatever session already exists on mount, then subscribes to `supabase.auth.onAuthStateChange` so every component reacts instantly to sign-in/sign-out, with no callback prop-drilled through the component tree.

### `lib/api.ts`
Two functions, `sendChatMessage` and `uploadDocument` — thin `fetch` wrappers around the backend. `sendChatMessage` only attaches an `Authorization` header when a token is actually passed in, mirroring the backend's optional-auth `/chat` contract exactly.

### `lib/types.ts`
Shared TypeScript types (`ChatResponse`, `Source`, `ChatMessage`, `UploadResponse`) mirroring the backend's response shapes — this file is the contract between frontend and backend.

### `app/page.tsx`
Composition root. Wires `Header`, `ChatWindow`, and `UploadPanel` together, all driven by the one `session` object from `useSession`.

### `components/ChatWindow.tsx` + `components/ChatInput.tsx`
`ChatWindow` owns message state and calls `sendChatMessage(text, session?.access_token)` — the token is read fresh off the current session on every send, not captured once. `ChatInput` is a controlled, auto-growing textarea that submits on Enter (Shift+Enter for a newline).

### `components/UploadPanel.tsx`
Only renders when a session exists. Re-reads `session.access_token` at click-time rather than trusting a stale closure, in case the token expired between render and click.

### `components/LoginButtons.tsx`
Google and GitHub buttons, both calling `supabase.auth.signInWithOAuth`. There's no email/password form — Supabase Auth is configured OAuth-only, so there's nothing for a password form to submit to.

### `app/auth/callback/page.tsx`
Where the OAuth provider redirects back to. Doesn't do the token exchange itself — `detectSessionInUrl` on the Supabase client already handled that. This page just waits for `onAuthStateChange` to fire (with an 8-second timeout fallback) and routes back to `/`.

## Related pages
- [[Architecture Overview]]
- [[Backend File Guide]]
- [[Design Decisions]]
