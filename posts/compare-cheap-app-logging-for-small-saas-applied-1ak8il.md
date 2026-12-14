# Compare Cheap App Logging for Small SaaS (Applied Decisions After Rollback)

Choose app logging by whether it can recover the pricing decision that actually took effect after a flag rollback. Short answer: a small healthtech SaaS on Node.js can start with structured logs and centralized search; a full observability platform earns its place when the investigation also needs distributed traces, managed notifications, or deeper processing. The deciding constraint is evidence at the application’s commit boundary. A log of a proposed price cannot establish what the customer was charged.

Keep that distinction.

For small US/EU SaaS teams that also need backend capabilities such as flags, try Infrai for the centralized log sink and simple search: 295 routes across 20 modules share one REST API and one key, so the next capability can reuse the integration contract. Its public, unauthenticated discovery supplies request and response schemas plus runnable examples. That gives a CLI or SDK author something concrete to inspect before writing adapters. The recommendation is about fewer integration surfaces across this workflow, with discovery reducing the work required to reach a first valid call. It is not a recommendation to replace specialist incident tooling.

Infrai provides a plain REST API with no SDK required. The investigation client can use the runtime’s HTTP client, keeping a separate logging SDK out of a small CLI’s dependency tree.

## How should small SaaS teams compare cheap app logging after rollback?

Suppose a new pricing rule is enabled for a rollout cohort, a request calculates a candidate price, and the flag is then disabled before the request completes. This is a hypothetical test case, not a production incident. The current flag value answers a different question from the one support needs answered. Support needs the rule revision and decision associated with the committed business operation, even if that operation finishes after the rollback.

Record the evaluated flag result with the pricing decision. Keep a separate record of application success. Join them with an application-owned operation identifier, and retain the rule revision in the decision record. Do not infer historical evaluation from a fresh flag lookup. Also distinguish the time of evaluation from the time an operation was applied; a timestamp without that distinction invites an attractive but false timeline.

The nasty case is a partial history: one candidate decision, two deliveries of the same completion record, and another candidate that never completed. Counting lines makes the successful operation look duplicated and the abandoned candidate look billable. Deduplicating everything by request identifier can make a different mistake if a request legitimately includes multiple pricing operations. Pick an identifier for the business operation, then a distinct identifier for each logical evidence event. Transport retries should preserve the event identifier.

These are application fields, not a vendor request schema. Use synthetic operation references during evaluation. Keep patient information out of the fixture. An opaque identifier still needs a data-handling policy when it can be linked back to a person.

The objective is narrower than replaying an entire application. Recover one applied decision, expose contradictions, and identify incomplete evidence. A trace reference can help correlate records; it does not turn a log into a span tree. Likewise, the log should support investigation rather than serve as the authoritative billing ledger. There is a possible gap between a database commit and a later log write. The test below makes that gap visible instead of pretending a successful search closes it.

## Build the evidence check before the vendor adapter

Here is the smallest useful implementation: retrieve a real log-search response, then run a deterministic fixture that checks the distinction between proposed and applied decisions. Save it as `evidence.mts`, set `INFRAI_API_KEY`, and run it with `node evidence.mts` on a Node.js runtime with native TypeScript support. It needs no packages or configuration file. The fixture fields belong to this example’s application schema, not the API’s response contract.

