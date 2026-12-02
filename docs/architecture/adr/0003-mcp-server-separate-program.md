# ADR-0003: MCP server is a separate program

- **Status:** Proposed
- **Date:** 2026-12-02
- **Related:** open question B1, [ADR-0002](0002-three-programs-modular-inside.md), questions B5, D2, E2

## Context

AI agents call our tools through MCP. The tools need data from the Policy & Claims API (the system of record).

We must decide where the MCP tools live. This choice decides whether a user token crosses a network hop. That matters for security (QA-2) and for learning identity flows (QA-1).

In real life, teams often cannot change the backend system. The agent layer must sit next to it, not inside it.

## Options

### Option 1 — Separate MCP server program
The MCP server is its own program. It calls the API over HTTP, through the gateway.
- Good: the user token crosses a real hop. We can learn On-Behalf-Of (the MCP server swaps the user's token for a new token for the API).
- Good: the gateway protects both hops: agent → MCP server, and MCP server → API.
- Good: agent-facing code stays out of the system of record.
- Bad: one more program to run. One more network hop (slower, one more place to fail).

### Option 2 — MCP endpoint inside the API
The API also serves `/mcp`. Tools call business code directly.
- Good: simpler and faster. One program less.
- Bad: no token hop, so no On-Behalf-Of to learn.
- Bad: agent code and business code mix. Real backends often cannot be changed this way.

## Decision

We choose **Option 1, a separate MCP server program**, because security (QA-2) and learning value (QA-1) rank above simplicity.

```mermaid
flowchart LR
  agent[AI agent / MCP client]
  gw[Gateway]
  mcp[MCP server]
  api[Policy & Claims API]
  agent -->|MCP over HTTP, user token| gw --> mcp
  mcp -->|HTTP, token for the API| gw --> api
```

Rules:
- The MCP server holds **no business data** and **no database**. It only calls the API.
- The MCP server never calls the API around the gateway.
- The tools shape data for the model: small outputs, clear errors. Details in B4.

## Consequences

- Good: a clean story for the portfolio: "agent tools are a separate layer, the system of record stays clean."
- Good: we can later add a second demo next to it: the gateway turns the REST API into MCP tools with no code (question D2).
- Bad / trade-offs we accept: more latency, and resilience is needed on the MCP → API call (question I2).
- Follow-up work:
  - B5 and E2: how the user token flows (MCP authorization, On-Behalf-Of or other).
  - D2: whether the gateway also fronts or generates MCP servers.
