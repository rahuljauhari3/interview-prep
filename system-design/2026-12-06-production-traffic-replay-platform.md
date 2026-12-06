# Design a Privacy-Safe Production Traffic Replay Platform

**Difficulty:** Senior / Staff-leaning  
**Primary themes:** large-scale capture, durable queues, object storage, privacy, replay isolation, consistency, reliability, observability  
**Interview time budget:** roughly 45 minutes  
**Educational walkthrough:** intentionally more detailed than what you would say in 45 minutes

This walkthrough follows the public [Hello Interview delivery framework](https://www.hellointerview.com/learn/system-design/in-a-hurry/delivery): establish requirements, name the core entities, define the interface, optionally describe the processing flow, build the simplest complete design one operation at a time, and then use deep dives to harden the weak points. The explanations, assumptions, APIs, dialogue, and design decisions below are original.

---

## Interviewer prompt

> Design a multi-tenant platform that captures a controlled sample of production HTTP traffic and later replays it against a candidate version of a service. Engineers use the results to find functional regressions and latency changes before sending real users to the candidate.
>
> The platform must protect production availability and sensitive data. Replayed requests must not create real external side effects.

Typical use cases include validating a new search ranking service, checking an API rewrite, comparing serialization changes, or load-testing a candidate deployment with realistic request shapes.

## Targeted clarifying questions and assumed interviewer answers

**Candidate:** “Are we replaying synchronous HTTP request-response traffic, asynchronous events, or both?”  
**Interviewer:** “Focus on HTTP and gRPC-style unary requests. You may mention how the design could later support event streams.”

**Candidate:** “Do we replay each request immediately as shadow traffic, or store a capture and run it later?”  
**Interviewer:** “Store first and run later. A replay may start minutes or days after capture. Live shadowing can be a follow-up.”

**Candidate:** “Do we need exact user-session order?”  
**Interviewer:** “Some campaigns are stateless and do not. Others need per-session order, but global ordering is unnecessary.”

**Candidate:** “What counts as a comparison?”  
**Interviewer:** “Compare status, selected headers, normalized response bodies, and latency. Tenants can supply ignore paths and tolerances.”

**Candidate:** “May replay reach production databases or third-party services?”  
**Interviewer:** “No. Candidate services run in an isolated replay environment. External side effects must be blocked or replaced with approved stubs.”

**Candidate:** “How should secrets and personally identifiable information be handled?”  
**Interviewer:** “Raw authorization credentials must never be stored. Tenant-defined structured redaction is required. The platform should also provide conservative detectors and fail closed for routes without an approved policy.”

**Candidate:** “What scale should I design for?”  
**Interviewer:** “Across all tenants, production peaks at 10 million requests per second. Capture at most 0.1% globally, with tenant and route limits. A large replay can target 100,000 requests per second.”

**Candidate:** “What retention and availability do we need?”  
**Interviewer:** “Default capture retention is seven days. Campaign metadata and aggregate results remain for 90 days. The control plane should be highly available, but replay can pause during failures. Production requests must never wait for this platform.”

**Candidate:** “Can users manually edit captured payloads?”  
**Interviewer:** “Not in the core scope. They can define transformations and comparison rules through versioned policies.”

**Candidate:** “Do we promise that every selected request is captured and replayed exactly once?”  
**Interviewer:** “No. Capture is best effort and replay execution is at least once internally. User-visible results must deduplicate attempts.”

### Scope boundary

In scope:

- configure capture policies by tenant, service, route, and sampling rule;
- capture approved request/response envelopes without affecting production latency;
- create, pause, resume, and cancel replay campaigns;
- replay safely against one candidate target;
- compare candidate responses with captured baselines;
- expose progress, aggregates, and drill-down samples;
- enforce tenancy, retention, audit, quotas, and deletion.

Out of scope for the core design:

- automatically deciding whether a deployment is safe;
- mutating captured payloads by hand;
- faithfully reproducing browser connections, streaming RPCs, or packet timing;
- replaying writes into production dependencies;
- generating synthetic traffic when no capture exists;
- full distributed tracing, although trace IDs may be carried as correlation metadata.

> **What I would say aloud:** “The product is a store-and-replay validation system, not an inline proxy. My hard boundary is that production never depends on it, and the replay network cannot reach production or arbitrary internet destinations.”

---

# 1. Requirements (~5 minutes)

## 1.1 Core functional requirements

Prioritize three:

1. **Capture a policy-controlled sample safely.** An authorized tenant configures which routes may be captured, a maximum sampling rate, size limits, and versioned redaction rules. Capture produces a sanitized immutable record or drops it; it never blocks production.
2. **Run a bounded replay campaign.** An engineer chooses a capture dataset, candidate target, rate, concurrency, ordering mode, and comparison policy. The system dispatches sanitized requests, supports pause/resume/cancel, and never sends them outside the approved replay environment.
3. **Compare and inspect results.** The platform compares baseline and candidate outputs using deterministic normalization, aggregates mismatch and latency distributions, and exposes representative examples without revealing redacted values.

Useful secondary requirements:

- preview a policy against test fixtures before activation;
- delete captures promptly when a tenant or compliance workflow requests deletion;
- audit all policy, campaign, and privileged result access;
- retain immutable policy versions so an old capture can be interpreted later.

## 1.2 Quantified non-functional requirements

1. **Zero production-path dependency:** capture work added at the proxy is bounded to a target **p99 below 1 ms CPU-equivalent overhead**, with a local circuit breaker. If buffers, collectors, or policies are unhealthy, capture drops and the real request continues.
2. **Scale:** observe **10 million production requests/s peak**, select at most **0.1% = 10,000 captures/s**, and sustain **100,000 replay requests/s** for a large campaign. Support 10,000 tenants and 100 concurrent campaigns.
3. **Durability and correctness:** once a sanitized capture receives a durable acknowledgement, lose fewer than **1 in 100 million** records. Campaign result accounting is effectively once per logical replay item even though attempts may repeat.
4. **Latency:** control APIs p99 below **300 ms**; campaign start begins dispatch within **60 seconds** for a prepared dataset; progress is no more than **10 seconds stale**. Replay latency itself is measured rather than hidden behind an API SLO.
5. **Availability:** control plane **99.95%** monthly; capture is best effort and fail-open for application traffic; replay execution may pause safely and resume without corrupting results.
6. **Retention and deletion:** capture bodies expire after **7 days** by default, metadata/results after **90 days**, and an explicit tenant deletion request removes active access within **15 minutes**, followed by object-store lifecycle deletion.

## 1.3 Scale estimates that affect design

We estimate only where arithmetic changes a component choice.

Assume an average sanitized envelope of 8 KiB including selected request and baseline response fields:

\[
10{,}000\ \text{captures/s} \times 8\ \text{KiB} \approx 78\ \text{MiB/s}
\]

Per day:

\[
78\ \text{MiB/s} \times 86{,}400 \approx 6.6\ \text{TiB/day}
\]

Seven hot-retention days are roughly 46 TiB before replication and compression. JSON and headers often compress well; at 2.5:1, object storage holds about 18 TiB of compressed bodies. This is too large for a relational database but routine for partitioned object storage. The relational store should hold manifests and state, not each body.

At 100,000 replay requests/s, if the candidate averages 50 ms, Little’s Law gives:

\[
100{,}000\ \text{requests/s} \times 0.05\ \text{s} = 5{,}000\ \text{in-flight requests}
\]

At p99 500 ms during degradation, concurrency can reach 50,000. Therefore workers need explicit concurrency limits and adaptive rate control; “one thread per request” is not a serious design.

If each logical result summary is 500 bytes, 100,000/s yields 50 MB/s. Store per-item details in compressed columnar result files and keep only rollups plus sampled mismatch references in the metadata database.

> **What I would say aloud:** “The estimates make two choices concrete: bodies and detailed results go to object storage, while a relational control store owns campaign state. Replay requires asynchronous workers with bounded concurrency, not synchronous API servers.”

## 1.4 Consistency and availability contract

This system needs different contracts for different planes.

| Plane | Contract | Reason |
|---|---|---|
| Production request | Application availability wins; capture may drop | Validation must never break production |
| Capture policy activation | Strongly consistent version publication; proxies may converge within 30 seconds | A request must be labeled with the exact policy version used |
| Sanitized record | Immutable after durable acceptance | Reproducibility and auditability |
| Campaign state | Linearizable state transition per campaign | Prevent two coordinators from concurrently changing ownership or terminal state |
| Replay execution | At-least-once attempts, effectively-once logical result | Network ambiguity makes exactly-once execution unrealistic |
| Progress/aggregates | Eventual, at most 10 seconds stale | Cheap scalable reads are more valuable than transactionally exact counters |
| Pause/cancel | Bounded, not instantaneous; stop new dispatch within 10 seconds | Already in-flight requests may finish safely |
| Per-session replay | Ordered within a session partition when requested | Global order is unnecessary and expensive |

The replay platform never promises that the candidate sees exactly one request. The approved replay target must be idempotent or side-effect-free, and the platform deduplicates **result accounting**, not arbitrary candidate computation.

---

# 2. Core entities (~2 minutes)

Following the framework, name the nouns before inventing every column.

- **Tenant** — isolation, quotas, retention, keys, and authorization boundary.
- **CapturePolicy** — versioned selection, redaction, size, and route rules.
- **CaptureRecord** — immutable sanitized request plus baseline response metadata/body references.
- **CaptureDataset** — a stable manifest selecting records for replay.
- **ReplayTarget** — an approved service identity and isolated destination, not an arbitrary URL.
- **ReplayCampaign** — desired rate, ordering mode, state, and policy versions.
- **ReplayItem** — one logical record assigned to a campaign.
- **ReplayAttempt** — a physical network execution, which may repeat.
- **ComparisonPolicy** — normalization, ignored fields, tolerances, and semantic comparator version.
- **ComparisonResult** — logical outcome and latency, with drill-down references.

Do not fully normalize the schema yet. Fields will appear beside the component that needs them.

> **What I would say aloud:** “The important distinction is between a replay item and an attempt. The item is the logical unit counted once; attempts are transport retries and can be many.”

---

# 3. API and system interface (~5 minutes)

Use REST for the operator-facing control plane and a compact streaming protocol between proxies and collectors. As Hello Interview’s guidance notes, identity should come from authentication rather than a caller-supplied user or tenant field.

Every request carries an OAuth access token or workload identity. The gateway derives `principal_id`, `tenant_id`, and roles from verified claims. A client cannot submit `tenant_id` in the body to escape its boundary.

## 3.1 Create and validate a capture policy — FR1

```http
POST /v1/capture-policies
Authorization: Bearer <token>
Idempotency-Key: 01J...
Content-Type: application/json

{
  "service": "catalog-api",
  "route_match": {"method": "POST", "template": "/v2/search"},
  "sample": {"basis_points": 5, "max_records_per_second": 300},
  "limits": {"max_request_bytes": 65536, "max_response_bytes": 262144},
  "redaction": {
    "drop_headers": ["authorization", "cookie", "set-cookie"],
    "json_rules": [
      {"path": "$.user.email", "action": "TOKENIZE"},
      {"path": "$.payment", "action": "DROP"}
    ],
    "unknown_content_type": "DROP_BODY"
  }
}
```

```json
{
  "policy_id": "cp_8f2",
  "version": 1,
  "state": "DRAFT",
  "validation": {"status": "PENDING"}
}
```

Validation uses tenant-provided fixtures and platform scanners. Activation is explicit:

```http
POST /v1/capture-policies/cp_8f2/versions/1/activations
If-Match: "draft-etag"
```

Response:

```json
{"state":"ACTIVE","activated_at":"2026-12-06T05:10:00Z","propagation_deadline":"2026-12-06T05:10:30Z"}
```

Why activation is a resource: it creates an auditable state transition and supports optimistic concurrency. A new edit creates version 2; it never mutates version 1.

## 3.2 Build a stable dataset

```http
POST /v1/capture-datasets
Idempotency-Key: 01J...

{
  "name": "catalog-search-dec06",
  "source": {
    "service": "catalog-api",
    "captured_from": "2026-12-06T04:00:00Z",
    "captured_to": "2026-12-06T05:00:00Z",
    "routes": ["POST /v2/search"]
  },
  "selection": {
    "max_records": 5000000,
    "stratify_by": ["route", "baseline_status_class"],
    "session_key": "token:user_session"
  }
}
```

```json
{"dataset_id":"ds_31","state":"BUILDING","estimated_records":4820000}
```

The manifest freezes record IDs and object ranges. Later retention deletion can make the dataset `EXPIRED`; a manifest is not permission to retain data forever.

## 3.3 Create and control a replay campaign — FR2

```http
POST /v1/replay-campaigns
Idempotency-Key: 01J...

{
  "name": "catalog-v43-validation",
  "dataset_id": "ds_31",
  "target_id": "rt_catalog_v43_staging",
  "comparison_policy_id": "cmp_12",
  "rate": {"requests_per_second": 20000, "max_concurrency": 5000},
  "ordering": {"mode": "PER_SESSION", "max_session_gap_ms": 30000},
  "timeouts": {"request_ms": 2000},
  "retry": {"max_attempts": 2, "retry_on": ["CONNECT_ERROR"]}
}
```

```json
{
  "campaign_id": "rc_904",
  "state": "VALIDATING",
  "policy_versions": {"comparison": 7, "egress": 4}
}
```

Commands are conditional transitions:

```http
POST /v1/replay-campaigns/rc_904/transitions
If-Match: "campaign-version-3"

{"to":"RUNNING"}
```

Valid paths include `VALIDATING -> READY -> RUNNING <-> PAUSED`, then `COMPLETED`, `FAILED`, or `CANCELED`. A completed campaign cannot return to running; create a new campaign to preserve reproducibility.

## 3.4 Read progress and comparison results — FR3

```http
GET /v1/replay-campaigns/rc_904
```

```json
{
  "campaign_id": "rc_904",
  "state": "RUNNING",
  "progress": {
    "total_items": 4820000,
    "terminal_items": 3104420,
    "succeeded": 3099001,
    "transport_failed": 5419,
    "as_of": "2026-12-06T05:22:10Z"
  },
  "comparison": {
    "exact_match_rate": 0.9731,
    "semantic_match_rate": 0.9918,
    "candidate_p50_ms": 42,
    "candidate_p99_ms": 318,
    "baseline_p50_ms": 39,
    "baseline_p99_ms": 260
  }
}
```

Drill-down uses cursor pagination:

```http
GET /v1/replay-campaigns/rc_904/results?class=BODY_MISMATCH&route=POST%20%2Fv2%2Fsearch&limit=50&cursor=...
```

The response shows redacted normalized diffs and opaque record references. Reading a body-bearing sample is separately authorized and audited.

## 3.5 Internal capture envelope

The proxy sends a sanitized envelope to a node-local collector:

```json
{
  "capture_id": "018f...",
  "tenant_key": "tk_19",
  "service": "catalog-api",
  "route_id": "r_82",
  "policy_id": "cp_8f2",
  "policy_version": 1,
  "captured_at_unix_nanos": 1796533412123456789,
  "session_token": "HMAC_k(...)",
  "request": {"method":"POST","path":"/v2/search","headers":{},"body_ref":"inline-or-chunk"},
  "baseline": {"status":200,"headers":{},"body_ref":"inline-or-chunk","latency_us":39120},
  "redaction_summary": {"fields_tokenized":1,"fields_dropped":1}
}
```

`tenant_key` is an internal opaque routing key. The proxy never trusts tenant identity from an application header.

---

# 4. Data flow (~5 minutes, useful here)

This is a processing pipeline, so state the flow before drawing components.

## Capture flow

1. The edge or service proxy receives an ordinary production request.
2. It loads a signed, versioned policy from local memory and makes a deterministic sampling decision.
3. If selected, it copies bounded bytes into an independent buffer while the real request continues.
4. A local sanitizer drops forbidden headers, applies structured transformations, scans allowed fields, and attaches the exact policy version.
5. The node collector batches sanitized envelopes to a durable regional capture log.
6. Ingest workers validate again, write compressed partition files to object storage, and commit manifest/index entries.
7. A dataset builder selects immutable record references and writes a dataset manifest.

## Replay flow

1. The control plane validates that dataset, target, policies, quotas, and network isolation are compatible.
2. A planner partitions manifest records by session token when ordering is required, or by hash for maximum parallelism.
3. A scheduler leases partitions to replay workers under tenant and campaign rate limits.
4. A worker reads and decrypts a bounded object range, applies deterministic replay transformations, and sends the request through a restricted egress proxy.
5. The worker stores the candidate response in bounded form and emits an attempt event.
6. A comparator normalizes baseline and candidate responses, produces one logical result, and updates asynchronous rollups.
7. Reconcilers find expired leases, missing results, orphaned objects, and stuck campaigns.

> **What I would say aloud:** “I separate capture, replay, and comparison. That keeps production isolation, transport retries, and CPU-heavy diffs from sharing one failure domain.”

---

# 5. High-level design (~10–15 minutes)

Start with the smallest complete path and add components only when an operation needs them.

## 5.1 Compact architecture

```mermaid
flowchart TB
    subgraph Production["Production data plane"]
        P["Service proxy\nlocal policy + sampler"] --> A["Real application"]
        P -. "bounded sanitized copy" .-> C["Node collector"]
    end

    C --> L[("Regional capture log")]
    L --> I["Capture ingest + compaction"]
    I --> O[("Encrypted object storage")]
    I --> M[("Metadata DB\npolicies, manifests, campaigns")]

    U["Engineer / CI"] --> G["Control API"]
    G --> M
    G --> S["Planner + fair scheduler"]
    S --> Q[("Partition work queues")]

    Q --> W["Replay workers"]
    O --> W
    W --> E["Restricted egress proxy"]
    E --> T["Isolated candidate target"]
    W --> R[("Attempt/result log")]
    R --> X["Comparator + rollups"]
    X --> O
    X --> M
```

The dashed production branch is deliberately non-blocking. There is no arrow from a capture dependency back to the application response.

## 5.2 Operation 1: publish a capture policy

The **Control API** authenticates the principal, checks tenant roles and quotas, and writes a draft to a transactional metadata database.

Relevant fields now become clear:

```text
CapturePolicy(
  tenant_id, policy_id, version, service_id, route_match,
  sample_basis_points, max_rps, byte_limits,
  redaction_program_ref, redaction_program_digest,
  state, created_by, created_at, activated_at
)
```

A policy compiler converts human-readable JSONPath/header rules into a bounded deterministic program. It rejects unbounded regexes, unsupported content types, ambiguous transformations, and policies that retain credentials. Validation runs against fixtures and synthetic secret canaries.

On activation, the database transaction writes:

- immutable policy version state `ACTIVE`;
- an audit row;
- an outbox event `CapturePolicyActivated`.

A relay publishes the event to regional policy distributors. Proxies retrieve a signed snapshot, verify its digest, and atomically swap the local version. They keep the previous snapshot briefly for rollback.

Why a database outbox? Writing the policy and publishing a message as two independent operations creates a dual-write hole. The outbox record is committed with the policy; duplicate publication is harmless because version application is idempotent.

**Response:** activation returns once the authoritative version commits, not after every proxy receives it. The response includes a propagation deadline and status endpoint.

**Interviewer:** “What if a proxy is stale?”  
**Candidate:** “Every record carries the policy version actually used. A proxy beyond the allowed staleness stops capturing for that route; it does not guess with an old privacy policy.”

## 5.3 Operation 2: capture one request

The **service proxy** has a local immutable policy map keyed by trusted service identity plus normalized route ID. For each request:

1. If no approved policy exists, do nothing.
2. Enforce a local token bucket for the route and tenant.
3. Sample deterministically using a hash of request ID and policy version. Determinism makes sampling stable across proxy retries.
4. Copy only configured headers and at most the byte limit. Never copy `Authorization`, cookies, TLS material, or infrastructure identity tokens.
5. Continue the real upstream request independently.
6. When the baseline response returns, add selected response fields and latency.
7. Offer the envelope to a bounded single-producer/single-consumer buffer. If full, increment a drop counter and discard.

The **node collector** batches records and persists them to the **regional capture log**. The proxy-to-collector channel is local and authenticated. The collector can spool a small encrypted segment on local disk, but the disk cap is strict; when full, it drops oldest unacknowledged capture batches rather than affecting the host.

The regional log is partitioned by `hash(tenant_id, service_id)` so a noisy tenant can be isolated and consumer scaling is straightforward. Capture has no global ordering requirement.

**Capture ingest workers** perform defense-in-depth validation:

- verify policy digest and allowed schema;
- reject forbidden headers even if the proxy had a bug;
- enforce tenant bytes/s and retention class;
- assign object partition path by tenant/date/hour/service;
- write compressed blocks containing thousands of envelopes;
- commit a manifest only after object storage confirms the block.

Relevant durable metadata:

```text
CaptureBlock(
  tenant_id, block_id, object_key, object_etag,
  min_captured_at, max_captured_at, record_count,
  policy_versions, encryption_key_version,
  expires_at, state
)

CaptureIndex(
  tenant_id, capture_id, block_id, byte_offset, byte_length,
  service_id, route_id, captured_at, session_token,
  baseline_status_class, policy_id, policy_version
)
```

At the largest scale, `CaptureIndex` need not contain every record in an OLTP database. It can be a compact partitioned index or columnar manifest in object storage, with only block-level metadata in SQL. Dataset builders predicate-push into those manifests.

**Response/state:** capture is invisible to the application caller. Operationally, a record becomes durable when the log or committed block owns it, depending on the chosen acknowledgement boundary.

## 5.4 Operation 3: build a dataset

The **Dataset Builder** resolves a query into a stable manifest. It reads block metadata, prunes by tenant/time/service, scans compact indexes, applies stratified sampling, and writes a sorted list of record references.

```text
CaptureDataset(
  tenant_id, dataset_id, state, query_digest,
  manifest_ref, manifest_etag, record_count,
  min_capture_time, max_capture_time,
  required_policy_versions, expires_at, created_by
)
```

For `PER_SESSION` ordering, the manifest groups by `session_token` and sorts each group by captured time plus capture ID as a deterministic tie-breaker. This is not proof of causal order; it is the best reconstruction from captured observations.

A dataset becomes `READY` only after the manifest object and its checksum are durable. If referenced records expire before campaign completion, the dataset becomes `EXPIRED` and new campaigns are rejected.

## 5.5 Operation 4: start and execute a campaign

The **Control API** writes a campaign in `VALIDATING` state. A validator checks:

- target belongs to the tenant and is marked replay-safe;
- service identity matches the captured service contract;
- candidate network policy denies production CIDRs and arbitrary internet;
- dataset has not expired;
- comparison and transformation versions exist;
- tenant quota can admit the requested rate;
- projected cost is within budget.

Relevant fields:

```text
ReplayCampaign(
  tenant_id, campaign_id, dataset_id, target_id,
  comparison_policy_id, comparison_policy_version,
  transform_policy_version, ordering_mode,
  requested_rps, admitted_rps, max_concurrency,
  state, state_version, created_by, started_at, terminal_at
)

ReplayPartition(
  campaign_id, partition_id, manifest_range,
  session_bucket, state, lease_owner, lease_epoch,
  lease_expires_at, next_item_offset, completed_count
)
```

The **Planner** makes partitions. Stateless campaigns use balanced contiguous ranges. Ordered campaigns hash sessions to partitions; one worker processes a given session serially while many sessions run concurrently.

The **Fair Scheduler** applies hierarchical limits:

1. global replay capacity;
2. per-region capacity;
3. per-tenant weighted fair share;
4. per-campaign token bucket and concurrency cap;
5. per-target health limit.

It places partition leases on work queues. A **Replay Worker** uses compare-and-set to acquire `(partition_id, lease_epoch)`, then:

1. range-reads encrypted capture blocks;
2. verifies checksums and expiry;
3. reconstructs the request using the versioned transform policy;
4. replaces identity with a replay-only service credential;
5. adds `Replay-Campaign-Id`, `Replay-Item-Id`, and attempt headers;
6. sends through the restricted egress proxy;
7. records bounded candidate status, headers, body, latency, and transport error;
8. emits an attempt event before advancing its durable checkpoint.

The target response is never returned to an end user.

## 5.6 Operation 5: compare results

Comparison is asynchronous because JSON canonicalization, protobuf decoding, image hashes, or tenant plug-ins can be CPU-heavy.

```text
ReplayItem(
  campaign_id, item_id, capture_id, partition_id,
  ordinal, logical_state, winning_attempt_id
)

ReplayAttempt(
  campaign_id, item_id, attempt_id, attempt_no,
  lease_epoch, started_at, finished_at,
  transport_status, candidate_status, latency_us,
  candidate_object_ref
)

ComparisonResult(
  campaign_id, item_id, comparator_version,
  result_class, status_match, header_match,
  body_match, semantic_score, latency_delta_us,
  diff_object_ref, finalized_at
)
```

The **Comparator**:

1. loads baseline and candidate bounded responses;
2. applies the exact versioned normalization policy;
3. removes approved nondeterministic fields such as request IDs or timestamps;
4. canonicalizes structured bodies;
5. applies numeric and set-order tolerances;
6. classifies `EXACT_MATCH`, `NORMALIZED_MATCH`, `BODY_MISMATCH`, `STATUS_MISMATCH`, `TIMEOUT`, or `UNCOMPARABLE`;
7. atomically inserts a result under unique key `(campaign_id, item_id, comparator_version)`.

Duplicate attempt events can race, but only one logical result becomes current. The comparator may retain alternate attempt diagnostics without incrementing terminal counters twice.

Rollup consumers update route/status/error histograms and latency sketches. Those rollups are eventual. The exact logical result set remains the source of truth for final recomputation.

## 5.7 Operation 6: pause, resume, cancel, and read

A transition request executes a conditional update on `state_version`. The scheduler watches campaign state:

- `PAUSED`: issue no new leases; workers finish or checkpoint current items;
- `CANCELED`: stop dispatch, revoke leases, and mark undispatched items canceled;
- `RUNNING`: resume from partition checkpoints;
- `COMPLETED`: set only when all partitions are terminal and result reconciliation passes.

The read API uses a Redis-like cache for campaign summaries, but SQL is authoritative. Progress consumers publish cache updates every few seconds. Cache keys include `tenant_id` and campaign version to prevent cross-tenant or stale-state confusion.

---

# 6. Deep dives (~10–15 minutes)

Choose three. Each begins with where the baseline fails, compares options, selects one, and evolves the design.

## Deep dive A: protect production and sensitive data

### Where the baseline breaks

A naive sidecar that serializes every request, calls a remote redaction service, and synchronously uploads it creates four unacceptable risks:

- collector slowness adds user latency;
- copying large bodies causes CPU and memory pressure;
- credentials or PII leak before redaction;
- a policy bug captures a route that was never approved.

### Plausible approaches

| Approach | Advantages | Problems |
|---|---|---|
| Capture raw traffic centrally, redact later | Simple proxy; flexible future processing | Raw secrets leave the workload; largest blast radius; unacceptable default |
| Redact synchronously with a remote service | Central policy logic | Adds production dependency and latency; network failure behavior is dangerous |
| Redact locally in proxy/collector with compiled policy | Bounded latency; raw data stays local; fail closed per capture | More complex distribution; limited algorithms at the edge |
| Capture only application-emitted test events | Strong semantic control | Requires application changes and misses realistic proxy-level behavior |

### Selection

Use **local, compiled, versioned redaction before durable egress**, plus defense-in-depth validation during ingest.

The local program supports a deliberately small instruction set:

- allow/drop header by canonical name;
- allow/drop/query-tokenize path parameters;
- structured JSON/protobuf field allow, drop, hash, or deterministic tokenize;
- body truncation and content-type allowlist;
- coarse pattern detectors only within already-approved fields.

Deterministic tokenization means equal sensitive values map to equal scoped tokens, preserving joins or session grouping without retaining the original. Scope the token to tenant and field class so the same email does not correlate across tenants. Keys live in an HSM-backed key service and rotate by version.

Google’s public documentation distinguishes reversible and irreversible de-identification and describes deterministic cryptographic tokenization; in our design, reversible transformation is disabled by default because replay usually needs stable shape, not recovery of the original value ([Google Cloud de-identification concepts](https://docs.cloud.google.com/sensitive-data-protection/docs/concepts-de-identification)).

### Failures and defenses

- **Policy unavailable or signature invalid:** do not capture that route.
- **Unknown content type:** apply explicit `DROP_BODY` or drop the entire capture; never fall back to raw.
- **Oversized body:** truncate only if policy permits and mark `TRUNCATED`; otherwise drop.
- **Collector backpressure:** bounded buffer drops capture and increments `(tenant, route, reason)` metrics.
- **Canary secret detected at ingest:** quarantine the block, disable affected policy version, page privacy on-call, and block dataset construction.
- **Stale policy:** stop capture after maximum staleness; application traffic continues.
- **Tenant deletion:** revoke data keys and remove manifest access first, then lifecycle-delete objects and prove completion through an audit workflow.

### Observability

Monitor capture selection rate, drop rate by reason, proxy CPU/memory overhead, sanitizer latency, policy age, forbidden-field detections, block quarantine count, bytes per tenant, and deletion lag. Alert on ratios, not just totals: a drop count of 10,000 may be normal globally but catastrophic if it is 100% for one service.

> **What I would say aloud:** “Privacy and production safety are not downstream clean-up jobs. I enforce both before the record leaves the host, and I prefer losing validation samples over retaining an unapproved byte.”

## Deep dive B: at-least-once replay with ordered sessions and safe retries

### Where the baseline breaks

Suppose a worker sends request 42, the candidate handles it, and the worker crashes before persisting success. The next worker cannot know whether execution happened. If it skips, we may lose a result; if it retries, the candidate may see a duplicate.

Exactly-once network execution would require a transaction spanning worker state and an arbitrary HTTP service, which we do not have. Ordering complicates it: two workers with stale leases must not concurrently advance the same session.

### Plausible approaches

| Approach | Advantages | Problems |
|---|---|---|
| Mark complete before sending | Avoids duplicate sends | Crash after mark loses execution |
| Send, then mark complete | No silent skip | Crash causes duplicate execution |
| Distributed transaction with target | Strong semantics | Candidate services do not share our transaction coordinator |
| At-least-once attempts + replay-safe target + deduplicated results | Practical and recoverable | Candidate must tolerate duplicates; accounting logic is more involved |

### Selection

Use **at-least-once attempts**, **fenced partition leases**, and **effectively-once result finalization**.

A lease has monotonically increasing `lease_epoch`. Every checkpoint and attempt includes it. Storage accepts progress only if the epoch matches the current partition lease. A worker with an expired epoch may finish an HTTP call, but it cannot move the checkpoint backward or overwrite a newer winner.

For ordered mode:

- hash `session_token` to one partition;
- preserve ordinal order inside the session;
- allow many sessions in the partition to interleave;
- do not dispatch ordinal `n+1` until `n` has a terminal transport outcome, unless policy explicitly allows skip-on-error;
- cap a single hot session and optionally split only at declared safe boundaries.

Each request carries stable `Replay-Item-Id`. Replay targets are required to run with a middleware that either:

- disables writes and calls stubs;
- routes writes into an ephemeral database namespace; or
- deduplicates by replay item ID.

The platform retries only ambiguous transport failures that policy permits. It should not retry a deterministic `4xx` or semantic mismatch. Exponential backoff with jitter prevents synchronized storms.

### Result finalization algorithm

1. Insert attempt under unique `(campaign_id, item_id, attempt_id)`.
2. Comparator tries to insert logical result under unique `(campaign_id, item_id, comparator_version)`.
3. If a result already exists, attach the attempt as diagnostic but do not increment rollups.
4. A rollup event has stable ID derived from the logical result. Rollup consumers keep an inbox/dedup key or rebuild aggregates from columnar results.
5. Reconciler scans items whose attempt is terminal but result is missing and republishes comparison work.

### Failure modes

- **Worker dies before send:** lease expires; another worker executes.
- **Worker dies after send:** duplicate may occur; target isolation and item ID make it harmless.
- **Queue duplicates:** lease/checkpoint and unique attempt IDs absorb them.
- **Comparator dies after result write but before rollup publish:** transactional outbox republishes.
- **Target becomes slow:** per-target circuit breaker reduces admitted concurrency and scheduler pauses that target without starving other tenants.
- **Poison record:** bounded attempts, classify, move to a diagnostic dead-letter stream, and continue if ordering policy allows.
- **Pause during execution:** stop new work; current request finishes or times out, then checkpoint.

### Consistency tradeoff

Campaign progress may temporarily say 90% while exact logical results imply 89.9%. Completion does not trust the cached counter. A finalizer checks partition terminal state and reconciles exact result counts before setting `COMPLETED`.

> **What I would say aloud:** “I will not claim exactly-once HTTP. I make duplicates safe, fence stale workers, count each logical item once, and reconcile before declaring the campaign complete.”

## Deep dive C: realistic load without creating a replay storm

### Where the baseline breaks

A fixed 100,000 RPS target sounds simple, but candidate latency changes concurrency. A slowdown increases in-flight work, consumes sockets and memory, triggers timeouts, causes retries, and can amplify itself. Multiple tenants can also monopolize worker capacity. Replaying original timestamps naively can create extreme bursts.

### Plausible approaches

| Rate model | Good for | Weakness |
|---|---|---|
| Closed loop: each virtual user waits for response | User-session realism | Throughput collapses when target slows; hides overload |
| Open loop: arrivals follow recorded schedule | Measuring overload and queueing | Must bound concurrency or workers melt down |
| Fixed token bucket | Simple controlled throughput | Does not automatically react to target health |
| Adaptive open loop with safety caps | Realistic arrival intent plus protection | More control logic; rate changes affect experiment interpretation |

### Selection

Use an **open-loop token-bucket scheduler** with original inter-arrival scaling when requested, plus hard concurrency, error-rate, and latency guards.

For a recorded event at offset `t` and speed factor `k`, desired dispatch is `campaign_start + t/k`. If the system falls behind, it does not unleash the entire backlog. A burst cap limits catch-up; excess work is marked `SCHEDULE_LAG` and spread forward.

Hierarchical weighted fair queuing prevents a large tenant from starving small campaigns. Each active tenant receives a deficit counter proportional to its purchased or configured weight; within a tenant, campaigns use priority and age. Unused capacity can be borrowed but reclaimed quickly.

Adaptive target protection uses signals over a rolling window:

- in-flight count;
- connection failures and timeouts;
- p95/p99 latency;
- candidate-provided saturation metric if trusted;
- egress proxy queue depth.

If thresholds exceed policy, admission decreases multiplicatively; after a healthy interval it increases cautiously. This resembles additive-increase/multiplicative-decrease. Every rate adjustment is logged so performance conclusions can separate application latency from platform throttling.

### Capacity isolation

- Partition worker pools by region and workload class.
- Enforce tenant CPU, bytes/s, request/s, and object-read quotas.
- Use bulkheads so comparator CPU exhaustion cannot block dispatch.
- Maintain a reserved control capacity for pause/cancel and health operations.
- Pre-warm candidate instances before the timed window, but label warm-up traffic separately.

### Comparison statistics

An average latency delta is misleading. Report count, error rate, p50/p90/p99, and confidence intervals per route and response class. Pair baseline and candidate observations by replay item, but note that baseline was recorded under different production conditions. Functional comparisons are stronger evidence than absolute latency comparisons; for performance, run multiple controlled repetitions and compare like-for-like candidate versions.

### Failure modes and observability

- **Retry storm:** separate retry budget from original request budget; a campaign cannot exceed a small retry fraction.
- **Hot object block:** cache decrypted blocks briefly on workers and range-read sequential partitions; never cache across tenant key domains.
- **Hot session:** cap per-session RPS and expose skew diagnostics.
- **Noisy comparator:** isolate plug-ins with CPU/memory/time limits and version them.
- **Regional worker loss:** stop leases, allow expiry, and resume in another approved region only if data residency permits.

Dashboard campaign-level `desired_rps`, `admitted_rps`, `actual_rps`, schedule lag, concurrency, transport errors, target latency, retry ratio, queue age, object read throughput, comparator lag, and fairness debt.

> **What I would say aloud:** “Rate is not just a number in the request. I distinguish desired, admitted, and achieved RPS, bound concurrency and retries, and record every throttle so engineers do not mistake platform behavior for candidate behavior.”

---

# 7. Final design, requirement check, follow-ups, and pitfalls

## 7.1 Concise final design

1. A strongly consistent control plane stores immutable capture, transformation, comparison, and egress policy versions.
2. Signed policy snapshots reach production proxies. Proxies sample and sanitize locally using bounded memory; capture failure never delays the real request.
3. Node collectors batch sanitized envelopes into a regional durable log. Ingest workers validate again and compact bodies into encrypted object-storage blocks with searchable manifests.
4. Dataset builders freeze stable record references, optionally grouped and ordered by tokenized session.
5. Campaign validation proves target identity, policy compatibility, quota, retention, and network isolation before dispatch.
6. A hierarchical fair scheduler leases manifest partitions to replay workers under rate and concurrency guards.
7. Workers transform requests, use replay-only identity, and reach candidates solely through a restricted egress proxy and approved stubs.
8. Execution is at least once. Fenced leases protect progress; stable item IDs and unique logical-result keys make result accounting effectively once.
9. Comparators normalize versioned response formats and write detailed columnar results plus asynchronous rollups.
10. Reconcilers repair missing comparisons, expired leases, stale aggregates, orphaned objects, and campaigns that cannot safely finalize.

## 7.2 Evolved architecture

```mermaid
flowchart LR
    subgraph C["Capture boundary"]
        P["Proxy\nsample + redact"] --> N["Bounded node collector"]
        N --> L[("Regional durable log")]
    end

    subgraph D["Durable data"]
        L --> I["Validate + compact"]
        I --> O[("Encrypted blocks + manifests")]
        I --> DB[("Control metadata + outbox")]
    end

    subgraph R["Replay boundary"]
        DB --> S["Fair scheduler + leases"]
        S --> W["Replay workers"]
        O --> W
        W --> E["Policy-enforcing egress"]
        E --> T["Candidate + stubs"]
    end

    W --> A[("Attempt log")]
    A --> X["Versioned comparators"]
    X --> O
    X --> DB
```

## 7.3 Requirements check

| Requirement | Design evidence |
|---|---|
| Policy-controlled capture | Signed local policy, deterministic sampling, route/byte/RPS limits |
| Production safety | No synchronous remote dependency, bounded buffers, drop-on-backpressure |
| Sensitive-data safety | Pre-egress redaction, forbidden-header hard block, second validation, tenant keys |
| Bounded replay | Prepared manifest, fair scheduler, token buckets, concurrency and retry budgets |
| Session ordering | Session-hash partitions, serialized ordinals, fenced leases |
| No real side effects | Approved target identity, isolated network, restricted egress, stubs/ephemeral stores |
| Reliable execution | Durable partitions, at-least-once attempts, lease recovery, reconcilers |
| Correct accounting | Unique logical result, outbox, idempotent rollups, final reconciliation |
| Useful comparisons | Versioned normalization, semantic classes, route-level latency sketches |
| Retention/deletion | Expiry on blocks/manifests, access revocation, lifecycle deletion, audit proof |
| Multi-tenant fairness | Hierarchical quotas and weighted fair scheduling |
| Observability | Plane-specific metrics, schedule lag, drops, policy age, target health, audit logs |

## 7.4 A strong 60-second closing answer

> “I separated the system into an availability-sensitive capture plane, a durable storage plane, and an isolated replay/comparison plane. Production proxies use signed local policies to sample and redact into bounded buffers; capture failures only lose samples. Sanitized records are compacted into encrypted object storage because seven days is tens of terabytes, while SQL owns versioned policies, datasets, campaign state, and leases. A fair scheduler partitions records by hash or session, and workers replay through a restricted egress proxy using replay-only identity. HTTP execution is at least once, so fenced leases and stable item IDs make duplicates safe and logical result accounting effectively once. Versioned comparators produce exact results and eventual rollups. The main tradeoff is deliberate: we sacrifice capture completeness and instantaneous progress to protect production, privacy, and replay safety.”

## 7.5 Realistic interviewer follow-up questions with strong sample answers

### 1. “Why not use live traffic mirroring instead of storing captures?”

**Strong answer:** “Live mirroring is useful and Envoy, for example, documents fire-and-forget request shadowing where the primary response does not wait for the shadow response ([Envoy request mirroring](https://www.envoyproxy.io/docs/envoy/latest/api-v3/config/route/v3/route_components.proto.html?highlight=mirror)). But it cannot easily rerun the same stable dataset, compare against a frozen baseline, pause, inspect, or validate a candidate days later. I would add live mirroring as a fast path that reuses target isolation and comparison, while store-and-replay remains the reproducible core.”

### 2. “Can you guarantee no PII is stored?”

**Strong answer:** “I would not make an absolute guarantee from generic detectors. I require route-specific allowlists and deterministic transformations, block credentials unconditionally, fail closed for unknown bodies, validate at ingest, and continuously seed/test canaries. Generic PII detection is defense in depth, not the compliance boundary. We also limit retention, encrypt per tenant, audit reads, and support key revocation and deletion.”

### 3. “How do you replay authentication?”

**Strong answer:** “Never reuse the user’s bearer token or cookie. The worker exchanges its workload identity for a short-lived replay-only credential scoped to the candidate target. If user identity affects behavior, the sanitized record carries an opaque tenant-scoped subject token or approved claims that the replay environment maps to synthetic users.”

### 4. “What if the new version calls a payment provider?”

**Strong answer:** “Network policy denies arbitrary internet and production destinations. The target resolves approved dependency names to stubs or sandbox accounts through the egress proxy. Validation probes the dependency graph before the campaign starts, and the egress proxy blocks an unknown destination even if application code tries to call it.”

### 5. “How do you handle nondeterministic responses?”

**Strong answer:** “Comparison policy removes known nondeterministic fields, canonicalizes structured bodies, supports numeric tolerances and unordered sets, and can use a tenant-approved semantic comparator. I report exact, normalized, semantic, and uncomparable separately; I do not turn every difference into a pass.”

### 6. “How would you support request bodies larger than 10 MB?”

**Strong answer:** “The proxy should not buffer them. For approved streaming routes, I would capture a bounded prefix plus metadata or tee chunks through a strictly bounded local spool. Full-body capture becomes an explicit high-cost policy with separate host and tenant quotas. If safe bounded capture is impossible, drop the sample.”

### 7. “How do you know the baseline response belongs to the captured request?”

**Strong answer:** “The proxy owns the request lifecycle and assigns one capture ID before upstream dispatch. It attaches the response to that in-memory envelope. If the request is retried upstream, policy decides whether to store the final user-visible response or a structured list of upstream attempts; the default is the final response observed by the client.”

### 8. “Could object storage become the bottleneck?”

**Strong answer:** “Yes, especially when many workers read the same small blocks. I compact into multi-megabyte blocks, partition manifest ranges for sequential access, use range reads, prefetch, and a short tenant-isolated worker cache. The scheduler spreads campaigns across blocks and enforces bytes/s quotas. I monitor object request rate separately from byte throughput.”

### 9. “What is the source of truth for campaign completion?”

**Strong answer:** “Not Redis and not an approximate counter. Partition terminal states plus exact logical result presence are authoritative. A finalizer reconciles manifest item count, canceled items, terminal failures, and unique results before a conditional transition to `COMPLETED`.”

### 10. “How would you compare protobuf APIs across schema versions?”

**Strong answer:** “The capture stores schema ID and sanitized logical fields or bytes permitted by policy. A versioned adapter decodes baseline with its schema, maps both versions into a canonical comparison model, and preserves unknown-field diagnostics. If no compatible adapter exists, classify the record uncomparable rather than comparing raw bytes.”

### 11. “How do you prevent a tenant from replaying another tenant’s capture ID?”

**Strong answer:** “Tenant identity comes from authentication. Every metadata primary or partition key begins with tenant ID, object paths and encryption contexts are tenant-scoped, dataset builders resolve only through tenant-qualified indexes, and workers receive scoped capabilities rather than arbitrary object keys. Authorization is rechecked when reading drill-down bodies.”

### 12. “Would Kafka be your source of truth?”

**Strong answer:** “For short capture buffering and work events, a replicated log is appropriate. Long-lived record bodies and final result detail belong in object storage, and campaign state belongs in a transactional database. I avoid forcing one technology to provide all three retention and consistency models.”

### 13. “How would you extend this to live shadowing?”

**Strong answer:** “The proxy would asynchronously mirror an already sanitized or transformable request directly to a live-replay queue. Candidate responses would still flow through the same comparator and safety boundary. I would keep it fire-and-forget relative to production and independently cap its rate. Stored capture remains available for reproducibility.”

### 14. “What would you test before launch?”

**Strong answer:** “Fault-inject collector outages, full buffers, stale policies, corrupt blocks, worker death before and after send, lease races, queue duplicates, slow targets, target DNS tricks, egress attempts to metadata endpoints, comparator timeouts, key rotation, deletion during replay, and a tenant creating a huge backlog. I would also benchmark proxy overhead at maximum body size.”

## 7.6 Common pitfalls

1. Putting a network call to the capture service on the production request path.
2. Saying “we anonymize later” after raw credentials have already left the workload.
3. Treating a regex PII detector as a complete privacy guarantee.
4. Accepting an arbitrary replay URL, enabling SSRF and data exfiltration.
5. Reusing captured cookies, authorization headers, or user tokens.
6. Allowing replay workers to reach production databases, cloud metadata, or the public internet.
7. Claiming exactly-once HTTP execution.
8. Conflating a logical replay item with a physical attempt.
9. Letting an expired worker update progress without a fencing epoch.
10. Using one global queue with no tenant fairness.
11. Storing every body and result row in the relational metadata database.
12. Updating aggregate counters directly and double-counting duplicate events.
13. Trusting cached progress to decide that a campaign is complete.
14. Ignoring session skew when claiming per-session ordering.
15. Replaying captured bursts without concurrency or catch-up limits.
16. Retrying semantic mismatches or all `4xx` responses.
17. Mixing original traffic and warm-up traffic in latency results.
18. Comparing dynamic JSON as raw byte strings.
19. Hiding `UNCOMPARABLE` records inside the success rate.
20. Mutating policy versions and losing reproducibility.
21. Keeping dataset manifests after source records expire and assuming the data still exists.
22. Making pause/cancel wait behind the same exhausted worker pool.
23. Forgetting audit logs for body-bearing result access.
24. Reporting only averages rather than route-level distributions and paired outcomes.
25. Describing technology names without tracing state changes and failure recovery.

---

## Interview pacing versus this educational version

In a 45-minute interview:

- **0–5 min:** clarify stored replay, scale, privacy, side effects, and ordering; state three functional and five non-functional requirements.
- **5–7 min:** list the ten core entities, emphasizing item versus attempt.
- **7–12 min:** sketch policy, dataset, campaign, and result APIs.
- **12–15 min:** state capture and replay data flow.
- **15–27 min:** build policy distribution, capture/log/object storage, dataset, scheduler, workers, target, and comparator one operation at a time.
- **27–41 min:** deep-dive on local redaction/production isolation, at-least-once with fenced ordering, and adaptive fair scheduling.
- **41–45 min:** check requirements, answer a probe, and deliver the closing summary.

This document is longer because it teaches the reasoning, alternatives, and failure behavior that would normally be compressed into whiteboard notes and interviewer dialogue.

## Public references

- [Hello Interview — System Design Delivery Framework](https://www.hellointerview.com/learn/system-design/in-a-hurry/delivery)
- [Hello Interview — Core Concepts](https://www.hellointerview.com/learn/system-design/in-a-hurry/core-concepts)
- [Envoy — HTTP tap filter](https://www.envoyproxy.io/docs/envoy/latest/configuration/http/http_filters/tap_filter)
- [Envoy — request mirroring policy](https://www.envoyproxy.io/docs/envoy/latest/api-v3/config/route/v3/route_components.proto.html?highlight=mirror)
- [Google Cloud — de-identification concepts](https://docs.cloud.google.com/sensitive-data-protection/docs/concepts-de-identification)

