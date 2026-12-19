# Design a Multi-Tenant Webhook Delivery Platform

**Difficulty:** Staff / hard  
**Primary themes:** durable queues, scheduling, backpressure, tenant isolation, caching, idempotency, reliability, consistency, and observability  
**Interview time budget:** about 40–45 minutes  
**Educational walkthrough:** intentionally more detailed than what you would say during the interview

---

## Interviewer prompt

> Design a platform that lets product teams publish business events—such as `payment.succeeded` or `shipment.delayed`—and reliably deliver those events as HTTP webhooks to customer-configured endpoints. Customers should be able to manage subscriptions, authenticate deliveries, inspect attempts, and replay failed events. The platform is multi-tenant and must tolerate slow, flaky, or malicious destinations without allowing one tenant to harm others.

The interviewer is not asking for a generic notification service. The interesting part is reliable machine-to-machine delivery to infrastructure outside our control.

## Targeted clarifying questions and assumed interviewer answers

**Candidate:** Who publishes events: end users, our internal services, or both?

**Interviewer:** Internal product services publish events through an authenticated API. External customers configure destinations and receive matching events.

**Candidate:** Is delivery at-most-once, at-least-once, or exactly-once?

**Interviewer:** At-least-once. Do not claim exactly-once delivery over HTTP. Give customers stable delivery identifiers so their handlers can deduplicate.

**Candidate:** What counts as success, and how should retries work?

**Interviewer:** Any `2xx` response is success. Timeouts, connection failures, `408`, `429`, and most `5xx` responses are retryable. Most other `4xx` responses are permanent failures. Retry for up to 24 hours with exponential backoff and jitter.

**Candidate:** Do subscriptions filter by event type? Can one event fan out to many endpoints?

**Interviewer:** Yes. A subscription selects one or more event types, and one event may produce many independent deliveries.

**Candidate:** Do we need ordering?

**Interviewer:** Preserve order per destination for events sharing the same ordering key when practical. Global ordering is unnecessary, and an unhealthy destination must not block unrelated keys forever.

**Candidate:** What management and debugging features are in scope?

**Interviewer:** Create, rotate, pause, and delete endpoints; inspect delivery attempts; and manually replay a delivery. A full analytics product and a visual workflow builder are out of scope.

**Candidate:** What scale should I design for?

**Interviewer:** Assume 100,000 tenants, 1 million active endpoints, 1 billion published events per day, three matching endpoints per event on average, and bursts of five times the average. Payloads average 2 KB and are capped at 256 KB.

**Candidate:** Are endpoints regional? Are there data-residency constraints?

**Interviewer:** Tenants have a home region. Event payloads remain in that region. Delivery workers can run in multiple availability zones in the region, but cross-region failover must respect residency.

**Candidate:** May customers update an endpoint while deliveries are in flight?

**Interviewer:** Yes. New deliveries should use the latest active configuration. Already claimed attempts may finish with the version they claimed. Secret rotation should support an overlap window.

**Candidate:** What availability and latency are expected?

**Interviewer:** Publishing should be highly available and return quickly after durable acceptance. For healthy destinations, 99% of first attempts should begin within 30 seconds. The management plane may have lower availability than the delivery data plane.

### Framing the interview

