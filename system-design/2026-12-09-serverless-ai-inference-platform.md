# Design a Serverless AI Inference Platform with Scale-to-Zero

**Difficulty:** Senior / Staff  
**Primary themes:** AI inference serving, accelerator scheduling, caching, queues, reliability, consistency, multi-tenancy  
**Interview time budget:** about 45 minutes  
**Educational walkthrough:** deliberately more detailed than what you would say in 45 minutes

This walkthrough follows the public Hello Interview delivery sequence—requirements, core entities, API, high-level design, and deep dives—while keeping the problem and explanations original. Hello Interview recommends first delivering a simple system that satisfies the core functional requirements, tracing state changes explicitly, and then hardening it against the non-functional requirements. genui{"citation":{"refs":["turn704741344search1","turn704741344search10"]}} Their API guidance also treats the API step as the contract through which clients exercise the requirements, not as an exercise in perfect endpoint aesthetics. genui{"citation":{"ref":"turn704741344search5"}}

The recent repository walkthroughs covered bulk export, production traffic replay, global IP address management, and API metering/quota. A repository-wide search found no recent design centered on serverless model inference, scale-to-zero, and cold-start-aware accelerator placement. Today’s problem therefore rotates into AI infrastructure while still exercising databases, multi-tier caching, queues, reliability, and explicit consistency choices.

---

## Interviewer prompt

> Design a multi-tenant serverless AI inference platform. Customers upload or register models, create versioned deployments, and invoke them without managing servers. The platform should scale inactive deployments to zero, start them again when traffic arrives, stream responses when supported, and efficiently share a fleet of expensive accelerators across many tenants.

The prompt is intentionally broad. A strong candidate should narrow it before drawing architecture.

## Targeted clarifying questions and assumed interviewer answers

**Candidate:** “Are we serving arbitrary training jobs, or inference only?”  
**Interviewer:** “Inference only. Training and fine-tuning are out of scope.”

**Candidate:** “What model families and request shapes matter?”  
**Interviewer:** “Support containerized models with a declared runtime contract. Requests may be ordinary request/response, such as image classification, or token streaming, such as text generation. Models range from 500 MB to 100 GB.”

**Candidate:** “What are the three user-visible operations you care about most?”  
**Interviewer:** “Create an immutable deployment revision, invoke a deployment synchronously or as a stream, and inspect deployment/request status. Cancellation is useful if time permits.”

**Candidate:** “Does serverless mean every idle model must reach zero replicas?”  
**Interviewer:** “The customer may choose scale-to-zero. The platform may also maintain a small shared warm capacity pool, but should not keep every model loaded.”

**Candidate:** “What latency promise should we make for a cold invocation?”  
**Interviewer:** “Warm requests should have tight latency. For scale-to-zero deployments, expose whether an invocation was admitted as warm or cold and honor a customer deadline. Do not promise an impossible universal cold-start time for 100 GB models.”

**Candidate:** “Is global active-active serving required, and are there residency constraints?”  
**Interviewer:** “Deployments are regional. The control plane is global, but model artifacts and requests must remain in an allowed region. A client may fail over only to another explicitly allowed region.”

**Candidate:** “What delivery semantics are expected if a worker fails?”  
**Interviewer:** “Before output begins, retry safely when the deadline permits. After streaming output has begun, do not silently restart and duplicate tokens. Return a terminal stream error with enough metadata for the client to retry deliberately.”

**Candidate:** “Can callers choose a mutable alias such as `production`?”  
**Interviewer:** “Yes, but each accepted request must resolve that alias once and remain pinned to one immutable revision.”

**Candidate:** “Should we optimize for cost, latency, or fairness?”  
**Interviewer:** “All three. Meet SLOs without letting one tenant monopolize the fleet, and keep accelerator utilization high.”

**Candidate:** “May I assume authentication and object storage already exist?”  
**Interviewer:** “Yes. Derive tenant identity from authentication; never trust a tenant ID in the body.”

> **What I would say aloud:** “I’ll focus on immutable deployment revisions, deadline-aware invocation, and status. The main tension is that scaling to zero saves accelerator cost but makes a large artifact fetch and model load part of the request path. I’ll first build a correct regional design, then deepen cold-start placement, queue fairness, and failure semantics.”

---

# 1. Requirements (~5 minutes)

## 1.1 Core functional requirements

Prioritize roughly three. Extra features can be named as out of scope instead of quietly expanding the design.

### FR1 — Create and activate an immutable deployment revision

A tenant can register a model artifact and runtime image, select an accelerator profile, configure scaling and residency policy, and activate a deployment revision. A mutable alias such as `production` may point to a revision, but the revision itself never changes.

Why immutability matters: if a request is retried, audited, or debugged, “model X” is ambiguous. A content digest plus immutable runtime/config revision makes the executed code and weights reproducible.

### FR2 — Invoke a deployment synchronously or as a stream

The platform authenticates the caller, resolves the alias to one revision, validates input, admits or rejects the request against its deadline, routes it to compatible accelerator capacity, and returns either one response or an ordered stream.

The response exposes whether the request used a ready worker or incurred a cold path. That is more honest than claiming that scale-to-zero is latency-free.

### FR3 — Observe deployment and request state

Customers can query deployment readiness and recent request state, including queue time, cold-start phase, attempt count, selected revision, completion/error status, and usage. Cancellation is best effort: queued work can be removed; running work receives a cancellation signal.

## 1.2 Quantified non-functional requirements

These are interview assumptions, not universal product facts.

1. **Scale:** 2 million peak invocation requests per second globally across 20 regions; 100,000 registered deployment revisions; about 5,000 active in a typical five-minute window.
2. **Warm-path latency:** platform overhead, excluding model computation, p99 below 75 ms for unary requests and p99 below 150 ms to begin a stream when a compatible ready replica exists.
3. **Deadline behavior:** 99.9% of admitted requests either begin execution before their declared deadline or fail fast before the deadline; the platform must not leave hopeless work sitting in a queue.
4. **Availability and durability:** regional invocation API availability of 99.95%; accepted async request metadata and deployment revisions are durably replicated across three availability zones. A regional disaster may require explicit failover to an allowed region.
5. **Isolation and efficiency:** weighted fair sharing across tenants; no tenant can exceed its reserved plus borrowable share indefinitely. Target 70% or better accelerator utilization over a five-minute window without violating latency SLOs.

