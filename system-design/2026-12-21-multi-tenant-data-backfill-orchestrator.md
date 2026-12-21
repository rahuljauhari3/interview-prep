# Design a Multi-Tenant Data Backfill Orchestration Platform

**Difficulty:** Senior / hard  
**Primary themes:** durable queues, databases, backpressure, fairness, leases, idempotency, reliability, and consistency  
**Interview time budget:** roughly 40–45 minutes  
**Educational walkthrough:** intentionally more detailed than what you would say in the interview

## How to use this walkthrough

This problem uses the public [Hello Interview delivery framework](https://www.hellointerview.com/learn/system-design/in-a-hurry/delivery): establish requirements, name the core entities, define the interface, build a complete design one operation at a time, and then harden the design in deep dives. That guidance recommends keeping the initial design simple enough to finish, tracing state changes explicitly, and using the deep-dive portion for bottlenecks and non-functional requirements. The walkthrough below follows that structure but is an original problem and solution.

In a real interview, the labels such as “~5 minutes” are pacing targets, not word limits. You would compress the explanations, draw while speaking, and let the interviewer redirect you. This document expands the reasoning so you can learn the decisions behind the short answer.

---

## Interviewer prompt

> Design a multi-tenant platform that runs large data backfills. A team should be able to define a transformation over an existing dataset, execute it across historical partitions, monitor progress, and pause, resume, or cancel the work. The platform must share compute safely among many teams, tolerate retries and worker failures, and avoid publishing duplicate or partially written results.

A **backfill** recomputes historical data after logic changes, bugs are fixed, or a new derived field is introduced. One backfill might recalculate seven years of invoices; another might regenerate embeddings for every document. The platform orchestrates the work. It does not need to understand the business logic inside every transformation.

## Targeted clarifying questions and assumed interviewer answers

**Candidate:** “Who uses the system, and how do they supply the transformation?”  
**Interviewer:** “Internal engineering teams. They submit a versioned container image plus input and output locations. Assume the image contract is already standardized.”

**Candidate:** “What are the three most important user operations?”  
**Interviewer:** “Create a backfill, observe its progress, and control it by pausing, resuming, or canceling.”

**Candidate:** “What input stores must we support?”  
**Interviewer:** “Start with partitioned object storage and a warehouse whose tables can be read by partition. Do not design arbitrary database scanning.”

**Candidate:** “Can partitions be processed independently?”  
**Interviewer:** “Yes. A job declares a partitioning strategy. Cross-partition reductions are out of scope.”

**Candidate:** “Must the transformation run exactly once?”  
**Interviewer:** “Workers may execute more than once after failures, but the published result for each logical partition must appear exactly once.”

**Candidate:** “Can we require transformations to be deterministic?”  
**Interviewer:** “Yes, for a given input snapshot, image digest, and parameters.”

**Candidate:** “How quickly do jobs need to finish?”  
**Interviewer:** “No universal deadline. Some take minutes and some take days. Interactive control and fair sharing matter more than minimum makespan.”

**Candidate:** “What scale should I design for?”  
**Interviewer:** “Up to 10,000 active jobs, 20 million partition tasks per day, and a ten-times burst over the daily average. A single job may address billions of source records.”

**Candidate:** “Is this regional or global?”  
**Interviewer:** “A job executes in one chosen region near its data. The control plane is multi-AZ in that region. Cross-region failover of an in-progress job is out of scope, but metadata backups are required.”

**Candidate:** “Do users need per-record progress?”  
**Interviewer:** “No. Partition-level counts, sampled errors, and logs are enough.”

**Candidate:** “Should cancellation roll back already published partitions?”  
**Interviewer:** “No. Cancellation stops new work and interrupts cooperative workers. Published partitions remain, and the job reports that it is partially complete.”

**Candidate:** “Should we include billing?”  
**Interviewer:** “Track usage for chargeback, but do not design a payment system.”

**Candidate:** “Can we assume authenticated internal callers?”  
**Interviewer:** “Yes. Identity comes from the company authentication layer. Requests must never accept a caller-supplied tenant identity as authoritative.”

### What I would say aloud

> “I’ll scope this as a regional orchestration platform for independent, deterministic partitions. The control plane owns job intent and progress; workers execute untrusted versioned containers close to the data. I’ll guarantee at-least-once execution but exactly-once publication per logical partition. I’ll first make create, observe, and control work end to end, then deep-dive on retry correctness, queue fairness, and recovery.”

---

# 1. Requirements (~5 minutes)

## Functional requirements

Prioritize three. Everything else is either a supporting capability or explicitly out of scope.

### FR1. Create and execute a backfill

An authenticated team can submit:

- an immutable transformation image digest;
- a snapshotted input dataset and partition range;
- an output dataset;
- parameters and resource requirements;
- a priority within limits allowed for that tenant.

The platform validates the request, divides the logical range into tasks, schedules them, executes the transformation, and publishes each completed partition.

### FR2. Observe progress and failures

Users can retrieve job state, partition counts, timestamps, usage, and representative errors. They can page through failed partitions and locate logs by attempt.

### FR3. Control a running backfill

Authorized users can pause, resume, or cancel a job. Operations are idempotent. Pausing stops new claims and allows already leased work to reach a safe boundary. Cancellation also asks cooperative workers to terminate. Completed outputs remain visible.

## Supporting requirements

- Retry transient failures automatically; expose permanent failures.
- Enforce per-tenant concurrency and resource quotas.
- Record an immutable audit trail and usage events.
- Allow a user to retry only failed partitions as a new run linked to the original job.

## Out of scope

- Authoring or debugging transformation code.
- Cross-partition shuffles, joins, or global reductions.
- Moving an active job between regions.
- Automatically reverting already published partitions on cancellation.
- Scheduling recurring jobs; this is a backfill service, not a general cron product.
- Exactly-once physical execution. We guarantee exactly-once **visible publication** instead.

## Quantified non-functional requirements

1. **Scale:** 10,000 active jobs and 20 million logical partition tasks per day. Design for 2,500 task starts per second at peak.
2. **Control latency:** create-job API p99 below 500 ms because it persists intent but does not enumerate every task synchronously. Pause, resume, or cancel becomes effective for new task claims within 5 seconds.
3. **Availability and durability:** 99.95% monthly control-plane availability; committed job metadata has zero RPO across an availability-zone failure. Restore control-plane service within 5 minutes of a zonal failure.
4. **Correctness:** at-least-once task execution, exactly-once publication per `(job_id, partition_key)`, and no output produced from an unapproved image or input snapshot.
5. **Isolation:** one tenant or oversized job cannot consume more than its configured concurrency, CPU, memory, or start-rate allocation; unused capacity may be borrowed.

## Scale estimates that affect the design

The arithmetic should justify components rather than decorate the interview.

### Task start rate

Twenty million tasks per day is:

\[
20{,}000{,}000 / 86{,}400 \approx 231 \text{ task starts/s average}
\]

The interviewer asks for a ten-times burst, so plan for approximately **2,500 starts/s**.

If a task averages 60 seconds, Little’s Law gives peak active execution of:

\[
2{,}500 \times 60 = 150{,}000 \text{ concurrent task-seconds of work}
\]

That does not necessarily mean 150,000 machines—many tasks share a node, and starts may briefly burst—but it rules out a single worker pool and a scheduler that scans all tasks. We need horizontally scalable workers, partitioned dispatch, and admission control.

### Task-state writes

Suppose each task causes four durable transitions: ready, leased, terminal, and published. At peak that is roughly:

\[
2{,}500 \times 4 = 10{,}000 \text{ task-state writes/s}
\]

Heartbeats every 15 seconds for tens of thousands of active tasks would add several thousand writes per second. A single relational primary may be a fine baseline, but it becomes an obvious bottleneck. We will keep strongly consistent job metadata relational and evolve high-volume task/lease state into a partitioned store.

### Why not enumerate a billion-record job in the create request?

Even if a logical task covers 10,000 records, a billion-record input implies 100,000 task descriptors. Inserting those synchronously violates the 500 ms API target and amplifies retries. Creation must save a compact partition specification; an asynchronous planner expands it in bounded pages.

## Consistency and availability contract

Be precise because “eventual consistency” alone is not a contract.

- **Job intent is strongly consistent.** After `POST /jobs` returns, a read from the authoritative control API sees the job. Idempotent retries return the same job.
- **Control commands are linearized per job.** A monotonically increasing `control_epoch` orders pause, resume, and cancel. Once the API acknowledges a command, future task claims must honor it. A worker already running may take up to 30 seconds to observe it.
- **Progress is eventually consistent.** Aggregated counters may lag task truth by up to 10 seconds. The API returns `as_of` so users can reason about staleness.
- **Publication is strongly serialized per logical partition.** At most one output manifest becomes current for `(job_id, partition_key)`.
- **Availability tradeoff:** during loss of quorum for job metadata, reject creates and control changes instead of accepting conflicting intent. Existing workers may finish leases and stage output, but publishing waits until the commit authority is available.

### What I would say aloud

> “I’m choosing consistency for job intent and output publication, because conflicting cancellation or duplicate visible results are worse than a short write outage. Progress dashboards can be eventually consistent and up to ten seconds stale. Execution is at least once; exactly once applies to the committed partition manifest, not to CPU work.”

---

# 2. Core entities (~2 minutes)

At this point, identify nouns, not a complete schema. Hello Interview’s [core-entity guidance](https://www.hellointerview.com/learn/system-design/in-a-hurry/delivery) recommends starting with the resources exchanged and persisted, then adding fields while tracing the high-level design.

- **BackfillJob** — immutable specification plus desired and aggregate state.
- **PartitionTask** — one logical input partition that should produce one logical output partition.
- **TaskAttempt** — one physical execution of a partition task; retries create new attempts.
- **OutputManifest** — the authoritative pointer and checksum for a published partition.
- **TenantQuota** — concurrency, start-rate, and resource limits plus scheduling weight.
- **AuditEvent** — who changed job intent, what changed, and when.

Keep `PartitionTask` and `TaskAttempt` separate. A task expresses the logical obligation; attempts express unreliable physical executions. Conflating them makes retry history and exactly-once publication difficult to model.

### What I would say aloud

> “My central distinction is logical task versus physical attempt. The task has one terminal outcome and one published manifest, while any number of attempts may time out or race. I’ll defer detailed fields until each component needs them.”

---

# 3. API or system interface (~5 minutes)

Use HTTPS/JSON for the human-facing control plane. Internal scheduler-to-worker communication can use gRPC and a durable broker. The API resource design maps directly to the three functional requirements.

All endpoints derive `actor_id`, `tenant_id`, roles, and allowed regions from the authenticated principal and authorization policy. A body field claiming another tenant is ignored or rejected.

## FR1: Create a backfill

```http
POST /v1/backfill-jobs
Authorization: Bearer <token>
Idempotency-Key: 7b38598e-70bf-4b97-a544-c41005f8230c
Content-Type: application/json

{
  "name": "recompute-invoice-tax-v4",
  "region": "us-east-1",
  "transform": {
    "image_digest": "registry.example/tax@sha256:9f3...",
    "parameters": {"rules_version": "2026-12-15"}
  },
  "input": {
    "dataset": "warehouse://billing/invoices",
    "snapshot_id": "snap_01KF8X...",
    "partition_spec": {
      "field": "invoice_date",
      "start": "2020-01-01",
      "end_exclusive": "2026-12-01",
      "initial_granularity": "day"
    }
  },
  "output": {"dataset": "object://derived/invoice-tax-v4"},
  "resources": {"cpu": 2, "memory_mib": 4096, "timeout_seconds": 900},
  "priority": "normal",
  "failure_policy": {"max_attempts": 5, "max_failed_partitions": 100}
}
```

```http
HTTP/1.1 202 Accepted

{
  "job_id": "bf_01KF9A...",
  "state": "PLANNING",
  "spec_version": 1,
  "created_at": "2026-12-21T05:06:12Z",
  "links": {"self": "/v1/backfill-jobs/bf_01KF9A..."}
}
```

Why `202 Accepted`? The durable intent exists, but partition expansion and execution are asynchronous. The `Idempotency-Key`, scoped to the authenticated tenant, prevents a client timeout from creating two expensive jobs. Persist the key, request hash, response, and expiry atomically with the job. Reusing a key with a different request returns `409 Conflict`.

Validation includes image approval, input authorization, immutable snapshot existence, output ownership, quota feasibility, and regional data policy. It does not enumerate every source partition.

## FR2: Read progress

```http
GET /v1/backfill-jobs/bf_01KF9A...
Authorization: Bearer <token>
```

```json
{
  "job_id": "bf_01KF9A...",
  "name": "recompute-invoice-tax-v4",
  "desired_state": "RUNNING",
  "observed_state": "RUNNING",
  "control_epoch": 3,
  "progress": {
    "planned": 2527,
    "ready": 412,
    "running": 96,
    "succeeded": 1998,
    "failed": 21,
    "published": 1998
  },
  "usage": {"cpu_seconds": 188934, "bytes_read": 890133872113},
  "as_of": "2026-12-21T08:42:10Z",
  "created_at": "2026-12-21T05:06:12Z",
  "started_at": "2026-12-21T05:06:18Z"
}
```

List failures with cursor pagination:

```http
GET /v1/backfill-jobs/bf_01KF9A.../tasks?state=FAILED&limit=100&cursor=eyJwYXJ0aXRpb24iOi...
```

```json
{
  "items": [
    {
      "task_id": "task_01KFA0...",
      "partition_key": "2023-07-14",
      "attempts": 5,
      "error_code": "TRANSFORM_EXIT_42",
      "last_attempt_id": "att_01KFB2...",
      "log_uri": "logs://backfills/bf_01KF9A.../att_01KFB2..."
    }
  ],
  "next_cursor": "eyJwYXJ0aXRpb24iOi..."
}
```

The cursor includes the indexed sort key rather than an offset; offset pagination becomes slow and unstable while tasks change state.

## FR3: Pause, resume, or cancel

Use one idempotent desired-state endpoint with optimistic concurrency:

```http
PUT /v1/backfill-jobs/bf_01KF9A.../desired-state
Authorization: Bearer <token>
If-Match: "control-epoch-3"
Content-Type: application/json

{
  "desired_state": "PAUSED",
  "reason": "Warehouse maintenance window"
}
```

```http
HTTP/1.1 200 OK
ETag: "control-epoch-4"

{
  "job_id": "bf_01KF9A...",
  "desired_state": "PAUSED",
  "observed_state": "PAUSING",
  "control_epoch": 4,
  "effective_for_new_claims": true
}
```

The compare-and-set avoids an operator’s stale resume overwriting a newer cancellation. Repeating the same desired state is safe. `CANCELED` is terminal; attempting to resume it returns `409 Conflict`. Retrying failed partitions creates a new job with `parent_job_id` and an explicit failed-partition selection, preserving audit history.

## Internal worker interface

A broker message is a hint that work is ready, not the source of truth:

```json
{
  "task_id": "task_01KFA0...",
  "job_id": "bf_01KF9A...",
  "tenant_id": "tenant_billing",
  "resource_class": "cpu-2-mem-4g",
  "ready_version": 7
}
```

The worker must claim the task from authoritative task state before executing:

```text
ClaimTask(task_id, worker_id, expected_ready_version)
  -> {attempt_id, lease_token, fencing_token, lease_expires_at,
      control_epoch, immutable_execution_spec}
```

The queue can redeliver, delay, or reorder messages without violating correctness.

### What I would say aloud

> “The public API persists intent quickly and returns 202. Progress is a stale-tolerant projection. Controls mutate one desired-state resource using a per-job epoch, so concurrent operators cannot silently overwrite one another. Internally, receiving a queue message does not authorize execution; a worker still needs an authoritative lease and fencing token.”

---

# 4. Data flow (~3–5 minutes when useful)

This is a processing pipeline, so the optional data-flow step is useful:

1. Authenticate, authorize, validate, and persist compact job intent.
2. Expand the partition specification incrementally into logical tasks.
3. Admit ready tasks according to tenant quota, job priority, and fleet capacity.
4. Dispatch task references to a durable partitioned queue.
5. Claim a lease; start a versioned sandbox with immutable input and transformation details.
6. Read the partition, transform it, and write output to an attempt-scoped staging location.
7. Validate checksum and row-count invariants.
8. Atomically publish one manifest for the logical partition.
9. Emit task, progress, usage, and audit events.
10. Retry recoverable failures; quarantine permanent failures; reconcile lost leases.

### What I would say aloud

> “I’m separating planning, admission, execution, and publication. That separation lets me expand huge jobs lazily, enforce fairness before dispatch, retry compute without exposing duplicate output, and reconstruct progress from durable task state.”

---

# 5. High-level design (~10–15 minutes)

Build the simplest complete system one functional requirement at a time. Resist solving every failure mode before the happy path works. This mirrors the public Hello Interview advice to [build the high-level design sequentially from the API](https://www.hellointerview.com/learn/system-design/in-a-hurry/delivery).

## Compact architecture

```mermaid
flowchart TB
    U["CLI / UI"] --> G["API gateway"]
    G --> C["Job control service"]
    C --> M[("Job metadata DB")]
    M --> P["Partition planner"]
    P --> T[("Task state store")]
    T --> S["Fair scheduler"]
    S --> Q[("Durable task queues")]
    Q --> W["Sandboxed worker pools"]
    W --> O[("Staging object store")]
    W --> K["Partition commit service"]
    K --> F[("Published manifests")]
    T --> A["Progress aggregator"]
    A --> R[("Progress read model")]
    C --> R
```

The diagram separates two planes:

- The **control plane** accepts job intent, plans tasks, schedules fairly, and records truth.
- The **data plane** runs transformations and moves large data directly between workers and data stores. Large partition payloads never pass through the control service or broker.

## Operation 1: Create and execute a job

### Step 1: Persist compact job intent

The API gateway authenticates the caller, attaches trusted identity claims, rate-limits abusive clients, and forwards the request. The Job Control Service performs authorization and validation.

In one relational transaction it writes:

```text
BackfillJob
  job_id
  tenant_id
  creator_id
  region
  name
  image_digest
  input_dataset
  input_snapshot_id
  partition_spec_json
  output_dataset
  resource_spec_json
  failure_policy_json
  desired_state       // RUNNING, PAUSED, CANCELED
  observed_state      // PLANNING, RUNNING, PAUSING, ...
  control_epoch
  spec_version
  created_at

IdempotencyRecord
  tenant_id
  idempotency_key
  request_hash
  job_id
  response_json
  expires_at

AuditEvent
  event_id
  tenant_id
  job_id
  actor_id
  action
  old_value
  new_value
  occurred_at
```

Indexes include `(tenant_id, created_at DESC)` for job listings and a unique key on `(tenant_id, idempotency_key)`. The job ID is generated before the transaction, so a retry can return the same resource.

Why a relational database? Job creation and control need transactions, uniqueness, audit relationships, and compare-and-set semantics. At 10,000 active jobs, job metadata is not the scale bottleneck.

### Step 2: Wake the planner without a dual write

If the API commits the job and separately publishes `JobCreated`, it can crash between those actions. The job would exist but never be planned. Solve this with a **transactional outbox**: insert an outbox row in the same database transaction. An outbox relay publishes it and marks it sent. Duplicate publication is harmless because consumers deduplicate by event ID or perform idempotent state transitions.

```text
OutboxEvent(event_id, aggregate_id, event_type, payload, created_at, published_at)
```

This is the first place to mention the pattern, but do not yet deep-dive on every retry race.

### Step 3: Expand partitions incrementally

The Partition Planner receives `JobCreated`. It reads the immutable input snapshot’s partition index and writes logical `PartitionTask` records in batches, perhaps 1,000 at a time:

```text
PartitionTask
  task_id
  job_id
  tenant_id
  partition_key
  input_locator
  output_partition_key
  state             // PLANNED, READY, LEASED, SUCCEEDED, FAILED, PUBLISHED
  ready_version
  attempt_count
  next_eligible_at
  last_error_code
  published_manifest_id
  created_at
  updated_at
```

Uniqueness on `(job_id, partition_key)` makes planner retries safe. A planning cursor on the job records the last expanded source partition. The planner commits each batch and cursor together. It never needs all partitions in memory.

Initially, a relational task table is acceptable for a working design. We will replace its hottest path in the scaling deep dive.

### Step 4: Admit work fairly

The Fair Scheduler selects eligible tasks for jobs whose `desired_state = RUNNING`. It checks:

- the tenant’s maximum concurrent CPU, memory, and tasks;
- a token bucket limiting task starts per second;
- job priority and age;
- available capacity in the matching worker resource class.

When admitted, it changes `PLANNED` or retryable tasks to `READY`, increments `ready_version`, and writes an outbox event. The relay publishes the lightweight task reference to a durable queue chosen by region and resource class.

`TenantQuota` contains:

```text
tenant_id
scheduler_weight
max_concurrent_tasks
max_cpu
max_memory_mib
max_task_starts_per_second
burst_tokens
version
```

A token bucket accumulates permits at a fixed rate up to a burst cap. Starting a task consumes a token. This controls bursts without forcing a perfectly uniform rate.

### Step 5: Claim, execute, and stage

A worker receives a task reference and calls the Task State Service to claim it. The claim is a conditional update:

```text
READY -> LEASED
only if ready_version matches,
job desired_state is RUNNING,
and no unexpired lease exists
```

The response returns immutable execution details plus a random lease token, increasing fencing token, and expiry. The worker launches the approved image in an isolated runtime with read-only access to the input snapshot and write access only to an attempt-specific staging prefix:

```text
staging/{tenant_id}/{job_id}/{partition_key}/{attempt_id}/...
```

The queue acknowledgement occurs after a successful claim, not after task completion. From this point, the durable lease—not broker visibility timeout—controls ownership. If the worker dies, the lease expires and a reconciler makes the task eligible again.

The worker periodically renews its lease and checks the job’s `control_epoch`. It writes logs to a log platform and coarse progress to telemetry, not to the job metadata database for every record.

### Step 6: Publish exactly one partition result

When transformation completes, the worker uploads data, a checksum, schema fingerprint, row count, and completion marker to its staging prefix. It asks the Partition Commit Service to publish.

The commit service verifies:

- lease and fencing token are still current;
- job, image digest, input snapshot, and output partition match the task specification;
- required staged objects and checksums exist;
- no manifest is already published for the logical task.

It conditionally inserts:

```text
OutputManifest
  manifest_id
  job_id
  task_id
  partition_key
  attempt_id
  fencing_token
  object_uris
  checksums
  schema_fingerprint
  row_count
  published_at
```

with a unique constraint on `task_id`, then marks the task `PUBLISHED`. Consumers resolve the output partition through this authoritative manifest or a catalog pointer updated by the same commit authority. Attempt files that lose the race remain invisible and are garbage-collected later.

The response to the worker is either “you published,” “the same manifest was already published,” or “another attempt won.” All three are safe terminal outcomes for the worker.

## Operation 2: Observe progress

Updating a single job counter row on every task transition creates a hot row and risks counter drift during retries. Instead, task transitions emit immutable events:

```text
TaskLeased, TaskSucceeded, TaskFailed, PartitionPublished, UsageRecorded
```

A Progress Aggregator consumes them, deduplicates by event ID, and updates a read-optimized `JobProgress` record. Micro-batching updates every one or two seconds reduces write amplification. The API joins authoritative job intent from the metadata DB with the progress projection.

```text
JobProgress
  job_id
  planned_count
  ready_count
  running_count
  succeeded_count
  failed_count
  published_count
  cpu_seconds
  bytes_read
  bytes_written
  projection_offset
  as_of
```

Because the projection can lag, `as_of` is part of the response. A background reconciliation job periodically recomputes counts from task truth for active jobs and repairs drift. Logs are indexed by `job_id`, `task_id`, and `attempt_id`; the control DB stores pointers, not log bodies.

## Operation 3: Pause, resume, and cancel

The Job Control Service performs a compare-and-set transaction on `(job_id, control_epoch)`, increments the epoch, changes `desired_state`, appends an audit event, and writes an outbox event.

The scheduler maintains a cache of runnable job epochs fed by these events, with the database as fallback. It immediately stops admitting tasks whose job is not `RUNNING`.

Workers already executing poll a lightweight Control Snapshot Service or receive a best-effort push signal:

- **Pause:** stop at the next checkpoint or finish the current partition; do not publish new work if policy demands a hard maintenance boundary.
- **Resume:** scheduler can admit tasks again under the new epoch.
- **Cancel:** terminate cooperatively, abandon staging output, and stop renewing the lease. Non-cooperative sandboxes are killed after a grace period.

The authoritative state remains desired state plus durable tasks. Push notifications only improve reaction time. If a signal is lost, polling and lease renewal still converge.

### Baseline completeness check

At this point the simple design can:

- accept a job without synchronous fan-out;
- plan and run independent partitions;
- stage and publish output;
- show progress;
- pause, resume, and cancel;
- retry a task after worker loss.

Only now should we spend the remaining interview time hardening the bottlenecks.

### What I would say aloud

> “The working design has a transactional control plane, an incremental planner, fair admission, durable queues, leased workers, and manifest-based publication. The broker carries hints, the task store owns execution state, and the manifest owns visibility. Progress is a rebuildable projection. I’ve met all three functional requirements, so I’ll now harden retry correctness, scale and fairness, and operational recovery.”

---

# 6. Deep dives (~10–15 minutes)

The public framework suggests using this phase to address bottlenecks, edge cases, and non-functional requirements. For a senior candidate, proactively choose a few and evolve the diagram rather than listing technologies. We will choose three.

## Deep dive 1: retries without duplicate or partial output

### Where the baseline breaks

Consider this sequence:

1. Worker A finishes partition `2023-07-14`.
2. It writes output, but its lease expires during a network pause.
3. Worker B retries the task and also writes output.
4. A resumes and reports success after B.

If workers write directly to the final path, the result may be overwritten, mixed, or briefly partial. Broker “exactly once” does not help: side effects occur in object storage and the queue cannot atomically commit those external writes.

### Plausible approaches

| Approach | Benefit | Failure or cost |
|---|---|---|
| Assume queue delivers once | Simple | Real queues redeliver; worker crashes still create ambiguity |
| Distributed lock per partition | Intuitive ownership | Lock expiry creates stale owners; holding locks through long tasks is fragile |
| Idempotent overwrite of final path | Works for a single atomic object | Multi-object output can be observed partially; stale attempts may overwrite newer data |
| Stage per attempt, then conditional manifest commit | Separates computation from visibility; retries are safe | Requires manifest-aware reads or catalog indirection and garbage collection |
| Transaction spanning queue, task DB, and object store | Strong semantics in theory | Usually unavailable or operationally prohibitive across heterogeneous systems |

### Selection

Choose **attempt-scoped staging plus a conditional manifest commit**, protected by leases and fencing tokens.

A **lease** grants ownership until an expiry time. It lets the system recover if a worker disappears. A **fencing token** is a monotonically increasing number issued on each successful claim. A downstream commit service rejects operations with a token older than the latest claim. Unlike a random lock token, its ordering lets the downstream system recognize a stale owner.

### State machine

```mermaid
stateDiagram-v2
    [*] --> PLANNED
    PLANNED --> READY: admitted
    READY --> LEASED: conditional claim
    LEASED --> READY: lease expires / retry
    LEASED --> STAGED: output validated
    STAGED --> PUBLISHED: manifest CAS wins
    STAGED --> PUBLISHED: existing manifest matches
    LEASED --> FAILED: permanent error
    PUBLISHED --> [*]
    FAILED --> [*]
```

The important invariant is:

```text
UNIQUE(task_id) in OutputManifest
```

and the commit precondition is:

```text
attempt.fencing_token == task.current_fencing_token
AND lease_expires_at > now()
AND task.published_manifest_id IS NULL
```

The commit service should make manifest creation and the task’s manifest pointer one transaction when they share a store. If the external warehouse catalog is separate, use a small commit record state machine:

```text
PREPARED -> CATALOG_APPLIED -> COMMITTED
```

A reconciler completes or compensates stranded records. Readers accept only `COMMITTED` manifests. The catalog update includes the manifest ID as an idempotency key.

### Exactly-once wording

Do not claim exactly-once execution. A timeout after publication can cause a task to run again. What is guaranteed is:

- at-least-once execution;
- at-most-one committed manifest per logical task;
- therefore exactly-one visible outcome for every successfully published task.

This is a much more credible contract.

### Retry policy

Classify failures:

- **Transient infrastructure:** worker eviction, network timeout, dependency 503. Retry with exponential backoff and jitter.
- **Resource mismatch:** out of memory. Retry once with a larger approved resource class or split the partition if policy allows.
- **Deterministic transform error:** invalid schema or consistent exit code. Do not consume five identical retries; fail fast after confirmation.
- **Poison partition:** repeatedly fails while others succeed. Quarantine it and continue until the job’s failure threshold is reached.

Use `next_eligible_at` rather than sleeping workers. Add jitter so thousands of tasks do not retry simultaneously after a dependency recovers.

### Garbage collection

Attempt staging files can be deleted when:

- their task has another committed manifest;
- the attempt is terminal and older than a safety window;
- no in-progress commit record references them.

Run mark-and-sweep rather than deleting immediately on a timeout. The manifest and commit records form the mark set. This avoids deleting a valid but slow publication.

### Failure modes and observability

Track:

- duplicate claim rate;
- stale-fencing rejection count;
- time from `STAGED` to `PUBLISHED`;
- orphaned staging bytes and age;
- attempts per successful task;
- commit conflicts by job and worker version.

Alert when staged-but-unpublished age exceeds a threshold or stale-token rejections spike, which may indicate clock, lease, or network issues.

### What I would say aloud

> “I won’t promise exactly-once execution. Each attempt writes to a private prefix. Publication is a short, conditional transaction guarded by a monotonic fencing token and a unique task manifest. Losing attempts are invisible. This turns retries from a correctness problem into extra compute and later garbage collection.”

## Deep dive 2: scaling task state while preserving fairness and backpressure

### Where the baseline breaks

A naive scheduler repeatedly runs a query such as:

```sql
SELECT * FROM tasks
WHERE state = 'PLANNED'
ORDER BY priority, created_at
LIMIT 1000;
```

At tens or hundreds of millions of task rows, this creates index churn, lock contention, and starvation. One giant high-priority job can flood the queue. If the queue grows without limit, task wait time becomes days and cancel signals are buried behind stale messages. The system is accepting work it cannot serve.

### Separate durable truth from scheduling indexes

Keep small, relational job metadata in the SQL database. Move high-volume `PartitionTask`, lease, and attempt state to a partitioned key-value store with conditional writes. Partition by a hash of `task_id` or `(job_id, partition_bucket)` to spread writes. Store attempt history in an append-oriented log or time-partitioned table.

Do **not** discover schedulable work by scanning the entire task store. The planner emits bounded batches into per-tenant ready structures. A scheduling shard owns a set of tenants and keeps only active queue heads in memory, rebuilding them from durable ready records after restart.

### Planner windowing

Instead of materializing every task for a huge job, maintain a planning window:

- target perhaps 10,000–100,000 ready or running tasks per job;
- expand the next batch when the outstanding count falls below a low watermark;
- stop expansion when paused, canceled, quota-blocked, or globally backpressured.

This bounds database rows, queue depth, and cancellation cleanup. The compact partition cursor remains durable, so planning can resume.

If a date partition is itself enormous, introduce **adaptive splitting**. A planner starts with a coarse range, uses source metadata to estimate bytes, and divides ranges until each is near a target such as 1–5 minutes of compute. Avoid tiny tasks: dispatch and sandbox startup overhead can dominate.

### Fair scheduling approaches

| Approach | Benefit | Problem |
|---|---|---|
| Global FIFO | Simple and work-conserving | Large tenants dominate; no policy isolation |
| Strict priority | Urgent work starts quickly | Low priority may starve indefinitely |
| Round robin by tenant | Prevents domination | Ignores different purchased weights and task cost |
| Weighted fair queuing / deficit round robin | Bounded proportional sharing with variable costs | More scheduler state and estimation |
| Dedicated queue per tenant | Strong isolation | Thousands of queues, poor capacity borrowing, operational overhead |

Choose **hierarchical deficit round robin** plus token-bucket admission:

1. Select a tenant according to its weight and accumulated deficit.
2. Within the tenant, select a job by priority and age.
3. Charge estimated cost—CPU-seconds or normalized resource units—against the deficit.
4. Require concurrency and start-rate quota tokens.
5. Dispatch to the matching regional resource-class queue.

Deficit round robin gives each tenant credits proportional to weight. A task runs when its estimated cost fits the accumulated credit. Unused capacity is borrowable because active tenants continue cycling; hard ceilings still protect the fleet.

To prevent starvation under strict priority, age waiting work: its effective priority gradually increases, but never above administrative emergency classes.

### Backpressure loop

The scheduler measures:

- queue wait time by resource class;
- worker claim rate and saturation;
- task-store conditional-write latency;
- output-store error rate;
- downstream warehouse throttling;
- per-tenant quota consumption.

When capacity falls:

1. Reduce planner windows.
2. Reduce admission tokens for the affected resource class or destination.
3. Preserve already admitted work and interactive control capacity.
4. Reject or delay new jobs only when durable backlog exceeds a declared bound.

Backpressure must reach producers. Otherwise the queue only hides overload until latency and storage explode.

### Partition counts and capacity

At 2,500 starts/s, suppose one broker partition safely supports 200 task messages/s under the required replication and consumer behavior. The arithmetic suggests at least:

\[
2{,}500 / 200 = 12.5
\]

Start with perhaps 24–32 partitions per busy region/resource class for headroom and rebalancing, not one queue per job. Partition message keys by `task_id` for distribution. Ordering between a job’s tasks is unnecessary; desired-state checks happen during claims.

The task store sees about 10,000 transition writes/s at peak plus lease renewals. Sharding into, for example, 64 logical partitions makes the average transition load roughly 156 writes/s per shard before replication, giving comfortable operational headroom. The exact count depends on the chosen store and item size; the decision is to partition early, not to pretend the number is universal.

### Heartbeats without a write storm

Options include:

- renew every task lease directly in the task store;
- lease a batch of tasks to a worker and renew one worker session;
- keep ephemeral heartbeat state in a replicated in-memory lease service and checkpoint less frequently.

Choose **worker-session leases with per-task fencing** for high-throughput pools. A worker session renewal proves liveness for its bounded batch; the task store still records claim and terminal transitions. Limit batch size and lease duration so a dead worker does not strand too much work. For long tasks, persist occasional per-task checkpoints separately.

This reduces durable heartbeat writes, but adds a lease service whose own quorum and failover must be monitored. In a smaller system, direct task renewals are simpler and should be the starting point.

### Hot tenants and shard rebalancing

Hashing only by `tenant_id` can make one large tenant a hot shard. Use `(tenant_id, bucket)` where bucket derives from task ID, while a lightweight tenant coordinator owns quota accounting. Quota leases can reserve a small block of permits to scheduling shards, avoiding a global counter update per task. Unused permits expire and return.

### What I would say aloud

> “The scheduler should never scan the task corpus. Planning is windowed, ready work is indexed by scheduling shard, and high-volume task state is partitioned. Hierarchical deficit round robin gives proportional fairness, while token buckets and hard resource ceilings enforce isolation. Queue delay and downstream health feed an admission loop so overload propagates back to planners instead of accumulating invisibly.”

## Deep dive 3: control propagation, recovery, and observability

### Where the baseline breaks

Pause and cancel sound like simple flags, but distributed components cache state and messages already sit in queues. A worker may be partitioned from the control plane. A scheduler can crash after reserving quota but before publishing. Progress projections can lose or duplicate events. An availability-zone loss can restart many components simultaneously and create a retry storm.

### Desired state versus observed state

Model control as reconciliation rather than a synchronous command sent to every component.

- `desired_state` is the user’s authoritative intent.
- `observed_state` summarizes what the platform has converged to.
- `control_epoch` orders changes.

Examples:

```text
desired=PAUSED, observed=PAUSING
desired=PAUSED, observed=PAUSED
desired=CANCELED, observed=CANCELING
desired=CANCELED, observed=CANCELED_WITH_PUBLISHED_OUTPUT
```

The API acknowledges once desired state is durably committed and future claims are blocked. It does not wait for every worker to terminate. The status response explains the distinction.

### Fast path and correctness path

Use two propagation mechanisms:

- **Fast path:** publish `JobControlChanged(job_id, epoch, desired_state)` to schedulers and workers; update a regional control cache.
- **Correctness path:** every new claim reads a sufficiently fresh authoritative epoch, and every lease renewal compares its cached epoch with the current epoch.

If the event is lost, the correctness path still converges. If the database is unavailable, do not grant new leases. Existing workers can stage output, but publication policy may block until the commit service verifies current intent.

### Pause semantics

Define them explicitly:

- Soft pause: stop new claims; running attempts may complete and publish.
- Checkpointed pause: workers checkpoint and release leases at a safe boundary.
- Hard pause: prevent publication after the acknowledged epoch.

The product prompt only requires the first or second. Default to soft pause because it wastes less work. Use hard pause only for data-safety incidents, as it creates staged outputs that need reconciliation.

### Cancel semantics

Cancellation is terminal and monotonic. New claims are rejected. Workers receive the new epoch and terminate cooperatively. After a grace period, the runtime kills remaining containers. Attempts cannot publish if their lease’s control epoch predates the cancellation epoch, unless product semantics explicitly allow completion.

Already committed manifests remain. The job reports `published_count` and a terminal state indicating partial output. A separate cleanup or revert job is explicit and auditable.

### Recovery by reconciliation

Every stage needs a reconciler that compares desired durable state with observed side effects:

- **Planner reconciler:** jobs in `PLANNING` with stale cursors are resumed.
- **Outbox relay:** unpublished events are retried; consumers deduplicate.
- **Lease reaper:** expired leases return tasks to eligible state with backoff.
- **Commit reconciler:** prepared manifests are completed or marked abandoned.
- **Quota reconciler:** expired reservations return permits.
- **Progress reconciler:** projected counters are compared with task-store aggregates.
- **Staging garbage collector:** orphaned attempt files are swept after a safety period.

This is safer than trying to make a long chain of components participate in one distributed transaction.

### Zonal failure

Run stateless control services across at least three zones. Replicate job metadata synchronously across zones so acknowledged intent has zero RPO for a single-zone loss. The task store and broker use multi-AZ replication. Workers are disposable and distributed across zones.

After a zone failure:

1. Traffic shifts to healthy API instances.
2. Scheduler shards with expired leader/session leases are reassigned.
3. Tasks owned by lost workers become eligible after lease expiry.
4. Start-rate limits are temporarily lowered to avoid a thundering herd.
5. Existing manifests prevent duplicate visible output from replayed tasks.

For regional disaster, take encrypted metadata backups and replicate immutable job specifications and manifests to a recovery region. Because active cross-region failover is out of scope, publish a longer regional RTO/RPO rather than implying seamless recovery.

### Failure-mode table

| Failure | User-visible effect | Detection | Recovery / correctness |
|---|---|---|---|
| API crashes after DB commit | Client may time out | Request trace; idempotency record exists | Retry returns original job |
| Planner crashes mid-batch | Planning stalls briefly | Stale planning heartbeat/cursor | Unique task key plus transactional cursor resumes safely |
| Outbox publishes twice | Duplicate queue hints | Consumer duplicate metric | Conditional task transitions make duplicates harmless |
| Worker dies while running | One partition delayed | Session/lease expiry | Requeue with higher fencing token |
| Old worker resumes | Commit rejected | Stale-token counter | Losing output remains staged, then garbage-collected |
| Broker unavailable | Ready tasks wait | Publish lag, queue health | Outbox retains events; no task intent is lost |
| Task store unavailable | Claims and transitions pause | Error rate and quorum alarms | Fail closed on new claims; workers stage or stop safely |
| Progress consumer lags | Dashboard is stale | Consumer lag and `as_of` age | Scale consumers; reconstruct projection |
| Output store throttles | Attempts slow or fail | Store latency/429 metrics | Backpressure affected destination and retry with jitter |
| Tenant transformation is bad | Many deterministic failures | Error fingerprint concentration | Circuit-break job after threshold; preserve samples |

### Observability by user journey

Do not stop at CPU dashboards. Define service-level indicators:

- **Create availability and latency:** successful durable job creation / valid requests; p50/p95/p99.
- **Control convergence:** time from acknowledged control epoch to zero new claims and to worker observation.
- **Scheduling delay:** `claimed_at - eligible_at`, segmented by tenant, priority, region, and resource class.
- **Execution reliability:** attempts per published task, lease-expiry rate, retry reason distribution.
- **Publication correctness:** duplicate manifest conflicts, stale fencing rejections, prepared-commit age.
- **Progress freshness:** API `now - as_of` and event-consumer lag.
- **Fairness:** actual normalized resource share versus configured weight over rolling windows.
- **Backlog health:** ready tasks and oldest eligible age by class, not just total queue depth.

Attach `job_id`, `task_id`, `attempt_id`, `tenant_id`, `control_epoch`, and `fencing_token` to structured logs and traces. Avoid tenant-provided high-cardinality labels in metric dimensions; keep them in logs or sampled exemplars.

### SLOs and alerts

Useful alerts are symptom-oriented:

- create success below 99.95% over the SLO window;
- control convergence p99 above 5 seconds;
- progress `as_of` older than 30 seconds for active jobs;
- oldest eligible task exceeds its priority objective;
- staged-to-published p99 rises sharply;
- one tenant receives materially more or less share than policy predicts;
- retry amplification exceeds a threshold after infrastructure incidents.

### What I would say aloud

> “Control is durable desired state plus reconciliation, not a best-effort broadcast. Events and caches give sub-five-second reaction, but claims, renewals, and commits validate the epoch for correctness. Every asynchronous boundary has a reconciler. During zonal recovery, leases and idempotent manifests let us replay safely, while temporary admission limits prevent the recovery itself from overwhelming dependencies.”

---

# 7. Finish

## Concise final design

The final system has:

1. A multi-AZ **Job Control Service** backed by a relational metadata database for strongly consistent job intent, idempotency records, control epochs, and audit events.
2. A transactional **outbox** so committed state changes reliably become events.
3. An incremental **Partition Planner** that expands immutable input snapshots through bounded windows rather than materializing huge jobs at request time.
4. A sharded **Task State Service** for conditional task transitions, attempts, leases, and fencing tokens.
5. A hierarchical **Fair Scheduler** using deficit round robin, token buckets, quotas, aging, and downstream-aware backpressure.
6. Durable regional **task queues** partitioned by resource class, carrying references rather than data or authority.
7. Sandboxed **worker pools** that read immutable inputs and write only to attempt-scoped staging locations.
8. A **Partition Commit Service** that validates the current fencing token and conditionally creates one manifest per logical task, providing exactly-once visible publication over at-least-once execution.
9. An event-driven **Progress Aggregator** and read model with explicit freshness, plus periodic reconciliation.
10. Reconcilers for planning, outbox delivery, expired leases, prepared commits, quotas, progress, and orphaned files.

```mermaid
flowchart LR
    subgraph CP["Control plane"]
        API["Job API"] --> DB[("Job DB + outbox")]
        DB --> PLAN["Windowed planner"]
        PLAN --> TASK[("Sharded task state")]
        TASK --> SCH["Fair scheduler"]
    end
    subgraph DP["Data plane"]
        SCH --> MQ[("Class queues")]
        MQ --> WORK["Worker pools"]
        WORK --> STAGE[("Attempt staging")]
        WORK --> COMMIT["Fenced commit"]
        COMMIT --> MAN[("Published manifests")]
    end
    TASK --> PROG["Progress projection"]
    PROG --> API
```

## Requirements check

| Requirement | How the design satisfies it |
|---|---|
| Create and execute | Compact durable job intent, asynchronous windowed planning, fair admission, leased workers |
| Observe | Event-driven progress read model, task pagination, attempt logs, usage events, `as_of` freshness |
| Pause/resume/cancel | Strong desired state, optimistic control epoch, fast event propagation, claim/renew validation |
| 20M tasks/day; 2,500 starts/s peak | Sharded task state, partitioned queues, scheduler shards, bounded planning windows, scalable workers |
| Create p99 <500 ms | No synchronous task fan-out; one metadata transaction and outbox write |
| Controls affect new claims <5 s | Scheduler cache/event fast path plus authoritative epoch checks |
| 99.95% control availability; AZ RPO 0 | Multi-AZ stateless services and synchronous metadata replication |
| Exactly-once visible partition output | Attempt-scoped staging, fencing token, unique conditional manifest commit |
| Tenant isolation and fair borrowing | Hierarchical weighted scheduling, token buckets, resource ceilings, aging |
| Safe recovery | Leases, idempotent consumers, outbox, reconcilers, retry backoff, recovery admission limits |

## Realistic interviewer follow-up questions and strong sample answers

### 1. “Why not let the broker visibility timeout serve as the task lease?”

**Strong answer:**

> “Broker visibility is useful for delivery, but it is a weak ownership boundary for long-running work. Extending it couples correctness to broker-specific behavior, and it does not give my object-store commit path a monotonic fencing token. I use the broker as a scalable wake-up mechanism and keep authoritative ownership in task state. If the system were much smaller and tasks short, I might accept broker leases as a simpler tradeoff.”

### 2. “What happens if the commit succeeds but the worker times out before hearing the response?”

**Strong answer:**

> “The worker retries `CommitPartition` with the same task and attempt identity. The unique task manifest makes the operation idempotent. The service returns the existing manifest if it matches; if another attempt won, it reports that outcome. A timeout cannot create a second visible result.”

### 3. “Could a paused job still publish output?”

**Strong answer:**

> “That depends on the documented pause mode. My default soft pause blocks new claims but allows already running partitions to finish and publish. That minimizes wasted work. For a safety incident I would offer hard pause, where commit verifies that the lease’s control epoch is still publishable. I would not leave the semantics implicit.”

### 4. “How do you stop a single huge job from creating millions of queue messages?”

**Strong answer:**

> “The planner uses a bounded window. It keeps only enough planned or ready work to feed the job’s fair share, then advances a durable partition cursor when the outstanding count falls below a low watermark. Pause, quota pressure, or downstream backpressure closes the window.”

### 5. “Why use SQL for job metadata but a key-value store for tasks?”

**Strong answer:**

> “They have different access patterns. Jobs need multi-row transactions, idempotency uniqueness, audit relationships, and low volume. Task state is high-volume conditional access by task ID with simple transitions and natural horizontal partitioning. I would start with SQL for both to deliver the baseline, then split the task path when measured write and index pressure justify it.”

### 6. “How do you know weighted fairness is actually working?”

**Strong answer:**

> “Measure normalized CPU, memory, and start-rate allocation per active tenant over rolling windows, compare it with configured weights, and exclude periods when a tenant has no runnable work or hits its hard ceiling. Alert on sustained deviation, not instantaneous noise. Queue age by priority catches starvation that aggregate share can hide.”

### 7. “How would you support a transformation that needs a global aggregation?”

**Strong answer:**

> “That violates my independence assumption. I would model it as a DAG: map partitions produce immutable intermediate manifests, then barrier nodes wait for a complete input set before reduce stages run. The scheduler and attempt semantics remain useful, but dependency tracking, shuffle storage, and stage-level recovery become new core requirements. I would not smuggle that complexity into this design without changing scope.”

### 8. “Can a user update the image or parameters of a running job?”

**Strong answer:**

> “No in-place semantic mutation. The job’s execution specification is immutable and versioned so retries remain deterministic and auditable. The user pauses or cancels and creates a new job, optionally selecting only unfinished partitions. Operational fields such as priority may be changed through a separately versioned control path.”

### 9. “How would you reduce the blast radius of bad transformation code?”

**Strong answer:**

> “Use sandboxing and least-privilege data credentials, begin with a canary slice, enforce per-job failure and anomaly thresholds, cap resource and output growth, and circuit-break on a concentrated deterministic error fingerprint. Image approval and immutable digests prevent unreviewed code substitution.”

### 10. “What if the input changes during a multi-day backfill?”

**Strong answer:**

> “Every job references an immutable snapshot or versioned partition set. Without snapshot isolation, retries could read different data and deterministic publication would be meaningless. If the source cannot provide snapshots, the ingestion layer must materialize a versioned manifest before this platform accepts the job.”

### 11. “Would you ever delete failed task history?”

**Strong answer:**

> “Not immediately. Retain attempt metadata and audit events according to compliance policy, compact verbose logs to cheaper storage, and keep the final manifest indefinitely with the output. Task-detail retention can be time-bounded after the job is terminal, provided aggregate usage and audit requirements survive.”

### 12. “How do you handle a region-wide outage?”

**Strong answer:**

> “The scoped contract does not promise live cross-region continuation. I back up and replicate immutable specs, manifests, and metadata to a recovery region, publish a regional RPO/RTO, and restore control there. Restarted tasks are safe because outputs are manifest-committed and transformations use immutable inputs, but data locality and credentials make failover a deliberate operator action.”

## Common pitfalls

1. **Claiming exactly-once execution.** Retries can duplicate physical work. Guarantee exactly-once visibility through idempotent, conditional publication.
2. **Using the queue as the only source of truth.** Queue messages can duplicate, disappear after retention, or outlive cancellation. Durable task state owns the obligation.
3. **Enumerating all partitions in the create request.** This destroys API latency and makes large jobs fragile. Persist a compact spec and plan asynchronously in windows.
4. **Writing directly to final output paths.** A stale or failed attempt can expose partial data. Stage by attempt and publish a manifest.
5. **Treating pause or cancel as a broadcast.** Signals are lossy. Persist desired state and reconcile using an ordered epoch.
6. **Conflating task and attempt.** You lose retry history and cannot cleanly express one logical output over many executions.
7. **Global FIFO scheduling.** It looks fair only when tasks cost the same and tenants submit equally. Use weighted resource-aware fairness plus hard limits.
8. **Unbounded queues as an overload strategy.** A queue delays the failure; it does not create capacity. Feed queue age and downstream health into admission and planning.
9. **Hot-row progress counters.** Per-task updates contend and drift. Build a replayable projection and reconcile it.
10. **Ignoring the input snapshot.** If retries read different source data, deterministic transformations do not provide deterministic outcomes.
11. **Overdesigning before completing the happy path.** First make create, execute, observe, and control work; then introduce sharding, fencing, and backpressure where requirements demand them.
12. **Naming technologies without invariants.** “Kafka plus Redis plus Kubernetes” is not a design. State who owns truth, what transition is conditional, and what happens after a crash.

## Thirty-second closing summary

> “I designed a regional, multi-tenant backfill orchestrator with strongly consistent job intent and eventually consistent progress. Jobs are planned lazily into independent logical tasks. A weighted fair scheduler admits work through quota and backpressure controls; durable queues wake workers, while conditional leases and fencing tokens establish ownership. Each attempt writes privately, and a unique manifest commit gives exactly-once visible partition output despite at-least-once execution. Desired-state epochs make pause and cancel durable, and reconcilers repair every asynchronous boundary. The result scales the task path horizontally without weakening the correctness contract.”

## Public framework reference

- Hello Interview, [System Design Delivery Framework](https://www.hellointerview.com/learn/system-design/in-a-hurry/delivery), accessed December 21, 2026. Used for the delivery sequence and interview pacing; all problem details, dialogue, estimates, and design reasoning in this walkthrough are original.
