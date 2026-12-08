# Design a Global API Usage Metering and Real-Time Quota Platform

**Difficulty:** Senior / Staff-leaning  
**Primary themes:** distributed counters, databases, caching, queues, idempotency, consistency, multi-region reliability, hot keys, reconciliation  
**Interview time budget:** roughly 45 minutes  
**Educational walkthrough:** intentionally more detailed than what you would say during the timed interview

This is an original walkthrough organized using Hello Interview's public [System Design Delivery Framework](https://www.hellointerview.com/learn/system-design/in-a-hurry/delivery): requirements, core entities, interface, a simple complete design built one operation at a time, and then focused deep dives. The framework emphasizes completing a working system before adding scale-driven complexity, and Hello Interview's public API guidance recommends deriving identity from authentication rather than trusting caller-supplied identity. genui{"citation":{"refs":["turn754687664search1","turn754687664search4","turn754687664search6"]}}

The problem, assumptions, dialogue, arithmetic, data model, and design choices below are original. Recent repository walkthroughs covered bulk data export, production traffic replay, global IP address management, distributed prefix/KV caching, and multi-tenant inference serving. This problem deliberately rotates to a counter-heavy control-plane/data-plane design with a different consistency boundary.

---

## Interviewer prompt

> Design a multi-tenant platform that meters API usage and enforces customer quotas globally.
>
> Product teams integrate a small decision API or sidecar into their request path. Before serving an operation, they ask whether the tenant may consume some number of units—requests, tokens, bytes, GPU milliseconds, or another configured metric. The platform should answer quickly, prevent customers from materially exceeding hard quotas, support burst and sustained-rate limits, expose near-real-time usage, and produce an auditable usage ledger for billing.
>
> Traffic is multi-region, retries and duplicate events are normal, individual tenants can become hot, and the metering pipeline must recover from outages without losing billable usage.

## Targeted clarifying questions with assumed interviewer answers

### Product and scope

**Candidate:** Are we building a generic policy language or a focused quota product?

**Interviewer:** Keep policy focused. Support fixed-window allowances such as 10 million tokens per month, token-bucket rate limits such as 5,000 requests per second with a burst of 20,000, and optional dimensions such as tenant, API, model, or region.

**Candidate:** Which operations matter most?

**Interviewer:** A product service must check and consume quota synchronously. Customers need near-real-time usage and administrators need to create or change plans. Billing needs an immutable export of accepted usage.

**Candidate:** Is the usage amount always known before work starts?

**Interviewer:** No. Request count may be known immediately, but generated tokens or compute time are known only afterward. Support a reservation followed by finalization.

**Candidate:** Do we need payments, invoices, or pricing?

**Interviewer:** No. Produce correct metered quantities and an export; another system prices and invoices them.

**Candidate:** Should the platform proxy customer traffic?

**Interviewer:** No. It exposes a low-latency authorization API and an asynchronous usage-ingestion API. A library, sidecar, gateway, or product service calls it.

### Correctness and availability

**Candidate:** What does “prevent exceeding quota” mean during partitions?

**Interviewer:** For a hard contractual quota, acknowledged consumption must not exceed the configured allowance except for a small, explicitly bounded oversubscription budget. It is acceptable to reject traffic when safe capacity cannot be proven. Softer rate limits may fail open under a configured policy.

**Candidate:** Must every decision be globally linearizable?

**Interviewer:** No. That would be too slow and fragile. Use a design that keeps oversubscription bounded and explain the contract.

**Candidate:** What happens when a client times out and retries?

**Interviewer:** Reusing the same idempotency key must return the same logical result and must not charge twice.

**Candidate:** Can finalized actual usage exceed a reservation?

**Interviewer:** Yes, within a configured maximum. The service should try to extend the reservation as work progresses. If actual usage exceeds reserved capacity, record it truthfully, flag the account, and apply policy to subsequent work; never erase real usage to make counters look clean.

### Scale and latency

**Candidate:** What scale should I design for?

**Interviewer:** Assume 50,000 tenants, 20 million quota decisions per second globally at peak, 2 million finalization events per second, 20 regions, and a few tenants responsible for a large fraction of traffic.

**Candidate:** What latency and freshness targets matter?

**Interviewer:** The decision API should be under 10 ms p99 within a region and 99.99% available. Usage dashboards may lag by 30 seconds. Billing exports must be complete within 15 minutes and explainable months later.

**Candidate:** How long is history retained?

**Interviewer:** Keep the auditable usage ledger for seven years, but hot decision state only needs the active windows and recent idempotency records.

### Security and tenancy

**Candidate:** How is tenant identity established?

**Interviewer:** Mutual TLS or a signed service token identifies the calling workload and tenant. The request body never supplies an authoritative tenant ID.

**Candidate:** Do tenants share quota?

**Interviewer:** A plan may have a parent account allowance with child project limits. Keep the baseline to a single quota subject, then discuss hierarchical quota as a deep-dive extension.

> **What I would say aloud:** “I see two related but different jobs: a synchronous admission path that must be fast and safely bounded, and an asynchronous accounting path that must be exact, replayable, and auditable. I’ll design those as separate planes joined by immutable usage events.”

---

# 1. Requirements (~5 minutes)

The interview time box is about five minutes. The detailed explanation below teaches why each requirement shapes the design.

## Functional requirements

Prioritize three end-to-end capabilities:

1. **Check and consume quota.** An authenticated product service submits an operation ID, metric, amount or reservation, and quota dimensions. The platform returns allow or deny plus remaining capacity and a decision token. Repeating the same operation ID returns the same logical decision.
2. **Finalize and meter actual usage.** The service reports actual usage after execution. The platform releases unused reservation, records overage truthfully, and emits an immutable billable usage record exactly once logically despite duplicate delivery.
3. **Configure and inspect.** Authorized administrators create versioned quota policies; customers read near-real-time usage and remaining allowance; billing exports an immutable ledger by tenant, metric, and period.

Useful but out of scope for the core interview:

- invoice generation, currency, tax, discounts, and payment collection;
- a general-purpose policy language;
- proxying the customer's API traffic;
- arbitrary analytics queries over seven years of raw events;
- automatically estimating future usage;
- implementing identity issuance itself.

## Non-functional requirements

1. **Decision latency:** regional p99 under **10 ms**, with no synchronous cross-region round trip in the common path.
2. **Scale:** **20 million decisions/s** and **2 million finalizations/s** globally at peak, across 20 regions, with highly skewed tenants.
3. **Availability:** **99.99%** for the regional decision API; one region or one ledger consumer failure must not stop healthy regions.
4. **Correctness:** no duplicate charge for one idempotency key; hard-quota oversubscription is bounded by explicitly allocated regional leases, not by an unbounded eventually consistent counter.
5. **Freshness and durability:** dashboards within **30 seconds**; complete billing export within **15 minutes**; acknowledged ledger events survive an availability-zone failure; seven-year ledger retention.