## 1.3 Scope

**In scope**

- regional model inference on GPU/TPU-like accelerators;
- immutable revisions and mutable aliases;
- request/response and server streaming;
- scale-to-zero, shared warm capacity, artifact caching, admission, scheduling;
- quotas, fairness, cancellation, observability, and failure recovery;
- regional data residency.

**Out of scope**

- training and fine-tuning;
- authoring model code or optimizing kernels;
- end-user chat history, retrieval augmentation, and prompt management;
- model evaluation, moderation policy, and billing settlement;
- a full container build service.

## 1.4 Consistency and availability contract

State the contract rather than vaguely saying “eventual consistency.”

| Concern | Contract | Reason |
|---|---|---|
| Deployment revision | Strongly consistent create/activate within its home region; immutable thereafter | An invocation must never execute half old and half new configuration |
| Alias update | Linearizable compare-and-swap; each request resolves once to a revision ID | Safe rollout and rollback without mid-request version drift |
| Worker readiness | Lease-based and eventually reflected in caches; scheduler validates the lease before assignment | Readiness changes frequently and does not belong in the control-plane transaction |
| Request state | Monotonic state machine per attempt; status views may lag by a few seconds | Fast serving should not synchronously update an analytics view |
| Unary idempotency | Same tenant, revision, and idempotency key returns the same accepted request/result while retained | Client retries should not create duplicate visible work |
| Streaming | One visible producer epoch; no transparent replay after the first output frame | Prevent duplicated or reordered tokens |
| Regional partition | Continue with the last verified control snapshot and already local artifacts; reject new revisions or routes that cannot prove residency/version | Prefer safe, reproducible execution over accidental cross-region service |

**Availability choice:** the regional data plane is availability-oriented for already verified revisions and local capacity. The control plane is consistency-oriented for revision and alias mutations. Under a partition, an old but cryptographically verified routing snapshot may serve existing revisions; new configuration waits.

> **What I would say aloud:** “I’m separating control truth from serving liveness. Revision and alias changes need strong consistency because they define what code runs. Worker readiness is lease-based and eventually cached because it changes constantly. Every admitted request is pinned to the exact revision resolved at admission.”

---

# 2. Core entities (~2 minutes)

Identify nouns now; introduce detailed fields only when the component that needs them appears.

| Entity | Purpose |
|---|---|
| **ModelArtifact** | Immutable weights/config bundle addressed by digest, size, format, and residency region |
| **Deployment** | Stable customer-facing name and mutable aliases |
| **DeploymentRevision** | Immutable executable specification: artifact, runtime, resources, scaling, and policy |
| **Invocation** | Customer request pinned to tenant, region, and exact revision |
| **Attempt** | One scheduled execution with a worker, lease epoch, timestamps, and outcome |
| **WorkerReplica** | A leased serving process with accelerator identity and loaded revision state |
| **CapacityPool** | Compatible accelerator/runtime inventory and tenant-sharing policy |

We intentionally do not design every table yet. The Hello Interview framework recommends identifying core entities early, then adding fields alongside the high-level components that require them. genui{"citation":{"ref":"turn704741344search1"}}

> **What I would say aloud:** “The key distinction is between an invocation and an attempt. One customer request may have more than one pre-output attempt after failures, but exactly one result or stream producer becomes visible.”

---

# 3. API or system interface (~5 minutes)

All endpoints require a signed access token or mTLS identity. The gateway derives `tenant_id`, allowed regions, roles, and quota class from authentication. A body field claiming another tenant is ignored or rejected.

## 3.1 Create a deployment revision — FR1

```http
POST /v1/deployments/{deployment_name}/revisions
Authorization: Bearer <token>
Idempotency-Key: deploy-2026-12-09-001
Content-Type: application/json

{
  "artifact": {
    "uri": "object://models/acme/recommender-v42.tar.zst",
    "sha256": "0e6c...9af1",
    "size_bytes": 14800000000
  },
  "runtime_image_digest": "sha256:6b31...e812",
  "entrypoint": "serve:predict",
  "accelerator_profile": "gpu-80gb",
  "runtime_memory_gib": 8,
  "regions": ["us-east", "us-west"],
  "scaling": {
    "min_replicas": 0,
    "max_replicas": 200,
    "idle_timeout_seconds": 300,
    "target_concurrency": 8
  },
  "warm_policy": "predictive",
  "request_timeout_ms": 30000
}
```

```json
{
  "deployment_id": "dep_7M4",
  "revision_id": "rev_01JEPY9",
  "state": "VALIDATING",
  "artifact_digest": "sha256:0e6c...9af1",
  "created_at": "2026-12-09T06:58:00Z"
}
```

Activation is separate so an invalid revision never silently replaces production:

```http
PUT /v1/deployments/dep_7M4/aliases/production
If-Match: "alias-version-17"

{"revision_id":"rev_01JEPY9"}
```

The compare-and-swap precondition prevents two rollout controllers from overwriting each other.

## 3.2 Invoke — FR2

```http
POST /v1/deployments/dep_7M4:invoke?alias=production
Authorization: Bearer <token>
Idempotency-Key: checkout-99281-rank
X-Request-Deadline-Ms: 1200
Content-Type: application/json

{
  "instances": [
    {"user_id":"u_81", "candidate_ids":["p_7","p_9","p_11"]}
  ]
}
```

```json
{
  "request_id": "req_01JEQ2B",
  "revision_id": "rev_01JEPY9",
  "admission": "WARM",
  "predictions": [{"scores":[0.72,0.11,0.17]}],
  "usage": {"accelerator_ms":18,"input_bytes":92}
}
```

Possible fast rejection:

```http
HTTP/1.1 429 Too Many Requests
Retry-After: 2
```

