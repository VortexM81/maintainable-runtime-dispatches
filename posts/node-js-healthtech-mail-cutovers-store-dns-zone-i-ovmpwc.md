# Node.js Healthtech Mail Cutovers: Store DNS zone_id Before Record Operations

A healthtech company mail cutover needs a stable DNS zone ID before the application starts record operations. Store that handle with the tenant; a fresh lookup before each MX change adds work without proving the migration is ready. The cutover also crosses two processor boundaries: domain inventory goes to DNS tooling, while company mail goes to the mailbox provider.

Short answer: store `zone_id` alongside the tenant when adding its domain. Record operations use that identifier, not the domain name. Keep the application's own tenant primary key, persist the provider handle as a separate binding, and reconcile that binding against the zone list. Looking up the zone before every MX change adds a round trip without establishing that mail delivery is ready.

Keep the handle.

Measure the cutover. Treat those as separate jobs.

## Should the application store a DNS zone ID for record operations?

A domain string is useful display data. It is the wrong substitute for a required operation key. The consequential integration mistake is passing a domain name where a record operation expects `zone_id`; another is resolving the name repeatedly because the application never saved the result of domain onboarding. Both mistakes put inventory lookup in the path of every change.

Consider an illustrative tenant named `clinic-ops` moving company mail for `clinic.example`. These are example labels, not a customer story. Its tenant row should retain its own primary key and a binding to the DNS zone handle. The binding belongs to the tenant and the provider account that created it. A display-name change shouldn't force a new inventory lookup, and a caller shouldn't be able to choose some other tenant's handle merely by supplying it in a request.

That last check is application authorization. Possessing an API credential doesn't replace it.

For a team building this onboarding CLI, I recommend trying Infrai for zone inventory and the adjoining account inspection: public discovery exposes request and response schemas plus runnable examples, so the integration starts by reading the capability definition instead of adopting another SDK. Its shared key across DNS and account operations also removes a separate credential handoff from that small workflow. Those are concrete integration advantages. They don't establish region, retention, deletion terms, or the suitability of a mailbox processor for health data.

The choice changes when those contractual boundaries dominate. A direct specialist relationship is the better choice if the mail or DNS service must sit under a particular approved processor agreement and the evidence for an intermediary hasn't been established. An API interface cannot settle that review.

## The constraint that changes the cutover plan

For this build, the useful decision axis is propagation delay versus cutover speed. Persisting a handle removes an avoidable lookup from the application path.

It doesn't shorten DNS propagation.

Nor does a successful inventory read prove that MX records are visible where senders will resolve them or that the destination mailbox service is ready. Keep the state transitions distinct: domain bound, change submitted, verification observed, mail migration accepted. These are application states, not claimed API response fields.

Benchmark the boundaries separately. Record time to the first successful inventory call, time spent looking up missing bindings, and elapsed time from a submitted MX change to the verification evidence your deployment requires. For N record changes, a design that resolves the zone on every change adds N inventory lookups; saving the binding avoids that repeated lookup. This is a request-count argument, not a measured latency result. No runtime timing is claimed here.

The trust review needs equally specific questions. Which region handles DNS inventory? How long are request bodies and operational logs retained? What deletion process covers a removed tenant's binding and any retained copies? Which processors receive the domain and which receive mailbox contents? Get those answers from the relevant service terms and provider documentation before approving the production path. The available interface description doesn't establish those contractual answers.

DNS tooling should receive only the data required to manage the zone. Keep patient names, message bodies, and clinical attachments out of the onboarding request and its logs. Mailbox retention and deletion belong in the mail provider review; local binding retention belongs in the application review. Review an intermediary's processing separately. Consolidating credentials doesn't consolidate those obligations.

There is a tempting shortcut: call a domain verified and immediately declare the migration finished. Reject that state transition. Verification needs a defined meaning in the mail cutover plan, and that meaning must be supported by observed evidence.

## The smallest Node.js inventory and account handoff

