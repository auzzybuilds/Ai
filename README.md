# Ai — AI chat API with streaming, history and a web UI

[![CI](https://github.com/verkstaddev/Ai/actions/workflows/ci.yml/badge.svg)](https://github.com/verkstaddev/Ai/actions/workflows/ci.yml)
![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-blue.svg)

**A small, production-shaped AI chat service built with FastAPI.** It exposes a JSON chat API and a Server-Sent Events streaming endpoint, keeps multi-turn history on the client, ships a built-in web chat UI and a command-line client, and runs fully in mock mode with no API key. Set `OPENAI_API_KEY` to switch to a real model.

**Live static demo:** <https://verkstaddev.github.io/Ai/> (API features need the local server; the Pages site is a static demo page).

## Features

- `POST /api/chat` returns a single JSON reply and accepts optional multi-turn `history`.
- `POST /api/chat/stream` streams the reply as Server-Sent Events and is used by the built-in web UI.
- **Mock mode by default** — echoes messages, tracks history and recalls simple facts (ask "what's my name?" after saying "My name is Alex") without any API key or network call.
- **OpenAI mode** — install the optional `openai` extra and set `OPENAI_API_KEY`; the same endpoints then call the model.
- Built-in chat UI at `/`, interactive API docs at `/docs`, health check at `/health`, runtime status at `/api/status`.
- Command-line client `ai-chat` with plain and streaming modes.
- Dockerfile and Compose file; tests, lint and Docker build in GitHub Actions.

## Quick start

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements-dev.txt
pip install -e .

# Run the API (development)
uvicorn ai_app.main:app --reload --host 0.0.0.0 --port 8000
```

Open <http://localhost:8000> for the chat UI or <http://localhost:8000/docs> for the API explorer.

With Docker:

```bash
docker compose up --build
# or
make docker-up
```

## API

| Endpoint | Method | Description |
| --- | --- | --- |
| `/health` | GET | Health check |
| `/api/status` | GET | Runtime mode (`mock` or `openai`) and model name |
| `/api/chat` | POST | Send a message and optional conversation history |
| `/api/chat/stream` | POST | Stream a reply as Server-Sent Events (used by the web UI) |

```bash
curl -s -X POST http://localhost:8000/api/chat \
  -H 'Content-Type: application/json' \
  -d '{"message":"Hello, Ai!"}'

# Multi-turn example
curl -s -X POST http://localhost:8000/api/chat \
  -H 'Content-Type: application/json' \
  -d '{"message":"Follow up","history":[{"role":"user","content":"Hi"},{"role":"assistant","content":"Hello!"}]}'

# Streaming (Server-Sent Events)
curl -N -X POST http://localhost:8000/api/chat/stream \
  -H 'Content-Type: application/json' \
  -d '{"message":"Type this out token by token"}'
```

Copy `.env.example` to `.env` for local configuration.

### Mock mode (default)

No API key is required. Mock mode echoes your messages, tracks multi-turn history, and can recall simple facts (e.g. ask "what's my name?" after saying "My name is Alex").

Force mock mode even when an API key is present:

```bash
MOCK_MODE=true make dev
```

To use OpenAI instead, set `OPENAI_API_KEY` and install the optional client:

```bash
pip install -e ".[openai]"
export OPENAI_API_KEY=sk-...
```

## CLI

After `pip install -e .`, use the `ai-chat` command:

```bash
ai-chat "Hello from the terminal"
ai-chat --stream "Type this out token by token"
ai-chat --url http://localhost:8000 "Custom base URL"
```

## Architecture

```mermaid
flowchart LR
    UI["web chat UI<br/>(static HTML/CSS/JS)"] --> API["FastAPI app"]
    CLI["ai-chat CLI"] --> API
    API -->|"POST /api/chat"| SVC["chat service<br/>history + reply"]
    API -->|"POST /api/chat/stream (SSE)"| SVC
    SVC --> MOCK["mock provider<br/>no key needed"]
    SVC --> OAI["OpenAI provider<br/>optional extra + API key"]
    API --> HEALTH["/health · /api/status"]
```

- The FastAPI app in `src/ai_app/` validates requests, selects the provider from environment settings, and serves the static UI.
- Mock mode and OpenAI mode share the same response shape, so switching providers needs no client changes.
- History is passed by the client on each request; the server keeps no conversation state, which makes it easy to run behind a load balancer or scale horizontally.

## Development and tests

```bash
make lint      # ruff
make test      # pytest
make dev       # API with auto-reload on port 8000
```

Or directly:

```bash
source .venv/bin/activate
ruff check .
pytest
```

CI runs `ruff`, `pytest`, and `docker build` on every push and pull request to `main` (`.github/workflows/ci.yml`).

## Tradeoffs and limits

- **Stateless history** keeps the API simple and scalable, but means the caller is responsible for sending history and truncating it to fit a model context window.
- **Mock mode is intentionally simple** — it is for local development, demos and tests. It is not an attempt at a local language model.
- **No login or rate limiting** — this is a starter chat service, not a multi-tenant product. Put it behind an authenticating gateway before exposing it publicly.
- **No streaming persistence** — replies are generated per request; there is no conversation storage.

## License

MIT © 2026 Auzzy. See [LICENSE](LICENSE).