## Scope contract

The system meters named integer units. A quota key is conceptually:

```text
(tenant, metric, dimension-set, policy-version, window)
```

Examples:

- `tenant=acme, metric=requests, api=search, window=2026-12-08T15:00Z/1m`
- `tenant=acme, metric=output_tokens, model=large-v4, window=2026-12/1mo`

Integer units avoid floating-point ambiguity. If a business metric is fractional, the policy defines a smallest unit—for example micro-dollars or milliseconds.

## Consistency and availability contract

We should not vaguely say “eventually consistent.” Different surfaces need different guarantees:

| Surface | Contract |
|---|---|
| Policy publication | A decision uses one immutable policy version; activation is atomic per quota key |
| Idempotent decision | Same authenticated tenant + operation ID returns the same logical decision |
| Regional admission | Strongly serialized within the owner shard for a regional lease |
| Global hard quota | Sum of outstanding regional leases never exceeds global allowance plus a configured emergency budget |
| Ledger | Append-only, at-least-once transport with idempotent materialization into one logical usage record |
| Dashboard | Eventual, target under 30 seconds; may lag but never claims to be the billing authority |
| Billing export | Complete, deterministic, versioned snapshot; corrections are compensating entries, not mutation of history |

During a network partition:

- a region may continue admitting only from capacity already leased to it;
- when its lease is exhausted and it cannot reach the allocation authority, a hard quota fails closed;
- a soft quota follows configured fail-open or fail-closed policy;
- usage finalizations are durably buffered and replayed later;
- the dashboard may be stale and must show its freshness timestamp.

> **What I would say aloud:** “I’m not promising a globally linearizable counter on every request. I’m promising something more useful: regional low latency, idempotent decisions, and a hard upper bound created by distributing non-overlapping spendable quota leases. The billing ledger is independently durable and reconcilable.”

---

# 2. Core entities (~2 minutes)

Name the nouns before designing tables:

| Entity | Purpose |
|---|---|
| **Tenant** | Authenticated account and residency/failure policy |
| **QuotaPolicy** | Immutable definition of metric, dimensions, algorithm, allowance, burst, and effective interval |
| **QuotaKey** | Concrete subject to which a policy applies, such as tenant + API |
| **CapacityLease** | Non-overlapping amount of a hard quota delegated to one regional shard for an epoch |
| **UsageOperation** | Idempotent logical operation with requested, reserved, finalized, and status fields |
| **UsageEvent** | Immutable accounting fact emitted for reservation, finalization, expiration, or correction |
| **CounterState** | Hot regional state for a quota key/window/lease |
| **UsageAggregate** | Materialized near-real-time totals for dashboards and reconciliation |
| **BillingExport** | Versioned manifest of immutable ledger partitions and checksums |

Do not start by drawing twelve tables. The first important relationship is:

```text
QuotaPolicy -> QuotaKey -> CapacityLease -> UsageOperation -> UsageEvent
```

The design can introduce fields when a component needs them.

> **What I would say aloud:** “The key distinction is between a mutable, optimized counter used to decide now and an immutable event used to prove later. I will not make a Redis-style counter the billing source of truth.”

---

# 3. API or system interface (~5 minutes)

All requests are authenticated. The gateway derives `tenant_id`, workload identity, allowed dimensions, and administrator role from mTLS or a signed token. A caller cannot charge or query another tenant by putting its ID in JSON.

## 3.1 Check and reserve quota

```http
POST /v1/quota/operations/{operation_id}:reserve
Authorization: Bearer <service-token>
Idempotency-Key: req_8f1...
Content-Type: application/json

{
  "metric": "output_tokens",
  "dimensions": {
    "model": "large-v4",
    "api": "chat"
  },
  "requested_units": 1200,
  "max_actual_units": 2000,
  "reservation_ttl_seconds": 120
}
```

The authenticated tenant and path `operation_id` form the idempotency scope. The header is useful for transport tracing, but the stable business identifier is `operation_id`.

Allowed response:

```json
{
  "operation_id": "op_01J...",
  "decision": "ALLOW",
  "reserved_units": 1200,
  "policy_version": "qpv_492",
  "quota_window": "2026-12",
  "remaining_estimate": 4382100,
  "decision_token": "signed:tenant/key/window/op/lease/epoch/expiry",
  "expires_at": "2026-12-08T17:02:00Z"
}
```

Denied response:

```json
{
  "operation_id": "op_01J...",
  "decision": "DENY",
  "reason": "QUOTA_EXHAUSTED",
  "retry_after": "2027-01-01T00:00:00Z",
  "policy_version": "qpv_492"
}
```

Why return a signed decision token? It binds the operation to tenant, policy version, lease epoch, reservation, and expiration. Finalization can reject tampering without trusting caller-supplied identity. It is not the ledger itself; the server still persists authoritative operation state.

For fixed-cost operations, `requested_units == max_actual_units`, and the client may reserve and finalize in one call:

```http
POST /v1/quota/operations/{operation_id}:consume
```

## 3.2 Extend a reservation

Long generations or data transfers may need more capacity:

```http
POST /v1/quota/operations/{operation_id}:extend

{
  "additional_units": 500,
  "decision_token": "signed:..."
}
```

The operation shard serializes the extension with finalization. A retry returns the same extension result when `extension_id` is reused.

## 3.3 Finalize actual usage

```http
POST /v1/quota/operations/{operation_id}:finalize

{
  "actual_units": 1638,
  "outcome": "SUCCEEDED",
  "decision_token": "signed:...",
  "observed_at": "2026-12-08T17:01:41.282Z"
}
```

Response:

```json
{
  "operation_id": "op_01J...",
  "status": "FINALIZED",
  "billed_units": 1638,
  "released_units": 62,
  "usage_record_id": "usage_01J..."
}
```

If the caller sends the same finalization again, it receives the stored result. If it sends a conflicting `actual_units`, return `409 CONFLICT` and audit it rather than silently changing history.

## 3.4 Asynchronous usage ingestion

Some products cannot put quota checks in the request path or need to submit supplemental measurements:

```http
POST /v1/usage-events:batch

{
  "events": [
    {
      "event_id": "evt_01J...",
      "metric": "gpu_milliseconds",
      "units": 842,
      "dimensions": {"model": "embed-v3"},
      "occurred_at": "2026-12-08T17:01:32.100Z"
    }
  ]
}
```