```json
{
  "code":"DEADLINE_UNACHIEVABLE",
  "request_id":"req_01JEQ2B",
  "estimated_start_ms":2400,
  "deadline_ms":1200,
  "retryable":true
}
```

For server streaming, the client requests Server-Sent Events or gRPC streaming. Each frame carries a monotonically increasing sequence and producer epoch:

```text
event: token
data: {"request_id":"req_X","epoch":3,"seq":17,"text":"scheduler"}

event: complete
data: {"request_id":"req_X","epoch":3,"seq":18,"usage":{"output_tokens":84}}
```

## 3.3 Read status and cancel — FR3

```http
GET /v1/invocations/req_01JEQ2B
```

```json
{
  "request_id":"req_01JEQ2B",
  "revision_id":"rev_01JEPY9",
  "state":"RUNNING",
  "attempt":2,
  "phase":"INFERENCE",
  "queue_ms":31,
  "cold_start":{"occurred":true,"fetch_ms":0,"load_ms":860},
  "worker_region":"us-east"
}
```

```http
POST /v1/invocations/req_01JEQ2B:cancel
```

```json
{"request_id":"req_01JEQ2B","cancellation":"REQUESTED"}
```

Cancellation is best effort. If a terminal response already won the completion compare-and-swap, cancellation returns that terminal state.

> **What I would say aloud:** “Notice that tenant identity never appears as a trusted request field. The gateway derives it. Also, the invocation response returns the immutable revision ID even if the caller used `production`, which makes retries and incident debugging unambiguous.”

---

# 4. Data flow

This problem benefits from separating the control-plane preparation pipeline from the latency-sensitive invocation pipeline.

## 4.1 Deployment preparation

1. Authenticate the tenant and validate regional entitlement.
2. Verify the artifact URI, digest, signature, size, format, and runtime image policy.
3. Persist an immutable `DeploymentRevision` transactionally.
4. Publish a `RevisionCreated` event through an outbox in the same database transaction.
5. Regional preparers copy or verify the artifact inside each allowed region, scan it, create a manifest of chunks, and optionally prefetch popular revisions.
6. Mark regional preparation `READY` only after artifact and runtime digests are verified.
7. Activation atomically changes an alias pointer; routing snapshots propagate to the regional data plane.

## 4.2 Invocation

1. Authenticate and rate-limit at the regional gateway.
2. Resolve the deployment alias once to an immutable revision.
3. Create or recover the invocation by idempotency key.
4. Ask admission control whether a compatible ready worker can meet the deadline, or whether a cold start is feasible.
5. Enqueue in a compatible capacity pool with tenant fairness and deadline metadata.
6. Scheduler assigns a ready worker or starts a worker on a node that has the best artifact locality.
7. Worker fences the attempt with a lease epoch, executes, and emits a unary result or ordered stream frames.
8. Completion is committed once; usage and traces flow asynchronously.

---

# 5. High-level design (~10–15 minutes)

Build the simplest complete system one operation at a time. Avoid beginning with every optimization.

## 5.1 Compact architecture

```mermaid
flowchart TB
    Client["SDK / client"] --> Edge["Regional gateway"]
    Edge --> Router["Revision router + admission"]
    Router --> Queue["Fair deadline queues"]
    Queue --> Scheduler["Placement scheduler"]
    Scheduler --> Workers["Accelerator workers"]

    Router --> Meta["Control metadata + idempotency"]
    Scheduler --> Fleet["Capacity leases + node cache index"]
    Workers --> Cache["Node NVMe / RAM cache"]
    Cache --> Store["Regional artifact store"]

    Workers --> Result["Result / stream gateway"]
    Result --> Client
    Workers --> Events["Usage, logs, traces"]
```

The global control plane writes revision truth; each regional data plane receives signed, versioned snapshots. A data-plane request does not synchronously call a remote global service.

## 5.2 Operation 1: create and activate a revision

### Control API and metadata store

The control API writes to a transactional, multi-AZ SQL database. SQL fits because revision creation, alias compare-and-swap, idempotency, and regional preparation state have relational invariants and moderate write volume.

Relevant fields appear now because the control plane needs them:

```text
Deployment(
  tenant_id, deployment_id, name, created_at
)

DeploymentRevision(
  tenant_id, revision_id, deployment_id,
  artifact_digest, artifact_size_bytes, runtime_image_digest,
  accelerator_profile, runtime_memory_bytes,
  min_replicas, max_replicas, idle_timeout_s, target_concurrency,
  allowed_regions, request_timeout_ms, warm_policy,
  state, created_at
)

DeploymentAlias(
  tenant_id, deployment_id, alias,
  revision_id, version
)

RegionalPreparation(
  revision_id, region, state,
  artifact_location, manifest_digest, verified_at
)
```

The service writes the revision and an outbox row in one transaction. An outbox is a database table of events committed with business state; a relay later publishes them. It closes the failure window where the database commit succeeds but publishing `RevisionCreated` fails.

### Artifact registry and preparers

Artifacts live in regional object storage, not in SQL. The registry addresses them by SHA-256 digest. Regional preparers verify the digest and signature, unpack or chunk the artifact, and write a manifest. A mutable customer URI is never used directly by a worker after validation.

When the tenant activates `production`, the alias row changes with a compare-and-swap. A snapshot publisher signs `(deployment, alias, revision, policy, snapshot_version)` and distributes it to regional routers.

**Request trace:** client submits revision → control API validates policy → SQL transaction creates revision/outbox → preparers verify regional artifact → state becomes `READY` → alias update commits → signed snapshot reaches routers.

## 5.3 Operation 2: invoke on a warm worker

### Gateway and revision router

The gateway terminates TLS, authenticates, derives tenant and allowed regions, enforces coarse request-size/rate limits, and attaches a trusted identity envelope.

The router reads a local snapshot cache to resolve `production -> rev_01JEPY9`. It records that exact revision on the invocation. Routing snapshots may be seconds behind, but each request is internally consistent because it resolves once.

### Idempotency and invocation record

For unary calls, the router conditionally inserts:

