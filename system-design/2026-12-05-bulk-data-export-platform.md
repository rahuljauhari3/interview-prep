# Design a Multi-Tenant Bulk Data Export Platform

**Difficulty:** Medium–Senior  
**Primary themes:** asynchronous pipelines, snapshot consistency, partitioning, queues, fairness, backpressure, object storage, resumability, and secure delivery

> **Interview time versus this walkthrough:** In a 45-minute interview, spend roughly 5 minutes on requirements, 2 minutes on core entities, 5 minutes on the interface, 10–15 minutes building one complete export path, and 10–15 minutes deepening the consistency, scaling, and reliability decisions. This educational version is intentionally longer. In the interview, state the invariant, trace the main operation, and let the interviewer select the deep dives.

This original walkthrough follows the public [Hello Interview delivery framework](https://www.hellointerview.com/learn/system-design/in-a-hurry/delivery): prioritize a few requirements, name core entities before designing the full schema, define the system contract, build a complete high-level design one operation at a time, and then harden the important non-functional requirements. Hello Interview’s guidance specifically recommends quantifying the most relevant non-functional requirements and postponing unnecessary complexity until the deep dives. Its [API guidance](https://www.hellointerview.com/learn/system-design/core-concepts/api-design) advises designing a reasonable contract and moving on, while its [data-modeling guidance](https://www.hellointerview.com/learn/system-design/core-concepts/data-modeling) recommends introducing only fields that matter to the design as the relevant components appear. The prompt, dialogue, estimates, architecture, and tradeoffs below are original.

---

## Interviewer prompt

> Design a bulk data export platform for a multi-tenant SaaS product. Customers should be able to request large exports of their own data with filters and a selected format, monitor progress, cancel an export, and securely download the completed files. Exports may span sharded databases and object-backed datasets. The exported records must represent a clearly defined, internally consistent snapshot even while the product continues receiving writes.

The system must handle small CSV exports as well as multi-terabyte compliance, analytics, and migration exports without allowing one customer to overload the source databases or monopolize worker capacity.

## Targeted clarifying questions and assumed interviewer answers

**Candidate:** “Which datasets are exportable?”  
**Interviewer:** “Start with a logical dataset such as orders. Its rows are distributed across tenant-sharded relational databases, and some records reference attachments in object storage. The platform should be extensible to other registered datasets.”

**Candidate:** “What does a consistent export mean?”  
**Interviewer:** “All relational rows must reflect one logical snapshot boundary. Rows created after that boundary are excluded. Updates committed before it are included. Referenced attachments must correspond to the exported row version. We do not require one transaction spanning every source system.”

**Candidate:** “Which formats and delivery methods are required?”  
**Interviewer:** “Support CSV and Parquet. Large exports are split into files and represented by a manifest. Customers download through short-lived signed URLs. Push to customer cloud storage is a possible follow-up, not a core requirement.”

**Candidate:** “Can customers run arbitrary SQL?”  
**Interviewer:** “No. They choose a registered dataset, an approved field projection, and bounded filters. The platform owns the query templates.”

**Candidate:** “What scale should we assume?”  
**Interviewer:** “Ten thousand tenants, 50,000 export jobs per day, 300 new jobs per second at peak, 20 PB of exported output per month, and individual jobs from a few kilobytes to 10 TB. A large tenant might request 100 TB across several jobs.”

**Candidate:** “What latency expectations apply?”  
**Interviewer:** “Creating a job should return in under 300 ms at p99 after durable acceptance. A 1 GB export should normally finish within 10 minutes, and a 1 TB export within 6 hours when the tenant has quota. Status reads should be under 200 ms at p99.”

**Candidate:** “What availability and durability do we need?”  
**Interviewer:** “The control-plane APIs should be 99.99% available. Once a job is accepted, it must survive worker and availability-zone failures. Completed manifests must not point to missing or partial files.”

**Candidate:** “Can duplicate rows or files occur?”  
**Interviewer:** “Retries are expected internally, but the published logical export must contain every selected row exactly once. Duplicate physical staging files are acceptable if they are never published and are later garbage-collected.”

**Candidate:** “How should fairness work?”  
**Interviewer:** “Tenants have weighted throughput quotas and concurrent-job limits. Spare capacity may be borrowed, but one large export cannot starve small jobs indefinitely. Source-database safety is more important than finishing exports quickly.”

**Candidate:** “What should happen if the schema changes during an export?”  
**Interviewer:** “The job uses the dataset schema version captured when it is planned. Incompatible schema changes must not corrupt an in-progress export.”

**Candidate:** “How long are results retained?”  
**Interviewer:** “Seven days by default, configurable to thirty days. Deletion and signed-URL revocation should respect tenant and compliance policy.”

**Candidate:** “What may I assume already exists?”  
**Interviewer:** “Authentication, source databases, object storage, a durable event log, and a key-management system exist. Design the export platform and its contracts with those systems.”

### Scope statement to say aloud

> “I’ll design the asynchronous path from an authenticated export request through snapshot capture, partition planning, parallel extraction, immutable file creation, manifest publication, status, cancellation, and secure download. I’ll exclude arbitrary SQL, customer-managed destination credentials, and the internal implementation of the source databases.”

---

# 1. Requirements (~5 minutes)

## 1.1 Core functional requirements

### FR1 — Create a versioned export job

An authenticated customer selects an approved dataset, field projection, filters, format, and retention. The system validates authorization and policy, durably accepts the job, captures the schema and snapshot contract, and returns a stable job ID.

### FR2 — Execute the export asynchronously and consistently

The platform plans non-overlapping partitions, reads every partition at the same logical snapshot boundary, converts records into deterministic output files, retries failures without publishing duplicates, and assembles one immutable manifest.

### FR3 — Observe, control, and retrieve the export

The customer can read or stream progress, cancel a nonterminal job, and download a completed manifest and files through short-lived authorized URLs. Expired or deleted exports must no longer be downloadable.

## 1.2 Secondary functions

- Administrative quotas and tenant suspension
- Audit history and compliance evidence
- Usage and cost reporting
- Export templates for recurring requests
- Push delivery to customer-owned object storage
- Customer notifications on completion or failure
- Support tooling to inspect stalled partitions

These matter in production, but the first architecture should make FR1–FR3 work end to end.

## 1.3 Quantified non-functional requirements

| Requirement | Target | Concrete consequence |
|---|---:|---|
| Job intake | 300 creates/s peak; 50,000/day | Durable asynchronous acceptance; intake must not wait for source scans |
| Output scale | 20 PB/month; up to 10 TB/job | Direct worker-to-object-store writes and multi-file manifests |
| Completion SLO | 1 GB < 10 min; 1 TB < 6 h when entitled | Parallel range extraction, adaptive partitioning, and straggler recovery |
| API latency | create p99 < 300 ms; status p99 < 200 ms | Compact metadata reads and cached progress summaries |
| Availability | 99.99% control plane | Multi-AZ stateless APIs and replicated job metadata/logs |
| Correctness | snapshot-consistent rows; exactly-once logical publication | Snapshot token, disjoint partition contract, deterministic file identity, atomic manifest commit |
| Source safety | export load capped at 10% of configured source capacity | Per-source admission control and feedback-based throttling |
| Durability | accepted jobs survive AZ/worker loss; published manifests never reference absent files | Durable task state, immutable objects, checksum verification, manifest-last publication |
| Fairness | weighted tenant throughput; small eligible job starts within 2 min | Hierarchical fair queues, per-tenant caps, and aging |
| Security | tenant isolation and auditable downloads | Auth-derived tenant, encryption, field policy, short-lived URLs, audit trail |

## 1.4 Scale estimates that change the design

### Average and peak output bandwidth

Twenty petabytes per 30-day month is:

\[
\frac{20 \times 10^{15}\text{ bytes}}{30 \times 24 \times 3600}
\approx 7.7\text{ GB/s average}
\]

At a 4× peak factor, design for roughly 31 GB/s of serialized output before replication or multipart overhead. This immediately rules out proxying export bytes through API servers. Workers must upload directly to object storage using multipart writes.

### One-terabyte completion target

To produce 1 TB within 6 hours:

\[
\frac{1\text{ TB}}{21{,}600\text{ s}} \approx 46\text{ MB/s}
\]

That rate is easy for object storage but may be unsafe for one source shard. If the job spans 32 source shards and each contributes about 1.5 MB/s, the target is reasonable. Therefore, parallelism should follow source-shard topology and per-source budgets—not simply launch hundreds of readers against one database.

### Task count

Suppose the planner targets 256 MiB of uncompressed source data per partition. A 10 TB job creates about:

\[
\frac{10 \times 1024\text{ GiB}}{0.25\text{ GiB}} \approx 40{,}960\text{ partitions}
\]

At 50,000 jobs/day, representing every task as a hot row repeatedly updated in one relational primary would create severe write amplification. We need partitioned task state, append-oriented events, and aggregated progress. Metadata remains authoritative, while high-frequency worker telemetry lives outside the main job row.

### Result file sizing

Files that are too small increase manifest size, object requests, and downstream query overhead. Files that are too large make retries expensive. Use approximately 256 MiB–1 GiB compressed files for Parquet and 256 MiB–512 MiB for CSV, adjusted for customer tooling. A 10 TB export with 512 MiB files has about 20,000 file entries, which is manageable in a paginated or sharded manifest.

### Status-read amplification

If 20,000 active jobs are polled every 5 seconds, that is 4,000 status reads/s. Recomputing progress from tens of thousands of partition rows per read is wasteful. Maintain a versioned per-job progress summary updated from task events, and cache it briefly.

## 1.5 Consistency and availability contract

### Strong consistency where correctness depends on it

- One job creation wins per `(tenant_id, idempotency_key)`.
- A job binds immutably to one dataset schema version and snapshot descriptor.
- Partition ranges for a plan version are non-overlapping and cover the selected keyspace exactly once.
- A partition attempt publishes at most one canonical file-set reference.
- A job becomes `SUCCEEDED` only when one immutable manifest containing verified canonical files is committed.
- Cancellation and terminal publication use conditional state transitions.

### Eventual consistency where acceptable

- Progress percentage may lag by several seconds.
- Queue-position and completion-time estimates are advisory.
- Usage dashboards and cost reports may lag minutes.
- Search over historical jobs may lag.
- Object deletion after expiry may take a bounded cleanup window, while access is revoked immediately in metadata.

### Availability choice

Job creation and status should remain available across ordinary instance and AZ failures. If the platform cannot obtain a valid source snapshot or cannot prove ownership of a partition, it pauses work rather than exporting an inconsistent or duplicated result. During a regional partition, already leased tasks may finish staging immutable files, but a new region must fence old planning authority before it can publish canonical partition results or the final manifest.

### What to say aloud

> “I’ll be highly available for accepting intent and reading status, but conservative for snapshot creation and publication. Staging work may be repeated, yet only one fenced partition result and one atomic final manifest become authoritative.”

---

# 2. Core entities (~2 minutes)

Start with the nouns, not a complete schema.

| Entity | Purpose |
|---|---|
| `ExportJob` | Customer-visible request and lifecycle |
| `DatasetDefinition` | Approved fields, filters, source adapters, schema versions, and policy |
| `SnapshotDescriptor` | Immutable boundary used by every partition |
| `ExportPlan` | Versioned set of partitions and output rules |
| `ExportPartition` | One disjoint unit of extraction work |
| `PartitionAttempt` | One leased execution of a partition with a fence token |
| `OutputObject` | Immutable staged or canonical file metadata |
| `ExportManifest` | Published list of files, schema, counts, checksums, and snapshot information |
| `TenantExportPolicy` | Quotas, field permissions, retention, and priority weight |

Relationships:

- one job references one dataset and schema version;
- one job owns one active plan version;
- one plan contains many disjoint partitions;
- a partition may have several attempts but only one canonical result;
- one successful job references one immutable manifest;
- a manifest references canonical output objects, never arbitrary staging prefixes.

### What to say aloud

> “I’m separating a partition from an attempt. That distinction lets workers retry and leave duplicate staging files while the control plane still chooses exactly one canonical result for each partition.”

---

# 3. API and system interface (~5 minutes)

Use REST externally and gRPC internally. The gateway derives `tenant_id`, principal identity, roles, residency, and policy scope from authentication. A caller never supplies a trusted tenant identifier in the request body.

## 3.1 Create an export — FR1

```http
POST /v1/exports
Authorization: Bearer <tenant-token>
Idempotency-Key: 01JE2D9K...
Content-Type: application/json

{
  "dataset": "orders",
  "fields": ["order_id", "created_at", "status", "total", "attachment"],
  "filter": {
    "created_at_gte": "2026-01-01T00:00:00Z",
    "created_at_lt": "2026-12-01T00:00:00Z",
    "status_in": ["PAID", "REFUNDED"]
  },
  "format": "PARQUET",
  "compression": "ZSTD",
  "include_attachments": true,
  "retention_days": 7
}
```

The server derives:

```text
tenant_id = auth.claims.tenant_id
principal_id = auth.subject
roles = auth.claims.roles
residency_region = tenant_export_policy.region
```

```http
HTTP/1.1 202 Accepted

{
  "export_id": "exp_8B3M",
  "state": "ACCEPTED",
  "state_version": 1,
  "created_at": "2026-12-05T07:04:13Z",
  "status_url": "/v1/exports/exp_8B3M"
}
```

The idempotency scope is `(tenant_id, idempotency_key)`. The service stores a canonical request hash. The same key and request return the original job; the same key with different fields or filters returns `409 Conflict`.

## 3.2 Read status — FR3

```http
GET /v1/exports/exp_8B3M
Authorization: Bearer <tenant-token>
```

```json
{
  "export_id": "exp_8B3M",
  "state": "RUNNING",
  "state_version": 9,
  "dataset": "orders",
  "schema_version": 42,
  "snapshot": {
    "logical_time": "2026-12-05T07:04:15.184Z",
    "descriptor_version": 1
  },
  "progress": {
    "partitions_total": 384,
    "partitions_completed": 241,
    "rows_exported": 182031004,
    "bytes_written": 73400320000,
    "percent_estimate": 62.8
  },
  "observed_at": "2026-12-05T07:09:34Z"
}
```

`percent_estimate` is explicitly advisory. Uneven partitions mean completed-count percentage is not exact.

## 3.3 Stream state transitions

```http
GET /v1/exports/exp_8B3M/events?after_version=9
Accept: text/event-stream
```

Server-sent events carry durable lifecycle transitions and coarse progress checkpoints. The client reconnects using `after_version`; polling remains supported.

## 3.4 Cancel — FR3

```http
POST /v1/exports/exp_8B3M:cancel
Authorization: Bearer <tenant-token>
Idempotency-Key: 01JE2F...

{"reason": "NO_LONGER_NEEDED"}
```

```json
{
  "export_id": "exp_8B3M",
  "state": "CANCEL_REQUESTED",
  "state_version": 12
}
```

Cancellation is asynchronous. The platform stops issuing new partition leases and asks active workers to stop at safe boundaries. The job becomes `CANCELLED` after active leases are resolved. If the manifest committed first, `SUCCEEDED` may win.

## 3.5 Retrieve the manifest

```http
GET /v1/exports/exp_8B3M/manifest?cursor=<opaque>&limit=500
Authorization: Bearer <tenant-token>
```

```json
{
  "export_id": "exp_8B3M",
  "manifest_version": 1,
  "format": "PARQUET",
  "schema_version": 42,
  "snapshot_logical_time": "2026-12-05T07:04:15.184Z",
  "row_count": 291883204,
  "total_bytes": 118111600640,
  "files": [
    {
      "file_id": "file_00192",
      "rows": 1004201,
      "bytes": 481296381,
      "sha256": "9d1f...",
      "download_url": "https://objects.example/signed/..."
    }
  ],
  "next_cursor": "...",
  "expires_at": "2026-12-12T07:20:11Z"
}
```

Manifest pagination avoids returning tens of thousands of entries at once. URLs are minted only after an authorization check and expire quickly—perhaps in 15 minutes—even if the export retention is seven days.

## 3.6 Internal task protocol

```protobuf
message RunPartition {
  string export_id = 1;
  uint64 plan_version = 2;
  string partition_id = 3;
  uint64 attempt_fence = 4;
  string lease_id = 5;
  int64 lease_deadline_ms = 6;
  SnapshotDescriptor snapshot = 7;
  SourceRange range = 8;
  OutputSpec output = 9;
}
```

Every completion echoes `plan_version`, `partition_id`, `attempt_fence`, and `lease_id`. A delayed attempt from an older plan cannot become canonical.

### What to say aloud

> “The public contract is intentionally small: create, status, cancel, and manifest. Correctness lives in the idempotency key, immutable schema and snapshot versions, and the fenced internal partition interface.”

---

# 4. Data flow

This is a processing pipeline, so an explicit data flow improves the discussion.

```mermaid
flowchart TD
    A["Authenticated export request"] --> B["Durable job + outbox"]
    B --> C["Schema and snapshot capture"]
    C --> D["Partition planner"]
    D --> E["Tenant/source fair queues"]
    E --> F["Extraction workers"]
    F --> G["Immutable staged files"]
    G --> H["Partition result commit"]
    H --> I["Manifest verification + publish"]
    I --> J["Authorized download"]
```

---

# 5. High-level design (~10–15 minutes)

Build the simplest complete system one operation at a time.

## 5.1 Compact architecture

```mermaid
flowchart TD
    C["Customer clients"] --> G["API gateway"]
    G --> J["Export job service"]
    J --> M[("Job metadata DB")]
    J --> L[("Durable event log")]
    L --> P["Snapshot + planning service"]
    P --> Q["Hierarchical task queues"]
    Q --> W["Extraction worker pools"]
    W --> S[("Source shards")]
    W --> O[("Object storage")]
    W --> T["Task event stream"]
    T --> A["Progress + manifest service"]
    A --> M
```

The metadata DB is sharded primarily by tenant and job ID. Task queues are partitioned by source region and source group because source safety limits are local. Workers run in the data-residency region and write directly to object storage.

## 5.2 Operation 1: durably accept the request

### Synchronous components

- Gateway authenticates, applies request-rate limits, and rejects oversized requests.
- Job service loads the tenant policy and dataset definition.
- It validates approved fields, filter syntax, format, retention, and residency.
- It canonicalizes the request and checks idempotency.

### Relevant fields introduced here

```text
ExportJob(
  export_id, tenant_id, principal_id,
  dataset_id, requested_fields, filter_ref,
  format, compression, include_attachments,
  retention_days, idempotency_key, request_hash,
  state, state_version, policy_version,
  created_at, expires_at
)

UNIQUE(tenant_id, idempotency_key)
INDEX(tenant_id, created_at DESC)
```

In one transaction, the service inserts `ExportJob(state=ACCEPTED)` and an outbox event. The response is returned only after commit. An outbox relay publishes the event to the durable log; duplicate publication is expected and deduplicated by `(export_id, state_version)`.

Do not contact every source shard on the create path. Doing so would turn one slow database into an API outage.

## 5.3 Operation 2: freeze schema and capture a logical snapshot

The planning service resolves a `DatasetDefinition`:

```text
DatasetDefinition(
  dataset_id, schema_version,
  allowed_fields, field_types,
  allowed_filter_operators,
  source_adapter_version,
  attachment_version_rule,
  compatibility_state
)
```

It selects one immutable schema version and captures a `SnapshotDescriptor`.

For the baseline, assume each relational source supports a change-log position or commit timestamp and time-travel reads. The coordinator chooses logical time `T`, then obtains a per-shard read token at or after `T` that can reproduce the state as of `T`:

```text
SnapshotDescriptor(
  snapshot_id, logical_time,
  source_tokens_by_shard,
  object_version_rule,
  schema_version,
  created_at, expires_at
)
```

If one shard cannot produce a compatible token, snapshot capture fails or retries; the platform does not silently mix times.

State trace:

```mermaid
stateDiagram-v2
    [*] --> ACCEPTED
    ACCEPTED --> SNAPSHOTTING
    SNAPSHOTTING --> PLANNING
    SNAPSHOTTING --> FAILED
    PLANNING --> QUEUED
    QUEUED --> RUNNING
    RUNNING --> FINALIZING
    FINALIZING --> SUCCEEDED
    RUNNING --> CANCEL_REQUESTED
    CANCEL_REQUESTED --> CANCELLED
```

Each transition is a compare-and-set on `(export_id, state_version, expected_state)`.

## 5.4 Operation 3: create a disjoint partition plan

The planner queries compact shard statistics—not full data—to produce ranges.

For a primary key such as `(tenant_id, order_id)`, a partition is a half-open interval:

```text
[start_key, end_key)
```

Half-open ranges compose without gaps or overlap. The planner records:

```text
ExportPlan(
  export_id, plan_version, snapshot_id,
  schema_version, target_file_bytes,
  partition_count, plan_digest,
  state, created_at
)

ExportPartition(
  export_id, plan_version, partition_id,
  source_shard_id, start_key, end_key,
  estimated_rows, estimated_bytes,
  state, canonical_attempt_fence
)
```

The plan validator sorts ranges per source shard and proves:

1. the first range begins at the selected lower bound;
2. every range ends where the next begins;
3. the last reaches the selected upper bound;
4. no partition crosses an unsupported source boundary;
5. the plan digest is stable.

Only a validated plan becomes active.

## 5.5 Operation 4: enqueue fairly and admit against source budgets

The queue is hierarchical:

1. **Region/source group:** work stays near data and respects database capacity.
2. **Tenant:** weighted fair scheduling and concurrent-job limits.
3. **Job:** round-robin or weighted by priority, with small-job aging.
4. **Partition:** choose a task that fits the current source budget.

Do not put every partition into one global FIFO. A 40,000-partition job would sit ahead of thousands of small exports.

The admission controller tracks per source:

```text
SourceBudget = {
  max_read_connections,
  max_export_qps,
  max_scan_bytes_per_second,
  max_cpu_share,
  current_replica_lag_limit
}
```

It also tracks tenant tokens for bytes/s, concurrent tasks, and queued estimated bytes. A task is leased only when both tenant and source budgets permit it.

## 5.6 Operation 5: extract one partition

The worker receives a fenced lease and performs:

1. Validate current plan version, attempt fence, lease deadline, and dataset adapter version.
2. Open a read-only source session using the partition’s snapshot token.
3. Query the half-open key range with approved projections and filters.
4. Stream rows through a bounded-memory encoder.
5. Resolve attachment references using the row-version rule.
6. Upload output with multipart object writes.
7. Finalize the object, compute checksums, row count, min/max keys, and schema fingerprint.
8. Submit a partition-completion proposal.

Rows are streamed; the worker never loads a 256 MiB partition fully into memory. For Parquet, it builds bounded row groups. For CSV, it handles quoting, escaping, encoding, and deterministic column order.

### Attempt and object fields

```text
PartitionAttempt(
  export_id, plan_version, partition_id,
  attempt_fence, lease_id, worker_id,
  lease_deadline, state,
  rows_read, bytes_read, bytes_written,
  heartbeat_at, error_code
)

OutputObject(
  object_id, export_id, plan_version,
  partition_id, attempt_fence,
  storage_key, size_bytes, row_count,
  sha256, schema_fingerprint,
  min_key, max_key, state
)
```

Staging keys include all identity dimensions:

```text
staging/{tenant}/{export_id}/{plan_version}/
        {partition_id}/{attempt_fence}/{file_sequence}
```

## 5.7 Operation 6: commit one canonical partition result

The worker’s completion is a proposal, not immediate publication. The control plane conditionally commits it:

```text
IF job is RUNNING
AND active plan_version matches
AND partition is not yet canonical
AND attempt_fence is current
AND every object HEAD/checksum verification succeeds
THEN set partition.canonical_attempt_fence = attempt_fence
     attach canonical object IDs
     mark partition COMPLETED
     release lease and capacity
```

If the transaction loses a race, the worker’s files remain noncanonical staging objects. A sweeper deletes them later. This is how the system tolerates at-least-once task execution while preserving exactly-once logical partition output.

## 5.8 Operation 7: finalize and publish the export

When all planned partitions are canonical, the finalizer:

1. Loads the active plan and every canonical partition result.
2. Verifies partition coverage and plan digest.
3. Verifies every canonical object exists, is finalized, and matches recorded size/checksum.
4. Sums row counts and bytes.
5. Creates immutable manifest pages plus a root manifest.
6. Conditionally changes the job from `FINALIZING` to `SUCCEEDED` and attaches `manifest_id`.
7. Emits a completion event.

The manifest is published last. Therefore, clients never observe a “successful” export whose files are still being uploaded.

```text
ExportManifest(
  manifest_id, export_id, plan_version,
  snapshot_id, schema_version,
  root_object_key, manifest_digest,
  file_count, row_count, total_bytes,
  published_at, expires_at
)
```

## 5.9 Operation 8: status, download, cancellation, and expiry

### Status

Task events update a compact `JobProgress` projection:

```text
JobProgress(
  export_id, projection_version,
  total_partitions, completed_partitions,
  rows_written, bytes_written,
  active_tasks, failed_attempts,
  observed_at
)
```

The status API reads the job row plus this summary. A short cache—perhaps 2 seconds—absorbs polling. Cache entries are keyed by `(export_id, state_version, projection_version)` so terminal transitions are not hidden by TTL alone.

### Download

The manifest service reauthorizes the caller, checks job state and expiry, then mints short-lived URLs. The object bucket is private; possessing an old application URL is insufficient after expiry.

### Cancellation

`CANCEL_REQUESTED` blocks new leases. Workers receive a cancel signal and stop between pages, row groups, or multipart chunks. Completed canonical partitions can remain until cleanup, but no manifest is published. Once active leases resolve, the job becomes `CANCELLED`.

### Expiry

At `expires_at`, metadata first changes to `EXPIRED`, immediately blocking new URLs. An asynchronous lifecycle process deletes manifests and files. Deletion is idempotent and reconciled because object-store notifications can be delayed or duplicated.

## 5.10 Baseline limitations

The design works end to end. Three areas now deserve deeper treatment:

1. obtaining a useful snapshot across heterogeneous and sharded sources;
2. scaling parallel work without stragglers, unfairness, or source overload;
3. making retries, publication, cancellation, and cleanup reliable under failures.

---

# 6. Deep dives (~10–15 minutes)

## Deep dive 1: snapshot consistency across sharded and heterogeneous sources

### Where the baseline breaks

“Read everything at timestamp T” sounds simple but source systems differ:

- one database may support MVCC time-travel reads;
- another exposes only a change-log position;
- long-lived snapshots may prevent garbage collection and increase storage pressure;
- relational rows can reference object versions that are overwritten or deleted;
- a schema migration may run after the export starts;
- clocks across shards are not perfectly synchronized.

If each worker starts a normal read transaction when it happens to run, a six-hour job mixes many database moments. Rows can be missed or duplicated when records move between filter states.

### Plausible approaches

| Approach | Strength | Weakness |
|---|---|---|
| One long distributed transaction | Simple conceptual snapshot | Impractical for hours; locks/GC pressure; broad blast radius |
| Independent per-shard snapshots | Scales well | No shared logical boundary unless coordinated |
| Export from a replicated analytical copy | Protects primary; supports time travel | Replication lag and extra infrastructure |
| Baseline scan plus change-log correction | Works without long snapshots | Complex merge and dedup semantics |
| Materialize a frozen export dataset first | Strong isolation | Doubles I/O/storage and increases start latency |

### Selected design

Use a source-adapter contract with two supported modes:

1. **Time-travel mode:** the source can read “as of logical time T.”
2. **Baseline-plus-log mode:** record a per-shard log barrier, scan a stable baseline, then reconcile changes up to the barrier.

Prefer exporting from change-fed analytical replicas rather than OLTP primaries. The snapshot coordinator chooses a logical boundary and records a token for each shard. The descriptor is immutable and auditable.

### Time-travel mode

The coordinator:

1. obtains the latest safe timestamp available on every required shard;
2. chooses `T = min(safe_timestamp_i)`;
3. asks each shard to pin or guarantee retention for `T` until a deadline;
4. records signed shard tokens binding source identity, timestamp, and schema generation;
5. verifies the whole set before planning.

Choosing the minimum safe timestamp avoids asking a lagging replica to serve a future version it does not yet have.

### Baseline-plus-log mode

For a source without time travel:

1. Record change-log barrier `B`.
2. Perform a baseline scan with stable primary-key pagination.
3. Read changes from the scan’s starting position through `B`.
4. Merge by primary key and source version.
5. Evaluate the export filter against the final version at `B`.

This merge handles a row that changed from “PAID” to “REFUNDED” during the scan. It is more complicated and requires retention of source log positions. If the log gap is unavailable, fail and recapture; do not produce an ambiguous export.

### Attachment consistency

Rows should not store only a mutable object path. They need a versioned reference such as `(object_id, version_id, digest)`. The dataset adapter exports that exact version. If the referenced version is already unavailable:

- fail the partition for strict compliance exports; or
- emit a documented missing-attachment record only when the job policy explicitly allows it.

Silently reading “latest” can attach the wrong file to an old row version.

### Schema evolution

The job binds to `schema_version = 42` and an adapter version capable of decoding it. Use compatibility rules:

- additive nullable field: old job continues with its captured projection;
- renamed or removed field: retain a compatibility view until active snapshots expire;
- type change: version the field or provide a deterministic converter;
- destructive migration: blocked until no active job requires the old representation, or served from the analytical copy.

The export header and Parquet schema come from the captured version, not whatever the catalog says when a late partition runs.

### Snapshot lifetime and pressure

Do not pin OLTP history indefinitely. Define:

- maximum snapshot lifetime;
- renewal rules for safe replicas;
- per-source number of active snapshots;
- storage/GC pressure thresholds;
- job failure or replan behavior when retention cannot be guaranteed.

For very large jobs, an analytical replica with long retention is the right architecture. A control-plane trick cannot make a six-hour snapshot free on a write-heavy primary.

### Observability

- snapshot acquisition latency and failure reason;
- minimum safe-time lag by shard;
- pinned-history bytes and oldest active snapshot;
- change-log retention headroom;
- schema versions referenced by active jobs;
- missing attachment versions;
- rows corrected by log reconciliation.

### What to say aloud

> “I won’t equate a wall-clock timestamp with a valid distributed snapshot. I’ll use source-specific snapshot tokens under one immutable descriptor. Time-travel replicas are the preferred path; otherwise I’ll scan a baseline and reconcile the change log to a recorded barrier. Attachments and schema are versioned too, so the snapshot contract covers more than database rows.”

## Deep dive 2: partition sizing, stragglers, fairness, and backpressure

### Where the baseline breaks

Static 256 MiB partitions are only an estimate. Data may be skewed:

- one key range contains millions of large rows;
- compression ratios vary;
- attachment sizes dominate some partitions;
- a shard is hot or a replica is lagging;
- one 10 TB job fills the queue with 40,000 tasks;
- fast retries amplify source load during an outage.

More workers do not always mean more throughput. Once the source saturates, extra readers increase latency and replication lag while total progress falls.

### Plausible partitioning approaches

| Approach | Strength | Weakness |
|---|---|---|
| Fixed row count | Simple pagination | Row sizes vary dramatically |
| Hash buckets | Even distribution for uniform hashes | Loses locality and complicates ordered coverage |
| Primary-key ranges from statistics | Local, resumable, index-friendly | Statistics may be stale or skewed |
| Dynamic work stealing | Handles stragglers | Splitting ownership safely is harder |
| Source-native partitions | Respects physical layout | Partitions may be too large or uneven |

### Selected design

Start with source-native shard boundaries and histogram-informed primary-key ranges. Target a processing-time window—say 1–5 minutes—not only a byte size. Allow **safe dynamic splitting** of an unstarted suffix.

If worker W owns `[a, z)` and reaches key `m`, it may checkpoint `[a, m)` and propose that the remaining `[m, z)` be replaced by two new ranges. The control plane commits a new plan fragment only after fencing the old range lease. Never let old and new tasks both claim the same suffix.

### Straggler handling

Use several mechanisms in order:

1. Detect partitions whose runtime exceeds a percentile of similar work.
2. Ask the worker for a durable key checkpoint.
3. Split the unprocessed suffix when the source supports stable pagination.
4. Speculatively execute a duplicate only for a small number of severe stragglers and only when source headroom exists.
5. Accept the first valid fenced result and discard the loser’s staging files.

Speculation trades additional source load for latency, so it must not activate during source distress.

### Hierarchical fairness

A single FIFO is unfair, and strict shortest-job-first can starve large exports. Use weighted deficit round robin at the tenant level:

- each tenant accumulates byte credits proportional to its weight;
- dispatching a partition spends estimated bytes;
- unused credits are capped so an idle tenant cannot later burst without bound;
- actual bytes correct the estimate after completion.

Within a tenant:

- allow several active jobs but cap concurrency;
- round-robin jobs to prevent one job from consuming all slots;
- age waiting jobs;
- reserve a small lane for genuinely small jobs.

Spare capacity is borrowable. When an entitled tenant becomes active, borrowers stop receiving new leases; already-running short tasks drain.

### Per-source backpressure

Source agents emit health signals:

- CPU and I/O utilization;
- query latency;
- active export connections;
- replica lag;
- buffer-cache hit rate;
- snapshot-history pressure.

The admission controller reserves estimated scan bandwidth when issuing a lease. It then adjusts a source multiplier using conservative feedback:

- overload: reduce quickly;
- healthy sustained window: increase slowly;
- stale telemetry: derate;
- missing telemetry: stop new large tasks.

Never interpret absent metrics as an idle source.

### Retry storms

When a source fails, immediate retries from thousands of partitions make recovery worse.

- Exponential backoff with full jitter
- Source-scoped circuit breaker
- Retry budget per source and tenant
- Maximum attempts before `NEEDS_ATTENTION` or job failure
- Separate transient, permanent, and policy errors
- Do not hold worker threads while waiting for backoff

### Queue storage

Do not materialize all future task messages in a broker with no authoritative state. Store the plan and task states durably; enqueue compact task references. The scheduler can regenerate missing queue entries from partitions in `READY` state. Broker delivery is at least once, while the task lease and attempt fence determine authority.

### Progress estimation

Partition count is misleading. Estimate weighted progress:

\[
progress = \frac{\sum completed\_estimated\_bytes + active\_checkpoint\_bytes}
{\sum planned\_estimated\_bytes}
\]

Correct the denominator as actual sizes arrive, but avoid showing progress moving backward without explanation. One option is to expose bytes completed and an explicitly approximate percentage.

### Observability

- queue delay by tenant, source, job size, and reason;
- source utilization and export share;
- estimated versus actual bytes/time;
- partition runtime distribution and straggler rate;
- dynamic splits and speculative attempts;
- weighted tenant throughput and starvation age;
- retry rate, circuit state, and error taxonomy;
- worker CPU, memory, upload throughput, and spill.

### What to say aloud

> “I’ll partition along source topology and indexed key ranges, but size for bounded processing time and allow fenced suffix splitting. Scheduling is hierarchical: source safety first, weighted tenant fairness second, then job aging. Retries consume a budget and obey source circuit breakers so an outage does not turn into a retry storm.”

## Deep dive 3: retries, exactly-once logical output, cancellation, and secure cleanup

### Where the baseline breaks

Failures can occur at every boundary:

- a worker uploads a file and crashes before reporting it;
- completion commits but the acknowledgement is lost;
- a lease expires while a slow worker is still running;
- a finalizer sees most but not all recently written objects;
- cancellation races with the last partition and manifest publication;
- object deletion succeeds but metadata cleanup fails, or vice versa;
- an old signed URL remains in browser history after a job expires.

Trying to make every operation physically exactly once is unrealistic. Design idempotent stages and one authoritative publication point instead.

### Attempt leasing and fencing

Each partition has a monotonically increasing `attempt_fence`. A task lease includes:

```text
(export_id, plan_version, partition_id,
 attempt_fence, lease_id, lease_deadline)
```

Only the control plane may increment the fence. Completion is valid only if every value matches current state. A paused worker that resumes after lease expiry can finish an upload, but it cannot make that upload canonical.

### Deterministic file identity

For retry-friendly output, a file’s logical identity includes:

```text
(export_id, plan_version, partition_id,
 schema_fingerprint, file_sequence,
 min_key, max_key)
```

The physical staging key also includes `attempt_fence`. This prevents concurrent attempts from overwriting each other. After a partition result wins, the manifest references the winning immutable keys directly; a copy/rename is optional and not required for correctness.

### Multipart upload failures

- Persist upload ID in attempt state or let the worker abort on restart.
- Each part has a checksum.
- Finalize only after every part is acknowledged.
- A sweeper aborts old multipart sessions.
- Object-store lifecycle rules delete abandoned staging prefixes after a grace period.

Lifecycle rules are a safety net, not the only cleanup mechanism, because they provide weak visibility into job semantics.

### Manifest-last atomicity

The final success transaction is small:

```text
IF job.state = FINALIZING
AND job.state_version = v
AND active_plan = p
AND completed_partitions = planned_partitions
THEN attach manifest_id
     set job.state = SUCCEEDED
     increment state_version
     emit ExportSucceeded outbox event
```

Manifest pages and the root object are immutable and written before this transaction. Clients can access them only after the metadata commit. A duplicate finalizer finds the already attached manifest and returns success idempotently.

### What if object storage is only eventually list-consistent?

Do not discover files by listing a prefix. The control plane records exact object keys returned by successful uploads and verifies them with direct object metadata requests. The manifest is constructed from canonical metadata, not from whatever happens to appear in a list operation.

### Cancellation race

Define precedence through conditional transitions:

- If `CANCEL_REQUESTED` commits before final success, no new partition result or manifest may publish; active attempts are drained or fenced, then job becomes `CANCELLED`.
- If `SUCCEEDED` commits first, a later cancel returns the terminal success state.
- Never decide by comparing wall-clock timestamps from separate machines.

### Worker and zone failure

- Task leases are short and renewed periodically.
- Lost workers cause lease expiry and a new fence.
- Task metadata and event log are replicated across AZs.
- Workers upload to regionally durable object storage.
- Reconciliation scans `RUNNING` partitions with expired leases and `COMPLETED` partitions whose objects fail verification.

### Regional failover

Planning shards have a regional epoch. A secondary region may take over only after acquiring a higher epoch from a quorum-backed coordinator. It rebuilds active jobs from metadata plus the event log, reconciles existing leases, and then dispatches. Old-region completion proposals with a stale epoch or plan fence are rejected.

Staged immutable objects may be reused if replicated and verified. Otherwise, affected partitions rerun. The final manifest remains region-resident according to tenant policy.

### Download authorization and revocation

- Object buckets are private.
- The API authorizes every manifest request against current tenant, job state, field policy, and expiry.
- File URLs expire quickly and are scoped to one object and HTTP method.
- Highly sensitive exports can use a download gateway for immediate revocation, watermarking, or one-time access at the cost of bandwidth and availability.
- Record audit events for job creation, sensitive-field inclusion, manifest access, URL minting, and deletion.
- Do not log filters or values that may contain personal data.

Signed URLs cannot be recalled after issuance. Their short lifetime bounds exposure; emergency revocation requires denying future URLs and optionally rotating the object key or routing through a gateway.

### Retention and cleanup state machine

```mermaid
stateDiagram-v2
    SUCCEEDED --> EXPIRED
    CANCELLED --> DELETING
    FAILED --> DELETING
    EXPIRED --> DELETING
    DELETING --> DELETED
```

Cleanup records a deletion generation and removes:

1. access in metadata;
2. manifest objects;
3. canonical output objects;
4. staging objects and multipart sessions;
5. snapshot pins and temporary adapter state.

Deletion workers are idempotent. A reconciler compares metadata with object inventory and retries gaps. Compliance policy may retain audit metadata without retaining exported content.

### Observability

- expired leases and stale completion rejections;
- duplicate attempts versus duplicate canonical results—target zero for the latter;
- abandoned multipart uploads and staging bytes;
- manifest verification failures;
- jobs stuck in `FINALIZING`, `CANCEL_REQUESTED`, or `DELETING`;
- signed-URL mint rate and denied downloads;
- expired content bytes awaiting deletion;
- regional epoch changes and recovery duration.

### What to say aloud

> “I’m not promising every worker runs once. Attempts are leased and fenced, staging paths are immutable, and one conditional commit selects the canonical result per partition. A second conditional commit publishes the verified manifest. That gives exactly-once logical output over at-least-once execution.”

---

# 7. Final design, requirements check, follow-ups, and pitfalls

## 7.1 Concise final design

1. An authenticated API derives the tenant, validates an approved dataset request, and atomically stores `ExportJob` plus an outbox event.
2. A planner freezes the dataset schema and captures one immutable multi-source snapshot descriptor.
3. It builds and validates a versioned set of disjoint half-open key ranges.
4. Hierarchical schedulers enforce region locality, source safety, tenant throughput shares, job concurrency, and aging.
5. Workers receive fenced leases, stream snapshot rows through bounded-memory encoders, and upload immutable multipart files directly to object storage.
6. Each partition completion is proposed; a conditional transaction selects one canonical attempt and releases capacity.
7. When all partitions are canonical, a finalizer verifies coverage and object checksums, writes immutable manifest pages, and atomically publishes the root manifest by moving the job to `SUCCEEDED`.
8. Status uses versioned progress projections; cancellation blocks new leases and drains active ones; download URLs are short-lived and minted after current authorization.
9. Expiry first revokes access, then idempotent workers and reconcilers delete results, staging files, multipart sessions, and snapshot pins.
10. Multi-AZ state, leases, fences, retry budgets, circuit breakers, and regional epochs make the pipeline recoverable without sacrificing source safety or output correctness.

## 7.2 Final evolved architecture

```mermaid
flowchart TD
    A["Authenticated clients"] --> B["Export API + policy"]
    B --> C[("Job metadata + outbox")]
    C --> D["Snapshot coordinator"]
    D --> E["Versioned range planner"]
    E --> F["Source-safe tenant fair schedulers"]
    F --> G["Fenced extraction workers"]
    G --> H[("Snapshot-capable sources")]
    G --> I[("Immutable object staging")]
    G --> J["Task events + progress"]
    J --> K["Canonical result + manifest finalizer"]
    K --> C
    K --> I
```

## 7.3 Requirements check

| Requirement | Design response |
|---|---|
| Create versioned job | Auth-derived tenant, policy validation, idempotent durable job + outbox |
| Snapshot-consistent extraction | Immutable schema and multi-source snapshot descriptor |
| Exactly-once logical rows/files | Disjoint plan, fenced attempts, one canonical result per partition, manifest-last publication |
| Status/cancel/download | Progress projection, durable cancellation state, paginated manifest, short-lived URLs |
| 300 creates/s | Lightweight intake independent of source scans |
| 20 PB/month | Direct multipart worker uploads and regionally sharded worker fleet |
| 10 TB/job | Tens of thousands of partitions, hierarchical scheduling, dynamic splitting |
| Source load <= configured share | Per-source reservations, health feedback, circuit breakers, retry budgets |
| Fairness | Weighted tenant credits, concurrent-job limits, job round robin, aging |
| AZ/worker resilience | Replicated task state, leases, fences, immutable objects, reconciliation |
| Security | Approved projections, encryption, private buckets, reauthorization, audits, retention state machine |

## 7.4 A 60-second closing answer

> “The design separates customer intent, snapshot truth, work ownership, and publication. The API durably accepts a policy-checked job without scanning data. A coordinator freezes one schema and multi-source snapshot, and a planner creates validated non-overlapping key ranges. Source-aware hierarchical queues distribute fenced partition leases fairly across tenants while respecting database capacity. Workers stream rows into immutable multipart objects; retries may duplicate staging files, but a conditional commit selects one canonical result per partition. The finalizer verifies full range coverage and exact object checksums, writes an immutable manifest, and atomically publishes it last. Progress is projected asynchronously, cancellation blocks new leases, and secure download URLs are minted only after current authorization. This gives snapshot-consistent, exactly-once logical exports on top of at-least-once distributed execution.”

## 7.5 Realistic interviewer follow-up questions and strong sample answers

### Follow-up 1: “Why not run one database query and stream the response?”

**Strong answer:**  
“That is a valid small-export fast path, but it fails for multi-shard or multi-terabyte jobs: one connection lasts hours, cannot recover cheaply, and is hard to throttle fairly. I would still use the same job and manifest contract, but the planner could choose one partition for a small export.”

### Follow-up 2: “How do you prove there are no duplicate rows?”

**Strong answer:**  
“The active plan contains half-open non-overlapping ranges that cover the selected keyspace exactly once. Each range is read against the same snapshot. Only one fenced attempt becomes canonical per partition, and the manifest references only canonical results. The finalizer revalidates plan coverage before publication.”

### Follow-up 3: “What if rows do not have a convenient ordered primary key?”

**Strong answer:**  
“The dataset adapter must expose a stable partition key for resumable export. It could be a compound business key, source physical partition plus row ID, or a deterministic hash bucket. If no stable identity exists, exactly-once export becomes much harder; I would materialize a snapshot with generated row identifiers before parallel extraction.”

### Follow-up 4: “Could the system cache completed exports?”

**Strong answer:**  
“Yes, but only when the complete semantic key matches: tenant and authorization scope, dataset/schema version, canonical fields and filters, format options, and the same snapshot identity. Reusing an export across different snapshots would violate freshness expectations. A customer could explicitly request `reuse_if_unchanged`, and source generations could prove equivalence.”

### Follow-up 5: “How do you handle a 10 TB job with one pathological partition?”

**Strong answer:**  
“The worker checkpoints the last stable key. After fencing the old suffix ownership, the planner splits the remaining range into smaller children. If splitting is impossible, I may run one bounded speculative attempt when source headroom exists. The first valid fenced result wins; the other staging output is garbage.”

### Follow-up 6: “Would Kafka hold every partition task?”

**Strong answer:**  
“Kafka can distribute compact task references and record events, but the authoritative plan and task lease live in durable metadata. That lets the scheduler regenerate missing queue entries, cancel arbitrary partitions, and perform fair selection rather than relying on FIFO partition order.”

### Follow-up 7: “What if the source schema changes halfway through?”

**Strong answer:**  
“The job captured schema version 42 and an adapter capable of decoding it. Every worker receives that version. The schema registry retains a compatibility view or historical representation until active snapshots finish. An incompatible destructive change is blocked or forces a planned failure—never silently interpreted under version 43.”

### Follow-up 8: “How do you avoid hurting production databases?”

**Strong answer:**  
“Prefer analytical replicas. Regardless, every task consumes source-specific read-connection and scan-bandwidth tokens. Health feedback derates admission when latency, lag, I/O, or snapshot pressure rises. Retries obey a circuit breaker and budget. Source safety outranks the export completion SLO.”

### Follow-up 9: “Can signed URLs be revoked immediately?”

**Strong answer:**  
“Not after a standalone URL has been issued. I bound exposure with a short URL lifetime and stop minting new URLs immediately when the job expires or access is revoked. For strict immediate revocation, downloads must pass through an authorization gateway or the object key must change, both of which add cost and complexity.”

### Follow-up 10: “How do you resume after a regional outage?”

**Strong answer:**  
“A secondary region acquires a higher planning epoch, rebuilds state from replicated metadata and the event log, and reconciles leases. Verified replicated objects can be reused. Tasks whose source or output is unavailable rerun. Stale-region completions cannot commit because their epoch, plan version, or attempt fence is old.”

### Follow-up 11: “How would push-to-customer-storage change the design?”

**Strong answer:**  
“Keep our internal immutable manifest as the source of truth, then add a delivery stage. Customer credentials live in a secrets service, delivery is idempotent by destination key and object digest, and completion distinguishes export success from delivery success. We should not force re-extraction merely because an external bucket was temporarily unavailable.”

### Follow-up 12: “How do you test this system?”

**Strong answer:**  
“Property-test range plans for full coverage and no overlap. Inject worker crashes before and after multipart completion and partition commit. Race cancellation with finalization. Run snapshot tests with concurrent inserts, updates, and filter-state changes. Simulate skew, source throttling, log redelivery, schema changes, and regional epoch failover. The critical assertions are no published duplicate/missing rows, no manifest referencing absent objects, and no source-budget violation.”

## 7.6 Common pitfalls

1. Running the entire export synchronously inside the request.
2. Proxying terabytes through API servers.
3. Saying “consistent snapshot” without explaining how shards agree on a boundary.
4. Using ordinary reads at worker start time and mixing database moments.
5. Ignoring version consistency for attachments and schema.
6. Partitioning only by row count when row sizes are highly variable.
7. Putting every task in one global FIFO.
8. Letting a 40,000-partition job monopolize the queue.
9. Scaling workers without a per-source load budget.
10. Retrying immediately during a source outage and creating a retry storm.
11. Treating broker delivery as task ownership instead of using leases and fences.
12. Reusing the same staging object path across concurrent attempts.
13. Building the manifest by listing an object prefix.
14. Marking the job successful before verifying every canonical file.
15. Claiming exactly-once physical execution rather than exactly-once logical publication.
16. Computing status by scanning every partition on each poll.
17. Treating cancellation as instantaneous.
18. Assuming a signed URL can always be revoked after issuance.
19. Deleting objects before revoking access in metadata.
20. Forgetting multipart cleanup, snapshot-pin release, or orphan reconciliation.
21. Logging raw filters, row data, or download URLs.
22. Spending the whole interview on snapshot theory without tracing one complete export.

## 7.7 Interview pacing card

| Interview minute | What to cover |
|---:|---|
| 0–5 | Dataset scope, snapshot semantics, scale, formats, SLOs, source-safety contract |
| 5–7 | Job, dataset, snapshot, plan, partition, attempt, object, manifest |
| 7–12 | Create, status, cancel, and manifest APIs; identity from auth |
| 12–17 | Durable acceptance, schema freeze, snapshot capture |
| 17–24 | Range plan, source-aware queue, worker extraction, object upload |
| 24–28 | Canonical partition commit and manifest-last publication |
| 28–34 | Snapshot consistency and schema/attachment versions |
| 34–39 | Partitioning, fairness, stragglers, source backpressure |
| 39–43 | Leases, retries, cancellation, cleanup, regional recovery |
| 43–45 | Requirements check and closing summary |

## 7.8 Final lesson

The core design insight is to separate four truths:

- **request truth:** what the customer asked for;
- **snapshot truth:** which versions of source data belong in the export;
- **work truth:** which fenced attempt currently owns each partition;
- **publication truth:** which verified immutable files the customer may observe.

When those truths are explicit and independently recoverable, a very large export becomes a manageable distributed pipeline rather than one fragile long-running query.