This endpoint durably accepts events but cannot retroactively guarantee a hard quota. It is for accounting, soft quota, or measurements complementary to a prior decision.

## 3.5 Policy management

```http
POST /v1/quota-policies

{
  "metric": "output_tokens",
  "dimensions": ["model", "api"],
  "algorithm": "FIXED_WINDOW_WITH_BURST_RATE",
  "window": "CALENDAR_MONTH_UTC",
  "allowance_units": 10000000,
  "rate_per_second": 5000,
  "burst_units": 20000,
  "hardness": "HARD",
  "effective_at": "2027-01-01T00:00:00Z"
}
```

Updating creates a new immutable version. A separate activation pointer decides which version applies from an effective timestamp.

## 3.6 Read usage

```http
GET /v1/usage?metric=output_tokens&from=2026-12-01T00:00:00Z&to=2027-01-01T00:00:00Z&group_by=model
```

```json
{
  "as_of": "2026-12-08T17:01:45Z",
  "policy_version": "qpv_492",
  "series": [
    {"dimensions": {"model": "large-v4"}, "finalized_units": 5617900, "reserved_units": 31000}
  ]
}
```

`as_of` makes dashboard staleness explicit.

> **What I would say aloud:** “The reserve, extend, and finalize endpoints map directly to variable-cost work. Identity comes from authentication, not the body. The operation ID is the business idempotency key, and conflicting retries become visible errors rather than duplicate charges.”

---

# 4. Optional data flow

This problem benefits from separating the decision flow from the accounting flow.

## Synchronous decision flow

1. Product service authenticates to the nearest regional endpoint.
2. Gateway derives tenant and validates metric/dimension permissions.
3. Router hashes the concrete quota key to one regional counter shard.
4. Shard loads the immutable policy snapshot from local memory.
5. In one serialized state-machine command, it checks idempotency, rate bucket, regional capacity lease, and active reservations.
6. If allowed, it decrements spendable lease capacity, stores `UsageOperation=RESERVED`, appends an outbox record, and returns the signed decision.
7. If denied, it stores the idempotent denial for a short TTL and returns the reason.

## Asynchronous accounting flow

1. The shard's outbox publisher appends `UsageEvent` records to a replicated partitioned log.
2. Stream processors deduplicate by event ID and materialize dashboard aggregates.
3. A ledger sink writes immutable, date/tenant/hash-partitioned files to object storage and commits manifests.
4. Reconciliation compares operation state, lease debits, log offsets, ledger files, and aggregates.
5. Billing export freezes a cutoff, waits for all source partitions to cross the watermark, then writes a checksummed manifest.

## Finalization flow

1. Product service sends actual usage and the decision token.
2. The same operation shard serializes against extension or expiry.
3. It charges actual units, releases unused reservation, or records overage.
4. Transactionally with state change, it writes a finalization event to the outbox.
5. The response includes the stable usage record ID.

---

# 5. High-level design (~10–15 minutes)

Build the simplest complete design one operation at a time. Do not begin with multi-region lease theory; first make one region work.

## Compact architecture

```mermaid
flowchart TD
    C["Product services"] --> G["Regional quota gateway"]
    G --> R["Quota router"]
    R --> S["Counter shards"]
    S --> D[("Hot state + outbox")]
    D --> L["Replicated usage log"]
    L --> A["Aggregate processors"]
    L --> O[("Immutable ledger")]
    A --> Q[("Usage query store")]
    P["Policy control plane"] --> B["Versioned snapshot bus"]
    B --> G
    B --> S
    X["Global lease allocator"] --> S
```

The control plane changes policy and allocates bounded capacity. The data plane decides locally. The log and ledger make accounting replayable.

## Step 1: configure a quota policy

An administrator creates a policy. The **Policy Service** validates:

- metric name and unit;
- allowed dimension keys and their cardinality limits;
- window semantics and timezone;
- fixed allowance, rate, and burst;
- hard versus soft behavior;
- effective timestamp and optional expiration;
- regions allowed by data residency.

Store immutable versions in a relational database because policy updates need transactions, uniqueness, audit history, and queries by tenant/effective time.

```sql
quota_policy_version(
  policy_version_id  UUID PRIMARY KEY,
  tenant_id          UUID NOT NULL,
  metric             TEXT NOT NULL,
  dimension_schema   JSONB NOT NULL,
  algorithm          TEXT NOT NULL,
  allowance_units    BIGINT,
  rate_units_per_sec BIGINT,
  burst_units        BIGINT,
  hardness           TEXT NOT NULL,
  window_spec        JSONB NOT NULL,
  effective_at       TIMESTAMPTZ NOT NULL,
  expires_at         TIMESTAMPTZ,
  created_by         TEXT NOT NULL,
  config_hash        BYTEA NOT NULL
)
```

An activation transaction writes the version and an outbox event. A publisher creates a signed, versioned policy snapshot. Regional gateways and counter shards subscribe and keep recent snapshots in memory, with durable local disk as restart protection.

Why not query the policy database on every decision? At 20 million decisions/s, the database would be a latency and availability dependency. Policy is read-mostly and versioned, so broadcast plus local cache is a better access pattern.

Activation rule:

```text
policy = newest version whose effective_at <= operation_start and expires_at > operation_start
```

An accepted operation remains pinned to that version through finalization.

Request trace:

1. Admin creates `qpv_492`.
2. SQL transaction commits version + outbox.
3. Snapshot publisher signs revision 88017.
4. Regions validate signature and atomically swap their in-memory pointer.
5. New operations use `qpv_492`; existing operations keep their pinned version.

> **What I would say aloud:** “Policy versions are immutable. I distribute snapshots and atomically move an activation pointer, so the fast path reads memory and every decision can say exactly which policy it used.”

## Step 2: reserve quota in one region

Start with a single region and one owner shard per quota key.

The **Quota Gateway** authenticates, canonicalizes dimensions, resolves the local snapshot, and computes:

```text
quota_key_hash = H(tenant_id, metric, sorted_dimensions, policy_version, window_id)
```

Canonicalization matters. `{"api":"chat","model":"x"}` and `{"model":"x","api":"chat"}` must become the same key. Unknown dimensions are rejected; unbounded free-form labels would create a cardinality attack.

The **Quota Router** maps the hash to a replicated **Counter Shard**. Each shard is a small consensus group across three availability zones. The leader serializes state transitions; followers replicate the write-ahead log.

Minimal hot state:

```text
CounterState {
  quota_key_hash
  window_id
  policy_version
  lease_epoch
  leased_units
  consumed_units
  reserved_units
  rate_tokens
  rate_refill_timestamp
  state_version
}

UsageOperation {
  tenant_id
  operation_id
  quota_key_hash
  requested_units
  reserved_units
  finalized_units
  status: RESERVED | FINALIZED | EXPIRED | DENIED
  policy_version
  lease_id
  lease_epoch
  expires_at
  result_digest
}
```

