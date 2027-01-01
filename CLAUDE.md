# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

AI-powered conversational chatbot representing Andreu Ortega as a professional persona. Uses RAG (Retrieval-Augmented Generation) with a LangGraph state machine, specialized OpenAI Agents SDK agents, and a hybrid vector + BM25 knowledge base. Supports multilingual queries (English, Spanish, Italian, Catalan).

## Commands

### Backend (Python 3.11.9)
`pyproject.toml`, `uv.lock` and `.venv` live at the **repo root**; `backend/requirements.txt` is what Render installs. Run the commands below from `backend/` (uv finds the root project automatically, so `uv run` works from there too).
```bash
# Install dependencies (uv preferred; pip also works)
uv sync                        # preferred — respects uv.lock (run from repo root)
pip install -r requirements.txt  # fallback

# Run backend dev server
python -m uvicorn api.api_main:app --host 0.0.0.0 --port 8000 --reload

# Rebuild vector knowledge base from markdown files (full rebuild)
python data_pipeline/ingest.py   # or: uv run data_pipeline/ingest.py

# Local Gradio UI (backend-only testing, no frontend needed)
python app/career_conversation_chatbot.py
```

### Frontend (Next.js, from `frontend/` directory)
```bash
npm run dev       # Dev server on localhost:3000
npm run build     # Production build
npm run lint      # ESLint (eslint-config-next/core-web-vitals + typescript)
npm start         # Start production build
```

There is no test suite for either backend or frontend.

## Architecture

### Request Flow
```
User message (Next.js)
  → AppLoader: POST /warmup (builds LangGraph engine once, on cold start)
  → POST /chat/stream (FastAPI, per-user session; SSE token stream — /chat is the non-streaming twin)
  → ChatbotService → LangGraph state machine
      ├─ filter node: validates topic is about Andreu, classifies intent (info/contact)
      ├─ invalid node: returns fixed fallback response
      ├─ contact node: collects user info, sends Pushover notification
      └─ info node:
            → QueryNormalizerAgent (translate, expand follow-ups)
            → Hybrid retrieval (Chroma vector + BM25) + Cohere rerank
            → ConversationAgent (generates response with context)
  → JSON response back to frontend
```

### Backend Structure (`backend/`)
- `api/api_main.py` — FastAPI app, CORS, router registration
- `api/routes/chatbot.py` — `/warmup`, `/chat` and `/chat/stream` endpoints; global shared engine + lightweight per-user sessions
- `api/routes/telegram.py` — Telegram webhook integration
- `api/routes/app.py` — `/health` endpoint
- `app/career_conversation_chatbot.py` — `ChatbotService` class; also launches Gradio UI when run directly
- `graph/graph.py` — `Graph` class: builds LangGraph `StateGraph` (no checkpointer); `run_superstep` (ainvoke) and `astream_superstep` (yields `token` events from the info node via `get_stream_writer`, then a `done` event with the full reply)
- `graph/nodes.py` — `Nodes` class: async methods for each graph node; imports and calls all four agents
- `models/state.py` — Pydantic `State` model passed through the graph
- `agents_folder/` — OpenAI Agents SDK agent definitions (one file per agent)
- `data_pipeline/ingest.py` — loads markdown from `knowledge-base/`, embeds with `text-embedding-3-small`, stores in Chroma (no chunking currently)
- `storage/vector_db/` — persistent Chroma vector database (committed; Render serves the committed copy)

### Frontend Structure (`frontend/`)
- Next.js 15 App Router with TypeScript
- `app/layout.tsx` — wraps everything in `AppLoader` for warmup
- `app/page.tsx` — renders `ChatWindow`
- `components/AppLoader.tsx` — hits `${NEXT_PUBLIC_API_URL}/warmup` on mount, shows spinner until ready
- `components/ChatWindow.tsx` — full chat UI; manages messages, loading state, per-session UUID
- `lib/api.ts` — `streamMessage()` reads `/chat/stream` SSE frames via `fetch` + `ReadableStream`, using `NEXT_PUBLIC_API_URL`
- Tailwind CSS 4, Framer Motion, ReactMarkdown + remark-gfm

