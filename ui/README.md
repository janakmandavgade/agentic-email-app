# Agentic Mail UI (deployment snapshot)

Access it here: https://agentic-mail.janakmandavgade.dedyn.io/

Demo credentials have been emailed to Adarsh S.

## About

Next.js frontend for an AI-assisted Gmail client with:

- Google login via NextAuth (Gmail scopes)
- Gmail read / search / send via server-side proxy routes
- CopilotKit chat panel that drives the UI
- A separate FastAPI + LangGraph backend for agent orchestration

## Features

- **Three-pane layout**: sidebar (view picker), mail list, chat panel
- **Local view filtering**: switching between Inbox / All Read / All Unread is instant — the list is filtered from the already-loaded inbox messages, no Gmail roundtrip
- **Sent and Filter views** still fetch a fresh page from the server (`/api/mails?view=sent` or with the active filter)
- **Compose popup** for new messages, replies, and forwards
- **Inline approval card** rendered directly in the chat thread via `useCoAgentStateRender` (no full-screen modal)
- **"Agent thinking" badge** in the chat with a label driven by the LLM's latest tool call (e.g. "Searching emails…", "Opening email…")
- **Stop button** in the chat actually aborts the in-flight agent request via an `AbortController` plumbed through the proxy
- **JSON 500 errors** from the backend (e.g. Groq 413) surface as a friendly chat error, not a JSON parse error
- **Live refresh** of the inbox every 15 s when the inbox view is open

## Page Structure

| Route | File | Purpose |
| --- | --- | --- |
| `/mail` | `app/mail/page.tsx` | Mail list + chat panel (`MailLayoutShell`) |
| `/mail/[id]` | `app/mail/[id]/page.tsx` | Email detail + chat panel (`EmailDetailShell`) |
| `/login` | `app/login/page.tsx` | NextAuth sign-in |

Both `/mail` and `/mail/[id]` mount their own `<CopilotChat>` so the chat thread is independent of the route.

## Agent Integration

The CopilotKit `PythonAgentProxy` (`ui/lib/copilotkit-agent.ts`) implements the AG-UI `AbstractAgent` interface and proxies each chat turn to the Python backend at `AGENT_BACKEND_URL/agent/chat`. It emits the full AG-UI event stream (`RUN_STARTED`, `TOOL_CALL_*`, `STATE_SNAPSHOT`, `TEXT_MESSAGE_*`, `RUN_FINISHED`) so the frontend can update the mail list, open detail pages, and prefill the compose popup.

A `@ag-ui/client` `overrides` block in `package.json` forces a single hoisted version (`0.0.43`) to avoid the dual-copy type conflict between `@copilotkit/runtime` and `@copilotkitnext/shared`.

## Setup and Run Locally

### Prerequisites

- Node.js 20+
- Python 3.10+ (for backend)
- A Google Cloud OAuth client with the Gmail API enabled
- A Gemini API key (and optionally a Groq API key)

### 1. Start backend (`../agent`)

```bash
cd ../agent
cp .env.example .env
pip install -r requirements.txt
uvicorn main:app --reload --port 8000
```

Backend runs on `http://localhost:8000`.

### 2. Configure frontend env (`./ui/.env.local`)

```env
NEXTAUTH_URL=http://localhost:3000
NEXTAUTH_SECRET=replace-with-a-long-random-string
GOOGLE_CLIENT_ID=replace-with-google-client-id
GOOGLE_CLIENT_SECRET=replace-with-google-client-secret
AGENT_BACKEND_URL=http://localhost:8000
GOOGLE_API_KEY=replace-with-gemini-api-key
```

### 3. Run frontend (`./ui`)

```bash
cd ../ui
npm install
npm run dev
```

Open `http://localhost:3000`, sign in with Google, and use the mail app.

## CopilotKit Actions

The chat panel drives UI behaviour through CopilotKit `useCopilotAction` hooks in `mail-layout-shell.tsx` and `email-detail-shell.tsx`:

- `set_mail_view` — switch the visible mailbox pane
- `search_emails` — translate a natural-language request into a Gmail query
- `open_email` — navigate to the email detail page (resolves a `result_index` if no `message_id`)
- `update_draft` — prefill the compose popup
- `reply_to_email` / `reply_to_current_email` — multi-step reply workflow
- `forward_current_email` — multi-step forward workflow
- `send_email_with_approval` — client-side approval flow (alternative to the Python interrupt path)
- `back_to_mail_list` — navigate from `/mail/[id]` back to `/mail`

## useCoAgentStateRender Outputs

The chat thread surfaces two custom inline blocks driven by the agent's `STATE_SNAPSHOT`:

1. **Inline approval card** — appears whenever `state.requires_review` is true. Gated on the flag, **not** on the agent's `status` (when the graph is parked at the interrupt, status reports as `"complete"`). Shows To / Subject / Body and Approve / Reject buttons.
2. **"Agent thinking" badge** — appears while the agent is running and the approval card is not up. Label derived from the most recent tool call (`SearchEmails` → "Searching emails…", `OpenEmail` → "Opening email…", etc).

## Quick Demo Flow

1. Sign in and open `/mail`.
2. Type `open the CFA email` — the chat calls `OpenEmail`, the email detail page opens.
3. Type `go back` — the chat calls `SetView("inbox")` and the layout shell navigates to `/mail`.
4. Type `draft a reply saying I'll send the report tomorrow` — the chat calls `UpdateDraft`, the compose popup opens with prefilled fields.
5. Type `send it` — the chat calls `SendEmail`, the inline approval card appears.
6. Click **Approve** — the email is delivered and the view lands back on the inbox.
7. Click stop mid-run on any turn — the in-flight `/agent/chat` request is cancelled.

## Architecture Decisions and Trade-offs

### Decision: split UI and agent backend

- UI handles auth / session, rendering, and direct Gmail proxy routes.
- Agent backend handles long-lived orchestration / state with LangGraph.

Trade-off:

- Pro: clear separation of concerns, easier to iterate agent logic independently.
- Con: extra deployment / runtime complexity and one more network hop.

### Decision: NextAuth Google OAuth with Gmail scopes

- User tokens are acquired via Google provider and used for Gmail API calls.

Trade-off:

- Pro: user-level access, no domain-wide service account required.
- Con: token lifecycle and consent UX are more complex.

### Decision: human-in-the-loop before send

- The graph interrupts before `send_email_node` and the frontend renders an inline approval card.

Trade-off:

- Pro: safer behaviour, better trust for autonomous actions.
- Con: extra round-trip per send.

### Decision: local view filtering for read / unread

- The mail list filter for Inbox / All Read / All Unread is purely client-side; Sent and Filter still refetch.

Trade-off:

- Pro: instant sidebar switches, no Gmail roundtrip for sub-views.
- Con: read / unread reflect only the first page of the inbox; pagination is required for a full sweep.

### Decision: custom `PythonAgentProxy`

- The frontend runs a thin AG-UI proxy that forwards each turn to the Python backend instead of using CopilotKit's built-in remote endpoint.

Trade-off:

- Pro: full control over event emission, abort support, error wrapping.
- Con: more code to maintain; the `@ag-ui/client` version had to be unified via a `package.json` `overrides` entry.

### Decision: in-memory / stateful agent threads

- Thread state is managed by LangGraph `MemorySaver` in the backend process.

Trade-off:

- Pro: simple and fast for development.
- Con: not durable across restarts without persistent checkpointing.

## What I Would Improve With More Time

- Add durable storage for agent thread state and audit logs.
- Add robust token refresh / retry flows and clearer auth error recovery.
- Improve observability: structured logs, tracing, latency / error dashboards.
- Add integration / e2e tests for reply, approval, and send workflows.
- Add rate limiting and abuse protections on chat / agent endpoints.
- Improve accessibility and mobile UX for compose and approval interactions.
- Add richer assistant memory scoped by user preferences and past actions.
- Investigate the CopilotKit internal double-render of `useCoAgentStateRender` (one card before and after the AI message) and either patch the bridge or replace the render with a manual message injection via `useCopilotChat`.
