# MeridianAI — Agentic RAG for Financial Regulations

An Agentic Retrieval-Augmented Generation (RAG) system that answers questions about
payments, e-money, PCI DSS, and financial market infrastructure regulation — with an
agent that decides, per question, whether it needs to search the source documents at
all, or can just answer directly.

A LangGraph agent, a FastAPI backend, and a React chat UI, wired end to end.

---

## 1. Project Goal

Build a complete Agentic RAG application that:

- Ingests real regulatory PDF documents, chunks and embeds them into a vector database.
- Lets an LLM-driven **agent** decide, per question, whether it needs to retrieve from
  those documents (`retrieve`) or can answer from general knowledge / conversation
  history alone (`direct`) — instead of always retrieving, like a plain RAG pipeline
  would.
- Generates grounded answers with **source citations** when it retrieves.
- Supports multi-turn **conversation** (follow-up questions that refer back to earlier
  turns).
- Is demonstrable end to end, with at least 10 varied queries proving retrieval,
  direct-answer routing, and conversation memory all work.

## 2. Project Description

The assignment goal above is implemented as three layers:

1. **`rag/` + `graph/`** — the actual Agentic RAG pipeline: PDF ingestion, chunking,
   embeddings, Qdrant vector search, and a LangGraph state machine (`route → retrieve? →
   generate`) that does the agentic decision-making and answer generation. This is the
   part that satisfies every core requirement of the assignment and can be run entirely
   from the command line (`main.py` / `tests/test_queries.py`) with no UI at all.
2. **`api/`** — a thin FastAPI wrapper around that same pipeline (`/api/login`,
   `/api/chat`), so a browser can talk to it. It does not contain any RAG logic itself —
   it just calls `graph.graph.run(...)`.
3. **`frontend/`** — a React + Tailwind chat UI ("MeridianAI") with a demo login screen
   and a live, color-coded trace of the agent's routing decision (retrieve vs. direct),
   citations, token count, and response time for every answer. This layer exists to make
   the agent's behavior demonstrable and presentable (e.g. for a walkthrough video) — it
   is not required to satisfy the core RAG requirements, which are fully met by layer 1
   alone.

You can use this project either as a **pure Python CLI** (steps 1–4 in Setup) or with
the **full web UI** (all Setup steps) — both exercise the exact same agent.

The web app can also run as **a single Docker container** (Setup 7.6): the React UI is
built ahead of time and served by FastAPI itself, so the website and the API share one
address (`http://localhost:8000`), and nothing but Docker needs to be installed. With
**Docker Compose** (Setup 7.7), building and running it is a single command.

## 3. What the agent actually does

```
route()      — an LLM call classifies the question as "retrieve" or "direct", and for
                "retrieve" rewrites it as a standalone search query
retrieve()   — (only if "retrieve") embeds that search query, does a top-8 similarity
                search against Qdrant
generate()   — writes the answer; if chunks were retrieved, cites them by
                document title + page number
```

- **Domain question** ("What are the core principles for financial market
  infrastructures?") → routed to `retrieve`, answered from the actual PDFs, with
  citations.
- **General knowledge / small talk** ("What is 15% of 200?", "Hi, how are you?") →
  routed to `direct`, answered without touching the vector DB, no citations.
- **Follow-up question** ("Which of those principles relates to operational risk?") →
  conversation history is threaded through every turn, so the agent can resolve "those"
  and "that" from earlier in the same session. If the follow-up asks for a detail the
  earlier answer didn't cover, it is routed to `retrieve` with a rewritten query (e.g.
  "Which PFMI principle covers operational risk?") so the documents are searched again.

`tests/test_queries.py` runs 12 such questions in one shared conversation — 5 that must
retrieve, 4 general-knowledge questions that must not, 1 deliberately tricky edge case,
and 2 follow-ups that only work if conversation memory is wired correctly — as a single
scripted demonstration of every requirement above.

## 4. End-to-end architecture