In one replicated command:

1. Look up `(tenant_id, operation_id)`.
2. If it exists, return its stored result.
3. Refill the token bucket based on monotonic elapsed time.
4. Check rate tokens and allowance:

```text
available = leased_units - consumed_units - reserved_units
```

5. If both pass, decrement rate tokens, increment `reserved_units`, store the operation, and append an outbox row.
6. Replicate to quorum.
7. Return allow only after quorum commit.

The shard can use an embedded LSM/B-tree state store backed by a replicated log. An external relational database is also workable at lower scale, but 20 million serialized decisions/s with hot keys favors partitioned state-machine ownership.

Why reserve instead of immediately consume variable work? If a 1,200-token generation stops at 300 tokens, charging all 1,200 is wrong. Reservation makes concurrency safe without pretending the estimate is final.

## Step 3: finalize usage

Finalization routes by the stable operation ID to the same shard. The shard verifies the decision token and loads the authoritative operation.

For `actual <= reserved`:

```text
reserved_units -= reservation
consumed_units += actual
released_units = reservation - actual
status = FINALIZED
```

For `actual > reserved`:

1. Consume additional locally available capacity if possible.
2. Record the full actual usage regardless.
3. Mark any unreserved portion as `overage_units`.
4. Trigger an account signal so future admissions can fail closed, throttle, or require prepayment according to policy.

The same state transition creates an outbox event:

```json
{
  "event_id": "evt_final_op_01J...",
  "event_type": "USAGE_FINALIZED",
  "tenant_id": "derived-tenant",
  "operation_id": "op_01J...",
  "quota_key_hash": "sha256:...",
  "metric": "output_tokens",
  "units": 1638,
  "policy_version": "qpv_492",
  "lease_id": "lease_use1_991",
  "lease_epoch": 38,
  "occurred_at": "2026-12-08T17:01:41.282Z",
  "committed_at": "2026-12-08T17:01:41.301Z"
}
```

The outbox is essential because a naive “update counter, then publish” dual write can lose billing events if the process crashes between the two steps. State and outbox share the same replicated commit. A publisher may send the event multiple times; downstream consumers deduplicate by `event_id`.

## Step 4: expire abandoned reservations

Clients can crash after receiving allowance. Reservations therefore have a TTL.

Each shard maintains a timing wheel or buckets expirations by second/minute:

```text
expiration_bucket = floor(expires_at / bucket_width)
```

At expiry, the shard conditionally transitions `RESERVED -> EXPIRED`, releases capacity, and emits `RESERVATION_EXPIRED`. Finalize racing with expiry is safe because the shard serializes both and only one status transition wins.

Do not scan every operation table row. The timer index makes work proportional to expiring reservations.

## Step 5: build usage views and the billing ledger

The outbox publisher appends events to a partitioned replicated log. Partition by `hash(tenant_id, quota_key_hash)` to preserve order for one key while spreading tenants across partitions.

Two consumer paths:

### Near-real-time aggregates

A stateful stream processor deduplicates by `event_id` and updates:

```text
UsageAggregate {
  tenant_id
  metric
  normalized_dimensions
  window_id
  finalized_units
  active_reserved_units
  overage_units
  max_source_offset_by_partition
  updated_at
}
```

The query store may be a distributed wide-column or OLAP database keyed by tenant + time bucket. Dashboards read these aggregates, never the decision shard.

### Immutable ledger

A ledger sink writes compressed columnar files to object storage:

```text
/ledger/date=2026-12-08/tenant_bucket=037/hour=17/part-...parquet
```

It commits files using a manifest containing:

- file path and content hash;
- source partition and inclusive offset range;
- row count and unit sum by metric;
- schema version;
- encryption key version;
- writer attempt and commit timestamp.

Object storage supplies cheap, durable seven-year retention. A catalog tracks committed manifests. A file is visible only after its manifest commits, avoiding partial export.

Corrections are new immutable events referring to the prior usage record:

```text
ADJUSTMENT(original_usage_record_id, delta_units, reason, approver)
```

Never edit seven-year history in place.

## Step 6: expose usage and export

The Usage Query Service reads materialized aggregates. It returns an `as_of` watermark so clients understand freshness.

For billing export:

1. Choose cutoff `T`.
2. Record required source offsets for all log partitions at `T`.
3. Wait until ledger manifests cover every required offset.
4. Verify no gaps or overlaps.
5. Write an immutable export manifest with file hashes and totals.
6. Mark the export `COMPLETE`.

If a partition is behind, the export stays `BUILDING`; it does not publish a plausible but incomplete invoice input.

> **What I would say aloud:** “The counter shard answers admission; the ledger proves usage. Transactional outbox removes the state/event dual-write hole, at-least-once delivery is made logically exactly-once by stable event IDs, and exports publish only after partition watermarks prove completeness.”

---

# Scale estimates that change design decisions

Avoid arithmetic theater. Calculate only where the result changes architecture.

## Decision throughput and sharding

Peak decisions:

```text
20,000,000 decisions/s globally
/ 20 regions
= 1,000,000 decisions/s per region on average
```

Assume 10× regional skew during an incident or product launch:

```text
regional design target ≈ 10,000,000 decisions/s
```

If one replicated shard group safely commits 25,000 small state-machine operations/s:

```text
10,000,000 / 25,000 = 400 shard groups
```

With 50% headroom, target about **600 shard groups** in the largest region. The exact benchmark depends on implementation and quorum latency, but the order of magnitude rules out one database primary and justifies deterministic partitioning.

## Idempotency-state size

Suppose a region receives 1 million operations/s average and retains decision records for 24 hours. At 250 bytes of compact key/result metadata:

```text
1,000,000 * 86,400 * 250 bytes ≈ 21.6 TB per region
```

That is too much for expensive RAM. Therefore:

- keep active reservations and a recent hot idempotency cache in memory;
- persist operation records in the shard's local SSD state store;
- compact expired denials and old finalized operations aggressively after the client retry horizon;
- retain the immutable ledger in object storage, not all decision objects forever.

If clients need seven-day retry identity, store a compact digest/result pointer rather than the entire request.

## Usage log bandwidth

Assume:

- 2 million finalizations/s;
- 300 bytes average encoded event including envelope;
- replication factor 3.

```text
2,000,000 * 300 bytes = 600 MB/s logical
600 MB/s * 3 = 1.8 GB/s replicated ingress
```

