# ADR-0005: Local orchestration with Aspire, after a spike

- **Status:** Proposed (waits for spike S1)
- **Date:** 2026-12-02
- **Related:** open question H1, [ADR-0004](0004-dotnet-11.md), questions H2, H4, I1

## Context

One command must start the whole system locally (QA-5). We want to give a live demo without a 20-minute setup (QA-1, portfolio).

We want traces from day one (QA-3). We plan to run parts on the k3s homelab later.

The owner knows Docker Compose well. The owner has not used Aspire. The learning curve is unknown, and the list of new topics is already long (APIM, Service Bus, managed identities, CDC).

Facts (checked on 2026-12-02): Aspire is at version 13.x. 13.5 shipped in Aug 2026. Microsoft supports only the newest version.

## Options

### Option 1 — Aspire AppHost
A small C# program lists all parts. `aspire run` starts them.
- Good: built-in dashboard for traces, logs and metrics.
- Good: connection strings and ports come from one place.
- Good: it can export Docker Compose files (`aspire publish`).
- Bad: new to the owner. When the "magic" fails, debugging takes time.
- Bad: people who run it need the .NET SDK and Docker.

### Option 2 — Docker Compose
One `compose.yaml`. `docker compose up` starts everything.
- Good: known, universal, explicit. Visitors need only Docker.
- Good: the standalone Aspire dashboard container can show traces.
- Bad: connection strings and ports live in 2–3 places (Compose, `appsettings.Development.json`, tests). They drift apart.

## Decision

We choose **Aspire, if spike S1 passes**. If it fails, we use **Docker Compose** and write a new ADR.

**Spike S1** — time limit 2 hours, on .NET 11:
1. `aspire run` starts the API, PostgreSQL, the Service Bus emulator and Keycloak.
2. One request shows as a trace in the dashboard.
3. `aspire publish` creates a Compose file that starts.
4. The owner can explain each line of the AppHost.

All 4 pass → this ADR becomes `Accepted`. One fails → `Rejected`, and Compose gets its own ADR.

**Demo rules (for both outcomes):**
- Visitors get a Compose file with pre-built images. They need only Docker.
- A pre-pull script (for example `./demo/prepare.sh`) downloads all images and models before a demo.
- After pre-pull: **under 5 minutes** from clone to a running basic demo.

## Consequences

- Good: we decide on facts, not guesses. The cost of a wrong guess is 2 hours.
- Good: the demo rules hold no matter which tool wins.
- Bad / trade-offs we accept: H1 stays open until the spike runs. Some later choices assume Aspire.
- Follow-up work:
  - Run spike S1 together with the .NET 11 spike (ADR-0004).
  - H4: a CI check that the exported Compose file still starts.
  - H2: check how Aspire output maps to k3s (Kubernetes files).
  - Image size matters for demo speed. Keep it in mind for F1 (broker emulator) and G5 (embedding model).