```mermaid
flowchart TB
    subgraph OFFLINE["OFFLINE — run once (python -m rag.ingest)"]
        direction TB
        PDF["data/*.pdf"] --> EXTRACT["Extract text per page<br/>(pdfplumber)"]
        EXTRACT --> CHUNK["Chunk<br/>1500 chars, 200 overlap"]
        CHUNK --> EMBED_ING["Embed each chunk<br/>(rag/embedding.py)"]
        EMBED_ING --> UPSERT["Upsert with stable ids<br/>{id, vector, text, source, page}"]
    end

    subgraph BUILD["BUILD — docker build  (or docker compose up --build)"]
        direction TB
        STAGE1["Stage 1: node:22-slim<br/>npm ci + npm run build<br/>→ frontend/dist"]
        STAGE2["Stage 2: python:3.12-slim<br/>pip install requirements<br/>+ api/ graph/ rag/ + frontend/dist"]
        STAGE1 -->|"copy only the built website"| STAGE2
    end

    BROWSER["Browser<br/>http://localhost:8000"]
    ENV[".env<br/>keys passed in via<br/>--env-file at docker run,<br/>never stored in the image"]

    subgraph CONTAINER["DOCKER CONTAINER — meridianai-app (-p 8000:8000)"]
        direction TB
        API["FastAPI + uvicorn<br/>(api/server.py)"]
        STATIC["Built React UI<br/>(frontend/dist)"]
        subgraph AGENT["LangGraph agent (graph/)"]
            direction TB
            ROUTE{{"route()<br/>LLM decides +<br/>rewrites search query"}}
            ROUTE -->|retrieve| RETRIEVE["retrieve()<br/>top-8 cosine search"]
            ROUTE -->|direct| SKIP["skip retrieval"]
            RETRIEVE --> GENERATE["generate()<br/>LLM writes the answer,<br/>attaches citations if retrieved"]
            SKIP --> GENERATE
        end
        API -->|"GET /"| STATIC
        API -->|"POST /api/chat"| ROUTE
    end

    UPSERT --> QDRANT[("Qdrant Cloud<br/>vector database")]
    LLM[("LLM + embedding API<br/>(OpenAI-compatible)")]

    STAGE2 -->|"docker run / docker compose up"| CONTAINER
    ENV -.-> CONTAINER
    BROWSER -->|"website + API calls"| API
    RETRIEVE -.-> QDRANT
    AGENT -.-> LLM

    style OFFLINE fill:#0f1420,stroke:#324158,color:#e5e9f2
    style BUILD fill:#0f1420,stroke:#324158,color:#e5e9f2
    style CONTAINER fill:#0b1a24,stroke:#2496ed,color:#e5e9f2
    style AGENT fill:#131a28,stroke:#324158,color:#e5e9f2
    style QDRANT fill:#131a28,stroke:#2dd4bf,color:#e5e9f2
    style LLM fill:#131a28,stroke:#2dd4bf,color:#e5e9f2
    style ROUTE fill:#182031,stroke:#6366f1,color:#e5e9f2
```

How to read it:

- **OFFLINE** — ingestion runs once (outside Docker) and fills Qdrant Cloud with the
  embedded chunks.
- **BUILD** — `docker build` uses Node only to compile the React UI into static files,
  then copies just those files into a slim Python image together with the backend code.
  `docker compose up --build` does the same, using the same `Dockerfile`.
- **DOCKER CONTAINER** — one process (FastAPI) serves both the website (`GET /`) and the
  agent's API (`POST /api/chat`) on port 8000. Your API keys come from `.env` when the
  container starts.
- **External services** — Qdrant Cloud and the LLM/embedding API stay outside the
  container; the agent reaches them over the internet.
- Not shown: the **CLI** (`main.py`, `tests/test_queries.py`) runs the same agent
  directly with Python, without Docker, FastAPI, or the web UI.
- For local development without Docker, the React UI is served separately by Vite on
  port 5173 instead (Setup 7.4, Option B).

The compiled LangGraph state machine itself (generated by
`scripts/generate_graph_image.py`):

![LangGraph agent graph](images/graph.png)

## 5. Screenshots

| Login | Retrieval route (with citations) |
|---|---|
| ![Login screen](images/01.png) | ![Retrieve route example](images/02.png) |

| Direct route vs. retrieve route, same conversation |
|---|
| ![Direct and retrieve routes side by side](images/04.png) |

Each answer shows a live, vertical trace of the agent's decision (question received →
routed → retrieved/skipped → answer generated), plus the tokens used and response time,
colored teal for `retrieve` and indigo for `direct`.

