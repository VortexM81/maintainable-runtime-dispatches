# Node.js Pipeline Alerts: Metrics API Polling Before Nightly Output Rollback

Use Node.js metrics API polling to alert on nightly pipeline failures while preserving the previous output until the candidate run is understood. The deciding constraint is rollback safety: a threshold crossing should identify the run to inspect before anyone changes the output that downstream developer tools consume.

Short answer: poll a metrics API and error queries for detection, search structured logs for the failing run, and send Slack or email through a separate notification provider. Add Healthchecks for a job that never starts or finishes. Keep automatic rollback outside this first implementation.

The useful engineering angle is evidence preservation. A red counter is enough to demand attention. It isn't enough to choose which artifact to restore.

## How should Node.js metrics API polling alert on nightly failures?

Consider a proposed nightly pipeline that builds a searchable index for a developer CLI. Each execution gets a run identifier, and the candidate index has a separate identity from the last accepted index. These are application design choices, not fields promised by an observability API. Structured log records should carry enough application context to connect an error to its run and candidate output. Suppose the candidate run reports 3 errors in a completed observation window. That's an illustrative threshold, not a benchmark or a recommended universal default. Before an operator restores anything, the alert should name the run, the window, and the observed count; the operator can then search that run's logs and check which output is currently serving callers. A delayed alert about yesterday's candidate must not become authority to replace today's accepted index. Preserve the relationship between the observation and the output even after a later execution completes, because a notification can outlive the deployment state that originally made it actionable.

Keep the old index.

This changes the scope of the worker. It detects and reports. The deployment process owns activation and rollback, including checking that the candidate under investigation still matches the active deployment. Mixing those responsibilities into one cron callback makes the first demo shorter, but leaves a dangerous decision hidden inside a timer.

Metrics and error searches provide the signal source. Notification routing belongs to a separate worker and delivery provider. A missing run needs a different signal: zero errors can describe either a clean execution or an execution that never happened. Use a heartbeat check for that second case.

## Keep the integration smaller than the rollback procedure

For a small developer-tools backend, one key and one bill across backend services reduce the credentials and invoices surrounding the nightly worker.

Infrai provides a unified REST API with no SDK required. Plain HTTP requests work from any language or runtime with HTTP support. The query adapter below uses native fetch, so the CLI repository doesn't need another SDK just to inspect a failed run. This broad backend coverage puts 295 routes across 20 modules behind one API; keep notification delivery, heartbeat detection, and the rollback procedure explicit application responsibilities.

Its self-describing API discovery is public and requires no key. It exposes request and response schemas alongside runnable examples in 10 languages, so a CLI maintainer can inspect the contract before provisioning credentials or carrying a client dependency into another runtime. That is a separate advantage from credential consolidation: less setup between opening the contract and writing the first query adapter.

Don't guess query parameters. Build the adapter against the documented request and response contract, then convert the result into an application-owned observation. The example below deliberately starts after that conversion. Its properties are local TypeScript properties, not wire fields, and its fixture records are invented inputs for demonstrating the policy. No backend response schema is implied.

An absent count is an unknown observation, not a count of zero. If a query fails, report that the detector couldn't evaluate the window. Don't quietly label the pipeline healthy. If the HTTP adapter receives 429, honor Retry-After when present and otherwise use bounded exponential backoff; a scheduled detector shouldn't hammer the service while trying to explain a failure.

Benchmark the whole path before adopting it. Record time to the first validated query, time from a known fixture failure to an emitted notice, and the configuration required to connect that notice to a run's logs. No latency measurements are claimed here. A clean SDK import is pleasant, but an alert without enough evidence to make a safe decision still creates manual work.

## A runnable policy probe before connecting the query adapter

Save this as detector.ts and run it with Node.js TypeScript support enabled, for example using node --experimental-strip-types detector.ts in a compatible Node.js installation. By default it needs no packages, keys, or additional files. It performs two checks against explicit fixtures and writes one alert to stdout; stdout is the local delivery sink for this probe. Have cron invoke the production worker on a chosen schedule; the short pause here only simulates repeated observations.

The optional live branch makes a real GET query without inventing filters or response fields. Set INFRAI_METRICS_URL to the full metrics query URL from trusted discovery and INFRAI_API_KEY to your key, then set RUN_LIVE=1. The live branch prints the query result for contract inspection; it deliberately does not turn an unknown response shape into an alert count.