This walkthrough follows the public [Hello Interview delivery framework](https://www.hellointerview.com/learn/system-design/in-a-hurry/delivery): clarify requirements, identify core entities, define the interface, build the simplest complete design one operation at a time, and then harden it in deep dives. That framework recommends postponing premature complexity and tracing state changes explicitly. Everything about this webhook problem and its solution is original.

**What I would say aloud:**

> “I’ll first pin down the delivery contract because retries and ordering determine most of the architecture. Then I’ll list the nouns, define the publish and management APIs, build a working at-least-once path, and use the remaining time for scheduling fairness, idempotency, and failure recovery.”

---

# 1. Requirements (~5 minutes)

## 1.1 Core functional requirements

Prioritize three user-visible capabilities:

1. **Manage webhook endpoints and subscriptions.** A tenant can register an HTTPS endpoint, select event types, rotate signing secrets, pause it, and delete it.
2. **Publish and deliver events reliably.** An authenticated producer publishes an event; the platform matches subscriptions, signs the request, attempts delivery, and retries transient failures for 24 hours.
3. **Inspect and replay deliveries.** A tenant can view attempt history and manually replay an eligible delivery without changing the immutable original event.

Useful but out of scope: arbitrary payload transformation, email/SMS, customer-defined code execution, schema registry enforcement, exactly-once side effects at the customer, and long-term analytical querying over every HTTP header.

**What I would say aloud:**

> “My three requirements are endpoint management, reliable fan-out delivery, and operational recovery through history and replay. I’m explicitly excluding transformations and exactly-once side effects so we can focus on the hard distributed-systems contract.”

## 1.2 Quantified non-functional requirements

| Concern | Target | Why it matters |
|---|---:|---|
| Scale | 1B events/day; 3B deliveries/day; 5× burst | Determines queue partitioning and worker fleet size |
| Publish latency | p99 under 200 ms after durable acceptance | Producers should not wait for subscription fan-out or outbound HTTP |
| Delivery freshness | 99% of first attempts start within 30 s for healthy endpoints | Drives backlog SLO and autoscaling |
| Availability | publish API 99.99%; delivery processing 99.95%; management API 99.9% | Separates critical data plane from control plane |
| Durability | no acknowledged event loss; multi-AZ replication; recovery point objective near zero | An accepted business event must survive host/AZ failure |
| Isolation | one tenant or destination cannot consume more than its configured share | Prevents noisy-neighbor collapse |

Additional constraints:

- Payload limit: 256 KB; average 2 KB.
- Retry horizon: 24 hours.
- Request timeout: 10 seconds by default, configurable within a bounded range.
- Retain delivery metadata for 30 days and payloads for 7 days by default, subject to tenant policy.
- Encrypt payloads and secrets at rest; use TLS outbound; redact secrets and sensitive bodies from logs.

## 1.3 Consistency and availability contract

This is the contract I would write on the whiteboard:

- **Publish acceptance:** once `POST /events` returns `202`, the event is durably stored in a quorum-replicated regional log. If the client times out, it retries with the same idempotency key.
- **Delivery:** at-least-once. A destination may receive duplicates when a worker sends the HTTP request but crashes before recording success.
- **Per-delivery state:** monotonic state transitions enforced with conditional writes: `PENDING → IN_FLIGHT → SUCCEEDED`, or back to `RETRY_WAIT`, eventually `EXHAUSTED`/`FAILED_PERMANENT`.
- **Endpoint configuration:** strongly consistent within the tenant’s home region for writes. Delivery workers may use a short-lived cache, but the database version is authoritative. Pauses and deletes propagate within seconds, not instantaneously to a request already in flight.
- **History and aggregate counters:** eventually consistent. Attempt rows are authoritative; dashboard counts may lag by up to one minute.
- **Availability choice:** during a regional control-plane outage, already-enqueued deliveries continue using cached, versioned configuration. New endpoint mutations may fail closed. During a data-plane partition, do not acknowledge new events unless durable quorum storage succeeds.

This is a deliberate blend. Strong consistency protects lifecycle transitions and configuration changes; eventual consistency is acceptable for dashboards. Availability never justifies losing an acknowledged event.

## 1.4 Scale estimates that change decisions

### Event and delivery rate

Assumptions:

- 1 billion events/day
- 3 matching endpoints/event
- 86,400 seconds/day
- 5× peak-to-average ratio

Average event rate:

\[
\frac{10^9}{86{,}400} \approx 11{,}600\ \text{events/s}
\]

Average initial delivery rate:

\[
11{,}600 \times 3 \approx 34{,}800\ \text{deliveries/s}
\]

Peak initial rate:

\[
34{,}800 \times 5 \approx 174{,}000\ \text{deliveries/s}
\]

If 5% of attempts retry 2.5 additional times on average, retries add:

\[
34{,}800 \times 0.05 \times 2.5 \approx 4{,}350\ \text{attempts/s average}
\]

The queue and scheduler should therefore support roughly 200,000 new due attempts per second at peak, with safety headroom. This rules out a single relational table polled with `ORDER BY next_attempt_at LIMIT ...`.

### Outbound concurrency

At 200,000 attempts/s and a 500 ms average destination latency:

\[
200{,}000 \times 0.5 = 100{,}000\ \text{concurrent requests}
\]

At a 10-second timeout during a widespread downstream incident, naive concurrency could become two million sockets. We therefore need bounded per-destination and global concurrency, circuit breakers, and backpressure—not just more workers.

### Storage

Raw published payload volume:

\[
10^9 \times 2\ \text{KB} \approx 2\ \text{TB/day}
\]

Replicating the payload into three delivery rows would create about 6 TB/day before indexes and metadata. Instead, store the immutable payload once in object/blob storage and have lightweight delivery rows reference it. This is the first concrete design decision produced by arithmetic.

At 3 billion deliveries/day, retaining full delivery metadata in a hot relational database for 30 days is unrealistic. Keep recent actionable state in a partitioned operational store, stream immutable attempt events to cheaper columnar/object storage, and expose older history through an asynchronous query path.

**What I would say aloud:**

> “The two numbers that change my design are roughly 200,000 peak due attempts per second and potentially 100,000 normal concurrent outbound calls. That pushes scheduling out of a database polling loop and forces explicit concurrency isolation. Two terabytes of payloads per day also means I store each payload once and reference it from fan-out records.”

---

# 2. Core entities (~2 minutes)

Start with nouns, not a complete schema. This matches the Hello Interview guidance to identify the essential entities first and introduce relevant fields as components need them.

- **Tenant** — ownership, quota, home region, and retention policy.
- **Endpoint** — destination URL, status, signing-secret version, timeout, and concurrency policy.
- **Subscription** — maps event types to an endpoint, optionally with an ordering-key expression.
- **Event** — immutable producer event, tenant, type, payload reference, ordering key, and publication time.
- **Delivery** — one event-to-endpoint obligation with lifecycle and scheduling state.
- **Attempt** — immutable record of one HTTP attempt and its outcome.
- **ReplayRequest** — audit record that creates a new delivery generation for a prior event/endpoint pair.

Relationships:

- A tenant owns many endpoints and subscriptions.
- An event matches zero or more subscriptions.
- Each match creates one delivery.
- A delivery has one or more attempts.
- A replay refers to the original delivery but gets a new delivery ID, preserving auditability.

**What I would say aloud:**

> “I’m keeping Event separate from Delivery because the payload is immutable and shared, while retry state is specific to one destination. Attempt is append-only so we retain an honest audit trail instead of overwriting the last error.”

---

# 3. API and system interface (~5 minutes)

Use REST for tenant management and publishing, plus an internal event envelope. The authenticated principal supplies identity; tenant IDs are not trusted from arbitrary request bodies.

## 3.1 Authentication and identity

- Internal producers use workload identity or OAuth client credentials. The gateway derives `producer_id`, allowed `tenant_id`, and allowed event-type namespace from the token.
- Tenant operators use OAuth/JWT. The gateway derives `tenant_id`, `user_id`, and roles.
- A path may contain a resource ID, but authorization checks that the resource belongs to the authenticated tenant.

Never allow a caller to publish on behalf of a different tenant merely by putting another `tenant_id` in JSON.

## 3.2 Create an endpoint

```http
POST /v1/endpoints
Authorization: Bearer <tenant-operator-token>
Idempotency-Key: ep-create-7f3a
Content-Type: application/json

{
  "url": "https://hooks.customer.example/payments",
  "event_types": ["payment.succeeded", "payment.refunded"],
  "timeout_ms": 5000,
  "max_concurrency": 20,
  "ordering": {
    "enabled": true,
    "key_field": "account_id"
  }
}
```

```http
201 Created

{
  "endpoint_id": "wep_01JFA...",
  "status": "pending_verification",
  "secret": "whsec_...",
  "version": 1
}
```

The plaintext secret is shown only once. The service stores it encrypted under a key-encryption key, not as a hash, because workers must compute an HMAC.

Verification may send a challenge request. Only verified endpoints become active.

## 3.3 Publish an event

```http
POST /v1/events
Authorization: Bearer <producer-workload-token>
Idempotency-Key: order-8841-payment-succeeded-v1
Content-Type: application/json

{
  "type": "payment.succeeded",
  "occurred_at": "2026-12-19T06:45:00Z",
  "ordering_key": "acct_728",
  "data": {
    "payment_id": "pay_8841",
    "account_id": "acct_728",
    "amount_cents": 4200,
    "currency": "USD"
  }
}
```

```http
202 Accepted

{
  "event_id": "evt_01JFB...",
  "accepted_at": "2026-12-19T06:45:00.118Z"
}
```

Semantics:

- Same authenticated tenant + producer + idempotency key + same request hash returns the original `event_id`.
- Same key with a different request hash returns `409 Conflict`.
- `202` means durably accepted, not delivered.

## 3.4 Inspect a delivery

```http
GET /v1/deliveries/dlv_01JFC...
Authorization: Bearer <tenant-operator-token>
```

```json
{
  "delivery_id": "dlv_01JFC...",
  "event_id": "evt_01JFB...",
  "endpoint_id": "wep_01JFA...",
  "status": "retry_wait",
  "attempt_count": 3,
  "next_attempt_at": "2026-12-19T06:52:31Z",
  "last_result": {
    "http_status": 503,
    "duration_ms": 812,
    "error_class": "retryable_http"
  },
  "attempts": [
    {"attempt": 1, "started_at": "...", "http_status": 503},
    {"attempt": 2, "started_at": "...", "http_status": 503},
    {"attempt": 3, "started_at": "...", "http_status": 503}
  ]
}
```

Payload bodies and response excerpts require elevated permission and are redacted according to retention policy.

## 3.5 Replay a delivery

```http
POST /v1/deliveries/dlv_01JFC.../replays
Authorization: Bearer <tenant-operator-token>
Idempotency-Key: replay-ticket-941

{
  "reason": "Customer fixed handler after incident INC-941"
}
```

```http
202 Accepted

{
  "replay_id": "rpl_01JFD...",
  "delivery_id": "dlv_01JFE...",
  "original_delivery_id": "dlv_01JFC...",
  "generation": 2,
  "status": "pending"
}
```

A replay creates a new delivery obligation. It does not reset the old row and erase history.

## 3.6 Outbound webhook contract

```http
POST /payments HTTP/1.1
Host: hooks.customer.example
Content-Type: application/json
Webhook-Id: dlv_01JFC...
Webhook-Event-Id: evt_01JFB...
Webhook-Attempt: 3
Webhook-Timestamp: 1797653131
Webhook-Signature: v1=<hex-hmac>
Webhook-Secret-Version: 4

{
  "id": "evt_01JFB...",
  "type": "payment.succeeded",
  "occurred_at": "2026-12-19T06:45:00Z",
  "data": { ... }
}
```

Sign `timestamp + "." + raw_body` with HMAC-SHA-256. The destination rejects stale timestamps to limit replay attacks and deduplicates using `Webhook-Id`. During secret rotation, the platform can send signatures from both the current and previous secret for a bounded overlap.

**What I would say aloud:**

> “The publish response acknowledges durable intake only. Identity comes from authentication, not a tenant field. On outbound requests, a stable delivery ID is the customer’s idempotency key, while attempt number is diagnostic and may change.”

---

# 4. Data flow

This problem benefits from an explicit pipeline because acceptance, fan-out, scheduling, and network delivery have different failure modes.

```mermaid
sequenceDiagram
    participant P as Producer
    participant I as Ingest API
    participant L as Durable Event Log
    participant F as Fan-out Workers
    participant S as Due Scheduler
    participant W as Delivery Worker
    participant D as Destination

    P->>I: Publish event + idempotency key
    I->>L: Append event transactionally
    L-->>I: Quorum committed
    I-->>P: 202 + event_id
    L->>F: Consume event
    F->>F: Match active subscriptions
    F->>S: Create delivery obligations
    S->>W: Lease due delivery
    W->>D: Signed HTTPS POST
    D-->>W: 2xx / retryable / permanent
    W->>S: Complete or reschedule
```

The key boundary is between acceptance and fan-out. Publishing stays fast even if a tenant has thousands of destinations. The durable log is the replayable source for downstream recovery.

---

# 5. High-level design (~10–15 minutes)

Build the simplest complete system one operation at a time. Note future bottlenecks but do not solve all of them immediately.

## 5.1 Compact architecture

```mermaid
flowchart TD
    A["Producers and tenant operators"] --> B["API gateway + auth"]
    B --> C["Control / ingest services"]
    C --> D[("Config and idempotency DB")]
    C --> E[("Regional event log")]
    E --> F["Fan-out and delivery materializer"]
    F --> G[("Delivery state store")]
    F --> H["Due-time queues"]
    H --> I["Fair scheduler"]
    I --> J["Delivery worker pools"]
    J --> K["Customer endpoints"]
    J --> G
    G --> L["History API + audit stream"]
```

The control plane includes endpoint configuration and operator queries. The data plane includes event intake, fan-out, due scheduling, and delivery. Separating them prevents a dashboard incident from stopping webhooks.

## 5.2 Operation 1: create or update an endpoint

1. The API gateway validates the operator token and derives `tenant_id`.
2. Endpoint Service validates HTTPS, blocks unsafe addresses, enforces URL policy, and normalizes the URL.
3. In one relational transaction it creates:
   - `Endpoint(endpoint_id, tenant_id, url, status, config_version, timeout_ms, max_concurrency)`
   - `SecretVersion(endpoint_id, version, ciphertext, active_from, retire_after)`
   - `Subscription(subscription_id, endpoint_id, event_type, status)`
4. It emits an outbox event such as `EndpointConfigChanged` in the same transaction.
5. A change-data-capture/outbox relay invalidates distributed worker caches.
6. A verifier performs a signed challenge. On success, it conditionally changes `pending_verification → active`.

Why relational storage here? Configuration writes are comparatively low volume, relationships and uniqueness constraints matter, and operators expect read-after-write. Partition the database by tenant or home region as it grows.

**SSRF protection:** customers control the URL, so workers must not reach metadata services, loopback, private networks, or internal DNS names. Validate at registration and again at delivery because DNS can change (DNS rebinding). Resolve through a controlled egress proxy and enforce IP allow/deny policy after resolution.

**What I would say aloud:**

> “Configuration is a low-write, correctness-heavy workload, so I start with a relational store and transactional outbox. The endpoint is untrusted input; SSRF defense belongs both at registration and at connect time.”

## 5.3 Operation 2: publish an event

Baseline flow:

1. Gateway authenticates the workload and rate-limits by producer and tenant.
2. Ingest Service validates type, size, and schema version.
3. It computes `request_hash = SHA256(canonical_request)`.
4. It performs an idempotent conditional insert keyed by `(tenant_id, producer_id, idempotency_key)`.
5. The immutable payload is encrypted and stored once in regional blob storage. Small payloads may be embedded in the log initially; the production version uses a payload reference plus checksum.
6. The event envelope is appended to a replicated regional log with:

```text
Event {
  event_id,
  tenant_id,
  producer_id,
  event_type,
  payload_ref,
  payload_sha256,
  occurred_at,
  ordering_key,
  idempotency_key,
  accepted_at
}
```

7. Only after quorum commit does the API return `202`.

There is a subtle atomicity problem between blob storage, the idempotency row, and the log. A clean baseline is to write payload first under a content-addressed or event-ID key, then transactionally write the idempotency/event metadata and outbox record in the database; an outbox relay appends to the log. The API may return after the database commit because the outbox is durable. Or, if the chosen streaming system supports idempotent producers but not cross-system transactions, a sweeper reconciles committed database events missing from the log. Orphaned payload blobs are deleted later.

The important interview signal is not naming a magic product; it is identifying the dual-write and giving it a recovery mechanism.

## 5.4 Operation 3: match subscriptions and materialize deliveries

Fan-out workers consume the regional event log. For each event:

1. Fetch active subscriptions for `(tenant_id, event_type)` from a versioned cache backed by the configuration database.
2. For every match, create a deterministic delivery ID, for example:

\[
delivery\_id = H(event\_id, endpoint\_id, generation)
\]

3. Conditionally insert a delivery row. The deterministic ID makes fan-out replay idempotent.
4. Add a due item for `next_attempt_at = now`.

Relevant fields emerge here:

```text
Delivery {
  delivery_id,
  event_id,
  endpoint_id,
  tenant_id,
  generation,
  config_version,
  ordering_key,
  status,
  attempt_count,
  next_attempt_at,
  lease_owner,
  lease_expires_at,
  last_error_class,
  created_at,
  terminal_at
}
```

Fan-out acknowledges its log offset only after the conditional delivery writes and due items are durable. If it crashes and reprocesses the event, duplicate inserts become no-ops.

For endpoints with thousands of subscribed event types, the lookup key remains tenant + event type. Avoid scanning all endpoints.

## 5.5 Operation 4: schedule and attempt delivery

The simplest working version uses sharded due-time queues. Each item contains `delivery_id`, `tenant_id`, `endpoint_id`, and `due_at`; the delivery store remains authoritative.

1. Scheduler reads items whose `due_at <= now`.
2. It checks tenant and endpoint concurrency/rate budgets.
3. It atomically leases the delivery if status is due and no unexpired lease exists:

```text
status = IN_FLIGHT
lease_owner = worker-17
lease_expires_at = now + 30s
attempt_count = attempt_count + 1
```

4. Worker loads the endpoint configuration by version, payload by reference, and current signing secret.
5. Worker resolves the hostname through controlled egress, signs the raw body, and sends the HTTP request with bounded timeout.
6. It appends an Attempt record:

```text
Attempt {
  attempt_id,
  delivery_id,
  attempt_number,
  started_at,
  completed_at,
  worker_region,
  config_version,
  secret_version,
  resolved_ip_hash,
  result_class,
  http_status,
  duration_ms,
  response_excerpt_ref,
  trace_id
}
```

7. It conditionally updates the delivery using the lease token:
   - `2xx` → `SUCCEEDED`
   - retryable error → `RETRY_WAIT`, calculate `next_attempt_at`, enqueue due item
   - permanent error → `FAILED_PERMANENT`
   - retry horizon exceeded → `EXHAUSTED`
8. It releases concurrency tokens and emits an audit/metrics event.

Retry delay:

\[
delay_n = \min(cap, base \times 2^n) + random(0, jitter)
\]

Honor a reasonable `Retry-After` for `429`/`503`, bounded by policy. Jitter prevents thousands of deliveries from retrying simultaneously after a shared outage.

## 5.6 Operation 5: inspect and replay

History API reads the current Delivery row plus immutable Attempts. Recent attempts live in the operational store; older records are retrieved from an indexed analytical store. Pagination uses a stable cursor such as `(started_at, attempt_id)`, not offset pagination.

Replay Service:

1. Authenticates and checks retention/payload availability.
2. Writes `ReplayRequest` with operator, reason, and idempotency key.
3. Creates a new deterministic delivery with `generation + 1` and current endpoint configuration.
4. Enqueues it immediately.

The original failed delivery remains unchanged. This supports audits and avoids surprising state rewrites.

## 5.7 Baseline correctness summary

At this point the design is complete:

- An event is durably accepted.
- Fan-out can replay safely.
- Each destination has independent state.
- Attempts are leased, signed, recorded, retried, and inspectable.
- Operators can replay without mutating history.

Now deepen the three places where the baseline breaks.

---

# 6. Deep dives (~10–15 minutes)

## Deep dive 1: due-time scheduling, fairness, and backpressure

### Where the baseline breaks

A single global queue ordered by `due_at` has three problems:

1. A tenant can enqueue millions of deliveries and dominate workers.
2. A slow endpoint can consume huge socket concurrency.
3. Retried items mixed with first attempts can make new healthy traffic miss the 30-second SLO.

Polling a database index creates write amplification and contention because every retry updates `next_attempt_at`, while many workers scan the same hot range.

### Plausible approaches

| Approach | Advantages | Problems |
|---|---|---|
| Relational table + `SKIP LOCKED` | Simple; transactional; excellent at modest scale | Hot due-time index, heavy polling, hard fairness at 200K/s |
| Broker delayed messages | Durable and operationally familiar | Some brokers have weak long-delay support; cancellation/update is awkward |
| Time buckets / timing wheel + ready queues | Efficient for millions of timers; clean separation of “when” and “who next” | More components; bucket recovery and clock behavior need care |

### Selection

Use a **durable hierarchical timing wheel** or time-bucket scheduler to move due items into partitioned ready queues, then a **weighted fair scheduler** to dispatch work.

A timing wheel groups timers into buckets rather than maintaining one globally sorted structure. Near-term buckets may represent one second; farther buckets may represent minutes or hours. As time advances, coarse buckets cascade into finer ones.

Proposed layout:

```mermaid
flowchart TD
    A["Delivery state store"] --> B["Durable time buckets"]
    B --> C["Bucket sweepers"]
    C --> D["Tenant ready queues"]
    D --> E["Weighted fair scheduler"]
    E --> F["Endpoint concurrency gates"]
    F --> G["Worker pools"]
```

Partition time buckets by `(region, due_minute, shard)`. A sweeper owns a shard through a renewable lease, reads due items, and writes them to ready queues. Items remain idempotent because claiming consults authoritative Delivery state.

### Fairness

Use hierarchical controls:

- **Global regional limit** protects CPU, sockets, NAT ports, and egress.
- **Tenant token bucket** enforces plan-level requests per second and burst.
- **Endpoint semaphore** caps simultaneous requests to a destination.
- **Destination-host limiter** optionally protects shared domains when thousands of endpoint IDs resolve to the same host.
- **Weighted deficit round robin** selects tenant queues without requiring strict global priority.

Deficit round robin gives each tenant credits proportional to its weight. Sending an attempt consumes a credit. Empty tenants do not waste capacity. This is cheaper and fairer than maintaining one perfectly ordered queue across all tenants.

Separate logical lanes:

- first attempts
- scheduled retries
- manual replays

Reserve most capacity for first attempts, but guarantee retry and replay minimum shares. Otherwise a constant ingress stream can starve recovery traffic; conversely, a retry storm can delay all new events.

### Backpressure and overload behavior

Autoscale using:

- oldest ready-item age, not merely queue depth
- due-to-start latency by lane and tenant class
- active outbound concurrency
- worker CPU/memory
- destination latency distribution

When saturated:

1. Stop pulling more than the worker fleet can hold.
2. Leave durable items queued; never buffer unbounded work in process memory.
3. Rate-limit producers before storage quotas are exhausted.
4. Degrade dashboard freshness before delivery durability.
5. Shed abusive tenants according to contract, returning `429` at publish time rather than accepting work that cannot meet retention/SLO.

### Failure modes

- **Bucket sweeper crashes:** its lease expires; another sweeper reprocesses the bucket. Duplicate ready items are harmless because the Delivery conditional lease allows only one active owner.
- **Clock skew:** scheduler uses server-side time from a bounded, monitored clock source. Leases include generous margins. Alert on NTP offset.
- **Queue partition hot spot:** consistent-hash by tenant/endpoint with virtual shards; split hot shards online.
- **NAT/ephemeral-port exhaustion:** monitor egress connection counts, reuse HTTP connections cautiously per host, scale NAT gateways/egress proxies, and include port pressure in admission control.

### Ordering tradeoff

Strict per-endpoint ordering causes head-of-line blocking: one poisoned event prevents all later events. The requirement only asks for order by `ordering_key` when practical.

Use `stream_key = hash(endpoint_id, ordering_key)`. Permit one in-flight delivery per stream key. Different keys progress independently. After retry exhaustion—or after a configurable maximum blocking interval—move the failed item to a terminal state and advance the stream, clearly documenting that strict order ended at the failure boundary.

**What I would say aloud:**

> “A due-time queue solves when to run, but not who deserves the next worker. I separate those concerns: durable time buckets promote due work, and weighted fair scheduling plus endpoint semaphores controls dispatch. That prevents one retry storm or ten-second endpoint from consuming the region.”

## Deep dive 2: at-least-once delivery, duplicates, and state-machine correctness

### Where the baseline breaks

The unavoidable ambiguous failure is:

1. Worker sends request.
2. Customer processes it and returns `200`.
3. Response or worker dies before success is persisted.
4. Lease expires and another worker retries.

No internal transaction can atomically include an arbitrary customer’s HTTP side effect. Therefore exactly-once delivery is impossible without cooperation from the receiver.

### Plausible approaches

| Approach | Result |
|---|---|
| At-most-once: mark sent before network call | Avoids duplicates but loses events on worker/network failure |
| At-least-once + stable ID | May duplicate, but no silent loss; receiver can deduplicate |
| Two-phase commit with customer | Impractical across arbitrary HTTP servers and long-lived failures |
| Receiver pull API | Can improve customer control but changes product semantics |

### Selection

Choose at-least-once with a stable `Webhook-Id`, signed timestamp, documented receiver deduplication, and a precise internal state machine.

Suggested receiver logic:

```text
begin transaction
  if webhook_id already exists:
      return prior success
  apply business mutation
  insert webhook_id into processed_webhooks
commit
return 200
```

The receiver’s dedup row and business mutation must share a transaction. A cache-only dedup key can expire or be evicted and is not enough for money-moving side effects.

### Conditional transitions and fencing

Every lease gets a monotonically increasing `lease_epoch`. Completion updates must include `(delivery_id, lease_epoch, status=IN_FLIGHT)`. If worker A pauses, its lease expires, and worker B acquires epoch 8, worker A’s late completion from epoch 7 is rejected. This is a **fencing token**: an increasing number that stops a stale owner from mutating current state.

Transitions:

```mermaid
stateDiagram-v2
    [*] --> PENDING
    PENDING --> IN_FLIGHT: lease
    RETRY_WAIT --> IN_FLIGHT: due + lease
    IN_FLIGHT --> SUCCEEDED: 2xx
    IN_FLIGHT --> RETRY_WAIT: retryable + horizon remains
    IN_FLIGHT --> FAILED_PERMANENT: non-retryable
    IN_FLIGHT --> EXHAUSTED: retry horizon elapsed
    IN_FLIGHT --> RETRY_WAIT: lease expires
    SUCCEEDED --> [*]
    FAILED_PERMANENT --> [*]
    EXHAUSTED --> [*]
```

Terminal transitions are monotonic. A replay creates a different delivery generation rather than moving a terminal row backward.

### Retry classification

- Retry: network connect/reset, DNS temporary failure, timeout, `408`, `425`, `429`, and `5xx` except explicitly configured permanent cases.
- Usually permanent: `400`, `401`, `403`, `404`, `405`, `410`, `413`, `422`.
- Treat redirects cautiously: disable by default or only follow same-origin HTTPS redirects with a low limit, because redirects expand SSRF risk and can leak signed bodies.
- `409` is product-specific. Do not blindly retry without a contract.

After repeated `401`/`403`, surface a configuration alert. After `404`/`410`, optionally auto-pause the endpoint after a threshold rather than wasting 24 hours of traffic.

### Configuration changes during delivery

- Delivery row records `config_version` selected when claimed.
- A pause prevents new claims, but cannot retract an HTTP request already on the wire.
- A delete becomes a tombstone first; queued items are canceled asynchronously. Keep the tombstone through maximum queue retention so stale workers cannot resurrect it.
- Secret rotation stores current and previous versions with overlap deadlines. New claims use current; verification may accept both during overlap.

### Data-loss recovery

- The event log retains enough history to rerun fan-out.
- Deterministic delivery IDs make re-materialization safe.
- Periodic reconciliation compares accepted event ranges with fan-out completion checkpoints.
- A delivery-state change stream feeds an independent audit store.
- Backups and point-in-time recovery protect configuration and delivery metadata.

**What I would say aloud:**

> “The duplicate window is between the customer side effect and our success write, and no database choice removes it. I’ll state at-least-once honestly, give the receiver a stable ID, and use fenced leases internally so stale workers cannot corrupt the delivery state.”

## Deep dive 3: caching, configuration consistency, and safe multi-region operation

### Where the baseline breaks

At peak, workers cannot query the relational configuration database for every attempt. But caching introduces safety problems:

- A deleted endpoint might receive another event.
- A rotated secret might be stale.
- A paused endpoint might continue draining.
- Region failover might deliver data where residency forbids it.

### Plausible caching approaches

| Approach | Freshness | Load | Failure behavior |
|---|---|---|---|
| No cache | Strong | Database overwhelmed at attempt rate | Data plane couples to DB availability |
| TTL cache only | Bounded stale | Low | Simple, but invalidation delay equals TTL |
| Event-driven invalidation + version checks | Fast convergence | Low/moderate | Requires durable change stream and recovery |
| Push full config to workers | Fast reads | High distribution complexity | Worker churn and missed updates are difficult |

### Selection

Use a two-level versioned cache:

1. In-process LRU for hottest endpoint configs, TTL 30–60 seconds.
2. Regional distributed cache keyed by `endpoint_id`, storing `config_version`, status, URL policy result, and encrypted-secret reference.
3. Transactional outbox emits configuration changes. Consumers update/invalidate both levels.
4. Delivery rows carry the expected config version. Before sending, a worker rejects tombstoned/paused state and can refresh if cached version is older.

For sensitive negative changes—pause, delete, security block—publish a high-priority revocation event and maintain a small rapidly updated revocation set checked on each claim. This narrows the stale window without forcing every read through the database.

The system promises bounded propagation, not instantaneous recall of requests already sent.

### Cache stampede protection

When a hot endpoint entry expires, thousands of workers could query the database simultaneously. Use request coalescing/single-flight per key, soft TTL with background refresh, TTL jitter, and negative caching for tombstones. Secret material should be cached only in memory for a short time and never logged.

### Multi-region model

Give each tenant a strongly assigned **home region** stored in a global directory. Event intake routes to that region. Payload, log, delivery store, and workers stay regional.

Within the home region:

- deploy across three availability zones
- replicate synchronously for quorum durability
- keep stateless APIs and workers replaceable

For region failure, choose per-tenant policy:

- **Residency-strict tenant:** pause intake/delivery until the home region or approved in-country secondary recovers.
- **Failover-enabled tenant:** asynchronously replicate encrypted event log and configuration to a designated secondary. Promote via a fenced regional epoch so only one region schedules new work.

Promotion needs a regional fencing token in every delivery lease. If the old region becomes isolated but alive, its stale epoch cannot update the authoritative store. Outbound requests already in flight may still duplicate, which remains within the at-least-once contract.

Do not run active-active delivery for the same tenant unless the state store offers a single linearizable lease domain across regions; otherwise both regions can claim the same delivery. Active-passive is simpler and aligns with regional ownership.

### Availability choices

- If configuration DB is temporarily unavailable, existing deliveries may use cached active configurations until a short safety deadline.
- After the safety deadline, fail closed for endpoints whose status cannot be verified—especially those under security revocation.
- If distributed cache fails, workers reduce concurrency and load from DB through protected, coalesced paths rather than stampeding it.
- If the history/analytics pipeline fails, delivery continues; buffer audit events durably and alert on lag.

### Observability

Measure the system as a pipeline, not just a collection of healthy servers.

**Service-level indicators:**

- publish acceptance latency and error rate
- accepted events without fan-out completion
- event-to-first-attempt latency p50/p95/p99
- oldest due item age by region/lane/tenant class
- success rate by attempt number and response class
- retry amplification factor
- lease expiration and stale-completion rate
- endpoint and tenant concurrency saturation
- cache hit rate, invalidation lag, and stale-version rejects
- payload/blob retrieval failures
- scheduler bucket lag and ready-queue skew

**Cardinality discipline:** do not put raw tenant or endpoint IDs on every metrics label. Use sampled traces and structured logs for per-tenant diagnosis; keep aggregate metrics bounded. Offer tenant-level views through an indexed event store.

**Tracing:** propagate a trace ID across ingestion, fan-out, scheduling, and each attempt. Never propagate internal credentials to the customer. Log payload hashes and IDs, not raw secrets or full sensitive payloads.

**Alert examples:**

- page when p99 first-attempt latency exceeds 30 seconds for 10 minutes in a region
- page when accepted-to-materialized gap grows or reconciliation finds missing deliveries
- warn on retry amplification above baseline by event type
- page on lease-expiration spike, regional epoch conflict, or audit-stream lag beyond durability threshold

**What I would say aloud:**

> “Caching is necessary at attempt rate, but lifecycle changes are safety-sensitive. I combine versioned TTL caches with outbox invalidations and a fast revocation set. Region ownership is active-passive per tenant with a fencing epoch, which is much easier to reason about than active-active claims.”

---

# 7. Finish

## 7.1 Concise final design

The final design has two planes:

- A **control plane** stores tenant, endpoint, subscription, secret-version, quota, and replay configuration in a strongly consistent regional relational database. A transactional outbox distributes versioned changes to caches and revocation sets.
- A **data plane** durably accepts events into a regional log, stores payloads once in encrypted blob storage, idempotently materializes one delivery per matching endpoint, schedules attempts through durable time buckets and fair tenant queues, and sends signed HTTPS requests through controlled egress.

Delivery workers use fenced leases and conditional state transitions. At-least-once semantics are explicit; stable delivery IDs let receivers deduplicate. Weighted fairness, endpoint concurrency gates, retry lanes, jitter, and circuit breakers prevent slow destinations from collapsing the fleet. Attempts are append-only, replays create new generations, and reconciliation can rebuild missing delivery state from the retained event log.

Multi-AZ quorum storage provides regional durability. Each tenant has a home region; optional active-passive failover uses a regional fencing epoch and respects residency policy. Operational metrics focus on end-to-end lag, retries, leases, cache freshness, and missing fan-out—not merely CPU.

## 7.2 Requirements check

| Requirement | Design response |
|---|---|
| Manage endpoints/subscriptions | Relational control plane, verification, versioned secrets, transactional outbox |
| Reliable event fan-out | Durable intake log, deterministic delivery IDs, replayable fan-out |
| Inspect and replay | Append-only attempts, history API, new delivery generations for replay |
| At-least-once | Stable `Webhook-Id`, retry policy, fenced leases, receiver dedup guidance |
| 1B events / 3B deliveries daily | Partitioned log/state, payload stored once, time buckets, horizontally scaled workers |
| First attempt p99 under 30 s | Lag-based autoscaling, separate lanes, fair scheduler |
| No noisy neighbor | Tenant token buckets, weighted scheduling, endpoint semaphores |
| No acknowledged event loss | Quorum commit before `202`, reconciliation, backups, retained log |
| Ordering where practical | One in-flight item per `(endpoint, ordering_key)` stream, bounded blocking |
| Residency and failover | Tenant home region, policy-aware active-passive secondary |

## 7.3 Realistic interviewer follow-up questions and strong sample answers

### Follow-up 1: Why not place one queue per endpoint?

**Candidate:**

> “At one million endpoints, a physical queue per endpoint creates expensive metadata, partitions, monitoring, and rebalancing even when most endpoints are idle. I would use shared partitioned queues keyed by tenant and endpoint, then enforce logical per-endpoint concurrency in the scheduler. Exceptionally hot enterprise endpoints could be promoted to dedicated partitions.”

### Follow-up 2: How do you avoid losing an event between payload storage and the log?

**Candidate:**

> “I would not hand-wave the dual write. I’d write the payload under an immutable key, then transactionally commit event metadata, idempotency state, and an outbox record. The API acknowledges that durable commit. The relay retries log publication, and reconciliation detects any committed event whose outbox/log state is incomplete. Orphan payloads are garbage-collected after a safety window.”

### Follow-up 3: Can the service offer exactly-once webhooks?

**Candidate:**

> “Not across arbitrary HTTP destinations. A worker can lose the response after the receiver committed its side effect. We offer at-least-once with a stable delivery ID. The receiver gets effective-once processing by atomically recording that ID with its business mutation.”

### Follow-up 4: What if an endpoint always takes 9.9 seconds to answer?

**Candidate:**

> “Its endpoint semaphore bounds concurrent sockets, tenant tokens bound its regional share, and latency-aware circuit breaking reduces pressure. Its backlog grows independently rather than occupying the whole fleet. We expose the lag, eventually pause or throttle according to policy, and preserve other tenants’ first-attempt capacity.”

### Follow-up 5: How would you handle a destination that returns `429 Retry-After: 3600`?

**Candidate:**

> “Classify it retryable, parse `Retry-After`, clamp it to our allowed range, add jitter, and reschedule without keeping a worker blocked. I would also open or cool down the destination circuit so adjacent deliveries do not hammer it during that hour.”

### Follow-up 6: How is per-key ordering maintained through retries?

**Candidate:**

> “Partition a destination’s work by the hash of endpoint and ordering key, and allow one leased item per stream. Later sequence numbers wait while the head retries. To avoid infinite head-of-line blocking, the contract defines an exhaustion or maximum-blocking boundary after which the poisoned item becomes terminal and the stream advances.”

### Follow-up 7: What happens when a customer pauses an endpoint?

**Candidate:**

> “The control-plane transaction increments the config version and emits a high-priority revocation. Schedulers stop new claims after seeing the paused state. A request already on the wire may complete; I state that explicitly. Queued deliveries remain pending or become canceled based on product policy, and resume can either continue them or require replay.”

### Follow-up 8: How would you test this system?

**Candidate:**

> “I’d combine state-machine property tests, deterministic retry-schedule tests, contract tests against simulated HTTP behaviors, and fault injection at each boundary: after acceptance, during fan-out, after lease, after remote success but before our commit, and during region promotion. Load tests must include slow endpoints and retry storms, not only fast 200s. I’d continuously verify invariants such as no terminal state moving backward and every accepted event reaching a fan-out completion checkpoint.”

### Follow-up 9: What database would you pick?

**Candidate:**

> “I’d choose by access pattern rather than brand. Relational storage fits endpoint configuration and idempotency constraints. Delivery state needs partitioned conditional writes by delivery ID and queries by tenant/status/time; a distributed SQL store or wide-column store can work. Attempts are append-heavy and age into an analytical/object store. I’d discuss the organization’s operational expertise before naming a product.”

### Follow-up 10: How do you prevent webhook secrets from leaking?

**Candidate:**

> “Envelope-encrypt secrets with a managed key service, expose plaintext once, decrypt only in authorized worker memory, use short cache lifetimes, redact headers and bodies, restrict debugging access, audit every secret read, and rotate keys. Signature verification uses the raw request bytes and timestamp, and logs store secret version—not the secret.”

### Follow-up 11: How do you decide whether to retry `4xx`?

**Candidate:**

> “Use a documented classifier, not ‘retry everything.’ `408` and `429` are retryable; most validation/auth/not-found responses are permanent and should alert or pause. A tenant may configure narrowly approved overrides, but global safety bounds remain. The classifier version goes into the attempt record so policy changes are explainable.”

### Follow-up 12: How would you reduce cost?

**Candidate:**

> “Store payloads once, compress larger bodies, tier attempt history, batch state/audit writes where latency allows, reuse connections to healthy hosts, and autoscale on lag. I would not reduce cost by weakening durable acceptance. The largest savings usually come from controlling retry amplification and preventing useless attempts to persistently broken endpoints.”

## 7.4 Common pitfalls

1. **Claiming exactly-once delivery.** HTTP side effects and the sender’s state cannot be atomically committed.
2. **Putting retries in worker memory.** A process restart loses timers; due state must be durable.
3. **Using one FIFO queue for everything.** It ignores tenant fairness, endpoint concurrency, retry storms, and priority lanes.
4. **Polling one SQL table at peak scale.** A useful baseline at smaller scale, but the due-time index becomes a hotspot here.
5. **Duplicating the payload per endpoint.** At this scale, immutable payloads should be stored once and referenced.
6. **Ignoring the publish dual-write.** “Write DB and queue” is not atomic without an outbox, log-as-source, or reconciliation strategy.
7. **Treating cache invalidation as merely performance.** Pause, delete, and secret rotation are safety-sensitive state changes.
8. **Missing SSRF and DNS rebinding.** Customer URLs are untrusted and outbound workers sit near valuable infrastructure.
9. **Retrying every failure.** Permanent `4xx` responses waste capacity and amplify incidents.
10. **No fencing token.** A stale worker can overwrite a newer owner’s state after a lease expires.
11. **Strict ordering across an entire endpoint.** One poison event can block unrelated customer accounts.
12. **Observing only service health.** Green CPU graphs do not reveal a 20-minute delivery backlog.
13. **High-cardinality metrics everywhere.** Tenant and endpoint IDs belong in indexed logs/traces, not every metric label.
14. **Mutating a failed delivery for replay.** That destroys the audit trail; create a new generation.
15. **Overengineering before a complete path.** First show durable accept → fan-out → schedule → send → record, then deepen the bottlenecks.

## 7.5 A polished 60-second closing statement

> “I designed a regional, multi-tenant webhook platform with a strongly consistent configuration plane and a horizontally scalable delivery plane. Publish requests are idempotently and durably accepted before returning. Fan-out is replayable and creates deterministic delivery obligations that reference one immutable payload. Durable time buckets decide when work is due; weighted tenant scheduling and endpoint concurrency gates decide what runs next. Workers use fenced leases, signed requests, and append-only attempts. The contract is honestly at-least-once, with stable delivery IDs for receiver deduplication. Versioned caches plus revocations make configuration reads scalable, and active-passive regional ownership respects residency while preventing split-brain scheduling. The key tradeoffs are duplicate tolerance over silent loss, bounded ordering over global blocking, and strong consistency for lifecycle state with eventual consistency for analytics.”

---

## Framework reference

- Hello Interview, [System Design Delivery Framework](https://www.hellointerview.com/learn/system-design/in-a-hurry/delivery). Used only for the interview-stage structure and suggested time allocation; the webhook prompt, dialogue, estimates, architecture, and tradeoffs above are original.