## 6. Repository structure

```
AgRAGSystem/
├── data/                      Source PDFs + manifest.json (title/publisher per file,
│                              used to build readable citations)
├── rag/
│   ├── ingest.py              Ingestion pipeline: load → chunk → embed → upsert
│   ├── embedding.py           Embedding client for the OpenAI-compatible API (batched)
│   ├── chat_model.py          Chat completion client (+ retries, token counting)
│   └── vector_store.py        Qdrant client wrapper (create/upsert/query)
├── graph/
│   ├── state.py                Shared GraphState passed between nodes
│   ├── node.py                 route() / retrieve() / generate() node logic
│   └── graph.py                Wires the nodes into a LangGraph StateGraph
├── api/
│   └── server.py               FastAPI app: /api/login, /api/chat, /api/health
│                               (+ serves the built UI from frontend/dist, if present)
├── frontend/                   React + Vite + Tailwind chat UI
│   └── src/
│       ├── pages/               Login.jsx, Chat.jsx
│       ├── components/          MessageBubble.jsx, pipeline/InlineTrace.jsx, Logo.jsx
│       └── lib/api.js           Fetch wrapper calling the FastAPI backend
├── tests/
│   ├── test_connection.py      Smoke test for the embedding/chat clients
│   └── test_queries.py         Scripted 12-question demo (routing + citations + memory)
├── scripts/
│   └── generate_graph_image.py Renders images/graph.png from the compiled graph
├── images/                     Screenshots + graph diagram used in this README
├── main.py                     Interactive CLI entry point (no UI needed)
├── Dockerfile                  Two-stage build: Node builds the UI, Python runs the app
├── docker-compose.yaml         Run settings (port, .env, name, restart) for docker compose
├── .dockerignore               Files kept out of the Docker build (.env, .venv, node_modules…)
├── requirements.txt
├── .env.example
└── README.md
```

## 7. Setup

### Prerequisites

