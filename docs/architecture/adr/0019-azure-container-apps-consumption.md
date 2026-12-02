# ADR-0019: Azure Container Apps (Consumption plan) for cloud hosting

- **Status:** Accepted
- **Date:** 2026-12-02
- **Related:** open question H2, [ADR-0005](0005-local-orchestration-aspire-after-spike.md), [ADR-0013](0013-on-behalf-of-token-exchange.md), [ADR-0015](0015-secrets-user-secrets-managed-identity.md), [ADR-0016](0016-apim-consumption-zero-cost.md), [ADR-0017](0017-own-yarp-gateway.md), question E5

## Context

Four programs must run in Azure: Gateway, MCP server, API, Worker. The €0 rule applies (ADR-0016). Managed identity is a learning goal and is required by ADR-0013 and ADR-0015.

Facts (checked on 2026-12-02): the Azure Container Apps Consumption plan includes, per subscription and month, **180,000 vCPU-seconds, 360,000 GiB-seconds and 2 million requests** for free. Apps can scale to zero. Only requests from outside the environment count as billable requests.

With 4 programs at 0.25 vCPU and 0.5 GiB each, that is about **50 active hours per month** for free.

## Options

### Option 1 — Azure Container Apps, Consumption plan
- Good: €0 within the free grant. Scale to zero.
- Good: managed identity, HTTPS, internal ingress (only apps in the same environment can call it).
- Good: Aspire can deploy to it (checked in spike S1).
- Bad: cold start of a few seconds after scale to zero.

### Option 2 — The owner's k3s homelab
- Good: known, full control, no Azure compute.
- Bad: no Azure managed identity, so ADR-0013 and ADR-0015 would need secrets.
- Bad: must be reachable from the internet (tunnel or open port). The demo depends on a home network.

## Decision

We choose **Azure Container Apps on the Consumption plan**.

Rules:
1. **Consumption plan only.** No dedicated workload profiles (they cost money).
2. **Size:** 0.25 vCPU and 0.5 GiB per app to start. **Min replicas = 0** (scale to zero).
3. **Images** come from **GitHub Container Registry** (free), not Azure Container Registry (paid).
4. **Logs:** send them to a free target, or turn environment logging off. Traces go where I1 decides, within its free limit.
5. **Before a demo:** call each app once to wake it (part of `./demo/prepare.sh`).
6. **Background work** (connectors polling a source) uses scheduled Container Apps jobs or a timer in the Worker. Decided in G3. Both must stay within the free grant.
7. Everything is in one resource group (`rg-policydesk`) so one command deletes it all.

## Consequences

- Good: €0, managed identity kept, easy to create and delete.
- Bad / trade-offs we accept: cold starts. The free grant is per subscription; other workloads in the same subscription share it.
- Follow-up work:
  - E5: network setup on Container Apps.
  - H3: infrastructure code for the environment, apps, identities.
  - **Later, optional:** the k3s homelab as a second target, from the Aspire export. Own ADR.
