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

## Status

**Phase 0 — architecture brainstorming. There is no code yet.**

We first agree on the architecture style, the logical components and the main decisions (as ADRs). Then we write a plan. Code starts after the plan is accepted.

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
| [docs/roadmap-draft.md](docs/roadmap-draft.md) | First rough idea of phases (will be replaced by the real plan) |