- Python 3.10+
- Node.js 20.19+ or 22+ (for the frontend; Vite 8 needs a recent Node)
- A Qdrant instance — the free tier of [Qdrant Cloud](https://cloud.qdrant.io/) works
  fine, or run one locally with `docker run -p 6333:6333 qdrant/qdrant`. Free-tier
  clusters are suspended after a period of inactivity; resume yours from the Qdrant Cloud
  console if the app can't connect.
- An API key for an OpenAI-compatible chat + embedding endpoint — any OpenAI-compatible
  provider or router works; put its base URL in `EURI_BASE_URL`
- Optional: [Docker Desktop](https://www.docker.com/products/docker-desktop/), to run the
  web app as a container (7.6, or 7.7 with Docker Compose, which is included in Docker
  Desktop) — then Python and Node are only needed for ingestion

### 7.1 Clone and configure

```bash
git clone https://github.com/saurabhkamal/AgenticRAGSystem-FinRegs.git
cd AgenticRAGSystem-FinRegs
cp .env.example .env
```

Fill in `.env`:

```ini
EURI_EMBED_MODEL=<your embedding model name>
CHAT_MODEL=<your chat model name>
EURI_BASE_URL=<your OpenAI-compatible router base URL>
EURI_API_KEY=<your API key>
QDRANT_URL=<your Qdrant cluster URL>
QDRANT_API_KEY=<your Qdrant API key>
QDRANT_COLLECTION=<a name for the collection, e.g. finregs_docs>

# demo login for the React frontend
DEMO_USER=demo
DEMO_PASSWORD=demo1234
```

Write each line as `KEY=value` — no spaces around `=`, no quotes, no trailing spaces.
Python tolerates those, but Docker's `--env-file` (7.6) reads every character literally.

### 7.2 Python environment

```bash
python -m venv .venv
.venv\Scripts\activate        # Windows
source .venv/bin/activate     # macOS/Linux

pip install -r requirements.txt
```

### 7.3 Ingest the documents (run once)

Populates Qdrant with embedded chunks from every PDF in `data/`:

```bash
python -m rag.ingest
```

Re-running it is safe: each chunk has a stable id (file + page + position), so existing
chunks are overwritten rather than duplicated. After removing or replacing a PDF, use
`python -m rag.ingest --reset` to delete the collection and rebuild it from scratch.

### 7.4 Run it

**Option A — command line, no UI:**

```bash
python main.py
```

or run the scripted 12-question demonstration:

```bash
python -m tests.test_queries
```

**Option B — full web app:**

```bash
# terminal 1 — backend API
uvicorn api.server:app --reload

# terminal 2 — frontend
cd frontend
npm install
npm run dev
```

Open `http://localhost:5173`, sign in with the demo credentials shown on the login
screen (`demo` / `demo1234` by default — configurable via `.env`), and start asking
questions. The sidebar includes 10 ready-made sample queries covering both routing
paths.

### 7.5 Regenerating the graph diagram (optional)

If you change `graph/graph.py`, refresh `images/graph.png`:

```bash
python -m scripts.generate_graph_image
```

### 7.6 Run with Docker

Runs the whole web app — API and UI — as one container on `http://localhost:8000`.
Do steps 7.1 and 7.3 first (the container uses `.env` and expects Qdrant to be
populated already). Make sure Docker Desktop is running, and run every command below
from the **project root** (the folder containing `Dockerfile` and `.env`).

**1. Build the image**

```bash
docker build -t meridianai .
docker images meridianai
```

**2. Run the container**

```bash
docker run -d --name meridianai-app -p 8000:8000 --env-file .env meridianai
docker ps
docker logs meridianai-app
```

The logs should end with `Uvicorn running on http://0.0.0.0:8000`. If port 8000 is
already in use, stop any locally running `uvicorn` first.

**3. Open it in the browser**

Go to `http://localhost:8000` (not 5173 — there is no Vite server in the container) and
sign in with `demo` / `demo1234`. Each question appears in `docker logs meridianai-app`
as `POST /api/chat … 200 OK`.

**4. Stop and restart**

```bash
docker stop meridianai-app      # stop it — the container is kept, not deleted
docker ps -a                    # shows it as "Exited (0)"
docker start meridianai-app     # start the same container again, same settings
docker restart meridianai-app   # or: stop + start in one step
```

**5. After changing code or `.env`**

- **Code changed** → rebuild the image, then replace the container:
  ```bash
  docker build -t meridianai .
  docker rm -f meridianai-app
  docker run -d --name meridianai-app -p 8000:8000 --env-file .env meridianai
  ```
- **`.env` changed** → no rebuild needed, but the container must be re-created
  (`docker rm -f` + `docker run`, as above). `--env-file` is read only when a container
  is created, so `docker restart` keeps the old values.

#### What each command means

| Command / flag | Meaning |
|---|---|
| `docker build` | Build an image by following the steps in the `Dockerfile` |
| `-t meridianai` | Name ("tag") the image, so later commands can refer to it |
| `.` | Build context: the current folder — where the `Dockerfile` is, and the only files Docker may copy (minus `.dockerignore`) |
| `docker images meridianai` | List the image and its size |
| `docker run` | Create a new container from an image and start it |
| `-d` | Detached: run in the background, keeping the terminal free |
| `--name meridianai-app` | Name the container (the image is `meridianai`; this running copy is `meridianai-app`) |
| `-p 8000:8000` | Port mapping, `your PC's port : container's port` — makes the site reachable from the browser |
| `--env-file .env` | Pass the keys from `.env` into the container at start-up; they are never stored in the image |
| `docker ps` / `docker ps -a` | List running containers / all containers, including stopped ones |
| `docker logs meridianai-app` | Show what the app inside the container has printed |
| `docker stop` / `start` / `restart` | Stop the container / start it again / both in one step |
| `docker rm -f meridianai-app` | Delete the container (`-f` stops it first if running); the image is kept |

#### How the Dockerfile works

It is a **multi-stage build**:

1. **Stage 1 (`node:22-slim`)** installs the frontend packages (`npm ci`) and builds the
   React app into static files in `frontend/dist` (`npm run build`).
2. **Stage 2 (`python:3.12-slim`)** starts fresh, installs `requirements.txt`, copies
   `api/`, `graph/`, `rag/` and `data/manifest.json`, and takes **only** `frontend/dist`
   from stage 1 — Node and `node_modules` are left behind, keeping the image small.
3. On start, it runs `uvicorn api.server:app --host 0.0.0.0 --port 8000`.
   `--host 0.0.0.0` is essential: it accepts connections from outside the container
   (the default, `127.0.0.1`, would only accept connections from inside it).

`.dockerignore` keeps `.env`, `.venv`, `node_modules`, `.git` and other local files out
of the build, so API keys never end up inside the image.

#### Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `open .env: The system cannot find the file specified` | Command run from a subfolder (e.g. `frontend/`) | `cd` back to the project root |
| `Request failed (500)`, and `docker logs` shows a URL containing `%20` | A trailing space in a `.env` value (`%20` is a space) | Remove it, then `docker rm -f` + `docker run` |
| Values with quotes or `KEY = value` don't work in the container | `--env-file` reads lines literally | Use plain `KEY=value` lines |
| `port is already allocated` | Something else (e.g. local `uvicorn`) is using port 8000 | Stop it, or map another port: `-p 8080:8000` and open `http://localhost:8080` |
| `Conflict. The container name "/meridianai-app" is already in use` | `docker run` used when the container already exists | `docker start meridianai-app`, or `docker rm -f` it first |
| "Failed to fetch" on the login page in **local dev** (7.4 B) | Vite moved to port 5174 because 5173 was taken; the API only allows 5173 | Free port 5173 and restart `npm run dev` |

### 7.7 Run with Docker Compose

Docker Compose does the same as 7.6, but the run settings live in a file —
`docker-compose.yaml` — instead of being typed as flags every time. The `Dockerfile` is
unchanged: it still describes **how to build** the image, while `docker-compose.yaml`
describes **how to run** it.

```yaml
services:
  app:
    build: .
    image: meridianai
    container_name: meridianai-app
    ports:
      - "8000:8000"
    env_file:
      - .env
    restart: unless-stopped
```

| Line | Meaning | Same as (7.6) |
|---|---|---|
| `services:` | The containers this app needs (here: one) | — |
| `app:` | The service's name inside Compose, used in commands like `docker compose logs app` | — |
| `build: .` | Build the image from the `Dockerfile` in this folder | the `.` in `docker build -t meridianai .` |
| `image: meridianai` | Name of the built image | `-t meridianai` |
| `container_name: meridianai-app` | Name of the container | `--name meridianai-app` |
| `ports: - "8000:8000"` | Port mapping, PC port : container port | `-p 8000:8000` |
| `env_file: - .env` | Pass the keys from `.env` into the container | `--env-file .env` |
| `restart: unless-stopped` | Start the app again automatically if it crashes or Docker restarts — unless you stopped it yourself | `--restart unless-stopped` |

YAML is strict about indentation: use spaces, never tabs.

> If a container named `meridianai-app` already exists from 7.6, remove it first with
> `docker rm -f meridianai-app` — Compose can't reuse a container it didn't create.

**1. Check the file**

```bash
docker compose config --quiet
```

Prints nothing if the file is valid, or an error if not. (Without `--quiet` it prints
the full resolved settings — **including your real keys from `.env`**, so don't run it
while recording or screen-sharing.)

**2. Build and start**

```bash
docker compose up -d --build
```

Builds the image from the `Dockerfile` (fast after the first time, thanks to Docker's
cache), then creates and starts the container in the background. Compose also creates a
small private network for the project (e.g. `agragsystem_default`), which matters only
once there are several containers that need to talk to each other.

**3. Check it and open the browser**

```bash
docker compose ps
docker compose logs app
```

`ps` should show `meridianai-app` as **Up** on `0.0.0.0:8000->8000`; the logs should end
with `Uvicorn running on http://0.0.0.0:8000`. Then open `http://localhost:8000`.

**4. Stop, start, remove**

```bash
docker compose stop       # stop the container — kept, not deleted
docker compose start      # start it again, same settings
docker compose restart    # stop + start in one step
docker compose down       # stop AND remove the container and network (image is kept)
```

#### When to use which command

| Situation | Plain Docker (7.6) | Docker Compose (7.7) |
|---|---|---|
| First time: build and start | `docker build -t meridianai .` then `docker run -d --name meridianai-app -p 8000:8000 --env-file .env meridianai` | `docker compose up -d --build` |
| Is it running? | `docker ps` (`docker ps -a` includes stopped) | `docker compose ps` (`-a` includes stopped) |
| See the app's output / errors | `docker logs meridianai-app` (`-f` to follow live) | `docker compose logs app` (`-f` to follow live) |
| Pause it for now, resume later | `docker stop` … then `docker start meridianai-app` | `docker compose stop` … then `docker compose start` |
| Quick restart (e.g. it got stuck) | `docker restart meridianai-app` | `docker compose restart` |
| You changed **code** (or the `Dockerfile`) | `docker build -t meridianai .` + `docker rm -f meridianai-app` + `docker run …` | `docker compose up -d --build` |
| You changed **`.env`** | `docker rm -f meridianai-app` + `docker run …` | `docker compose up -d` (Compose sees the new settings and re-creates the container) |
| You changed **`docker-compose.yaml`** | — | `docker compose up -d` |
| Done for good: remove the container | `docker rm -f meridianai-app` | `docker compose down` |
| Also remove the image | `docker rmi meridianai` | `docker compose down --rmi all` |

Two rules worth remembering:

- **`restart` never picks up changes.** It restarts the existing container with its
  original settings. After changing `.env`, code, or the compose file, use
  `docker compose up -d` (adding `--build` if code changed).
- **Pick one way and stick to it.** Use either plain `docker run` (7.6) or Compose (7.7)
  for this container, not both — they would fight over the name `meridianai-app` and
  port 8000.

#### Compose troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `Conflict. The container name "/meridianai-app" is already in use` | The container was created earlier with `docker run` (7.6) | `docker rm -f meridianai-app`, then `docker compose up -d` |
| `yaml: line N: found character that cannot start any token` | A tab, or wrong indentation, in `docker-compose.yaml` | Indent with spaces only, aligned as shown above |
| `no configuration file provided: not found` | Command run outside the project root | `cd` to the folder containing `docker-compose.yaml` |
| `.env` changes don't take effect | `docker compose restart` was used | `docker compose up -d` |

## 8. Tech stack

| Layer | Tech |
|---|---|
| Orchestration | LangGraph |
| Vector database | Qdrant |
| LLM / embeddings | OpenAI-compatible chat + embedding API |
| PDF parsing | pdfplumber |
| Backend API | FastAPI |
| Frontend | React, Vite, Tailwind CSS |
| Containerization | Docker (multi-stage build: Node 22 → Python 3.12), Docker Compose |

## 9. Notes for anyone extending this

- Chunking is currently fixed-size character chunking (`CHUNK_SIZE`/`CHUNK_OVERLAP` in
  `rag/ingest.py`) — no semantic chunking or overlap-aware sentence boundaries; a good
  first improvement if extending this project.
- `data/manifest.json` maps raw PDF filenames to a clean citation title/publisher — add
  an entry here whenever you drop a new PDF into `data/`, then re-run `rag.ingest`.
- The agent's routing decision is a single LLM call that replies either `direct` or
  `retrieve: <standalone search query>`; if the model returns anything unexpected,
  `graph/node.py` defaults to `retrieve` with the original question (safer to over-fetch
  than to silently hallucinate on a regulatory question).
- The FastAPI layer is intentionally stateless per request — the full conversation
  history is sent by the client on every call (see `frontend/src/pages/Chat.jsx`), the
  same pattern `main.py` and `tests/test_queries.py` use.
- `frontend/src/lib/api.js` calls the API at `http://localhost:8000` in development
  (`npm run dev`, where Vite serves the UI on 5173) and at the page's own address in the
  built version (`npm run build`, used by Docker, where FastAPI serves both).
- `api/server.py` serves `frontend/dist` only if that folder exists, and mounts it after
  the `/api` routes so they always take priority; local development is unaffected.
- CORS in `api/server.py` allows only `http://localhost:5173` (the Vite dev server). The
  Docker setup doesn't need CORS at all, since the UI and API share one origin.

---

## Links

- **GitHub repository:** https://github.com/saurabhkamal/AgenticRAGSystem-FinRegs
- **YouTube walkthrough:** _coming soon_
- **Connect on LinkedIn:** https://www.linkedin.com/in/saurabh-kamal/