This needs a partitioned log, batched compression, and many brokers. It also argues against sending per-token events. Aggregate tokens within an operation and emit reservation extensions only at coarse thresholds.

## Hot-tenant decision

If one tenant contributes 15% of 20 million decisions/s:

```text
3,000,000 decisions/s for one tenant
```

Hashing only by tenant would create a catastrophic hot shard. The routing key must include quota key dimensions or subshard ID, and shared parent quotas need a special design discussed below.

## Lease sizing

For a tenant consuming 100,000 units/s in one region, a 10-second regional lease contains about 1 million units. If the region is isolated just after renewal, that is its bounded exposure. Shorter leases reduce stranded capacity and oversubscription risk but increase allocator traffic. Lease duration and refill threshold are business correctness parameters, not mere cache TTLs.

> **What I would say aloud:** “The estimates force hundreds of regional shard groups, SSD-backed idempotency rather than all-RAM state, a partitioned compressed log, and subsharding for hot tenants. Lease size directly defines the hard-quota risk envelope.”

---

# 6. Deep dives (~10–15 minutes)

Choose two or three cruxes. Here the strongest set is global hard-quota consistency, hot-key/fair scheduling, and auditable reliability.

## Deep dive 1: enforce a global hard quota without a cross-region round trip

### Where the baseline breaks

In one region, a shard can serialize `available >= requested`. Across 20 regions, independent regional counters can each see stale global remaining capacity and collectively overspend.

Example: 1,000 units remain. Five regions each see 1,000 and admit 800. Eventual replication produces 4,000 units of usage—unbounded relative to the allowance.

Calling a global database on every request fixes ordering but breaks the 10 ms regional p99 and turns a WAN partition into global downtime.

### Plausible approaches

| Approach | Benefit | Problem |
|---|---|---|
| Global linearizable counter | Simple, strongest semantics | WAN latency, hot leader, partition availability |
| Eventually consistent CRDT counter | Excellent availability | Cannot prevent overspend; only detects it later |
| Escrow / capacity leases | Local fast decisions with bounded global total | Capacity can be stranded; allocator complexity |
| Static regional split | Simple form of escrow | Poor utilization when traffic shifts |
| Central admission plus regional cache | Easier control | Cache invalidation can overspend unless entries are spendable leases |

### Selection: escrow-style regional capacity leases

An **escrow lease** delegates a non-overlapping portion of a scarce resource. If the global allowance is 10 million units, the allocator can give:

```text
us-east: 4.0M
us-west: 2.0M
eu-west: 2.5M
ap-south: 1.0M
unallocated reserve: 0.5M
sum <= 10M
```

Regional decisions spend only their local delegated amount. Therefore, even if regions cannot communicate, total acknowledged spend cannot exceed the allowance, assuming leases are never duplicated.

### Lease allocator data model

```text
CapacityLease {
  lease_id
  quota_key_hash
  window_id
  region
  units
  consumed_reported
  allocator_epoch
  lease_sequence
  valid_from
  valid_until
  state: ACTIVE | DRAINING | RETURNED | EXPIRED
}
```

The allocator is a consensus-backed state machine partitioned by `quota_key_hash`. It guarantees:

```text
sum(active_or_unreconciled_lease.units) <= global_allowance + emergency_budget
```

It does not reclaim a lease merely because its wall-clock TTL passed unless it can prove the old owner is fenced. Otherwise, clock skew or a paused process could let old and new owners both spend the same units.

### Fencing with epochs

Each allocation authority has an epoch. Every regional spend records `lease_id + allocator_epoch`. When reassigning a region or recovering a shard:

1. Advance the epoch in consensus.
2. Publish the new epoch.
3. New owners reject commands from older epochs.
4. The allocator counts unresolved old-epoch consumption conservatively until reconciled.

A **fencing token** is a monotonically increasing number that lets storage reject stale owners. A lease expiration time alone is not sufficient fencing.

### Dynamic rebalancing

Regions request more capacity when below, say, 20%. They report committed consumption and can return unused capacity. The allocator holds an unassigned reserve to absorb traffic shifts.

Refill policy can use:

- recent regional burn rate;
- expected time to depletion;
- current unallocated capacity;
- tenant priority;
- network health;
- maximum per-lease exposure.

If one region has stranded capacity while another is empty:

1. Mark old lease `DRAINING`.
2. Stop new reservations against it.
3. Wait for active reservations to finalize or expire.
4. Reconcile consumed and unused units.
5. Return proven unused capacity.
6. Issue a new lease elsewhere.

Do not “move” the same lease by changing a region field.

### What about monthly quota plus per-second rate?

Use two mechanisms in the same atomic decision:

- monthly hard allowance uses capacity leases;
- burst/sustained rate uses a regional token bucket.

A globally exact per-second limit would again need coordination. Define the product contract carefully: either allocate regional rate budgets, or state that the global rate has bounded burst proportional to active regional allocations.

### Failure modes

- **Allocator unavailable:** regions continue from existing leases; hard quota rejects after local exhaustion.
- **Region isolated:** it cannot refill. Its maximum continued admission is its remaining lease.
- **Shard loses quorum:** that shard stops acknowledging new spend; another owner takes over only with a higher fencing epoch.
- **Consumption report delayed:** allocator treats issued lease units as unavailable, which is safe but may reduce utilization.
- **Bad clock:** fixed calendar windows derive from signed policy and trusted time bounds; leases use epochs and conservative expiry, not client clocks.

### Observability

Track:

- global allowance versus issued, consumed, reserved, returned, and unallocated units;
- per-region seconds-to-exhaustion;
- refill latency and denial due to allocator unavailability;
- epoch conflicts and stale-owner rejections;
- stranded-capacity percentage;
- actual oversubscription and emergency-budget use.

> **What I would say aloud:** “Escrow converts a global coordination problem into a capacity-allocation problem. Every region spends locally, but the allocator never issues overlapping units. Epoch fencing prevents a stale owner from spending a reissued lease. The tradeoff is temporary capacity stranding, which I prefer to unbounded overspend or a WAN hop on every request.”

## Deep dive 2: hot keys, hierarchical quotas, and fairness

### Where the baseline breaks

Hashing a concrete quota key to one shard preserves serialization, but a single enterprise may generate millions of decisions per second. A parent monthly allowance shared by thousands of projects is one logical hot key.

Simply adding replicas does not increase write throughput when one leader must serialize every decrement.

### Plausible approaches

| Approach | Benefit | Problem |
|---|---|---|
| One owner per parent quota | Simple exact ordering | Hot-key ceiling |
| Random subshards with async sum | High throughput | Can overspend unless capacity is partitioned |
| Per-project child quotas only | Scales naturally | Cannot enforce shared parent allowance |
| Local token batches / subleases | High throughput, bounded correctness | More lease layers and stranded capacity |
| Probabilistic admission near limit | Less coordination | Not acceptable for hard quota without a bound |

