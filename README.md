# PolicyDesk MCP

A personal **workbench project**. It explores how to connect AI agents to business systems in a **safe, governed and observable** way.

The domain is a small **fake insurance desk**: policies, claims and policy documents. All data is fake.

## What it explores

- **MCP servers** — give AI agents tools to read and change business data.
- **API gateway** — login checks, quotas, logs and versions in front of the tools.
- **Identity** — OAuth2 / OIDC, acting on behalf of a user, managed identities, no secrets in code.
- **Events** — queues, retries, dead-letter queues, idempotent consumers, the outbox pattern.
- **Connectors** — pull documents from different source systems into one model.
- **RAG ingestion** — chunk, embed and index documents, with access rights.
- **Quality** — contract tests, integration tests, tracing, metrics.

## Architecture at a glance

Our programs (blue) and the services around them. Open decisions are marked *(open)*.

```mermaid
flowchart LR
  agent["AI agent / MCP client<br/>(chat app, MCP Inspector)"]
  clerk(["Desk clerk"])
  spa["Desk app (Angular)<br/>GitHub Pages"]
  idp["Identity provider<br/>Keycloak locally · Entra ID in Azure"]

  subgraph PD["PolicyDesk"]
    gw["PolicyDesk.Gateway<br/>YARP: token, role, rate limit"]
    mcp["PolicyDesk.McpServer<br/>tools · resources · prompts"]
    apigw["API gateway hop<br/>YARP locally · APIM in Azure"]
    api["PolicyDesk.Api<br/>Policies · Claims · Outbox"]
    wrk["PolicyDesk.Worker<br/>Notifier · Connectors DE/BG<br/>Ingestion · Search"]
  end

  dbApi[("SQL Server<br/>API database")]
  dbWrk[("SQL Server<br/>Worker database + vectors")]
  bus[["Azure Service Bus Basic<br/>queues · emulator locally"]]
  srcDE["Country A (DE) source<br/>blob storage · polling"]
  srcBG["Fake legacy BG system<br/>HTTP + own SQL DB · CDC"]
  emb["Embeddings<br/>Azure OpenAI 3-large · Ollama bge-m3 for visitors"]
  mail["Fake mailbox"]

  agent -->|"1 · MCP over HTTPS<br/>user token"| gw
  gw --> mcp
  mcp -->|"2 · token exchange<br/>(On-Behalf-Of)"| idp
  mcp -->|"3 · REST + API token"| apigw
  apigw --> api
  apigw -->|"search, documents"| wrk
  api --> dbApi
  api -->|"4 · events via outbox"| bus
  bus --> wrk
  wrk --> dbWrk
  wrk -->|"pull changes"| srcDE
  wrk -->|"CDC changes + content"| srcBG
  wrk --> emb
  wrk --> mail
  agent -.->|"login (PKCE)"| idp
  clerk --> spa
  spa -->|"REST + user token"| apigw
  spa -.->|"login (PKCE)"| idp

  classDef prog fill:#dbeafe,stroke:#1e40af,color:#000
  class gw,mcp,api,wrk,spa prog
```

| Part | Job | Decided in |
|---|---|---|
| **PolicyDesk.Gateway** | Front door for agents: checks token, role per route, rate limit, correlation id | [ADR-0017](docs/architecture/adr/0017-own-yarp-gateway.md) |
| **PolicyDesk.McpServer** | MCP tools, resources and prompts for the agent. No data of its own. Swaps the user token for an API token. | [ADR-0003](docs/architecture/adr/0003-mcp-server-separate-program.md), [ADR-0013](docs/architecture/adr/0013-on-behalf-of-token-exchange.md), [ADR-0024](docs/architecture/adr/0024-full-mcp-feature-coverage.md) |
| **API gateway hop** | YARP locally, APIM (Consumption, €0) in Azure: token, role, rate limit, versions | [ADR-0016](docs/architecture/adr/0016-apim-consumption-zero-cost.md) |
| **PolicyDesk.Api** | System of record for policies and claims. Writes events through an outbox. | [ADR-0002](docs/architecture/adr/0002-three-programs-modular-inside.md), [ADR-0009](docs/architecture/adr/0009-light-cqrs-plain-handlers-ef-core.md) |
| **PolicyDesk.Worker** | Sends fake emails on claim events. Pulls documents from two countries, chunks, embeds, and serves search. | [ADR-0002](docs/architecture/adr/0002-three-programs-modular-inside.md) |
| **Desk app** | Angular screens for people: policies, claims, documents. Same API and permissions as agents. GitHub Pages (€0). | [ADR-0053](docs/architecture/adr/0053-angular-desk-app-github-pages.md) |
| **SQL Server** | Data and vectors. One server, one database per program. Local container, Azure SQL free offer in the cloud. | [ADR-0006](docs/architecture/adr/0006-sql-server-everywhere.md) |
| **Identity provider** | Logs users in. Keycloak locally, Entra ID in Azure. | [ADR-0011](docs/architecture/adr/0011-keycloak-local-entra-id-azure.md) |

**Embedding modes (local):** set `Embeddings__Provider` to `AzureOpenAI` (same model as Azure, needs `az login`), `Ollama` (free, offline, visitor default) or `Fake` (tests). See [ADR-0040](docs/architecture/adr/0040-embeddings-large-and-owner-dev-on-azure.md).

**Where it runs:** locally with Aspire ([ADR-0005](docs/architecture/adr/0005-local-orchestration-aspire-after-spike.md)); in Azure on Container Apps, at €0 ([ADR-0019](docs/architecture/adr/0019-azure-container-apps-consumption.md)).
More detail: [docs/architecture/overview.md](docs/architecture/overview.md).

## Status

**Phase 0 — architecture brainstorming. There is no code yet.**

We first agree on the architecture style, the logical components and the main decisions (as ADRs). Then we write a plan. Code starts after the plan is accepted.

Progress: see the [ADR index](docs/architecture/adr/README.md) and [open questions](docs/architecture/open-questions.md).

## Where to start

| File | What it is |
|---|---|
| [CLAUDE.md](CLAUDE.md) | Rules for the AI agent that works in this repo |
| [docs/vision.md](docs/vision.md) | Goals, non-goals, scope, fake domain |
| [docs/sessions/01-architecture-brainstorm.md](docs/sessions/01-architecture-brainstorm.md) | Agenda for the first session |
| [docs/architecture/open-questions.md](docs/architecture/open-questions.md) | Decisions we must make, with options |
| [docs/architecture/adr/](docs/architecture/adr/) | Architecture Decision Records |
| [docs/concepts/](docs/concepts/) | Learning notes on each topic |
| [docs/guidelines/](docs/guidelines/) | Design guidelines (for example MCP tool design) |
| [docs/interview-notes.md](docs/interview-notes.md) | Short interview questions and answers, one per decision |
| [docs/plan.md](docs/plan.md) | **The plan:** phases, tech list, risks, cost plan |
| [docs/roadmap-draft.md](docs/roadmap-draft.md) | First rough idea of phases (replaced by the plan) |
