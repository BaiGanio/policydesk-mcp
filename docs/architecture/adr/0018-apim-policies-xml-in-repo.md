# ADR-0018: APIM policies as XML files in the repo

- **Status:** Accepted
- **Date:** 2026-12-02
- **Related:** open question D4, [ADR-0014](0014-roles-checked-in-three-places.md), [ADR-0016](0016-apim-consumption-zero-cost.md), questions H3, H4

## Context

APIM rules are XML "policies". If we only click them in the Azure portal, they are not reviewed, not versioned, and lost on teardown (ADR-0016 deletes resources after sessions).

We have one API behind APIM and one environment.

## Options

### Option 1 — XML files in the repo, deployed by our infrastructure code
- Good: simple. One deploy command. Every change goes through a PR.
- Bad: hand-written XML. Needs a test.

### Option 2 — APIOps toolkit (extract from portal, publish to environments)
- Good: built for many APIs, many teams and several environments.
- Bad: extra tools and pipelines. Overhead for one API and one environment.

## Decision

We choose **XML policy files in the repo, deployed by our infrastructure code** (tool decided in H3).

```
infra/apim/
  policies/
    global.xml              correlation id, header cleanup
    policydesk-api.xml      validate-jwt, rate-limit, quota (API level)
    operations/
      add-claim-note.xml    role check: Claims.Write
      ...                   one file per operation that needs its own role
```

Rules:
1. **The portal is read-only for us.** Every change starts in a file and goes through a PR.
2. **The matrix test** (ADR-0014) parses the XML files and checks the role per operation against the permission matrix. Drift fails the build.
3. **No secrets in XML.** Values that differ per environment (issuer, audience) are APIM named values, set by the infrastructure code.
4. A teardown and redeploy must give the same APIM. This proves "everything is in Git".

## Consequences

- Good: reviewed, versioned, reproducible after every teardown.
- Bad / trade-offs we accept: hand-written XML; the test is the safety net.
- Follow-up work:
  - H3: the infrastructure tool must deploy APIM policies from files.
  - H4: run the matrix test in CI.
  - Later (optional): APIOps, if we ever have several environments. Good to mention in an interview as "what I would add for many teams".
