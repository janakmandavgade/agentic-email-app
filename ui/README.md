# Agentic Mail UI

Access it here: https://agentic-mail.janakmandavgade.dedyn.io/

Demo Credentials have been emailed to Adarsh S.

## About

Next.js frontend for an AI-assisted Gmail client with:

- Google login via NextAuth
- Gmail read/search/send actions
- CopilotKit chat panel
- A separate FastAPI + LangGraph backend for agent orchestration.

## Setup and Run Locally

### Prerequisites

- Node.js 20+
- Python 3.10+ (for backend)
- A Google Cloud OAuth client and Gmail API enabled
- A Gemini API key

### 1) Start backend (`../agent`)

```bash
cd ../agent
cp .env.example .env
````

### 2) Add in env fields listed in .env.example

````bash
pip install -r requirements.txt
uvicorn main:app --reload --port 8000
````

Backend runs on `http://localhost:8000`.

### 2) Configure frontend env (`./ui/.env.local`)

Create `ui/.env.local`:

```env
NEXTAUTH_URL=http://localhost:3000
NEXTAUTH_SECRET=replace-with-a-long-random-string
GOOGLE_CLIENT_ID=replace-with-google-client-id
GOOGLE_CLIENT_SECRET=replace-with-google-client-secret
AGENT_BACKEND_URL=http://localhost:8000
GOOGLE_API_KEY=replace-with-gemini-api-key
```

### 3) Run frontend (`./ui`)

```bash
cd ../ui
npm install
npm run dev
```

Open `http://localhost:3000`, sign in with Google, and use the mail app.

## Assistant Controlling the UI

The chat panel drives UI behavior through CopilotKit actions registered in `components/mail-layout-shell.tsx`, including:

- `set_mail_view`
- `search_emails`
- `open_email`
- `update_draft`
- `reply_to_email`

### Quick demo flow

1. Sign in and open `/mail`.
2. In the chat panel, type: `show unread emails from janak last week`
3. Then type: `reply to the first one and say I'll send the report tomorrow`
4. The assistant will:
   - Search matching emails
   - Open/prepare compose fields in the UI
   - Trigger human approval before send (interrupt flow)
5. Approve in the modal to continue.

This is a mixed-initiative pattern: assistant proposes/actions, user remains in control for risky actions like sending.

## Architecture Decisions and Trade-offs

### Decision: split UI and agent backend

- UI (`ui`) handles auth/session, rendering, and direct Gmail proxy routes.
- Agent backend (`agent`) handles long-lived orchestration/state using LangGraph.

Trade-off:

- Pro: clear separation of concerns, easier to iterate agent logic independently.
- Con: extra deployment/runtime complexity and one more network hop.

### Decision: NextAuth Google OAuth with Gmail scopes

- User tokens are acquired via Google provider and used for Gmail API calls.

Trade-off:

- Pro: user-level access, no domain-wide service account required.
- Con: token lifecycle and consent UX are more complex.

### Decision: human-in-the-loop before send

- Agent flow interrupts before actual send and requires explicit approval.

Trade-off:

- Pro: safer behavior and better trust for autonomous actions.
- Con: slower fully automated workflows.

### Decision: in-memory/stateful agent threads (current prototype style)

- Thread state is managed by LangGraph memory in backend process.

Trade-off:

- Pro: simple and fast for development.
- Con: not durable across restarts without persistent checkpointing.

## What I Would Improve With More Time

- Add durable storage for agent thread state and audit logs.
- Add robust token refresh/retry flows and clearer auth error recovery.
- Improve observability: structured logs, tracing, latency/error dashboards.
- Add integration/e2e tests for reply, approval, and send workflows.
- Add rate limiting and abuse protections on chat/agent endpoints.
- Improve accessibility and mobile UX for compose and approval interactions.
- Add richer assistant memory scoped by user preferences and past actions.

