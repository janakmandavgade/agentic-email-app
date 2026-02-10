# Mail Co-Agent Backend

Access App here: https://agentic-mail.janakmandavgade.dedyn.io/

Demo Credentials have been emailed to Adarsh S.

## About
FastAPI + LangGraph backend for a Gmail co-agent. It plans actions with Gemini, calls Gmail APIs for retrieval/drafting/sending, and enforces a human approval gate before sending mail.

## Features

- Conversational email assistance via `POST /agent/chat`
- Gmail search and message detail retrieval
- Draft state management (`to`, `subject`, `body`)
- Human-in-the-loop approval before send (`POST /agent/approve`)
- Threaded state with LangGraph checkpointer (`thread_id`)

## Tech Stack

- Python 3.13.11
- FastAPI + Uvicorn
- LangGraph + LangChain tool-calling
- Gemini (`langchain-google-genai`)
- Gmail REST API (OAuth access token from frontend/client)

## Local Setup

### (Used Python version 3.13.11)

### 1. Clone and enter project

```bash
git clone <url-hidden-for-now>
cd agent
```

### 2. Create virtual environment

Windows (PowerShell):

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

macOS/Linux:

```bash
python -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure environment

Copy the example file and set real values:

```bash
cp .env.example .env
```

Required variables:

- `GOOGLE_API_KEY`: Gemini API key used by the planning model
- `FRONTEND_URL`: Allowed CORS origin for the frontend (example: `http://localhost:3000`)

### 5. Run the API locally

```bash
uvicorn main:app --reload --host 0.0.0.0 --port 8000
```

Health check:

```bash
curl http://localhost:8000/health
```

## Render Deployment Commands

- Build command: `pip install -r requirements.txt`
- Start command: `uvicorn main:app --host 0.0.0.0 --port $PORT`

## API Endpoints

- `GET /health`
- `POST /agent/chat`
- `POST /agent/approve`
- `GET /agent/state/{thread_id}`

## Architecture Decisions and Trade-offs

1. **LangGraph state machine over ad-hoc orchestration**
   - Decision: model the agent as explicit nodes (`planner`, `action`, `review`, `send`).
   - Why: clearer control flow, resumable threads, built-in interrupt points.
   - Trade-off: higher complexity than a single request-response handler.

2. **Human approval before sending email**
   - Decision: compile graph with `interrupt_before=["send_email_node"]`.
   - Why: reduces accidental sends and gives operator control.
   - Trade-off: extra round-trip and slightly slower UX.

3. **In-memory checkpointing (`MemorySaver`)**
   - Decision: keep thread state in memory for simplicity.
   - Why: fast to implement and good for local development/demo.
   - Trade-off: state is not durable across restarts or multi-instance deployments.

4. **Frontend-supplied Gmail OAuth token**
   - Decision: backend accepts `access_token` per thread/request.
   - Why: keeps backend simpler and avoids implementing OAuth server flow here.
   - Trade-off: tighter contract with frontend token lifecycle and refresh behavior.

5. **Gemini Flash for tool planning**
   - Decision: use `gemini-1.5-flash` for fast/low-cost orchestration.
   - Why: good latency-cost balance for frequent planning/tool-calls.
   - Trade-off: may be less reliable than larger models on ambiguous instructions.

6. **Direct Gmail API calls via `requests`**
   - Decision: explicit REST calls for Gmail operations.
   - Why: transparent behavior and full control over payloads.
   - Trade-off: more manual request/response handling and error normalization.

## What I Would Improve with More Time

1. Replace `MemorySaver` with persistent storage
   - Add Redis/Postgres checkpointing for durable, multi-instance thread state.

2. Harden auth and token handling
   - Add backend-managed OAuth flow, token refresh, and scoped credential storage.

3. Add validation and safety guardrails
   - Stronger draft validation, recipient/domain allowlists, and send-policy checks.

4. Improve observability
   - Structured logs, request tracing, and metrics for tool latency/failures.

5. Expand tests
   - Unit tests for tool wrappers/state transitions and integration tests for endpoint flows.

6. Production reliability
   - Retry/backoff around Gmail calls, clearer user-facing error mapping, and rate-limit handling.

7. API ergonomics
   - Add endpoint examples/OpenAPI docs for common frontend flows and failure cases.
