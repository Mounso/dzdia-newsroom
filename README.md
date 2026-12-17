# Dzdia Newsroom Engine

> **Status: measured prototype, never deployed, closed in December 2026.** It never ran in production and no journalist used it. The last code change dates from 2026-11-16. What was planned and never built is listed under [Paths not taken](#paths-not-taken).

[![ci](https://github.com/Mounso/dzdia-newsroom/actions/workflows/ci.yml/badge.svg)](https://github.com/Mounso/dzdia-newsroom/actions/workflows/ci.yml)
![Python 3.12](https://img.shields.io/badge/python-3.12-blue)
![mypy strict](https://img.shields.io/badge/mypy-strict-blue)

A Telegram bot prototype for the newsroom of [dzdia.com](https://dzdia.com), an Algerian cultural media outlet. A journalist sends links or pasted texts in a private chat; the bot fetches the pages behind an SSRF guard and writes one article draft in which every sentence cites evidence ids that code resolves, and a direct quote is kept only when code finds its words, inside quotation marks, in the source. It was meant to replace an earlier bot ("v1") that wrote articles from the words of the URL alone, and it started by measuring that flaw.

## What was measured

Share of the checkable elements of a generated article (persons, organizations, places, numbers, dates, quotes) that the source does not support, on the same 16 news articles, with the same model. Every element is labeled by hand (904 labels across the baseline and the comparison); the intervals are 95 % intervals from a bootstrap over articles.

| What the model gets | Unsupported elements | Articles with at least one |
|---|---|---|
| v1 prompt, the URL only (v1 as shipped) | 57 % [48–67 %] (72/126) | 15 of 16 |
| v1 prompt, the page text | 12.9 % [8.5–18.1 %] (33/256) | 15 of 16 |
| A plain new prompt, the page text | 0.0 % (0/227) | 0 of 16 |
| The rewrite: evidence ids, structured output, validator | 2.6 % [0.0–6.3 %] (5/194) | 3 of 16 |

- **From the URL alone, more than half of what a v1 article states is unsupported.** Given the page text, the old prompt still leaves about one element in eight unsupported.
- **The gain of the rewrite comes from its prompt, not from its architecture.** On this metric a plain prompt with the same instructions does as well as the rewrite, which has 5 unsupported elements where the plain prompt has none. The comparison was designed to be able to say so: its conclusion wording was fixed before the labels, and the labeling was blind to the arm.
- **Limits of the measure:** 16 articles from two outlets on one day, one labeler, general news and not the outlet's own cultural content. The first row was not labeled blind. Zero observed is not zero: with 0 articles of 16, up to about 17 % of articles could still contain an unsupported element.

Sources in this repository: the [baseline](docs/evals/baseline-v1.md#results), the [comparison](docs/evals/v2-comparison.md#labels-and-report-2026-11-14) and its [generated report](evals/datasets/v2_compare/report.md).

## Why it stopped

The blind comparison of 2026-11-14 showed no measured gain of the architecture over a plain prompt. The pipeline was kept for two properties the rate does not see, quotes checked by code and traceable sources ([ADR-0017](docs/adr/0017-v2-stays-the-production-path.md)). Their usefulness was to be tested in a one-week pilot with journalists. I did not run it: with no measured gain, I judged that deploying the bot was not worth pursuing. The usefulness of these two properties therefore remains untested, and I closed the project instead of adding features to it.

## Limits

- **Never used.** The only real runs are the author's own, with a development bot on a local Docker stack, on 2026-11-16: a draft took about three seconds and one model call.
- **Deployment scripts never run.** `deploy/` and the production pages of the docs were written and linted; no VM ever ran them.
- **The dossier of several sources was never measured.** Its prompt ran four times and is not frozen. The figures above are for the single-link form.
- **Many sites refuse the bot.** Five of the eleven sites tried answered 403 or 402 to the worker's container; the way out is to paste the text.
- **The team group was never tried** with a real group; its code is unit-tested only.

## Read the code in five minutes

| File | What it shows |
|---|---|
| [`src/dzdia_newsroom/worker/queue.py`](src/dzdia_newsroom/worker/queue.py) | The job worker over Postgres: leases renewed by heartbeat, fencing tokens, full-jitter retries, dead-letter state. |
| [`src/dzdia_newsroom/guardrails/ssrf.py`](src/dzdia_newsroom/guardrails/ssrf.py) | The SSRF guard, placed under the HTTP client so that DNS rebinding cannot change the target. |
| [`src/dzdia_newsroom/tools/article.py`](src/dzdia_newsroom/tools/article.py) | Article generation: structured output, evidence ids and quotes checked by code, one retry. |
| [`evals/v2/compare/report.py`](evals/v2/compare/report.py) | The comparison report: human labels only, paired bootstrap, conclusion chosen by code. |

```mermaid
flowchart LR
    tg["Telegram"] -- "webhook + secret" --> caddy["caddy<br/>TLS, 2 routes"]
    caddy --> api["api<br/>verify, allowlist, enqueue"]
    api -- "INSERT + NOTIFY" --> pg[("Postgres<br/>job queue")]
    pg -- "claim, lease, heartbeat" --> worker["worker<br/>handlers"]
    worker -- "reply" --> tg
```

The webhook acknowledges at once and all work goes through the queue. Caddy is the production entry point and never ran; locally a tunnel takes its place. No Celery, no bot framework, no agent framework. Each structural choice has an [architecture decision record](docs/adr/README.md) with the alternatives that were rejected; the full picture is in the [architecture overview](docs/architecture/overview.md).

## Run the tests

Requirements: [uv](https://docs.astral.sh/uv/).

```bash
uv sync
uv run pytest -q && uv run mypy && uv run ruff check .
```

About 1,000 tests run in under a minute with no network, no model call and no database; a few dozen more need Postgres and run in CI or in Docker ([testing](docs/development/testing.md)). mypy is strict. Running the processes or the local Docker stack: [getting started](docs/development/getting-started.md) and [deployment](docs/operations/deployment.md).

Stack: Python 3.12 (async, mypy strict, Pydantic v2) · FastAPI · psycopg 3 and raw SQL · Postgres 16 · httpx · Google Gemini · Docker Compose · Caddy · GitHub Actions · uv, ruff, pytest.

## Paths not taken

Planned at the start and never begun: audio and video transcription, search over the outlet's archive (RAG), a morning briefing of web and social news, a research agent, an approval workflow with WordPress drafts, an MCP server, tracing, an LLM judge calibrated on the human labels.

Prepared and not done: the deployment on a VM, the pilot with journalists, the evaluation of the dossier of several sources.

## How it was built

Designed and directed with an AI coding agent, Claude Code. I set the scope, chose among the options at each step, took the decisions the ADRs record, labeled the elements by hand and decided what the results allow me to claim. The agent wrote the code and the tests and drafted the documents, under those decisions. In the ADRs, "author" means the author of the decision.

Article snapshots and raw model outputs are copyrighted or derived from copyrighted text: they stay in `evals/.data/`, outside Git and outside Docker images. The pages under [`docs/`](docs/README.md) are kept as they were on 2026-11-16.

## License

The code and the documentation are under the [MIT License](LICENSE). The article titles and links in the evaluation datasets belong to their publishers and are not covered by it.