```text
Invocation(
  tenant_id, request_id, idempotency_key,
  deployment_id, revision_id, region,
  state, deadline_at, created_at,
  winning_attempt, result_pointer, terminal_code
)

UNIQUE(tenant_id, deployment_id, idempotency_key)
```

If the unique key exists, it returns the existing accepted request or cached terminal result. Payload hash is stored too; reusing the key with different input returns `409 IDEMPOTENCY_MISMATCH`.

At two million global requests/s, a single SQL database cannot hold every hot-path update. Use a regionally sharded key-value store for invocations, partitioned by a hash of `(tenant_id, request_id)`, with conditional writes and TTL. Durable event storage retains audit/usage longer. The control metadata remains SQL because its access pattern and scale differ.

### Ready-worker directory

Each worker renews a short lease containing:

```text
WorkerLease(
  worker_id, pool_id, node_id, zone,
  accelerator_type, free_memory_bytes,
  loaded_revision_id, current_concurrency,
  lease_epoch, expires_at
)
```

The scheduler consumes lease updates into an in-memory directory. Assignment is valid only if the worker accepts the request with the expected epoch; stale entries therefore cause a cheap rejection and reschedule, not split-brain execution.

### Queue and worker

The router checks a ready replica, admission tokens, and predicted queue delay. A warm request enters a capacity-pool queue. The scheduler selects a worker with the exact loaded revision and available concurrency. The worker conditionally changes the attempt from `ASSIGNED` to `RUNNING`, executes, and completes the invocation with a compare-and-swap.

**Warm trace:** authenticate → resolve revision → idempotency insert → admission → fair queue → lease-fenced assignment → inference → completion CAS → response.

## 5.4 Operation 3: invoke a scale-to-zero deployment

The baseline warm route fails because there is no loaded worker. The first complete design can simply allocate a compatible accelerator node, fetch the artifact from regional object storage, load the runtime and weights, warm kernels, register readiness, then execute. That is correct but may be slow.

The model lifecycle is explicit:

```mermaid
stateDiagram-v2
    [*] --> ABSENT
    ABSENT --> FETCHING
    FETCHING --> LOADING
    LOADING --> WARMING
    WARMING --> READY
    READY --> DRAINING
    DRAINING --> EVICTED
    EVICTED --> ABSENT
```

Each transition is tied to a worker generation so a late message from an old pod cannot mark a replacement ready.

The admission controller estimates:

```text
estimated_start = queue_delay
                + capacity_acquisition
                + artifact_fetch
                + runtime_load
                + warmup
```

If `estimated_start + safety_margin > request_deadline`, it rejects immediately. Otherwise it creates a cold-start work item. Multiple requests for the same revision and pool join one **singleflight** start: one leader performs the load while followers wait. Singleflight means concurrent identical work shares one in-progress result rather than launching duplicate loads.

**Cold trace:** authenticate → pin revision → idempotency insert → estimate cold start → reject or enqueue → choose node → fetch/load/warm → publish lease → execute → respond.

## 5.5 Operation 4: status, streaming, and cancellation

Status reads the invocation KV record and a materialized event view. The hot record contains current state; detailed timing comes from asynchronous attempt events.

For streaming, the worker does not connect directly to the public client. It sends frames through a regional stream gateway. The gateway accepts frames only from the invocation’s winning `(attempt_id, producer_epoch)` and enforces increasing `seq`. This creates one visible producer even if an old worker wakes after its lease expired.

Cancellation conditionally changes `QUEUED -> CANCELLED` or sets `cancel_requested=true` for a running attempt. The queue drops cancelled items lazily using the state record; the worker checks cancellation between safe model steps. A simultaneous completion and cancellation race is resolved by a terminal-state compare-and-swap.

## 5.6 Scale estimates that change design decisions

Estimation is useful only when it drives a choice.

### Estimate A — request metadata throughput

Assume 2 million peak requests/s globally and 20 regions with uneven traffic. A large region may see 300,000 requests/s. If each invocation’s hot metadata and indexes cost roughly 1 KB, that is about:

```text
300,000 requests/s × 1 KB ≈ 300 MB/s of logical writes
```

Even before replication, this rules out one regional relational primary for hot request state. It motivates a partitioned KV store, TTLs, append-only telemetry, and sampling of verbose traces. Deployment metadata remains relational because it is orders of magnitude smaller.

### Estimate B — artifact transfer dominates cold start

For a 14 GB model and an effective 1 GB/s object-store-to-node transfer:

```text
14 GB / 1 GB/s = 14 seconds just to transfer weights
```

Even if container launch and GPU load together take only a few seconds, a 1.2-second request deadline is impossible. Therefore the platform needs deadline-aware rejection and multi-tier artifact locality; adding more queue workers cannot solve the bottleneck.

### Estimate C — accelerator memory drives compatible packing

Suppose the model uses 14 GB of weights, 8 GB runtime/KV working memory at target concurrency, and 2 GB safety overhead: about 24 GB per replica. An 80 GB accelerator can safely hold three such replicas (`3 × 24 = 72 GB`), not four. This motivates bin-packing by measured peak memory plus headroom, rather than counting replicas.

### Estimate D — cache scope

If all 100,000 revisions averaged 10 GB, the registry would hold about 1 PB. Replicating every revision to every node is impossible. If 5,000 are active and the popularity distribution is skewed, regional object storage can hold all allowed artifacts, regional SSD cache can retain popular chunks, and node NVMe can retain only the node’s recent working set.

> **What I would say aloud:** “The 14-second transfer estimate is the decision point. It tells me a cold start is fundamentally an artifact-locality problem. I need honest admission, node-aware placement, and tiered caching—not just faster autoscaling.”

---

# 6. Deep dives (~10–15 minutes)

Choose two or three cruxes. For each: show where the baseline breaks, compare alternatives, choose, then evolve the design.

## Deep dive 1 — Cold-start-aware placement and artifact caching

### Where the baseline breaks

The simple scheduler chooses any free compatible accelerator. For a large model, that node may have no artifact chunks, creating a 10–100 second transfer. Simultaneous demand may launch ten identical downloads, saturate regional storage/network, and still miss every deadline. Naive least-loaded placement optimizes compute while ignoring the dominant load cost.

