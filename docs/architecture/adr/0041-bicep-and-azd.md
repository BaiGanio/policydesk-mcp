# ADR-0041: Infrastructure as code with Bicep and azd

- **Status:** Accepted
- **Date:** 2026-12-02
- **Amended by:** [ADR-0054](0054-teardown-keeps-resource-group.md) (teardown keeps the resource group; no `azd down`)
- **Related:** open question H3, [ADR-0005](0005-local-orchestration-aspire-after-spike.md), [ADR-0011](0011-keycloak-local-entra-id-azure.md), [ADR-0016](0016-apim-consumption-zero-cost.md), [ADR-0018](0018-apim-policies-xml-in-repo.md), [ADR-0019](0019-azure-container-apps-consumption.md), [ADR-0036](0036-connectors-as-scheduled-jobs.md), [ADR-0040](0040-embeddings-large-and-owner-dev-on-azure.md)

## Context

Everything in Azure must come from code, so a teardown and a redeploy give the same result (ADR-0016, ADR-0018). Resources to create:
- Container Apps environment, 4 apps, the connector job (ADR-0019, ADR-0036)
- APIM Consumption with policies from files (ADR-0016, ADR-0018)
- Azure SQL: API database, Worker database, legacy BG database (free offer)
- Service Bus Basic with queues (ADR-0029)
- Storage account (DE documents)
- Azure OpenAI with an embedding deployment (ADR-0040)
- User-assigned managed identities and role assignments
- **Entra app registrations:** MCP server, API, Worker, public client `policydesk-mcp-client`, app roles, groups (ADR-0011 to ADR-0014, ADR-0039)
- Budget alert at €1

Facts (checked on 2026-12-02): the **Microsoft Graph Bicep extension** is GA since July 2025. Bicep can declare Entra app registrations next to Azure resources. Not confirmed: how well `azd` deploys an Aspire 13 app (spike S1).

## Options

### Option 1 — Bicep + azd
- Good: Azure-native; no state file; Entra and Azure in one language; `azd up` / `azd down --purge`; Aspire generates the app part.
- Bad: Azure only.

### Option 2 — Terraform
- Good: multi-cloud, very common, could also manage k3s.
- Bad: needs a state file (remote state = storage account to pay for and protect); no Aspire integration; slower to the demo.

## Decision

We choose **Bicep, run through azd**.

```
infra/
  main.bicep               entry point (resource group scope)
  modules/
    containerapps.bicep    environment, apps, job, scale rules (start from Aspire output)
    apim.bicep             APIM Consumption, APIs, named values, policies (ADR-0018)
    sql.bicep              server, 3 free-offer databases, Entra-only auth
    servicebus.bicep       Basic namespace, queues, max delivery count, local auth off
    storage.bicep          account, container, keys off
    openai.bicep           account, embedding deployment, keys off
    identity.bicep         user-assigned identities, role assignments
    entra.bicep            app registrations, app roles, public client (Graph extension)
    budget.bicep           €1 budget alert
  apim/policies/           (ADR-0018)
  keycloak/                realm file for local (ADR-0011)
azure.yaml                 azd project file
```

Rules:
1. **`azd up`** creates and deploys everything. **`azd down --purge`** deletes everything (purge also clears soft-deleted resources such as Key Vault and Azure OpenAI).
2. Aspire output is the **starting point** for the Container Apps part. After generation, the files are ours: committed and reviewed (`azd infra gen` or the Aspire equivalent; exact command checked in spike S1).
3. **No secrets in parameters.** Identities and role assignments replace keys (ADR-0015, ADR-0020).
4. **Cost guard in code:** only the tiers allowed by the €0 rule. A paid SKU in Bicep needs an ADR with the owner's OK.
5. **The owner's developer access** (ADR-0040) is a role assignment in `identity.bicep`, driven by a parameter (the owner's object id), not hard-coded.
6. **CI:** `az bicep build` and a what-if check on PRs that touch `infra/` (H4).
7. **The realm file and the Entra definitions use the same names** (ADR-0011, rule 2). A test compares them.

## Consequences

- Good: one command up, one command down. Entra and Azure in one reviewed codebase.
- Bad / trade-offs we accept: Azure only. Terraform stays an interview talking point ("for multi-cloud I would use Terraform with remote state").
- Follow-up work: spike S1 checks `azd` + Aspire 13; H4 adds the Bicep checks to CI.
