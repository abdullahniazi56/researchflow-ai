# ResearchFlow AI

[![CI](https://github.com/abdullahniazi56/researchflow-ai/actions/workflows/ci.yml/badge.svg)](https://github.com/abdullahniazi56/researchflow-ai/actions/workflows/ci.yml)

A research agent that answers questions from your PDFs (and the web when the PDFs aren't enough), cites the exact page for every claim, and checks those citations before showing the answer.

<!-- Demo video: replace VIDEO_ID below once the YouTube video is up
[![Watch the demo](https://img.youtube.com/vi/VIDEO_ID/maxresdefault.jpg)](https://www.youtube.com/watch?v=VIDEO_ID)
-->

Built with LangGraph, MCP, Qdrant, a cross-encoder reranker, FastAPI and React.

## Why I built it

Most RAG demos stop at "retrieve some chunks and ask the LLM". I wanted to work through the parts that matter once you try to rely on the answers: deciding when the documents are good enough and when to search the web, handling follow-up questions, catching citations the model made up, and measuring retrieval quality instead of guessing.

## Highlights

- LangGraph agent with a planner, parallel research workers and a retry round with web search
- PDF search with vector retrieval plus cross-encoder reranking (Hit@3 93.8%, MRR 0.91 on the eval set)
- Search tools served over MCP from one long-lived server process
- Citation check that removes invented sources and scores each cited claim, with no extra LLM call
- Live progress over Server-Sent Events, conversation memory in PostgreSQL
- 1 LLM call for a simple question, 2 for follow-ups or complex ones, with Gemini → Mistral fallback
- 48 tests, CI on every push, Docker setup for local and production

## How it works

```mermaid
flowchart LR
    UI["React + Vite"]
    API["FastAPI<br/>REST + SSE"]
    AGENT["LangGraph agent"]
    MCP["MCP server<br/>document_search, web_search_tool"]
    QD[("Qdrant<br/>PDF chunks")]
    RR["Cross-encoder reranker"]
    TV["Tavily web search"]
    LLM["Gemini / Mistral"]
    PG[("PostgreSQL")]

    UI -- "HTTP / SSE" --> API
    API --> AGENT
    API --> PG
    API -- "upload, chunk, embed" --> QD
    AGENT --> LLM
    AGENT -- "MCP over stdio" --> MCP
    MCP --> QD
    MCP --> RR
    MCP --> TV
    AGENT -- "verify citations" --> RR
```

The agent graph:

```mermaid
flowchart TD
    S([start]) --> P[planner]
    P -- "one worker per sub-question" --> W[research_worker]
    W --> F[fan_in]
    F --> D{evidence found?}
    D -- "no, retry with web" --> P
    D -- yes --> SEL[selection]
    SEL --> A[answer]
    A --> V[verify]
    V --> E([end])
```

What happens to a question:

1. The API opens or continues a session and loads the last 6 messages.
2. The planner rewrites follow-ups into a standalone question ("When was it founded?" becomes "When was Nike founded?") and splits complex questions into sub-questions. Short first questions skip this step and the LLM call that comes with it.
3. Each sub-question gets its own worker, and the workers run in parallel. A worker pulls 20 candidate chunks from Qdrant, reranks them with `ms-marco-MiniLM-L-6-v2` and keeps the best 3. If the best score is low, or the question is about recent events, it also searches the web.
4. If a round finds nothing at all, the agent runs one more round with web search.
5. The evidence is numbered `E1…En` and the LLM writes an answer that cites those IDs.
6. The verify step removes IDs that don't exist, scores every cited sentence against its evidence, and turns the IDs into page references or links.
7. Progress events stream to the browser while this runs, and the answer and its sources are saved.

## Design decisions

| Decision | Why | Trade-off |
|---|---|---|
| Rules, not the LLM, decide when to search the web | The reranker score already says whether the PDFs answer the question, and it saves an LLM call per sub-question. | Less flexible on unusual questions. `ROUTING_MODE=llm` switches to LLM tool calling. |
| One persistent MCP session | Starting the MCP server per tool call reloaded both models every time and made a single question take minutes. | The API has to manage the server process: it starts in the background and restarts if it dies. |
| Citation check with the reranker | Catches invented citations and weakly supported claims without a second LLM call. | Relevance is not entailment. A claim can be on topic and still wrong. |
| Structured planner output (Pydantic) | No parsing of free text, and a rule-based fallback if the call fails. | Needs a model with tool calling or JSON schema support. |
| Retrieve 20, rerank, keep 3 | Vector search is fast but rough. The cross-encoder reads the question and chunk together and ranks much better. | Some CPU time per query. The model is small (about 22M parameters). |
| SSE instead of WebSockets | Updates only go one way, and SSE is plain HTTP, easy to proxy. | The answer text itself is not streamed token by token yet. |

## Evaluation

`eval/dataset.jsonl` has 16 questions about the sample PDFs in `data/` (Wikipedia articles on Nike, Puma and Loro Piana). Each question lists the page that answers it and the facts a correct answer must contain.

```bash
python -m eval.run_eval --ingest     # index data/*.pdf once
python -m eval.run_eval              # retrieval metrics, no LLM calls
python -m eval.run_eval --answers    # adds answer accuracy and citation support
```

Retrieval results (top 3):

| Metric | First run | After fixes |
|---|---|---|
| Hit@1 | 81.3% | 87.5% |
| Hit@3 | 87.5% | 93.8% |
| MRR | 0.83 | 0.91 |

What the evaluation turned up:

- **Duplicate chunks.** The same page came back three times in the top 3. An old ingestion script had left a second copy of the corpus in Qdrant (178 chunks with no `document_id`). Retrieval now de-duplicates candidates before reranking, and `scripts/clean_index.py` removes the leftovers.
- **A wrong label.** One "miss" was actually right: the answer also appears on a page the dataset didn't list. I fixed the dataset.
- **Still failing: infobox numbers.** "What was Nike's revenue in 2025?" is answered in the Wikipedia infobox, which has fields but no sentences, so semantic search prefers prose about other years. Hybrid search (dense + BM25) is the planned fix.

The answer-level metrics need LLM quota. On free tiers, add `--delay 5`.

## Running it

### With Docker

```bash
cp .env.example .env        # add an LLM key, TAVILY_API_KEY and POSTGRES_PASSWORD
docker compose up --build
```

Then open http://localhost:5173. API docs are at http://localhost:8000/docs.

### Without Docker

Needs Python 3.12+, Node 22+, PostgreSQL and Qdrant (`docker run -p 6333:6333 qdrant/qdrant`).

```bash
python -m venv .venv
.venv\Scripts\activate              # macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
uvicorn backend.main:app --reload

# second terminal
cd frontend
npm install
npm run dev
```

Tables are created on startup from `backend/schema.sql`.

### Production

`docker-compose.prod.yml` runs everything behind Caddy, which handles HTTPS. Only ports 80 and 443 are public. [DEPLOY.md](DEPLOY.md) walks through setting it up on a single Ubuntu VM.

## Configuration

Everything is set in `.env` (see `.env.example`). The ones you are most likely to change:

| Variable | Default | Meaning |
|---|---|---|
| `LLM_PROVIDER` | `gemini` | Main model, `gemini` or `mistral`. The other one is the fallback. |
| `ROUTING_MODE` | `rules` | `rules` or `llm` (LLM picks the tools) |
| `PLANNER_MODE` | `auto` | When to split questions: `auto`, `always`, `never` |
| `DOC_RELEVANCE_THRESHOLD` | `0` | Below this reranker score the PDFs count as weak and the web is searched |
| `CITATION_SUPPORT_THRESHOLD` | `0` | Score a cited claim needs to count as supported |
| `LLM_CACHE` | `on` | Cache identical LLM requests on disk |
| `API_KEY` | empty | If set, every request needs an `X-API-Key` header |

## API

| Method | Path | |
|---|---|---|
| `POST` | `/research` | Ask a question (`question`, optional `session_id`, `document_ids`) |
| `POST` | `/research/stream` | Same, streamed as SSE events: `session`, `step`, `result` |
| `GET` | `/sessions` | List sessions |
| `GET` | `/sessions/{id}/messages` | Messages of a session with their sources |
| `PATCH` / `DELETE` | `/sessions/{id}` | Rename or delete a session |
| `POST` | `/documents/upload` | Upload and index a PDF (max 20 MB) |
| `GET` | `/documents` | List uploaded PDFs |
| `DELETE` | `/documents/{id}` | Delete a PDF and its chunks |
| `GET` | `/health` | Health check |

Uploads are checked for type, size and PDF magic bytes, and duplicates are rejected by SHA-256.

## Project structure

```
backend/
  main.py            FastAPI app: endpoints, uploads, auth, CORS
  agent/             LangGraph graph, routing rules, run + stream service
  rag/               retrieval and reranking, ingestion, answer, citation check
  mcp/               MCP server (tools) and the persistent client
  llm.py             models, fallback, cache, timeouts
  db.py, schema.sql  PostgreSQL
frontend/src/        React app, components, Three.js background
eval/                dataset, metrics, runner, latest report
tests/               pytest suite
scripts/             index maintenance
deploy/Caddyfile     reverse proxy for production
```

## Tests

```bash
pip install -r requirements-test.txt
pytest
```

The models, Qdrant, web search and the LLM are replaced by fakes, so the suite runs in a few seconds without API keys. It covers the API (uploads, sessions, streaming, auth), the full agent graph, the routing rules, citation verification, the MCP client and the eval metrics. CI also runs ESLint and a production build of the frontend.

## Limitations and next steps

- Hybrid retrieval (dense + BM25) for tables and infoboxes
- A real entailment check (NLI model or LLM judge) instead of relevance scoring
- Token-by-token streaming of the answer
- User accounts and per-user documents (today it is single-tenant with an optional API key)
- Research jobs in a task queue, so long runs survive a restart
