# Design a Real-Time Incremental Materialized View Platform

**Difficulty:** Senior / Staff  
**Primary themes:** databases, change-data capture, streaming aggregation, queues, state stores, consistency, backfills, caching, reliability, and observability

> **Interview-time note:** The time labels describe a roughly 45-minute interview. This walkthrough is deliberately more detailed for study. In the interview, state the key decisions, trace the three core operations, and let the interviewer choose which deep dive to extend.

This original walkthrough follows the public [Hello Interview System Design Delivery Framework](https://www.hellointerview.com/learn/system-design/in-a-hurry/delivery): clarify requirements, identify core entities, define interfaces, build the simplest complete system one operation at a time, and then deepen the load-bearing decisions. It also follows their public [API-design](https://www.hellointerview.com/learn/system-design/core-concepts/api-design) and [data-modeling](https://www.hellointerview.com/learn/system-design/core-concepts/data-modeling) guidance by tying interfaces, indexes, and storage choices to concrete access patterns. The prompt, assumptions, calculations, dialogue, architecture, and tradeoffs below are original.

## Interviewer prompt

> Design a managed platform that lets customers define SQL materialized views over operational databases and keeps those views updated in near real time. Applications should query the maintained view instead of repeatedly running expensive joins and aggregations against source databases.

## Targeted clarifying questions and assumed interviewer answers

**Candidate:** Which source databases and change mechanisms should we support?

**Interviewer:** Start with PostgreSQL and MySQL. Both expose ordered change logs. Assume we can take a consistent snapshot and then consume change-data-capture events.

**Candidate:** What SQL is supported?

**Interviewer:** Support projections, filters, inner and left joins, grouped `COUNT`, `SUM`, `MIN`, and `MAX`. No arbitrary user-defined functions, recursive queries, or cross-customer joins.

**Candidate:** What are the main product operations?

**Interviewer:** Create and validate a view, build its initial state without blocking source writes, keep it updated, query it, monitor freshness, and rebuild after schema or logic changes.

**Candidate:** What scale should I target?

**Interviewer:** 20,000 tenants, 500,000 active views, 2 million source tables, 5 million change events per second globally at peak, and 20 million view reads per second. A single hot source may generate 200,000 changes per second.

**Candidate:** What freshness and latency are required?

**Interviewer:** For healthy views, 99% of source changes should be reflected within five seconds. Point and range reads should be under 50 ms at p99. View creation may take minutes or hours depending on source size.

**Candidate:** What consistency does a reader expect?

**Interviewer:** Within one view partition, updates must appear in source order and never be applied twice. Readers may request either low-latency eventual reads or a minimum source position—“show me a view at least as fresh as commit position X.” Atomic consistency across unrelated sources is not required.

**Candidate:** Can source schemas change?

**Interviewer:** Yes. Compatible additions should continue automatically. Destructive or semantic changes should pause affected views rather than silently corrupt them.

**Candidate:** Can the platform write back to sources?

**Interviewer:** No. Views are read-only derived data.

**Candidate:** What is out of scope?

**Interviewer:** General-purpose stream processing, arbitrary OLAP queries over raw history, source-database backups, cross-region multi-master source databases, billing internals, and user-supplied executable code.

### A concise opening you can say aloud

> “I’ll model this as a database product with a control plane and a streaming data plane. I’ll first make view creation, initial snapshotting, incremental maintenance, and reads work correctly for one region. Then I’ll deepen exactly-once effects, snapshot-to-stream handoff, skew and hot keys, and recovery.”

---

# 1. Requirements (~5 minutes)

## Functional requirements

Prioritize three core capabilities.

### FR1: Define, validate, and build a materialized view

A tenant submits a constrained SQL definition and source bindings. The platform:

- authenticates access to the sources;
- validates SQL, schemas, keys, and incremental-maintenance eligibility;
- captures a consistent source snapshot;
- builds the initial view without blocking ongoing source writes; and
- exposes lifecycle and progress.

### FR2: Incrementally maintain the view

The platform consumes source changes, transforms them into view deltas, updates durable view state, and publishes a freshness watermark. Duplicate delivery, worker restarts, and partition reassignment must not duplicate logical effects.

### FR3: Query view rows and freshness

Applications can:

- fetch by primary/group key;
- scan a bounded key range with cursor pagination;
- request eventual reads or a minimum source watermark; and
- inspect status, lag, errors, and the last applied source positions.

## Non-functional requirements

1. **Scale:** 500,000 active views, 5 million CDC events/second globally at peak, 20 million view reads/second, and sources up to 200,000 changes/second each.
2. **Freshness and latency:** 99% of healthy view updates visible within five seconds; point/range reads below 50 ms p99; metadata APIs below 300 ms p99.
3. **Correctness:** ordered application per source partition, no duplicated logical effects, deterministic replay, and an explicit source-position watermark for every published view partition.
4. **Availability and durability:** 99.99% query availability, 99.9% maintenance availability, and durable retention of source offsets, definitions, checkpoints, and published state sufficient to recover without source rereads when logs remain available.
5. **Isolation:** one tenant, source, join key, or rebuild must not starve unrelated views; enforce event-rate, state-size, CPU, memory, and rebuild-bandwidth quotas.

## Scope

### In scope

- PostgreSQL WAL and MySQL binlog ingestion
- Versioned constrained SQL definitions
- Consistent initial snapshot plus CDC catch-up
- Incremental joins and grouped aggregates
- Read API, indexes, freshness watermarks, and rebuilds
- Schema-evolution handling, replay, disaster recovery, and observability

### Out of scope

- Arbitrary UDFs and recursive SQL
- Full analytical query engine over source history
- Writes through the view
- Cross-tenant joins
- Global transactions across independent sources
- Source backup and restore
- Billing implementation

## Consistency and availability contract

| Area | Contract | Partition/failure behavior |
|---|---|---|
| View definition | Linearizable immutable versions | New creates/updates fail closed if metadata authority is unavailable |
| CDC ingestion | At-least-once transport with ordered offsets per source partition | Pause at gaps; never skip silently |
| View mutation | Exactly-once logical effect per `(view, partition, source event)` | Retry idempotently; do not advance watermark before state commits |
| View reads | Eventual by default; optional `min_watermark` read | Default may return stale data with watermark; bounded read waits or returns `409 NOT_CAUGHT_UP` |
| Snapshot publication | Atomic generation switch per view partition | Readers stay on old generation until new one is complete |
| Multi-source joins | Consistent cut defined by a vector of source positions | No claim of one global scalar timestamp across independent databases |

### What to say aloud

> “The service is not magically strongly consistent with every source. Its contract is explicit: each partition publishes the source offsets it includes. Default reads are highly available and may be stale; a client that requires read-your-write can pass the source commit position and either wait briefly or get a not-caught-up response.”

---

# 2. Core entities (~2 minutes)

| Entity | Purpose |
|---|---|
| `Tenant` | Ownership, quotas, isolation, encryption, and billing boundary |
| `SourceConnection` | Database endpoint, credentials reference, engine, region, and capture mode |
| `SourceTable` | Versioned schema, primary key, and CDC partition mapping |
| `View` | Stable logical resource and read endpoint |
| `ViewVersion` | Immutable SQL plan, source bindings, indexes, and compatibility contract |
| `Build` | Initial or replacement snapshot/backfill execution |
| `ChangeEvent` | Canonical ordered row mutation with source position |
| `ViewPartition` | Unit of ordering, state ownership, watermarking, and recovery |
| `Checkpoint` | Durable input offsets plus state snapshot reference |
| `ViewRow` | Materialized output row keyed for reads |

### What to say aloud

> “I separate the stable view from immutable versions and generations. That lets us build a replacement in parallel, validate it, and atomically switch readers instead of mutating production state in place.”

---

# 3. API or system interface (~5 minutes)

External control and query APIs use HTTPS. Source identity and tenant identity come from authentication; clients do not provide an authoritative `tenant_id` in the body.

## Create and build a view

```http
POST /v1/views
Authorization: Bearer <token>
Idempotency-Key: 3a94ad16-...
Content-Type: application/json

{
  "name": "daily_store_sales",
  "sources": {
    "orders": {
      "connection_id": "src_pg_17",
      "table": "commerce.orders"
    },
    "stores": {
      "connection_id": "src_pg_17",
      "table": "commerce.stores"
    }
  },
  "sql": "SELECT o.store_id, o.order_day, COUNT(*) AS orders, SUM(o.total_cents) AS revenue_cents FROM orders o JOIN stores s ON o.store_id = s.store_id WHERE o.status = 'PAID' GROUP BY o.store_id, o.order_day",
  "primary_key": ["store_id", "order_day"],
  "indexes": [["order_day", "store_id"]],
  "freshness_target_seconds": 5
}
```

```json
{
  "view_id": "vw_01K...",
  "version": 1,
  "state": "VALIDATING",
  "build_id": "bld_01K..."
}
```

The service canonicalizes and hashes the request. The same idempotency key returns the same resource; reuse with different content returns `409`.

## Inspect build and maintenance status

```http
GET /v1/views/{view_id}
Authorization: Bearer <token>
```

```json
{
  "view_id": "vw_01K...",
  "active_version": 1,
  "state": "ACTIVE",
  "freshness": {
    "lag_seconds_p99": 1.8,
    "source_watermarks": {
      "src_pg_17/shard_0": "0/6A19F2D0"
    },
    "updated_at": "2026-12-15T05:04:11Z"
  },
  "active_generation": "gen_01K..."
}
```

## Point read with an optional freshness constraint

```http
GET /v1/views/{view_id}/rows/store_42|2026-12-14?min_watermark=0%2F6A19F2D0
Authorization: Bearer <token>
```

```json
{
  "key": {"store_id": "store_42", "order_day": "2026-12-14"},
  "value": {"orders": 1842, "revenue_cents": 12849321},
  "generation": "gen_01K...",
  "watermarks": {"src_pg_17/shard_0": "0/6A19F410"}
}
```

If the local replica has not reached the requested position within a bounded wait, return:

```json
{
  "code": "NOT_CAUGHT_UP",
  "current_watermark": "0/6A19E900",
  "retry_after_ms": 250
}
```

## Range read

```http
GET /v1/views/{view_id}/rows?prefix=2026-12-14&limit=200&cursor=eyJrZXkiOi4uLn0
Authorization: Bearer <token>
```

Use an opaque keyset cursor containing view generation, index ID, last key, and signature. Offset pagination would duplicate or skip rows while updates arrive.

## Replace a definition

```http
POST /v1/views/{view_id}/versions
Authorization: Bearer <token>
Idempotency-Key: b881d70e-...

{
  "base_version": 1,
  "sql": "...new definition...",
  "primary_key": ["store_id", "order_day"],
  "indexes": [["order_day", "store_id"]]
}
```

The new version builds into a separate generation. The active version remains queryable until validation and cutover succeed.

### Interface mapping

| Functional requirement | Interfaces |
|---|---|
| Define/build | Create view, get build/view status, create replacement version |
| Maintain | Internal CDC stream, checkpoint, pause/resume/rebuild control operations |
| Query | Point read, indexed range read, watermark-constrained read |

### What to say aloud

> “The API exposes freshness as data rather than hiding it. A client that only needs low latency reads the nearest replica. A client that just committed a source transaction passes the returned source position and gets an explicit bounded-staleness outcome.”

---

# 4. Data flow

## Initial build

1. Validate SQL and compile an incremental plan.
2. Establish a consistent snapshot position on every source.
3. Start retaining CDC from those positions.
4. Scan source snapshot partitions into immutable staging files.
5. Execute the initial join/aggregation and write a new view generation.
6. Replay buffered CDC events after the snapshot positions.
7. When caught up, validate counts/checksums and atomically publish the generation.

## Incremental maintenance

1. CDC connectors read WAL/binlog records in source order.
2. Normalizers emit canonical `INSERT`, `UPDATE_BEFORE`, `UPDATE_AFTER`, and `DELETE` events.
3. A durable log partitions events by source table and stable row-key hash.
4. The dependency router sends events to affected view plans.
5. View workers read prior join/aggregate state, compute deltas, and commit output plus input offset atomically.
6. Replication publishes state to read-serving replicas and caches.
7. A watermark service exposes the minimum committed source position for each view partition.

---

# 5. High-level design (~10–15 minutes)

## Baseline architecture

```mermaid
flowchart TD
    C["Customers"] --> A["API + query gateway"]
    A --> P["View control plane"]
    P --> M[("Metadata DB")]
    S[("Source databases")] --> D["CDC connectors"]
    D --> L[("Durable change log")]
    L --> R["Dependency router"]
    R --> W["View maintenance workers"]
    W --> T[("Partitioned state store")]
    T --> Q["Read replicas + cache"]
    Q --> A
    W --> O[("Checkpoints + build storage")]
```

The control plane handles definitions, validation, builds, and lifecycle. The data plane handles high-volume ordered changes and reads. Separating them prevents a rebuild or hot source from making view metadata unavailable.

## Operation 1: Validate and compile a view

The SQL compiler parses the definition into a logical operator graph:

```text
source scans -> filters -> joins -> contribution deltas -> grouped aggregates -> indexes
```

It rejects constructs without a bounded incremental strategy. For example, a join needs stable keys; a grouped `SUM` needs additions and retractions; `MIN`/`MAX` require auxiliary state because deleting the current minimum must reveal the next value.

Metadata introduced here:

```text
ViewVersion(
  view_id,
  version,
  canonical_sql,
  plan_digest,
  source_schema_versions_json,
  primary_key_json,
  indexes_json,
  compiled_plan_uri,
  state,
  created_at,
  PRIMARY KEY(view_id, version)
)
```

The compiler signs the plan digest. Workers execute approved plan operators, never tenant-supplied code.

## Operation 2: Build the initial generation

The central correctness problem is the snapshot-to-stream handoff.

For PostgreSQL, create a logical replication slot and export a consistent snapshot tied to WAL position `P0`. For MySQL, coordinate a consistent snapshot with a binlog position. Exact engine mechanics differ, so expose a connector abstraction returning:

```text
SnapshotHandle {
  snapshot_id,
  source_partition,
  start_position,
  schema_version
}
```

The build coordinator:

1. persists `P0` before scanning;
2. keeps CDC from `P0` retained;
3. shards snapshot scans by source primary-key ranges;
4. writes deterministic staging partitions;
5. runs the view plan into generation `G2`;
6. replays changes strictly after `P0`; and
7. publishes only when every partition reaches its target watermark.

Build fields:

```text
Build(
  build_id PK,
  view_id,
  view_version,
  generation_id,
  snapshot_positions_json,
  target_positions_json,
  state,
  completed_partitions,
  total_partitions,
  validation_digest,
  created_at,
  published_at
)
```

Readers continue using `G1` until one metadata compare-and-swap changes `active_generation=G2`. Old generations remain briefly for rollback and in-flight cursors.

## Operation 3: Apply incremental changes

A canonical event includes:

```text
ChangeEvent(
  source_id,
  source_partition,
  source_position,
  transaction_id,
  table_id,
  primary_key,
  operation,
  before_image,
  after_image,
  schema_version,
  event_id
)
```

The dependency router maps `table_id` to affected views. It appends a compact reference to the appropriate view partition queue rather than copying full payloads for every dependent view.

The worker loads operator state and derives **deltas**:

- an insert passing a filter adds a row;
- a delete retracts a row;
- an update is logically a retraction of `before` plus addition of `after`;
- a join-side change adds or retracts joined combinations; and
- an aggregate updates counters/sums or auxiliary ordered state.

For the example view, a paid-order insert produces:

```text
key = (store_id, order_day)
delta = {orders: +1, revenue_cents: +order.total_cents}
```

State transaction:

```text
BEGIN
  assert source_position > last_position
  apply operator-state mutations
  apply view-row deltas
  update last_position and watermark
  record event_id or deterministic offset range
COMMIT
```

The state store must atomically commit state and consumed offset. A partitioned transactional key-value store or embedded RocksDB state plus a replicated changelog both work. The baseline uses colocated embedded state for throughput and a replicated changelog/checkpoint for recovery.

## Operation 4: Serve reads

The read gateway authenticates the caller, resolves the active generation, and routes by view key.

Read storage contains:

```text
ViewRow(
  tenant_id,
  view_id,
  generation_id,
  partition_id,
  primary_key,
  value,
  row_version,
  updated_at,
  PRIMARY KEY(view_id, generation_id, partition_id, primary_key)
)
```

Secondary indexes use independent key spaces such as:

```text
(view_id, generation_id, index_id, indexed_columns..., primary_key) -> row pointer/value
```

The gateway attaches partition watermarks to responses. Immutable definition metadata and partition routing are cached aggressively. Hot view rows may use cache-aside with versioned keys, but the authoritative state store remains the correctness source.

## Scale estimates that change decisions

### Change-log throughput

Assume an average normalized event is 800 bytes:

```text
5,000,000 events/s × 800 B = 4 GB/s ingress
4 GB/s × 86,400 ≈ 346 TB/day before replication
```

At replication factor three, the durable log writes about 1 PB/day. This justifies partitioned append logs, compression, tiered retention, and storing one source event plus dependency references instead of duplicating full payloads per view.

### Read traffic

At 20 million reads/second, even 1 KB responses produce:

```text
20,000,000 × 1 KB ≈ 20 GB/s payload before protocol overhead
```

The read plane must be horizontally sharded, regionally replicated, and cache-friendly. It cannot route every read through the maintenance worker or metadata primary.

### Checkpoint storage

Suppose active operator state totals 5 PB and we checkpoint incremental dirty blocks averaging 2% every ten minutes:

```text
5 PB × 2% = 100 TB per checkpoint interval
100 TB × 144 intervals/day = 14.4 PB/day logical checkpoint writes
```

Full frequent snapshots are impossible. Use incremental checkpoints, immutable SSTable reuse, changelog replay, compaction, and longer full-checkpoint intervals.

### Fan-out

If one source table feeds 1,000 views and changes at 100,000 events/s, naïve payload duplication creates 100 million event deliveries/s. Route compact source-log references, coalesce compatible projections, share upstream filter/join state where safe, and enforce fan-out quotas.

### What to say aloud

> “The hard scale is not view-definition QPS. It is event bytes multiplied by dependency fan-out and read QPS. I keep one canonical source log, route references, partition maintenance state, and scale the read plane independently.”

---

# 6. Deep dives (~10–15 minutes)

## Deep dive 1: Snapshot-to-stream handoff without gaps or duplicates

### Where the baseline breaks

If we scan first and subscribe to CDC later, changes committed during the scan are lost. If we subscribe first and blindly replay everything after the scan, events already reflected in the snapshot may be double-applied. Large tables make the overlap last hours.

### Plausible approaches

| Approach | Advantage | Failure/tradeoff |
|---|---|---|
| Stop source writes during snapshot | Simple cut | Unacceptable availability impact |
| Snapshot then start CDC | Easy | Loses concurrent writes |
| CDC first, buffer all, snapshot, replay from exact cut | Correct | Requires retained log and precise snapshot position |
| Per-table chunk snapshot with row-level dedupe | Reduces buffer pressure | Much more complex cut semantics |

### Selection

Use an engine-supported consistent snapshot tied to an exact log position `P0`, retain CDC from `P0`, build the snapshot, then replay positions strictly greater than the snapshot's included cut.

Important invariants:

1. Persist the slot/binlog position before acknowledging build start.
2. Do not release source-log retention until the generation publishes or aborts.
3. Record schema version at `P0`; pause if replay cannot decode later versions.
4. Make snapshot tasks deterministic by key range and output digest.
5. Advance build watermarks only in the same commit as state mutations.

### Multi-source views

Independent databases have no shared transaction timestamp. Represent freshness as a vector:

```text
{ source_A: position_A, source_B: position_B }
```

The initial build captures one consistent snapshot per source, but not a globally atomic business instant. State this limitation. If the customer needs atomic cross-source semantics, the sources must provide a shared upstream transaction/log or accept a domain-specific reconciliation rule.

### Failure recovery

- If a snapshot worker dies, retry its deterministic key range.
- If the coordinator dies, reconstruct progress from durable task manifests.
- If source log retention is exceeded, mark the build `RESTART_REQUIRED`; never invent missing changes.
- If validation fails, keep the old generation active and preserve diagnostics.

### Validation

Before publication compare:

- source and view row/count invariants where derivable;
- partition hashes for deterministic rebuilds;
- aggregate totals sampled against source queries;
- absence of CDC gaps; and
- all partition watermarks at or beyond target positions.

### Interview dialogue

**Interviewer:** Why not just deduplicate every CDC event by event ID?

**Candidate:** Event dedupe helps retries but does not define whether an event is already included in the snapshot. Correct handoff needs a snapshot tied to a source position. Then dedupe or atomic offsets protect replay within the post-snapshot stream.

**Interviewer:** What if the source log expires during a 20-hour build?

**Candidate:** The connector must hold a replication slot or equivalent retention lease and monitor retained bytes. If source safety limits are threatened, throttle or fail the build explicitly. Continuing after a gap would produce plausible but wrong data.

## Deep dive 2: Exactly-once logical effects and replay

### Where the baseline breaks

Queues normally deliver at least once. A worker can commit state and crash before acknowledging the message. Redelivery then repeats a `+1` aggregate. Conversely, acknowledging first can lose the update if the worker crashes before state commit.

### Plausible approaches

| Approach | Benefit | Problem |
|---|---|---|
| Queue exactly-once marketing guarantee | Simple story | Does not automatically include external state mutations |
| Store every event ID forever | Straightforward dedupe | Unbounded metadata and random lookups |
| Transactionally commit state and input offset | Correct partition effects | Requires partition ownership and transactional state |
| Make all aggregates recomputable from raw history | Simple correctness fallback | Expensive and too slow for routine recovery |

### Selection

Assign each view partition to one logical writer epoch and atomically commit state changes with the highest contiguous source offset. Events within a source partition have monotonic positions.

For offset `N`:

- if `N <= committed_offset`, ignore it as replay;
- if `N = committed_offset + 1`, apply and advance;
- if `N > committed_offset + 1`, stop and fetch the gap;
- if source transactions contain multiple rows, preserve transaction boundaries or use a transaction sequence plus row ordinal.

For multiple input partitions, track an offset vector and make plan operators deterministic. The system promises exactly-once effects per owned view partition, not globally synchronized consumption.

### Fencing stale writers

Partition leases carry an epoch:

```text
PartitionLease(view_partition, owner_worker, epoch, expires_at)
```

Every state commit includes the current epoch. Reassignment increments it. A paused old worker cannot commit after a new owner takes over.

### State and changelog pattern

Workers keep hot state in an embedded LSM-tree for low latency. Every atomic state batch produces a replicated changelog record containing:

- view partition and epoch;
- input offset range;
- deterministic state mutations; and
- resulting state-root/checksum metadata.

Periodic incremental checkpoints upload immutable files. Recovery downloads the latest checkpoint and replays the changelog after its offset.

### Non-invertible aggregates

`COUNT` and `SUM` support simple additions and retractions. `MIN` and `MAX` do not: deleting the current minimum requires knowing the next value. Maintain a multiset or ordered index per group. This increases state size, so the compiler estimates cardinality and may reject or quota pathological plans.

Distinct counts are harder still. Exact distinct requires membership counts; approximate sketches often do not support deletions cleanly. Keep exact `COUNT_DISTINCT` out of the initial scope or use a deletion-capable structure with explicit accuracy semantics.

### Observability

Track:

- duplicate events ignored;
- offset gaps and gap duration;
- lease-epoch conflicts;
- state commit latency and changelog lag;
- checkpoint age and recovery ETA;
- per-operator state size; and
- deterministic replay checksum mismatches.

### Interview dialogue

**Interviewer:** Is this truly exactly once?

**Candidate:** The network and queue remain at least once. The observable state transition is exactly once because state mutations and the consumed offset commit atomically under a fenced single-writer epoch. I would say “exactly-once logical effects,” not claim packets are delivered once.

## Deep dive 3: Hot keys, join fan-out, backpressure, and serving freshness

### Where the baseline breaks

Hash partitioning distributes normal keys, but one celebrity account or global aggregate can route a huge fraction of events to one partition. A join key with millions of matches can explode outputs. During bursts, queues grow, source slots retain excessive WAL, and freshness misses its target.

### Handling hot aggregation keys

For associative aggregates, use two-stage aggregation:

1. salt a hot logical group across `K` partial buckets;
2. update partial counts/sums in parallel; and
3. merge the `K` partials into the final row.

Choose `K` adaptively from observed event rate. This adds merge work and slightly increases visibility latency, so use it only for detected hot groups.

### Handling join skew

- Partition both sides by join key where possible.
- Broadcast only dimensions that fit bounded memory.
- Store match indexes from join key to source primary keys.
- Cap or reject unbounded many-to-many joins during validation.
- For hot keys, split payload ranges and compute partial joined deltas.
- Expose predicted and actual join amplification.

The compiler should ask a database-style question: what is the expected fan-out per key? A syntactically valid join may be operationally unsafe.

### Backpressure hierarchy

When workers fall behind:

1. stop admitting nonessential rebuilds;
2. reduce low-priority view fan-out;
3. increase worker allocation within tenant quotas;
4. spill queues durably rather than buffering in memory;
5. protect source databases with connector read-rate and retention limits; and
6. mark freshness SLO breaches explicitly.

Do not slow a shared canonical connector for one lagging view if independent log retention lets that view catch up later. Decouple source capture from view processing.

### Fair scheduling

Schedule by event-cost units rather than messages alone. One event causing a 10,000-row join is not equal to a filtered-out event. Use weighted fair queues by tenant and view class, plus quotas on:

- events/second;
- CPU-seconds;
- state bytes;
- join-output rows;
- checkpoint bandwidth; and
- concurrent builds.

### Read cache consistency

Use generation- and row-versioned cache keys:

```text
cache key = (view_id, generation_id, partition_id, primary_key)
```

Cache entries include row version and watermark. Maintenance publishes invalidations or newer versions, but correctness does not depend on instant invalidation:

- eventual readers may receive a stale entry with its watermark;
- `min_watermark` readers reject cache entries below the requirement and query the authoritative replica;
- generation switches make old cache entries unreachable without a mass delete.

### Schema evolution

Classify changes:

- **Compatible:** adding an unused nullable column; update registry and continue.
- **Plan-affecting but migratable:** widening integer types; compile a compatible plan/state migration.
- **Breaking:** drop/rename used column, change key semantics, incompatible type, or missing before-images; pause affected views.

Schema events travel in the same ordered source stream as row events. A worker must not decode version `S2` using `S1` assumptions.

### Multi-region serving

Keep maintenance for a view partition in one home region near the source to preserve ordered ownership. Replicate materialized rows and watermarks to read regions asynchronously. Default reads use the nearest region. A `min_watermark` request routes to a sufficiently fresh replica or the home region.

During home-region failure:

1. fence the old partition epochs;
2. restore checkpoints in the paired region;
3. resume CDC from committed offsets;
4. keep serving stale replicas with explicit watermarks if allowed; and
5. resume freshness-constrained reads only when caught up.

### Failure modes

| Failure | Response |
|---|---|
| Connector restart | Resume from durable source offset; canonical log deduplicates |
| Missing source offset | Pause partition and repair gap; never advance watermark |
| Worker crash | Reassign with higher epoch; restore checkpoint and replay changelog |
| State corruption | Verify checksums, restore earlier checkpoint, deterministic replay |
| Cache invalidation loss | TTL/version/watermark preserves correctness contract |
| Rebuild failure | Keep old generation active; retry isolated build |
| Hot join key | Split/salt, quota amplification, or pause unsafe plan |
| Source log retention pressure | Alert, prioritize catch-up, throttle builds, fail explicitly before source harm |

### Interview dialogue

**Interviewer:** Why not update every cache synchronously before advancing the watermark?

**Candidate:** That couples correctness to a massive fan-out and harms availability. The authoritative state commit advances the watermark. Cache entries carry their own watermark; freshness-constrained reads bypass stale entries. Default reads knowingly trade freshness for latency.

**Interviewer:** What if one source feeds ten thousand views?

**Candidate:** Capture the source event once, route compact references, share safe upstream work, and enforce dependency fan-out quotas. View-specific state remains isolated, but the platform should not duplicate the full event ten thousand times.

---

# 7. Final design

## Concise final architecture

```mermaid
flowchart TD
    U["Applications + operators"] --> G["Control/query gateway"]
    G --> C["View compiler + build control"]
    C --> M[("Versioned metadata")]
    S[("Postgres/MySQL sources")] --> X["CDC capture"]
    X --> L[("Canonical durable log")]
    L --> R["Dependency routing + fair queues"]
    R --> W["Fenced partition workers"]
    W --> V[("Transactional view state")]
    W --> K[("Changelog + checkpoints")]
    V --> P["Regional read replicas + cache"]
    P --> G
```

## Final design in words

- A transactional control plane stores immutable view versions, compiled plans, builds, generations, schemas, and routing metadata.
- Engine-specific connectors take consistent snapshots tied to exact WAL/binlog positions and write one canonical durable change stream.
- Initial builds scan snapshot partitions into an isolated generation, replay retained CDC, validate results, and atomically switch readers.
- Dependency routers send compact event references into tenant-aware fair queues.
- Fenced single-writer workers compute deterministic deltas and atomically commit operator state, view rows, and consumed offsets.
- Embedded state, replicated changelogs, and incremental checkpoints provide high throughput and recoverability.
- The read plane is independently sharded and replicated; caches include generation, row version, and watermark.
- Default reads favor availability and low latency. `min_watermark` reads provide an explicit bounded-freshness contract.
- Schema changes are ordered with data changes; breaking changes pause affected views rather than silently changing results.

## Requirements check

| Requirement | Design response |
|---|---|
| Define/build views | Constrained SQL compiler, snapshot positions, parallel build, isolated generations |
| Incremental maintenance | Canonical CDC, dependency routing, deterministic deltas, atomic offset/state commits |
| Query and inspect freshness | Sharded read plane, point/range APIs, explicit watermarks |
| 5M events/s | Partitioned compressed log, keyed workers, compact references, shared upstream work |
| 20M reads/s | Regional replicas, cache, independent read scaling |
| Five-second freshness | Near-source maintenance, fair scheduling, backpressure, lag-driven autoscaling |
| No duplicate effects | Fenced ownership, contiguous offsets, atomic state and watermark commits |
| Recovery | Changelog, incremental checkpoints, deterministic replay, generation rollback |
| Schema safety | Versioned schemas and ordered schema events; pause on breaking changes |
| Isolation | Tenant quotas, cost-aware fair queues, separate rebuild capacity |

## A polished two-minute closing statement

> “The final system separates view governance and builds from the high-throughput maintenance and read planes. Each source change is captured once into an ordered canonical log. A compiled dependency graph routes compact references to fenced partition workers, which calculate deterministic join and aggregate deltas and atomically commit state with input offsets. Initial builds use a snapshot tied to an exact log position, replay the overlap, and switch generations atomically. Reads scale through regional replicas and versioned caches, while every response exposes the source watermarks it includes. This gives exactly-once logical effects per partition, explicit bounded freshness, resilient replay, and safe evolution without claiming impossible global consistency across independent databases.”

---

## Realistic interviewer follow-up questions with strong sample answers

### 1. “Why not periodically rerun the full SQL query?”

**Strong answer:**  
“That is a useful fallback for small views, but at high change rates and large sources it wastes work, overloads operational databases, and cannot meet five-second freshness. Incremental maintenance applies only the delta. I would still use full recomputation for validation and repair.”

### 2. “How does a client get read-your-write behavior?”

**Strong answer:**  
“The source write path returns its commit position. The client passes that as `min_watermark`. The query gateway uses a cache/replica only if its watermark satisfies the request; otherwise it waits briefly, routes to a fresher replica, or returns `NOT_CAUGHT_UP`.”

### 3. “What if the same event arrives twice?”

**Strong answer:**  
“Workers commit view state and the highest contiguous source offset atomically. A replayed offset at or below the committed position is ignored. Lease epochs fence old writers after reassignment.”

### 4. “How do deletes affect a sum?”

**Strong answer:**  
“CDC must provide a before-image or enough indexed state to reconstruct it. A delete emits a negative contribution. For updates, retract the old contribution and add the new one in the same state transaction.”

### 5. “Why are `MIN` and `MAX` more expensive?”

**Strong answer:**  
“If the current minimum is deleted, a scalar minimum cannot reveal the next value. The worker must retain an ordered multiset or equivalent auxiliary index per group. The compiler estimates that state and can reject unsafe cardinality.”

### 6. “What happens when a source column is dropped?”

**Strong answer:**  
“The schema event is ordered with row changes. The dependency registry identifies affected views. If the column is used, those partitions pause at the last valid position and surface an actionable error. We never decode later events using the old schema.”

### 7. “Can you atomically join two independent databases?”

**Strong answer:**  
“Not without a shared transaction protocol or upstream log. The view publishes a vector of source positions, not a fictional global timestamp. If the business requires atomicity, it must supply a common source of truth or accept a reconciliation rule.”

### 8. “How do you rebuild without downtime?”

**Strong answer:**  
“Build a new immutable generation from a consistent snapshot, retain and replay CDC, validate it, then atomically switch the active-generation pointer. Existing reads and cursors remain on the old generation until expiry.”

### 9. “How do you avoid overloading a production source?”

**Strong answer:**  
“Use database-native CDC, rate-limit snapshot scans, schedule builds separately from maintenance, monitor replication-slot/binlog retention, use key-range scans with bounded concurrency, and pause before retention threatens source health.”

### 10. “What if one event affects thousands of views?”

**Strong answer:**  
“Store the payload once in the canonical log and route compact references. Share safe upstream decoding and filtering, enforce fan-out quotas, and isolate downstream view state. The customer must see the cost and freshness implications of extreme dependency fan-out.”

### 11. “Could Kafka transactions solve exactly once?”

**Strong answer:**  
“They help when inputs and outputs stay inside Kafka, but the materialized state store is part of the effect. I still need state and consumed offsets committed atomically or an idempotent sink protocol. I describe the actual boundary rather than relying on the queue label.”

### 12. “How would you repair a corrupted partition?”

**Strong answer:**  
“Fence it, restore the last verified checkpoint, replay the durable changelog and canonical source events, compare deterministic checksums, then rejoin serving. If retention is insufficient, rebuild that partition from a fresh snapshot into a replacement generation.”

### 13. “What do you cache?”

**Strong answer:**  
“Immutable plans, schemas, routing maps, and hot view rows. Row-cache keys include generation and entries include watermarks. A minimum-watermark read rejects a stale cache hit. I do not cache source credentials or treat cache invalidation as the correctness boundary.”

### 14. “How do you support a global aggregate with one key?”

**Strong answer:**  
“Use hierarchical partial aggregation. Many shards maintain partial sums/counts, and a merge stage combines them. The tradeoff is extra state and a slightly delayed final watermark, but it removes one single-writer hot key.”

### 15. “When would you choose a database-native materialized view instead?”

**Strong answer:**  
“When all data lives in one database, supported SQL is sufficient, and the database can meet freshness and workload-isolation needs. This external platform is justified by cross-source management, independent scaling, explicit watermarks, tenant isolation, and managed rebuild/recovery.”

---

## Common pitfalls

1. **Saying “use CDC” without explaining the initial snapshot handoff.** The exact snapshot position is central to correctness.
2. **Claiming exactly-once delivery.** Define exactly-once logical effects through atomic state and offset commits.
3. **Using one global watermark for independent sources.** Use a vector of positions and state the consistency limitation.
4. **Treating every SQL query as incrementally maintainable.** Constrain operators and require stable keys and bounded state.
5. **Ignoring retractions.** Updates and deletes must remove prior contributions.
6. **Assuming `MIN`, `MAX`, and distinct counts need only a scalar.** Deletions require auxiliary state.
7. **Building a replacement in place.** Use isolated generations and an atomic pointer switch.
8. **Scaling for API QPS instead of event bytes, fan-out, and state.** The streaming data plane dominates.
9. **Advancing a watermark before state commits.** Readers could observe a false freshness claim.
10. **Depending on cache invalidation for correctness.** Include generation, row version, and watermark in cache semantics.
11. **Ignoring hot keys and join amplification.** Validate fan-out and use partial aggregation/skew handling.
12. **Letting rebuilds compete freely with live maintenance.** Separate quotas and prioritize freshness.
13. **Silently continuing through schema changes.** Order schema events with data and pause on incompatible changes.
14. **Failing to fence old workers.** Leases without epochs allow split-brain state commits.
15. **Drawing a generic queue-worker-database diagram without tracing mutations.** Show source position, delta calculation, state transaction, watermark, and read response.

## Final interview checklist

- Three prioritized functional requirements
- Quantified event, read, freshness, and state scale
- Snapshot tied to a precise CDC position
- Immutable view versions and generations
- Canonical change envelope with before/after images
- Incremental delta semantics for inserts, updates, and deletes
- Atomic view-state and input-offset commits
- Fenced partition ownership
- Watermark-constrained reads
- Backfills, rebuilds, validation, and atomic cutover
- Hot-key and join-skew handling
- Backpressure and tenant fairness
- Schema-evolution behavior
- Checkpoints, replay, and disaster recovery
- Metrics for lag, gaps, state, fan-out, and replay correctness
