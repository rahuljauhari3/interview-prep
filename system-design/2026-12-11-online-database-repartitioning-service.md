# Design an Online Database Repartitioning Service

**Difficulty:** Staff-level  
**Primary themes:** distributed databases, consistent hashing/range partitioning, change-data capture, queues, reliability, cutover consistency, caching, observability

> **Interview-time budget vs. this walkthrough:** In a 45–60 minute interview, spend roughly 5 minutes on requirements, 2 minutes on entities, 5 minutes on interfaces, 10–15 minutes on the baseline design, and 10–15 minutes on deep dives. This document is intentionally more detailed: it teaches the reasoning behind the concise version you would say aloud.

## Why this problem today

Recent repository walkthroughs covered progressive deployment, serverless inference, API metering, IP address management, traffic replay, bulk export, query governance, secondary-index building, and an LLM prefix cache. Today rotates toward a database infrastructure problem: changing ownership of live data while reads and writes continue.

The organization follows the public [Hello Interview delivery framework](https://www.hellointerview.com/learn/system-design/in-a-hurry/delivery): establish requirements, identify core entities, define the interface, build the simplest complete design one requirement at a time, then harden it in deep dives. Hello Interview also recommends adding entity fields when the components that need them appear and using API operations to drive the high-level design. The explanation below is original.

---

## Interviewer prompt

> Design a service that repartitions a large, live distributed key-value database. Operators should be able to split a hot shard, merge small shards, or move a key range to another storage node without taking the database offline. Reads and writes must remain correct throughout the migration.

## Targeted clarifying questions and assumed answers

**Candidate:** Are we designing the database itself or the orchestration layer that moves partitions between existing storage nodes?

**Interviewer:** Focus on the repartitioning control plane and the storage-node protocol it requires. Assume storage nodes already support versioned records, a write-ahead log, snapshots, and range reads.

**Candidate:** What partitioning scheme should I assume?

**Interviewer:** Use ordered key ranges. A partition owns a half-open range such as `[customer_1000, customer_2000)`. You may briefly compare consistent hashing.

**Candidate:** Must clients continue reading and writing during a move? What consistency do they expect?

**Interviewer:** Yes. Successful single-key reads and writes must be linearizable. No acknowledged write may be lost, and a key must not appear to move backward in time. Multi-key transactions are out of scope.

**Candidate:** How much data and traffic are we handling?

**Interviewer:** One logical database may hold 10 PB, 100,000 partitions, and 20 million operations per second globally. A partition is normally 100 GB but can reach 2 TB. A single move may face 100,000 writes per second.

**Candidate:** Is a brief pause allowed at cutover?

**Interviewer:** A sub-second write pause for the moving range is acceptable. Reads should remain available. A migration may take hours.

**Candidate:** Are nodes in one region?

**Interviewer:** Keep a database within one region and three availability zones. Cross-region disaster recovery exists but is outside the primary design.

**Candidate:** What operations and user experience matter?

**Interviewer:** Operators or an autoscaler create moves, observe progress, cancel before cutover, and retry safely. The system should limit migration impact on foreground traffic.

**Candidate:** Can we assume a consensus service for small metadata?

**Interviewer:** Yes. You may use a strongly consistent metadata store for partition maps and leases, but do not put bulk data through it.

**Candidate:** What is out of scope?

**Interviewer:** SQL query planning, multi-key transactions, changing the replication factor, cross-region moves, and selecting which ranges should move. The autoscaler may propose a plan; our service executes it safely.

**What I would say aloud:** “The core difficulty is not copying bytes; it is defining one authoritative owner at every instant while writes continue. I’ll make the partition map strongly consistent and keep bulk transfer off that path.”

---

## 1. Requirements (~5 minutes)

### Core functional requirements

1. **Create and execute a repartitioning job.** Move a range from source to destination, or split/merge ranges, while serving traffic.
2. **Preserve correct reads and writes through cutover.** Copy a consistent base, replicate changes that occur during the copy, and atomically publish the new owner.
3. **Operate jobs safely.** Show progress, throttle/cancel before cutover, retry after failures, and clean up old replicas only after safety checks.

Split and merge reduce to the same primitive. Splitting `[A, Z)` into `[A, M)` and `[M, Z)` creates a new metadata boundary and moves one child if needed. Merging adjacent ranges creates a combined boundary after both are colocated. I will design `MOVE_RANGE`; split and merge compile into one or more moves plus a metadata transaction.

### Quantified non-functional requirements

| Goal | Target | Design consequence |
|---|---:|---|
| Correctness | Linearizable single-key operations; zero lost acknowledged writes | One authoritative routing epoch; fenced old owners; ordered delta replay |
| Availability | 99.99% for foreground reads/writes | Migration is asynchronous; failures pause jobs rather than the database |
| Cutover | p99 write pause under 500 ms; reads remain available | Pre-copy nearly all data, drain a small delta tail, then perform a short fenced handoff |
| Migration load | At most 10% extra disk/network utilization per node by default | Token-bucket throttles and per-node concurrency limits |
| Control plane | 99.9% available; job status may lag by 5 seconds | Durable workflow state and at-least-once tasks; data serving continues if orchestration is down |

### Scale assumptions and decision-changing estimates

- 10 PB / 100,000 partitions = **100 GB average per partition**.
- Copying 100 GB at a deliberately capped 100 MB/s takes about **1,000 seconds, or 17 minutes**. A 2 TB outlier takes about **5.6 hours**. Therefore the API must be asynchronous and the workflow must survive restarts.
- At 100,000 writes/s and an average 500-byte log record, migration deltas arrive at **50 MB/s**. If snapshot copying gets only 100 MB/s and the source changes 50 MB/s, the destination catches up at 50 MB/s net. If writes rise to 120 MB/s, it can never catch up. We need admission control, adaptive bandwidth, or a final bounded write pause.
- If 1% of 100,000 partitions migrate concurrently, that is 1,000 jobs. At 100 MB/s each, unconstrained traffic would be 100 GB/s. Scheduling must consider source, destination, rack/AZ, and cluster budgets—not only job count.
- Partition metadata is small: even 100,000 entries at 500 bytes is roughly **50 MB** per database. It can live in a consensus-backed metadata store and be cached by routers.

### Scope and consistency/availability contract

For each key, successful operations are linearizable. A write returns success only after it is durable under the currently committed ownership epoch. During cutover, writes may receive a short retryable `UNAVAILABLE` or be queued by the source for less than 500 ms; they must never be acknowledged by two independent owners.

Reads remain available from the source until the destination is declared authoritative. Routers with stale metadata receive `MOVED` plus the newer epoch and retry. During a metadata-store outage, existing routing continues from cache, but new repartitioning cutovers stop. This deliberately favors foreground availability while refusing unsafe ownership changes.

**Out of scope:** automatic hot-range detection, cross-region relocation, multi-key transactions spanning partitions, arbitrary query indexes, storage-engine compaction, and replica-set membership changes.

**Dialogue**

**Interviewer:** Why require linearizability? Eventual consistency would make migration easier.

**Candidate:** It would, but the prompt says acknowledged writes cannot disappear or move backward. I’ll isolate the expensive coordination to the short ownership handoff. The hours-long copy stays asynchronous.

---

## 2. Core entities (~2 minutes)

At this stage, name the nouns without prematurely designing every column:

- **Database** — logical key space and policy limits.
- **Partition** — half-open key range, replica set, active owner, and routing epoch.
- **RepartitionJob** — desired range movement and durable workflow state.
- **TransferCheckpoint** — snapshot position, log position, copied bytes, and verification state.
- **RoutingMapVersion** — immutable view or version of partition ownership distributed to routers.
- **Node** — storage endpoint, capacity, health, and migration budgets.

**What I would say aloud:** “I’m keeping the entity list conceptual. I’ll introduce fields such as epochs, snapshot sequence numbers, and cleanup deadlines when the protocol needs them.”

---

## 3. API or system interface (~5 minutes)

These are authenticated operator APIs. The caller's `tenant_id`, roles, and user identity come from the verified access token; clients cannot choose another tenant in the body. Internal storage-node calls use mutual TLS identities.

### Create a move

```http
POST /v1/databases/db_42/repartition-jobs
Authorization: Bearer <operator-token>
Idempotency-Key: 01JG7Y...
Content-Type: application/json

{
  "operation": "MOVE_RANGE",
  "range": {"start": "customer_1000", "end": "customer_2000"},
  "source_partition_id": "p_17",
  "destination_node_id": "node_93",
  "max_bandwidth_mbps": 800,
  "max_foreground_impact_percent": 10
}
```

```json
{
  "job_id": "rj_8f2",
  "state": "PLANNED",
  "submitted_by": "user_731",
  "routing_epoch_at_plan": 8821,
  "status_url": "/v1/databases/db_42/repartition-jobs/rj_8f2"
}
```

The idempotency key prevents a client timeout from creating two moves. The service also rejects overlapping active jobs for the same range.

### Split a partition

```http
POST /v1/databases/db_42/repartition-jobs

{
  "operation": "SPLIT",
  "partition_id": "p_17",
  "split_key": "customer_1500",
  "destination_node_id": "node_93"
}
```

The response is the same job resource. Internally, the planner validates that `split_key` is inside the current range and produces a move plan for one child range.

### Read progress

```http
GET /v1/databases/db_42/repartition-jobs/rj_8f2
```

```json
{
  "job_id": "rj_8f2",
  "state": "CATCHING_UP",
  "range": {"start": "customer_1000", "end": "customer_2000"},
  "source": "node_12",
  "destination": "node_93",
  "snapshot_seq": 9182201,
  "applied_seq": 10483002,
  "source_head_seq": 10485110,
  "lag_records": 2108,
  "bytes_copied": 99732000000,
  "estimated_seconds_remaining": 14,
  "last_error": null
}
```

### Cancel safely

```http
POST /v1/databases/db_42/repartition-jobs/rj_8f2:cancel
```

```json
{"job_id":"rj_8f2","state":"CANCEL_REQUESTED"}
```

Cancellation is allowed through `CATCHING_UP`. Once the ownership transaction begins, the system must finish or roll forward; it must not casually roll back an externally visible epoch.

### Internal storage-node protocol

```protobuf
rpc BeginRangeSnapshot(BeginSnapshotRequest) returns (SnapshotHandle);
rpc StreamSnapshot(StreamSnapshotRequest) returns (stream SnapshotChunk);
rpc StreamRangeLog(StreamLogRequest) returns (stream LogRecord);
rpc PrepareOwnership(PrepareOwnershipRequest) returns (PrepareResult);
rpc ActivateOwnership(ActivateRequest) returns (ActivateResult);
rpc FenceRange(FenceRequest) returns (FenceResult);
```

Every mutation RPC carries `database_id`, `range`, `job_id`, `routing_epoch`, and `request_id`. Nodes persist the highest accepted epoch. Requests from lower epochs fail with `STALE_EPOCH`.

**What I would say aloud:** “The public API is job-oriented because moves take minutes to hours. The internal API is epoch-aware and idempotent because workflow steps will be retried.”

---

## 4. Data flow

This is a processing pipeline, so a short data flow helps orient the design:

1. Validate the range, capacity, placement rules, and absence of overlapping jobs.
2. Record an immutable plan tied to the current routing epoch.
3. Open a consistent source snapshot at sequence number `S` and retain the write-ahead log from `S+1`.
4. Stream snapshot chunks to a hidden destination replica with checksums and resumable offsets.
5. Stream and apply range-filtered log records in sequence order.
6. When lag is small, prepare destination, briefly fence source writes, drain through final sequence `F`, and verify destination has applied `F`.
7. Atomically publish destination ownership at epoch `E+1`.
8. Unfence traffic toward the new owner; stale routers learn `E+1` through push or `MOVED` responses.
9. Retain source data for a safety window, verify, then garbage-collect it.

---

## 5. High-level design (~10–15 minutes)

Following the delivery-framework principle of building one operation at a time, start with a single move and add only the components required for it.

```mermaid
flowchart TD
    O["Operator / Autoscaler"] --> A["Repartition API"]
    A --> M["Consensus Metadata Store"]
    A --> W["Durable Workflow Engine"]
    W --> S["Migration Scheduler"]
    S --> X["Source Storage Node"]
    S --> D["Destination Storage Node"]
    X -->|"snapshot + ordered deltas"| D
    M --> R["Request Routers"]
    R --> X
    R --> D
```

### Operation 1: create and validate a job

The Repartition API authenticates the operator, derives the tenant, and reads the current partition entry from the metadata store. Now introduce fields needed by planning:

```text
Partition {
  partition_id
  database_id
  range_start, range_end
  owner_node_id
  replica_node_ids[]
  routing_epoch
  state                 // ACTIVE, MOVING, RETIRING
  active_job_id?
}

RepartitionJob {
  job_id
  database_id
  operation
  range_start, range_end
  source_node_id, destination_node_id
  planned_epoch
  state
  idempotency_key
  created_by, created_at
  policy { bandwidth_limit, impact_limit }
}
```

In one metadata transaction, the API asserts:

- the source still owns the entire requested range at `planned_epoch`;
- destination placement and free-space constraints pass;
- no active job overlaps the range;
- `(tenant_id, idempotency_key)` is unique;
- the job is inserted and the partition references `active_job_id`.

The API returns immediately. A durable workflow engine polls or receives the committed job event. “Durable workflow” means the current step and its inputs survive process crashes; retries are normal, so every activity is idempotent.

### Operation 2: copy a stable base

The scheduler reserves bandwidth and one migration slot on both nodes. It asks the source to open a snapshot. The storage engine returns:

```text
SnapshotHandle {
  snapshot_id
  range_start, range_end
  snapshot_seq          // S
  manifest_hash
  chunk_count
  expires_at
}
```

The source pins the required data files and retains write-ahead-log records newer than `S`. Pinning prevents compaction from deleting bytes still needed by the migration.

Snapshot workers stream fixed-size chunks, for example 64 MiB. Each chunk has `chunk_index`, key bounds, byte length, and checksum. The destination writes chunks into a namespace hidden from normal reads: `(job_id, destination_partition_id)`. After fsync, it records the chunk receipt idempotently.

```text
TransferCheckpoint {
  job_id
  snapshot_id
  snapshot_seq
  completed_chunk_bitmap_uri
  bytes_copied
  applied_log_seq
  manifest_hash
  updated_at
}
```

The bitmap may live in object storage or a compact checkpoint table; repeatedly updating one database row for every 64 MiB chunk would create unnecessary contention.

**Request trace:** worker requests chunk 419 → source reads snapshot bytes → worker rate-limits and sends bytes → destination validates checksum, fsyncs, and returns an acknowledgement → workflow advances checkpoint. A retry of chunk 419 overwrites or verifies the same immutable chunk.

### Operation 3: capture concurrent writes

Copy-once is insufficient because users keep writing. The source's write-ahead log already orders durable mutations. A range-log streamer reads records after `snapshot_seq`, filters to the moving range, and sends them to the destination.

```text
LogRecord {
  source_partition_id
  seq_no
  key
  operation             // PUT or DELETE
  value_or_tombstone
  record_version
  checksum
}
```

The destination applies records strictly by `seq_no` after the snapshot is installed. It persists `applied_log_seq`. Duplicate records are ignored; a gap pauses application and requests retransmission. Tombstones must be copied because omitting a delete would resurrect old data.

The source publishes `source_head_seq`. Job progress is `source_head_seq - applied_log_seq`, plus remaining snapshot bytes. While the snapshot runs, log records can be spooled to durable object storage or a replicated queue if the destination cannot apply them yet. The write-ahead log remains the source of truth; the queue is transport, not authority.

### Operation 4: serve reads and writes during copying

Routers cache the partition map, keyed by `database_id`, with its version. During `SNAPSHOTTING` and `CATCHING_UP`, the committed owner remains the source. The destination is invisible to clients.

Each routed request includes the observed `routing_epoch`. The storage node checks it against its locally persisted minimum accepted epoch:

- equal/current epoch: serve;
- older epoch after cutover: return `MOVED(new_owner, new_epoch)` without executing;
- future epoch not yet installed: refresh metadata or return retryable failure.

This protects correctness even when a router cache is stale. Push invalidation improves latency, but epoch validation provides safety.

### Operation 5: cut over ownership

When lag is below a threshold—say, less than 100 ms of writes—the workflow starts the handoff:

1. `PrepareOwnership` makes the destination fsync all state and declare readiness for epoch `E+1`.
2. Acquire a short metadata-backed cutover lease for `(database, range, E)` so only one coordinator can advance it.
3. Ask the source to `FenceRange(E+1)`. It stops accepting new writes for the range after finishing earlier writes, then returns final sequence `F`.
4. Stream and apply records through `F`; destination proves `applied_log_seq >= F` and persists the prepared epoch.
5. Execute one consensus metadata transaction: if source, range, active job, and epoch are unchanged, set owner to destination and epoch to `E+1`; update split/merge boundaries if applicable.
6. Activate destination for `E+1`, notify routers, and mark the job `CUTOVER_COMMITTED`.

The metadata commit is the linearization point of ownership. Before it, source is authoritative; after it, destination is authoritative. The source's durable fence prevents it from accepting writes at the old epoch even if it misses the notification.

What about the gap between metadata commit and destination activation? The destination was already prepared with all data through `F`; activation is a local durable flag. Routers that arrive slightly early may get a retryable error for milliseconds, not stale success.

### Operation 6: cleanup and status

The job enters `VERIFYING`. Background workers compare counts, byte totals, and sampled or Merkle-tree hashes. The source retains old data for, say, 24 hours in `RETIRING` state. It never serves at the new epoch, but retention enables investigation and controlled repair.

After the safety window and verification, cleanup deletes the source range, releases snapshot/WAL pins, and clears `active_job_id`. Job events feed a status read model and metrics; status can lag without affecting correctness.

**Dialogue**

**Interviewer:** Why not dual-write to both nodes from the beginning?

**Candidate:** Dual-write makes every foreground write depend on the destination for hours and creates partial-success ambiguity. I prefer one authoritative write path plus an ordered durable log. I’ll use a very short fence only at handoff.

---

## 6. Deep dives (~10–15 minutes)

### Deep dive 1: snapshot plus ordered deltas without an endless catch-up

#### Where the baseline breaks

If the source writes faster than the destination can copy and apply, log lag grows forever. Long snapshots also pressure disk space because compaction and WAL deletion are pinned. A 2 TB hot partition could destabilize the node it is intended to relieve.

#### Plausible approaches

| Approach | Advantages | Problems |
|---|---|---|
| Stop all writes, copy, switch | Simple and easy to reason about | Hours of downtime; violates requirements |
| Synchronous dual-write during full copy | Destination stays current | Adds latency and availability dependency; ambiguous partial writes |
| Snapshot + WAL/CDC replay | One authoritative writer; background migration | Needs retention, ordering, gap recovery, and catch-up control |
| Storage-file shipping + logical tail | Fast bulk transfer plus precise deltas | Storage-engine-aware; manifest compatibility required |

#### Selection

Use storage-file snapshot shipping plus ordered WAL replay. It minimizes CPU compared with re-encoding every record and confines synchronous coordination to cutover.

#### Evolved design

The scheduler performs an admission estimate:

```text
net_catchup_rate = allocated_apply_rate - recent_range_write_rate
estimated_finish = snapshot_bytes / copy_rate
                   + initial_log_backlog / net_catchup_rate
```

Require positive headroom, perhaps `allocated_apply_rate >= 1.5 × p99 recent write rate`. If not, the scheduler can:

1. allocate more destination/network capacity;
2. split the range at the source first and move a colder subrange;
3. postpone until load declines;
4. as a last resort, schedule a bounded maintenance window.

Throttle with hierarchical token buckets: cluster → source node → destination node → job. Feed back foreground p99 latency, disk queue depth, compaction debt, and network utilization. If foreground p99 exceeds its target, reduce migration tokens within seconds.

For WAL retention, compute a safe truncation point as the minimum of normal replica acknowledgements and active migration checkpoints. Alert on retained bytes and maximum pin age. If a pin approaches its hard limit, pause new migrations and either accelerate or abort the offending job before cutover.

Use an at-least-once queue for chunk and log-transfer tasks. Exactly-once delivery is unnecessary; idempotent chunk IDs and monotonic log sequence application give exactly-once *effects*.

#### Failure modes and observability

- **Corrupt chunk:** checksum fails; retry from another source replica if available; quarantine repeated failures.
- **Missing log sequence:** stop apply, request the gap, never skip it.
- **WAL prematurely truncated:** job cannot prove completeness; abort before cutover and restart from a new snapshot.
- **Destination disk fills:** pause, release bandwidth, retain source authority, and alert.
- **Runaway compaction debt:** throttle migrations by node-level health budget.

Metrics: copy throughput, delta ingress/apply throughput, lag seconds and records, pinned WAL bytes, snapshot age, retry rate, checksum failures, and foreground latency impact.

**What I would say aloud:** “The arithmetic determines whether catch-up is even possible. I admit a job only when apply capacity exceeds the range’s write rate with headroom; otherwise no retry policy can make it converge.”

### Deep dive 2: linearizable cutover, stale routers, and split brain

#### Where the baseline breaks

Publishing a new routing map is not enough. Routers cache old maps; messages reorder; a coordinator can crash halfway; and a network-partitioned source may continue accepting writes. If both nodes believe they own the range, acknowledged writes diverge.

#### Plausible approaches

| Approach | Advantages | Problems |
|---|---|---|
| TTL-based cache expiry | Easy | No hard correctness bound; old owner can write until TTL expires |
| Broadcast invalidation | Fast in healthy case | Missed messages and partitions remain unsafe |
| Metadata lease only | Clear coordinator ownership | A paused old process can resume unless storage requests are fenced |
| Monotonic epochs + durable fencing | Safety independent of cache freshness | Requires every request/node to enforce epochs |

#### Selection

Use consensus-committed monotonic epochs and durable storage-node fencing. Cache invalidation is an optimization, not the correctness mechanism.

#### Cutover invariant

For range `R`, at most one node may successfully execute a client write at committed epoch `E`. Nodes persist `min_epoch[R]`. Once a source records `min_epoch = E+1`, it can never accept `E` again—even after restart.

The source fence must be replicated with its own local storage quorum before returning `F`. Destination readiness must also be replicated. The metadata compare-and-swap checks the old epoch and job ID, so two coordinators cannot both commit different destinations.

#### Crash matrix

| Crash point | Recovery |
|---|---|
| Before source fence | Metadata still says source; retry or cancel |
| After source fence, before metadata commit | Source remains owner but writes are paused; a new coordinator resumes using durable job state and either commits the prepared destination or safely removes the fence only after proving no commit occurred |
| After metadata commit, before activation acknowledgement | Roll forward: destination is prepared; retry activation. Never revert the epoch |
| After activation, before job status update | Reconcile from metadata; mark job committed idempotently |

The most delicate case is fenced source before metadata commit. Keep this window tiny and make recovery high priority. A watchdog reading the consensus record can resume the same handoff. It may un-fence the source only if the metadata epoch is still `E`, the destination was never committed, and a conditional abort record for that handoff is committed. Simpler implementations always roll forward once fencing starts.

Reads can continue from the source during the fence because it has the complete state through `F`. After metadata commit, stale-source reads are rejected on epoch validation. If product requirements allowed bounded-stale reads, the old replica could serve them explicitly, but that is outside our linearizable contract.

#### Router-cache strategy

Routers subscribe to partition-map changes and also use a 30-second TTL. A cache entry stores `(range, owner, epoch)`. On `MOVED`, the router performs singleflight refresh: concurrent misses for the same range share one metadata lookup, preventing a cache stampede at cutover. Metadata snapshots are versioned so routers never assemble half of one map and half of another.

Metrics: cutover pause duration, stale-epoch rejections, `MOVED` rate, map propagation p50/p99, fence-to-commit time, ownership invariant violations (must remain zero), and activation retries.

**What I would say aloud:** “Push invalidation makes migration fast, but epochs make it safe. Even a router isolated for an hour cannot convince the fenced source to execute an old-epoch write.”

### Deep dive 3: durable orchestration, retries, cancellation, and cleanup

#### Where the baseline breaks

A migration can run for hours. Processes restart, queues redeliver, operators cancel, nodes reboot, and status databases lag. A single in-memory state machine can orphan snapshots, leak WAL pins, or repeat unsafe transitions.

#### Plausible approaches

| Approach | Advantages | Problems |
|---|---|---|
| One coordinator process per job | Simple mental model | State loss and failover complexity |
| Database row plus cron polling | Familiar | Easy to create races and ad hoc retry semantics |
| Durable workflow engine | Persisted steps, timers, retries, compensation | Operational dependency; activities must still be idempotent |

#### Selection

Use a durable workflow engine backed by a transactional job store. The engine coordinates; the consensus metadata store remains the authority for ownership.

Model explicit states:

```mermaid
stateDiagram-v2
    [*] --> PLANNED
    PLANNED --> SNAPSHOTTING
    SNAPSHOTTING --> CATCHING_UP
    CATCHING_UP --> PREPARING
    PREPARING --> CUTOVER_COMMITTED
    CUTOVER_COMMITTED --> VERIFYING
    VERIFYING --> CLEANUP_WAIT
    CLEANUP_WAIT --> SUCCEEDED
    PLANNED --> CANCELLED
    SNAPSHOTTING --> CANCELLED
    CATCHING_UP --> CANCELLED
    PREPARING --> CUTOVER_COMMITTED: roll forward
```

Each activity uses `(job_id, step_name, attempt_generation)` and records durable results. The workflow never infers success merely from an RPC timeout; it queries node state. Node APIs answer `GetJobState(job_id)` with installed snapshot, applied sequence, and epoch.

Cancellation before `PREPARING` stops new tasks, deletes hidden destination data, releases pins, and clears the active job with a conditional metadata transaction. After preparation begins, cancellation becomes “stop after safe completion” because reverting ownership introduces more risk than finishing.

Reconciliation controllers periodically compare four views:

1. metadata ownership;
2. workflow state;
3. source job state and pins;
4. destination hidden/active ranges.

They repair derived state but never guess ownership. Examples: if metadata says epoch `E+1` on destination but workflow says `PREPARING`, mark it committed and continue verification; if a hidden range has no live job and is older than seven days, quarantine then delete it.

Apply backoff with jitter to transient retries, but not to correctness-critical roll-forward after a source fence. Use dead-letter queues only for operator visibility; a DLQ is not a terminal state for a fenced handoff.

Availability behavior:

- **Workflow engine down:** existing database traffic continues; no new progress or cutovers.
- **Metadata quorum unavailable:** cached routing continues; migrations may copy, but cannot start fencing or commit cutover.
- **Status store down:** APIs may report degraded status; ownership and data serving are unaffected.
- **One AZ lost:** consensus and storage quorums survive across the remaining AZs; migrations touching unhealthy replicas pause.

Audit every plan, policy override, fence, metadata transaction, cancellation, and cleanup with actor and correlation ID. Alert on jobs with no progress, long fences, orphan pins, and unexpected data-size divergence.

**What I would say aloud:** “The workflow state tells us what to try next; the partition map tells us who owns data. Keeping those authorities separate prevents an orchestration bug from inventing ownership.”

---

## 7. Final design, requirements check, follow-ups, and pitfalls

## Concise final design

The system uses a strongly consistent metadata plane for partition ranges and monotonically increasing routing epochs, plus a durable workflow plane for long-running jobs. A scheduler admits moves only when source, destination, and cluster resource budgets have headroom. The source opens a consistent snapshot at sequence `S`, pins required files/WAL, and streams checksummed chunks to a hidden destination range. Ordered WAL records after `S` keep the destination current.

At cutover, the destination prepares, the source durably fences old-epoch writes and returns final sequence `F`, and the destination applies through `F`. A conditional consensus transaction changes ownership to epoch `E+1`; the destination activates and routers refresh. Every storage request carries an epoch, so stale router caches cannot cause split brain. Old source data remains fenced for a verification window before idempotent cleanup.

Durable workflows, node-level job introspection, checkpoints, hierarchical throttles, reconciliation loops, and roll-forward recovery make multi-hour moves restartable without putting orchestration on the foreground request path.

```mermaid
flowchart TD
    C["Clients"] --> R["Epoch-aware Routers"]
    R --> N["Current Storage Owner"]
    A["Repartition API"] --> M["Consensus Partition Map"]
    A --> W["Durable Workflows"]
    W --> Q["Budgeted Transfer Workers"]
    Q --> N
    Q --> D["Prepared Destination"]
    M --> R
```

## Requirements check

| Requirement | How the design satisfies it |
|---|---|
| Move/split/merge live ranges | Common range-move primitive; split/merge compile into metadata-boundary changes and moves |
| Continue serving traffic | Source remains authoritative during pre-copy; migration is off the request path |
| Zero lost acknowledged writes | Snapshot at `S`, ordered deltas through `F`, durable fence, conditional epoch change |
| Linearizable single-key operations | One committed owner per epoch; stale requests rejected by storage nodes |
| Sub-second cutover | Copy nearly everything first; fence only to drain a small delta tail and commit metadata |
| Limit foreground impact | Admission control and hierarchical adaptive throttling |
| Safe retry/cancel | Durable idempotent workflow; cancel before prepare, roll forward afterward |
| Observable and repairable | Progress checkpoints, lag/impact metrics, audit log, invariant-driven reconciliation |

## Realistic interviewer follow-up questions with strong sample answers

### 1. Why ordered key ranges instead of consistent hashing?

**Strong answer:** “Ranges support scans and make hot-range splits natural. Consistent hashing simplifies random-key balancing but makes range scans and surgical hot-key isolation harder. If the workload were only point lookups, virtual nodes on a hash ring could reduce planner complexity. The transfer and epoch protocol would stay similar; the ownership unit would be token intervals rather than lexical ranges.”

### 2. Could you eliminate the write pause entirely?

**Strong answer:** “Yes, but at greater complexity. We could introduce a per-range forwarding epoch: after preparing the destination, the source synchronously forwards new writes and returns success only after the destination commits them, then change routing. That turns the source into a temporary proxy and must preserve ordering across retries. I chose a bounded pause because the prompt explicitly allows 500 ms and it avoids hours of dual-write semantics.”

### 3. What if one key is so hot that even a small range cannot catch up?

**Strong answer:** “A range split cannot divide a single key. Options are application-level key salting, a special single-key migration using short synchronous forwarding, or temporary admission control on that key. I would surface this as a planner diagnosis rather than silently running a job that cannot converge.”

### 4. How do you verify 2 TB without rereading all data twice?

**Strong answer:** “Build Merkle trees or per-block hashes while snapshot files are read and written. Compare roots, then descend only into mismatched subtrees. Also compare record counts, tombstone counts, and sampled reads. Full byte-for-byte verification can run asynchronously during the retention window.”

### 5. Why not store the full partition map in every client?

**Strong answer:** “At roughly 50 MB it is possible for routers, but not ideal for every application client, and updates would be harder to control. I would keep smart routing in a sidecar or gateway, distribute versioned snapshots plus deltas, and retain server-side `MOVED` handling. Very latency-sensitive trusted clients could embed the same routing library.”

### 6. What happens if the consensus metadata store is unavailable for ten minutes?

**Strong answer:** “Existing routers continue with cached epochs and storage nodes keep serving committed ownership. Stale routing is corrected by node responses where possible. We halt new plans and cutovers because we cannot safely establish a new owner. Copying may continue, but fencing is forbidden. This preserves data-plane availability while sacrificing control-plane progress.”

### 7. How would merge differ from move?

**Strong answer:** “First colocate adjacent partitions and ensure compatible replica placement. Prepare the combined destination state, then atomically replace both adjacent metadata entries with one entry at a new map version. The compare-and-swap verifies both old epochs and adjacency. Routers see either the two old entries or the one new entry, never an overlapping partial map.”

### 8. Can cleanup delete the wrong data after a later migration?

**Strong answer:** “Cleanup carries the original job ID, range, and retired epoch. The source deletes only if metadata proves it is not owner, the local fence is at least the new epoch, the retention deadline passed, and no newer job reused that hidden namespace. Cleanup is conditional and idempotent; a naked `delete range` command is unsafe.”

### 9. How do you prevent two overlapping moves?

**Strong answer:** “The planner checks overlap in the metadata transaction and marks the affected partition entries with `active_job_id`. If arbitrary subranges are allowed, the range index must support serializable overlap checks or we first materialize boundaries so jobs operate on whole partition IDs. The latter is simpler and preferable.”

### 10. What is the most important invariant to monitor?

**Strong answer:** “No two nodes may successfully execute writes for the same key range at the same committed epoch. I’d test it continuously with epoch-aware probes and audit fence/activation transitions. Lag and throughput are operational metrics; the ownership invariant is existential.”

## Common pitfalls

1. **Saying “copy then update routing” without handling concurrent writes.** A snapshot alone becomes stale immediately.
2. **Treating cache invalidation as the safety mechanism.** Notifications can be lost; storage nodes must enforce epochs.
3. **Claiming exactly-once message delivery.** Prefer at-least-once delivery with idempotent chunk writes and monotonic log application.
4. **Ignoring tombstones.** Missing deletes resurrects data at the destination.
5. **No convergence math.** If apply throughput is below write throughput, catch-up never finishes.
6. **Putting bulk bytes through the consensus store.** Consensus holds compact ownership metadata, not terabytes of data.
7. **Allowing arbitrary rollback after cutover.** Once an epoch is externally visible, roll forward; rollback is another explicit migration.
8. **Forgetting WAL and snapshot pin costs.** Long migrations can exhaust source disk even if transfer bandwidth looks safe.
9. **Using one global migration limit.** Resource contention is local; enforce source, destination, AZ, and cluster budgets.
10. **Making status state authoritative.** Job dashboards may lag; ownership comes only from consensus metadata.
11. **Deleting source data immediately.** Keep a fenced retention window and verify before cleanup.
12. **Overdesigning APIs while skipping the handoff protocol.** The difficult part is the ownership invariant and crash recovery.

## A polished 90-second closing summary

> “I designed repartitioning as an asynchronous, epoch-fenced workflow. A consensus-backed partition map is the sole ownership authority, while routers cache it for performance. For a move, the source opens a snapshot at sequence S and retains its log. Workers copy checksummed snapshot chunks to a hidden destination and replay ordered mutations after S. Admission control ensures apply capacity exceeds the range’s write rate, while hierarchical throttles protect foreground latency.
>
> “Once lag is small, the destination prepares, the source briefly and durably fences old-epoch writes, and returns final sequence F. After the destination applies through F, a conditional metadata transaction publishes the destination at epoch E+1. Storage nodes reject stale epochs, so missed cache invalidations cannot create split brain. The workflow then verifies data, keeps the old fenced copy for a safety window, and cleans it up idempotently.
>
> “The data plane keeps serving if orchestration or metadata reads are temporarily impaired; only migration progress and cutovers stop. Durable workflows, checkpoints, reconciliation, and explicit roll-forward rules cover crashes at every step.”

## Public guidance referenced

- [Hello Interview — System Design Delivery Framework](https://www.hellointerview.com/learn/system-design/in-a-hurry/delivery)
- [Hello Interview — API Design for System Design Interviews](https://www.hellointerview.com/learn/system-design/core-concepts/api-design)
- [Hello Interview — Data Modeling for System Design Interviews](https://www.hellointerview.com/learn/system-design/core-concepts/data-modeling)
- [Hello Interview — What Is Expected at Each Level](https://www.hellointerview.com/blog/the-system-design-interview-what-is-expected-at-each-level)
