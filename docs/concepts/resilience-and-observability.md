# Resilience and observability

## Resilience (.NET)

~~~csharp
builder.Services.AddHttpClient<ClaimsApiClient>(c => c.BaseAddress = new("https://claims.internal/"))
    .AddStandardResilienceHandler();  // retry with backoff + jitter, circuit breaker, timeouts
~~~

- **Timeouts** on every outgoing call. Never wait forever.
- **Retries** only when safe: GET, idempotent writes, 5xx and timeouts. Not 400.
- **Circuit breaker:** stop calling a dead system for a while; fail fast.
- **Fallback:** cached data, or a clear message to the agent: "Claims system is unavailable, try later."
- **Bulkhead:** one slow dependency must not use all resources.

## Observability

- **Correlation id** from the gateway through MCP server, API, broker and worker.
- **OpenTelemetry** traces + metrics + logs. Locally: Aspire dashboard (or similar). Azure: Application Insights.
- **Metrics per tool:** calls, errors, p95 latency, size of returned data.
- **Structured logs:** user, tool, correlation id. **No personal data** in logs.
- **Alerts:** error rate, DLQ length, latency.

Goal: one request is visible **end to end** in one trace.