### Plausible approaches

| Approach | Strengths | Weaknesses |
|---|---|---|
| Keep every deployment warm | Excellent latency | Cost explodes; impossible for 100,000 revisions |
| Always fetch from object storage | Simple and durable | Large, variable cold starts; network stampede |
| Predictive prewarming only | Good for regular traffic | Bad for long-tail or surprise bursts; forecast errors waste GPUs |
| Multi-tier cache plus locality-aware placement | Reuses bytes without reserving GPUs | More metadata, eviction, and coordination complexity |
| Snapshot loaded GPU memory | Potentially fast restore | Hardware/runtime coupling, large snapshots, still must move bytes |

### Selection

Use **multi-tier content-addressed caching, locality-aware placement, and selective prewarming**.

1. **Regional artifact store:** durable, complete source for every permitted revision.
2. **Regional SSD cache:** caches immutable compressed chunks and absorbs fan-out from object storage.
3. **Node NVMe cache:** retains unpacked weights/runtime layers for recently used revisions.
4. **Host RAM cache:** optional pinned pages for very hot reloads.
5. **Accelerator memory:** loaded replicas, the scarcest tier.

Because chunks are addressed by digest, cached content is immutable and can be shared safely across revisions that reuse layers. Before use, the worker verifies the manifest and chunk digests.

### Placement score

Filter first on hard constraints: allowed region, accelerator type, runtime ABI, memory headroom, security class, and availability zone health. Then score feasible nodes:

```text
score(node) =
    0.35 × predicted_start_time
  + 0.25 × missing_artifact_bytes
  + 0.20 × fragmentation_penalty
  + 0.10 × zone_risk
  + 0.10 × marginal_cost
```

Lower wins. The weights are tunable; the important interview point is separating hard constraints from soft optimization.

The scheduler reserves both accelerator memory and estimated network bandwidth with an expiring placement lease. This prevents several schedulers from all choosing the same apparently empty node.

### Singleflight and cooperative loading

One `(revision_id, node_id, generation)` load owns a lock with a lease. Followers subscribe to its progress. If the leader dies, another follower acquires the next generation and resumes from verified chunks. A per-region semaphore limits concurrent large artifact fetches so a burst cannot collapse storage.

### Scale-to-zero policy

A replica becomes drainable after its idle timeout, but eviction is cost-aware:

- keep the artifact on NVMe after GPU eviction;
- prefer evicting low-reuse, large-memory replicas;
- keep a small generic pool of unassigned accelerator pods with runtime images ready;
- prewarm revisions with predictable periodic demand;
- cap forecast-driven capacity so it cannot crowd out observed traffic.

The platform can expose service classes:

- **economy:** may scale to zero; longer cold deadlines;
- **standard:** predictive warm capacity and shared pool;
- **latency reserved:** paid minimum replicas or reserved accelerator share.

This makes cost/latency a product contract rather than a hidden scheduler surprise.

### Failure modes and recovery

| Failure | Handling |
|---|---|
| Corrupt cache chunk | Digest check fails; quarantine local chunk; refetch from regional source |
| Loader crashes | Load lease expires; next generation resumes verified chunks |
| Object store throttles | Bound concurrency, exponential backoff with jitter, prefer regional cache peers |
| Node disappears after reservation | Reservation lease expires; scheduler re-places if deadline permits |
| Cache index is stale | Node confirms actual bytes during assignment; index is a hint, never truth |
| Warmup repeatedly fails | Open per-revision circuit breaker; mark regional revision degraded; stop retry storm |

### Observability

Track p50/p95/p99 by revision size and cache tier for `capacity_wait_ms`, `fetch_ms`, `load_ms`, and `warmup_ms`; artifact-cache hit bytes; duplicate-load suppression; GPU-memory fragmentation; evictions followed by reload within five minutes; and cold-start deadline rejection rate.

### Tradeoff

This design spends SSD capacity and scheduler complexity to save accelerator idle cost and network time. It cannot make a never-seen 100 GB model start in one second. The correct behavior is to predict honestly and reject or require a longer deadline.

> **What I would say aloud:** “I’m treating the cache index as a placement hint, not a correctness authority. The node still verifies digests and availability. This lets the control metadata lag without ever executing the wrong bytes.”

## Deep dive 2 — Deadline-aware admission, queues, batching, and fairness

### Where the baseline breaks

A FIFO queue appears fair but is not sufficient:

- short-deadline requests can wait behind work that already cannot finish;
- a large tenant can fill every queue;
- cold-start work can occupy slots needed by ready models;
- batching for utilization can delay the first request too long;
- retry storms multiply load during a capacity incident.

### Plausible approaches

| Approach | Strengths | Weaknesses |
|---|---|---|
| Global FIFO | Simple | Head-of-line blocking; no tenant isolation or deadline awareness |
| Strict priority queue | Protects premium traffic | Low priority may starve; priority abuse |
| Earliest deadline first | Good deadline behavior under bounded load | One tenant can dominate; bad estimates destabilize it |
| Weighted fair queues | Tenant isolation and configurable shares | Does not by itself discard impossible work |
| Per-model queues | Easy batching | Too many sparse queues; cross-tenant fairness is difficult |

### Selection

Use a hierarchy:

1. **Admission controller** rejects requests that cannot plausibly start and finish before their deadline or that exceed tenant concurrency/quota.
2. **Weighted fair queueing** allocates service across tenants/service classes.
3. **Earliest-deadline ordering** chooses within a tenant’s eligible work.
4. **Compatibility buckets** batch only requests with the same revision, shape class, and decoding parameters.

Weighted fair queueing approximates giving each tenant a configured fraction of service while allowing unused capacity to be borrowed. Each request receives a virtual finish time based on cost estimate and tenant weight; the scheduler serves the lowest eligible finish time while enforcing deadline slack.

### Admission math

For a request `r`:

```text
slack(r) = deadline
         - now
         - predicted_queue
         - predicted_start_or_cold_load
         - predicted_execution
         - response_margin
```