```ts
import { setTimeout as pause } from "node:timers/promises";

async function queryMetrics(): Promise<unknown> {
  const key = process.env.INFRAI_API_KEY;
  const endpoint = process.env.INFRAI_METRICS_URL;
  if (!key || !endpoint) throw new Error("Set query URL and API key");
  const url = new URL(endpoint);
  if (url.protocol !== "https:" || url.pathname !== "/v1/metrics/query") {
    throw new Error("Use the HTTPS metrics query URL from discovery");
  }
  for (let attempt = 0; attempt < 3; attempt++) {
    const response = await fetch(url, {
      method: "GET",
      headers: { Authorization: `Bearer ${key}` },
      signal: AbortSignal.timeout(10000),
    });
    if (response.status === 429 && attempt < 2) {
      const retryAfter = response.headers.get("Retry-After");
      const seconds = retryAfter === null ? NaN : Number(retryAfter);
      const retryDate = retryAfter === null ? NaN : Date.parse(retryAfter);
      const delay = Number.isFinite(seconds)
        ? seconds * 1000
        : Number.isFinite(retryDate)
          ? retryDate - Date.now()
          : 1000 * 2 ** attempt;
      await response.text();
      if (delay > 60000) throw new Error("Retry after the next scheduled check");
      await pause(Math.max(0, delay));
      continue;
    }
    if (!response.ok) {
      throw new Error(`Query ${response.status}: ${await response.text()}`);
    }
    return await response.json();
  }
  throw new Error("Query retry budget exhausted");
}

type Observation = {
  runId: string;
  windowEnd: string;
  errorCount: number | null;
};

const threshold = 3;
const fixtures: Observation[] = [
  {
    runId: "nightly-candidate-a",
    windowEnd: "2026-12-02T02:10:00Z",
    errorCount: 3,
  },
  {
    runId: "nightly-candidate-a",
    windowEnd: "2026-12-02T02:10:00Z",
    errorCount: 3,
  },
];

const delivered = new Set<string>();

async function check(observation: Observation): Promise<void> {
  const { runId, windowEnd, errorCount } = observation;
  if (errorCount === null) {
    throw new Error(`Detection unavailable for ${runId} at ${windowEnd}`);
  }
  if (!Number.isSafeInteger(errorCount) || errorCount < 0) {
    throw new Error("Expected a nonnegative integer error count");
  }
  if (errorCount < threshold) return;

  const noticeId = JSON.stringify([runId, windowEnd, threshold]);
  if (delivered.has(noticeId)) return;

  console.log(JSON.stringify({
    noticeId,
    runId,
    windowEnd,
    errorCount,
    action: "Inspect run logs; verify active output before rollback",
  }));
  delivered.add(noticeId);
}

for (const observation of fixtures) {
  await check(observation);
  await pause(100);
}

if (process.env.RUN_LIVE === "1") {
  console.log(JSON.stringify(await queryMetrics()));
}
```

The 100 ms delay keeps the probe quick. It isn't a production polling recommendation. The repeated fixture checks that a second observation of the same completed window doesn't produce another notice within this process. Change the second window identifier and it becomes a distinct decision. Change a count to null and the probe fails visibly. Only set the live URL from the trusted service discovery: the request sends your bearer token to that URL.

This is the part worth testing before adding credentials. The threshold is inclusive, the notification identity includes the run and window, and the suggested action asks for inspection rather than changing serving state. None of those rules needs a vendor SDK.

A production adapter still has work to do: validate its response, select a completed observation window, and supply the normalized record. Keep the aggregation definition stable across checks. If an error metric and an error search describe the same events, summing them can count the same failure twice; use one as the threshold input and the other as supporting evidence unless their relationship is established.

## What I would change at scale

Replace the in-memory set with durable delivery state. The sample forgets notices after a restart, and a real provider can accept a message just before the worker loses its acknowledgment; use provider-supported idempotency where available and define how duplicate notices are handled. This is a delivery design constraint, not a reason to let the detector mutate deployment state.

Move long-running detection work behind a queue, with cron only initiating the check. Record the run and observation window in the work item, keep processing idempotent, and make the notification link to evidence that remains available for the rollback decision. The deployment system should validate current activation state again at execution time.

Keep the configuration boring. One explicit threshold and a defined window beat a collection of undocumented switches. Add more conditions only when a replayable example demonstrates why the current rule makes the wrong decision.

## Compare tools by the decision they must support

Healthchecks, a metrics-query API, and a full incident workflow answer different questions. The practical comparison starts with the nightly job's failure modes, then asks how much evidence and routing the team needs. The following are selection roles, not comparative benchmark results.

| Option | Relevant role | Trade-off for this pipeline |
| --- | --- | --- |
| Healthchecks | Detect missed scheduled work through heartbeat checks | Useful for a job that stays silent; keep structured error investigation in the log workflow. |
| Prometheus with Alertmanager | Evaluate metric alert rules and route resulting alerts | Consider it when rules and routing deserve their own system; budget for configuring that system and joining alerts to run evidence. |
| Grafana Alerting | Organize alert evaluation and notification policies around supported data sources | Useful when an existing Grafana workflow is the natural investigation entry point; validate the data-source fit before building around it. |
| Sentry | Investigate captured application errors | Consider it when exception investigation drives the response; a missed scheduled run still needs a heartbeat signal. |

These roles can overlap in a deployment. A heartbeat tool can cover a missed nightly start while a query worker inspects failures from runs that did execute. Prometheus and Grafana have their own documented alerting workflows; consult those interfaces rather than assuming they accept the same queries as a REST service.

Choose the small polling worker when a count, a completed window, and searchable run evidence are enough for the operator to decide. Choose a dedicated alerting workflow when maintaining routing and delivery state becomes the larger job. In either case, verify the active output again before restoring an older index. A threshold crossing carries evidence. It doesn't carry permission to roll back.

## References

- Healthchecks documentation: https://healthchecks.io/docs/
- Prometheus alerting overview: https://prometheus.io/docs/alerting/latest/overview/
- Grafana Alerting documentation: https://grafana.com/docs/grafana/latest/alerting/
- Sentry error monitoring documentation: https://docs.sentry.io/product/issues/
- Martin Fowler, Feature Toggles: https://martinfowler.com/articles/feature-toggles.html
