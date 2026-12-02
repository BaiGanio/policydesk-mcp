# ADR-0039: Document access — groups copied to the index, filtered in SQL

- **Status:** Proposed
- **Date:** 2026-12-02
- **Related:** open question G6, [ADR-0006](0006-sql-server-everywhere.md) (exact search), [ADR-0011](0011-keycloak-local-entra-id-azure.md), [ADR-0013](0013-on-behalf-of-token-exchange.md), [ADR-0014](0014-roles-checked-in-three-places.md), [ADR-0024](0024-full-mcp-feature-coverage.md), [ADR-0034](0034-connector-adapters-common-document-model.md), [ADR-0036](0036-connectors-as-scheduled-jobs.md)

## Context

Not every user may see every policy document. Search results and document resources must respect that, or RAG leaks data.

- Each source document has **allowed groups** (DE: blob metadata; BG: a column in the legacy database). Adapters map them into `PolicyDocument.AllowedGroups` (ADR-0034).
- Each user's groups come from their token.
- Search uses exact search (ADR-0006), so a filter never "eats" the top results.

Entra ID puts a user's groups in the token only up to a limit. Above it, the token holds an "overage" marker and the app must call Microsoft Graph. Limiting the claim to "groups assigned to the application" avoids this.

## Options

### Option 1 — Copy groups into the index, filter in SQL
- Good: fast, simple, testable.
- Bad: a group change without a document change is seen only on the next sync (up to 15 minutes, ADR-0036).

### Option 2 — Check the source's rights live per query
- Good: always current.
- Bad: slow; fails if a source is down; the BG legacy system has no such API.

## Decision

We choose **groups copied into the index and filtered in SQL, before ranking**.

```sql
SELECT TOP 5 c.ChunkId, c.HeadingPath, c.Text
FROM search.Chunks AS c
WHERE EXISTS (SELECT 1 FROM search.DocumentGroups AS g
              WHERE g.DocumentId = c.DocumentId AND g.GroupName IN (SELECT value FROM @userGroups))
ORDER BY VECTOR_DISTANCE('cosine', c.Embedding, @q);
```

Rules:
1. Table `search.DocumentGroups (DocumentId, GroupName)`. Updated in the same transaction as the chunks (ADR-0037, rule 6).
2. **Deny by default:** a document with no allowed groups is visible to nobody. The adapter logs it.
3. **User groups come from the token** that reaches Search (the API token from token exchange, ADR-0013). The claims mapping (ADR-0011, rule 3) turns them into one claim type, `policydesk_group`.
   - Keycloak: a group mapper adds the user's groups.
   - Entra ID: the groups claim is limited to **groups assigned to the application**, to avoid overage.
4. **First groups:** `desk-de`, `desk-bg`, `travel-specialists`. Fake users in the realm file cover each case.
5. **The same filter** is used by search and by document resources (`resources/list`, `resources/read`, ADR-0024). One shared function in the Search module.
6. A group change in a source must change the document's version or checkpoint, so the next sync sends `DocumentChanged`.
7. **Tests:** a user without the group gets no chunks and no resources; a user in one group sees only that group's documents; removing a group from a document hides it after the next sync.

## Consequences

- Good: no data leak through RAG. Fast and testable.
- Bad / trade-offs we accept: up to 15 minutes until a group change shows in Azure (about 1 minute locally).
- Interview point: the Entra groups overage problem and how we avoid it.