### State Machine (`backend/models/state.py`)
Pydantic `State` with 16 fields passed through the entire graph:

| Field | Set by |
|---|---|
| `query` | Caller |
| `messages` | Caller (8-message window) |
| `filter_validation` | filter node |
| `subject_is_andreu` | filter node |
| `filter_classification` | filter node (`"info"` / `"contact"`) |
| `detected_language` | filter node |
| `is_followup` | filter node |
| `active_topic` / `active_entity` | filter node |
| `retrieval_query` | info node (after normalisation) |
| `relevant_documents` | info node (after hybrid retrieval) |
| `final_response` | whichever terminal node executes |
| `unknown_question_logged` | conversation node |
| `contact_recorded` / `pushover_sent` | contact node |
| `trace_id` | Caller |

### Agents (`backend/agents_folder/`)
All agents use the OpenAI Agents SDK (`from agents import Agent, Runner, function_tool`) with Pydantic structured outputs:

| Agent | Model | Role |
|---|---|---|
| `filter_agent` | `gpt-4.1-nano` | Classifies intent, detects language/follow-up; structured `FilterOutput`; uses in-memory prompt caching |
| `query_normalizer_agent` | `gpt-4.1-nano` | Translates + expands query for retrieval; structured `QueryNormalizedOutput` |
| `contact_agent` | `gpt-4o-mini` | Collects contact info, calls `RecordUserDetailsTool` (Pushover) |
| `conversation_agent` | `gpt-4o-mini` | Answers as Andreu using retrieved docs; calls `RecordQuestionsTool` for unknowns |

### Hybrid Retrieval (in `agents_folder/conversation_agent.py`)
Retrieval logic lives alongside the conversation agent, not in a separate module:
1. Semantic vector search via Chroma (up to 3 query variants × K results); applies `doc_type` metadata filter via `TOPIC_TO_DOC_TYPE` when `active_topic` is set
2. BM25 lexical search on `retrieval_keywords`
3. All queries run concurrently via `asyncio.gather()`
4. Merge + deduplicate by `chunk_id` or `source` metadata
5. Cohere `rerank-english-v3.0` reranking (top 15, `FILTER_K=15`)

### Knowledge Base
Markdown files in `backend/knowledge-base/` organized by: `certifications/`, `courses/`, `experiences/`, `languages/`, `profile/`, `skills/`, `studies/`. The ingest pipeline prepends a `[Category: {doc_type} | Document: {name}]` prefix before embedding, stores whole documents as single vectors (no chunking), and serialises the BM25 index to `storage/bm25_index.pkl`. Both storage artifacts are **committed to git** — Render deploys them as-is and does not run ingest. After editing the knowledge base, re-run ingest and commit all of `backend/storage/` (including the deleted old and new Chroma collection UUID folders), otherwise production keeps serving the old data.

## Engine / Session Architecture

The backend uses a two-tier pattern to avoid rebuilding LangGraph on every request:
- **Global engine** (`ChatbotService` + `Graph`): built once on `/warmup`, shared across all users
- **Per-user session**: lightweight dict with `trace_id` (UUID) and `memory` (last 8 messages), stored in a `TTLCache(maxsize=500, ttl=3600)` — sessions expire after 1 hour of inactivity

The graph has no checkpointer: each turn builds a fresh `State`, and conversation memory lives only in the session. `/chat` and `/chat/stream` append the user + assistant messages to `memory` after each turn and re-assign the session, which resets its TTL.

## Environment Variables