### Selection: hierarchical subleases

Apply escrow recursively:

1. Global allocator delegates a tenant/window lease to a region.
2. Regional coordinator splits it into subleases across `N` counter shards.
3. Each shard admits locally from its sublease.
4. Idle subleases drain and return capacity.

Routing can hash `operation_id` or a stable project dimension to a subshard:

```text
subshard = H(project_id or operation_id) mod N
```

The sum of subleases cannot exceed the regional lease, so throughput scales without losing the upper bound.

For parent + child quotas, one operation must satisfy both:

```text
ALLOW if child_available >= units AND parent_sublease_available >= units
```

Place the child's counter and its parent sublease on the same shard when possible. If they cannot be colocated, avoid a distributed transaction on every request by preallocating parent capacity to child/shard subleases. That is another escrow layer.

### Adaptive shard count

Start with one subshard per key. Split when:

- leader CPU or commit latency crosses threshold;
- decision QPS is sustained above capacity;
- queueing threatens the p99 SLO.

A versioned routing record specifies `subshard_count` and epoch. During a split:

1. Stop issuing fresh capacity to old layout.
2. Allocate new non-overlapping subleases.
3. Route new operation IDs to the new epoch.
4. Keep old operation IDs routed to old shards for finalize/expiry.
5. Retire old state after the maximum reservation and retry horizon.

This avoids moving active reservations mid-flight.

### Fairness and overload

Capacity isolation alone does not prevent one tenant from consuming all worker queues. At the gateway and shard:

- per-tenant concurrency caps;
- weighted fair queues for control commands;
- small bounded admission queues;
- deadline-aware rejection;
- separate pools for reserve/finalize versus analytics reads;
- reserve CPU for finalization and expiry, which release capacity and preserve accounting.

Prioritize finalization over new reservations during overload. Otherwise the system can reject work while capacity is trapped in completed but unprocessed reservations.

Return explicit overload responses:

```http
429 Too Many Requests
Retry-After: 0.050
```

Use `429` for tenant/policy limits and `503` for platform capacity or shard unavailability. The distinction helps clients back off appropriately.

### Cache behavior

Safe caches:

- immutable policy snapshots;
- routing table revisions;
- recent idempotency results;
- signed decision-token verification keys.

Unsafe as authority:

- a read cache of “remaining quota” used to admit work;
- dashboard aggregates used for enforcement;
- stale tenant-plan lookup after effective policy change.

If a gateway caches idempotency results, the shard remains authoritative. A cache miss goes to the shard; a cache hit is returned only when bound to the same operation, policy version, and result digest.

### Failure modes and metrics

- **Split-brain routing revision:** shard validates routing epoch and forwards/rejects stale commands.
- **Sublease imbalance:** return/drain idle capacity; track utilization distribution.
- **Noisy tenant:** weighted queues and per-tenant caps protect others.
- **Dimension explosion:** validate schema, cap cardinality, and reject unknown labels.
- **Finalize starvation:** dedicated priority queue and SLO.

Measure QPS and p99 by tenant, quota key, shard, command type, and decision. Alert on top-key share, routing-epoch mismatches, queue age, finalize delay, and sublease imbalance.

> **What I would say aloud:** “I cannot scale a hot exact counter with read replicas. I scale it by subdividing the spendable resource itself. Subleases make each shard independent while preserving the parent bound. Active operations stay pinned to their routing epoch so resharding does not orphan finalizations.”

## Deep dive 3: idempotency, ledger completeness, and reconciliation

### Where the baseline breaks

Distributed failures create ambiguous outcomes:

- the shard commits allowance but the response is lost;
- the client finalizes twice;
- the outbox publishes twice;
- the ledger writer uploads a file but crashes before catalog commit;
- an aggregate processor checkpoints before or after a state update;
- a bug causes counter state and exported totals to disagree.

Claiming “exactly-once messaging” does not solve all of these layers.

### Plausible approaches

| Approach | Benefit | Problem |
|---|---|---|
| Best-effort counters | Cheap | Not billable or explainable |
| Distributed transaction from shard to object storage | Strong in theory | Impractical across log, stream, and object store |
| Exactly-once broker feature | Helps one processing boundary | Does not cover external side effects and client retries |
| At-least-once + stable IDs + outbox + manifests | Practical end-to-end correctness | Requires explicit dedupe and reconciliation |

### Selection: layered idempotency

Use a stable identifier at each boundary:

| Boundary | Stable key |
|---|---|
| Client reserve | `tenant_id + operation_id` |
| Reservation extension | `operation_id + extension_id` |
| Finalization | `operation_id` with immutable final result |
| Outbox event | deterministic `event_type + operation_id + transition_version` |
| Stream materialization | `event_id` plus source offset checkpoint |
| Ledger file | source partition + offset range + content hash |
| Billing export | tenant + billing period + export revision |

The server stores the response or a response digest with the idempotency record. A retry after “commit succeeded, response lost” returns the original allow/deny.

### Outbox and log semantics

The shard's replicated transaction changes operation state and appends an outbox record. The publisher:

1. reads unpublished outbox rows in commit order;
2. writes them to the broker;
3. records the broker acknowledgement;
4. may repeat after a crash.

Consumers deduplicate. We accept at-least-once delivery because duplicate transport is cheaper and safer than losing usage.

### Ledger writer commit protocol

For each source partition:

1. Read a contiguous offset range.
2. Write a temporary immutable object with attempt ID.
3. Compute row count, sums, min/max event time, and content hash.
4. Transactionally commit a manifest entry with the offset range.
5. Only manifest-referenced objects are visible.
6. Garbage-collect unreferenced attempt objects later.

The catalog rejects overlapping committed ranges. Missing ranges remain visible as gaps.

### Late events and event time

Billing uses `occurred_at` according to policy, but processing uses `committed_at` and source offsets for completeness. Clients cannot freely backdate usage:

- validate allowed clock skew;
- preserve both timestamps;
- route very late events into an adjustment workflow;
- export revisions include late adjustments rather than rewriting a closed invoice input silently.

### Reconciliation

Run several comparisons:

1. **Shard reconciliation:** for each lease,

```text
issued = active_reserved + finalized_consumed + expired_released + unused_returned
```

2. **Log reconciliation:** every committed outbox transition has a broker event or remains pending.
3. **Ledger reconciliation:** committed source offsets have exactly one manifest-covered range.
4. **Aggregate reconciliation:** recompute sampled tenant/window totals from the immutable ledger and compare with query-store totals.
5. **Billing reconciliation:** export manifest totals equal ledger totals for its covered offsets and adjustment revision.