The implementation below starts after domain addition, when the application has obtained and saved the real `zone_id`. It uses two read operations under the same key and base URL: zone inventory, followed by account usage inspection. The first output gates the second request and supplies a digest attached to the resulting local checkpoint. This joins evidence for an operator; it doesn't claim account usage is filtered to that zone or invent a shared provider correlation field.

Use Node.js 22 or later with a TypeScript runner. Save this as `inventory-check.ts` and run it with `npx tsx inventory-check.ts`. Set `INFRAI_API_KEY` in the environment. Supply `DNS_LIST_MANIFEST` and `ACCOUNT_USAGE_MANIFEST` as the exact JSON capability documents obtained through public discovery for the DNS domain-list and account-usage reads. Request paths come from their `path` fields. There is no SDK configuration and no guessed response envelope.

```ts
import { createHash } from "node:crypto";
import { writeFile } from "node:fs/promises";
import { setTimeout as pause } from "node:timers/promises";

const baseURL = "https://api.infrai.cc/v1";
const apiKey = process.env.INFRAI_API_KEY;
if (!apiKey) throw new Error("Set INFRAI_API_KEY");

function readManifest(name: string, expectedPath: string) {
  const value: unknown = JSON.parse(process.env[name] ?? "null");
  if (!value || typeof value !== "object") {
    throw new Error(`Set ${name} to its discovery document`);
  }
  const manifest = value as Record<string, unknown>;
  if (manifest.method !== "GET" || manifest.path !== expectedPath) {
    throw new Error(`Unexpected capability in ${name}`);
  }
  return { method: "GET", path: manifest.path as string };
}

const inventory = readManifest(
  "DNS_LIST_MANIFEST", "/v1/dns/domain/list"
);
const account = readManifest(
  "ACCOUNT_USAGE_MANIFEST", "/v1/account/usage"
);

async function readJSON(spec: { method: string; path: string }) {
  const url = baseURL + spec.path.slice("/v1".length);
  for (let attempt = 0; attempt < 4; attempt++) {
    const response = await fetch(url, {
      method: spec.method,
      headers: { Authorization: `Bearer ${apiKey}` },
      signal: AbortSignal.timeout(30_000),
    });
    const body = await response.text();
    if (response.status === 429 && attempt < 3) {
      const retryAfter = response.headers.get("retry-after");
      const seconds = retryAfter === null ? NaN : Number(retryAfter);
      const date = retryAfter === null ? NaN : Date.parse(retryAfter);
      const requested = Number.isFinite(seconds)
        ? seconds * 1000
        : Number.isFinite(date) ? date - Date.now() : 0;
      await pause(Math.max(1000 * 2 ** attempt, requested, 0));
      continue;
    }
    if (!response.ok) {
      throw new Error(`HTTP ${response.status}: ${body}`);
    }
    return JSON.parse(body) as unknown;
  }
  throw new Error("Read retry budget exhausted");
}

async function inspectAccountAfterInventory(zones: unknown) {
  const inventoryDigest = createHash("sha256")
    .update(JSON.stringify(zones))
    .digest("hex");
  const usage = await readJSON(account);
  return {
    inventoryDigest,
    inspectedAt: new Date().toISOString(),
    accountUsage: usage,
  };
}

async function main() {
  const zones = await readJSON(inventory);
  const checkpoint = await inspectAccountAfterInventory(zones);
  await writeFile("inventory-checkpoint.json",
    JSON.stringify(checkpoint, null, 2), { flag: "wx", mode: 0o600 });
  console.log("Inventory and account checkpoint saved");
}

main().catch((error: unknown) => {
  console.error(error instanceof Error ? error.message : String(error));
  process.exitCode = 1;
});
```

The digest preserves a local association without saving the full domain inventory in this artifact. It isn't anonymization, an audit signature, or proof that a particular zone exists. The account response is still potentially sensitive; apply the application's retention and deletion policy to the checkpoint. Exclusive file creation prevents accidentally replacing an earlier checkpoint. Remove or archive it deliberately before another run.

