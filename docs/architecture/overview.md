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
- Azure costs stay at €0 per month (ADR-0016). A budget alert at €1 warns of any spend.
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

> The up-to-date big picture is the "Architecture at a glance" diagram in the [README](../../README.md#architecture-at-a-glance). This section adds details per program and module.

We run four programs ([ADR-0002](adr/0002-three-programs-modular-inside.md), [ADR-0017](adr/0017-own-yarp-gateway.md)). Everything else is infrastructure.

```mermaid
flowchart LR
  agent[AI agent / MCP client]
  gw[Gateway]
  idp[Identity provider]
  mcp[MCP server]
  api[Policy & Claims API<br/>Policies, Claims, Outbox]
  db[(Database)]
  bus[[Broker]]
  wrk[Worker<br/>Notifier, Connector DE,<br/>Connector BG, Ingestion, Search]
  idx[(Search index)]
  srcDE[Country A source]
  srcBG[Country B source]
  llm[Embedding provider]
  mail[Fake mailbox]

  agent -->|MCP| gw
  gw --> mcp
  mcp -->|HTTP| gw
  gw --> api
  gw --> wrk
  api --> db
  api -->|outbox relay| bus
  bus --> wrk
  srcDE --> wrk
  srcBG --> wrk
  wrk --> llm
  wrk --> idx
  wrk --> mail
  gw -. validates tokens .-> idp
```

> **Gateway placement (ADR-0016, ADR-0017):** "Gateway" in the diagrams is logical. Locally, our own YARP gateway (`PolicyDesk.Gateway`) fronts both hops. In Azure, the YARP gateway fronts the agent → MCP server hop, and APIM (Consumption tier) fronts the MCP server → API hop.

### Our programs

| Program | Modules | Owns (data) | Talks to | Sync / async |
|---|---|---|---|---|
| **Gateway** (YARP) | Token check, role per route, rate limit, correlation id | Nothing | MCP server, API, Worker search | Sync (HTTP, streaming) |
| **MCP server** | Tools | Nothing | API and Worker search, through the gateway | Sync (HTTP) |
| **Policy & Claims API** | Policies, Claims, Outbox | Policies, claims, notes, outbox rows | Database; broker (through the outbox relay) | Sync in, async out |
| **Worker** | Notifier, Connector DE, Connector BG, Ingestion, Search | Search index; processed-message log; connector checkpoints | Broker, country sources, embedding provider, search index, fake mailbox | Async in; sync HTTP for search |

### Module jobs

| Module | Job |
|---|---|
| Policies | Read policies. |
| Claims | Read claims, add notes, change status. Writes an outbox row in the same transaction. |
| Outbox | A relay reads new outbox rows and publishes them to the broker. |
| Notifier | Consumes claim events. Sends a fake email to the customer (fake mailbox or log). Sends **one** email even if the message comes twice. |
| Connector DE | Reads documents from blob storage (German, `dd.MM.yyyy`). Maps them to the common document model. |
| Connector BG | Reads documents from the legacy HTTP service (Bulgarian, other field names). Maps them to the common document model. |
| Ingestion | Parses, chunks and embeds documents. Replaces only the chunks of the changed document. Stores allowed groups on each chunk. |
| Search | HTTP endpoint behind the gateway. Searches the index and filters by the user's groups. |

### Infrastructure

| Part | Job | Decided in |
|---|---|---|
| APIM (Azure only) | Checks tokens and roles on the MCP server → API hop, rate limits, logs, versions | ADR-0016, D4 |
| Identity provider | Logs users in, issues tokens | E1 |
| SQL Server | One server, one database per program (API, Worker). Data and vectors. | [ADR-0006](adr/0006-sql-server-everywhere.md) |
| Broker | Carries events | F1 |
| Search index | Stores chunks and vectors | G5 |
| Embedding provider | Turns text into vectors | G5 |
| Observability stack | Collects traces, metrics, logs | I1 |

## 4. Main flows

### Flow 1 — Agent reads a claim status (sync, read)

```mermaid
sequenceDiagram
  actor U as User
  participant A as AI agent
  participant G as Gateway
  participant M as MCP server
  participant P as Policy & Claims API
  participant D as Database
  U->>A: "Status of claim CLM-2026-000123?"
  A->>G: tools/call get_claim_status (user token)
  G->>G: validate token, rate limit
  G->>M: forward
  M->>G: GET /v1/claims/CLM-2026-000123 (token for the API)
  G->>G: validate token, check Claims.Read
  G->>P: forward
  P->>D: read claim
  P-->>M: claim DTO
  M-->>A: small answer: id, status, last change
```

### Flow 2 — Agent adds a claim note (sync write, then async event)

```mermaid
sequenceDiagram
  participant A as AI agent
  participant G as Gateway
  participant M as MCP server
  participant P as Policy & Claims API
  participant D as Database
  participant B as Broker
  participant W as Worker (Notifier)
  A->>G: tools/call add_claim_note (user token)
  G->>M: forward
  M->>G: POST /v1/claims/{id}/notes (token for the API)
  G->>G: check Claims.Write, else 403
  G->>P: forward
  P->>D: one transaction: insert note + outbox row
  P-->>M: 201 Created
  M-->>A: "Note added"
  P->>B: relay publishes ClaimNoteAdded
  B->>W: deliver
  W->>W: already processed this message id? then skip
  W->>W: send fake email, record message id
```

### Flow 3 — A document changes in Country B (async)

```mermaid
sequenceDiagram
  participant S as Country B source
  participant C as Connector BG
  participant B as Broker
  participant I as Ingestion
  participant E as Embedding provider
  participant X as Search index
  C->>S: "what changed since checkpoint?"
  S-->>C: changed documents
  C->>C: map to common document model, save checkpoint
  C->>B: DocumentChanged (doc id, version, allowed groups)
  B->>I: deliver
  I->>I: parse, chunk
  I->>E: embed chunks
  I->>X: delete old chunks of this doc, insert new ones
```

Later, the agent asks "Does the travel policy in Country B cover lost luggage?". The MCP tool `search_policy_terms` calls the Worker's Search endpoint through the gateway. Search returns only chunks the user's groups may see.

### Decisions behind these flows

- How the user logs in and the MCP server checks the token: [ADR-0012](adr/0012-mcp-server-validates-tokens-gateway-too.md).
- How the user token becomes a "token for the API": [ADR-0013](adr/0013-on-behalf-of-token-exchange.md) (On-Behalf-Of / token exchange).
- Where roles are checked: [ADR-0014](adr/0014-roles-checked-in-three-places.md) (gateway, MCP server, API).
- Write confirmation and idempotency: [ADR-0025](adr/0025-ai-risks-server-enforced-confirmation.md), [ADR-0043](adr/0043-resilience-and-idempotency-keys.md).
- Connector → Ingestion goes through the `document-events` queue: [ADR-0029](adr/0029-service-bus-basic-queues-only.md), [ADR-0036](adr/0036-connectors-as-scheduled-jobs.md); BG changes come from CDC: [ADR-0035](adr/0035-change-detection-polling-de-cdc-bg.md).

