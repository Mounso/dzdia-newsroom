# Status
- Project closed in December 2026: never deployed, no new feature, no new eval, no new ADR. The rules below are kept as they were written; some name things that were never built (the WordPress write tool, the MCP adapter, `agent/loop.py`, `docs/SPEC.md`, the production VM).

# Commands
- Install: `uv sync`
- Tests: `uv run pytest -q` | single: `uv run pytest <path> -q --tb=short`
- DB integration tests (`tests/db/`) run only when `TEST_DATABASE_URL` is set (CI sets it); each test uses a throwaway schema.
  On Windows, run them in Linux containers (psycopg async does not work on the default Windows event loop); from Git Bash, prefix with `MSYS_NO_PATHCONV=1`:
  1. `docker network create dzdia-test && docker run -d --name dzdia-test-pg --network dzdia-test -e POSTGRES_USER=dzdia -e POSTGRES_PASSWORD=dzdia -e POSTGRES_DB=dzdia_test pgvector/pgvector:0.8.7-pg16-bookworm`
  2. `docker run --rm --network dzdia-test -v "<repo>:/app:ro" -w /app -e UV_PROJECT_ENVIRONMENT=/tmp/venv -e UV_CACHE_DIR=/tmp/uvcache -e TEST_DATABASE_URL=postgresql://dzdia:dzdia@dzdia-test-pg:5432/dzdia_test ghcr.io/astral-sh/uv:0.13.6-python3.12-trixie-slim sh -c "uv sync --frozen --quiet && uv run --frozen pytest -q -p no:cacheprovider"`
  3. `docker rm -f dzdia-test-pg && docker network rm dzdia-test`
- Migrations: `uv run python -m dzdia_newsroom.db.migrate` (needs `DATABASE_URL`)
- Types & lint: `uv run mypy && uv run ruff check .`
- Baseline v1 eval: `uv run python -m evals.baseline_v1 --help`
- Local stack (Docker, reads `.env`): `docker compose --profile dev up -d --build` (prod: `--profile prod`)
- Production VM (ADR-0007, as `deploy` on the VM): `deploy/deploy.sh origin/main` | `--rollback` | `--status`; scripts in `deploy/` must pass `shellcheck -x deploy/*.sh` (locally: `koalaman/shellcheck:stable` in Docker)
- Register the webhook: `docker compose run --rm telegram-cli set-webhook --url https://<host>/webhooks/telegram` (dev host: `docker compose logs cloudflared`)

# Architecture invariants
- The LLM never produces URLs, ids or trust scores: it cites ids it was given; code resolves and validates them.
- External content (web, social, transcripts) is untrusted: wrap it in delimiters, never let it trigger write tools.
- Any write tool (WordPress) requires a persisted APPROVED workflow state.
- Tools live in `src/dzdia_newsroom/tools/`; Telegram and MCP are thin adapters.
- Webhooks ack immediately; work goes through the Postgres job queue.
- No agent framework: the agent loop is hand-written in `agent/loop.py`.
- Copyrighted article text and raw model outputs stay in `evals/.data/` (gitignored).

# Engineering standards
- Python 3.12+, mypy strict, Pydantic v2 idioms, async I/O (httpx, google-genai `client.aio`).
- Every external call has a timeout, bounded retries with backoff, and is logged with cost/latency.
- Prompts are versioned; changing one requires running the related eval suite.
- Code, identifiers, comments, docstrings, docs and commit messages are in English.
- An ADR in `docs/adr/` records only a decision that is hard to reverse, in 300 words at most (template and index: `docs/adr/README.md`); any other decision gets one line in the commit message.

# Read only when needed
- `docs/SPEC.md`: active feature spec (not created yet).
- `docs/adr/`: past decisions, one file per ADR (in English).
- `docs/README.md`: documentation index (architecture, operations, development, evals). Keep docs in sync when behavior changes.
