# Documentation

> **Project closed in December 2026.** These pages are kept as they were on 2026-11-16: the stack was never deployed, and what they call "planned" was never built. Start with the [README](../README.md).

Documentation of Dzdia Newsroom Engine, organized by what you want to do. Start with the [architecture overview](architecture/overview.md) if you are new to the project.

## Understand the system

- [Architecture overview](architecture/overview.md): context, containers, request lifecycle, code organization, invariants.
- [Job queue](architecture/job-queue.md): delivery guarantees, leases, heartbeat, fencing tokens, retries, shutdown.
- [Data model](architecture/data-model.md): tables, indexes, job payloads, retention, planned tables.
- [Security](architecture/security.md): assets, trust boundaries, threats and mitigations, known gaps.

## Know why it is built this way

- [Architecture decision records](adr/README.md): one file per decision, with the alternatives that were rejected.
- [Design review, 2026-10-28](reviews/2026-10-28-design-review.md): findings, their status and the remediation plan.

## Run and operate it

- [Configuration](operations/configuration.md): every environment variable, and which service receives which secret.
- [Deployment](operations/deployment.md): local stack; production VM installation, deployment, rollback and backups.
- [Runbook](operations/runbook.md): logs, queue inspection, incidents, secret rotation.

## Develop it

- [Getting started](development/getting-started.md): setup, running the processes, repository layout.
- [Testing](development/testing.md): test layout, integration tests, CI, principles.
- [Conventions](development/conventions.md): standards, error taxonomy, how to add a job kind, a migration, a variable or an ADR.

## Evaluate it

- [Baseline v1](evals/baseline-v1.md): how the legacy bot's hallucinations are measured, and the current results.
- [v2 prompt tryout](evals/v2-tryout.md): how the v2 prompts are tried on pages outside the sample, and the rule that freezes them.
- [v2 comparison](evals/v2-comparison.md): the three arms, the harness that runs and labels them blind, and the results. Rules for the labeler: [labeling guide](evals/v2-labeling-guide.md).
- [Dzdia corpus](evals/dzdia-corpus.md): a local copy of the outlet's published articles, kept as a style reference; how it is fetched and what is counted.

## Plan

- [Roadmap](roadmap.md): closed; what was done of the plan, in a few lines.
