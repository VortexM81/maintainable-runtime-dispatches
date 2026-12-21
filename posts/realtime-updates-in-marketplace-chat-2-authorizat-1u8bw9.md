# Realtime Updates in Marketplace Chat — 2 Authorization Checks Before Batch Publish

| Choice | Use it in this design when | Trade-off |
| --- | --- | --- |
| Individual publish | A message needs its own authorization decision and receipt | More publish calls to track |
| Batch publish | Several authorized messages share a destination and delivery policy | Fewer calls, but item failures still need separate handling |

TL;DR: Start with individual publish for marketplace chat rooms that must survive reconnects. Add batching behind the server's authorization boundary when measurements justify it. For many simultaneous realtime updates in Node.js, batch publish versus individual publish is a packaging decision; neither choice establishes permission to enter a room or recover its history.

Consider a marketplace support dashboard showing several buyer–seller conversations. A browser may display multiple rooms, but that does not give its token permission to publish into every room it can name. The proposed design has 2 trust boundaries: accepting a live message and authorizing a reconnect replay. Apply the same room policy at both.

## Should simultaneous realtime updates use batch publish across different room permissions?

It shouldn't. A batch containing a valid message for one room must not authorize another message for a different room. Treat every item as a separate claim about the sender, destination, and operation. The server derives the principal from authenticated credentials, checks current room membership, and only then groups accepted messages for transport. A room identifier supplied by the browser is input to that check, never evidence that the check passed.

Check every item.

For this contract, an application token identifies a principal and an allowed operation; the application also consults current membership before accepting a chat message. A broad dashboard view is not a reason to hand the browser a broad publishing credential. Support staff reading a conversation and a buyer sending a message are different permissions. Keep that distinction explicit in the service interface, even if both actions originate from the same screen.

This is the first decision criterion: can the server authorize and account for every item before packaging it? If the answer is unclear, keep individual publishing. Batching is a poor place to hide missing access checks.

The concrete trap is a batch with one permitted room and one forbidden room. A handler that checks only the first destination turns that input into a cross-room authorization bypass. The acceptance test should inspect both the response and the stored records: rejecting the forbidden item is insufficient if it was already appended. For a batch containing mixed permissions, this note chooses independent item outcomes. An all-or-nothing application contract is another valid choice, but it needs its own implementation and tests.

Avoid configuration bloat here. One membership policy used by live publish and replay is easier to inspect than two similar policies with different exceptions.

## A reconnect cursor needs its own authorization check

The second criterion is recovery. In this proposed contract, a cursor identifies a position in a room's durable history. It grants no access. When a browser reconnects, the server authenticates it again, verifies current read permission, and then evaluates the requested cursor inside that room. A client that retained yesterday's cursor after losing membership must not receive today's conversation.

Batch size cannot fix that.

Define a publish receipt to mean that the application has durably accepted that particular message. It does not mean that every connected recipient has displayed it. Give each accepted message a stable server identity and a room-local position. Also retain a client request identifier for retry deduplication, scoped to the authenticated sender and room. Those are proposed application semantics, not promises made by a transport standard.

Now consider a connection dropping after storage succeeds but before the receipt arrives. The browser cannot infer rejection from silence. On retry, the storage layer must recognize the same scoped request identifier and return the original acceptance result. Require that lookup and append to happen atomically; a read followed by an unprotected insert leaves a race between concurrent retries. Two retries in one batch should not become two chat messages.

A reconnect must also bridge history and live delivery. One possible protocol establishes a room subscription with a server-issued history boundary, replays through that boundary, then drains buffered events after it. Specify ordering and deduplication at the join. Test a message arriving while replay is in progress, because a successful history request alone doesn't establish that the handoff has no gap. If the cursor is outside retained history, return an explicit recovery response and require a fresh authorized snapshot. Don't silently skip the missing interval.

These choices add storage and protocol work. They also make the publishing comparison meaningful: benchmark a system that can recover its accepted messages, rather than a loop that only counts successful transport calls.

## Keep the implementation boundary small

The following TypeScript sketch handles acceptance. It uses an injected policy and durable store, so the authorization rule can be exercised without a running transport. Every type here belongs to the proposed application contract. This is not an SDK API or a complete replay implementation.