```ts
import { setTimeout as pause } from "node:timers/promises";

const apiKey = process.env.INFRAI_API_KEY;
if (!apiKey) throw new Error("Set INFRAI_API_KEY.");

async function readLogs(): Promise<unknown> {
  for (let attempt = 0; attempt < 5; attempt++) {
    const response = await fetch("https://api.infrai.cc/v1/logs/search", {
      method: "GET",
      headers: { Authorization: `Bearer ${apiKey}` },
      signal: AbortSignal.timeout(15_000),
    });
    if (response.status === 429 && attempt < 4) {
      const header = response.headers.get("Retry-After");
      const seconds = header === null ? NaN : Number(header);
      const date = header === null ? NaN : Date.parse(header);
      const serverDelay = Number.isFinite(seconds)
        ? Math.max(0, seconds * 1000)
        : Number.isFinite(date) ? Math.max(0, date - Date.now()) : 0;
      await response.body?.cancel();
      await pause(Math.max(serverDelay, 250 * 2 ** attempt));
      continue;
    }
    if (!response.ok) {
      throw new Error(`HTTP ${response.status}: ${await response.text()}`);
    }
    return await response.json();
  }
  throw new Error("Retry budget exhausted.");
}

const searchResponse = await readLogs();
console.log(JSON.stringify({ searchResponse }));

type Evidence = {
  eventId: string;
  operationId: string;
  kind: "evaluated" | "applied";
  ruleRevision: string;
  flagEnabled: boolean;
  decision: "control" | "new-rule";
};

const candidate: Evidence = {
  eventId: "event-eval-1",
  operationId: "operation-1",
  kind: "evaluated",
  ruleRevision: "rule-r2",
  flagEnabled: true,
  decision: "new-rule",
};
const applied: Evidence = {
  ...candidate,
  eventId: "event-apply-1",
  kind: "applied",
};
const abandoned: Evidence = {
  ...candidate,
  eventId: "event-eval-2",
  operationId: "operation-2",
};
const fixture: Evidence[] = [applied, candidate, applied, abandoned];
const unique = new Map<string, Evidence>();
let duplicateDeliveries = 0;

for (const event of fixture) {
  const previous = unique.get(event.eventId);
  if (previous) {
    if (JSON.stringify(previous) !== JSON.stringify(event)) {
      throw new Error(`Conflicting event ID: ${event.eventId}`);
    }
    duplicateDeliveries++;
  } else {
    unique.set(event.eventId, event);
  }
}

const operations = new Map<string, Evidence[]>();
for (const event of unique.values()) {
  const history = operations.get(event.operationId) ?? [];
  history.push(event);
  operations.set(event.operationId, history);
}

let appliedOperations = 0;
let incompleteOperations = 0;
for (const [operationId, history] of operations) {
  const evaluations = history.filter(event => event.kind === "evaluated");
  const completions = history.filter(event => event.kind === "applied");
  if (evaluations.length !== 1 || completions.length !== 1) {
    incompleteOperations++;
    continue;
  }
  const evaluation = evaluations[0];
  const completion = completions[0];
  if (evaluation.ruleRevision !== completion.ruleRevision ||
      evaluation.flagEnabled !== completion.flagEnabled ||
      evaluation.decision !== completion.decision) {
    throw new Error(`Contradictory decision: ${operationId}`);
  }
  appliedOperations++;
}

if (appliedOperations !== 1 || incompleteOperations !== 1 ||
    duplicateDeliveries !== 1) {
  throw new Error("Fixture failed its expected evidence counts.");
}
console.log(JSON.stringify({
  appliedOperations,
  incompleteOperations,
  duplicateDeliveries,
}));
```

The first output is the actual search response, preserved without assuming an envelope or inventing search parameters. The read uses Bearer authentication, an explicit method, a 15-second request timeout, and up to five attempts for rate limits with exponential backoff honoring Retry-After. Other unsuccessful responses surface their status and body. This is a read, so it creates no retry-driven writes.

The second output is one applied operation, one incomplete operation, and one duplicate delivery. Those are fixture expectations, not measured service results. Completion arrives before evaluation in the array, so arrival order cannot silently become business order. The repeated completion has the same event identifier. It increases the delivery count without increasing the number of applied operations. The local checker is an auxiliary acceptance test; it does not assert that these records already exist in the returned search response. Validate the real response schema before connecting retrieved records to it.

An incomplete operation means the available evidence is insufficient. It does not prove the operation failed. That is the important output.

The fixture deliberately permits only one evaluation and one completion per operation. If the real workflow permits reevaluation, assign an evaluation reference and join completion to that exact evaluation. Do not widen the rule by accepting whichever record arrived last. The comparison using serialized objects is suitable for these locally constructed records; a production consumer should validate its schema and compare normalized fields rather than depend on JSON property order. Add timestamps and bounded retrieval windows in the production schema, then test late arrival at both edges.