Do not auto-correct unexplained money-like differences by overwriting totals. Quarantine the export, page the owner, and create an explicit compensating record after diagnosis.

### Retention and privacy

Ledger records contain tenant IDs and usage dimensions, not prompt bodies or arbitrary request payloads. Encrypt in transit and at rest, use tenant-aware access control, and tokenize sensitive identifiers. Seven-year retention increases audit value and breach impact, so keep the schema intentionally minimal.

### Observability

Golden signals are not enough. Add correctness signals:

- duplicate reserve/finalize rate;
- conflicting idempotency payloads;
- outbox age and unpublished count;
- broker consumer lag;
- missing/overlapping ledger offset ranges;
- aggregate-versus-ledger drift;
- export completion latency;
- unexplained adjustment volume;
- per-metric unit conservation errors.

> **What I would say aloud:** “Exactly-once is an end-to-end business property, not a broker checkbox. I get one logical charge through stable operation and event IDs, atomic state-plus-outbox commits, manifest-based ledger publication, and continuous conservation checks.”

---

# Reliability, consistency, and operational behavior

## Regional failure

DNS or anycast routes callers to another allowed region. A hard quota cannot simply recreate the failed region's unspent lease because the old region may still be alive but isolated. The replacement region receives only unallocated reserve or newly issued capacity after fencing/reconciliation.

This may temporarily reduce availability for a nearly exhausted tenant. That is the deliberate CP choice for a hard contractual limit.

## Availability-zone failure

Counter shards replicate across three zones and acknowledge after quorum. A follower loss does not stop the shard. A leader loss triggers election; requests retry with the same operation ID.

## Broker outage

Decision shards continue while their durable outbox has capacity. Monitor outbox disk and age. If the buffer approaches a safety limit:

- reject new soft-accounting-only ingestion first;
- preserve finalize capacity;
- for strict billing tenants, eventually reject new reservations rather than accept usage that cannot be durably exported.

## Object-storage or ledger-writer outage

The replicated log retains events. Aggregates may continue. Billing export waits. Backpressure is based on log retention headroom, not immediate object-store availability.

## Policy-control-plane outage

Regions use the last signed snapshot. Scheduled policies already present can activate locally at their effective time if trusted time bounds are healthy. New policy changes are unavailable, but existing enforcement continues.

## Disaster recovery targets

- Decision state: RPO 0 for quorum-acknowledged operations within a region; regional disaster may require conservative lease loss rather than double issue.
- Usage log: RPO near 0 with multi-zone replication; optional cross-region replication for disaster recovery.
- Ledger: RPO bounded by log retention because the ledger can be rebuilt; RTO measured in hours for backfill, while decisions continue.
- Policy: RPO 0 from transactional database backups and replicated log; cached snapshots sustain enforcement.

## Security

- mTLS or signed workload tokens; short-lived credentials;
- derive tenant and permissions from auth;
- per-metric and per-dimension authorization;
- signed policy snapshots and decision tokens;
- canonical request hashing for idempotency conflict detection;
- rate-limit abuse before expensive shard operations;
- encrypt ledger objects with key rotation;
- immutable administrator audit trail;
- prevent dimensions from carrying secrets or uncontrolled high-cardinality text.

---

# 7. Finish

## Concise final design

> “The platform separates a low-latency decision plane from an auditable accounting plane. Administrators publish immutable quota-policy versions as signed regional snapshots. An authenticated gateway derives tenant identity, canonicalizes dimensions, and routes each operation to a replicated regional counter shard. The shard atomically checks idempotency, a token bucket, and spendable lease capacity; it stores the reservation and an outbox record before returning an allow token. Variable-cost work can extend and then finalize the same operation, releasing unused units or truthfully recording overage.
>
> “Global hard quotas use escrow-style capacity leases: a consensus allocator issues non-overlapping regional budgets, and epoch fencing prevents stale owners from spending reissued capacity. Hot tenants scale through hierarchical subleases rather than an eventually consistent shared counter. Outbox events enter a partitioned replicated log; stream processors build 30-second usage views, while a manifest-based immutable object-store ledger provides seven-year audit and deterministic billing exports. At-least-once transport becomes one logical charge through stable operation/event IDs, conditional transitions, contiguous offset manifests, and reconciliation. During partitions, regions spend only existing leases; hard quota fails closed after exhaustion, while soft quota follows policy.”

## Requirements check

| Requirement | Design coverage |
|---|---|
| Check and consume quota | Regional gateway, owner shard, token bucket, capacity lease, atomic reservation |
| Finalize actual usage | Pinned operation, extension/finalize state machine, release or overage, stable usage ID |
| Configure and inspect | Immutable policy versions, signed snapshots, aggregate query store, manifest export |
| p99 under 10 ms | No WAN hop; in-memory policy; deterministic routing; regional replicated shards |
| 20M decisions/s | Hundreds of shard groups, hot-key subleases, compact SSD-backed state |
| 99.99% availability | Multi-zone quorum, cached control plane, buffered outbox, regional isolation |
| Bounded hard quota | Non-overlapping escrow leases and fencing epochs |
| No duplicate charge | Business idempotency, atomic state/outbox, dedupe, immutable finalization |
| Dashboard within 30 s | Streaming materialized aggregates with explicit watermark |
| Billing within 15 min | Partition watermarks, immutable ledger files, complete export manifest |
| Seven-year audit | Minimal encrypted append-only object-store ledger and corrections |

## Realistic interviewer follow-up questions with strong sample answers

### 1. Why not use Redis `INCR`?

**Strong answer:** “A single regional Redis counter can be a fine baseline for a rate limit, but it does not solve global partitions, durable idempotency, reservation/finalization, or seven-year billing evidence. A Redis primary per key also caps hot-key throughput. I might use an in-memory engine internally, but the correctness comes from replicated state transitions, spendable leases, and the ledger—not the brand of cache.”

### 2. Can the design guarantee zero global overshoot?

**Strong answer:** “For acknowledged reservations, yes up to the explicit contract: the allocator never issues more than the allowance plus any configured emergency budget, and regional/subshard spending is limited to those leases. Actual usage can exceed a reservation because work is not always perfectly predictable. We record that real overage, stop or throttle subsequent admissions, and expose it separately. Claiming that physical work can never exceed an estimate would be dishonest.”

### 3. What if a region dies with 30% of a customer's monthly quota?

**Strong answer:** “That capacity is conservatively stranded until the old owner is fenced and its committed consumption is reconciled. We keep an unallocated reserve and use smaller leases for high-risk tenants to reduce the blast radius. Immediately reissuing all 30% would risk double spend if the region were only partitioned.”

