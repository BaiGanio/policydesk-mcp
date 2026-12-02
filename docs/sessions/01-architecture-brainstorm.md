# Session 01 — Architecture brainstorm

**Goal:** Leave this session (or sessions) with accepted ADRs and a written plan. **No code.**

**Inputs:** `docs/vision.md`, `docs/architecture/open-questions.md`, `docs/concepts/*`, `docs/roadmap-draft.md`.

**Outputs:**
- `docs/architecture/overview.md` — quality attributes, context diagram, logical components, main flows.
- ADRs `0002` … `00NN` in `docs/architecture/adr/`, each `Accepted` or `Rejected`.
- `docs/plan.md` — the implementation plan.
- `open-questions.md` with every question closed or moved to "later".

---

## Agenda

Go in this order. Each step can take several rounds of discussion.

### Step 1 — Quality attributes (what matters most)

Pick and rank the **top 3–5**. They decide many later trade-offs.
Candidates: security, observability, testability, simplicity, low cost, local-first development, learning value, evolvability, performance.
For each one, write one concrete scenario. Example: *"A user with only the Claims.Read role tries to add a note. The call is rejected at the gateway with 403, and the attempt is logged with a correlation id."*

### Step 2 — Context (C4 level 1)

Who and what is outside the system?
People: end user, platform operator. Systems: AI agent / MCP client, identity provider, source systems per country, LLM / embedding provider.
Draw it.

### Step 3 — Architecture style

Decide the overall style and the number of deployable units. See open questions **A1–A3**.

### Step 4 — Logical components (C4 level 2)

List each component: its responsibility, what it owns (data), what it talks to, sync or async.
First candidate list (to challenge, not to accept):
- MCP server (agent-facing tools)
- Policy & Claims API (system of record, fake backend)
- Gateway (APIM in cloud; something local for dev?)
- Identity provider
- Messaging (events)
- Event consumer / worker
- Document connectors (one per country)
- Ingestion pipeline (parse, chunk, embed, index)
- Search index / vector store
- Observability stack

Draw it. Describe 3 main flows step by step:
1. Agent reads a claim status (sync, read).
2. Agent adds a claim note (sync, write, on behalf of user, event published).
3. A document changes in Country B → index updated (async).

### Step 5 — Decisions

Go through `open-questions.md` section by section. One decision at a time. Write an ADR after each.

### Step 6 — Plan

Write `docs/plan.md` with:
- **Phases / milestones** — each one ends with something that runs and can be shown.
- For each phase: **what** we build, **why** (which goal or quality attribute), **what we use** and why (link to ADRs), **done when** (checkable).
- **Tech list** — every library, tool and service, with one line of "why" and a link to its ADR.
- **Risks and unknowns** — and how we reduce them (spikes, small experiments).
- **Cost plan** — what runs in Azure, which tier, and when we tear it down.

### Step 7 — Review

The owner reads the overview, ADRs and plan. Fix what is unclear. When the owner says "accepted", update `CLAUDE.md`: set the current phase to "Phase 1" and remove the "no code" rule.