```ts
type Principal = { subject: string };
type Input = {
  room: string;
  requestId: string;
  text: string;
};
type Receipt = { messageId: string; position: string };
type Outcome =
  | { index: number; status: 'accepted'; receipt: Receipt }
  | { index: number; status: 'forbidden' | 'retry' };

interface Policy {
  canSend(principal: Principal, room: string): Promise<boolean>;
}

interface DurableStore {
  // Atomically deduplicate by sender, room, and requestId.
  // Persist accepted messages and pending delivery together.
  acceptOnce(input: Input & { sender: string }): Promise<Receipt>;
}

async function acceptMessages(
  principal: Principal,
  inputs: readonly Input[],
  policy: Policy,
  store: DurableStore,
): Promise<Outcome[]> {
  const outcomes: Outcome[] = [];

  for (const [index, input] of inputs.entries()) {
    try {
      if (!(await policy.canSend(principal, input.room))) {
        outcomes.push({ index, status: 'forbidden' });
        continue;
      }

      const receipt = await store.acceptOnce({
        ...input,
        sender: principal.subject,
      });
      outcomes.push({ index, status: 'accepted', receipt });
    } catch {
      // Acceptance may be uncertain; retry with the same requestId.
      outcomes.push({ index, status: 'retry' });
    }
  }

  return outcomes;
}
```

The principal must come from the server's authentication layer. Validate payload shapes and enforce request limits before invoking this function. The store interface deliberately requires persistence of both the message and pending delivery: a separate worker can publish accepted records and retry delivery without asking the browser to resubmit them. That worker may group records only after respecting their authorized destination and ordering requirements. Its batch result still needs an outcome for each record.

The loop is serial to keep this example's acceptance order visible. It is not a throughput claim. A production implementation can partition work by room, but should preserve the room-order contract it exposes to clients. Likewise, this sketch assumes authorization is valid for the acceptance operation; a system requiring immediate membership revocation must coordinate the policy check with the write. Moving an access check into a helper does not solve that race.

The useful DX target is one submission interface, stable receipt semantics, and a separately testable recovery protocol. Don't make callers understand transport batch identifiers to retry a single message.

## When is batching worth the extra machinery?

Batching is the runner-up for this chat design. It becomes attractive when authorized messages accumulate at the server and the measured reduction in publish overhead outweighs the added waiting time. An explicit size cap and a flush deadline belong in that experiment. A sparse room should not wait indefinitely for unrelated rooms to become busy.

Measure before tuning.

Use synthetic marketplace conversations and keep the accepted message count, payload distribution, room distribution, and permission mix fixed across runs. Compare individual publishing with a bounded batch policy. Record acceptance latency and recipient visibility latency separately, including tail latency; also count publish attempts, retries, duplicate deliveries, authorization denials, and replay completion time. Publish the workload and measurement method alongside any results. There are no measured results claimed here.

Three tests earn their place before a rollout: a mixed-permission submission, a lost acceptance response followed by a retry, and a disconnect during the replay-to-live handoff. Add membership removal between disconnect and replay. For each case, assert the permitted stored messages and the recipient's final conversation, rather than stopping at a successful response code. A useful local harness lets a developer interrupt these boundaries deterministically; manually toggling network connectivity is too imprecise for repeatable comparisons.

Roll out the grouping worker behind a server-side switch while retaining the same message identities and receipts. Correlate delivery attempts with accepted records in logs, but avoid logging message bodies or credentials. Track pending-delivery age so an apparently healthy acceptance path cannot hide a stalled publisher. Storage retention and replay traffic belong in the resource budget alongside publish requests; a lower request count alone is not enough to choose a design.

For a small marketplace chat workload, individual publishing keeps failure accounting straightforward. For a busy support dashboard, server-side batching can be a useful optimization after scoped acceptance and authorized replay are established. Keep those contracts stable so changing the packaging does not change who can send, who can recover, or what an acceptance receipt means.

## References

The WebRTC specification describes transport facilities, including data channels. It is useful background for separating transport behavior from application contracts. It does not establish the room membership, durable receipt, retry identity, or replay protocol proposed in this note; those remain explicit requirements for the application to implement and verify.

## Further reading

- W3C WebRTC 1.0: https://www.w3.org/TR/webrtc/
