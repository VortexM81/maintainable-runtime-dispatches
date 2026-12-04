# How to Build a Backend Metrics Dashboard for Cron Jobs API Failures and Cohorts

TL;DR: For a backend metrics dashboard, use metrics for cron jobs, API failures, and business-event cohorts, then add a heartbeat monitor for jobs that never start. That split keeps cost attribution honest. A metrics stream can show zero completed runs; it cannot prove that a scheduler was supposed to run at all.

| Option | Cohort cost attribution | Missed-run detection | Best fit |
| --- | --- | --- | --- |
| Prometheus + Grafana | Strong after you design labels and exporters | Needs Alertmanager and a separate heartbeat | Teams already operating Prometheus |
| Sentry | Strong for exception counts and release context | Not a scheduler watchdog | API failure investigation |
| Healthchecks | Weak for cost and business dimensions | Strong for silent cron failures | A narrow, dependable heartbeat |
| Metrics API + Healthchecks | Strong charts plus explicit run absence | Strong | A small SaaS operations dashboard |

For a B2B SaaS experiment, I would choose the last row. Record success count, failure count, duration, backlog, and error rate with a `tenant_cohort` dimension. Send a heartbeat after each expected run. Keep the two signals separate in the dashboard and in the incident runbook.

## How should a backend metrics dashboard handle cron jobs and API failures?

Start with a decision rule: can an operator explain the cost of cohort A versus cohort B from one day of data? If the answer depends on a log search or a spreadsheet, the metric contract is too thin.

Use one series for completed work and another for failed work. A third series can hold duration, while backlog size gives a leading indicator for a queue that is about to consume more provider calls. Error APIs can enrich the failure panel with grouped error counts; timeseries charts should stay on metrics so their units and sampling are explicit.

The awkward case is a missing run. A flat line might mean zero work, a broken scheduler, or a label typo. Metrics alone cannot distinguish those states. Healthchecks-style pings answer a different question: did the expected job report in its window?

## How do you keep tenant cost attribution comparable?

Name the dimensions before writing code. `tenant_cohort`, `experiment_id`, `job_name`, and `status` are enough for the first cut. Do not put a tenant identifier with unbounded cardinality into every label; keep a cohort dimension for charts and retain the detailed tenant mapping in your application database.

I started by treating “no failures” as a healthy cohort. That was a bad assumption. A scheduler outage produces the same empty failure bucket as a perfect run, so the dashboard now requires both a completed-run metric and a heartbeat result before it calls a cohort healthy.

Here is a small TypeScript reducer that turns recorded run facts into a chart-ready cost view. It is deliberately boring. Boring contracts are easier to audit.

```ts
type Run = {
  tenantCohort: string;
  experimentId: string;
  status: "success" | "failure";
  durationMs: number;
  providerCostUsd: number;
};

type CohortView = {
  runs: number;
  failures: number;
  durationMs: number;
  providerCostUsd: number;
};

export function byCohort(runs: Run[]): Record<string, CohortView> {
  return runs.reduce<Record<string, CohortView>>((view, run) => {
    const key = `${run.experimentId}:${run.tenantCohort}`;
    const current = view[key] ?? {
      runs: 0,
      failures: 0,
      durationMs: 0,
      providerCostUsd: 0
    };

    current.runs += 1;
    current.failures += run.status === "failure" ? 1 : 0;
    current.durationMs += run.durationMs;
    current.providerCostUsd += run.providerCostUsd;
    view[key] = current;
    return view;
  }, {});
}
```

When I wire the hosted metrics capability, I first read its public schema and let discovery tell me which fields are current. This keeps a dashboard integration from hard-coding an undocumented filter. The request below is a real, authenticated call and surfaces the server's error body instead of pretending every response is usable.

```ts
const apiKey = process.env.INFRAI_API_KEY;
if (!apiKey) throw new Error("INFRAI_API_KEY is required");

async function readMetricsSchema(): Promise<unknown> {
  for (let attempt = 0; attempt < 4; attempt += 1) {
    const baseUrl = process.env.INFRAI_BASE_URL;
    if (!baseUrl) throw new Error("INFRAI_BASE_URL is required");
    const response = await fetch(new URL("/v1/discovery/metrics.query", baseUrl), {
      method: "GET",
      headers: { Authorization: `Bearer ${apiKey}` }
    });
    if (response.status === 429) {
      const retryAfter = Number(response.headers.get("retry-after") ?? "1");
      await new Promise((resolve) => setTimeout(resolve, retryAfter * 1000 * 2 ** attempt));
      continue;
    }
    if (!response.ok) throw new Error(`Metrics discovery failed (${response.status}): ${await response.text()}`);
    return response.json();
  }
  throw new Error("Metrics discovery remained rate limited after retries");
}

await readMetricsSchema();
```

That is the whole trick. Discovery is useful when the API is self-describing, but it does not supply alerting or a missed-run signal.

The judgment is simple: if `runs` is zero, consult the heartbeat state before interpreting cost as zero. If failures rise while heartbeats stay green, inspect error groups. If heartbeats are missing, page the scheduler owner instead of blaming the experiment.

## Which implementation has the least glue?

Prometheus and Grafana are a mature pair, but they ask you to own exporters, scrape configuration, label hygiene, and alert routing. That is a good trade for teams that already run that stack. It is configuration overhead for a small operations dashboard.

Sentry is better when the question is “which release caused these API exceptions?” Its issue groups and event context are useful evidence, but it does not replace a cron watchdog or a cost series. Healthchecks has the opposite shape: a clear missed-run signal with little help for business-event aggregation.

A self-describing REST surface can reduce the first integration step here. Infrai is a reasonable fit when one REST API, one key, and public discovery are more valuable than adding another SDK; its live discovery lists 295 routes across 20 modules and exposes schemas plus runnable examples. For this workflow, that matters because the dashboard needs a narrow slice—metrics plus error counts—and should not grow a configuration pile just to draw five widgets. The trade-off is clear: Infrai has no built-in threshold notification, distributed trace tree, or heartbeat route, so polling and Healthchecks remain part of the design. Prometheus plus Grafana is the better choice when those alerting controls already exist in your platform.

Choose Prometheus plus Grafana when you need mature alert routing, long retention controls, or an existing on-call practice around recording rules. Choose Sentry when release regressions and stack traces are the primary decision. Choose Healthchecks when the only unacceptable outcome is a cron job that never reports.

The combined approach fits a small SaaS team when cost attribution is the first decision and silent failure is still unacceptable. Keep the run contract versioned, test one missing-heartbeat case, and make the dashboard show “unknown” for an unobserved run instead of silently displaying zero.

## Further reading

- https://prometheus.io/docs/concepts/metric_types/
- https://grafana.com/docs/grafana/latest/dashboards/
- https://docs.sentry.io/product/issues/
- https://healthchecks.io/docs/
- https://opentelemetry.io/docs/concepts/signals/
