# ADR-0022: Stateless MCP server

- **Status:** Proposed
- **Date:** 2026-12-02
- **Related:** open question B3, [ADR-0019](0019-azure-container-apps-consumption.md), [ADR-0021](0021-official-mcp-sdk-streamable-http-only.md), question E6

## Context

Facts (checked on 2026-12-02):
- **MCP spec 2026-07-28 removed protocol-level sessions.** There is no `Mcp-Session-Id`. Every client message is a new HTTP POST and stands alone. Servers must not mint session ids for older clients.
- When the server needs input from the user during a call (elicitation, sampling), it returns an "input required" result. The client repeats the call with the answers (multi round-trip requests). No open stream is needed.
- Change notifications (for example `tools/list_changed`) need a long-lived stream that the client opens on purpose.
- The MCP C# SDK is **stateless by default** (`HttpServerSessionMode.Stateless`). Stateful mode needs session affinity.
- **Not sure:** the SDK docs still mark server-to-client requests as unsupported in stateless mode and link to an open proposal for "input required". SDK support for it is not confirmed.

## Options

### Option 1 — Stateless
- Good: matches the spec and the SDK default.
- Good: any replica answers any request. Works with scale to zero, APIM and YARP without sticky routing.
- Bad: no change notifications. We do not need them: the tool list is fixed.

### Option 2 — Stateful
- Good: supports old-style server-to-client messages.
- Bad: removed from the spec. Needs session affinity. Conflicts with scale to zero.

## Decision

We choose **a stateless MCP server**.

Rules:
1. Use `HttpServerSessionMode.Stateless` (the SDK default). Do not mint or echo session ids.
2. **No state in memory between calls.** Anything that must survive a call lives in the API or the database.
3. The tool list is fixed at startup. No `tools/list_changed` notifications.
4. Progress and log messages, if any, travel on the response of the call they belong to.

## Consequences

- Good: simple scaling, no sticky sessions, fits scale to zero.
- Bad / trade-offs we accept: no change notifications.
- Risk: user confirmation for write tools (E6) needs "input required" support in the SDK. **Spike S2** checks it. If it is missing, E6 uses another approval pattern.
