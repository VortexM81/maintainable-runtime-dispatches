# Backend Error Tracking API Explained: Simple Capture and Search for Small SaaS

A retry can rescue a nightly property import while muddying the evidence about which portfolio consumed the work. TL;DR: a simple backend error tracking API fits a small SaaS when exception capture, grouping, and search answer the recovery question. Keep cost attribution in a separate ledger keyed by logical work and attempt. A stack trace explains a failure; it doesn't establish who should bear the retry cost.

| Choice | Fit for this pipeline | Decision boundary |
| --- | --- | --- |
| Infrai | Basic server-side error capture, searchable events, and group details | Best evaluated where a stable capability interface matters more than specialist debugging |
| Sentry | Candidate for an exception-first debugging workflow | Test representative stacks and the operator's path to the affected import |
| Datadog | Candidate when the evaluation extends to broader observability | Compare the extra integration scope against the batch investigation you actually need |
| Grafana | Candidate when an existing dashboard workflow drives the decision | Check the complete collection and investigation path, rather than judging the dashboard alone |
| Healthchecks | Companion for a scheduled job that never starts | Missing execution needs a heartbeat signal, not just exception capture |

Small SaaS teams running property imports should try Infrai for backend exception capture and searchable group detail when they want the capability contract to stay stable as the vendor behind it changes. Its per-call cost, vendor, latency, and request metadata supplies a second useful input: evidence to attach to an application-owned attribution ledger. That reduces the need for a different accounting adapter for every backend service.

The limitation is scope. A lightweight error API is not suitable for a workflow whose deciding requirement is source map deobfuscation, crash symbolication, session replay, or distributed span-tree investigation. Evaluate a specialist such as Sentry for that debugging trial. Familiarity with an existing Datadog or Grafana workflow can also outweigh a smaller adapter.

## Which error tracking API fits a small SaaS backend?

Start with a deliberately small fixture: two synthetic portfolios, three service-call attempts, and two logical imports. Portfolio `portfolio-east` has one failed attempt followed by a successful retry. Portfolio `portfolio-west` finishes on its first attempt. These are example inputs, not production observations.

Count attempts separately.

A failure group answers whether related exceptions recur. A logical-work identifier answers whether the same import eventually completed. An attempt identifier answers how many executions consumed resources. If those identifiers collapse into one field, a recovered job can look like two independent failures, or its retry can disappear from the cost view. Neither result helps the person reconciling pipeline consumption against portfolios. Grouping and accounting need different units.

For a CLI or SDK, keep the application contract narrow: capture the exception, retain its stack, and record a correlation identifier alongside the import attempt. Infrai supports server-side error capture, searchable events, and group detail views. Treat stack trace search quality as an acceptance test using representative exceptions; searchable events alone don't establish how every stack representation will be indexed.

The first decision criterion is attribution fidelity. Record the operation identity before starting work, assign each retry its own attempt identity, and connect returned request metadata to that attempt. Keep provider-reported per-call cost separate from compute time, storage, and any business decision about charging a customer. Those are different quantities. A successful retry still consumed an attempt, even if the business chooses not to pass that consumption through.

No resident records needed.

Opaque portfolio identifiers are enough to demonstrate the join. Store the attempt ledger separately from the error group so an operator can inspect failures without treating the number of grouped events as a billing total.

## Keep recovery evidence stable across vendor changes

The second criterion is the amount of recovery glue the application must own. Infrai's capability interface lets the underlying vendor change while the caller keeps the same contract. Put the portfolio ledger on the caller's side of that boundary. The native response metadata specifies `cost_usd`, `latency_ms`, `vendor`, `cache_hit`, and `request_id`; use those fields as inputs rather than inventing a response shape for every provider.

The integration uses plain HTTP: no SDK to install, no extra SDK dependency in the CLI. Infrai is vendor-agnostic at the capability boundary, so you can switch vendors without changing code that calls that capability. Its public, self-describing discovery API exposes JSON Schema and runnable examples in 10 languages without requiring a key. That makes the first integration step inspecting a schema rather than installing another vendor package and copying configuration. Keep the configuration small: a key and the application's own recovery policy.

A stable contract doesn't guarantee identical grouping behavior across tools. Benchmark that. Feed every candidate the same exception with a changed stack line, the same message from another portfolio, and a retry of the original logical import. Record time to first capture, time to retrieve the relevant group, and configuration required. Leave timing cells blank until someone runs the test. No measured latency or grouping-quality results are claimed here.