Admit only if slack is positive and resource/quota tokens are available. Predictions use recent histograms keyed by revision, input shape, output limit, accelerator type, and cache state. Use conservative percentiles, not averages.

Admission tokens are two-dimensional:

- **request tokens** bound concurrency;
- **cost tokens** represent predicted accelerator milliseconds or generated tokens.

This prevents a tenant from bypassing fairness with a few extremely expensive requests.

### Continuous batching

Generative inference benefits from continuous batching: the worker adds newly ready sequences between decoding steps instead of waiting for an entire fixed batch to complete. It raises utilization but complicates scheduling because sequence lengths differ.

Set a short maximum batching delay, for example 5–10 ms for interactive traffic. Batch only compatible requests and reserve memory using a conservative KV-cache estimate. If a request’s remaining slack is less than the batch delay, dispatch it immediately.

### Backpressure

Backpressure means slowing or rejecting producers when consumers cannot keep up. Apply it at several layers:

- gateway tenant rate/concurrency limits;
- bounded regional queues;
- per-pool load-shed thresholds;
- `Retry-After` with jitter;
- SDK retry budgets so clients do not retry indefinitely;
- circuit breakers for failing revisions and unhealthy pools.

Never acknowledge a synchronous request as admitted and then let it sit unbounded. Either reserve bounded queue capacity or fail fast.

### Hot-model burst

For a sudden burst to one warm model:

1. use current replicas up to safe continuous-batch/memory limits;
2. admission estimates queue growth;
3. autoscaler reacts to **work in accelerator-seconds**, not raw request count;
4. scheduler creates replicas on nodes with cached artifacts;
5. reserve a small fraction of pool capacity for other tenants;
6. shed low-priority work before premium deadlines fail.

Raw QPS is misleading: one image classification request and one 4,000-token generation request have radically different cost.

### Failure modes and recovery

| Failure | Handling |
|---|---|
| Scheduler estimate is too optimistic | Recheck admission at dequeue; expire hopeless work and update predictor error |
| Tenant floods queue | Per-tenant queue and cost-token caps; weighted share |
| Premium priority starves economy | Minimum economy share plus maximum burst window |
| Queue partition is lost | Replicated log or durable request record; rebuild only requests whose deadlines remain viable |
| Retry storm | Idempotency, retry budget, jitter, load shedding, and regional circuit breakers |

### Observability

Measure admission rate, rejection reason, queue depth in predicted accelerator-seconds, deadline slack at admission/dequeue, fairness share error, starvation duration, batch size, batch wait, memory-rejection rate, estimate error, and useful accelerator utilization. Alert on p99 deadline miss among admitted requests, not merely on raw queue depth.

### Tradeoff

Deadline-aware fairness improves user-visible behavior but depends on cost prediction. Conservative estimates reject some work that might have succeeded; optimistic estimates admit work that times out. Start conservative, monitor calibration, and keep product tiers explicit.

> **What I would say aloud:** “I would queue work in accelerator-seconds, not requests. Fairness by request count is easy to game when one call generates ten tokens and another generates ten thousand.”

## Deep dive 3 — Retry-safe execution, streaming, and regional reliability

### Where the baseline breaks

Suppose a worker emits 40 tokens, loses its lease, and the scheduler retries on another worker. If the new worker starts from the beginning, the client sees duplicates or a discontinuity. If two workers both believe they own the request, usage is double-counted and output interleaves. A database status of `RUNNING` alone does not fence an old producer.

### Plausible approaches

| Approach | Strengths | Weaknesses |
|---|---|---|
| At-least-once worker execution | Simple retry | Duplicate computation and possibly duplicate output |
| Exactly-once execution | Attractive phrase | Not generally achievable across worker, network, and client failures without stronger limits |
| No retries | Simple semantics | Poor reliability before output starts |
| Fenced attempts and one visible producer | Safe client behavior; permits pre-output retry | Wasted duplicate compute is still possible |

### Selection

Use **at-least-once internal attempts with exactly one visible completion/producer epoch**.

Relevant fields:

```text
Attempt(
  request_id, attempt_no, attempt_id,
  worker_id, lease_epoch, producer_epoch,
  state, assigned_at, first_output_at, ended_at,
  error_code
)
```

The invocation record owns `winning_attempt` and `producer_epoch` via conditional writes.

### Unary requests

Before execution, a failed assignment can be retried if deadline slack remains. If two attempts race, only one wins:

```text
CAS Invocation
  SET state = COMPLETED,
      winning_attempt = attempt_2,
      result_pointer = object://results/...
  WHERE state NOT IN terminal_states
```

The loser discards its result. This is not exactly-once computation, but it is one visible result. For deterministic results, the idempotency record can return the stored result on client retry.

### Streaming requests

Before the first frame, retries are transparent. To start a stream, an attempt must acquire the next producer epoch. The stream gateway accepts only that epoch and monotonically increasing sequence numbers.

After the first frame becomes visible, the platform does not transparently restart. On worker loss it emits a terminal event such as:

```json
{
  "type":"error",
  "code":"STREAM_INTERRUPTED",
  "request_id":"req_X",
  "revision_id":"rev_Y",
  "last_seq":40,
  "retryable":true
}
```

The client may begin a new request, but the platform does not pretend it can reproduce the same stochastic sequence. If a particular model/runtime supports checkpointed deterministic continuation, that can be a later capability with an explicit contract.

### Lease fencing

Workers receive `(attempt_id, lease_epoch)`. Every state transition and frame includes it. When a lease expires and is reassigned, the epoch increments. KV conditional writes and the stream gateway reject older epochs. This protects against a paused worker returning after the scheduler has moved on.

### Multi-AZ design

- Gateways, routers, schedulers, queues, and workers span at least three availability zones.
- Control metadata and invocation state replicate across zones.
- Assignments prefer local queue/worker paths but do not depend on one zonal coordinator.
- The scheduler avoids placing all replicas of a high-availability deployment in one zone.
- Artifact regional storage and cache metadata survive a zone loss; individual node caches are disposable.

