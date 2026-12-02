# ADR-0007: No own UI for now

- **Status:** Superseded by [ADR-0053](0053-angular-desk-app-github-pages.md)
- **Date:** 2026-12-02
- **Related:** open question K1, [vision.md](../../vision.md) non-goals

## Context

We want a live demo that shows the integration topics. `vision.md` says: no fancy UI, an MCP client is the main UI.

Existing tools already show each part of the demo:

| What we show | Tool |
|---|---|
| The agent asks questions and calls tools | An MCP chat client |
| Tool list, single calls, errors | MCP Inspector (browser) |
| Traces, logs, the flow through all programs | Aspire dashboard |
| The Notifier's fake email | A fake mailbox with a web page |
| Gateway 401 / 403 / 429 | `.http` file or `curl` |

## Options

### Option 1 — No own UI for now
- Good: all time goes into the integration topics.
- Bad: the demo uses 3–4 windows.

### Option 2 — A small Angular "desk" app
- Good: shows that people and agents use the same governed API. Uses the owner's Angular skill.
- Bad: costs one or more phases. Adds a browser login flow. Not a learning goal.

## Decision

We choose **no own UI for now**, because the learning goals are integration topics, not UI.

## Consequences

- Good: faster path to the first end-to-end demo.
- Bad / trade-offs we accept: the demo switches between several tools.
- Follow-up work: decide again after the first end-to-end demo works. An Angular app would be a separate, later phase. No current ADR blocks it.
