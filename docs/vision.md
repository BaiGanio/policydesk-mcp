# Vision

## Problem

AI agents become useful when they can use business systems: read a claim, find a policy, add a note. But direct access is dangerous and messy:
- Every agent team writes its own clients.
- Nobody knows who called what.
- Secrets end up everywhere.
- Agents can see data the user may not see.

## Idea

Build a small **integration layer** for agents:
- **MCP servers** expose business systems as tools that agents understand.
- An **API gateway** checks identity, applies quotas and logs every call.
- **Identity** flows end to end: the backend knows the real user.
- **Events** keep data fresh without tight coupling.
- **Connectors** bring documents from different sources into one searchable index.

## Goals

1. Learn and show each integration topic with **working code**, not slides.
2. Every part must be **secure, observable, testable and decoupled**.
3. Run **locally** with one command. Run in **Azure** for the parts that need it (API gateway, managed identity).
4. Every important choice has an **ADR** with the reason.

## Non-goals

- No real insurance logic (pricing, underwriting, payments).
- No real customer data. All data is fake.
- No production SLA, no multi-region, no high scale.
- No fancy UI. An MCP client (Claude Code, MCP Inspector) is the main "UI".

## Fake domain

| Thing | Fields (first idea) |
|---|---|
| **Policy** | id, customer, product (car, home, travel), country, start/end date, status |
| **Claim** | id `CLM-YYYY-NNNNNN`, policy id, date, amount, status (Open, InReview, Paid, Rejected), notes |
| **Policy document** | terms and conditions as Markdown/PDF, per country and language |

Two fake countries with **different source systems**, so connectors must adapt:
- **Country A (DE):** documents in blob storage, German, date format `dd.MM.yyyy`.
- **Country B (BG):** documents from a "legacy" HTTP/SOAP-like service, Bulgarian, different field names.

Seed size: ~50 policies, ~200 claims, ~10 documents.

## Example agent questions (acceptance ideas)

- "What is the status of claim CLM-2026-000123?"
- "List open claims for policy POL-0042."
- "Add a note to claim CLM-2026-000123: customer called, sent photos." (needs write role)
- "Does the travel policy in Country B cover lost luggage?" (RAG over documents, with access rights)

## Cost rule

The Azure target is **€0 per month**. Use free tiers and free offers only. Any paid resource needs the owner's explicit OK first. Set a budget alert at €1. Delete cloud resources after each session if they can cost money. See [ADR-0016](architecture/adr/0016-apim-consumption-zero-cost.md).