**Backend** (`.env` in `backend/`):
- `OPENAI_API_KEY` — LLM and embeddings
- `LANGSMITH_API_KEY`, `LANGSMITH_TRACING` — agent observability
- `COHERE_API_KEY` — retrieval reranking
- `PUSHOVER_USER`, `PUSHOVER_TOKEN` — contact request and unknown question notifications
- `BOT_TOKEN` — Telegram bot
- `TELEGRAM_WEBHOOK_URL` — optional override for Telegram webhook base URL (defaults to Render's `RENDER_EXTERNAL_URL`; set this when testing locally via ngrok)

**Frontend** (`frontend/.env.local`):
- `NEXT_PUBLIC_API_URL` — backend URL (used by both `lib/api.ts` and `AppLoader.tsx`)

Templates for both live in `backend/.env.example` and `frontend/.env.example`.

## Deployment

- **Backend**: Render (configured via `backend/render.yaml`, free plan, auto-scales to zero). Build: `pip install -r requirements.txt`. Start: `python -m uvicorn api.api_main:app --host 0.0.0.0 --port $PORT`
- **Frontend**: Vercel
- **AppLoader pattern**: Frontend hits `/warmup` on page load to pre-warm the backend before showing the chat UI, mitigating Render cold starts
- **CORS origins**: `localhost:3000`, `career-conversation-chatbot.onrender.com`, `career-conversation-chatbot.vercel.app`, `andreuortegablasi.com`, plus a regex for the personal site's Vercel preview deployments (`career-site-*-andreus-projects-f43ec5ad.vercel.app`)
- **Deploy flow**: pushing to `main` redeploys the backend on Render via auto-deploy (knowledge base, DB, agent prompts) and the frontend on Vercel

## Key Design Decisions

- **Conversation memory**: 8-message sliding window in the per-user session dict; passed as `history` into each `run_superstep` call
- **Multilingual**: QueryNormalizerAgent translates non-English queries to English before retrieval; ConversationAgent responds in the user's detected language
- **Follow-up handling**: FilterAgent sets `is_followup`; QueryNormalizerAgent resolves ambiguous references using `active_topic` / `active_entity` from state
- **No chunking**: ingest currently stores whole markdown documents as single vectors (the `create_chunks` call in `ingest.py` is commented out)
- **Pushover for observability**: both unknown questions and contact requests trigger Pushover push notifications in real time

## Workflow

The work is spec-driven: **what the chatbot should do is written and approved as a spec before it is built, and what was built is checked against that spec.** This section is the only place the flow, Ready and Done are written (ADR-001 rule 4). "The owner" is Andreu Ortega.

### Roles

Each role is a skill at `.claude/skills/<category>-<role>/SKILL.md`, started by the role's name (`/architect`). Read the skill before acting in its role. **None is written yet:** until the issue in the last column is done, work from this table.

| Category | Role | Owns | Skill |
|---|---|---|---|
| Workflow | Designer | The specs: what the chatbot answers, refuses, asks and shows, and the cases that prove it | to write, #7 |
| Workflow | Architect | The graph, agents and models, retrieval, the API contract, dependencies, hosting; the ADRs and this file; whether a refactor is worth it | to write, #7 |
| Workflow | Tester | Checking a change against its story and spec, including follow-ups and all four languages | to write, #7 |
| Execution | Backend Builder | FastAPI, LangGraph, the agents and their prompts, ingestion and the rebuilt storage, Telegram | to write, #8 |
| Execution | Frontend Builder | The Next.js chat: streaming, loading and error states, accessibility | to write, #8 |
| Project management | Issue Writer | Epics, stories and bugs, each criterion traced to its source | to write, #9 |
| Project management | Release Manager | The checks in production after a merge, the career site's use of the API, closing Epics | to write, #9 |
| Governance | Reviewer | Truth (the knowledge base, confirmed by the owner, supports each statement about Andreu) and privacy (visitors' data, secrets, what outside services receive) | to write, #10 |

### The flow

Each step has one owner. Others may take part, as the last column says.

| Step | Owner | Produces | Also |
|---|---|---|---|
| 1. Specify | Designer | `specs/<capability>/spec.md` as `Draft`, with requirements (`R1`…), evaluation cases (`E1`…) and open questions | |
| 2. Approve | the owner | Open questions answered, and the spec `Approved` | the Reviewer first, where needed (below) |
| 3. Plan | Architect | An Architecture Review on the issue, and an ADR when the decision lasts | the owner accepts the ADR |
| 4. Break down | Issue Writer | Stories whose criteria (`AC1`…) each name their source, such as «contact R3» | |
| 5. Build | the Builder of the side the story changes | One branch (`<number>-<short-title>`) and one draft pull request per story | a story that changes both sides belongs to the Backend Builder, who hands the interface over |
| 6. Verify | Tester | A Testing Report on the pull request, with evidence for each criterion and evaluation case | the Reviewer after, where needed |
| 7. Release | Release Manager | The change confirmed in production, and the Epic closed when its Definition of Done holds | the owner merges: a merge to `main` deploys |

If building or testing shows that a spec is wrong, the spec is corrected and approved first, then the code. A question goes to the role that owns the answer, on the issue. Questions for the owner are numbered, each with options and a recommendation.

### When a spec is needed

**No change to behaviour is built without an `Approved` spec, and only the owner approves one.** Behaviour is what a visitor can notice in what the chatbot answers, refuses, asks, keeps or sends, or in what they can do in the chat. The spec need only cover the capability being changed (`specs/README.md`).

No spec is needed for:
- a bug fix that restores what a spec, an ADR or the README already says;
- a fact added or corrected in the knowledge base;
- a prompt, model, retrieval or dependency change meant to leave behaviour as it is, and checked to do so;
- visual styling, refactoring, tooling, tests and documents.

### The smallest flow for each change

Use the smallest flow that gives enough confidence. Except for documents, each one ends with the Tester, the owner's merge, and the Release Manager's check in production.

| Change | Before the Tester |
|---|---|
| New or changed behaviour | The whole flow, steps 1 to 5 |
| Bug | Issue Writer → Builder |
| Prompt or model, behaviour meant to stay | Architect, for a change of model → Backend Builder. The Tester compares the same conversations before and after, in all four languages and with follow-ups |
| Prompt or model, behaviour meant to change | As new behaviour |
| Knowledge base | The owner confirms the fact → Backend Builder, who commits the rebuilt `backend/storage/` with it |
| API (`/warmup`, `/chat`, `/chat/stream`) | Architect, who says what the career site, the web chat and Telegram need → Backend Builder. A spec too, if a visitor would notice |
| Interface | Frontend Builder. A spec too, unless it is only styling |
| Dependency | Architect, for a new one or a major version → Builder |
| Documents only | The document's own role → the owner merges. The pull request carries the evidence, with no Testing Report. The merge still deploys |

**The Reviewer is needed** on a spec before its approval, and on a pull request before its merge, when it changes:
- what the chatbot states about Andreu, or what it may state: the knowledge base, or a prompt that governs it;
- what is asked of visitors, kept about them, logged, or sent to an outside service;
- how secrets are handled.

### Ready

A story is ready to build when:
- each acceptance criterion can be observed, is numbered, and names its source;
- the spec it builds is `Approved`, or it is a change that needs none, and any ADR it depends on is `Accepted`;
- what it needs from the owner is supplied, and the issues it depends on are done.

### Done

A story is done when:
- each criterion is ticked on the issue with its evidence in the pull request, or the reason it isn't is written there;
- the Testing Report is posted (except for documents only), and the Reviewer's Review where one is needed;
- the specs, ADRs, READMEs and this file are still true;
- the owner has merged it, and the change is confirmed in production where it shows there.

### Records

- **Specs** are in `specs/`, decisions (ADRs) in `docs/decisions/`. Each folder's README has its statuses and numbering.
- **Issues and pull requests** start from the templates in `.github/`, with labels that exist (`epic`, `story`, `bug`).
- **Numbers are permanent.** A dropped item stays, struck through, with the reason.
- **This repository is public.** Specs, issues, evidence and reports use fictional people, and never a visitor's data or a secret.