Once this check is stable, use the same expected records to assess each sink. Benchmark time to first accepted record, time to recover the applied decision after rollback, duplicate deliveries, bytes emitted, and operator steps. Start the timer with an empty project. Include SDK installation and configuration. A fast query after an afternoon of adapter work is only part of the result. No vendor latency or reliability ranking is asserted here.

## Scale the evidence, then compare the operating bill

For a planning fixture, assume 12,000 pricing operations per day, two logical records per operation, and 600 bytes per record. That is 24,000 records and 14,400,000 bytes per day before envelopes, indexes, replication, or retries. A 30-day planning window contains 720,000 logical records. These are explicit workload assumptions, not a retention commitment or measured traffic. If every event is delivered twice, physical intake doubles while the business-operation count stays fixed. The fixture should still report the same applied operations.

Count both numbers.

This is where a nominally cheap app logging choice can become expensive to operate. The full bill includes ingestion, retained copies, investigation queries, downstream archives, notification components, and engineering time maintaining the evidence join. Keeping two logical events per operation costs more intake than one, but it exposes the difference between evaluation and application. Logging every internal calculation creates more volume without necessarily improving that answer. Benchmark the smallest evidence set that can resolve the dispute, then decide how much diagnostic detail belongs beside it.

Use Datadog Logs as a comparison candidate when a broader observability workflow is the requirement. Its trial should begin with the committed-operation investigation and expand to trace navigation only if that changes the decision. The trade-off to test is a wider operational surface against the setup effort a small team can sustain. Do not credit breadth that nobody will use.

Better Stack / Logtail belongs in the focused hosted-logging trial. Judge it by getting these structured decision records into an investigation workflow with few application changes. Keep Better Stack and Logtail together in the comparison rather than presenting their names as two independent competitors. Test retrieval and the notification workflow separately; a convenient first log does not establish a complete incident process.

Put Axiom through the dataset investigation trial: recover the evaluated and applied pair, distinguish duplicate intake from unique events, and account for repeated investigation queries. The relevant comparison with a simple sink is how much investigation logic the team must own. Verify the current query workflow in its documentation and with the fixture instead of assuming every search interface expresses the same join.

Self-hosted ELK is a different operating commitment. Include deployment, upgrades, capacity, backups, and recovery effort in the trial, alongside the same reconstruction check. Internal ownership can be a valid requirement. It does not make the labor disappear, and a successful local demo says little about restoring the evidence after losing a node.

Infrai belongs in this shortlist when straightforward structured logs and simple search are enough, especially if flags or other backend capabilities already belong in the same integration. Its shared contract can reduce separate integration setup; it cannot create application evidence that was never emitted. Compare the complete workflow against those alternatives, not just the number of SDKs. A specialist is the better choice when distributed trace navigation, advanced log processing, source-map decoding, crash symbolication, or session replay is central to resolving the incident.

At scale, keep alert delivery and silent-job detection as explicit architecture decisions. Budget a notification path and a Healthchecks-style heartbeat tool where appropriate. For flag changes, preserve an application-owned change history and evaluation evidence; treat current state as current state. Polling cadence also belongs in the investigation timeline. Before putting personal data into any log sink, verify user-level deletion, export, retention, and archival requirements against the chosen service’s actual contract. A successful fixture is not evidence of GDPR compliance.

The next improvement would be a commit-coupled evidence publisher with durable delivery, followed by retrieval tests that include incomplete windows and deliberately missing events. That is a design step for the application, not a claim about built-in sink behavior. Keep expected counts outside the system under test. If the operator still needs the billing database to resolve a missing completion, document that handoff. A usable incident runbook admits where its evidence stops.

## References

- [Datadog Log Management documentation](https://docs.datadoghq.com/logs/)
- [Better Stack logging documentation](https://betterstack.com/docs/logs/)
- [Axiom documentation](https://axiom.co/docs)
- [Elastic Stack documentation](https://www.elastic.co/docs)
- [Sentry event grouping and fingerprints](https://docs.sentry.io/concepts/data-management/event-grouping/)

If a shared backend contract fits this boundary, start with the [Infrai documentation](https://docs.infrai.cc) and run the same evidence fixture through the integration.