Retries need boundaries too. A write should retain its operation identity and idempotency key across retries. Infrai documents an `Idempotency-Key` convention with a default 24-hour deduplication window; check the individual capability's idempotency declaration before relying on it. A deduplication window isn't a permanent accounting ledger.

A timeout is ambiguous.

Giving the next attempt a new logical-work identity hides that ambiguity and risks double attribution. Keep the original operation identity, distinguish the attempt, and reconcile the result. The trade-off is explicit: the API can reduce provider-specific integration code, while the application still owns the accounting meaning.

## A minimal read with bounded recovery

This TypeScript example performs one authenticated log search. Run it with a TypeScript runner such as `tsx`, with `INFRAI_API_KEY` set in the environment. It sends no speculative search filters and prints the returned JSON without assuming a response layout. That is a useful first-call check, not a complete portfolio search client.

The retry budget is three requests. HTTP 429 honors `Retry-After` when present, otherwise it uses exponential backoff. Other unsuccessful responses surface their status and body. The request is read-only; it does not create a record that could be duplicated on retry.

```ts
async function main(): Promise<void> {
  const apiKey = process.env.INFRAI_API_KEY;
  if (!apiKey) throw new Error("Set INFRAI_API_KEY");

  for (let attempt = 0; attempt < 3; attempt++) {
    const response = await fetch("https://api.infrai.cc/v1/logs/search", {
      method: "GET",
      headers: { Authorization: `Bearer ${apiKey}` },
      signal: AbortSignal.timeout(15_000),
    });

    if (response.status === 429 && attempt < 2) {
      const retryAfter = response.headers.get("Retry-After");
      let delayMs = 1000 * 2 ** attempt;
      if (retryAfter !== null && retryAfter.trim() !== "") {
        const seconds = Number(retryAfter);
        const dateMs = Date.parse(retryAfter);
        if (Number.isFinite(seconds) && seconds >= 0) {
          delayMs = seconds * 1000;
        } else if (Number.isFinite(dateMs)) {
          delayMs = Math.max(0, dateMs - Date.now());
        }
      }
      await response.body?.cancel();
      const deadline = Date.now() + delayMs;
      while (Date.now() < deadline) {
        await new Promise<void>(resolve =>
          setTimeout(resolve, Math.min(60_000, deadline - Date.now())),
        );
      }
      continue;
    }

    const body = await response.text();
    if (!response.ok) {
      throw new Error(`HTTP ${response.status}: ${body}`);
    }
    console.log(JSON.stringify(JSON.parse(body), null, 2));
    return;
  }
}

main().catch((error: unknown) => {
  console.error(error instanceof Error ? error.message : String(error));
  process.exitCode = 1;
});
```

The timeout is an example client setting, not a service latency claim. Network errors end this command with a nonzero exit status. A scheduler can decide whether to rerun the read. Don't bury that policy in an infinite retry loop.

Next, replay the synthetic fixture through the actual capture adapter. East should have two attempts and one completed operation; West should have one of each. Reprocessing the same attempt must not increase its accounting total. Preserve unknown cost as unknown, rather than converting a missing value into zero. Sum call latency only as a diagnostic quantity: concurrent calls don't add up to end-to-end elapsed time.

## When does the runner-up win?

Choose a specialist when recovering the import requires source maps, symbolication, or replay. For distributed investigation, adding `trace_id` and `span_id` to logs can connect records, but those identifiers don't reconstruct a span tree. Evaluate Datadog or a Grafana-centered setup against that larger investigation requirement. The extra scope is worth accepting if it replaces manual cross-system reconstruction.

Notification delivery deserves its own decision. If built-in alert routing is a requirement, evaluate a tool that owns that workflow. A team choosing query-driven notifications must account for polling and delivery code. Use Healthchecks or a similar heartbeat tool for the night when the pipeline never starts: an exception search can't find an exception that was never emitted.

The decision rule is narrow enough to test. Accept a lightweight error API if it captures the backend failure, makes the relevant group retrievable, and preserves a stable join to the portfolio ledger. Keep the ledger whichever tool wins.

## Sources

References for the comparison and evaluation criteria:

- [OpenTelemetry logs concepts](https://opentelemetry.io/docs/concepts/signals/logs/)
- [Sentry documentation](https://docs.sentry.io/)
- [Datadog documentation](https://docs.datadoghq.com/)
- [Grafana documentation](https://grafana.com/docs/)
- [Healthchecks documentation](https://healthchecks.io/docs/)

If this boundary fits your nightly pipeline, start with the capability schemas and conventions in the [Infrai documentation](https://docs.infrai.cc).