If one zone fails, leases expire, pre-output work is retried, and autoscaling replaces capacity in healthy zones. Already-started streams on lost workers terminate explicitly.

### Regional disaster and residency

The deployment lists allowed regions. A client or global traffic manager may fail over only to an allowed region whose `RegionalPreparation` is ready for the exact revision digest. Idempotency is region-scoped by default for latency. For opt-in cross-region failover, replicate the idempotency request key and terminal pointer, accepting some extra latency and explaining a narrow duplicate-compute window during disaster.

Do not silently copy artifacts or prompts across a residency boundary to improve availability.

### Control-plane outage

Regional data planes keep a signed snapshot with version and expiry. During a global control outage they may:

- serve aliases and revisions from the last unexpired verified snapshot;
- scale existing verified revisions using local artifacts;
- reject deployment changes and unknown revisions;
- fail closed when policy or residency cannot be proven.

This avoids placing the global metadata database in every invocation’s failure path.

### Usage accounting

Workers append attempt usage events with `(request_id, attempt_id, event_seq)`. The usage pipeline deduplicates by that key. Bill only according to the product contract—normally the winning attempt’s visible work, while platform-caused failed attempts are internal cost. A transactional outbox or durable append before worker teardown reduces lost usage events.

### Failure modes and recovery

| Failure | Handling |
|---|---|
| Worker dies before output | Lease expires; retry if deadline allows |
| Worker dies after stream begins | Fence epoch; terminal stream error; no transparent replay |
| Old worker resumes | Old epoch rejected by state store and stream gateway |
| Result stored but response lost | Idempotency retry returns winning stored result |
| Status pipeline lags | Hot invocation state remains authoritative; UI shows telemetry delay |
| One AZ fails | Rebuild leases and capacity in remaining zones |
| Global control plane fails | Serve last verified regional snapshot; freeze mutations |

### Observability

Track lease expiration, stale-epoch rejection, duplicate attempt rate, completion-CAS losers, pre-output retry success, interrupted streams, idempotency hits/mismatches, zonal failover time, snapshot age, and usage-event reconciliation gaps. Trace every request with tenant-safe correlation IDs across router, queue, scheduler, worker, and stream gateway.

### Tradeoff

We guarantee one visible result producer, not exactly-once physical execution. That distinction is honest and implementable. Fencing and idempotency add state writes, but they isolate users from the most damaging duplicates.

> **What I would say aloud:** “I would never claim exactly-once inference. Internally, two attempts can compute during a failure race. The guarantee I can enforce is one winning completion for unary calls and one visible producer epoch for streams.”

---

# 7. Final design, requirements check, follow-ups, and pitfalls

## 7.1 Concise final design

The system separates a consistency-oriented global control plane from regional serving data planes.

- The control plane creates immutable, digest-addressed deployment revisions in SQL, prepares artifacts in allowed regions, and atomically updates aliases.
- Regional gateways authenticate callers and derive tenant identity. Routers resolve an alias once to an exact revision and create an idempotent invocation record in a sharded KV store.
- Admission predicts queue, cold-start, and execution time against the request deadline. Hopeless work is rejected before consuming scarce capacity.
- Bounded queues combine weighted tenant fairness, earliest deadlines, and compatible batching.
- A locality-aware scheduler filters hard constraints, then scores capacity, missing artifact bytes, fragmentation, risk, and cost.
- Immutable artifacts move through regional object storage, regional SSD, node NVMe, host RAM, and accelerator memory. Singleflight suppresses duplicate loads.
- Workers are lease-fenced. Unary requests use conditional completion; streams use a single visible producer epoch and ordered sequence numbers.
- Multi-AZ replication, signed regional snapshots, explicit residency, circuit breakers, backpressure, and telemetry keep the platform reliable without putting the global control plane in the hot path.

```mermaid
flowchart LR
    Control["Global control plane"] -->|"signed revisions"| Region["Regional data plane"]
    Region --> Admit["Admission + fair queues"]
    Admit --> Place["Locality-aware scheduler"]
    Place --> Serve["Fenced accelerator workers"]
    Serve --> Observe["Results + usage + traces"]
```

## 7.2 Requirements check

| Requirement | Where it is satisfied |
|---|---|
| Create immutable revision | Control API, SQL transaction/outbox, digest verification, regional preparation |
| Invoke unary or streaming | Gateway, pinned revision, admission, queues, scheduler, worker, stream gateway |
| Observe/cancel | Invocation KV state, event materialization, best-effort cancellation CAS |
| 2M peak RPS | Regional partitioning, sharded invocation KV, asynchronous telemetry |
| Warm overhead SLO | Local snapshots, in-memory lease directory, bounded queue, ready-replica path |
| Deadline contract | Predictive admission, dequeue recheck, fast rejection |
| Availability | Multi-AZ data plane, leases, retries before output, signed control snapshots |
| Fairness and utilization | Cost tokens, weighted fair queues, continuous batching, locality-aware packing |
| Consistency | Immutable revisions, linearizable alias CAS, request pinning, fenced producer epochs |
| Residency | Allowed-region filters, regional preparation, fail-closed policy |

## 7.3 Realistic interviewer follow-up questions with strong sample answers

### Follow-up 1: “Why not use Kubernetes autoscaling and stop there?”

**Strong answer:** “Kubernetes can create pods, but the hard scheduling unit here is not a pod count. It is accelerator memory, artifact locality, runtime compatibility, deadline slack, and predicted accelerator-seconds. I would use Kubernetes as the substrate if convenient, but add a domain scheduler and admission layer above it. Otherwise a free GPU with no 50 GB artifact looks equivalent to a cached node even though their start times differ by tens of seconds.”

### Follow-up 2: “How do you avoid thundering-herd cold starts?”

**Strong answer:** “Coalesce starts by `(revision, pool, node generation)` using a leased singleflight record. Followers wait on one load. Bound large fetches with regional and node semaphores, reserve network bandwidth, and apply exponential backoff with jitter. Autoscaling should be based on predicted accelerator work and cache locality, not one new replica per queued request.”

### Follow-up 3: “What happens if the alias changes while requests are queued?”