### 4. How do you choose lease size?

**Strong answer:** “It is a tradeoff among allocator QPS, outage autonomy, and stranded or at-risk capacity. I would target a few seconds of predicted burn for hot keys, cap absolute units per lease, refill below a threshold, and keep reserve capacity. The control loop adapts to burn rate but never violates the maximum issued sum.”

### 5. Does a token bucket need a background refill job?

**Strong answer:** “No. Store token balance and last-refill monotonic timestamp. On each serialized operation, compute `min(burst, old_tokens + elapsed * rate)`, then spend. Lazy refill avoids millions of timers. The clock source must be server-controlled and bounded.”

### 6. How do you support a quota shared by 10,000 projects?

**Strong answer:** “The parent allowance delegates subleases to project or hash shards. Each child decision checks its child budget and a colocated parent sublease. The sum of parent subleases is bounded. This removes a parent hot leader while preserving a hard upper bound, at the cost of possible temporary imbalance.”

### 7. What happens if reserve succeeds but the client never receives the response?

**Strong answer:** “The client retries with the same operation ID. The shard finds the committed operation and returns the stored decision. It does not reserve again. If the client disappears permanently, the TTL transition expires and releases the reservation.”

### 8. Can you retry finalization with a different actual amount?

**Strong answer:** “Not under the same finalized operation. The first committed finalization is authoritative; an identical retry returns it, while a conflicting retry gets 409 and an audit signal. A legitimate correction becomes a separate adjustment event with authorization and reason.”

### 9. Why keep both counter state and a ledger?

**Strong answer:** “They optimize different jobs. The counter needs tiny, mutable, serialized state for a 10 ms decision. The ledger needs immutable, cheap, replayable history for audit and billing. Making either one serve both workloads would damage latency, cost, or correctness.”

### 10. What if dashboard usage disagrees with billing?

**Strong answer:** “The ledger/export is authoritative. The dashboard is a materialized view with an `as_of` watermark. Reconciliation replays the affected offset range, repairs the materialized view idempotently, and alerts on drift. We do not change immutable ledger history to match a cache.”

### 11. How would you add prepaid credits with dollar pricing?

**Strong answer:** “I would not multiply prices in the quota hot path unless the unit contract demands it. A rating service can translate immutable usage into micro-currency using a versioned price plan. If prepaid money must gate admission, the wallet becomes a separate strongly consistent ledger that allocates spendable monetary reservations—conceptually another escrow resource—with explicit currency and rounding rules.”

### 12. How does deletion work with seven-year retention?

**Strong answer:** “First minimize the ledger: no prompts or arbitrary payloads, only required identifiers and quantities. Legal retention may override ordinary deletion. Where deletion is permitted, tokenize tenant identity with erasable key mapping or use crypto-shredding for tenant-scoped encryption keys, while preserving non-identifying financial evidence according to policy.”

### 13. Would you use active-active writes?

**Strong answer:** “The service is active in every region, but one operation is owned by one regional shard and one unit of hard capacity is issued once. Active-active does not mean multi-master mutation of the same counter without coordination. Capacity partitioning is what makes regional autonomy safe.”

### 14. What do you shed first under overload?

**Strong answer:** “Analytics reads and soft asynchronous ingestion first. Preserve finalization, expiration, and outbox publication because they release capacity and protect accounting. Then reject new reservations early with clear 429 or 503 responses rather than queueing beyond their deadline.”

### 15. How would you test this system?

**Strong answer:** “Model-check the lease and operation state machines; property-test conservation equations; inject duplicate, reordered, and lost messages; kill leaders after commit before response; partition allocator from regions; skew clocks; replay ledger ranges; and run load tests with one tenant dominating traffic. The key assertions are no duplicate logical charge, no overlapping issued capacity, no missing committed offset in an export, and bounded decision latency for unaffected tenants.”

## Common pitfalls

1. **Using an eventually consistent global counter for a hard quota.** It detects overspend after the fact but does not bound it.
2. **Putting a WAN database call in every decision.** This misses the latency and partition requirements.
3. **Treating a dashboard cache as billing truth.** Materialized views are rebuildable; the immutable ledger is authoritative.
4. **Trusting `tenant_id` from the request body.** Derive identity from authentication.
5. **Calling a message broker “exactly once” and stopping the discussion.** Client retries, state/event dual writes, object-store publication, and exports still need idempotency.
6. **Charging estimates as final usage.** Use reservation, extension, finalization, and explicit overage.
7. **Reissuing a timed-out lease without fencing.** A paused or partitioned old owner may still spend it.
8. **Hashing only by tenant.** One large tenant becomes a hot shard.
9. **Allowing arbitrary dimensions.** Unbounded cardinality becomes a memory and denial-of-service problem.
10. **Scanning all reservations for expiry.** Use a timing wheel or expiration buckets.
11. **Dropping real usage because it exceeded reservation.** Record reality, flag overage, and change future admission.
12. **Publishing incomplete billing exports.** Prove all partition watermarks are covered before marking complete.
13. **Starving finalization during overload.** This traps reserved capacity and makes the incident worse.
14. **Mutating old billing rows.** Use compensating adjustment events and versioned exports.
15. **Doing scale math without a decision.** Tie estimates to shard count, state tiering, log partitioning, or lease size.

## A compact 45-minute delivery plan

| Time | What to cover live |
|---|---|
| 0–5 min | Clarify units, variable usage, scale, hard/soft behavior; state three functional and five non-functional requirements |
| 5–7 min | Name policy, quota key, lease, operation, event, aggregate, export |
| 7–12 min | Reserve/finalize/config/read APIs; emphasize auth-derived identity and idempotency |
| 12–25 min | One-region flow: policy snapshot, owner shard, reservation, finalization, outbox, log, aggregate, ledger |
| 25–35 min | Global hard quota via escrow leases and fencing |
| 35–42 min | Hot-key subleases plus idempotency/ledger reliability |
| 42–45 min | Failure behavior, requirement check, final summary |

The educational walkthrough is longer because it explains the reasoning, alternatives, failure modes, and operational details that you would compress or select from during the actual interview.

## Public guidance referenced

- [Hello Interview — System Design Delivery Framework](https://www.hellointerview.com/learn/system-design/in-a-hurry/delivery)
- [Hello Interview — System Design Requirements Gathering](https://www.hellointerview.com/blog/system-design-requirements)
- [Hello Interview — API Design](https://www.hellointerview.com/learn/system-design/core-concepts/api-design)
- [Hello Interview — System Design in a Hurry](https://www.hellointerview.com/learn/system-design/in-a-hurry/introduction)

