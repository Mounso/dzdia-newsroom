# Security

> **Project closed in December 2026.** This page is kept as it was on 2026-11-16. Wherever it says "planned" or "later", read "never built"; the stack was never deployed. See the [README](../../README.md).

This document describes what the system protects, from whom, and how. It covers the code that exists today and states the constraints that planned modules must respect. Gaps found during review are listed at the end with their tracking id from the [design review](../reviews/2026-10-28-design-review.md).

## Assets

| Asset | Why it matters |
|---|---|
| Telegram bot token | Full control of the bot: read updates, send messages as Dzdia, change the webhook. |
| Webhook secret | Lets a caller inject fake updates into the queue. |
| Database (`jobs` today) | Holds journalists' messages and Telegram profile data from the raw update. |
| LLM API keys | Billing and quota. |
| WordPress application password (planned) | Can create drafts on dzdia.com. |
| Editorial integrity (planned) | A published hallucination or an injected instruction damages the media's credibility. |

## Trust boundaries

```mermaid
flowchart LR
    subgraph internet["Internet (untrusted)"]
        anyone["Any HTTP client"]
        tg["Telegram"]
        content["Web pages, social posts,<br/>transcripts (planned)"]
    end
    subgraph edge["Edge"]
        caddy["caddy: TLS, 2 routes, 1 MB limit"]
    end
    subgraph app["Application (trusted code)"]
        api["api: secret check, allowlist"]
        worker["worker"]
    end
    subgraph data["Data (loopback only)"]
        pg[("postgres")]
    end

    anyone -- "HTTPS" --> caddy
    tg -- "HTTPS + secret header" --> caddy
    caddy -- "/webhooks/telegram, /health" --> api
    api --> pg
    worker --> pg
    worker -- "token over HTTPS" --> tg
    content -. "fetched, delimited,<br/>never triggers writes" .-> worker
```

Three boundaries matter:

1. **Internet to edge.** Only Caddy listens publicly (ports 80 and 443). It forwards two paths and answers 404 to everything else. The API and Postgres ports are bound to `127.0.0.1`.
2. **Edge to application.** A request reaches the queue only with the right secret header, from an allowlisted user, in an allowed chat.
3. **Content to model (planned).** Text fetched from the web or transcribed from media is data, not instructions. It is delimited in prompts and the model that reads it has no write tool.

## Threats and mitigations

