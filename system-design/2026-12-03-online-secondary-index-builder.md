# Design an Online Secondary-Index Builder for a Distributed SQL Database

**Difficulty:** Senior / Staff-leaning  
**Primary themes:** databases, snapshots, change-data capture, queues, consistency, backpressure, reliability  
**Interview time budget:** roughly 35–45 minutes  
**Educational walkthrough:** intentionally more detailed than the spoken interview

## Framework note

This walkthrough follows the public [Hello Interview System Design Delivery Framework](https://www.hellointerview.com/learn/system-design/in-a-hurry/delivery): clarify and prioritize requirements, identify core entities before expanding the schema, define the interface, build the smallest complete design one operation at a time, and deepen it around the hardest requirements. Hello Interview's public [data-modeling guidance](https://www.hellointerview.com/learn/system-design/core-concepts/data-modeling) emphasizes tying storage choices to access patterns and consistency needs. The dialogue, design, arithmetic, and explanations below are original.

---

## Interviewer prompt

> Design a service that builds a new secondary index on a large table in a distributed SQL database while reads and writes continue. The table can be tens of terabytes and receive heavy traffic. The service must expose progress, tolerate failures, limit production impact, and make the index queryable only when it is complete and consistent.

A **secondary index** is a separate ordered structure mapping non-primary-key values to primary keys. For example:

~~~text
(tenant_id, status, created_at) -> order_id
~~~

It speeds queries that cannot efficiently use the table's primary-key ordering. Building one online is difficult because a long historical scan races with new inserts, updates, and deletes.

## Targeted clarifying questions and assumed interviewer answers

### Product and scope

**Candidate:** Are we designing the database's general schema-migration control plane or specifically the data plane that constructs an index?

**Interviewer:** Focus on index construction and cutover. Assume authentication, SQL parsing, and ordinary schema metadata already exist.

**Candidate:** What index type should we support?

**Interviewer:** A non-unique ordered secondary index over one or more columns, optionally with a partial predicate. Mention how uniqueness changes the design, but do not make it the main case.

**Candidate:** Must applications remain online throughout the build?

**Interviewer:** Yes. Reads and writes continue. A brief metadata transaction at start and cutover is acceptable, but no table-wide write pause.

**Candidate:** Can queries use the index before it is ready?

**Interviewer:** Not for normal planning. Operators may run validation reads. Production queries use it only after atomic activation.

### Database assumptions

**Candidate:** Does the database expose a consistent snapshot and an ordered change stream?

**Interviewer:** Yes. Each table shard can scan at a chosen timestamp, and committed mutations can be consumed from a log with monotonically ordered positions per shard.

**Candidate:** Is there one global log position?

**Interviewer:** No. Assume per-shard log sequence numbers and a database timestamp or hybrid logical clock identifying a consistent snapshot.

**Candidate:** Are transactions allowed to modify multiple rows or shards?

**Interviewer:** Yes. The base database commits atomically. The builder may consume shard-local mutations, but activation must guarantee every committed transaction through the cutover timestamp is reflected.

### Scale

**Candidate:** What size and traffic should I design for?

**Interviewer:** Assume 50 TB of base data, 20 billion rows, 2,000 storage shards, 300,000 row mutations per second at peak, and a 24-hour target.

**Candidate:** How large might the index be?

**Interviewer:** Roughly 10–20 TB after encoding and replication, depending on indexed columns.

### Reliability and correctness

**Candidate:** What is the correctness contract?

**Interviewer:** Once active, the index contains exactly the entries implied by committed base rows at activation, and ongoing writes maintain it transactionally. Missing or stale entries after activation are unacceptable.

**Candidate:** May internal processing be at-least-once?

**Interviewer:** Yes, if idempotency or version checks make the materialized index exactly correct.

**Candidate:** What if the builder cannot keep up?

**Interviewer:** Protect production first. Slow, pause, or fail the build instead of overloading the primary database. Never silently activate an incomplete index.

### Operational behavior

**Candidate:** Should users be able to pause, resume, or cancel?

**Interviewer:** Yes. Expose progress. Cancellation should make the pending index unreachable immediately; physical cleanup may be asynchronous.

**Candidate:** Can multiple builds run at once?

**Interviewer:** Yes, subject to per-cluster and per-table quotas.

**What I would say aloud:**

> I will represent the index as a hidden version. I will register the build and choose a consistent snapshot timestamp, bulk-scan every range at that timestamp, continuously apply later mutations, validate, and activate with a small metadata transaction. The key problem is closing the race between the scan and concurrent writes without stopping the table.

---

# 1. Requirements (~5 minutes)

## 1.1 Core functional requirements

1. **Create and operate an online build.** Accept an index definition, build from a consistent snapshot while writes continue, report progress, and support pause, resume, and cancel.
2. **Capture concurrent mutations correctly.** Reflect inserts, updates, and deletes committed after the snapshot despite retries, duplicates, worker failure, and per-shard ordering.
3. **Validate and atomically activate.** Keep the index hidden until complete through a cutover timestamp and validated; after activation, normal database writes maintain it transactionally.

## 1.2 Quantified non-functional requirements

1. **Correctness:** after activation, no missing or stale entries for committed rows through the activation timestamp. Duplicate delivery must not create duplicate logical entries.
2. **Availability:** base reads and writes retain their normal SLO. Builder failure never makes the table unavailable. Metadata APIs target **99.99%** availability.
3. **Production impact:** consume at most **10% of configured storage I/O** and **5% of foreground CPU** per shard by default; keep foreground p99 latency regression below **5%**.
4. **Scale and duration:** build **50 TB / 20 billion rows** across **2,000 shards** within **24 hours** under normal traffic while absorbing **300,000 mutations/s**.
5. **Recovery:** resume from durable checkpoints after failure with at most **one minute of repeated work per partition**.
6. **Observability:** expose scan progress, change lag, validation state, ETA, throttling, and blocking errors per shard.

## 1.3 Scope

In scope:

- durable build state machine;
- snapshot scan and partition planning;
- change capture and replay;
- versioned index writes;
- workload isolation and backpressure;
- validation, cutover, pause/resume/cancel;
- cleanup and recovery.

Out of scope:

- SQL parsing and authorization internals;
- a general schema-migration control plane;
- base database replication;
- query optimizer internals beyond index visibility;
- physical B-tree implementation except where bulk loading matters.

## 1.4 Consistency and availability contract

The build is **strongly correct at activation** but can be incomplete while hidden.

- During BACKFILLING, CATCHING_UP, and VALIDATING, ordinary queries cannot use the index.
- Scan and replay are at-least-once, but each logical entry converges correctly using row identity and base-row version.
- Per-shard change order is preserved, and mutations appear only after commit.
- Activation is a strongly consistent metadata transition recording a cutover timestamp.
- Lost log coverage, unresolved validation mismatches, or insufficient replay coverage block activation.
- The control plane may serve slightly stale progress, but the cutover decision is consistent and fail-closed.

**What I would say aloud:**

> The pending index may be incomplete because nobody can depend on it. The instant it becomes public, it must represent every commit through cutover, and future commits must update it transactionally. That visibility boundary lets the long build be asynchronous without weakening query correctness.

---

# 2. Core entities (~2 minutes)

| Entity | Purpose |
|---|---|
| **IndexDefinition** | Indexed columns, sort directions, included columns, predicate, encoding version, and table. |
| **IndexBuild** | Durable state machine for one versioned construction. |
| **BuildPartition** | Bounded base-table key range with scan and replay checkpoints. |
| **SnapshotFence** | Snapshot timestamp plus starting log positions joining historical scan to later changes. |
| **RowMutation** | Committed insert, update, or delete with before/after values, row version, transaction, timestamp, and shard LSN. |
| **IndexEntry** | Encoded secondary key, base primary key, included values, row version, and state. |
| **ValidationResult** | Counts, checksums, samples, discrepancies, and validation watermark. |
| **ThrottlePolicy** | Cluster, table, build, and shard resource limits. |

**What I would say aloud:**

> The most important entity is the snapshot fence. It connects a point-in-time scan to retained changes so there is no unobserved interval.

---

# 3. API or system interface (~5 minutes)

Identity and privileges come from authentication, not from caller-supplied ownership fields.

## 3.1 Create a build

~~~http
POST /v1/tables/orders/index-builds
Authorization: Bearer <database-admin credential>
Idempotency-Key: 4bb43225-...
Content-Type: application/json

{
  "index_name": "orders_by_tenant_status_created",
  "keys": [
    {"column": "tenant_id", "direction": "ASC"},
    {"column": "status", "direction": "ASC"},
    {"column": "created_at", "direction": "DESC"}
  ],
  "include": ["total_cents"],
  "predicate": "deleted_at IS NULL",
  "resource_policy": "background_standard"
}
~~~

~~~json
{
  "build_id": "ib_01K...",
  "index_id": "idx_01K...",
  "index_version": 7,
  "state": "REGISTERING",
  "submitted_by": "principal:alice",
  "created_at": "2026-12-03T06:12:00Z"
}
~~~

The service derives database, tenant, principal, and policy limits from authentication and authorization.

## 3.2 Read progress

~~~http
GET /v1/index-builds/ib_01K...
Authorization: Bearer <database-admin credential>
~~~

~~~json
{
  "build_id": "ib_01K...",
  "state": "CATCHING_UP",
  "snapshot_timestamp": "184467440737.902",
  "progress": {
    "scan_bytes_completed": 49392123904000,
    "scan_bytes_total_estimate": 54975581388800,
    "partitions_completed": 1987,
    "partitions_total": 2048,
    "change_lag_seconds_p99": 18
  },
  "throttled": true,
  "estimated_completion_at": "2026-12-04T03:20:00Z",
  "blocking_errors": []
}
~~~

## 3.3 Pause, resume, and cancel

~~~http
POST /v1/index-builds/{build_id}:pause
POST /v1/index-builds/{build_id}:resume
POST /v1/index-builds/{build_id}:cancel
~~~

Pause stops new leases after current safe batches checkpoint. Change retention continues, so a long pause may become unrecoverable if the log-retention horizon passes the build fence.

Cancel makes the version unreachable immediately:

~~~json
{
  "state": "CANCELING",
  "index_visibility": "UNREACHABLE",
  "cleanup": "ASYNC"
}
~~~

## 3.4 Internal interfaces

~~~protobuf
rpc AcquirePartition(AcquirePartitionRequest) returns (PartitionLease);
rpc ReportCheckpoint(Checkpoint) returns (Ack);
rpc ReadSnapshotRange(SnapshotReadRequest) returns (stream BaseRowBatch);
rpc ReadMutations(MutationReadRequest) returns (stream MutationBatch);
rpc BulkWriteIndex(BulkIndexWriteRequest) returns (WriteReceipt);
rpc ValidatePartition(ValidateRequest) returns (ValidationResult);
rpc ProposeActivation(ActivationProposal) returns (ActivationResult);
~~~

Checkpoint updates compare-and-swap on build ID, partition ID, and lease epoch, so stale workers cannot overwrite newer progress.

## 3.5 Mapping to requirements

| Requirement | Interface |
|---|---|
| Create and operate | create/status/pause/resume/cancel |
| Snapshot scan | acquire, snapshot read, bulk write, checkpoint |
| Concurrent changes | mutation read and idempotent write |
| Validation | validation RPC and stored reports |
| Cutover | activation proposal and schema metadata transaction |

**What I would say aloud:**

> The public interface is intentionally small. Data movement stays internal, and every lease, write, and checkpoint is versioned because retries are a normal execution mode.

---

# 4. Data flow

1. Validate the definition and create a hidden index version.
2. In a metadata transaction, choose snapshot timestamp **T0**, record per-shard log positions covering commits after T0, and register pending index maintenance.
3. Split the table into scan partitions.
4. Workers scan at T0, derive entries, sort and bulk-write them, then checkpoint.
5. Concurrent replay workers consume mutations after the recorded log positions and write versioned index changes.
6. When snapshot partitions finish, replay catches up to validation watermark **Tv**.
7. Validate coverage, counts, range checksums, samples, and structural invariants.
8. Choose activation timestamp **Ta**, drain replay through Ta, and atomically mark the index public while handing maintenance to the normal transaction path.
9. Reconcile a short overlap, then clean temporary state.

Registering the fence before scanning is essential: overlap is safe; a gap is not.

---

# 5. High-level design (~10–15 minutes)

## 5.1 Compact architecture

~~~mermaid
flowchart TB
    A["Admin client"] --> C["Build coordinator"]
    C --> M["Schema metadata"]
    C --> P["Partition queues"]
    P --> W["Backfill workers"]
    W --> B["Base snapshots"]
    W --> I["Hidden index version"]
    L["Per-shard mutation logs"] --> R["Replay workers"]
    R --> I
    C --> V["Validation + cutover"]
    V --> M
~~~

## 5.2 Operation 1: Register a hidden version and snapshot fence

The coordinator validates columns, deterministic predicates, name availability, encoding support, quotas, and source-log retention.

It then performs a short metadata transaction:

~~~text
IndexDefinition
- index_id
- table_id
- logical_name
- version
- key_columns[]
- included_columns[]
- predicate_digest
- encoding_version
- visibility          # HIDDEN, PUBLIC, DROPPED
- maintenance_mode    # BUILD_CAPTURE, TRANSACTIONAL

IndexBuild
- build_id
- index_id, index_version
- state
- snapshot_timestamp T0
- activation_timestamp
- coordinator_epoch
- requested_by
- resource_policy_id
- created_at, updated_at
- failure_code
~~~

Registration:

1. Allocate hidden version V7.
2. Choose a consistent database timestamp T0.
3. Record for each shard a log position guaranteed to include every commit after T0.
4. Register the pending index so required mutation columns and before images are retained.
5. Commit the build record.

Replay can begin slightly before T0 because versions remove overlap. It must never begin after an uncertain gap.

## 5.3 Operation 2: Plan scan partitions

One task per shard may be too coarse. Use ranges of roughly 10–50 GB, adjusted by observed throughput.

~~~text
BuildPartition
- build_id
- partition_id
- source_shard_id
- start_primary_key
- end_primary_key
- estimated_bytes
- scan_state
- scan_resume_key
- scan_rows, scan_bytes
- replay_start_lsn
- replay_checkpoint_lsn
- lease_owner
- lease_epoch
- lease_expires_at
- retry_count
~~~

At 50 TB and 25 GB per partition:

~~~text
50 TB / 25 GB ≈ 2,000 partitions
~~~

Dynamic splitting handles stragglers. The queue is durable; workers lease tasks. Expired leases return work to the queue, and the next worker resumes from the durable key checkpoint.

## 5.4 Operation 3: Snapshot scan and bulk-load

A worker reads the required columns at T0 for a bounded primary-key range. For every visible row:

1. Evaluate the partial predicate.
2. Encode the secondary key with fixed collation and null ordering.
3. Create:

~~~text
IndexEntry
- encoded_secondary_key
- base_primary_key
- included_values
- base_row_version
- source_commit_timestamp
- index_version
- entry_state          # PRESENT or TOMBSTONE
~~~

4. Buffer entries, sort by index key, and write immutable sorted runs.

Sorted bulk ingestion avoids billions of random B-tree insertions and reduces write amplification.

Checkpoint order is:

~~~text
read rows -> derive entries -> durable bulk write -> CAS checkpoint
~~~

If a worker crashes after writing but before checkpointing, the next worker repeats the batch. Deterministic entry identity and row versions make that safe.

## 5.5 Operation 4: Capture mutations

The committed mutation stream includes:

~~~text
RowMutation
- source_shard_id
- lsn
- transaction_id
- commit_timestamp
- primary_key
- operation            # INSERT, UPDATE, DELETE
- before_image
- after_image
- base_row_version
~~~

Before and after images determine the index effect:

- insert matching predicate: add;
- delete previously matching: tombstone old entry;
- indexed-key update: tombstone old key and add new key;
- enter predicate: add;
- leave predicate: tombstone;
- included-column update: replace payload.

If CDC lacks before images, the write path must emit the old index key or the builder must read an old row version. Without either, stale entries cannot be removed reliably.

## 5.6 Operation 5: Make scan and replay commute

Replay may delete or update a row before the scan reaches its older T0 state. A naive scan write could resurrect stale data.

Use per-row version arbitration:

~~~text
logical identity = (index_version, secondary_key, primary_key)
winning state = state with greatest base_row_version
~~~

The sink applies an incoming state only if its row version is at least the stored version.

For a key-changing update at version 105:

1. write a tombstone for the old key at version 105;
2. write the new key at version 105.

If the scan later writes the old T0 entry at version 81, the version-105 tombstone wins. This permits scan and replay to run concurrently.

## 5.7 Operation 6: Replay and checkpoint

Replay consumes each shard's log in LSN order. A durable checkpoint advances only when:

- every mutation through LSN x is durably reflected;
- transaction grouping is complete;
- no lower position remains outstanding.

Processing may run in parallel primary-key lanes, but a completion frontier advances only across the largest contiguous completed prefix. At-least-once delivery remains safe because writes are conditional and idempotent.

## 5.8 Operation 7: Throttle and protect production

Each shard publishes foreground pressure:

~~~text
- foreground read/write IOPS
- CPU utilization
- compaction debt
- p95/p99 latency
- replication lag
- available snapshot-read tokens
~~~

Use token buckets for source bytes, target bytes, replay operations, worker CPU, and compaction bandwidth.

Separate durable priority queues by cluster, table, build priority, and task type. Replay outranks scan if log retention is threatened. Foreground traffic always outranks the builder.

If p99 latency or replication lag rises, multiplicatively reduce builder tokens. When headroom remains stable, increase slowly. Storage nodes enforce hard limits so coordinator failure cannot exceed safety budgets.

## 5.9 Operation 8: Validate

After snapshot completion and replay through Tv:

1. **Structural checks:** expected partitions and sorted runs exist and are readable.
2. **Coverage:** all shard replay frontiers cover Tv.
3. **Counts:** predicate-qualified base-row counts match index entries by range.
4. **Range checksums:** canonical base tuples and index tuples produce matching digests.
5. **Sampling:** test both index-to-base and base-to-index lookups.
6. **Invariants:** verify encoding, predicates, null ordering, versions, and tombstones.

~~~text
ValidationResult
- build_id
- partition_id
- validation_timestamp
- base_row_count
- index_entry_count
- base_digest
- index_digest
- sampled_rows
- mismatch_count
- status
- details_locator
~~~

A mismatch repairs only the affected range, then validates again. Strict workloads may request a full logical comparison; ordinary policy can combine scan-time digests, independent samples, and targeted rescans.

## 5.10 Operation 9: Close the tail and activate

The race is that transactions can commit after validation but before visibility.

Handoff protocol:

1. Choose candidate activation timestamp Ta.
2. Ensure the normal write path already knows V7 as a pending maintained index.
3. Drain every replay frontier through Ta.
4. Run a metadata transaction or hold a short schema lease.
5. Recheck replay coverage, validation, log coverage, and coordinator epoch.
6. Atomically change:

~~~text
visibility: HIDDEN -> PUBLIC
maintenance_mode: BUILD_CAPTURE -> TRANSACTIONAL
activation_timestamp: Ta
~~~

7. Increment schema version and invalidate planner caches.
8. Keep replay briefly for overlap reconciliation, then retire it.

Installing future transactional maintenance before activation makes cutover primarily a visibility flip.

**What I would say aloud:**

> I want the steady-state write path installed before queries can use the index. Then activation changes visibility only after replay covers the named timestamp, instead of attempting a risky simultaneous handoff.

---

# 6. Scale estimates that change decisions

## 6.1 Scan throughput

~~~text
50 TB / 86,400 s ≈ 0.58 GB/s aggregate
0.58 GB/s / 2,000 shards ≈ 0.29 MB/s per shard average
~~~

The average is modest. This supports conservative throttling rather than aggressive reads, although skew, retries, validation, writes, and compaction add cost.

## 6.2 Row rate

~~~text
20 billion rows / 86,400 s ≈ 231,500 rows/s
~~~

With 500 workers, that is about 463 rows/s per worker. CPU encoding is unlikely to be the global bottleneck; source I/O, target amplification, and stragglers matter more.

## 6.3 Mutation backlog

Assume 500 bytes per enriched mutation:

~~~text
300,000 mutations/s × 500 B = 150 MB/s
150 MB/s × 6 hours ≈ 3.24 TB
~~~

A multi-hour backlog cannot live in process memory. The design needs durable partitioned logs, retention pins, and bounded consumer buffers.

## 6.4 Physical index writes

For a 12 TB logical index with three physical replicas:

~~~text
12 TB × 3 = 36 TB
36 TB / 86,400 s ≈ 417 MB/s
~~~

Sorted runs and bulk ingestion are justified. Random per-row inserts would multiply I/O and compaction cost.

## 6.5 Checkpoint granularity

One minute of aggregate scan work is:

~~~text
0.58 GB/s × 60 ≈ 35 GB
~~~

Checkpoint each worker every 100–500 MB or 30–60 seconds, whichever comes first. This bounds replay work without flooding metadata.

**What I would say aloud:**

> The scan target requires only about 0.6 GB/s aggregate, so production isolation can dominate. The mutation backlog is harder: six hours exceeds three terabytes, proving that a durable log—not an in-memory queue—must absorb backpressure.

---

# 7. Deep dives (~10–15 minutes)

## Deep dive 1: Closing the snapshot/change-stream gap

### Where the baseline breaks

Starting the scan and subscribing later loses mutations in between. Subscribing first without versions allows a late older scan to overwrite newer replay. Stopping all writes for 24 hours is unacceptable.

### Alternatives

| Approach | Advantages | Problems |
|---|---|---|
| Stop-the-world scan | Simple | Unacceptable downtime |
| Dual-write from build start | Captures future writes | Foreground cost; historical race remains |
| Scan, then replay CDC | Common | Long catch-up tail; exact fence required |
| Concurrent snapshot and replay with versions | Short tail and robust retries | More complex sink |

### Selected approach

Choose T0, register gap-free log coverage, then run scan and replay concurrently. Every state has a base-row version. Newer replay wins over older snapshot output.

The source contract is:

~~~text
Every transaction committed after T0 has at least one retained
committed mutation record addressable from the recorded shard positions.
~~~

Starting replay before T0 creates safe overlap. Starting after an uncertain point creates an unsafe gap.

### Cross-shard transactions

While hidden, transaction pieces may materialize asynchronously because no query uses the index. Activation requires all shard frontiers to cover Ta. After activation, ordinary base and public-index writes use the database's existing atomic transaction protocol.

### Unique index variation

A unique index needs foreground conflict enforcement, not merely asynchronous construction:

- install a uniqueness reservation/check before activation;
- detect historical duplicates;
- hold a short final validation barrier or transactional constraint handoff;
- reject activation if conflicts remain.

### Log truncation

Each build pins its earliest required LSN. Limit pause/build duration, alert on retention headroom, optionally copy log segments to builder-owned durable storage, and fail if coverage is lost. Never infer missing history.

### Failure modes

- MVCC snapshot expires: retain a GC safe point or fail.
- Log position disappears: fail activation.
- Before image missing: fetch an old version if available or fail.
- Stale worker writes old data: version comparison rejects it.
- Duplicate delivery: deterministic keys absorb it.

### Observability

- snapshot age and MVCC retention;
- earliest required LSN versus truncation;
- replay lag by shard;
- duplicates and version-conflict rejections;
- pending transactions below the completion frontier.

### Tradeoff

The version-aware sink is more complex, but it makes overlap and retry harmless and removes the long sequential scan-then-replay tail.

**What I would say aloud:**

> The fence must be gap-free; overlap is desirable. I start replay at or before the snapshot boundary and attach the base-row version to every write. The newest state wins, so replay can safely get ahead of scan.

---

## Deep dive 2: Production isolation, queues, and backpressure

### Where the baseline breaks

A global worker limit can still overload one shard, fill replay buffers, create target compaction storms, or starve foreground requests. Static limits waste idle capacity and react poorly to incidents.

### Alternatives

| Approach | Strengths | Weaknesses |
|---|---|---|
| Fixed global concurrency | Simple | Ignores local pressure and skew |
| Static shard bandwidth | Predictable | Inefficient and slow to react |
| Adaptive hierarchical tokens | Local isolation and elasticity | Needs a stable feedback loop |
| Dedicated read replicas | Good read isolation | Lag, cost, and target contention remain |

### Selected design

Hierarchical quotas:

~~~text
cluster budget
  -> database/table/build budget
    -> source-shard read tokens
    -> target-shard write tokens
    -> task priority
~~~

Storage nodes enforce hard local caps. The coordinator allocates within them.

Priority:

1. cancellation/security metadata;
2. replay needed to protect retention;
3. near-cutover validation;
4. snapshot scan;
5. compaction optimization;
6. cleanup.

### Feedback control

Every few seconds, compare foreground latency, source CPU/disk, target compaction debt, replication lag, replay growth, and throughput.

- stable headroom: additive increase;
- threshold breach: multiplicative decrease;
- severe incident: stop new leases;
- recovery: gradual ramp to avoid oscillation.

### Backpressure chain

When target writes slow:

1. replay fetch pauses at bounded buffers;
2. durable source logs hold unread changes;
3. scan workers reduce new sorted runs;
4. coordinator lowers scan tokens;
5. scan stops entirely if replay retention is endangered;
6. build becomes BLOCKED or FAILED_RESOURCE_LIMIT if safe catch-up is impossible.

No unbounded in-memory queue exists.

### Fairness

Use weighted fair queues across tenants and builds, per-table concurrency limits, bounded retention pins, and separate capacity for operator actions. Priority never bypasses hard shard limits.

### Failure modes

- Metrics unavailable: conservative minimum rates.
- Worker fleet surge: shard tokens still enforce limits.
- Coordinator partition: leases expire; workers checkpoint and stop.
- Queue outage: stop new scan leases; source logs retain replay.
- Compaction debt: enlarge sorted runs, reduce writers, or pause.

### Observability

- granted, consumed, and rejected tokens;
- foreground latency delta;
- queue wait/service time;
- backlog age/bytes;
- throttle reason/duration;
- achieved versus requested throughput;
- write amplification and compaction debt.

### Tradeoff

Adaptive throttling can miss the 24-hour target during production peaks. That is correct: the index build is optional, the primary workload is not.

**What I would say aloud:**

> I enforce limits at storage nodes, not just centrally. If the target slows, bounded buffers propagate backpressure to replay and scan while the durable log absorbs the backlog. Foreground p99 wins over build ETA.

---

## Deep dive 3: Validation and atomic cutover

### Where the baseline breaks

Completed tasks do not prove a correct index. Rows can be skipped, predicates can differ, replay can contain gaps, and transactions can commit between validation and visibility.

### Alternatives

| Approach | Advantages | Problems |
|---|---|---|
| Trust task completion | Cheap | Misses silent corruption |
| Counts only | Simple | Equal counts can hide different rows |
| Full comparison | Strong | Nearly another full build |
| Layered checksums, samples, targeted repair | Strong cost/confidence balance | Canonical encoding and policy required |

### Selected design

At Tv require:

- all scan ranges complete;
- all replay frontiers cover Tv;
- no lost-log or expired-snapshot flags;
- canonical range counts/digests match;
- structural checks pass;
- samples show no discrepancy;
- mismatches are repaired and revalidated.

Canonical tuple:

~~~text
H(index_version || secondary_key || primary_key ||
  included_values || effective_row_version || state)
~~~

Use counts, order-independent cryptographic aggregates, min/max keys, and samples. Strict policies can request a full comparison.

### Local repair

For a bad range:

1. mark REPAIRING;
2. choose a fresh validation timestamp;
3. re-scan the base range;
4. replay through that timestamp;
5. rewrite/reconcile;
6. validate again.

One 25 GB mismatch should not restart 50 TB.

### Atomic activation

The metadata transaction checks:

~~~text
build.state == READY_TO_ACTIVATE
validation.status == PASSED
all replay frontiers >= Ta
index.visibility == HIDDEN
coordinator_epoch == expected
~~~

It atomically writes:

~~~text
index.visibility = PUBLIC
index.activation_timestamp = Ta
index.maintenance_mode = TRANSACTIONAL
build.state = ACTIVE
schema_version = schema_version + 1
~~~

Old query planners do not know about the index and continue using the base table. New planners see only the activated version. This is safe monotonic adoption.

### Coordinator fencing

Every transition includes a coordinator epoch. Leadership change increments it. Old coordinators may finish harmless data writes but cannot activate or overwrite progress.

### Rollback

Before activation, cancel and delete asynchronously. After activation, a detected issue atomically marks the index NOT_USABLE; planners stop selecting it. Base rows remain authoritative.

### Failure modes

- Coordinator dies during activation: atomic transaction either committed or did not.
- Planner invalidation delayed: old planner remains on safe base plan.
- Transactional index maintenance fails: base commit follows normal atomic failure semantics.
- Validation insufficient: layered independent signals and configurable strictness.
- Replay stalls: abandon Ta and choose a later one.

### Observability

- validation bytes/duration;
- count and digest mismatches;
- repairs;
- activation precondition failures;
- schema propagation lag;
- public maintenance errors;
- post-activation shadow mismatches.

For the first hour, shadow a small percentage of eligible queries against both plans and compare primary-key sets without delaying responses.

### Tradeoff

Validation costs I/O, but activation is the trust boundary for query correctness. Range-local evidence and repair control cost.

**What I would say aloud:**

> Completion is not proof. I require replay coverage through a named timestamp, counts and range digests, structural checks, and sampling. Activation is one metadata transaction guarded by coordinator epoch and replay frontiers.

---

# 8. Reliability, consistency, and observability summary

## Durable state machine

~~~mermaid
stateDiagram-v2
    [*] --> REGISTERING
    REGISTERING --> BACKFILLING
    BACKFILLING --> CATCHING_UP
    CATCHING_UP --> VALIDATING
    VALIDATING --> READY_TO_ACTIVATE
    READY_TO_ACTIVATE --> ACTIVE
    BACKFILLING --> PAUSED
    CATCHING_UP --> PAUSED
    PAUSED --> BACKFILLING
    VALIDATING --> REPAIRING
    REPAIRING --> VALIDATING
    REGISTERING --> FAILED
    BACKFILLING --> FAILED
    CATCHING_UP --> FAILED
    VALIDATING --> FAILED
    ACTIVE --> [*]
~~~

Cancellation transitions any pre-active state through CANCELING to CANCELED.

## Reliability principles

- hidden versions isolate incomplete data;
- the snapshot fence prevents mutation gaps;
- row versions make retries and overlap idempotent;
- leases and epochs fence stale actors;
- checkpoints follow durable writes;
- queues and buffers are bounded;
- the source log is the replay buffer;
- range repair avoids global restarts;
- activation is predicate-checked and atomic;
- cancellation is logically immediate and physically asynchronous.

## Consistency choices

| Area | Contract |
|---|---|
| Build state | Strong transition; progress counters may lag |
| Partition ownership | Lease and epoch; duplicate work tolerated |
| Materialization | At-least-once processing, exactly correct result through versions |
| Mutation order | Per-shard order and contiguous frontier |
| Cross-shard completion | Vector of frontiers through a database timestamp |
| Validation | Fixed watermark and range evidence |
| Visibility | Atomic strongly consistent metadata flip |
| Post-activation writes | Transactional base/index maintenance |

## Security

- database identity and scope come from authentication;
- only schema-authorized principals operate builds;
- worker credentials are scoped to one table/build;
- temporary files and logs are encrypted;
- progress logs omit raw indexed values;
- expressions and predicates are audited;
- cancellation and activation produce audit records.

## Dashboards

| Area | Metrics |
|---|---|
| Overall | state, elapsed time, ETA, completion |
| Scan | rows/bytes, partitions, stragglers, retries |
| Replay | lag by shard, oldest event, retention headroom |
| Target | bytes, write amplification, compaction debt |
| Production | latency delta, CPU/I/O tokens, throttle reason |
| Correctness | gaps, version conflicts, mismatches, repairs |
| Control | lease churn, epochs, transition failures |
| Cutover | frontier readiness, schema propagation, shadow mismatch |

---

# 9. Evolved final design

1. **Build API and fenced coordinator** persist a durable state machine.
2. **Schema metadata** stores the hidden index version, snapshot fence, and atomic visibility state.
3. **Partition planner and durable priority queues** schedule scans, replay, validation, repair, and cleanup.
4. **Snapshot workers** scan T0 ranges, encode entries, produce sorted runs, bulk-write, and checkpoint after durability.
5. **Mutation consumers** read committed per-shard changes, derive old/new index effects, and advance contiguous frontiers.
6. **Version-aware sink** makes duplicate and out-of-order scan/replay converge to the newest base state.
7. **Hierarchical throttling** protects source and target shards and propagates bounded backpressure.
8. **Layered validation** combines coverage, counts, digests, structural checks, samples, and localized repair.
9. **Atomic cutover** verifies coverage through Ta, flips hidden to public, and hands future writes to the transactional maintenance path.
10. **Shadow checks and cleanup** provide post-activation defense in depth.

~~~mermaid
flowchart TB
    C["Coordinator + metadata"] --> Q["Durable queues"]
    Q --> S["Snapshot workers"]
    Q --> R["Replay workers"]
    B["Base snapshot at T0"] --> S
    L["Committed mutation logs"] --> R
    S --> W["Version-aware writer"]
    R --> W
    W --> H["Hidden index V7"]
    H --> V["Validation"]
    V --> X["Atomic activation"]
    X --> P["Public transactional index"]
~~~

---

# 10. Requirements check

| Requirement | Design response |
|---|---|
| Online build | MVCC snapshot plus concurrent CDC |
| No missed changes | Fence established before scan |
| Retry safety | Deterministic identity and row versions |
| 50 TB scale | Range partitions, elastic workers, sorted runs |
| 300k mutations/s | Durable partitioned logs and parallel replay |
| Production protection | Shard-enforced adaptive token buckets |
| Recovery | Leases, epochs, checkpoints, idempotent writes |
| Correct activation | Frontiers, validation, atomic visibility flip |
| Pause/cancel | Safe pause; immediate logical cancel; async cleanup |
| Observability | Per-range progress, lag, validation, and ETA |
| Ongoing correctness | Transactional maintenance after activation |

---

# 11. Realistic interviewer follow-ups with strong sample answers

## Follow-up 1: Why not just dual-write from the beginning?

> I do install capture or pending-index maintenance early, but that does not populate historical rows and does not remove scan races. The build still needs a snapshot boundary and versions. Early write-path registration makes cutover safer; row versions make scan and replay commute.

## Follow-up 2: Why are before images necessary?

> A key-changing update or predicate exit must remove the old entry. I need the old encoded key. If CDC lacks before images, the write path must emit the old index key or old row versions must remain readable. Otherwise stale entries cannot be removed reliably.

## Follow-up 3: Can Kafka give exactly-once correctness?

> I would not depend on exactly-once delivery across a log and external index store. I accept at-least-once and make the sink idempotent using deterministic keys and base-row versions. Kafka transactions do not atomically commit an external distributed index unless it participates.

## Follow-up 4: What if replay gets ahead of scan?

> That is safe. Replay writes a newer row version. The late T0 scan is rejected. For a key change, the newer tombstone on the old key prevents resurrection.

## Follow-up 5: How do you report progress?

> Completed bytes and ranges come from durable checkpoints. Totals and ETA are estimates. Replay is a vector of per-shard frontiers and lag, not one percentage that could hide a blocking shard.

## Follow-up 6: How do you handle a hot shard?

> Split its key range, but keep its local read-token cap. More workers do not mean more I/O permission. If retention is threatened, replay gets priority and scan pauses.

## Follow-up 7: How do you keep T0 alive for 24 hours?

> Register an MVCC GC safe point or use a storage snapshot. Monitor retained-version cost, quota long snapshots, and fail builds exceeding maximum duration. The mechanism must guarantee every scan range can still read T0.

## Follow-up 8: What if the source log expires?

> The build becomes unprovable and cannot activate. Retention pins or copied log segments should prevent this. If coverage is actually lost, fail and restart from a new snapshot.

## Follow-up 9: How does a unique index differ?

> Concurrent uniqueness requires foreground enforcement. I would install reservations or uniqueness checks before activation, detect historical conflicts, and use a transactional final handoff. An asynchronously hidden index alone cannot enforce a new constraint.

## Follow-up 10: Can completed ranges be queried early?

> Only if the optimizer proves the query touches complete ranges or combines index and base scans without gaps. That hybrid planner is possible but substantially more complex. The safe baseline keeps the index hidden globally.

## Follow-up 11: Why not compare every row during validation?

> Full comparison is available for strict policy, but range counts, canonical cryptographic digests, structural checks, and bidirectional samples provide strong localized evidence at lower cost. Any mismatch triggers deterministic range repair.

## Follow-up 12: How does cancellation work?

> Atomically mark the version unreachable and revoke new leases. Workers checkpoint or abort bounded batches, retention pins release after consumers stop, and files delete asynchronously. The index was never public, so query correctness is unaffected.

## Follow-up 13: How do you prevent two coordinators from activating?

> Every state transition contains a coordinator epoch. New leadership increments it. Metadata rejects stale epochs, and activation compare-and-swaps from the expected hidden state.

## Follow-up 14: What if query planners cache old metadata?

> Old planners continue using the base table, which is safe. New planners see the complete public index. Activation increments schema version, producing monotonic adoption rather than partial use.

## Follow-up 15: Why not build from a read replica?

> It is useful if the replica serves exactly T0 and exposes a gap-free mutation boundary. It isolates reads but introduces lag and snapshot-semantics questions. Target writes and validation still require throttling.

## Follow-up 16: Can index writes be eventually consistent after activation?

> Not under ordinary transactional SQL semantics. After activation, base and index changes use the database's normal commit protocol. A weaker index would require an explicit weaker query contract and optimizer behavior.

## Follow-up 17: What post-activation checks would you run?

> Shadow a small sample of eligible queries with base and index plans, compare primary-key sets, and monitor maintenance errors. On mismatch, atomically mark the index unusable before investigating.

---

# 12. Common pitfalls

1. Starting the scan before securing change-log coverage.
2. Applying scan output without base-row versions.
3. Treating completed tasks as proof of correctness.
4. Validating with counts only.
5. Using one giant task per shard.
6. Writing one transaction per indexed row instead of sorted batches.
7. Checkpointing before target durability.
8. Assuming exactly-once queues solve sink correctness.
9. Ignoring before images for key-changing updates.
10. Using unbounded replay buffers.
11. Relying on global throttles without shard enforcement.
12. Letting the deadline outrank production health.
13. Activating while replay is merely “close.”
14. Changing visibility and maintenance independently.
15. Ignoring snapshot and log-retention costs.
16. Letting stale coordinators or workers commit state.
17. Deleting synchronously on cancel.
18. Treating a unique index like a non-unique one.

---

# 13. Concise interview closing statement

> I create a hidden version, choose a consistent snapshot timestamp, and record a gap-free per-shard log fence. Range workers scan at the snapshot and bulk-write sorted runs while replay workers concurrently apply committed changes. Every entry carries the base-row version, so duplicate and out-of-order scan and replay converge correctly. Leases and durable checkpoints provide recovery; shard-enforced token buckets and bounded queues protect foreground traffic. Once all ranges finish, replay frontiers cover a validation timestamp, and counts, range digests, structural checks, and samples pass, the coordinator drains through an activation timestamp and atomically flips the index public. Future transactions then maintain base and index together.

---

# 14. Interview pacing versus this walkthrough

| Stage | Time | Focus |
|---|---:|---|
| Clarification + requirements | 5 min | Online build, scale, correctness boundary, production protection |
| Core entities | 2 min | Definition, build, partition, fence, mutation, entry |
| Interfaces | 4–5 min | Create/status/control plus leases/checkpoints |
| High-level design | 10–13 min | Fence → scan + replay → validate → activate |
| Deep dives | 12–15 min | Snapshot/CDC race, backpressure, cutover |
| Wrap-up | 2–3 min | Requirements check and failure contract |

In the live interview, establish the visibility boundary, trace one row through snapshot and a concurrent update, explain why versions prevent resurrection, and spend depth where the interviewer shows interest.

## Public guidance referenced

- [Hello Interview: System Design Delivery Framework](https://www.hellointerview.com/learn/system-design/in-a-hurry/delivery)
- [Hello Interview: Data Modeling](https://www.hellointerview.com/learn/system-design/core-concepts/data-modeling)
- [Hello Interview: Database Indexing](https://www.hellointerview.com/learn/system-design/core-concepts/db-indexing)
- [Hello Interview: System Design Requirements Gathering](https://www.hellointerview.com/blog/system-design-requirements)

