# Design a Shared Support Inbox with Safe Ticket Claiming

## Interviewer prompt

**Interviewer:** Design a shared inbox for a customer-support platform. Upstream services create tickets, agents browse unassigned tickets, and an agent can claim a ticket before responding. During a major incident, thousands of agents may refresh the same queue and several may click the same ticket at once. An agent must know whether the claim actually succeeded.

### Targeted clarifying questions

| Candidate | Assumed interviewer answer |
|---|---|
| How do tickets enter the inbox? | An authenticated integration creates a ticket with a stable external ID. It may retry after a timeout. |
| Is the queue strict FIFO? | No. Browse approximately oldest first, and let agents select any ticket. No global assignment fairness guarantee. |
| Can two agents collaborate on a ticket? | Not in this exercise. One active owner. An agent can close a ticket they own; transfers and reopening are out of scope. |
| Can the list lag behind a claim? | Yes, briefly. A stale list row can lead to a claim conflict, but the authoritative claim result must be correct. |
| What scale and failure should we design for? | 30,000 list requests/s and 4,000 state-changing requests/s across tenants. During an incident, one queue may receive 12,000 list requests/s. Survive the loss of one availability zone. |

*Difficulty: intermediate. Focus: transactional consistency, read models, and incident traffic. The headings give the speaking budget; the examples and failure traces are study material. This walkthrough uses [Hello Interview’s Delivery Framework](https://www.hellointerview.com/learn/system-design/in-a-hurry/delivery) to build a working baseline one operation at a time before adding scale and reliability mechanisms.*

## 1. Requirements (~5 minutes)

**Core functionality**

1. Accept a new ticket once for an integration’s external ID, even if the integration retries.
2. Let authorized agents browse unassigned tickets in a queue with cursor pagination.
3. Let an agent claim an unassigned ticket and later close it. Exactly one agent can win the claim; conflicting callers get an explicit result.

**Non-functional targets**

| Dimension | Target |
|---|---|
| Browse performance | p99 under 150 ms at 30,000 list requests/s, including the 12,000 requests/s hot queue. |
| Write performance | p99 under 200 ms for successful writes and expected conflicts at 4,000 state-changing requests/s across tenants in steady state. |
| Browse freshness | At least 99% of committed changes reflected in fresh first-page reads within 5 seconds at design load, measured with probes whose ticket belongs on the tested page. |
| Single-zone failure | No acknowledged ticket state changes lost; restore write serving within 30 seconds in a single-zone failure drill. |

**Consistency and availability.** The ticket is authoritative: a successful claim or close takes effect at one committed point, and a direct ticket read after that acknowledgment sees the committed state or a later one. When the database cannot safely commit, return a retryable error. Browse is eventually consistent, not a reservation. If the read model is more than 30 seconds behind or cannot establish its freshness, mark the list stale; authoritative actions still require their own checks. We do not build email delivery, chat, routing rules, attachments, or cross-region failover.

> **Say aloud:** “Browsing helps you find work. Only the claim transaction tells you that the work is yours.”

## 2. Core entities (~2 minutes)

- **Workspace and queue:** The workspace owns the tickets; a queue groups tickets for a support team.
- **Ticket:** Moves from unassigned to assigned to closed. Queue and creation time are fixed in this exercise.
- **Principal:** An integration or agent authenticated by the platform, with grants for specific queues.
- **Operation receipt:** A durable record of an idempotent write outcome, so a lost response does not become an ambiguous second action.

I would not introduce a separate assignment entity yet. With no transfers or reopening, the owner belongs on the ticket. If assignment history becomes a requirement, I can add a history table without changing the claim invariant.

## 3. API or system interface (~5 minutes)

Authenticate the caller and derive its workspace, integration ID or agent ID, and queue grants from its credential and membership. A queue or ticket ID selects a resource; it does not authorize access. Claim requests never take an agent ID from the body.

### Create a ticket

```http
POST /v1/queues/billing/tickets
Authorization: Bearer <integration-token>
Content-Type: application/json

{"external_id":"case-902","subject":"Duplicate invoice"}
```

```http
HTTP/1.1 201 Created
Content-Type: application/json

{"ticket_id":"t902","status":"unassigned","version":1}
```

Retrying the same integration-scoped external ID with the same create payload returns the original ticket identity; conflicting reuse returns `409`. Creation authorization is checked for the requested queue.

### Browse unassigned tickets

```http
GET /v1/queues/billing/tickets?status=unassigned&limit=50
Authorization: Bearer <agent-token>
```

```json
{"items":[{"ticket_id":"t902","subject":"Duplicate invoice","version":1}],
 "next_cursor":"<opaque-page-cursor>","stale":false}
```

The cursor encodes the last sort position and is bound to the workspace and queue. Each page is a fresh read at that position, not part of a stable snapshot. A disappearing row is normal; refreshing the first page is how an agent revisits the current head of the queue.

### Claim or close

```http
POST /v1/tickets/t902/claim
Authorization: Bearer <agent-token>
Idempotency-Key: claim-e4
Content-Type: application/json

{}
```

```json
{"ticket_id":"t902","status":"assigned","owned_by_me":true,"version":2}
```

A competing agent gets `409` with `{"code":"not_unassigned"}`. `POST /v1/tickets/t902/close` likewise takes an idempotency key; the current owner gets `200` with `{"ticket_id":"t902","status":"closed","version":3}`. A receipt replay returns the original operation outcome within the 24-hour retry window, not necessarily the latest ticket state. For current state, use authorized `GET /v1/tickets/t902`. Reusing a key with different semantics returns `409`.

## 4. Data flow

Create or transition a ticket in the authoritative store → update the browse view → read candidate tickets from that view → validate each claim against the authoritative ticket. In the baseline, the view is a database index. At scale, it becomes a separate read model.

## 5. High-level design (~10–15 minutes)

Start with stateless APIs and one multi-zone relational database. This already satisfies the feature requirements. It does not assume that the database can sustain the entire incident workload.

```mermaid
flowchart LR
    I[Integration] --> A[Inbox API]
    U[Support agent] --> A
    A --> D[(Ticket database)]
    D --- Q[Open queue index]
    D --- R[Operation receipts]
```

**Operation 1: Create.** After authorization, insert a ticket with `workspace_id`, `queue_id`, `ticket_id`, `integration_id`, `external_id`, `subject`, `created_at`, `status`, `owner_id`, and `version`. Enforce a unique key on workspace, integration, and external ID. Store a canonical create-payload fingerprint so a retry still compares against the original input after the ticket changes. Return the recorded ticket identity only after commit. If two matching creates race, the unique constraint chooses the existing record instead of creating a duplicate.

**Operation 2: Browse.** Index unassigned tickets by `(workspace_id, queue_id, created_at, ticket_id)`. Read the first 50 rows in ascending order. To fetch the next page, seek strictly after the last `(created_at, ticket_id)` pair. This is keyset pagination: the next read starts at a known position instead of discarding thousands of rows with an offset. The ticket ID makes ties deterministic. A claim removes the ticket from this index as part of the transaction.

**Operation 3: Claim or close.** After authorization, claim by conditionally changing `unassigned` to `assigned`, setting `owner_id` to the authenticated agent, and incrementing `version`. A conditional update combines checking and modifying state in one database operation; do not read the state and later overwrite it. Close uses a condition on both `assigned` and the authenticated owner. A transaction serializes attempts that reuse the same scoped key and stores the resulting receipt atomically with the transition. A receipt contains `workspace_id`, `principal_id`, `operation_key`, a request fingerprint, outcome, and expiry; the fingerprint includes the action and ticket. If the API crashes after commit, the retry reads the receipt. If it crashes before commit, neither the receipt nor the transition exists.

> **Interviewer:** Both agents saw version 1 on the list. Can both claim it?
>
> **Candidate:** “No. The database checks the current row as part of the update. Once the first claim commits, the second update no longer matches the unassigned condition.”

## 6. Deep dives (~10–15 minutes)

### A. Keep refresh traffic off the write database

**Where the baseline breaks.** A single hot queue receives 12,000 first-page requests/s in the worst case. At 50 rows a page, that's 600,000 row results/s for mostly the same window. Even an efficient index doesn't eliminate repeated reads and serialization. More importantly, a refresh storm competes with claims for the same database resources.

**Compare options.** Read replicas isolate some work but still repeat the same query and can lag. Caching the first page is easy, but fetching it from the writer and invalidating on every claim makes the cache ineffective precisely when the queue is busy. A separate ordered read model decouples browse traffic and gives us explicit control over replay and lag.

**Choose a projection and a short first-page cache.** A projection is a copy shaped for a particular query, not an authority. Write a full ticket-state event into an outbox in the same transaction as each change. An outbox is a table of changes waiting to be forwarded; a relay publishes them to a durable queue. Consumers apply each event only if its ticket version exceeds the stored version. For assigned and closed tickets, retain the last applied version even when removing the browse row, so an old unassigned event cannot resurrect it. Rebuild from a consistent database snapshot plus a recorded log position if history is lost; do not silently declare an incomplete rebuild current.

Cache the hot first page for up to one second in each of 60 serving cells, with refreshes coalesced per cache key. If all agents have the same permitted view and hit the same page, that's about 60 projection fetches/s instead of 12,000. Authorize before using the cache, and do not share a cached response across distinct visibility scopes. Reserve deeper pagination for the read model. If one queue's ordered index becomes a write hotspot, partition it by ticket ID and merge the first 50 candidates from each partition using the common sort key. That adds query fan-out, so forecast and measure before enabling it.

Measure commit-to-projection latency and projection-to-API visibility separately. Track end-to-end probes, cache hit rate, and outbox backlog age. Use progress markers for the relevant source partitions so an idle queue is not mistaken for a stalled consumer. Carry the observed lag with cached pages and add cache age when deciding whether to show the stale marker.

> **Say aloud:** “I’ll spend consistency where it changes ownership. The list can lag, and I’ll measure how far behind it is.”

### B. Protect the claim path during races and failover

**Where the baseline breaks.** A conditional update preserves correctness, but thousands of clicks on one old list row can still contend on one ticket. A timeout during a leader change can hide a committed claim. Retrying with a new key turns a recoverable response loss into a new and potentially misleading request.

**Compare options.** A distributed lock adds lock expiry and ownership problems while still requiring a durable ticket update. A single worker per queue could serialize claims but would put unrelated tickets behind a hot ticket. Conditional writes on the ticket preserve a clear commit boundary and let unrelated tickets proceed independently.

**Keep conditional writes; limit contention around them.** Route tickets by workspace and ticket ID to replicated database shards as write load grows. Keep the ticket, claim receipt, and outbox row on the same shard. For create retries, deterministically route from the workspace, integration, and external ID so duplicate creates meet the same unique constraint. An already-assigned ticket can return a conflict from a strong read after checking the receipt; a read that says unassigned still requires the conditional write. Apply per-agent burst limits and bounded concurrency for hot ticket IDs at ingress. Do not turn a process-local limit into a correctness dependency.

Use synchronous quorum replication across three zones. A quorum is the majority required to acknowledge a commit; the storage system must prevent the old leader from accepting writes after a replacement takes over. Clients retry ambiguous outcomes with the same key and jittered backoff. If no safe leader exists, surface a retryable error and keep the browse path available with its freshness indicator. Measure lock waits, per-ticket conflict rates, retries resolved from receipts, and write recovery time. In a failure drill, kill a leader after commit but before the response, retry the winner’s key, and have a different agent attempt to claim the same ticket.

## 7. Final design, requirements check, and follow-ups

**Final design.** Use a replicated transactional ticket store for creation, claims, and closes. Commit operation receipts and outbox events with authoritative state changes. Serve browse requests from a versioned queue projection with a short first-page cache. Recheck all claims at the ticket store.

| Requirement | Evidence to look for |
|---|---|
| One ticket per external ID and one winning claim | Race duplicate creates and competing agents; repeat after dropping the successful response. |
| Browse p99 under 150 ms and write p99 under 200 ms | Mix peak reads and writes, including hot-queue refreshes and hot-ticket races. Report throttles and errors alongside latency. |
| 99% browse visibility within 5 seconds | Probe eligible first-page entries through the actual cache; delay projection consumption and check the stale marker. |
| No acknowledged data loss and write recovery within 30 seconds | Lose a zone around commit time. Verify ticket state, receipts, and outbox continuity after recovery. |

**Interviewer:** Why not just hide a claimed ticket immediately for everyone?

**Candidate:** “I’ll remove it immediately in the winning agent’s UI based on the authoritative response. Other agents converge through the projection. Pushing removals can improve the UX, but the claim transaction still decides ownership.”

**Interviewer:** If the close event reaches the projector before the claim event, what happens?

**Candidate:** “The close event carries a higher version and the resulting state. The projector removes the ticket and stores that version. When the older claim event arrives, it’s ignored.”

**Interviewer:** What if the same agent retries a successful claim after closing the ticket?

**Candidate:** “The replay confirms that the original claim succeeded; it does not say the ticket is still assigned. The current-state endpoint returns the closed ticket. Those are different questions.”

**Interviewer:** How would you enforce strict FIFO later?

**Candidate:** “I’d add an atomic claim-next operation against an authoritative queue position. Strict queue-wide ordering would introduce contention and could block behind earlier work. I’d first clarify whether the business needs strict FIFO or simply wants old tickets prioritized.”

**Common pitfalls**

- Checking assignment in the read model or treating a visible list row as a reservation.
- Writing to the database and publishing independently, leaving a gap if the process crashes between them.
- Removing a projected row without retaining enough version state to reject late events.
- Paginating with offsets or promising snapshot completeness from a changing list.
- Reporting good p99 for successful writes while ignoring timeouts, throttles, or repeated conflicts.
