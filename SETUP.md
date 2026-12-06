# SETUP: VenturesLab

These are the tested steps to go from a fresh clone to a running API and UI.

## A. Prerequisites

| Requirement | Version / notes |
|---|---|
| macOS or Linux | Tested on macOS (Apple Silicon). CI runs on Ubuntu |
| git, make | Preinstalled on macOS (Xcode Command Line Tools: `xcode-select --install`) |
| Python | **3.11 or 3.12** (CI uses 3.11; this guide was tested with 3.12.13). `brew install python@3.12` |
| LLM key | `GROQ_API_KEY` (https://console.groq.com/keys) and/or `OPENROUTER_API_KEY` (https://openrouter.ai/keys) to run real analyses |
| Optional | Docker Desktop (full observability stack). A Slack app (bot), Qdrant, Supabase |

## B. Fresh clone

```bash
git clone https://github.com/AshmitCajla/VenturesLab.git
cd VenturesLab
```

Branches:

| Branch | Contents |
|---|---|
| `main` | Released code |
| `v3-analyst-teammate` | Analyst-teammate work |
| `phase1-injection-defenses` | Prompt-injection defences and red-team harness (not yet merged) |

## C. Installation

```bash
make install-locked PY=python3.12     # .venv with the exact tested versions + pre-commit hook
# or: make install PY=python3.12      # latest versions allowed by backend/requirements-dev.txt + frontend/requirements.txt
```

## D. Configuration

```bash
cp backend/.env.example backend/.env
```

Then edit `backend/.env`. It is git-ignored, so never commit it.

| Variable | Required | Purpose / where to get it |
|---|---|---|
| `GROQ_API_KEY` | one LLM key needed for real runs | Groq console |
| `OPENROUTER_API_KEY` | recommended | Fallback provider and the free vision model (deck images) |
| `LLM_PROVIDER` | no | `groq` (default) or `openrouter` |
| `API_KEYS` | **yes for public deployments** | Comma-separated keys clients must send |
| `QDRANT_URL` / `QDRANT_API_KEY` | no | Persistent vector store (default: in-memory) |
| `SUPABASE_URL` / `SUPABASE_KEY` | no | Copy of finished analyses |
| `SLACK_BOT_TOKEN`, `SLACK_APP_TOKEN`, `SLACK_OPS_CHANNEL`, `SLACK_DIGEST_CHANNEL` | no | Slack bot; see `docs/slack-and-mcp.md` |
| `DB_PATH`, `LOG_DIR` | no | Default `./data/ventureslab.db` and `./data/logs`, relative to `backend/` |

`backend/.env.example` explains every other option. Without any LLM key the API still starts, and `/health` reports `"llm_providers": []`.

The UI reads `BACKEND_URL` (default `http://localhost:8000`) from the environment or `frontend/.streamlit/secrets.toml`.

## E. Database and infrastructure

- **SQLite** is created automatically at `backend/data/ventureslab.db` on first start. It holds runs, feedback, cache, memory and incidents. There is no migration step.
- **Vector store:** in-memory unless `QDRANT_URL` is set.
- **Full stack (optional, Docker):** `docker compose up --build` starts the API, UI, Prometheus, Alertmanager, Grafana and Jaeger. Data persists in the `ventureslab-data` Docker volume. *This path was not exercised in the Dec 2026 verification (Docker daemon not running); it is what CI builds.*

## G. Verification

```bash
make verify
```

`make verify` is lint + 87 offline tests + quality gate + fake-model evaluation; no keys needed. Expected output includes:

- `All checks passed!` and `92 files already formatted` (ruff)
- `87 passed`
- `**No regressions.**` (quality gate)
- Evaluation tables with 100% rows (fake models)

Then run:

```bash
make api            # terminal 1
curl -s localhost:8000/health
# {"status":"ok","llm_providers":[...],"vector_store":"InMemoryStore","active_runs":0,"chaos":null}
make ui             # terminal 2 -> http://localhost:8501 shows "Evaluate a startup in a few minutes"
```
