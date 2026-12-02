# ADR-0002: Three programs, each a modular monolith inside

- **Status:** Accepted
- **Date:** 2026-12-02
- **Amended by:** [ADR-0017](0017-own-yarp-gateway.md) (a fourth program: the YARP gateway)
- **Related:** open question A1, [overview.md](../overview.md) quality attributes

## Context

The project must teach gateway, identity, events and connectors (QA-1, learning value). These topics need **real process boundaries**: a token must cross a network hop, a message must go through a broker.

It must also run locally with one command and stay cheap (QA-5). Every extra program adds setup, cost and debugging.

The owner wants something working to show first. Later, the owner wants to move toward microservices.

## Options

### Option 1 — A few programs, each a modular monolith inside
Three programs:
- **MCP server** — agent-facing tools.
- **Policy & Claims API** — system of record, with the outbox.
- **Worker** — event consumers, connectors (DE, BG), ingestion.

A modular monolith is one program with clean internal modules.

- Good: every topic gets a real boundary where it matters.
- Good: easy to run, explain and demo.
- Bad: connectors share one worker. We do not learn to deploy and scale them alone.

### Option 2 — Microservices
About 6–7 programs: Policy, Claims, Documents, one per connector, ingestion.
- Good: looks like a large enterprise setup. Teaches calls between many services.
- Bad: much more setup, cost and debugging. Most of the extra work teaches nothing new for our topics. Conflicts with QA-5.

## Decision

We choose **Option 1**, because it covers every learning topic with the fewest programs.

We plan to **split later**, after the first end-to-end demo works. To keep that split cheap, these rules apply from day one:

1. **Each module owns its data.** It has its own database schema. No module reads another module's tables.
2. **Modules talk through a public contract only.** That is an interface or an event. Never internal classes.
3. **Programs talk over HTTP (through the gateway) or through the broker.** No shared memory, no shared database between programs.
4. **Architecture tests check rules 1 and 2.** An architecture test is a unit test that fails when code breaks a dependency rule. Library choice comes later.

```mermaid
flowchart LR
  mcp[MCP server]
  api[Policy & Claims API<br/>modules: Policies, Claims, Outbox]
  wrk[Worker<br/>modules: Consumers, Connector DE,<br/>Connector BG, Ingestion]
  mcp -->|HTTP via gateway| api
  api -->|events via broker| wrk
```

Database, broker, identity provider, gateway and search index are infrastructure, not our programs.

## Consequences

- Good: a working demo comes early. That fits the portfolio goal.
- Good: "start modular, split when needed" is a known path. The future split becomes a portfolio story of its own.
- Bad / trade-offs we accept: no per-connector scaling at first. Rules 1–4 need discipline.
- Follow-up work:
  - B1 decides where the MCP server sits (separate program or endpoint in the API).
  - A2 decides the code structure inside each program.
  - After the first end-to-end demo: a new ADR on what to split first. Candidates: Policy vs Claims, or the worker into connectors and ingestion.
