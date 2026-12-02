# ADR-0036: Connectors as scheduled Container Apps jobs, the rest scales to zero

- **Status:** Proposed
- **Date:** 2026-12-02
- **Related:** open question G3, [ADR-0002](0002-three-programs-modular-inside.md), [ADR-0016](0016-apim-consumption-zero-cost.md) (€0 rule), [ADR-0019](0019-azure-container-apps-consumption.md), [ADR-0029](0029-service-bus-basic-queues-only.md), [ADR-0035](0035-change-detection-polling-de-cdc-bg.md)

## Context

Connectors poll their sources (ADR-0035). Notifier and Ingestion react to queue messages. Search answers HTTP calls. All are modules of the Worker (ADR-0002).

**Cost trap:** a timer inside the Worker needs it always on (min replicas = 1). At 0.5 GiB that is about 1.3 million GiB-seconds per month. The Container Apps free grant is 360,000 GiB-seconds (ADR-0019). An always-on Worker would cost money every month and break the €0 rule.

A **Container Apps job** runs a container on a schedule (cron) or on demand, does its work, and stops.

## Options

### Option 1 — Connectors as scheduled jobs; the rest of the Worker scales to zero
- Good: €0. Teaches Container Apps jobs and event-driven scaling.
- Bad: up to 15 minutes until a change is seen (or a manual trigger).

### Option 2 — Timer inside an always-on Worker
- Good: simplest code; changes seen within seconds.
- Bad: costs money every month (rough estimate €5–10, not confirmed). Breaks the €0 rule.

## Decision

We choose **Option 1**.

| Worker part | How it runs in Azure | Wakes on |
|---|---|---|
| Connector DE + BG | **Container Apps job**, schedule `*/15 * * * *` (every 15 minutes) | Schedule, or manual start |
| Notifier | Worker app, min replicas 0 | Messages in `claim-events` (queue-length scale rule) |
| Ingestion | Worker app, min replicas 0 | Messages in `document-events` |
| Search | Worker app, min replicas 0 | HTTP calls |

Rules:
1. **One image, two start modes:** the Worker app (consumers + search) and `--run-connectors-once` (the job). Same code, same configuration.
2. The job runs both connectors, saves checkpoints, sends `DocumentChanged.v1` events, and exits. Exit code `0` = success.
3. **Timeout:** the job is stopped after 5 minutes. One replica at a time (no parallel runs), so checkpoints never race.
4. **Scale rules** read queue length with the Worker's managed identity (no connection string). *Not confirmed: managed-identity support for the Service Bus scale rule; check in the first Azure phase. Fallback: a connection string in Key Vault.*
5. **Locally:** Aspire runs the same "run once" code on a timer (every 1 minute) so changes show fast in demos.
6. **Demo:** `./demo/prepare.sh` and the demo script can start the job by hand: `az containerapp job start -n job-connectors -g rg-policydesk`.

## Consequences

- Good: €0. A clear interview story about serverless cost traps.
- Bad / trade-offs we accept: up to 15 minutes of delay in Azure; cold starts when queues wake the Worker.
- Follow-up work: H3 (job and scale rules in infrastructure code), I1 (job run metrics and failures).
