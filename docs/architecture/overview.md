# Architecture overview

This file holds the big picture: what matters most, what is outside the system, the parts, and the main flows.
Decisions with reasons live in [adr/](adr/).

---

## 1. Quality attributes

A quality attribute is a "how good" goal, for example "secure" or "cheap".
The rank decides trade-offs: when two attributes conflict, the higher one wins.

**Audience:** the project is for **learning** and for a **portfolio**. Other people must be able to clone it, run it and understand it.

| Rank | Attribute | What it means here |
|---|---|---|
| 1 | **Learning value** | Each integration topic is built for real and can be shown. |
| 2 | **Security** | Every call is authenticated and authorized. The backend knows the real user. No secrets in the repo. |
| 3 | **Observability** | We can follow one request through every part. |
| 4 | **Testability** | Behavior is proven by automated tests that run without a cloud account. |
| 5 | **Low cost + local-first** | Everything runs locally. The cloud part is small, cheap and easy to delete. |

**Tie-breaker:** simplicity. When two options score the same, pick the simpler one.

**Out of scope:** performance and high scale. See the non-goals in [vision.md](../vision.md).

### Scenarios

Each scenario is a concrete check. Later phases use them as "done when" items.

**QA-1 Learning value (and portfolio)**
- Each topic (gateway, identity, events, connectors, RAG) has a small demo that runs, and an ADR with the reason.
- A visitor clones the repo, follows the README, and sees the gateway demo in 5 minutes: no token → `401`, wrong role → `403`, too many calls → `429`.

**QA-2 Security**
- A user with only the `Claims.Read` role tries to add a note to a claim.
- The gateway rejects the call with `403`.
- The log shows the attempt with a correlation id (an id that follows one request through all parts).

**QA-3 Observability**
- An agent calls the `add_claim_note` tool once.
- One trace shows every step: MCP server → gateway → API → outbox → message consumer.

**QA-4 Testability**
- `dotnet test` passes on a machine with no Azure account.
- A test sends the same message twice. The data changes only once.

**QA-5 Low cost + local-first**
- One command starts the whole system locally.
- Azure costs stay under €10 per month. A budget alert warns before that.
- One command deletes all cloud resources.

### Known tension

Learning value ranks above simplicity. So we sometimes build a pattern **to learn it**, even when a simpler way exists. Example: events through an outbox and a broker, where a direct call would work. Each such case gets an ADR that says so.

---

## 2. Context (C4 level 1)

The system is one box. Around it are the people and outside systems it works with.

```mermaid
flowchart LR
  user([End user<br/>insurance desk clerk])
  op([Platform operator])
  agent[AI agent / MCP client]
  idp[Identity provider]
  srcDE[Country A source<br/>blob storage, German]
  srcBG[Country B source<br/>legacy HTTP service, Bulgarian]
  llm[Embedding / LLM provider]

  sys[[PolicyDesk<br/>integration layer]]

  user -->|asks questions| agent
  agent -->|MCP tool calls, user token| sys
  user -->|logs in| idp
  sys -->|validates tokens| idp
  sys -->|pulls documents| srcDE
  sys -->|pulls documents| srcBG
  sys -->|creates embeddings| llm
  op -->|deploys, watches logs and traces| sys
```

| Outside | Who or what | Talks to us how |
|---|---|---|
| End user | A desk clerk who asks the agent about policies and claims | Through the AI agent only |
| Platform operator | Deploys the system and watches logs and traces | Deploy tools, dashboards |
| AI agent / MCP client | Any MCP client that calls our tools | MCP over HTTP, with the user's token |
| Identity provider | Logs users in and issues tokens | OAuth2 / OIDC |
| Country A source | Policy documents in blob storage, German | We pull |
| Country B source | Policy documents from a legacy HTTP service, Bulgarian | We pull |
| Embedding / LLM provider | Turns text into vectors for search | HTTP API |

**Scope note:** the Policy & Claims API (the system of record) is **inside** the box. It is fake and we build it. In real life it would be an outside system. We keep it inside because it is simpler, and because we need it to build the outbox pattern.

## 3. Logical components (C4 level 2)

*To do — session 01, step 4.*

## 4. Main flows

*To do — session 01, step 4.*