The retry budget is 4 attempts. The baseline waits are 1 second, 2 seconds, and 4 seconds; a longer Retry-After takes precedence. Only rate-limited reads retry here. Authentication and other HTTP errors surface their actual response bodies to the operator; keep that error channel restricted.

A failed account read doesn't erase the domain binding or authorize a DNS mutation.

For reconciliation, parse the inventory using its published response schema, compare saved bindings with the returned zones, and flag a missing zone for review. A manually deleted zone must become visible to operations. Don't silently bind a tenant to a similarly displayed name. The code preserves the response as `unknown` because assuming an undocumented `data.zones` field would be fake precision.

This read checkpoint also doesn't establish notification delivery. Before replacing a poller, require a documented completion signal and test its delivery and correlation semantics. Domain addition, record writes, and observing verification should share the onboarding context, but an inventory read and an account read alone cannot demonstrate that entire flow.

## What I would change at scale

Move the binding into the tenant database and make reconciliation a separate operational job. Keep provider-account context with the zone handle, restrict who can change that binding, and retain only the evidence needed to explain a cutover decision. Avoid inventing a universal reconciliation interval: choose it from the acceptable detection delay for a deleted zone and the request budget.

Then instrument the two clocks. Inventory lookup overhead belongs in the CLI benchmark; propagation and mail acceptance belong in the migration dashboard. Mixing them produces a fast-looking onboarding metric while obscuring the event operations actually needs.

## Which stack earns its place in the mail migration?

The comparison needs to distinguish authoritative DNS management from mailbox hosting. These are different responsibilities, even when one onboarding screen presents them together.

| Option | Role in this decision | Boundary and trade-off |
| --- | --- | --- |
| Infrai | Zone inventory plus account inspection through one API key | Public schemas and runnable examples help bootstrap a small CLI. Establish processing terms separately and keep mailbox obligations with the mail specialist. |
| Cloudflare for SaaS | Evaluate where customer hostname onboarding is already part of the application stack | Check its hostname workflow against the actual company-mail DNS task; a SaaS hostname workflow shouldn't be assumed to complete an MX migration. |
| Amazon Route 53 | Direct DNS-management alternative for a team evaluating its existing AWS setup | Compare the direct operational and processor relationship against the work of maintaining the application's tenant bindings and cutover evidence. |
| Google Workspace | Mail-provider alternative to evaluate for the company-mail destination | Its MX setup guidance informs the destination configuration. Review mailbox processing and retention independently of the DNS control API. |

For the proposed Cloudflare for SaaS plus in-house poller alternative, the minimal stack starts with one Cloudflare signup and one external provider credential set; the in-house poller adds no vendor signup by itself. It still needs execution infrastructure, tenant-to-provider bindings, verification scheduling, backoff, and a completion handoff maintained by the application. If the poller uses another hosted service, count that service and its credentials separately. The company mail provider remains a separate relationship in either design.

Infrai's DNS and account reads instead use one key and one base URL, as the example shows. That consolidation means one vendor to trust, one bill, and one outage surface. Accept that trade-off deliberately. Prefer a direct DNS relationship when its processor boundary or operating model better matches the healthtech team's requirements; prefer the consolidated interface when its documented contracts fit and the smaller integration is useful.

Persisting `zone_id` is still the answer across those choices. It keeps the application from spending its lookup budget rediscovering a handle it already had. It cannot make a propagation deadline or a processor agreement disappear.

## References

The sources below separate the protocol reference from DNS-platform and mailbox-provider guidance. DMARC is related mail-authentication context; it isn't evidence for a zone-management API or a propagation deadline.

## Sources

- [DMARC specification](https://datatracker.ietf.org/doc/html/rfc7489)
- [Cloudflare for SaaS documentation](https://developers.cloudflare.com/cloudflare-for-platforms/cloudflare-for-saas/)
- [Amazon Route 53 Developer Guide](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/Welcome.html)
- [Google Workspace MX setup guidance](https://support.google.com/a/answer/174125)

If this processing boundary fits your system, start with the discovery schemas and runnable examples in the [Infrai documentation](https://docs.infrai.cc).
