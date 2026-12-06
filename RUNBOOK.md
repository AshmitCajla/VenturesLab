# RUNBOOK: VenturesLab

Incident-specific runbooks live in [docs/runbooks/](docs/runbooks/):

- LLM provider errors
- High latency
- Prompt injection
- Run failures
- Deck parsing failures
- Cost budget
- Web search down

This file covers day-to-day operation.

## F. Running

| What | Command | Address |
|---|---|---|
| API (dev, auto-reload) | `make api` | http://localhost:8000. Docs at `/docs`, metrics at `/metrics`, SLOs at `/slo`, MCP at `/mcp` |
| UI | `make ui` | http://localhost:8501 |
| Slack bot | Starts inside the API when `SLACK_BOT_TOKEN` + `SLACK_APP_TOKEN` are set | `make slack-check` verifies tokens and scopes |
| Full stack (Docker) | `make up` / `make down` | UI :8501, API :8000, Grafana :3000, Prometheus :9090, Alertmanager :9093, Jaeger :16686 |
| Production VM | `make prod` | HTTPS via Caddy; see `docs/deployment.md` |

## I. Using the application

1. Open the UI at http://localhost:8501. The heading is **Evaluate a startup in a few minutes**.
2. Describe a venture. Optionally add its website and/or upload a pitch deck (PDF).
3. Submit. The UI polls the API while the agents work:
   - Market and competitor research
   - Deck number checks against independent sources
   - Market sizing
   - Rubric scoring
4. Every report section lists its sources and evidence strength. You can ask follow-up questions on a finished run.
5. API users can follow the same flow at http://localhost:8000/docs (create a run, poll it, fetch the report).
6. Claude Desktop / MCP clients can use the `/mcp` endpoint (`docs/slack-and-mcp.md`).

## G. Health checks

| Check | Command | Expected |
|---|---|---|
| API | `curl -s localhost:8000/health` | `"status":"ok"` |
| UI | `curl -s localhost:8501/_stcore/health` | `ok` |
| Everything offline | `make verify` | `87 passed`, `No regressions.` |
| Live models | `make redteam` / `make chaos` | Needs real keys; costs API credits |

## H. Common failures

| Symptom | Cause | Fix |
|---|---|---|
| `/health` shows `"llm_providers": []` and runs fail | No LLM key | Set `GROQ_API_KEY` or `OPENROUTER_API_KEY` in `backend/.env` and restart |
| UI shows connection errors | API not running, or the UI points at the wrong URL | `make api`; set `BACKEND_URL` |
| `docker compose up` fails with `env file ./backend/.env not found` | `.env` not created | `cp backend/.env.example backend/.env` |
| 401 from the API | `API_KEYS` is set | Send the key, or unset `API_KEYS` for local use |
| Provider 429 / model retired | Quota exhausted or model ID changed | Switch with `LLM_PROVIDER`, or set `FAST_MODEL` / `REASONING_MODEL` (see `docs/runbooks/llm-provider-errors.md`) |
| `make verify` prints `TimeoutError: chaos: injected LLM timeout` tracebacks | Expected: the quality gate injects faults on purpose | Only the final `No regressions.` line and exit code 0 matter |
| `pre-commit` errors on commit | Formatting | `make format` |
| Python 3.13+ install errors | Untested | Use 3.11 or 3.12 |

## J. Recovery and maintenance

| Task | How |
|---|---|
| Stop | `Ctrl+C` in each terminal, or `make down` for Docker |
| Restart | `make api` / `make ui`, or `make up` |
| Update | `git pull && make install-locked && make verify` |
| Refresh pins | `make install && make verify && .venv/bin/pip freeze > requirements.lock.txt` |
| Reset dev data | Stop the API, then `rm backend/data/ventureslab.db*`. It is recreated on start. With Docker: `docker compose down -v` deletes the `ventureslab-data` volume |
| Backups | `scripts/backup.sh` (see `docs/deployment.md`) |
| Fresh machine | SETUP.md B → D. Secrets come from your password manager |
