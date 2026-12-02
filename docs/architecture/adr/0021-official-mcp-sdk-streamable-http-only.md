# ADR-0021: Official MCP C# SDK, Streamable HTTP only

- **Status:** Proposed
- **Date:** 2026-12-02
- **Related:** open question B2, [ADR-0003](0003-mcp-server-separate-program.md), [ADR-0012](0012-mcp-server-validates-tokens-gateway-too.md), [ADR-0017](0017-own-yarp-gateway.md), question B3

## Context

The MCP server needs an SDK and a transport (how clients talk to it).

Facts (checked on 2026-12-02):
- The official MCP C# SDK (`ModelContextProtocol`, `ModelContextProtocol.AspNetCore`) is at **2.4.0**, stable.
- SDK 2.0+ implements MCP spec version **2026-07-28**, the version ADR-0012 uses.
- MCP has two standard transports: **stdio** (the client starts the server as a local process) and **Streamable HTTP** (the server is a web endpoint).
- For stdio, the spec says servers take credentials from the environment. There is no OAuth flow.

**SDK:** we use the official SDK. It matches our spec version, is maintained by the MCP project together with Microsoft, and is free. No real alternative was considered.

## Options

### Option 1 — Streamable HTTP only
- Good: one transport, one auth path (OAuth, ADR-0012), through the gateway (ADR-0017).
- Good: what we test is what we run.

### Option 2 — Streamable HTTP + stdio
- Good: easy local use with desktop clients that prefer stdio.
- Bad: stdio has no OAuth. It skips the gateway, tokens and roles. Two transports to test.

## Decision

We choose **the official MCP C# SDK with Streamable HTTP only**.

Rules:
1. The MCP server exposes one endpoint: `/mcp`.
2. Pin the SDK version in `Directory.Packages.props` (ADR-0010). Start with the latest 2.x stable at implementation time.
3. **No stdio transport.** Every client goes through HTTPS, the gateway and OAuth.
4. **Tests** call the MCP server over HTTP in memory (ASP.NET Core test server), with the SDK's client. No real network.
5. When the SDK moves to a new spec version, we update in a separate PR and re-run the MCP contract tests (`tools/list` snapshot, I3).

## Consequences

- Good: one secure path. Simple test setup.
- Bad / trade-offs we accept: clients that only support stdio cannot connect. Most current clients support remote HTTP servers.
- Follow-up work: B3 (stateless or stateful sessions), B4 (tool design rules).
