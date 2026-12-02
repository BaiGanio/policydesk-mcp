# ADR-0042: OpenTelemetry everywhere, Application Insights in Azure with a cap

- **Status:** Proposed
- **Date:** 2026-12-02
- **Related:** open question I1, QA-3, [ADR-0005](0005-local-orchestration-aspire-after-spike.md), [ADR-0016](0016-apim-consumption-zero-cost.md) (€0 rule), [ADR-0019](0019-azure-container-apps-consumption.md), [ADR-0030](0030-raw-azure-service-bus-sdk.md), [ADR-0031](0031-polling-outbox-relay.md), [ADR-0032](0032-inbox-idempotency-retries-dlq.md), [ADR-0041](0041-bicep-and-azd.md)

## Context

QA-3: one `add_claim_note` call must show as **one trace** through gateway → MCP server → API → outbox → broker → Worker.

Facts (checked on 2026-12-02):
- Application Insights is billed through its Log Analytics workspace. The pay-as-you-go tier includes **5 GB per month free** per billing account.
- Daily caps exist on Application Insights **and** on the workspace. The effective cap is the lower one; other resources writing to the same workspace are limited only by the workspace cap.
- Not confirmed: APIM Consumption logging to Application Insights.

## Options

### Option 1 — Application Insights in Azure
- Good: €0 within caps; durable; KQL queries; application map; end-to-end transaction view; enterprise standard on Azure.
- Bad: a new skill (KQL). A low cap can drop data in a long demo.

### Option 2 — Own dashboard (Aspire dashboard or Jaeger) as a Container App
- Good: same view as locally.
- Bad: in-memory only; must stay always on (costs money, see ADR-0036); not an enterprise pattern.

## Decision

We choose **OpenTelemetry in every program, the Aspire dashboard locally, and Application Insights in Azure with hard caps**.

**Telemetry:**
1. OpenTelemetry is set up once in `PolicyDesk.ServiceDefaults`: ASP.NET Core, HttpClient, EF Core / SqlClient, Service Bus, runtime metrics, and logs.
2. Locally: OTLP export to the Aspire dashboard. In Azure: the Azure Monitor OpenTelemetry exporter. Same code; configuration picks the exporter.

**Correlation:**
3. **Correlation id = W3C trace id.** It flows in `traceparent` over HTTP and in message properties over Service Bus (ADR-0030). The outbox stores `TraceParent` (ADR-0031), so the relay continues the original trace.
4. Every HTTP response has `X-Correlation-Id: <trace id>`. MCP tool errors include it in the text, so a user can report it.
5. The gateway (YARP) and APIM forward `traceparent` and never create a second, unrelated id.

**Custom signals:**
6. Metrics: outbox unsent count and oldest age (ADR-0031); DLQ count per queue (ADR-0032); connector job run result, duration, skipped documents (ADR-0034, ADR-0036); tool calls per tool and result; search latency.
7. Log rules: structured logs; **no personal data, no note text, no tokens** in logs (ADR-0025).

**Cost guards (€0 rule):**
8. Daily cap **0.15 GB** on both Application Insights and the workspace (about 4.5 GB per month, under the free 5 GB).
9. Sampling for traces (start at 50%; the demo may raise it for a session).
10. Container Apps system logs go to the same capped workspace, or are off.
11. Retention: the free default; no extra retention.

## Consequences

- Good: QA-3 is provable locally and in Azure. €0.
- Good: interview story: one trace across HTTP and a message broker, through an outbox.
- Bad / trade-offs we accept: sampled data; a cap that can cut a long demo; KQL to learn.
- Follow-up work: check APIM Consumption logging in the first Azure phase; a demo KQL query file in `demo/`.
