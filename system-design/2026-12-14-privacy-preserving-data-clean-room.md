# Design a Privacy-Preserving Data Clean Room

**Difficulty:** Hard / Staff-leaning  
**Primary themes:** distributed query execution, privacy budgets, authorization, object storage, queues, caching boundaries, consistency, reliability, and auditability

> **Interview-time note:** The labels below describe a roughly 45-minute interview. This document is intentionally much more detailed so you can study the reasoning. In the interview, state the decisions and tradeoffs concisely, draw the evolving design, and let the interviewer choose the deepest branch.

This original walkthrough follows the public [Hello Interview System Design Delivery Framework](https://www.hellointerview.com/learn/system-design/in-a-hurry/delivery): clarify requirements, identify core entities, define concrete interfaces, build the simplest complete system one operation at a time, and then harden it around bottlenecks and non-functional requirements. It also applies their public [API design](https://www.hellointerview.com/learn/system-design/core-concepts/api-design) and [data-modeling guidance](https://www.hellointerview.com/learn/system-design/core-concepts/data-modeling) by deriving interfaces and storage choices from access patterns. The prompt, assumptions, dialogue, arithmetic, design, and tradeoffs below are original.

## Interviewer prompt

> Design a multi-tenant data clean room in which two or more companies can analyze overlapping customer populations without exposing either party's raw customer-level data. Participants should upload datasets, define approved analysis templates, run aggregate queries, and retrieve privacy-safe results.

## Targeted clarifying questions and assumed interviewer answers

**Candidate:** Who are the users, and what is the main use case?

**Interviewer:** Enterprise analysts. A common example is an advertiser and a retailer measuring how an ad campaign affected purchases. They want grouped counts and sums, not raw joined rows.

**Candidate:** Can analysts submit arbitrary SQL?

**Interviewer:** Not initially. A data owner publishes parameterized query templates, and collaborators may instantiate only approved parameters. You may discuss constrained SQL later.

**Candidate:** How are records joined if raw identifiers cannot be exposed?

**Interviewer:** Assume each participant has normalized identifiers such as email or phone. The platform must transform them into room-scoped join keys so the parties never see one another's identifiers. Explain the trust assumptions.

**Candidate:** What privacy guarantee is required for results?

**Interviewer:** Enforce minimum aggregation thresholds, suppress small groups, and support differential privacy for sensitive templates. Privacy budget must not be bypassable with retries or concurrent queries.

**Candidate:** May the platform operator see plaintext customer data?

**Interviewer:** Minimize that exposure. A hardened execution boundary may decrypt data during computation, but ordinary operators, analysts, logs, and control-plane services must not see plaintext. Discuss stronger cryptographic alternatives if time permits.

**Candidate:** Are source datasets static or continuously updated?

**Interviewer:** Support versioned batch snapshots for the core design. A participant can upload a new immutable version; a query binds to explicit versions. Streaming updates are out of scope.

**Candidate:** What scale should I design for?

**Interviewer:** Ten thousand organizations, one million rooms, up to ten participants per room, datasets from gigabytes to 100 TB, 50,000 submitted queries per day, and 2,000 concurrently running queries at peak.

**Candidate:** What latency is acceptable?

**Interviewer:** Submission and status APIs should respond in under 300 ms at p99. Small cached or pre-aggregated queries may finish in seconds; large scans may take hours. Jobs must be durable and resumable.

**Candidate:** How consistent must permissions, revocations, and privacy budgets be?

**Interviewer:** A revoked participant must not start new work after the revocation commits. Privacy-budget consumption must be strongly consistent. Dataset listings and job progress can be eventually consistent within seconds.

**Candidate:** What is explicitly out of scope?

**Interviewer:** Billing internals, data visualization, arbitrary row-level exports, federated learning, streaming ingestion, and fully malicious hardware or cloud-provider defenses.

### A concise opening you can say aloud

> “I’ll first lock down the trust boundary and result contract because they determine almost every later choice. Then I’ll define three core operations—publish versioned data, approve a template, and execute a privacy-safe query. I’ll build one correct regional path before adding distributed execution, privacy-budget serialization, and failure recovery.”

---

# 1. Requirements (~5 minutes)

## Functional requirements

Prioritize three user-visible capabilities.

### FR1: Publish and govern versioned datasets

A participant can:

- register a dataset schema and join-key columns;
- upload an immutable encrypted snapshot;
- validate and publish that version into a room; and
- grant or revoke the room's right to use the version.

Publishing is not just file upload. The platform must validate schema, transform join identifiers inside a protected boundary, and produce a queryable representation.

### FR2: Create and approve safe query templates

A data owner defines a template containing:

- allowed tables and columns;
- approved joins, filters, groupings, and aggregate functions;
- typed parameter bounds;
- minimum cohort size;
- optional differential-privacy parameters; and
- which room roles may execute it.

The important product decision is that approval applies to a versioned execution plan, not free-form SQL text.

### FR3: Execute a template and return a privacy-safe aggregate

An authorized analyst supplies parameters. The platform:

1. binds explicit dataset and template versions;
2. reserves privacy budget when required;
3. executes the distributed join and aggregation;
4. suppresses unsafe groups and adds calibrated noise;
5. publishes an encrypted result plus an immutable audit record; and
6. supports status, cancellation, and retry without double-spending budget.

## Non-functional requirements

Use quantified targets that influence design.

1. **Scale:** 10,000 organizations, 1 million rooms, 50,000 query submissions/day, 2,000 peak concurrent queries, individual snapshots up to 100 TB, and several exabytes of durable encrypted storage over time.
2. **Control-plane latency and availability:** submit/status/metadata p99 below 300 ms; 99.99% monthly availability for control-plane reads and job submission.
3. **Durability and recovery:** published dataset manifests, approvals, budget charges, audit records, and terminal job states have at least 99.999999999% durable storage; the system resumes jobs after worker loss and a regional failover with an RPO below one minute for ordinary metadata and zero logical loss for committed budget charges.
4. **Security and privacy:** no raw cross-party row export; all data encrypted in transit and at rest; room-scoped join tokens; minimum-group suppression; every access attributable to a principal; logs contain no plaintext identifiers or query results.
5. **Fairness and isolation:** one tenant's 100 TB scan must not starve smaller tenants; enforce per-organization concurrency, scan-byte, memory, and privacy-budget quotas.

## Scope

### In scope

- Versioned batch ingestion
- Room membership and dataset grants
- Safe templates and parameter validation
- Distributed join and aggregate execution
- Threshold suppression and optional differential privacy
- Job lifecycle, retries, cancellation, audit, and multi-tenant isolation

### Out of scope

- Arbitrary customer-row export
- General-purpose notebooks and visualization
- Streaming joins
- Federated learning
- Billing computation
- Protection against a compromised CPU, hardware root of trust, or cloud provider
- A full implementation of private set intersection or homomorphic SQL

## Consistency and availability contract

Be precise rather than saying “strong consistency where needed.”

| State | Contract | Behavior during partition |
|---|---|---|
| Membership and grants | Linearizable within the room's home region; every job records the authorization revision it validated | Fail closed for new submissions if the authority is unreachable |
| Template approval | Linearizable publication of immutable versions | Existing jobs continue only if their authorization lease remains valid; new jobs fail closed |
| Privacy budget | Serializable reservation/commit/refund ledger per privacy unit | Reject or queue new DP jobs rather than risk overspending |
| Dataset and result blobs | Immutable and content-addressed after publication | Reads may use replicated copies verified by digest |
| Job progress | Eventually consistent; monotonic per attempt | UI may lag by seconds but must not move a terminal job backward |
| Audit trail | Append-only and at-least-once ingestion with deterministic event IDs | Delay visibility rather than drop events |

### Availability statement you can say aloud

> “The platform is deliberately CP for actions that could leak data or overspend privacy budget: if permission or budget authority is unavailable, new execution fails closed. Immutable data reads and job progress favor availability. Long-running work may continue under a short, renewable authorization lease, but revocation bounds that continuation and blocks result release.”

That last clause resolves a subtle conflict. Killing every worker at the exact instant of revocation is unrealistic. Instead, use short leases and revalidate before publishing any result.

---

# 2. Core entities (~2 minutes)

Name the essential concepts before expanding their fields.

| Entity | Purpose |
|---|---|
| `Organization` | Tenant, billing/security boundary, quotas, and key ownership |
| `Principal` | Authenticated human or service identity with organization membership |
| `CleanRoom` | Collaboration boundary, home region, members, and policy revision |
| `Dataset` | Logical participant-owned table and schema contract |
| `DatasetVersion` | Immutable published snapshot with manifest and tokenization metadata |
| `QueryTemplateVersion` | Immutable approved logical plan and privacy policy |
| `PrivacyAccount` | Budget scope, typically room + template family + time window + protected population |
| `QueryJob` | One idempotent execution bound to immutable inputs |
| `JobAttempt` | Retryable physical execution with stages and checkpoints |
| `ResultArtifact` | Encrypted privacy-filtered output and provenance |
| `AuditEvent` | Append-only security and governance record |

### What to say aloud

> “I’m keeping logical resources separate from immutable versions. A job binds to exact dataset and template versions, so retries are reproducible and a mid-query schema or policy edit cannot silently change semantics.”

Do not design every table yet. Introduce concrete fields beside the component that reads or writes them.

---

# 3. API or system interface (~5 minutes)

Use HTTPS/JSON for external control-plane APIs and object-storage presigned URLs for bulk transfer. Internal workers use RPC and a durable event log.

Identity comes from the verified access token or mutual-TLS workload identity. Clients never supply an authoritative `organization_id` or `actor_id` in the request body.

## FR1: Create an upload and publish a dataset version

### Create upload session

```http
POST /v1/rooms/{room_id}/datasets/{dataset_id}/versions
Authorization: Bearer <token>
Idempotency-Key: 9e7022a0-...
Content-Type: application/json

{
  "schema_version": "sch_17",
  "join_key_columns": ["normalized_email"],
  "format": "PARQUET",
  "expected_bytes": 1200000000000,
  "expected_parts": 2400
}
```

```json
{
  "dataset_version_id": "dsv_01K...",
  "state": "UPLOADING",
  "upload_session_id": "ups_01K...",
  "part_url_template": "https://object.example/...",
  "expires_at": "2026-12-15T08:00:00Z"
}
```

The gateway derives the actor and owner organization from authentication, checks that the organization owns the dataset, and signs short-lived object-storage URLs scoped to a staging prefix.

### Finalize and publish

```http
POST /v1/rooms/{room_id}/datasets/{dataset_id}/versions/{version_id}:finalize
Authorization: Bearer <token>
Idempotency-Key: 01b671df-...

{
  "parts": [
    {"part": 1, "etag": "...", "sha256": "..."}
  ],
  "source_row_count": 4100000000
}
```

```json
{
  "dataset_version_id": "dsv_01K...",
  "state": "VALIDATING",
  "validation_job_id": "val_01K..."
}
```

Finalization is asynchronous because checksum verification, malware/policy scanning, schema validation, and join-token transformation may scan terabytes.

## FR2: Publish a query template version

```http
POST /v1/rooms/{room_id}/query-templates
Authorization: Bearer <token>
Idempotency-Key: 71fb16f2-...
Content-Type: application/json

{
  "name": "campaign_incrementality_by_region",
  "logical_plan": {
    "datasets": ["advertiser.exposures", "retailer.purchases"],
    "join": {"on": "room_join_key", "type": "INNER"},
    "filters": ["campaign_id = :campaign_id", "purchase_day BETWEEN :start AND :end"],
    "group_by": ["region"],
    "aggregates": ["COUNT_DISTINCT(user_key)", "SUM(revenue)"]
  },
  "parameters": {
    "campaign_id": {"type": "STRING", "allowed_values_ref": "campaign_catalog"},
    "start": {"type": "DATE"},
    "end": {"type": "DATE", "max_window_days": 31}
  },
  "privacy": {
    "minimum_group_size": 100,
    "mechanism": "LAPLACE",
    "epsilon": 0.25,
    "delta": 0,
    "max_contribution_per_user": 3
  }
}
```

```json
{
  "template_id": "qtp_01K...",
  "version": 7,
  "state": "PENDING_APPROVAL",
  "plan_digest": "sha256:8ab...",
  "required_approvers": ["org_advertiser", "org_retailer"]
}
```

Approvals are separate authenticated mutations. Once all required owners approve, version 7 becomes immutable and executable.

## FR3: Submit, inspect, cancel, and retrieve a query

### Submit

```http
POST /v1/rooms/{room_id}/query-jobs
Authorization: Bearer <token>
Idempotency-Key: b72f331d-...
Content-Type: application/json

{
  "template_id": "qtp_01K...",
  "template_version": 7,
  "parameters": {
    "campaign_id": "cmp_8821",
    "start": "2026-11-01",
    "end": "2026-11-30"
  },
  "dataset_versions": {
    "advertiser.exposures": "dsv_A19",
    "retailer.purchases": "dsv_R44"
  }
}
```

```json
{
  "job_id": "job_01K...",
  "state": "QUEUED",
  "submitted_at": "2026-12-14T06:22:10Z",
  "bound_plan_digest": "sha256:8ab...",
  "estimated_scan_bytes": 2400000000000
}
```

The same principal, room, endpoint, and idempotency key return the same `job_id`. Reusing the key with a different request hash returns `409 IDEMPOTENCY_KEY_REUSED`.

### Status

```http
GET /v1/rooms/{room_id}/query-jobs/{job_id}
Authorization: Bearer <token>
```

```json
{
  "job_id": "job_01K...",
  "state": "RUNNING",
  "stage": "AGGREGATE",
  "progress": {"completed_partitions": 812, "total_partitions": 1024},
  "attempt": 2,
  "result": null
}
```

### Retrieve result

```http
GET /v1/rooms/{room_id}/query-jobs/{job_id}/result
Authorization: Bearer <token>
```

```json
{
  "result_id": "res_01K...",
  "schema": [
    {"name": "region", "type": "STRING"},
    {"name": "matched_users", "type": "INTEGER"},
    {"name": "revenue", "type": "DECIMAL"}
  ],
  "download_url": "https://object.example/results/...",
  "expires_at": "2026-12-14T07:30:00Z",
  "privacy_receipt": {
    "mechanism": "LAPLACE",
    "epsilon_charged": 0.25,
    "minimum_group_size": 100
  }
}
```

The result endpoint rechecks current authorization. A completed blob existing in storage does not imply that every former member may still download it.

### Interface mapping

| Requirement | Main interfaces |
|---|---|
| Publish data | Create version, presigned part upload, finalize, get validation status |
| Govern analysis | Create template version, approve/reject, list immutable versions |
| Run analysis | Submit job, get status, cancel, retrieve result |

### What to say aloud

> “I use asynchronous job resources for both ingestion and query execution because the work can last hours. Idempotency is part of the mutation contract, and identity is derived from authentication. The job request binds immutable inputs so a retry cannot accidentally run against newer data or policy.”

---

# 4. Data flow

This problem benefits from an explicit processing pipeline.

## Dataset publication flow

1. **Stage encrypted parts:** the client encrypts each part with a data key and uploads directly to a tenant-scoped staging prefix.
2. **Verify manifest:** a validator confirms expected part count, byte count, hashes, format, and declared schema.
3. **Normalize identifiers:** inside a hardened worker boundary, canonicalize identifier values using a versioned rule, such as lowercase/trim plus domain-specific normalization.
4. **Create room-scoped tokens:** apply a keyed pseudorandom function to the normalized identifier using a room-specific key version. The resulting token supports equality joins but is useless across rooms.
5. **Bound contributions:** rewrite or annotate records so the executor can cap how many rows one protected user contributes to a result.
6. **Partition and compact:** write immutable columnar files partitioned by a prefix of the room join token and common safe filters such as day.
7. **Publish atomically:** transactionally change the metadata version from `VALIDATING` to `PUBLISHED` and record the immutable manifest digest.
8. **Audit:** append events for upload completion, validation findings, token-key version, publication, and grants.

## Query flow

1. Authenticate and authorize the principal against the room's current policy revision.
2. Load the immutable template version and validate typed parameters.
3. Resolve and validate exact dataset manifests.
4. Compile the logical plan to a bounded physical plan.
5. If differential privacy applies, reserve budget using a serialized ledger transaction.
6. Admit the job through tenant and global schedulers.
7. Scan local partitions, shuffle by join-token partition, join, bound per-user contribution, and partially aggregate.
8. Merge partial aggregates, suppress groups below threshold, and apply calibrated noise inside the protected boundary.
9. Revalidate authorization, write the encrypted result, commit the privacy charge, and atomically publish the terminal job state.
10. Append immutable audit events and expose status/result metadata.

The ordering matters: noise is applied after contribution bounding and aggregation, and raw intermediate rows never reach the external result store.

---

# 5. High-level design (~10–15 minutes)

Build the smallest complete working design one operation at a time.

## Baseline architecture

```mermaid
flowchart TD
    C["Enterprise clients"] --> G["API gateway + auth"]
    G --> P["Control plane"]
    P --> M[("Metadata + policy DB")]
    P --> Q[("Durable job log")]
    P --> B["Privacy budget authority"]
    B --> L[("Serializable budget ledger")]
    Q --> S["Fair scheduler"]
    S --> E["Hardened query workers"]
    E --> O[("Encrypted object storage")]
    E --> R[("Encrypted result store")]
    P --> A[("Append-only audit log")]
    E --> A
```

The control plane is metadata-heavy and latency-sensitive. The data plane is byte-heavy, asynchronous, and horizontally scalable. Separating them prevents a 100 TB scan from consuming the resources needed to revoke access or inspect job status.

## Operation 1: Publish a dataset version

### Request path

1. The API gateway validates the token and attaches trusted `principal_id`, `organization_id`, and roles.
2. Dataset service reads room membership and confirms ownership.
3. In one relational transaction it inserts a `DatasetVersion` and an idempotency record.
4. It returns scoped presigned URLs so bulk bytes bypass application servers.
5. Finalization verifies the uploaded part list and writes an outbox event in the same transaction as `state=VALIDATING`.
6. An outbox relay publishes `DatasetValidationRequested` to the durable job log.
7. Validation/tokenization workers consume it, write immutable transformed parts, and checkpoint progress.
8. A finalizer verifies every output digest and atomically publishes the manifest.

### Metadata fields introduced here

```text
DatasetVersion(
  dataset_version_id PK,
  dataset_id,
  owner_org_id,
  room_id,
  schema_version,
  state,
  source_manifest_uri,
  published_manifest_uri,
  manifest_digest,
  token_key_version,
  normalization_version,
  row_count,
  byte_count,
  created_at,
  published_at
)
```

Index `(dataset_id, created_at DESC)` for version listing and make `(dataset_id, manifest_digest)` unique to deduplicate exact re-publication.

The **transactional outbox** is a row written in the same database transaction as the state change. A relay later sends it to the queue. This prevents the classic failure where metadata commits but the process crashes before enqueueing validation.

### Join-key trust model

A basic implementation uses room-specific HMAC tokens inside hardened workers:

```text
room_join_token = HMAC(room_key_version, canonical_identifier)
```

Plain SHA-256 is unsafe because email addresses have low entropy and can be guessed offline. Room-scoped keys prevent tokens from being correlated across collaborations. Key access is allowed only to attested workers; plaintext identifiers are discarded from the queryable representation after transformation.

This protects against ordinary analysts, other tenants, logs, and storage compromise. It does not fully protect against a malicious platform operator who controls the execution environment; stronger alternatives appear in a deep dive.

## Operation 2: Approve a template

### Request path

1. Template service validates the logical-plan schema rather than accepting arbitrary SQL text.
2. A compiler resolves symbolic columns against the dataset schemas and rejects disallowed operators, raw projections, unbounded joins, user-defined functions, or identifiers in outputs.
3. A policy analyzer computes required owners and validates privacy settings.
4. The service canonicalizes the plan and records `plan_digest`.
5. Each required organization's approver signs that digest and version.
6. When the final approval commits, the template version becomes immutable `ACTIVE`.

### Fields introduced here

```text
QueryTemplateVersion(
  template_id,
  version,
  room_id,
  canonical_plan_json,
  plan_digest,
  parameter_schema_json,
  minimum_group_size,
  dp_mechanism,
  epsilon,
  delta,
  max_contribution,
  state,
  authorization_revision,
  created_by,
  created_at,
  activated_at,
  PRIMARY KEY(template_id, version)
)

TemplateApproval(
  template_id,
  version,
  approver_org_id,
  principal_id,
  approved_plan_digest,
  approved_at,
  PRIMARY KEY(template_id, version, approver_org_id)
)
```

Approving the digest closes a time-of-check/time-of-use gap: the approved semantics cannot be swapped after review.

## Operation 3: Submit a query job

### Request path

1. The submission service checks current room membership, template role, dataset grants, and version states.
2. It validates parameters and derives a canonical request hash.
3. The optimizer reads manifest statistics to estimate scan bytes and choose partitions. Statistics never contain raw identifiers or tiny cohorts.
4. If DP applies, the budget authority reserves the maximum charge.
5. One metadata transaction creates the `QueryJob`, records the budget reservation ID, persists the idempotency result, and inserts an outbox event.
6. The API returns `202 Accepted` with the job ID before execution begins.

### Fields introduced here

```text
QueryJob(
  job_id PK,
  room_id,
  submitter_principal_id,
  submitter_org_id,
  template_id,
  template_version,
  bound_plan_digest,
  parameter_digest,
  dataset_version_map_json,
  authorization_revision,
  authorization_lease_expiry,
  budget_reservation_id,
  state,
  current_attempt,
  estimated_scan_bytes,
  result_id,
  created_at,
  terminal_at
)
```

The raw parameter object may contain sensitive campaign or business information. Store it encrypted and put only a digest in ordinary indexes and logs.

## Operation 4: Schedule and execute

The fair scheduler maintains queues by tenant and workload class. It applies:

- per-organization running-job limits;
- token buckets for scan bytes and CPU-seconds;
- a small-query lane with strict resource caps;
- global cluster capacity; and
- weighted deficit round robin across tenants.

**Weighted deficit round robin** gives each tenant a recurring resource credit. A job runs when its estimated cost fits the tenant's accumulated credit. Large jobs eventually run, while many small jobs cannot be permanently trapped behind one 100 TB scan.

The scheduler creates a `JobAttempt` and a stage DAG:

```mermaid
flowchart LR
    V["Validate lease + manifests"] --> S["Partition scans"]
    S --> J["Shuffle + join"]
    J --> A["Bound + aggregate"]
    A --> P["Privacy filter"]
    P --> R["Publish result"]
```

Each stage writes immutable outputs to an attempt prefix and a small checkpoint manifest. Tasks are at-least-once: a lost worker may repeat a partition. Deterministic task IDs and output paths make retries overwrite logically equivalent temporary output or let the coordinator select exactly one verified output.

### Why not exactly-once workers?

Network uncertainty makes exactly-once execution difficult and unnecessary. We need exactly-once *effects*: one visible result and one budget charge. Those are achieved with idempotent stage outputs plus atomic metadata transitions at the boundaries.

## Operation 5: Publish a safe result

1. Aggregation workers cap each protected user's contribution according to the approved plan.
2. Groups below the threshold are suppressed before release.
3. A privacy worker derives deterministic secure randomness scoped to the budget reservation and output cell, then adds noise.
4. It writes the encrypted result to a temporary object and records its digest.
5. The finalizer revalidates membership, grants, template state, and authorization lease.
6. A serializable transaction marks the budget reservation `COMMITTED` and the job `SUCCEEDED`, associating the result manifest. If cross-database atomicity is unavailable, use a budget-ledger state machine described later.
7. The result service issues a short-lived download URL only after another authorization check.

### Scale estimates that change the design

#### Control-plane request rate

50,000 queries/day averages:

```text
50,000 / 86,400 ≈ 0.58 submissions/second
```

Even a 50× burst is only about 30 submissions/second. Submission QPS does **not** justify exotic metadata storage. A relational database with partitioning, read replicas, and regional sharding is sufficient and valuable for transactions.

#### Data-plane bandwidth

Assume the median job scans 2 TB and 50,000 jobs/day:

```text
2 TB × 50,000 = 100 PB/day
100 PB / 86,400 ≈ 1.16 TB/s average logical scan throughput
```

Even with partition pruning and compression cutting physical reads by 5×, the fleet needs roughly 230 GB/s average, with much higher peaks. This arithmetic justifies direct object-store reads, compute near data, columnar formats, aggressive partition pruning, and a scheduler based on bytes—not merely job count.

#### Shuffle pressure

Suppose a 2 TB scan emits join keys plus narrow payload totaling 25% of input:

```text
2 TB × 25% = 500 GB shuffled per median job
500 GB × 2,000 concurrent jobs = 1 PB of concurrent shuffle volume
```

That is too large for one shared shuffle tier. Partition workers by room and job, spill to encrypted local disks or object storage, cap concurrent shuffle per tenant, and colocate matching token-prefix partitions where practical.

#### Metadata cardinality

At 50,000 jobs/day with five-year retention:

```text
50,000 × 365 × 5 ≈ 91 million jobs
```

Hot operational rows can be range-partitioned by creation month and room-home shard. Terminal job details and verbose task telemetry move to cheaper analytical storage; the control database retains compact searchable metadata.

### What to say aloud

> “The request rate is modest; the bytes are enormous. I’ll keep transactional metadata in a relational control plane and scale the object-store data plane independently. My unit of scheduling and observability is scan bytes, shuffle bytes, and slot-seconds, not just job count.”

---

# 6. Deep dives (~10–15 minutes)

Choose three load-bearing areas. For each, show where the baseline breaks, compare alternatives, select one, and evolve the design.

## Deep dive 1: Prevent privacy-budget bypass under concurrency and retries

### Where the baseline breaks

Minimum group thresholds alone do not prevent reconstruction. An analyst can run many slightly different queries and subtract results to infer a person's contribution. Differential privacy limits cumulative leakage with a formal budget, often expressed using epsilon and delta.

If workers merely decrement a cached counter after execution, two concurrent jobs can both observe remaining epsilon and overspend it. If a retry adds fresh random noise without charging again, averaging repeated results reduces the noise. If every retry charges again, infrastructure failures unfairly exhaust budget.

### Plausible approaches

| Approach | Strength | Failure |
|---|---|---|
| Eventually consistent counter | Highly available and simple | Concurrent overspend violates the privacy contract |
| Distributed lock plus mutable counter | Understandable | Lease expiry and split-brain handling are subtle; lock is not the durable source of truth |
| Serializable ledger transaction | Correct reservation and auditable history | Lower availability and a write bottleneck per privacy account |
| Preallocated regional budget chunks | Lower latency and regional autonomy | Unused chunks reduce utilization; revocation/rebalancing is complex |

### Selection

Use a **serializable append-only ledger** for each privacy account. Partition accounts across database shards; serialize only jobs competing for the same account, not the entire platform.

```text
PrivacyAccount(
  privacy_account_id PK,
  room_id,
  template_family_id,
  population_scope_digest,
  window_start,
  window_end,
  epsilon_limit,
  delta_limit,
  epsilon_reserved,
  epsilon_committed,
  revision
)

PrivacyLedgerEntry(
  entry_id PK,
  privacy_account_id,
  job_id,
  operation,        -- RESERVE, COMMIT, RELEASE, ADJUST
  epsilon,
  delta,
  prior_revision,
  resulting_revision,
  created_at,
  UNIQUE(job_id, operation)
)
```

Reservation transaction:

1. lock or compare-and-swap the account revision;
2. verify `committed + reserved + requested <= limit` under the configured composition rule;
3. append `RESERVE` with unique `(job_id, RESERVE)`;
4. increment reserved amount and revision; and
5. commit before enqueuing the job.

Terminal state machine:

```mermaid
stateDiagram-v2
    [*] --> Reserved
    Reserved --> Committed: safe result published
    Reserved --> Released: canceled before release
    Reserved --> Reserved: execution retry
    Committed --> [*]
    Released --> [*]
```

The budget reservation ID also seeds the noise derivation. A retry of the same logical job produces the same noisy cells, so repeated infrastructure attempts reveal no independent samples. A new semantic query gets a new job and a new charge.

### Cross-database publication problem

Suppose the result object exists, but the process crashes between committing budget and marking the job successful.

Do not attempt a distributed transaction across object storage and databases. Use an idempotent finalizer:

1. write result to immutable temporary URI and verify digest;
2. call `commitBudget(job_id, result_digest)`, which is idempotent;
3. transactionally set `QueryJob.result_id` and `SUCCEEDED` using compare-and-swap from `FINALIZING`;
4. expose only results whose job metadata is `SUCCEEDED` and whose digest matches the budget receipt; and
5. let a reconciler finish any job stuck in `FINALIZING`.

If budget committed but job metadata did not, retry completes publication without another charge. If result writing failed, budget remains reserved and a watchdog either retries or releases it according to policy.

### Failure modes and observability

- **Hot privacy account:** queue jobs by account and expose `budget_lock_wait_ms`.
- **Stuck reservation:** watchdog scans reservations past TTL but never releases one with a published receipt.
- **Ledger replica lag:** decisions always hit the primary/consensus leader; replicas serve history only.
- **Composition bug:** version the accountant algorithm and record it on every entry.

Alert on overspend invariant violations, reservation age, finalization lag, serializable retry rate, and any divergence between job and ledger state.

### Interview dialogue

**Interviewer:** Why sacrifice availability for the budget ledger?

**Candidate:** Because accepting a query without authoritative budget can permanently violate a privacy promise; rejecting it is reversible. This is a fail-closed security boundary. We can shard by privacy account and optionally preallocate conservative regional slices, but we should not turn correctness into an eventually consistent guess.

**Interviewer:** Do retries add different noise?

**Candidate:** No. The stable reservation and cell coordinate derive deterministic cryptographic randomness inside the privacy worker. Execution retries are the same release, while a new semantic job consumes a new reservation.

## Deep dive 2: Secure joining without creating a universal tracking identifier

### Where the baseline breaks

Hashing normalized emails with plain SHA-256 is vulnerable to dictionary attacks. Using one platform-wide HMAC key prevents offline guessing by storage readers but creates a universal pseudonymous identifier: two unrelated rooms could correlate the same person. Holding room keys in ordinary application servers also expands the blast radius.

### Plausible approaches

| Approach | Security and capability | Cost / limitation |
|---|---|---|
| Plain hash | Fast equality join | Guessable and correlatable; unacceptable |
| Room-scoped HMAC | Fast, compact, blocks cross-room correlation | Platform key service and protected workers can derive tokens |
| OPRF-based tokenization | Server helps compute a pseudorandom token without learning the client's raw identifier in the ideal protocol | More network rounds, complex rotation and abuse controls |
| Private set intersection | Reveals intersection with reduced raw exposure | Expensive at billions of rows; aggregate payload handling remains |
| Trusted execution environment | Supports general joins on protected plaintext in isolated memory | Attestation, side channels, memory limits, and hardware trust remain |
| Homomorphic encryption / MPC | Stronger cryptographic separation | Currently expensive and operationally complex for broad SQL workloads |

### Selection

For the stated scope, choose room-scoped keyed tokenization plus attested execution workers:

1. A room-key service stores a versioned secret in an HSM-backed KMS.
2. Only attested tokenization and join workers receive a short-lived capability to use that key.
3. Workers canonicalize the identifier using a version recorded in the dataset manifest.
4. They derive a room-scoped token; the canonical identifier is never written to the transformed dataset.
5. All intermediate files use per-job encryption keys and expire quickly.
6. Operators see metrics and opaque task IDs, not data or result cells.

For higher-assurance customers, expose an OPRF/PSI ingestion mode as a slower tier, but do not pretend it is free. The interview win is to state which adversary the baseline handles.

### Key rotation without breaking joins

A naïve rotation makes old and new datasets unjoinable. Use versioned dual-token migration:

- New ingestions emit tokens for current key version `K2`.
- A controlled backfill reads old protected partitions and emits `K2` tokens.
- During migration, the planner permits joins only when a common token version exists.
- Manifests list available token versions and digests.
- After every authorized version is migrated and old jobs expire, revoke `K1` and garbage-collect its token columns.

Never allow the query engine to silently compare different normalization or key versions.

### Leakage that tokenization does not solve

- Frequency distributions can reveal popular identifiers.
- Dataset sizes and partition sizes leak coarse information.
- Query results can leak through differencing.
- A malicious data owner can inject known identifiers.
- Access patterns may reveal hot partitions.

Mitigations include minimum input cohort policies, padded partition buckets for sensitive rooms, rate limits, contribution bounds, query auditing, DP, and contractual governance. Tokenization is a join enabler, not a complete privacy proof.

### Revocation and long-running jobs

Jobs carry a short authorization lease, for example five minutes. The coordinator renews it from the room authority. If renewal fails:

- stop scheduling new tasks;
- allow running tasks to checkpoint encrypted intermediate output;
- block the privacy and result-publication stages; and
- cancel after a grace period.

The finalizer always reads current grants directly from the authoritative store. Thus a job may consume compute after revocation, but it cannot publish a new result.

### Observability without sensitive logs

Record:

- attestation success/failure and worker image digest;
- key capability issuance by room and key version;
- tokenization row counts and rejection counts;
- manifest and code digests;
- authorization lease renewal latency;
- every result-release decision.

Do not log join tokens, identifiers, SQL parameters, small group values, or result cells. Use synthetic canary rooms to test end-to-end correctness.

### Interview dialogue

**Interviewer:** Is an HMAC clean room truly private from the platform?

**Candidate:** Not absolutely. It protects parties from one another and limits ordinary operator/storage exposure, but the execution trust boundary can access key operations and protected plaintext. I would state that explicitly. OPRF, PSI, MPC, or homomorphic techniques can reduce platform trust for narrower workloads at significant cost.

**Interviewer:** Why scope tokens per room?

**Candidate:** It prevents the platform's stored representations from becoming a cross-customer tracking graph. The same email produces unrelated tokens in unrelated rooms.

## Deep dive 3: Make multi-terabyte execution reliable and fair

### Where the baseline breaks

A single coordinator assigning one task per dataset is fragile and slow. Worker loss restarts hours of work. A popular tenant can consume the entire shuffle network. Speculative retries can duplicate outputs, and skewed join keys can overload one partition.

### Plausible approaches

| Approach | Advantage | Problem |
|---|---|---|
| One monolithic query process | Simple semantics | Cannot scale or recover efficiently |
| General distributed SQL engine | Mature optimizer, shuffle, spill, vectorized execution | Needs strong sandboxing, multi-tenant governance, and privacy-stage integration |
| Custom map/shuffle pipeline | Tight control and simple approved operators | Expensive to build; weaker optimizer |
| Serverless function per partition | Elastic and isolated | Runtime, memory, shuffle, and cold-start limits for huge joins |

### Selection

Use a managed distributed SQL/compute engine as the physical executor, but put it behind a custom control plane that supplies only signed approved plans. Run privacy-sensitive stages in hardened worker pools and enforce platform-level admission, resource quotas, and output policy.

This avoids reinventing scan, shuffle, spill, joins, and vectorization while preventing tenants from submitting arbitrary engine code.

### Partitioning and skew

At ingestion, partition by the first bits of `room_join_token` and optionally date. A join of two datasets with matching token versions can colocate corresponding partitions and avoid a full repartition.

Skew still occurs when one token has many rows or a filter selects one huge partition. Detect it from safe sketches and task telemetry:

- split oversized token-prefix ranges into finer subranges;
- salt hot keys into multiple buckets for partial aggregation, then merge;
- apply contribution limits before wide shuffle where semantics allow;
- use broadcast joins only for genuinely small approved dimensions; and
- cap per-task bytes so one partition does not become a multi-hour straggler.

### Checkpointing and retry

Each task has a deterministic identity:

```text
task_id = hash(job_id, attempt_plan_version, stage_id, input_partition_set)
```

The task writes to `attempts/{attempt_id}/{stage}/{task_id}/{output_digest}`. The coordinator records a checkpoint only after validating the output manifest. Duplicate successful attempts are harmless; exactly one digest is selected for downstream consumption.

Checkpoint at shuffle boundaries, not after every row. Too-frequent checkpoints amplify object-store requests; too-rare checkpoints increase recomputation. Choose partitions targeting roughly 1–5 minutes of work and adapt based on observed throughput.

### Backpressure and admission

Admission evaluates at least four resources:

- estimated object-store read bytes;
- shuffle bytes;
- compute slot-seconds;
- protected-worker capacity.

The scheduler keeps separate queues for interactive-small, standard, and batch-large work. A job receives a signed resource grant; workers refuse tasks whose grant is expired or exceeds tenant scope.

When object storage throttles or shuffle disks fill, coordinators reduce task issuance rather than allowing unbounded queue growth. This is **backpressure**: slowing producers when downstream capacity is saturated.

### Caching: what is safe to reuse?

Caching is dangerous because it can bypass policy or privacy charging.

Safe candidates:

- immutable dataset manifests keyed by digest;
- compiled approved plans keyed by plan digest and engine version;
- encrypted scan blocks inside the same room and authorization domain;
- public schema metadata; and
- a completed noisy result for the exact same job ID.

Unsafe by default:

- raw joined rows across jobs;
- non-noisy aggregates reused under a different privacy account;
- results keyed only by SQL text while dataset or policy versions change;
- cross-room token dictionaries.

If semantic result caching is added, its key must include room, template version, canonical parameters, dataset manifest digests, privacy-account revision, authorization policy revision, and privacy receipt. A cache hit for a genuinely new DP release may still need budget treatment; the simplest safe policy is to reuse only the same logical release/job.

### Multi-region design

Give each room a home region for mutable policy, approvals, job metadata, and budget ledger. Replicate immutable dataset versions to approved compute regions asynchronously. Route submissions to the home region.

Why not active-active writes for a room? Membership revisions and budget charges are easier to reason about with one authority. The system can still be globally scalable by distributing rooms across regions.

Regional disaster recovery:

1. Metadata changes replicate through a consensus-backed or synchronously logged database to a paired region.
2. Budget ledger commits require durable replication before acknowledgment.
3. Immutable manifests and blobs are cross-region replicated and digest-verified.
4. On failover, fence the old region with an epoch.
5. New coordinators resume from durable checkpoints; workers with the old epoch cannot publish.

A **fencing epoch** is a monotonically increasing generation attached to leases and finalization calls. Even if an isolated old coordinator wakes up, the result service rejects its stale epoch.

### Failure modes

| Failure | Response |
|---|---|
| Worker dies mid-task | Lease expires; retry deterministic task elsewhere |
| Coordinator dies | Standby reconstructs DAG from job plan and checkpoints |
| Duplicate queue delivery | Idempotent transition and deterministic attempt/task IDs |
| Object store returns transient errors | Bounded exponential retry with jitter and circuit breaker |
| One join partition is skewed | Adaptive split/salt; straggler detection |
| Tenant exceeds quota | Pause admission; preserve checkpoints; expose reason |
| Region isolation | Fence old epoch and fail over only when authoritative metadata is safe |
| Privacy worker unavailable | Hold job before result release; never bypass the stage |

### Observability

Use metrics by tenant class and stage without high-cardinality raw IDs in the primary metrics system:

- queue delay, admission rejection, running jobs;
- bytes scanned, pruned, shuffled, spilled, and written;
- task latency distributions and straggler ratio;
- checkpoint age and retry count;
- object-store throttle rate;
- authorization renewal failures;
- suppressed-group count and DP finalization latency;
- budget reservations, commits, releases, and invariant failures.

Trace control-plane requests using opaque job IDs. Store detailed per-job execution events in access-controlled diagnostic storage with short retention.

### Interview dialogue

**Interviewer:** Why not cache every aggregate to save money?

**Candidate:** Because an aggregate is not safe independent of its provenance. Reusing a pre-noise aggregate under a different policy can leak data or evade accounting. I cache immutable manifests and compiled plans freely, but I reuse privacy-sensitive results only when the cache key represents the exact same authorized release.

**Interviewer:** A region is partitioned after starting jobs. What happens?

**Candidate:** It may continue checkpointing encrypted intermediate work only while its resource and authorization leases are valid, but it cannot publish after losing the room and budget authorities. Failover increments a fencing epoch, so stale coordinators cannot later expose a result.

---

# 7. Final design

## Concise final architecture

```mermaid
flowchart TD
    U["Analysts + data owners"] --> G["Authenticated API edge"]
    G --> C["Regional room control plane"]
    C --> D[("Transactional metadata + policy")]
    C --> B["Budget authority + ledger"]
    C --> J[("Durable job log + outbox")]
    J --> F["Fair admission + DAG coordinators"]
    F --> W["Attested tokenization/query/privacy workers"]
    W --> O[("Encrypted immutable data + checkpoints")]
    W --> R[("Encrypted safe results")]
    C --> T[("Append-only audit trail")]
    W --> T
```

### Final design in words

- A regional transactional control plane owns room membership, immutable template versions, dataset manifests, job state, idempotency records, and authorization revisions.
- Clients upload encrypted parts directly to object storage. Hardened workers validate, tokenize identifiers with room-scoped versioned keys, partition data, and publish an immutable manifest.
- Templates are constrained logical plans approved by every required data owner via a canonical digest.
- Query submission binds immutable versions and strongly reserves differential-privacy budget before enqueueing.
- A fair scheduler admits work by scan bytes, shuffle, compute, and protected-worker capacity.
- A distributed engine performs scans, joins, contribution bounding, and aggregation with deterministic tasks and checkpointed stage outputs.
- Hardened privacy workers suppress small groups, add deterministic-per-release noise, and write an encrypted result.
- An idempotent finalizer rechecks authorization, commits the budget receipt, publishes one visible result, and records an audit event.
- Rooms have one mutable home region; immutable data is replicated. Short leases and fencing epochs prevent stale regions or revoked jobs from publishing.

## Requirements check

| Requirement | How the design satisfies it |
|---|---|
| Publish governed versioned datasets | Direct multipart upload, asynchronous validation/tokenization, immutable manifests, atomic publication |
| Approve safe templates | Typed constrained plans, digest-based multi-owner approvals, immutable versions |
| Run privacy-safe analytics | Authorized jobs, thresholding, contribution bounds, DP ledger, protected result finalization |
| 50,000 jobs/day and 2,000 concurrent | Asynchronous durable jobs, horizontal coordinators/workers, byte-aware fair admission |
| 100 TB datasets | Columnar object storage, partition pruning, distributed joins, spill, checkpoints |
| Strong permission and budget correctness | Home-region authority, linearizable policy revisions, serializable budget ledger, fail-closed submission |
| Reliability | Outbox, idempotency, deterministic tasks, checkpoint recovery, reconciliation, fencing epochs |
| Security and privacy | Room-scoped keyed tokens, protected workers, encrypted artifacts, no raw export, suppression, DP, audit |
| Control-plane latency | Small transactional requests return before asynchronous work; read replicas/caches for immutable metadata |
| Tenant isolation | Separate queues, quotas, weighted scheduling, resource grants, per-room key and storage boundaries |

## A polished two-minute closing statement

> “The final system separates a strongly governed control plane from a horizontally scalable data plane. Data owners publish immutable, room-tokenized snapshots and approve immutable query plans. Submission revalidates policy, binds exact inputs, and serializably reserves privacy budget. A byte-aware scheduler runs deterministic, checkpointed tasks on a distributed engine; protected workers perform contribution bounding, suppression, and noise addition. Publication is idempotent, authorization is checked again, and only the privacy-safe result becomes visible. The system chooses consistency over availability for permission and budget decisions, while immutable data reads and progress reporting remain highly available. The biggest residual tradeoff is trust in the protected execution boundary; PSI, OPRF, MPC, or homomorphic techniques can reduce that trust for narrower workloads at higher cost.”

---

## Realistic interviewer follow-up questions with strong sample answers

### 1. “Why not let users submit SQL and inspect the query afterward?”

**Strong answer:**  
“Post-hoc inspection is too late and SQL is difficult to constrain safely when it includes user-defined functions, nested subqueries, and optimizer rewrites. I would expose a typed logical-plan DSL or a deliberately small SQL subset, compile it to a canonical plan, statically verify allowed datasets, columns, joins, filters, contribution bounds, and output shapes, and have owners approve the plan digest. Advanced SQL can be added only if it compiles to the same safe intermediate representation.”

### 2. “What does differential privacy add beyond a minimum group size?”

**Strong answer:**  
“Thresholds prevent direct tiny-cohort output but not differencing attacks across many overlapping large cohorts. Differential privacy bounds how much the output distribution can change because of one protected person's data. To make that meaningful, I must bound each person's contribution, calibrate noise, and account for repeated releases with a strongly consistent privacy ledger.”

### 3. “Can cancellation refund privacy budget?”

**Strong answer:**  
“Only if no privacy-sensitive result was released. A reservation can be released when execution fails or is canceled before publication. Once a result is externally visible, the charge is committed and never refunded, even if the caller says it did not use the result.”

### 4. “What if the client times out while submitting?”

**Strong answer:**  
“The client retries with the same idempotency key. The service stores the request hash and original response transactionally. It returns the existing job for the same request and rejects a different request using that key. Budget reservation is unique by job, so the retry cannot double-charge.”

### 5. “How do you keep a revoked analyst from using a presigned result URL?”

**Strong answer:**  
“Use short-lived URLs created only after a current authorization check, preferably fronted by a download service or CDN signed-cookie check. Revocation invalidates new issuance; for stricter response, use very short expiries and a revocation-aware edge token. The object is encrypted and not public, so knowing its path is insufficient.”

### 6. “How do you delete one person's data from immutable snapshots?”

**Strong answer:**  
“Maintain an encrypted deletion/tombstone index keyed by the room token and mark affected versions non-executable immediately. Asynchronously rewrite impacted partitions into a new version, verify deletion, and retire old encryption keys and manifests according to retention policy. Existing results may be retained only under the contractual/legal policy; future execution must use a compliant version.”

### 7. “How would you support three or more data owners?”

**Strong answer:**  
“The room membership and approval model already supports N owners. The template compiler derives every dataset owner touched and requires their approval. Physical planning may join pairwise or use a common room token. Privacy policy should define the protected population and contribution bounds across all sources; budget accounts cannot be scoped only to the submitting organization.”

### 8. “Could cached results leak information after data changes?”

**Strong answer:**  
“Yes. The cache key must bind immutable manifest digests, template and policy versions, canonical parameters, authorization revision, and privacy receipt. I would initially reuse only the exact same logical job release. A new dataset version or new release creates a new key and undergoes fresh authorization and accounting.”

### 9. “How do you test privacy controls?”

**Strong answer:**  
“Use compiler property tests that prove disallowed operators cannot enter the physical plan, golden tests for contribution bounding and noise calibration, concurrency tests for ledger overspend, replay tests for deterministic retries, and red-team differencing scenarios. Synthetic canary rooms exercise the production path without customer data. Audit every binary and plan digest used for a release.”

### 10. “Would you store metadata in a NoSQL database?”

**Strong answer:**  
“The global volume is manageable, while transactions across approvals, idempotency, job state, outbox rows, and policy revisions are valuable. I would start with a relational database, partition rooms across regional shards, and archive terminal telemetry. The budget ledger may use a dedicated serializable database. NoSQL becomes attractive for append-heavy task telemetry, not as a blanket replacement.”

### 11. “What happens if noise is added twice during retry?”

**Strong answer:**  
“The visible release is keyed by one budget reservation, and the secure random stream is derived from that reservation plus the canonical cell coordinate and mechanism version. A retry recreates the same noisy artifact. The finalizer publishes only one digest for the job. Independent noise requires a new job and new budget charge.”

### 12. “How would you reduce cost?”

**Strong answer:**  
“First improve partition pruning and colocated token partitioning because avoided bytes beat faster bytes. Then compact small files, reuse approved compiled plans and safe scan caches, autoscale by queued byte-seconds, use lower-cost batch pools for large jobs, and expose cost estimates before admission. I would not reuse raw or pre-noise intermediates across privacy boundaries merely to save compute.”

### 13. “What if one party uploads deliberately malformed or adversarial data?”

**Strong answer:**  
“Treat every input as hostile. Validate file format and schema in sandboxes, cap decompression ratios and row/field sizes, scan for formula or parser exploits, enforce contribution bounds independent of declared statistics, quarantine abnormal token distributions, and isolate tenant compute. Approval does not make bytes trusted.”

### 14. “Can an old isolated region release a result after failover?”

**Strong answer:**  
“No. Failover increments the room's fencing epoch. Budget commits, authorization renewals, and result publication require the current epoch. Old workers may hold encrypted temporary output, but finalization rejects their stale generation.”

### 15. “How would streaming data change the design?”

**Strong answer:**  
“I would introduce immutable micro-batch or table-snapshot versions with watermarks, then bind each query to a consistent cutoff. The difficult parts are cross-owner watermark alignment, late data, deletion propagation, and repeated-release accounting. I would preserve immutable version semantics rather than let a long query observe an evolving table.”

---

## Common pitfalls

1. **Starting with cryptography before clarifying the trust model.** State who must be protected from whom; otherwise “private” is undefined.
2. **Using plain hashes for email or phone.** Low-entropy identifiers are guessable and a global token enables cross-room tracking.
3. **Treating a minimum cohort size as a complete privacy guarantee.** Repeated overlapping queries enable differencing.
4. **Saying “exactly once” without defining the effect.** Use at-least-once tasks, deterministic outputs, one budget receipt, and one visible result.
5. **Charging privacy budget in an eventually consistent cache.** Concurrent overspend is a correctness and security failure.
6. **Allowing arbitrary SQL too early.** Begin with a constrained plan language that can be statically analyzed and approved.
7. **Letting policy edits mutate running-job semantics.** Bind immutable versions and authorization revisions; recheck before result release.
8. **Caching pre-noise aggregates across jobs.** Cache keys and reuse rules must preserve authorization and privacy accounting.
9. **Designing for submission QPS instead of scan and shuffle bytes.** The control plane is modest; the data plane dominates.
10. **Ignoring contribution bounding.** Differential-privacy noise calibration is meaningless without a sensitivity bound.
11. **Logging sensitive parameters, tokens, or small-group values.** Observability must use opaque IDs, aggregates, and synthetic canaries.
12. **Assuming revocation instantly stops every CPU.** Use short leases, stop new tasks, fence publication, and explain the bounded window.
13. **Using one active-active mutable authority per room without conflict semantics.** Home-region ownership simplifies approvals and budget correctness.
14. **Overpromising trusted execution.** Attestation reduces ordinary exposure but does not eliminate hardware, side-channel, or platform trust.
15. **Drawing ten services before completing one request path.** First make publish, approve, execute, and retrieve work end to end; then harden the load-bearing boundaries.

## Final interview checklist

Before stopping, verify that you have explicitly covered:

- the adversary and trust boundary;
- three prioritized functional requirements;
- quantified scale and latency;
- consistency for policy and privacy budget;
- immutable dataset and template versions;
- identity derived from authentication;
- asynchronous ingestion and query interfaces;
- byte-driven scale estimates;
- room-scoped join tokens and key rotation;
- contribution bounding, thresholding, and DP accounting;
- retries, checkpoints, idempotency, and reconciliation;
- tenant fairness and backpressure;
- revocation and result-release fencing; and
- the tradeoff between general query capability and stronger cryptographic privacy.
