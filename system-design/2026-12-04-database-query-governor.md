# Design a Multi-Tenant Database Query Governor

**Difficulty:** Senior  
**Primary themes:** admission control, fair queues, database workload management, caching, feedback control, leases, reliability, and consistency

> **Interview time versus this walkthrough:** In a 45-minute interview, spend about 5 minutes on requirements, 2 minutes on entities, 5 minutes on interfaces, 10–15 minutes building the basic design, and 10–15 minutes on the deepest tradeoffs. This study version is intentionally more detailed. You would summarize many paragraphs aloud and let the interviewer choose where to probe.

This walkthrough follows the public [Hello Interview delivery framework](https://www.hellointerview.com/learn/system-design/in-a-hurry/delivery): establish requirements, name core entities, define the interface, build a complete design one operation at a time, and then harden the most important bottlenecks. Hello Interview's public guidance recommends a linear roadmap to avoid scope creep and explicitly suggests using non-functional requirements to drive deep dives. The prompt, dialogue, numbers, algorithms, and architecture below are original. Its [API guidance](https://www.hellointerview.com/learn/system-design/core-concepts/api-design) also recommends a reasonable interface rather than spending the interview perfecting every endpoint, and its [data-modeling guidance](https://www.hellointerview.com/learn/system-design/core-concepts/data-modeling) suggests naming core entities first and adding only design-relevant fields when the component that needs them appears.

---

## Interviewer prompt

> Design a query-governance service for a multi-tenant analytics platform. Customers submit SQL queries against managed database clusters. Interactive queries should start quickly, while batch reports can wait. One noisy tenant or one expensive query must not exhaust database CPU, memory, I/O, or connection capacity. Customers need query status, cancellation, priorities, and predictable quotas. The system should remain safe during retries, worker crashes, regional failures, and stale resource measurements.

Assume the underlying databases can execute SQL, report query progress, and cancel a query by an authenticated execution handle. We are designing the control plane that decides **whether, when, and where** a query may run—not the SQL optimizer or storage engine.

## Targeted clarifying questions and assumed interviewer answers

**Candidate:** “Are queries read-only, or must we govern writes and transactions too?”  
**Interviewer:** “Focus on read-only analytical queries. A query may create an ephemeral result set, but arbitrary OLTP writes and multi-statement transactions are out of scope.”

**Candidate:** “What user experiences matter?”  
**Interviewer:** “Users submit an interactive or batch query, poll or stream status, cancel it, and retrieve results. Administrators define tenant quotas and resource pools.”

**Candidate:** “Do we need to parse and estimate SQL?”  
**Interviewer:** “Yes. Use the database’s `EXPLAIN` capability plus historical statistics. Estimates will be imperfect, so the runtime must correct mistakes.”

**Candidate:** “What scale should I design for?”  
**Interviewer:** “Ten thousand tenants, 200 managed database clusters, 40,000 query submissions per second at peak, and up to 120,000 concurrently executing queries globally. A large tenant may burst to 5,000 submissions per second.”

**Candidate:** “What latency and availability targets apply?”  
**Interviewer:** “The submit API should respond in under 200 ms at p99 after durable acceptance. For an interactive query that fits its quota and has available capacity, p95 queueing delay should be under 2 seconds. The control plane should be 99.99% available. Never allow admission bugs to overload a database cluster.”

**Candidate:** “What does fairness mean?”  
**Interviewer:** “Tenants receive configured shares within a resource pool. Unused capacity may be borrowed, but a borrower must yield future admissions when the owner becomes active. Interactive traffic may receive a latency preference, but batch traffic must not starve.”

**Candidate:** “Do we promise exactly-once query execution?”  
**Interviewer:** “No. We need at-most-one active execution per logical attempt. A query whose outcome becomes ambiguous may be retried only when the operation is safe and the old execution is fenced or confirmed dead. Result publication must be idempotent.”

**Candidate:** “How fresh must quota and cancellation changes be?”  
**Interviewer:** “New submissions should observe policy changes within 5 seconds. Emergency tenant suspension and cancellation should take effect within 2 seconds for connected workers. During uncertainty, prefer protecting the database over admitting more work.”

**Candidate:** “Are cross-region failover and data residency in scope?”  
**Interviewer:** “Yes. Tenant metadata and results remain in an allowed region. A regional control-plane failure should recover in another allowed region. It is acceptable to pause new admissions briefly while fencing the failed scheduler.”

**Candidate:** “What may I treat as existing?”  
**Interviewer:** “Authentication, the database engines, object storage, and a durable message log exist. Design how your service uses them.”

### Scope statement to say aloud

> “I’ll design the path from authenticated query submission through estimation, fair admission, leased execution, cancellation, and result publication. The key invariant is that every executing query consumes an explicit, fenced capacity grant. I’ll exclude SQL optimization, OLTP transaction scheduling, and database storage internals.”

---

# 1. Requirements (~5 minutes)

## 1.1 Core functional requirements

Prioritize three functional requirements. Everything else either supports them or belongs in a deep dive.

### FR1 — Submit and classify a query

An authenticated client submits SQL, the target database, an idempotency key, and a service class such as `INTERACTIVE` or `BATCH`. The system validates authorization, records the query durably, estimates its resource demand, and returns a stable query ID and initial state.

### FR2 — Admit and execute fairly without overloading a cluster

The governor queues the query, applies tenant quotas and pool capacity, selects an eligible database cluster, issues a fenced execution lease, and dispatches the query. It monitors actual consumption and may throttle, cancel, or reclassify a query that exceeds its grant.

### FR3 — Observe and control the lifecycle

Clients can read or stream state, request cancellation, and retrieve a successfully published result. Administrators can change tenant policy and suspend a tenant. Retries and duplicate commands must not create multiple active executions.

## 1.2 Secondary functions

- Query history and audit logs
- Administrative capacity dashboards
- Per-tenant usage accounting
- Dead-letter and manual investigation workflows
- Result retention and deletion
- Query explainability: why a query is queued, rejected, throttled, or cancelled

These are important, but do not let them replace the main execution path in the first 20 minutes.

## 1.3 Non-functional requirements

| Requirement | Target | Design consequence |
|---|---:|---|
| Submission scale | 40,000 queries/s peak; 10× short tenant burst | Partition durable intake and isolate tenant hot keys |
| Concurrent execution | 120,000 global; 200 clusters | Scheduling state must be sharded, not protected by one global lock |
| Submit latency | p99 < 200 ms after durable acceptance | Do minimal synchronous work; estimation and admission can be asynchronous |
| Interactive queue latency | p95 < 2 s when quota and capacity exist | Separate latency-sensitive queues and push scheduling decisions |
| Availability | 99.99% control-plane API | Multi-AZ services and durable state; safe degraded admission during telemetry loss |
| Safety | No admissions above hard cluster limits; at most one active execution per attempt | Capacity tokens, leases, epochs, and conditional state transitions |
| Policy freshness | ordinary changes < 5 s; emergency suspension/cancel < 2 s | Versioned policy distribution and an urgent control channel |
| Fairness | configured tenant shares; batch starvation bounded to 5 min | Weighted fair scheduling plus aging/reservations |

## 1.4 Scale estimates that change the design

### Intake throughput

Assume average submissions are 40,000/s at peak and each durable command envelope is 2 KiB after keeping SQL in encrypted blob storage or a compressed payload store:

\[
40{,}000 \times 2\text{ KiB} \approx 80\text{ MiB/s}
\]

With replication factor 3, the durable log writes roughly 240 MiB/s before protocol overhead. That is too much for a single relational primary but routine for a partitioned log. Therefore, the API stores compact metadata in a sharded database and appends admission work to a partitioned durable log.

### Scheduler partitioning

With 120,000 active queries across 200 clusters, the average is 600 per cluster, but hot clusters may have 5,000. Scheduling decisions are local to a **resource pool**—a group of interchangeable execution capacity—not global. Partitioning by `pool_id` keeps the constraints for a decision together and avoids a global scheduler bottleneck.

### Heartbeat load

If every active query reports once per second, that is 120,000 heartbeats/s. Persisting every heartbeat transactionally would create needless write amplification. Workers instead aggregate per-query deltas into 5-second batches, while a lightweight lease renewal path updates only deadline and observed epoch. Detailed telemetry goes to a time-series stream; durable lifecycle state records only meaningful transitions and coarse checkpoints.

### Result storage

If 2 million successful queries per day retain an average 20 MiB result for 7 days:

\[
2{,}000{,}000 \times 20\text{ MiB} \times 7 \approx 267\text{ TiB}
\]

Results belong in object storage, not the metadata database. The metadata store keeps a manifest, checksum, row count, expiry, and authorization information.

## 1.5 Consistency and availability contract

Use different contracts for different data instead of saying “the system is eventually consistent.”

### Strongly consistent within a scheduling shard

- One state-machine transition wins for a query version.
- A logical attempt has at most one valid active execution lease.
- Capacity debits never exceed the shard’s hard token budget.
- Cancellation and terminal result publication use compare-and-set transitions.
- A policy update has a monotonic version; an older version cannot overwrite it.

### Eventually consistent where safe

- Usage dashboards and cost reports may lag by a few minutes.
- Queue-position estimates are advisory.
- Search over query history may lag.
- Fine-grained progress and resource charts may lag several seconds.

### Availability choice

During a partition, existing database executions may continue within already issued leases, subject to a bounded renewal policy. A scheduler that cannot prove it owns the current pool epoch must stop issuing grants. This sacrifices new-admission availability to prevent split-brain overcommitment. Status reads may remain available from replicas with an explicit `observed_at` and state version.

### What to say aloud

> “I’m choosing CP behavior for admission authority: if two schedulers might both believe they own the same capacity, I would rather pause new queries than overload the database. Status and analytics can be more available and slightly stale. Already-running work uses bounded leases so a brief control-plane outage does not kill every query.”

---

# 2. Core entities (~2 minutes)

Name entities before expanding schema details.

| Entity | Purpose |
|---|---|
| `Query` | The customer’s logical request and lifecycle |
| `QueryAttempt` | One execution attempt with a unique fence token |
| `TenantPolicy` | Quotas, weights, allowed pools, limits, and policy version |
| `ResourcePool` | Schedulable capacity and hard safety limits for one or more clusters |
| `CapacityGrant` | A leased reservation of CPU, memory, I/O, slots, and connections |
| `ResultManifest` | Immutable pointer and metadata for published results |
| `UsageSample` | Actual resource consumption used for accounting and estimator learning |

Do not start with every column. The important relationships are:

- one `Query` can have several sequential `QueryAttempt`s;
- one active attempt owns one `CapacityGrant`;
- every grant belongs to a pool epoch and expires unless renewed;
- a query is evaluated against one versioned `TenantPolicy`;
- a terminal successful query references one immutable `ResultManifest`.

### What to say aloud

> “The distinction between a logical query, an attempt, and a capacity grant matters. It lets the client keep one stable query ID while the system safely retries with a new fenced attempt and a new lease.”

---

# 3. API and system interface (~5 minutes)

External clients use REST for control operations and server-sent events for optional status streaming. Internal scheduler/worker traffic uses gRPC because it is high-volume and benefits from typed streaming. Identity comes from the authenticated principal; clients never choose a trusted `tenant_id`, role, or policy version.

## 3.1 Submit a query — FR1

```http
POST /v1/queries
Authorization: Bearer <service-token>
Idempotency-Key: 01JDXQ...
Content-Type: application/json

{
  "database_id": "db_sales_eu",
  "sql": "SELECT region, SUM(amount) FROM orders WHERE day >= ? GROUP BY region",
  "parameters": ["2026-12-01"],
  "service_class": "INTERACTIVE",
  "max_runtime_seconds": 60,
  "result": {"format": "ARROW", "retention_hours": 24}
}
```

The gateway derives:

```text
tenant_id = token.claims.tenant_id
principal_id = token.subject
roles = token.claims.roles
residency_region = tenant policy
```

It does **not** accept those authority-bearing fields in the JSON body.

```http
HTTP/1.1 202 Accepted

{
  "query_id": "qry_7Q2F",
  "state": "ACCEPTED",
  "state_version": 1,
  "submitted_at": "2026-12-04T07:05:11Z",
  "status_url": "/v1/queries/qry_7Q2F"
}
```

Idempotency is scoped to `(tenant_id, idempotency_key)`. Reusing the key with the same canonical request returns the original query. Reusing it with different SQL returns `409 Conflict`.

## 3.2 Read status — FR3

```http
GET /v1/queries/qry_7Q2F
Authorization: Bearer <service-token>
```

```json
{
  "query_id": "qry_7Q2F",
  "state": "QUEUED",
  "state_version": 4,
  "reason": "TENANT_CPU_SHARE",
  "queue": {
    "service_class": "INTERACTIVE",
    "estimated_start_seconds": 1.4
  },
  "estimate": {
    "cpu_seconds": 3.2,
    "peak_memory_bytes": 268435456,
    "scan_bytes": 104857600
  },
  "policy_version": 83,
  "observed_at": "2026-12-04T07:05:12.911Z"
}
```

The reason code is operationally important. “Queued” without an explanation makes the system impossible to debug.

## 3.3 Stream transitions — FR3

```http
GET /v1/queries/qry_7Q2F/events?after_version=4
Accept: text/event-stream
```

Events contain the query ID, new state, state version, timestamp, and safe metadata. The stream is resumable by version; it is a convenience over durable state, not the source of truth.

## 3.4 Cancel — FR3

```http
POST /v1/queries/qry_7Q2F:cancel
Authorization: Bearer <service-token>
Idempotency-Key: 01JDY1...

{"reason": "USER_REQUEST"}
```

```json
{
  "query_id": "qry_7Q2F",
  "state": "CANCEL_REQUESTED",
  "state_version": 8
}
```

Cancellation is a request, not an immediate lie. The query reaches `CANCELLED` only after the governor proves that no valid execution remains or the database confirms cancellation. If it finishes first, `SUCCEEDED` may legitimately win.

## 3.5 Retrieve results — FR3

```http
GET /v1/queries/qry_7Q2F/result
```

```json
{
  "manifest_id": "res_P91A",
  "format": "ARROW",
  "row_count": 24,
  "sha256": "8ab1...",
  "expires_at": "2026-12-05T07:05:14Z",
  "download_url": "https://objects.example/signed/..."
}
```

The URL is short-lived and authorization is checked before minting it.

## 3.6 Administrative policy update

```http
PUT /v1/tenants/{tenant}/query-policy
If-Match: "policy-82"

{
  "weight": 20,
  "max_concurrent": 300,
  "max_memory_bytes": 1099511627776,
  "daily_scan_bytes": 109951162777600,
  "interactive_reserved_share": 0.25,
  "allowed_pools": ["eu-general", "eu-sensitive"]
}
```

Only an authorized administrator may use this route. `If-Match` prevents lost policy updates. The response returns monotonic `policy_version = 83`.

## 3.7 Internal worker lease protocol

```protobuf
message StartQuery {
  string query_id = 1;
  string attempt_id = 2;
  uint64 attempt_fence = 3;
  string pool_id = 4;
  uint64 pool_epoch = 5;
  string grant_id = 6;
  int64 lease_deadline_ms = 7;
  ResourceVector limit = 8;
  string encrypted_sql_ref = 9;
}
```

Worker responses always echo `attempt_fence`, `pool_epoch`, and `grant_id`. A delayed message from an old attempt cannot publish a result for a newer attempt.

### What to say aloud

> “I’ll keep the public API resource-oriented and spend most of the design on scheduling. Two interface choices carry correctness: client retries use an idempotency key, and internal execution commands carry both a pool epoch and an attempt fence.”

---

# 4. Data flow

This problem has a multi-stage processing pipeline, so an explicit flow is useful.

```mermaid
flowchart TD
    A["Authenticated submit"] --> B["Durable query record + outbox"]
    B --> C["Parse and estimate"]
    C --> D["Pool-sharded fair queue"]
    D --> E["Capacity grant + execution lease"]
    E --> F["Database worker"]
    F --> G["Result staging"]
    G --> H["Atomic result publication"]
    F --> I["Usage and progress stream"]
    I --> D
```

The feedback edge from usage to the scheduler is the essence of the design: estimates guide initial admission, while actual consumption keeps the system safe.

---

# 5. High-level design (~10–15 minutes)

Build the simplest complete design one operation at a time. Resist the urge to start with every failure mode.

## 5.1 Compact baseline architecture

```mermaid
flowchart TD
    C["Clients / admins"] --> G["API gateway"]
    G --> Q["Query service"]
    Q --> M[("Sharded metadata DB")]
    Q --> L[("Durable command log")]
    L --> E["Estimator workers"]
    E --> S["Pool schedulers"]
    S --> W["Execution workers"]
    W --> D[("Database clusters")]
    W --> O[("Object result store")]
    W --> T["Telemetry stream"]
    T --> S
```

The metadata database is sharded by tenant for API ownership and history. Scheduler ownership is sharded by resource pool because capacity decisions need pool-local serialization. A small routing catalog maps queries to their pool shard.

## 5.2 Operation 1: accept a query

### Components

- API gateway: authentication, rate limits, request size
- Query service: authorization, canonicalization, idempotency
- Metadata DB: durable query state and outbox
- Payload store: encrypted SQL and large parameters when needed

### Relevant fields introduced here

```text
Query(
  query_id, tenant_id, principal_id, database_id,
  service_class, sql_digest, encrypted_sql_ref,
  idempotency_key, request_hash,
  state, state_version, policy_version,
  max_runtime_ms, submitted_at
)

UNIQUE(tenant_id, idempotency_key)
INDEX(tenant_id, submitted_at DESC)
```

### Request trace

1. Gateway validates the token and derives tenant identity.
2. Query service authorizes access to `database_id` and validates limits.
3. It canonicalizes the request and computes `request_hash` and `sql_digest`. Parameters remain encrypted and are never put in logs.
4. In one database transaction, it inserts the `Query` in `ACCEPTED` and an outbox event `QueryAccepted(query_id, state_version=1)`.
5. It returns `202` only after the transaction commits.
6. An outbox relay publishes to the durable command log. Duplicate publication is allowed; consumers deduplicate by `(query_id, state_version)`.

Why not synchronously run `EXPLAIN` before responding? A slow or unavailable database would violate the submit SLO and couple intake availability to execution. Durable acceptance is the API boundary.

## 5.3 Operation 2: estimate and enqueue

### Estimator

The estimator reads the SQL, validates read-only semantics, resolves referenced objects, and calls a bounded `EXPLAIN` endpoint on an appropriate database replica. It combines:

- optimizer estimates;
- table and index statistics;
- historical observations keyed by a privacy-safe query fingerprint;
- tenant-specific correction factors;
- conservative defaults for unseen queries.

### Relevant fields

```text
QueryEstimate(
  query_id, estimate_version, model_version,
  cpu_ms, peak_memory_bytes, scan_bytes, io_ops,
  connection_slots, confidence, estimated_at
)

QueueEntry(
  pool_id, tenant_id, service_class,
  virtual_finish_time, enqueued_at,
  query_id, query_state_version, estimate_version
)
```

### State trace

```mermaid
stateDiagram-v2
    [*] --> ACCEPTED
    ACCEPTED --> ESTIMATING
    ESTIMATING --> QUEUED
    ESTIMATING --> REJECTED
    QUEUED --> ADMITTED
    ADMITTED --> RUNNING
    RUNNING --> SUCCEEDED
    RUNNING --> FAILED
    RUNNING --> CANCEL_REQUESTED
    CANCEL_REQUESTED --> CANCELLED
```

Each transition is a conditional update such as:

```sql
UPDATE query
SET state = 'QUEUED', state_version = state_version + 1
WHERE query_id = ? AND state = 'ESTIMATING' AND state_version = ?;
```

If zero rows change, another transition won; the worker reloads state rather than forcing its stale result.

### Simple rejection rules

- unauthorized or non-read-only SQL;
- requested runtime above policy;
- estimate exceeds a per-query hard maximum;
- no residency-compatible pool;
- tenant suspended.

Estimates with low confidence are not always rejected. They enter a conservative class with a smaller initial grant and stricter runtime monitoring.

## 5.4 Operation 3: fair admission and dispatch

The baseline scheduler has one active leader per `pool_id`. It reads queue entries and a compact capacity snapshot.

### Resource vector

Capacity is not one scalar. A grant reserves:

```text
ResourceVector = {
  execution_slots,
  connections,
  cpu_millis,
  memory_bytes,
  scan_bytes_per_second,
  io_ops_per_second
}
```

The scheduler checks both:

1. **hard pool headroom** so the database remains safe; and
2. **tenant share/quota** so one tenant cannot dominate.

### Baseline scheduling policy

- Maintain separate interactive and batch queues per tenant.
- Use weighted fair queueing across active tenants.
- Reserve 25% of configured capacity for interactive work but allow batch borrowing when interactive queues are empty.
- Age batch entries; after 5 minutes, give them an increasing priority boost.
- Use first-fit-decreasing within a small candidate window to reduce capacity fragmentation, without scanning the entire queue.

### Grant fields

```text
CapacityGrant(
  grant_id, pool_id, pool_epoch,
  tenant_id, query_id, attempt_id, attempt_fence,
  resource_vector, issued_at, lease_deadline,
  state, version
)

UNIQUE(query_id, attempt_id)
INDEX(pool_id, lease_deadline)
```

### Admission transaction

Within the pool shard, the scheduler atomically:

1. verifies it owns `pool_epoch`;
2. verifies query is still `QUEUED` and policy version is acceptable;
3. debits pool and tenant counters;
4. creates an `ACTIVE` grant with a deadline;
5. creates a new `QueryAttempt` with a monotonically increasing fence;
6. changes query to `ADMITTED`;
7. writes a dispatch outbox event.

The worker receives dispatch after commit. If publishing is duplicated, it recognizes the same `grant_id`. If dispatch is lost, the outbox relay retries.

## 5.5 Operation 4: start and monitor execution

The execution worker is colocated near the target database and owns credentials scoped to the target and tenant.

### Start trace

1. Worker validates the scheduler’s signed command, current pool epoch, attempt fence, and lease deadline.
2. It opens an execution session and tags the database query with `query_id`, `attempt_id`, and `grant_id`.
3. It reports `Started(database_execution_handle)` through a conditional transition.
4. It renews the grant lease and sends aggregated actual usage.
5. It stages result chunks under an attempt-specific object prefix.

### Why tag the database query?

If a worker crashes after start, a replacement or reconciler can find the actual database execution. Without a stable tag, the governor may leak a query or start a duplicate because it cannot distinguish “dispatch lost” from “running but unobserved.”

### Runtime enforcement

The worker and database resource group enforce defense in depth:

- query timeout;
- memory cap or spill policy;
- scan/I/O rate;
- maximum result bytes;
- connection and slot limits;
- cancellation token.

The central scheduler should not be the only protection. Network delay makes an exclusively remote control loop too slow.

## 5.6 Operation 5: publish results exactly once at the logical level

Workers upload chunks to:

```text
staging/{tenant}/{query_id}/{attempt_fence}/{chunk_no}
```

They then construct a manifest containing ordered chunk digests, total bytes, row count, schema, and expiry.

Publication is a conditional transaction:

1. verify query is `RUNNING` for the same `attempt_fence`;
2. insert immutable `ResultManifest`;
3. move query to `SUCCEEDED` and attach `manifest_id`;
4. mark grant `RELEASED` and credit capacity;
5. emit `QuerySucceeded` in the outbox.

A late old worker cannot publish because its fence no longer matches. Orphaned staging objects are removed asynchronously after a grace period.

## 5.7 Operation 6: cancellation

Cancellation races with success, so define the contract explicitly.

1. API conditionally changes nonterminal query to `CANCEL_REQUESTED` and emits an urgent command.
2. Scheduler stops considering the query if it is still queued.
3. If running, worker calls the database cancel API using the stored execution handle.
4. Only database confirmation, observed disappearance after fencing, or lease expiry plus reconciliation permits `CANCELLED`.
5. If the result publication transaction committed first, the cancel call returns the terminal `SUCCEEDED` state.

This is linearizable at the query state machine, not necessarily instantaneous at the physical database.

## 5.8 Baseline limitations to surface proactively

The design now works end to end, but three areas deserve deeper treatment:

1. resource estimates are wrong and multi-dimensional fairness is hard;
2. leases and failover can either duplicate work or strand capacity;
3. overload feedback can oscillate, while stale telemetry can make a safe-looking schedule dangerous.

Those become the deep dives.

---

# 6. Deep dives (~10–15 minutes)

## Deep dive 1: fair, multi-resource admission under bad estimates

### Where the baseline breaks

Weighted fair queueing works naturally when every job has a single known “size.” Queries use several bottleneck resources and estimates may be off by 100×:

- a hash join may consume unexpected memory;
- a selective predicate may scan far less than estimated;
- skew can make one stage dominate CPU;
- two “small” queries may saturate the same storage partition;
- a flood of tiny interactive queries may starve long batch jobs.

A single `max_concurrent` counter treats a 50 ms lookup and a 30-minute scan as equal. CPU-only accounting permits memory overload. Strict reservations waste capacity.

### Plausible approaches

| Approach | Strength | Weakness |
|---|---|---|
| Fixed concurrency per tenant | Simple and predictable | Ignores query size and resource type |
| Token bucket per resource | Enforces several budgets | Hard to compare tenants and schedule mixed vectors |
| Weighted fair queue by estimated cost | Good long-term proportionality | One scalar can hide the actual bottleneck; estimates drift |
| Dominant Resource Fairness (DRF) | Fair across CPU, memory, I/O shares | More state and less intuitive queue ordering |
| Database-only resource groups | Strong local enforcement | No global tenant fairness or cross-cluster routing |

### Selected design

Use a layered policy:

1. **Hard safety envelope:** database-side resource groups and pool token ceilings cannot be exceeded.
2. **Tenant fairness:** approximate Dominant Resource Fairness across active tenants.
3. **Within-tenant order:** interactive weighted fair queue plus batch aging.
4. **Runtime correction:** charge actual usage and adjust future estimates.

DRF compares each tenant by its **dominant share**—the largest fraction of any constrained resource that tenant currently holds. For tenant `t`:

\[
dominantShare(t) = \max_r \frac{allocated(t,r)}{weight(t) \times capacity(r)}
\]

Prefer the eligible tenant with the smallest dominant share, subject to a query fitting current hard headroom.

### Concrete example

Pool capacity is 100 CPU units and 1,000 GiB memory.

- Tenant A holds 20 CPU and 100 GiB: shares are 20% CPU and 10% memory; dominant share = 20%.
- Tenant B holds 10 CPU and 300 GiB: shares are 10% CPU and 30% memory; dominant share = 30%.

With equal weights, A should get the next fitting grant even though A has more CPU, because B dominates memory.

### Borrowing without theft

Unused shares should not sit idle. A tenant may borrow spare capacity, but borrowed capacity is not an irrevocable reservation. When another tenant becomes active:

- stop giving new grants to the borrower;
- let short queries drain;
- optionally throttle scan/CPU rates;
- preempt only explicitly preemptible batch work after a grace period;
- never kill interactive queries merely to make a fairness graph perfect.

This yields **work-conserving fairness**: capacity stays busy, but long-term allocation converges toward configured weights.

### Preventing batch starvation

Strict interactive priority fails during a permanent interactive load. Use two mechanisms:

- reserve a small batch floor, such as 10% of pool capacity;
- increase an entry’s effective priority after its wait crosses thresholds.

For example:

```text
effective_cost = estimated_cost / (1 + min(wait_seconds / 60, 10))
```

This formula is illustrative rather than sacred. The interview point is to define a bounded wait contract and show how the scheduler enforces it.

### Correcting estimates

Maintain a query fingerprint from the normalized syntax tree, referenced object versions, and parameter-shape buckets—not raw parameter values. Track distributions of:

- actual/estimated CPU ratio;
- actual/estimated scan ratio;
- peak memory;
- elapsed time by plan signature.

Use a high percentile, not only the mean, for admission. New or low-confidence fingerprints receive conservative grants. If actual consumption crosses the grant:

1. use elastic headroom if available and charge the tenant;
2. throttle I/O or CPU;
3. spill if the engine supports it;
4. cancel at a hard safety boundary.

The governor should not instantly trust the same estimator that just underpredicted the query.

### Cache design and invalidation

Cache estimates by:

```text
(normalized_query_fingerprint,
 object_schema_versions,
 stats_generation,
 optimizer_version,
 engine_config_generation)
```

Do not key only by SQL text. A statistics refresh or schema change can make yesterday’s estimate dangerous. Use short TTLs for low-confidence entries and generation-based invalidation for known changes. Cache misses are acceptable; unsafe stale hits are not.

### Observability

- queue delay by tenant, class, pool, and reason;
- dominant-share distribution and Jain’s fairness index;
- batch starvation-age percentile;
- estimated/actual ratios by resource and confidence bucket;
- percentage of grants throttled, expanded, spilled, or killed;
- utilization lost to fragmentation.

### What to say aloud

> “I would not solve fairness with only a concurrent-query counter. I’ll put a hard resource envelope at the database, use dominant-resource fairness for tenant allocation, use latency and aging within a tenant, and continuously calibrate estimates from actual usage. The scheduler optimizes utilization, but the database-side limits remain the safety net.”

## Deep dive 2: leases, fencing, retries, and regional failover

### Where the baseline breaks

Suppose scheduler S1 grants a query and then loses connectivity. A new scheduler S2 takes over and sees no recent heartbeat. If S2 simply retries, both executions may run. If it waits forever, capacity and the query remain stuck. Wall-clock lease expiry alone is insufficient when clocks skew or a paused process resumes.

### Plausible approaches

| Approach | Benefit | Failure |
|---|---|---|
| Best-effort deduplication by query ID | Easy | Stale worker can still act after takeover |
| Lock with TTL | Releases automatically | Old holder may continue after TTL; clock and pause hazards |
| Durable execution lookup only | Finds many leaked queries | Race remains during failover |
| Epoch plus per-attempt fence plus lease | Stale authorities can be rejected | Requires every side effect to validate tokens |

### Selected design: two levels of fencing

1. **Pool epoch:** identifies the only scheduler generation allowed to issue grants for a resource pool.
2. **Attempt fence:** monotonically increases for every logical retry of one query.

On scheduler failover:

1. A consensus-backed shard coordinator grants S2 `pool_epoch = 42` only after S1’s lease is lost.
2. S2 first enters `RECOVERING`; it does not immediately spend all nominal capacity.
3. It reads active grants and asks workers/database clusters to reconcile tagged executions.
4. Workers reject commands carrying an epoch lower than 42.
5. S2 renews confirmed current grants or fences and cancels orphaned old executions.
6. Only reconciled/free capacity returns to the available pool.

### Why the database must participate

If only the worker checks fences, a partitioned worker may continue consuming the database. Prefer a database resource-group session token or query tag that a local agent can validate against the latest accepted epoch. When the database cannot natively validate, a trusted sidecar maintains the current epoch and kills sessions from fenced epochs.

### Lease semantics

- Scheduler grants last, for example, 15 seconds.
- Worker renews every 5 seconds.
- The worker may continue during a short renewal miss only until the signed deadline and a small clock-skew allowance.
- A worker that cannot validate current authority stops starting new stages and requests cancellation.
- Long queries checkpoint progress only if the database supports safe resumability; otherwise a retry starts over.

Use monotonic time for local deadline measurement and include server-issued timestamps for audit. Do not claim a globally perfect clock.

### Ambiguous outcomes

The system may know neither whether a query started nor whether cancellation succeeded. Resolution order:

1. look up tagged execution by `(query_id, attempt_fence)`;
2. inspect the durable worker acknowledgement;
3. query the database execution catalog;
4. if found, reattach or cancel according to current policy;
5. if absent and the old epoch is fenced, release the old grant;
6. create a new attempt only after the old attempt cannot still publish or consume capacity.

For a read-only query, re-execution is semantically safer than for a write, but it is not free. The design still prevents two active executions to protect capacity and billing.

### Exactly-once result illusion

Object uploads may repeat, but the logical result is published once through a conditional manifest pointer. An old attempt can upload bytes yet cannot attach its manifest. Garbage collection removes unattached prefixes later. This is a common pattern: make side effects immutable and make one small metadata commit authoritative.

### Cancellation consistency

Use a state precedence rule:

```text
SUCCEEDED or FAILED terminal commit
    beats a later CANCEL_REQUESTED

CANCEL_REQUESTED committed first
    blocks new attempts and result publication unless completion was already proven
```

In implementation, conditional transitions enforce the rule rather than relying on timestamps from different machines.

### Disaster recovery

- Pool shards synchronously replicate across three availability zones.
- An allowed secondary region receives metadata and command-log replication.
- Failover requires a new regional epoch signed by the coordinator.
- New admissions stay paused until the old region’s grant authority is fenced.
- Existing executions may finish, but result publication is accepted only through the current metadata authority and valid attempt fence.
- Recovery objectives: RPO near zero for committed query/grant state; RTO under 5 minutes for regional scheduling.

### Observability

- active grants past deadline;
- epoch changes and recovery duration;
- commands rejected due to stale epoch/fence;
- duplicate dispatches versus duplicate physical starts;
- orphaned database executions;
- ambiguous attempts by age;
- capacity stranded during failover.

### What to say aloud

> “A TTL is not enough because the old holder can keep running after it expires. I’ll combine a pool epoch, a per-query attempt fence, and a bounded lease. Failover first reconciles and fences old authority; it does not optimistically reuse all capacity. Immutable result chunks plus one conditional manifest commit give us exactly-once publication without pretending every step executes once.”

## Deep dive 3: stable overload control with stale telemetry

### Where the baseline breaks

The scheduler admits from resource estimates while the database reports delayed utilization. If it sees low CPU and opens the gate, hundreds of queries may start together. Their load becomes visible seconds later; the scheduler slams the gate shut. After they finish, it opens again. This oscillation creates latency spikes and poor utilization.

Telemetry can also be missing. Treating “no data” as zero load is catastrophically unsafe.

### Plausible approaches

| Approach | Benefit | Weakness |
|---|---|---|
| Fixed concurrency | Stable and simple | Wastes capacity; ignores query mix |
| React to instantaneous utilization | Efficient in steady state | Oscillates under delay and noise |
| PID-style controller | Can target utilization smoothly | Requires careful tuning and guardrails |
| Model-predictive admission | Uses estimates and future load | Complex and model-dependent |
| Additive-increase/multiplicative-decrease (AIMD) | Robust and understandable | Slower convergence and not resource-specific |

### Selected design

Combine reservation accounting with a conservative adaptive ceiling:

1. Grants reserve estimated resource vectors immediately, so the scheduler does not wait for utilization telemetry to reflect just-started work.
2. Database agents report actual saturation signals: CPU run queue, spill pressure, cache hit rate, I/O latency, lock waits, and connection pressure.
3. Each pool has an adaptive admission multiplier `m` between a safe minimum and 1.0.
4. When sustained overload or latency breach occurs, reduce `m` multiplicatively, for example `m = max(0.5, 0.8m)`.
5. During a stable healthy window, increase slowly, for example `m = min(1.0, m + 0.02)`.
6. Apply hysteresis and cooldown so one noisy sample does not flip state.

This is AIMD: decrease quickly when the system is unsafe, recover slowly when it appears healthy.

### Telemetry freshness contract

Every capacity snapshot includes:

```text
pool_id, pool_epoch, snapshot_seq,
observed_at_monotonic, agent_generation,
resource_usage, saturation_signals
```

Scheduling rules:

- fresh data: normal operation;
- 2–10 seconds stale: reduce adaptive ceiling and admit only small high-confidence work;
- more than 10 seconds stale: freeze new batch admissions and allow only a small reserved interactive emergency budget;
- agent generation regression or sequence gap: mark snapshot invalid and reconcile.

Never convert missing telemetry into zero usage.

### Avoiding cache stampedes and control-plane collapse

Policy and capacity metadata are cached at schedulers, but a cache outage must not send every decision to a central database.

- Version policy snapshots and push changes through a log.
- Keep last-known-good policy in memory and on local disk.
- Emergency suspension uses a separate high-priority stream and monotonic deny generation.
- Coalesce identical catalog refreshes with single-flight loading.
- Add jitter to refresh deadlines.
- Bound fail-open behavior: ordinary stale policy may serve briefly, but a tenant with uncertain emergency status cannot receive new grants.

### Backpressure chain

Backpressure must reach the producer:

1. Database signals reduce pool admission.
2. Pool queues grow.
3. Per-tenant queued-work limits reject or defer excessive submissions.
4. API returns `429` or `503` with a reason and retry guidance.
5. A tenant burst cannot consume unbounded log, metadata, or estimator capacity.

Use tenant-partitioned quotas at intake, estimation, queued cost, and execution—not only at the database.

### Failure modes and responses

| Failure | Response |
|---|---|
| Estimator unavailable | Queue briefly; use conservative cached estimate only when fingerprint generations match |
| Telemetry delayed | Derate admission; never assume idle |
| Database latency spikes | AIMD decreases ceiling; preserve small diagnostic/admin lane |
| Scheduler cache loss | Rebuild from snapshot + log; remain read-only until pool epoch and counters reconcile |
| Hot tenant floods submissions | Per-tenant intake token bucket and maximum queued estimated cost |
| One huge query blocks smaller work | Candidate-window packing plus maximum per-query resource policy |
| Tiny queries starve a large batch query | Aging and bounded reserved batch capacity |
| Worker heartbeat storm | Aggregate telemetry, jitter intervals, separate lease renewal from detailed metrics |

### SLOs and alerts

Track the system from the customer and database perspectives.

**Customer:**

- submit availability and latency;
- queue delay by service class and eligibility;
- cancellation propagation;
- terminal success/failure reason;
- result publication delay.

**Safety:**

- hard-limit violations—target zero;
- grant-accounting mismatch;
- executions without valid grants;
- stale policy admissions;
- telemetry age.

**Efficiency and fairness:**

- CPU, memory, I/O, and slot utilization;
- borrowed versus guaranteed share;
- fairness by tenant weight;
- fragmentation and stranded capacity;
- estimator error distributions.

### What to say aloud

> “Admission based only on observed CPU is delayed and oscillatory. I’ll reserve estimated capacity at grant time, use actual saturation as a feedback correction, reduce admission quickly under stress, and recover slowly with hysteresis. Missing telemetry is unknown, not zero, so the safe response is to derate or pause.”

---

# 7. Final design, requirements check, follow-ups, and pitfalls

## 7.1 Concise final design

1. The authenticated API derives tenant identity, validates access, and atomically writes a stable `Query` plus an outbox record. It returns after durable acceptance.
2. Estimator workers validate read-only SQL and combine optimizer output, statistics, historical fingerprint data, and conservative defaults.
3. Each query enters a resource-pool shard. One epoch-fenced scheduler per shard applies hard capacity limits, tenant weighted dominant-resource fairness, interactive preference, and batch aging.
4. Admission atomically debits capacity, creates a leased `CapacityGrant`, increments the attempt fence, advances query state, and emits dispatch.
5. A regional worker validates epoch/fence, starts a tagged database execution, renews its lease, enforces local limits, and streams actual usage.
6. Results are uploaded immutably and become visible through one conditional manifest-publication transaction. Stale attempts cannot publish.
7. Cancellation is a durable state transition followed by an urgent worker/database command. The final state reflects the winner of conditional success and cancellation transitions.
8. Adaptive admission uses reservations plus saturation feedback, AIMD, hysteresis, and stale-telemetry derating.
9. Multi-AZ replication, reconciliation, epochs, and bounded leases recover failures without allowing split-brain admission.

## 7.2 Final evolved architecture

```mermaid
flowchart TD
    A["Clients and admins"] --> B["Authenticated query API"]
    B --> C[("Tenant-sharded metadata + outbox")]
    C --> D[("Partitioned command log")]
    D --> E["Estimator fleet + versioned cache"]
    E --> F["Epoch-fenced pool schedulers"]
    F --> G["Leased regional workers"]
    G --> H[("Database resource groups")]
    G --> I[("Immutable result objects")]
    G --> J["Usage / saturation stream"]
    J --> F
    K["Policy control plane"] --> F
    K --> B
```

## 7.3 Requirements check

| Requirement | How the design satisfies it |
|---|---|
| Submit and classify | Durable query + outbox, asynchronous validation and estimation |
| Fair, safe execution | Multi-resource hard envelope, DRF-style tenant fairness, leases, database enforcement |
| Status, cancellation, results | Versioned state machine, resumable events, urgent cancel path, immutable result manifest |
| 40k submissions/s | Partitioned log, tenant-sharded metadata, asynchronous estimate path |
| p99 submit < 200 ms | No synchronous execution or `EXPLAIN` on intake |
| p95 eligible interactive queue < 2 s | Dedicated class, reservation, push scheduling, pool-local decisions |
| 99.99% control-plane availability | Stateless multi-AZ APIs, replicated metadata/logs, bounded existing leases |
| No overload from admission bugs | Atomic capacity grants, pool epochs, local database resource groups, conservative telemetry policy |
| Policy/cancel freshness | Versioned push distribution and high-priority control stream |
| Bounded starvation | Batch floor, aging, borrowing with future admission throttling |

## 7.4 A 60-second closing answer

> “The system separates durable query intent from execution authority. Submission is fast because it commits a query and outbox record without waiting for the database. Estimators place each request into a pool-sharded fair queue. The scheduler enforces a hard multi-resource envelope, weighted dominant-resource fairness across tenants, interactive preference, and batch aging. Every start requires an atomic capacity grant carrying a pool epoch, attempt fence, and bounded lease. Workers tag database sessions, enforce limits locally, renew leases, and publish immutable results through one conditional manifest commit. Actual usage feeds an adaptive admission controller that backs off quickly under saturation and treats stale telemetry conservatively. This meets the latency and utilization goals while making the safety contract explicit: when admission authority is uncertain, pause new work rather than risk overloading the database.”

## 7.5 Realistic interviewer follow-up questions and strong sample answers

### Follow-up 1: “Why not let the database’s workload manager handle everything?”

**Strong answer:**  
“I still use it as the final enforcement layer. The external governor adds cross-cluster routing, tenant-level policy across many databases, a durable customer lifecycle, burst isolation before work reaches the engine, and global fairness. Database resource groups are necessary for safety but do not replace product-level scheduling.”

### Follow-up 2: “How do you avoid one scheduler becoming a bottleneck?”

**Strong answer:**  
“There is no global scheduler. Capacity constraints are owned by resource-pool shards. A shard leader serializes only that pool’s grants and is replicated for failover. If one pool becomes too large, I split it into independently capacity-bounded subpools and route queries among them using coarse headroom summaries. I would avoid splitting a safety budget unless each child receives explicit non-overlapping tokens.”

### Follow-up 3: “What if a tenant submits 5,000 identical queries?”

**Strong answer:**  
“Idempotency only collapses client retries using the same key; distinct requests remain distinct. I enforce per-tenant intake rate, maximum queued count, and maximum queued estimated cost. Optionally, for declared cacheable queries I can reuse a completed result keyed by SQL fingerprint, parameters, snapshot identity, permissions, and object versions—but I would not silently coalesce requests that may observe different database snapshots.”

### Follow-up 4: “Could you cache query results?”

**Strong answer:**  
“Yes, but correctness depends on the data snapshot. The key needs tenant and authorization scope, normalized query and parameters, engine semantics, and a database snapshot or source-table generation vector. Immutable warehouse partitions make this easier. A TTL-only cache can return stale results after a write, so I would either expose bounded staleness explicitly or invalidate using change generations.”

### Follow-up 5: “How do you schedule a query whose estimate exceeds current capacity but would fit alone?”

**Strong answer:**  
“Aging eventually gives it a reservation window. The scheduler stops admitting conflicting lower-priority work and lets capacity drain until the query fits. I cap how often this happens and require the query to fit the pool’s hard per-query limit. Without a reservation window, bin packing can starve large jobs forever.”

### Follow-up 6: “What if actual memory exceeds the grant?”

**Strong answer:**  
“The database resource group enforces a hard cap. Before that point, the worker can expand the grant from unreserved headroom, spill, or throttle. The extra use is charged to the tenant and feeds the estimator. If no safe expansion or spill exists, cancel the query with a precise resource-limit reason rather than risking cluster OOM.”

### Follow-up 7: “How would you support priority changes while queued?”

**Strong answer:**  
“Write a new query state version and queue-entry generation. The scheduler ignores entries whose generation is stale, rather than trying to mutate arbitrary positions in a distributed heap. The new entry receives a virtual finish time constrained so users cannot repeatedly reset priority to jump ahead unfairly.”

### Follow-up 8: “Can an administrator instantly suspend a tenant?”

**Strong answer:**  
“Not literally instantly across a partitioned world. I provide a monotonic suspension generation over a high-priority channel, stop new grants within the 2-second target, and ask workers to cancel running work according to policy. A disconnected worker is bounded by its lease and local cached deny generation. I would communicate the propagation SLO rather than promise magic revocation.”

### Follow-up 9: “How do you test fairness?”

**Strong answer:**  
“Use deterministic scheduler simulations with mixed resource vectors, weights, bursts, and estimate errors. Assert hard capacity invariants, bounded starvation, and long-run weighted shares. Then run shadow scheduling against production traces and compare the proposed decisions without executing them. In production, monitor dominant shares and fairness indexes by active period, not across tenants that had no demand.”

### Follow-up 10: “What happens if metadata commits but dispatch never arrives?”

**Strong answer:**  
“The admission transaction writes a dispatch outbox row. The relay retries until the durable log acknowledges it. Duplicate dispatch carries the same grant ID and attempt fence, so the worker deduplicates it. A reconciler also scans old `ADMITTED` attempts without a start acknowledgement and checks the database tag before redelivery.”

### Follow-up 11: “Would Kafka be the scheduler queue?”

**Strong answer:**  
“Kafka is excellent for durable intake and event propagation, but its partition order alone does not implement weighted multi-tenant fairness, arbitrary cancellation, or choosing a job that fits a multi-resource hole. I use the log to rebuild scheduler state, while each pool scheduler maintains an indexed materialized queue and commits authoritative grants to its transactional shard.”

### Follow-up 12: “How would your design change for write queries?”

**Strong answer:**  
“The retry contract becomes much stricter. I would require database-supported idempotency or transaction identifiers, route all statements in a transaction consistently, and never retry an ambiguous write merely because a lease expired. Locks and transaction age also become schedulable resources. For this interview I kept writes out of scope so we could focus on workload governance.”

## 7.6 Common pitfalls

1. Starting with Kafka, Redis, or Kubernetes before defining the admission invariant.
2. Treating every query as one identical concurrency slot.
3. Scheduling from CPU alone while ignoring memory, I/O, connections, and scan bandwidth.
4. Claiming optimizer estimates are accurate enough to guarantee safety.
5. Using observed utilization without reserving newly admitted load.
6. Treating missing telemetry as zero usage.
7. Implementing strict interactive priority and starving batch forever.
8. Reserving capacity so rigidly that idle shares cannot be borrowed.
9. Using a TTL lock without fencing the old scheduler or worker.
10. Retrying an ambiguous attempt before finding or fencing the old database execution.
11. Letting a stale worker publish a result because it knows the query ID but not the attempt fence.
12. Saying cancellation is immediate instead of defining its race with completion.
13. Persisting every heartbeat in the main transactional database.
14. Putting large result sets in the metadata database.
15. Caching estimates by SQL text without schema, statistics, and optimizer generations.
16. Allowing one tenant’s queued backlog to consume unbounded control-plane storage.
17. Rebuilding a failed scheduler and admitting before counters and active grants reconcile.
18. Promising exactly-once physical execution instead of at-most-one valid attempt plus idempotent publication.
19. Designing only a happy path and omitting reason codes, audit, and reconciliation.
20. Spending the whole interview on fairness math before tracing one query end to end.

## 7.7 Interview pacing card

| Interview minute | What to cover |
|---:|---|
| 0–5 | Clarify read-only scope, scale, SLOs, fairness, and safety contract |
| 5–7 | Query, attempt, policy, pool, grant, result entities |
| 7–12 | Submit, status, cancel, result APIs; auth-derived tenant identity |
| 12–17 | Durable acceptance, outbox, estimation, queue placement |
| 17–25 | Fair admission, capacity grant, worker start, result publication |
| 25–32 | Multi-resource fairness and estimate correction |
| 32–38 | Leases, fencing, ambiguous outcomes, failover |
| 38–42 | Feedback control, stale telemetry, backpressure |
| 42–45 | Requirements check, tradeoffs, closing summary |

## 7.8 Final lesson

The strongest answer is not “put queries in a priority queue.” It identifies three separate forms of truth:

- **intent truth:** the durable query and its lifecycle;
- **authority truth:** the fenced grant that permits execution;
- **physical truth:** what the database is actually consuming.

The system is safe only when it continuously reconciles all three.