**Strong answer:** “Nothing changes for already admitted requests. Alias resolution happens once, and the invocation stores the immutable revision ID. New requests see the new alias after the linearizable update reaches their router snapshot. That produces a clean boundary and makes retries reproducible.”

### Follow-up 4: “Can status be eventually consistent if cancellation matters?”

**Strong answer:** “The analytical status view may lag, but cancellation and terminal-state arbitration use the authoritative hot invocation record with conditional writes. The UI can combine that record with delayed detailed events. I would not base cancellation on the materialized analytics view.”

### Follow-up 5: “How would you support spot/preemptible accelerators?”

**Strong answer:** “Use them for service classes and models that tolerate interruption. Drain on preemption notice, stop admitting long work, and preserve node-cache manifests where possible. Retry only pre-output attempts. Keep reserved/on-demand capacity for strict latency tiers and for streams, because an interrupted stream cannot be transparently replayed.”

### Follow-up 6: “Would you shard the queue by model?”

**Strong answer:** “I would bucket by compatible pool and maintain model/revision subqueues for batching, but the fairness decision must remain tenant-aware across those subqueues. One physical queue per revision creates 100,000 mostly idle queues and lets a tenant gain share by spreading traffic across models.”

### Follow-up 7: “How do you roll out a new runtime safely?”

**Strong answer:** “Runtime images are immutable digests in a revision. Prepare and canary the new revision, verify artifact/runtime ABI, direct a small alias weight or explicit canary alias to it, compare errors/latency, and atomically move `production`. Existing invocations remain pinned. Rollback is another alias CAS, not an in-place mutation.”

### Follow-up 8: “How do you choose cache eviction?”

**Strong answer:** “Use size-aware expected reuse value rather than plain LRU: predicted requests saved times reload cost, divided by bytes, with penalties for memory fragmentation and residency constraints. Evict accelerator memory before node NVMe when possible. Monitor ‘evicted then reloaded soon’ as direct evidence that the policy is wrong.”

### Follow-up 9: “What if an input is too large to send inline?”

**Strong answer:** “Accept a signed regional object reference plus digest. The gateway validates ownership and residency, and the worker fetches through a scoped short-lived credential. The client cannot make the worker fetch an arbitrary URL. The invocation records the input digest for idempotency and audit.”

### Follow-up 10: “How do you prevent side channels between tenants?”

**Strong answer:** “Use separate security classes and do not co-locate tenants requiring hard isolation. Encrypt artifacts and temporary inputs, issue scoped credentials, zero accelerator memory between incompatible tenants, disable unsafe peer sharing, and partition cache namespaces where policy requires it. Shared immutable public/runtime layers are safer than sharing tenant-specific weights or KV state.”

### Follow-up 11: “What metric drives autoscaling?”

**Strong answer:** “Predicted outstanding accelerator-seconds by compatibility pool, split by deadline/service class, plus memory pressure and cache locality. QPS alone is inadequate. I would also include cold-load lead time, because a controller that reacts after the queue grows cannot meet a short SLO for a 14 GB artifact.”

### Follow-up 12: “Can you offer exactly-once billing?”

**Strong answer:** “I can make billing events effectively once through deduplication by `(request, attempt, event sequence)` and reconcile them against the winning invocation. I would not claim exactly-once physical execution. The product contract should say whether customer-caused errors, cancellation, or visible partial output are billable.”

## 7.4 Common pitfalls

1. **Treating serverless as instant.** Scale-to-zero moves artifact transfer and model loading into someone’s latency budget.
2. **Drawing a generic API → queue → GPU diagram without tracing state.** Explain alias pinning, idempotency, admission, assignment, and completion.
3. **Using QPS as the only capacity metric.** Inference cost depends on model, shape, sequence length, and batching.
4. **Claiming exactly-once execution.** Prefer fenced attempts and one visible completion.
5. **Retrying a stream after output begins.** That can duplicate or change stochastic output.
6. **Ignoring artifact locality.** A free accelerator is not useful if weights cannot arrive before the deadline.
7. **Letting cache metadata become correctness truth.** Verify bytes and leases at the node.
8. **One unbounded FIFO.** It causes head-of-line blocking, missed deadlines, and noisy-neighbor failures.
9. **Trusting tenant IDs from request bodies.** Identity and residency policy come from authentication.
10. **Putting global control services in the hot path.** Regional serving must survive a control-plane outage with verified snapshots.
11. **Skipping model memory arithmetic.** Accelerator fragmentation and KV/runtime memory can invalidate replica-count assumptions.
12. **Promising cross-region failover without discussing residency and artifact readiness.** Availability cannot override policy silently.

## 7.5 A practical 45-minute delivery plan

| Interview minute | Goal |
|---|---|
| 0–5 | Clarify model/request types, three core operations, scale-to-zero meaning, deadlines, residency, and stream retry semantics |
| 5–7 | Name core entities; emphasize revision versus invocation versus attempt |
| 7–12 | Define create, invoke, status/cancel interfaces; derive identity from auth |
| 12–25 | Build control path, warm invoke, cold invoke, and status/stream path one at a time |
| 25–37 | Deep dive into artifact-aware cold starts and deadline/fairness admission |
| 37–43 | Deep dive into fencing, streaming failures, and multi-AZ behavior |
| 43–45 | Summarize tradeoffs and verify every requirement |

The interview budget controls what you say live, not how much you should understand. In a real interview, state the baseline and one key tradeoff per component, then let the interviewer pull you deeper. This document is intentionally expansive so you can practice choosing what to compress.

## Public framework references

- [Hello Interview — System Design Delivery Framework](https://www.hellointerview.com/learn/system-design/in-a-hurry/delivery)
- [Hello Interview — System Design Requirements Gathering](https://www.hellointerview.com/blog/system-design-requirements)
- [Hello Interview — API Design for System Design Interviews](https://www.hellointerview.com/learn/system-design/core-concepts/api-design)
- [Hello Interview — Data Modeling for System Design Interviews](https://www.hellointerview.com/learn/system-design/core-concepts/data-modeling)