| Threat | Mitigation | Where |
|---|---|---|
| Forged webhook calls | `X-Telegram-Bot-Api-Secret-Token` compared in constant time (`hmac.compare_digest`); 401 on mismatch. Secret of 32 to 256 characters, validated at startup. | `api/webhook.py`, `config.py` |
| Unauthorized users consuming quota or reaching tools | Allowlist of Telegram user ids, **fail closed** (empty list refuses everyone). In groups, the sender must be listed **and** the group must be the team group. Refusals are logged with ids, without message text. | `api/webhook.py`, [ADR-0005](../adr/0005-telegram-ingress.md) |
| Replay of a legitimate update | Unique `dedup_key` per `update_id`; a replay creates no job. | `db/repository.py` |
| Bot token leak through the API | The API process never receives the token: settings are split per process and compose passes each service only its variables. | `config.py`, `docker-compose.yml`, [ADR-0006](../adr/0006-docker-image-and-compose.md) |
| Model key leak through the API | Only the worker receives `GEMINI_API_KEY`; the API holds neither the bot token nor the model key. The worker refuses to start without the key. | `config.py`, `docker-compose.yml`, [ADR-0019](../adr/0019-lightest-wiring-of-the-slice.md) |
| Token leak through logs or errors | Token redacted from error messages; `httpx`/`httpcore` request logs (which contain the Bot API URL) raised to WARNING; `jobs.last_error` built from redacted messages. | `channels/telegram.py`, `logging_setup.py` |
| Personal data in logs or errors | Logs carry ids, never message text. Payload validation errors are reduced to an error count before reaching `last_error`. The job log line of the draft handler carries the host of a link, never its path or query, the message text or the draft; an error kept in `last_error` is the error type and its short message. | `worker/handlers.py`, `logging_setup.py`, [ADR-0019](../adr/0019-lightest-wiring-of-the-slice.md) |
| Third-party and pasted text kept in the database | A dossier stores only the extracted text of its sources, never HTML, drafts or articles. It is deleted 48 hours after its last activity, and the payload of a finished message job, which holds the message text, is emptied after 48 hours. A background task of the worker runs both purges every hour; an expired dossier is also deleted when it is read. | `db/dossiers.py`, `worker/retention.py`, [ADR-0020](../adr/0020-source-dossier-in-private-chat.md) |
| Secrets baked into images | `.dockerignore` is an allowlist: only `pyproject.toml`, `uv.lock`, `README.md` and `src/` enter the build context. | `.dockerignore` |
| Container escape impact | Runtime image without build tools, running as non-root user `app` (uid 10001). | `Dockerfile` |
| Oversized or abusive requests | Caddy refuses bodies above 1 MB; interactive API docs and OpenAPI schema are disabled. | `Caddyfile`, `api/app.py` |
| Markup injection from model output (v1 bug #7) | Messages are sent without `parse_mode`: text is never interpreted as Markdown or HTML. | `channels/telegram.py` |
| SSH compromise of the VM | ed25519 keys only, no password, no root login, `AllowUsers ubuntu deploy`; automatic security updates with reboot. Port 22 stays public (accepted risk, [ADR-0007](../adr/0007-production-host-on-oracle-cloud.md)). | `deploy/bootstrap.sh` |
| Internal ports reachable from the Internet | Two firewall layers (Oracle security list, host `iptables`: 22, 80, 443). Docker-published ports skip the host firewall, so `api` and `postgres` bind to `127.0.0.1`, enforced by a guard test. | `docker-compose.yml`, `tests/test_deploy_guards.py` |
| Data loss (host failure, mistake, attacker on the VM) | Daily `pg_dump`, checked by a restore before upload, stored off the VM in an Object Storage bucket the VM can only add to (no overwrite or delete, 7-day retention lock). Monthly restore drill from the workstation. | `deploy/backup.sh`, [runbook](../operations/runbook.md#backups-and-restore) |
| Backup disclosure | Encrypted with `age` on the VM; only the public key is there, the private key stays offline. | `deploy/backup.sh` |
| Theft of storage credentials | None stored: the VM authenticates as an instance principal (dynamic group), with an add-only policy on one bucket. | Oracle IAM, compose `rclone` |
| Prompt injection from external content (planned) | Delimit untrusted content; injection detection is only a logged signal; the real control is that no model reading untrusted content can call a write tool, and every write requires a persisted `APPROVED` state. | Planned: `guardrails/`, `domain/workflow.py` |
| SSRF through user-supplied links | A guard under the HTTP client resolves the hostname once, checks every resolved address and connects to a checked address, so a second DNS answer cannot change the target. Only global unicast addresses pass: loopback, private, link-local (including `169.254.169.254`), multicast and the IPv6 forms that embed an IPv4 address (IPv4-mapped, NAT64, IPv4-compatible, IPv4-translated) are refused, and one refused address refuses the hostname. Ports 80 and 443 only. Redirects are followed by hand, at most 5, each hop checked; `https` to `http` is refused. HTML only, 2 MB after decompression, 15 s in total. The worker builds one guarded client for the process and every page fetch goes through it. | `guardrails/ssrf.py`, `tools/fetch_page.py`, `worker/__main__.py`, [ADR-0018](../adr/0018-guarded-fetch-and-pasted-text.md) |
| Abusive or disguised fetching of third-party sites | The bot names itself in its `User-Agent`, uses no proxy and never retries a refusal (401, 403, 429). `robots.txt` is not read for a page that a journalist asks for; automatic fetches will set their own rule. Video and social links are answered without any fetch. | `tools/fetch_page.py`, [ADR-0018](../adr/0018-guarded-fetch-and-pasted-text.md) |
| Over-privileged CMS account (planned) | Dedicated WordPress user with the Contributor role, which cannot publish; `status="draft"` forced in code as a second barrier. | Planned: `tools/wordpress.py` |

## Secrets handling

- Secrets live in `.env` on the host, outside Git (`.gitignore`) and outside images (`.dockerignore`). The production `.env`, the `age` private key and the `ubuntu` console password are also kept in Abdou's password manager; the private key is never on the VM.
- In code, secrets are `pydantic.SecretStr`: they are not printed in `repr` or validation errors, and are unwrapped only where used.
- Which service receives which variable is listed in [configuration](../operations/configuration.md).
- Rotation procedures for the webhook secret and the bot token are in the [runbook](../operations/runbook.md).

## Data protection

- **Collected:** message text and metadata from allowlisted journalists, plus the full Telegram update (`raw`), which includes profile fields such as first name and username.
- **Stored:** in the `jobs` table, in the `payload` column. There is currently no retention limit (gap R4/S3).
- **Backed up:** encrypted dumps of the whole database stay in Object Storage for up to 29 days (`weekly/`). Data deleted from the database therefore survives in backups for up to 29 days; the future retention policy (R4/S3) must state it.
- **Sent to third parties (planned):** source material and prompts to the LLM provider. Whether a free tier allows training on submitted data must be checked per provider and region before production use, as required by the product spec.
- **Planned:** audio and video files deleted after transcription; an `audit_logs` table for tool calls (tool, arguments, user, result, cost).

## Supply chain

- Python packages are locked with hashes (`uv.lock`); images are pinned by tag and digest; GitHub Actions by commit SHA. Dependabot proposes updates weekly, and a guard test fails on any unpinned reference.
- On the VM, Docker comes from Docker's apt repository, whose signing key fingerprint `bootstrap.sh` checks before trusting it.
- The CI audits every locked package for known advisories (`pip-audit`, also weekly), builds the image for amd64 and arm64, and runs with a read-only token.
- Not covered yet: scanning the OS packages of the image (Trivy or similar), and signing or attesting images (none are published).

Details and procedures: [conventions](../development/conventions.md#dependencies-and-supply-chain).

## Known gaps

| Id | Gap | Planned fix |
|---|---|---|
| R4 / S3 | Job payloads (message text, raw update) are kept forever. | Retention job and payload minimization, with an ADR. |
| S4 | `POSTGRES_PASSWORD` is interpolated into a URL and must be URL-safe. | Documented in [configuration](../operations/configuration.md). |
| S5 | The webhook route accepts any source IP (the secret is the control). | Optional: restrict to Telegram's published IP ranges in Caddy. |
| R7 | After an outage, Telegram redelivers up to 24 h of updates and the bot answers stale messages. | Ignore or flag messages older than a threshold. |
| ADR-0018 | The SSRF guard is installed through a private attribute of httpx (`_pool`). | A loopback refusal test fails if an update bypasses the guard, and the client factory refuses to start without the expected pool. |
| ADR-0018 | No automated test exercises TLS towards a pinned address with a real certificate; it was read in httpcore's code. | Observed once by hand: on the first real run (2026-11-16) the wired worker fetched an HTTPS press page through the guarded client. A test with a real certificate is still missing. |
| ADR-0018 | The 2 MB limit is counted after decompression, but one compressed read (up to 64 KiB) is expanded before it is counted: a gzip bomb can hold tens of MB in memory for a moment. | Accepted while only gzip and deflate can be decoded; a guard test fails if a brotli or zstd decoder is installed, since it would remove that bound. |
