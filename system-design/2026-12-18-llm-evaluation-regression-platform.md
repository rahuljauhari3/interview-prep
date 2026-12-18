# Design a Large-Scale LLM Evaluation and Regression Platform

**Difficulty:** Staff / hard  
**Primary themes:** AI inference serving, reproducible data pipelines, queues, scheduling, caching, statistical correctness, reliability, consistency, observability  
**Interview time budget:** 40–45 minutes  
**Educational walkthrough:** intentionally more detailed than what you would say during the interview

This original walkthrough follows the public [Hello Interview System Design Delivery Framework](https://www.hellointerview.com/learn/system-design/in-a-hurry/delivery): clarify and prioritize requirements, name core entities, define interfaces, build the simplest complete design one operation at a time, and use the remaining time for deep dives driven by non-functional requirements. It also applies Hello Interview's [API-design](https://www.hellointerview.com/learn/system-design/core-concepts/api-design) and [data-modeling](https://www.hellointerview.com/learn/system-design/core-concepts/data-modeling) guidance by keeping the interface step bounded and introducing detailed fields beside the components and access patterns that require them.

## Rotation note

Recent walkthroughs covered offline field synchronization, secret distribution, incremental materialized views, data clean rooms, lineage, cache invalidation, database repartitioning, progressive deployment, serverless online inference, and API metering. The repository also contains an earlier general batch-inference platform. Today's problem is deliberately different: the inference fleet is one subsystem inside a reproducible evaluation product whose difficult contracts are experiment identity, deterministic comparison, judge bias, partial recomputation, statistical release gates, and auditable decisions.

---

## Interviewer prompt

> Design a multi-tenant platform that evaluates candidate LLMs, prompts, retrieval configurations, and agent policies before production release. Teams should upload or reference versioned datasets, define evaluation suites, run multiple candidate and baseline configurations, compute deterministic and model-judged metrics, inspect failures, and configure regression gates. The platform must scale to billions of model calls per day, reuse safe prior work, remain reproducible months later, and never approve a release from incomplete or statistically invalid results.

Examples include comparing a new model checkpoint with the current production model, testing prompt changes across languages, measuring retrieval quality, replaying tool-use traces, and detecting safety regressions.

## Targeted clarifying questions with assumed interviewer answers

### Product surface

**Candidate:** What are the three core user actions?

**Interviewer:** A team creates a versioned evaluation suite, launches a run comparing one or more candidates with a baseline, and reviews results or an automated release-gate decision.

**Candidate:** What can a candidate configuration include?

**Interviewer:** An immutable model revision plus decoding parameters, system prompt, optional retrieval snapshot, tool-policy version, and runtime image. Treat all of those as part of candidate identity.

**Candidate:** Are datasets uploaded directly?

**Interviewer:** Support immutable uploaded manifests and references to approved object-store snapshots. Dataset rows may include prompts, expected answers, grading rubrics, conversation history, attachments, and stratification tags.

**Candidate:** Do users need interactive per-example debugging?

**Interviewer:** Yes. The bulk run is asynchronous, but users should inspect a sampled failure and rerun one example within seconds.

### Evaluation semantics

**Candidate:** Which metric types are required?

**Interviewer:** Deterministic metrics such as exact match, schema validity, latency, cost, and tool-call correctness; custom sandboxed graders; and model-as-judge metrics. A suite can require multiple judge votes.

**Candidate:** Is a judge score treated as ground truth?

**Interviewer:** No. Store individual judge votes, prompt/version identity, and calibration data. Release gates may require confidence intervals, minimum sample sizes, paired comparison, and human review for sensitive regressions.

**Candidate:** What does reproducible mean if hosted model providers change behavior?

**Interviewer:** Reproduce everything under our control and record everything else: model/provider revision, request, response, timestamps, region, seed if supported, runtime image, tokenizer, judge prompt, and dependency versions. Do not promise bitwise replay for an opaque external model.

**Candidate:** Can a running suite or dataset change?

**Interviewer:** No. Launch resolves aliases into immutable content digests and seals a run specification. Editing a suite creates a new version.

### Scale and service objectives

**Candidate:** What scale should I assume?

**Interviewer:** Ten thousand tenants, 100,000 runs per day, 20 billion logical example-candidate evaluations per day, and 60 billion model calls per day after candidate, baseline, retry, and judge calls. Payloads and traces add 3 PB per day before compression. Peak dispatch is 1.5 million model calls per second.

**Candidate:** What latency and availability matter?

**Interviewer:** Run creation and status reads should be under 500 ms p95. A 10,000-example, two-candidate suite should start within 30 seconds and finish within 20 minutes when capacity is available. Interactive reruns should start within two seconds. The control plane targets 99.95%; execution is asynchronous and resumable.

**Candidate:** What durability is required?

**Interviewer:** Once a result shard is acknowledged, it must survive a zone failure. A finalized report and release decision must remain reproducible and auditable for at least one year.

### Consistency and security

**Candidate:** Can status and aggregate dashboards be eventually consistent?

**Interviewer:** Yes, with visible freshness. Run sealing, cancellation epoch, report finalization, and release-gate decision must be strongly consistent per run.

**Candidate:** How is tenant identity handled?

**Interviewer:** Derive it from authentication. Do not accept an authoritative tenant ID from request bodies. Dataset access, model credentials, caches, sandboxes, and artifacts are tenant-scoped unless an administrator explicitly marks an object public.

### Scope

**Candidate:** Should I design model training, a general notebook product, or the production deployment system?

**Interviewer:** No. The output is a signed decision that a separate deployment system can consume. Focus on suite/run lifecycle, orchestration, inference and grading, reproducibility, aggregation, caching, and release gates.

> **What I would say aloud:** “This is not merely a large batch job. The product's unit of correctness is a sealed experiment whose examples, candidates, graders, outputs, aggregates, and decision can be traced to immutable identities.”

---

# Candidate walkthrough

## 1. Requirements (~5 minutes)

### Core functional requirements

1. **Create immutable evaluation suites.** A team versions a dataset snapshot, candidate/baseline specifications, metric graph, sampling and stratification policy, and regression-gate policy.
2. **Execute and inspect evaluations.** The platform expands a sealed run into example-candidate tasks, performs inference and grading, supports cancellation/retry, and exposes progress plus per-example traces.
3. **Finalize a trustworthy comparison.** It computes aggregates and uncertainty, evaluates release gates only from a complete valid frontier, publishes an immutable report, and supports signed downstream consumption.

### Quantified non-functional requirements

- **Scale:** 100,000 runs/day, 20 billion logical example-candidate evaluations/day, 60 billion model calls/day, 1.5 million calls/s peak, and 3 PB/day raw artifacts.
- **Latency:** control-plane operations below 500 ms p95; ordinary runs start within 30 seconds; interactive single-example reruns start within two seconds; a 10,000-example two-candidate run completes within 20 minutes when admitted capacity exists.
- **Durability:** accepted result shards survive one-zone failure; sealed reports and decision evidence remain durable for at least one year.
- **Correctness and reproducibility:** no finalized report omits a required logical task; retries do not double-count; aggregation is deterministic for a fixed sealed run; uncertainty and exclusions are explicit.
- **Availability and isolation:** control plane 99.95%; asynchronous execution resumes after worker or regional failure; tenant budgets and fair scheduling prevent a large run from starving interactive work.

### Scope

In scope:

- immutable dataset and suite versions;
- candidate and grader identities;
- execution DAG expansion and scheduling;
- managed and external model endpoints;
- deterministic and model-judged metrics;
- artifact storage, lineage, caching, aggregation, and release gates;
- interactive example reruns;
- cancellation, retries, observability, security, and audit.

Out of scope:

- model training and checkpoint production;
- production traffic routing or deployment rollout;
- annotation-workforce management beyond a human-review queue;
- designing every evaluation metric;
- guaranteeing deterministic output from an opaque external provider;
- arbitrary untrusted internet access from custom graders.

### Consistency and availability contract

| Operation | Consistency contract | Availability choice |
|---|---|---|
| Create suite version | Strongly committed immutable metadata | Fail if authoritative metadata quorum is unavailable |
| Seal run | Linearizable transition resolving every alias to a digest | Fail rather than launch an ambiguous experiment |
| Task execution | At-least-once delivery, exactly-once logical result selection | Continue asynchronously through retries |
| Progress dashboard | Eventually consistent with `as_of_event_seq` and lag | Serve stale progress visibly |
| Cancel run | Strong cancellation epoch; already-running calls may finish but cannot publish into a newer epoch | Prefer prompt stop, not instant physical termination |
| Finalize report | Linearizable compare-and-set on complete result frontier and aggregation version | Fail closed on missing, invalid, or uncertain state |
| Release decision | Immutable signed decision over a finalized report hash | Never recompute silently after publication |
| Cached inference | Immutable lookup by complete execution identity | Bypass cache on uncertainty |

Exactly-once refers to logical selection, not transport. A task may run more than once. The report selects one valid result for each logical key and rejects conflicting results that should have been deterministic.

> **What I would say aloud:** “I separate liveness from truth. Workers and projections are retryable and eventually consistent; sealing and finalization are per-run authoritative barriers.”

---

## 2. Core entities (~2 minutes)

- **DatasetVersion** — immutable manifest of evaluation examples and content digests.
- **CandidateSpec** — immutable model, prompt, retrieval, tool, runtime, and decoding identity.
- **GraderSpec** — immutable deterministic, sandboxed, model-judge, or human-review definition.
- **SuiteVersion** — versioned evaluation graph, sampling policy, strata, and gates.
- **EvaluationRun** — sealed execution of one suite version over resolved candidates.
- **LogicalTask** — one deterministic unit such as candidate inference or judge vote.
- **TaskAttempt** — a physical retry of a logical task.
- **ResultArtifact** — content-addressed output, trace, score, or shard.
- **Aggregate** — metric/stratum summary with sample counts and uncertainty.
- **ReleaseDecision** — immutable pass, fail, or review outcome over a finalized report.
- **BudgetAccount** — tenant quota, reserved capacity, and measured cost.

> **What I would say aloud:** “LogicalTask is the idempotent unit. TaskAttempt is expendable. Keeping those separate lets the scheduler retry freely without allowing aggregation to count the same work twice.”

---

## 3. API or system interface (~5 minutes)

The external control plane uses REST for clarity. Internal dispatch and worker communication use gRPC streams. Following Hello Interview's API guidance, the goal is a reasonable contract tied to the core operations, not exhaustive endpoint design.

### Identity derivation

The gateway derives this context from OAuth/mTLS credentials:

```json
{
  "tenant_id": "tenant_acme",
  "principal_id": "user_42",
  "roles": ["eval_admin"],
  "credential_scope": ["dataset:read", "run:create", "decision:read"]
}
```

Request bodies never choose the authoritative tenant. Workers receive short-lived capabilities scoped to one task, artifact prefix, model endpoint, and attempt epoch.

### 3.1 Create an immutable suite version

```http
POST /v1/evaluation-suites
Authorization: Bearer <token>
Idempotency-Key: checkout-agent-suite-v7
Content-Type: application/json

{
  "name": "checkout-agent-release",
  "dataset": {
    "manifest_uri": "obj://approved-evals/checkout/manifest-v12.json",
    "expected_digest": "sha256:91a8...b14f"
  },
  "candidates": [
    {"alias": "production-baseline"},
    {"alias": "candidate-release-2026-12-18"}
  ],
  "graders": [
    {"grader_id": "tool-sequence-v3", "required": true},
    {"grader_id": "policy-judge-v8", "votes": 3, "required": true}
  ],
  "sampling": {
    "strategy": "STRATIFIED_ALL",
    "strata": ["locale", "risk_tier", "tool_family"]
  },
  "gates": [
    {
      "metric": "task_success",
      "comparison": "PAIRED_DELTA_LCB",
      "threshold": -0.005,
      "confidence": 0.95,
      "minimum_pairs": 10000
    }
  ]
}
```

```json
{
  "suite_id": "suite_771",
  "suite_version": 7,
  "state": "DRAFT",
  "spec_digest": "sha256:384c...7e90"
}
```

Publishing validates the manifest, grader graph, permissions, and gate syntax, then makes the version immutable.

### 3.2 Launch and seal a run

```http
POST /v1/evaluation-runs
Authorization: Bearer <token>
Idempotency-Key: release-2026-12-18-rc3

{
  "suite_id": "suite_771",
  "suite_version": 7,
  "candidate_bindings": {
    "production-baseline": "model://prod/checkout@sha256:aa11...",
    "candidate-release-2026-12-18": "model://registry/checkout-rc3@sha256:bb22..."
  },
  "service_class": "RELEASE_GATE",
  "deadline": "2026-12-18T08:00:00Z",
  "maximum_cost_usd": 25000
}
```

```json
{
  "run_id": "run_8841",
  "state": "SEALED",
  "run_spec_digest": "sha256:d190...45c2",
  "expected_logical_tasks": 8400000,
  "event_seq": 1
}
```

The service resolves mutable aliases, verifies artifact digests, snapshots provider capabilities, assigns an `execution_epoch`, and seals the run.

### 3.3 Read progress

```http
GET /v1/evaluation-runs/run_8841
Authorization: Bearer <token>
```

```json
{
  "run_id": "run_8841",
  "state": "RUNNING",
  "logical_tasks": {
    "expected": 8400000,
    "succeeded": 6110020,
    "running": 8210,
    "retryable_failed": 190,
    "terminal_failed": 0
  },
  "estimated_completion_at": "2026-12-18T07:41:00Z",
  "estimated_cost_usd": 18320.44,
  "as_of_event_seq": 1477210,
  "projection_lag_ms": 820
}
```

### 3.4 Inspect a result

```http
GET /v1/evaluation-runs/run_8841/examples/ex_901/results?candidate=candidate-release-2026-12-18
```

```json
{
  "example_id": "ex_901",
  "candidate_digest": "sha256:bb22...",
  "request_artifact": "artifact://sha256/31dc...",
  "response_artifact": "artifact://sha256/91ef...",
  "trace_artifact": "artifact://sha256/21aa...",
  "metrics": {
    "schema_valid": true,
    "task_success": 0,
    "latency_ms": 8420,
    "input_tokens": 4880,
    "output_tokens": 721
  },
  "judge_votes": [
    {"judge_digest": "sha256:j1...", "score": 0, "reason_artifact": "artifact://sha256/r1..."},
    {"judge_digest": "sha256:j1...", "score": 1, "reason_artifact": "artifact://sha256/r2..."},
    {"judge_digest": "sha256:j1...", "score": 0, "reason_artifact": "artifact://sha256/r3..."}
  ],
  "selected_result_version": 1
}
```

Sensitive prompt and response artifacts require a separate permission and produce audit records.

### 3.5 Interactive rerun

```http
POST /v1/evaluation-runs/run_8841/examples/ex_901:rerun
Authorization: Bearer <token>
Idempotency-Key: debug-ex901-2

{
  "candidate_digest": "sha256:bb22...",
  "reuse_cached_result": false,
  "debug_trace_level": "FULL"
}
```

This creates a child debug run. It does not mutate the sealed parent or its release decision.

### 3.6 Cancel a run

```http
POST /v1/evaluation-runs/run_8841:cancellations
Authorization: Bearer <token>
Idempotency-Key: cancel-run-8841

{"reason": "Candidate artifact revoked"}
```

```json
{
  "run_id": "run_8841",
  "state": "CANCELLING",
  "cancellation_epoch": 2,
  "event_seq": 1500201
}
```

### 3.7 Final report and decision

```http
GET /v1/evaluation-runs/run_8841/report
```

```json
{
  "run_id": "run_8841",
  "state": "FINALIZED",
  "report_digest": "sha256:f81c...d902",
  "result_frontier": {
    "expected": 8400000,
    "selected_valid": 8400000,
    "excluded": 0
  },
  "decision": {
    "status": "FAIL",
    "decision_digest": "sha256:ab10...",
    "failed_gates": ["task_success:locale=es-MX"],
    "signature": "base64-platform-signature"
  }
}
```

> **What I would say aloud:** “A debug rerun is a new child experiment. Mutating a sealed run would destroy the meaning of its report hash and make release decisions unauditable.”

---

## 4. Data flow

This system is a pipeline, so a concise data flow is useful.

### Control-plane flow

1. Validate the suite and resolve every referenced object to an immutable digest.
2. Seal `EvaluationRun` with dataset, candidates, graders, metric code, runtime, policy, and budget identities.
3. Read the dataset manifest and create logical task descriptors lazily by partition.
4. Write task-range records and enqueue lightweight range references through a transactional outbox.

### Execution flow

1. A scheduler leases a task range to a compatible worker pool.
2. A worker materializes examples, checks the tenant-safe cache, and batches compatible cache misses.
3. It invokes a managed model worker or approved external endpoint.
4. It writes response and trace artifacts to object storage before committing a small result manifest.
5. Deterministic graders and judge tasks consume candidate outputs.
6. The result selector accepts one valid result per logical task key and emits an immutable result event.

### Aggregation and decision flow

1. Incremental aggregators update provisional metric sketches and paired counts.
2. A completion reconciler compares expected task ranges with selected valid results.
3. Final aggregation recomputes deterministic summaries from immutable selected-result manifests.
4. The gate engine evaluates minimum samples, confidence bounds, stratum rules, budgets, and human-review requirements.
5. The report service writes a canonical report, hashes it, signs the decision, and publishes an outbox event.

> **What I would say aloud:** “Provisional dashboards are stream-processed hints. Finalization performs a separate reconciliation and deterministic reduction, so a lost projector update cannot approve a release incorrectly.”

---

## 5. High-level design (~10–15 minutes)

Build the simplest complete system one operation at a time.

### Compact architecture

```mermaid
flowchart TD
    A["CLI / web client"] --> B["Evaluation control plane"]
    B --> C["Metadata DB + outbox"]
    C --> D["Planner + fair scheduler"]
    D --> E["Inference and grader workers"]
    E --> F["Artifact object store"]
    E --> G["Result selector + event log"]
    G --> H["Aggregators + gate engine"]
    H --> C
```

### Operation 1: publish immutable inputs

Dataset ingestion validates a manifest rather than inserting billions of rows into the metadata database.

```text
DatasetVersion(
  tenant_id, dataset_id, version,
  manifest_uri, manifest_digest,
  schema_digest, row_count,
  partition_count, sensitivity_class,
  encryption_key_ref, created_at
)

DatasetPartition(
  dataset_id, version, partition_id,
  object_uri, content_digest,
  first_example_id, last_example_id,
  row_count, compressed_bytes
)
```

The manifest contains stable `example_id`s. Duplicate IDs or mutable object references fail publication. Workers verify partition hashes before execution.

Candidate identity includes every factor that can change output:

```text
CandidateSpec(
  tenant_id, candidate_id, version,
  model_artifact_digest,
  provider_model_revision,
  tokenizer_digest,
  system_prompt_digest,
  retrieval_snapshot_digest,
  tool_policy_digest,
  runtime_image_digest,
  decoding_parameters_canonical,
  seed_policy,
  spec_digest
)
```

This prevents the cache and report from conflating “same model name” with identical execution.

### Operation 2: seal a run

The control plane uses a relational metadata store because state transitions, tenant ownership, uniqueness, and per-run transactions matter more than raw write throughput.

```text
SuiteVersion(
  tenant_id, suite_id, version,
  dataset_version_ref,
  candidate_aliases,
  grader_graph_digest,
  sampling_policy,
  gate_policy_digest,
  state, spec_digest
)

EvaluationRun(
  tenant_id, run_id,
  suite_id, suite_version,
  sealed_spec_uri, sealed_spec_digest,
  execution_epoch, cancellation_epoch,
  service_class, state,
  expected_task_count,
  selected_valid_count,
  terminal_failure_count,
  budget_limit, created_by,
  created_at, finalized_at
)
```

One transaction inserts the run, reserves budget, records resolved digests, and appends `RUN_SEALED` to an outbox. The response is returned only after the metadata quorum commits.

### Operation 3: plan without exploding metadata

Twenty billion evaluations per day make one database row per pending task expensive. The planner creates coarse task ranges:

```text
TaskRange(
  run_id, stage_id, range_id,
  dataset_partition_id,
  candidate_digest,
  grader_digest,
  start_offset, end_offset,
  dependency_frontier,
  state, lease_epoch,
  completed_bitmap_uri
)
```

A range might represent 10,000 examples. The queue contains only `(run_id, stage_id, range_id, scheduling_class)`. Workers split a range locally and checkpoint a compressed completion bitmap plus result manifests. Sparse retries create smaller repair ranges.

The planner's DAG stages are:

1. candidate/baseline inference;
2. deterministic grading;
3. model-judge votes;
4. optional human-review sample;
5. aggregation;
6. final reconciliation and gate decision.

Dependencies are between stage frontiers, not individual queue messages.

### Operation 4: schedule and execute inference

The global scheduler chooses a regional pool based on:

- tenant and data-residency policy;
- model/runtime compatibility;
- GPU, CPU, memory, and accelerator requirements;
- service class and deadline;
- remaining tenant budget;
- queue age and fair-share deficit;
- model locality and load cost.

The worker receives a short lease. It fetches a partition, constructs canonical requests, and checks a tenant-scoped content-addressed cache. Misses are grouped by compatible candidate and shape, then dispatched to inference workers.

For an internal model worker, dynamic batching raises throughput. For an external provider, a connector enforces rate limits, request IDs, retries, and provider-specific timeout rules.

### Operation 5: publish artifacts before results

Large prompts, outputs, token log probabilities, and traces live in encrypted object storage:

```text
ResultArtifact(
  tenant_id, artifact_digest,
  object_uri, artifact_type,
  encrypted_size, key_ref,
  sensitivity_class, retention_class,
  created_at
)

LogicalResult(
  run_id, logical_task_key,
  selected_attempt_id,
  result_version,
  request_digest, output_digest,
  trace_digest, metric_payload,
  execution_identity_digest,
  status, committed_at
)
```

The worker uploads immutable objects first. It then conditionally inserts a `LogicalResult` using the logical key:

```text
run_id
+ stage_id
+ example_id
+ candidate_digest
+ grader_digest or vote_index
+ execution_epoch
```

If a retry already committed an equivalent result, the attempt becomes duplicate-success. If the operation was supposed to be deterministic but the digest differs, mark `RESULT_DIVERGENCE` and block finalization rather than silently selecting by arrival time.

### Operation 6: aggregate and finalize

The event log feeds provisional aggregators keyed by `(run, candidate, metric, stratum)`. They maintain counts, sums, histograms, paired deltas, and mergeable sketches.

```text
Aggregate(
  run_id, aggregate_version,
  candidate_digest, baseline_digest,
  metric_id, stratum_key,
  valid_count, excluded_count,
  point_estimate,
  lower_confidence_bound,
  upper_confidence_bound,
  cost_sum, latency_histogram_uri,
  source_frontier, state
)
```

These provisional rows power dashboards but cannot authorize deployment.

Finalization performs:

1. verify run state is `RUNNING` and not cancelled;
2. reconcile every expected task range and selected result;
3. verify required graders and vote counts;
4. freeze an immutable selected-result manifest;
5. run deterministic aggregation from that manifest;
6. validate sample sizes and exclusion policy;
7. evaluate gates;
8. write report, report hash, decision, and audit event in one metadata transaction;
9. emit `DECISION_FINALIZED` through the outbox.

### Read path

Status and lists use denormalized projections keyed by tenant, state, owner, suite, and creation time. A single-result inspection reads the authoritative result manifest, then authorized artifact URLs. Reports read immutable report objects by digest.

> **What I would say aloud:** “I avoid creating billions of pending-task rows. Metadata tracks ranges; immutable result manifests provide fine-grained truth; repair ranges represent only holes.”

---

## Scale estimates that change concrete decisions

### Logical evaluation throughput

```text
20,000,000,000 logical evaluations/day ÷ 86,400
≈ 231,000 evaluations/s average
```

If each evaluation creates three model calls on average—candidate/baseline work plus judge votes:

```text
60,000,000,000 calls/day ÷ 86,400
≈ 694,000 calls/s average
```

At 1.5 million calls/s peak, neither one relational task row nor one queue message per call is attractive. Task ranges, local expansion, batched result manifests, and partitioned logs become concrete requirements.

### Queue metadata

Assume 10,000 logical tasks per range:

```text
20 billion tasks/day ÷ 10,000
= 2 million range records/day
```

Two million durable range records/day is manageable across sharded metadata and log storage. Twenty billion individual pending rows are not.

### Artifact volume

```text
3 PB/day ÷ 86,400 ≈ 34.7 GB/s average writes
```

At a 3× peak, object ingress can exceed 100 GB/s. Workers must write directly to regional object storage, compress text and traces, and avoid proxying artifacts through the control plane.

If structured metadata averages 1 KiB per selected logical result:

```text
20 billion × 1 KiB ≈ 18.6 TiB/day
```

Even small per-result rows are expensive. Store compact columnar result shards and keep only lookup-critical indexes in a wide-column/result-index store. The relational database holds range/frontier summaries, not every score.

### Model-call compute

Assume an average call consumes 2,000 input tokens and 300 output tokens:

```text
60 billion × 2,300 ≈ 138 trillion tokens/day
≈ 1.6 billion tokens/s average
```

The number is intentionally enormous: the platform must use multiple heterogeneous fleets and external providers, enforce budgets, cache identical work, and schedule by tokens rather than request count. A “one request equals one unit” quota would badly misprice long contexts.

### Cache value

If 15% of calls are exact reusable repeats:

```text
60 billion × 15% = 9 billion calls/day avoided
```

Even a modest hit rate changes cost materially. But an incomplete cache key can invalidate the experiment, so correctness outranks hit rate.

### Aggregation state

Suppose 1,000 active runs each expose 50 metrics over 100 strata and two candidates:

```text
1,000 × 50 × 100 × 2 = 10 million active aggregate keys
```

This is feasible in a partitioned stateful stream processor, but high-cardinality user-defined tags must be allow-listed or mapped into offline analysis rather than becoming live aggregate dimensions.

---

## 6. Deep dives (~10–15 minutes)

I would choose three deep dives: reproducible caching, fair and reliable execution, and statistically safe finalization.

## Deep dive 1: reproducibility, lineage, and cache correctness

### Where the baseline breaks

A naive cache uses `(model_name, prompt_text)` as its key. That is unsafe because output can change with:

- model weights or provider revision;
- tokenizer and chat template;
- system prompt;
- retrieval corpus or search result ordering;
- tool definitions and policy;
- decoding parameters and seed;
- runtime image, quantization, kernel, and precision;
- safety filters;
- external provider region or API version;
- grader prompt and judge model.

It may also leak sensitive prompts across tenants.

### Plausible approaches

| Approach | Advantages | Problems |
|---|---|---|
| No cache | Simplest correctness story | Repeats enormous expensive work |
| Cache by visible request | High hit rate, easy | Incorrect across hidden execution changes |
| Tenant-scoped exact execution cache | Safe, explainable | Lower hit rate; large identity metadata |
| Cross-tenant public cache | Efficient for public benchmarks | Equality/privacy leakage and policy complexity |
| Semantic cache | Reuses similar prompts | Changes evaluation semantics and contaminates measurements |

### Selection

Use a tenant-scoped exact cache by default. Semantic caching is not used for scored evaluation because substituting a similar prior answer changes the system being measured.

Canonical inference cache identity:

```text
tenant cache namespace
+ canonical request digest
+ immutable candidate spec digest
+ runtime/backend digest
+ external dependency snapshot digests
+ seed and determinism policy
+ cache schema version
```

For explicitly public benchmark inputs and platform-owned public models, an administrator may opt into a separate public namespace. Never infer public eligibility from matching content.

### Cache entries and provenance

```text
InferenceCacheEntry(
  namespace, execution_key,
  output_artifact_digest,
  trace_artifact_digest,
  execution_identity_digest,
  determinism_level,
  created_at, expires_at,
  revocation_epoch
)
```

Determinism levels:

- `BITWISE`: controlled runtime and deterministic kernel path;
- `SEMANTIC_FIXED_SEED`: fixed inputs but minor numeric variance possible;
- `RECORDED_EXTERNAL`: exact historical response reusable for comparison, not proof a new external invocation would match;
- `NON_REUSABLE`: time, tool, or nondeterministic dependency makes reuse invalid.

The suite policy decides which levels are eligible. A latency benchmark normally bypasses cached latency even if it reuses output for a downstream grader.

### Partial recomputation

Model and grader stages use separate identities. If the judge prompt changes but candidate output does not, reuse candidate inference and rerun judging. If only a gate threshold changes, recompute the gate from frozen aggregates or selected results without rerunning inference—but create a new report version and decision identity.

The lineage graph therefore records:

```mermaid
flowchart LR
    A["Dataset example"] --> B["Candidate execution"]
    C["Candidate spec"] --> B
    B --> D["Output artifact"]
    D --> E["Grader execution"]
    F["Grader spec"] --> E
    E --> G["Metric result"]
    G --> H["Aggregate and gate"]
```

### Revocation and retention

If a model artifact, grader, or dataset is revoked:

- new runs cannot resolve it;
- cache entries gain a revocation epoch and stop serving;
- existing reports remain immutable but display the revocation status;
- policy decides whether downstream deployment decisions are invalidated;
- artifacts under legal or incident hold are retained.

### Failure modes and observability

- Cache poisoning: validate producer capability, artifact digest, and execution identity before insertion.
- Hash collision concern: use modern cryptographic digest, include byte length and type, and support algorithm versioning.
- Mutable external endpoint: record provider response/request IDs and treat it as `RECORDED_EXTERNAL`.
- Retrieval drift: snapshot document and index versions; live search is marked non-reproducible.
- Time-dependent tool: record tool outputs as artifacts; rerun cannot claim identical environment.

Track hit rate by eligibility class, avoided tokens/cost, key-construction version, revoked hits prevented, cache divergence incidents, artifact verification failures, and lineage completeness.

> **What I would say aloud:** “The cache key is effectively the experiment's execution identity. If I cannot prove that every behavior-changing input is represented, I bypass the cache.”

## Deep dive 2: fair scheduling, retries, and exactly-once logical results

### Where the baseline breaks

FIFO queueing fails because:

- a billion-example backfill can starve interactive debugging;
- GPU requests vary by tokens, memory, model load, and expected output length;
- judge fan-out multiplies work late in a run;
- a provider outage causes retry storms;
- workers can finish after leases expire;
- cancellation races with result publication;
- retrying an expensive call can create divergent outputs and double cost.

### Scheduling approaches

| Approach | Advantages | Problems |
|---|---|---|
| Global FIFO | Simple | No tenant or service isolation |
| Strict priority | Protects release/debug jobs | Lower classes can starve |
| Per-tenant round robin | Fair request count | Ignores token and accelerator cost |
| Dominant-resource fair scheduling | Fair across CPU/GPU/memory/tokens | More state and estimation |
| Deadline-only scheduling | Helps urgent runs | Tenant can game deadlines; overload collapse |

### Selection

Use hierarchical weighted fair scheduling with admission control:

1. reserve a small pool for interactive reruns;
2. divide remaining capacity among service classes;
3. within a class, allocate tenant shares using dominant estimated resource cost;
4. age queued ranges to prevent starvation;
5. use earliest feasible deadline inside a tenant share;
6. prefer workers with warm model weights when the locality gain exceeds fairness debt.

The admission controller estimates:

```text
input tokens
+ maximum output tokens
+ judge fan-out
+ model loading memory/time
+ expected tool calls
+ provider price/rate limit
```

It reserves budget before dispatch and reconciles against actual usage afterward.

### Lease and fencing protocol

Every range lease includes `(run_id, range_id, lease_epoch, execution_epoch, cancellation_epoch)`.

A worker heartbeat extends the lease. A result commit succeeds only if:

- run execution epoch matches;
- cancellation epoch matches the lease;
- logical task belongs to the leased range;
- producer capability is valid;
- artifact digests exist;
- no valid selected result exists, or the new result is equivalent under the deterministic policy.

A late worker may finish uploading artifacts, but its stale epoch cannot publish them into the selected result set.

### At-least-once execution, exactly-once logical selection

Sequence:

1. Worker calls a model and uploads output.
2. Worker attempts conditional logical-result insert.
3. If the response is lost, it retries the same attempt ID.
4. If another attempt already won with the same output identity, mark duplicate.
5. If another attempt won with a different output where nondeterminism is allowed, retain both attempts but apply the run's selection policy.
6. If divergence is forbidden, block the run and surface an integrity incident.

For an external provider, include a provider idempotency key when supported. If timeout occurs after an uncertain provider commit and no idempotency contract exists, retry policy may accept duplicate spend but still prevents duplicate logical counting.

### Backpressure and outage behavior

Each connector maintains a circuit breaker and token bucket. When a provider degrades:

- stop launching new calls after error/latency thresholds;
- retain ranges durably;
- retry with exponential backoff and jitter;
- optionally route only if the sealed candidate permits an equivalent endpoint;
- preserve deadline and budget visibility;
- do not silently substitute another model revision.

The scheduler throttles upstream planning when queue age, artifact-store errors, or aggregation lag exceed safety thresholds.

### Cancellation semantics

Cancellation increments `cancellation_epoch` transactionally. Queued tasks are discarded, new leases stop, and workers receive cancellation on heartbeat. In-flight external calls may not be physically cancellable; their results become orphan attempts and are excluded from the parent run. Billing still records actual cost.

### Multi-region recovery

Metadata has a home region per tenant with multi-zone quorum. Work may execute in permitted regions. Task ranges and result manifests live in durable regional stores and replicate according to residency policy.

If a region fails:

- leases expire;
- the scheduler increments lease epochs and reissues incomplete ranges elsewhere;
- already committed selected results remain visible through replicated metadata/logs;
- artifact replication state determines whether an output can be reused or must be recomputed;
- finalization waits until every selected artifact is durably accessible in the report's retention region.

### Observability and testing

Track:

- queue age by tenant/service class/model;
- admitted versus rejected tokens and cost;
- dominant-resource share and fairness debt;
- warm-model locality benefit;
- attempt amplification and duplicate spend;
- lease expiry, stale-epoch commit rejection, and orphan artifacts;
- provider error/latency/rate-limit state;
- oldest incomplete range and repair-range count;
- cancellation drain time;
- worker utilization, batch fill, model-load time, and accelerator memory.

Fault tests kill workers after model completion but before result commit, drop commit responses, duplicate queue messages, expire leases, delay artifact visibility, revoke candidates mid-run, exhaust provider quotas, and fail an entire execution region.

> **What I would say aloud:** “The scheduler may execute twice, but the result selector counts once. Epoch fencing handles late workers; immutable attempt artifacts preserve evidence and actual cost.”

## Deep dive 3: judge reliability, statistical gates, and finalization

### Where the baseline breaks

A naive system averages judge scores as tasks finish and approves when the current mean exceeds a threshold. That can be wrong because:

- difficult or slow examples finish later, biasing early aggregates;
- retries can be double-counted;
- candidate and baseline may be evaluated on different samples;
- judge position/order can bias preference;
- judge model changes mid-run;
- correlated examples make naive confidence intervals overconfident;
- multiple metrics and strata create repeated-testing false positives;
- excluded failures can hide a regression;
- a streaming projector can lose or reorder events.

### Paired comparison

Evaluate baseline and candidate on the same selected example IDs. Compute per-example differences before aggregation. Pairing removes much of the example-difficulty variance.

For a binary metric:

```text
d_i = candidate_success_i - baseline_success_i
mean_delta = sum(d_i) / n_valid_pairs
```

The gate can require the lower confidence bound (LCB) of `mean_delta` to remain above an allowed regression threshold.

### Judge design choices

| Approach | Advantages | Problems |
|---|---|---|
| One judge, one vote | Cheap | No variance estimate; model bias |
| Multiple votes from same judge | Estimates sampling variance | Shared systematic bias |
| Multiple judge families | Better robustness | Expensive and calibration complexity |
| Human review only | High trust for nuanced cases | Slow and costly |
| Calibrated judge plus targeted human review | Scalable with safeguards | Requires calibration and escalation policy |

### Selection

Use versioned judge specs, randomized candidate order, blinded labels, three votes for important subjective metrics, calibration against a held-out human-labeled set, and human escalation when:

- votes disagree beyond a threshold;
- a safety-critical stratum regresses;
- judge calibration drifts;
- a release decision is statistically inconclusive.

Store every vote. Do not keep only the majority result.

### Gate policy

A gate specifies:

- primary metric and direction;
- absolute or paired threshold;
- confidence method and level;
- minimum valid pairs overall and per critical stratum;
- maximum exclusion/error rate;
- multiple-comparison policy;
- cost and latency budgets;
- judge calibration version;
- required human approvals.

For common independent-ish workloads, bootstrap the paired deltas by stable clusters such as conversation or customer template rather than individual turns. For very large runs, use deterministic seeded resampling over aggregate blocks. The exact statistical method is versioned in the suite.

### Early stopping

Early stopping can save cost, but fixed-sample confidence intervals are not valid if inspected repeatedly. Options:

1. no early stopping for release gates;
2. predeclared group-sequential boundaries;
3. always-valid confidence sequences;
4. stop only for operational futility, then mark the run incomplete rather than pass/fail.

Choose predeclared sequential boundaries for expensive large runs. The run spec fixes checkpoints and alpha spending before execution. Never add an ad hoc stop because the chart “looks good.”

### Finalization barrier

Finalization uses an authoritative completion manifest, not progress counters.

For every planned stage/range, verify:

```text
expected logical keys
= selected valid results
+ policy-permitted exclusions
```

Then verify:

- required candidate/baseline pairs align;
- judge vote counts and calibration identity match;
- exclusion rates remain below policy;
- artifact hashes and lineage are complete;
- result shards are immutable and durable;
- final aggregation code/runtime digest matches the suite;
- no cancellation or revocation epoch invalidates the run.

The final reducer sorts or deterministically partitions inputs so floating-point merge order is stable enough for the declared tolerance. It writes a canonical report object and digest.

### Release decision state machine

```mermaid
stateDiagram-v2
    [*] --> Running
    Running --> Reconciling
    Reconciling --> Incomplete
    Reconciling --> Aggregating
    Aggregating --> Passed
    Aggregating --> Failed
    Aggregating --> ReviewRequired
    ReviewRequired --> Passed
    ReviewRequired --> Failed
```

`Passed`, `Failed`, and `ReviewRequired` are immutable decisions for a report digest. New evidence produces a new report/decision version rather than mutating history.

### Observability

Track:

- valid paired sample counts by stratum;
- judge disagreement and position-bias deltas;
- calibration accuracy and drift;
- excluded/error percentages by candidate;
- confidence-bound width and sequential checkpoint history;
- provisional versus final aggregate discrepancies;
- finalization reconciliation duration and missing-key categories;
- decision distribution, manual-overturn rate, and post-release escaped regressions.

Run shadow gates whose outputs do not block deployment to validate new graders and statistical methods against existing policy.

> **What I would say aloud:** “A release gate is a statistical decision over a sealed paired sample, not a threshold over a live dashboard. Finalization proves completeness and method identity before evaluating the gate.”

---

## Reliability, security, and operational details

### Failure behavior

| Failure | Behavior |
|---|---|
| Planner crashes after metadata commit | Outbox replays `RUN_SEALED`; range creation is idempotent |
| Queue delivers range twice | Lease epoch and logical-result conditional insert prevent double counting |
| Worker dies after inference | Lease expires; another attempt runs; completed artifact may later be garbage-collected |
| Result commit response is lost | Same attempt ID returns prior outcome |
| External model times out ambiguously | Retry per provider idempotency contract; record possible duplicate spend |
| Artifact store unavailable | Stop result commits, retain/rerun leased work according to safe checkpoint policy |
| Aggregator falls behind | Dashboard becomes stale; execution continues; finalization waits/recomputes |
| Judge provider fails | Pause judge stage; deterministic candidate results remain reusable |
| Run is cancelled | Increment epoch; stop new leases; stale workers cannot publish selected results |
| Region fails | Expire/reissue ranges in permitted region; reconcile replicated selected results |
| Final reducer fails | Retry from immutable selected-result manifest |

### Security boundaries

- Derive tenant and principal from authentication.
- Encrypt artifacts with tenant or sensitivity-class keys.
- Give workers short-lived, task-scoped capabilities rather than broad cloud credentials.
- Run custom graders in locked-down sandboxes with CPU/memory/time limits, read-only inputs, no default network, and signed runtime images.
- Treat dataset text and model outputs as untrusted input; they may contain prompt-injection instructions aimed at judge models or operators.
- Separate grader system instructions from evaluated content with structured envelopes and explicit delimiters.
- Redact secrets and PII from logs; raw artifact access is separately authorized and audited.
- Keep external provider credentials in a secret broker and enforce tenant-specific endpoint allow-lists.
- Prevent cross-tenant cache reuse unless an explicit public namespace policy allows it.

### Audit events

Record immutable events for:

- dataset, candidate, grader, and suite publication;
- alias resolution and run sealing;
- budget reservation changes;
- custom-grader approval;
- cancellation, revocation, and manual retry;
- human review and override;
- final report and decision publication;
- raw artifact access;
- downstream decision consumption.

An audit event includes actor identity, policy version, source IP/device where relevant, affected digests, reason, event sequence, and previous/new state hashes—not raw sensitive content.

### Data lifecycle

- Keep report, decision, selected-result manifest, lineage, and required artifacts for the configured compliance window.
- Compact transient attempt logs after the repair window.
- Garbage-collect unreferenced artifacts only after checking selected results, reports, legal holds, debug children, and cache references.
- Use tenant-scoped deletion tombstones and cryptographic erasure where policy requires it.
- Preserve aggregate evidence needed to explain a decision even if raw content has a shorter retention period, subject to privacy rules.

### Disaster recovery

- Metadata DB: multi-zone quorum and cross-region log/snapshot recovery.
- Event log: replicated partitions with consumer checkpoints.
- Artifact store: regional durability and policy-driven replication.
- Reports/decisions: immutable cross-region copies with periodic hash verification.
- Recovery drill: restore a sampled run, resolve its sealed spec, enumerate selected results, recompute aggregates, and compare report and decision hashes.

---

## 7. Final design

### Concise final design

> “The platform treats every evaluation as a sealed, content-addressed experiment. A relational control plane versions datasets, candidates, graders, suites, budgets, and per-run state; sealing resolves aliases to immutable digests and writes an outbox event. A planner represents billions of tasks as coarse ranges and a hierarchical fair scheduler leases those ranges to compatible CPU, GPU, judge, or provider workers. Workers expand ranges locally, use a tenant-scoped exact execution cache, batch compatible misses, upload immutable response/trace artifacts directly to object storage, and conditionally publish one selected logical result per example-stage identity. Epoch fencing makes late retries harmless. A durable result log feeds provisional dashboards, but a separate completion reconciler freezes a complete selected-result manifest and deterministically recomputes paired aggregates. The gate engine validates sample sizes, exclusions, confidence methods, judge calibration, cost, latency, and critical strata before writing a canonical report and signed immutable pass/fail/review decision. Range repair, provider backpressure, model locality, artifact lineage, sandboxing, audit, and replay-based disaster recovery make the design scalable, isolated, and explainable.”

### Requirements check

| Requirement | Design answer |
|---|---|
| Version evaluation suites | Immutable dataset, candidate, grader, suite, and policy digests |
| Run candidates and baselines | Sealed run DAG, range planner, heterogeneous worker pools |
| Billions of evaluations | Range-level metadata, local task expansion, columnar result shards |
| Fair multi-tenancy | Admission control, service pools, weighted dominant-resource fairness |
| Avoid duplicate work | Exact tenant-scoped execution cache and stable logical keys |
| Retry safely | At-least-once attempts, lease/cancellation epochs, conditional result selection |
| Inspect failures | Per-example result index plus authorized immutable artifacts |
| Trust judge metrics | Versioned blinded votes, calibration, disagreement and human escalation |
| Safe release gates | Paired statistics, fixed policy, authoritative reconciliation and final reducer |
| Reproduce later | Sealed identities, lineage graph, recorded external provenance, report hash |
| Survive failures | Durable queues/logs, resumable ranges, regional recovery, immutable artifacts |

---

## Realistic interviewer follow-up questions with strong sample answers

### 1. Why not create one queue message per example?

**Candidate:** “At 20 billion evaluations per day, per-example pending metadata dominates the system. I queue ranges, expand them locally, and persist compressed result shards and repair bitmaps. Sparse holes become smaller repair ranges.”

### 2. How can you claim exactly-once results if workers retry?

**Candidate:** “I do not claim exactly-once execution. Delivery and execution are at least once. A stable logical key plus a conditional selected-result record gives exactly-once logical counting.”

### 3. Why is a semantic cache inappropriate?

**Candidate:** “The evaluation intends to measure the candidate on this exact input. Reusing a response to a merely similar input changes the system under test. I use exact execution identity; semantic caching could itself be evaluated as a candidate feature, but not hidden underneath the evaluator.”

### 4. What if two deterministic attempts produce different outputs?

**Candidate:** “That is an integrity signal. I retain both attempt artifacts, mark result divergence, and block finalization. Arrival order must not decide which output becomes truth.”

### 5. Can you reproduce a hosted provider's answer six months later?

**Candidate:** “Not necessarily. I can reproduce our request construction, dataset, prompt, grader, and aggregation, and preserve the historical provider response with model revision, request ID, region, and timestamp. I label that result recorded-external rather than promise bitwise replay.”

### 6. Why use a relational database for control metadata?

**Candidate:** “Run state transitions, immutable version uniqueness, tenant ownership, budget reservation, cancellation epochs, and finalization are transactional. High-volume artifacts and results live elsewhere, so the relational store handles coordination rather than billions of payload rows.”

### 7. How do you prevent a huge tenant from monopolizing GPUs?

**Candidate:** “Admission control reserves estimated tokens and accelerator memory, then hierarchical weighted fairness assigns capacity by tenant and service class. Interactive work has a small reserved pool, and aging prevents batch starvation.”

### 8. How do you schedule when request cost is unknown?

**Candidate:** “Estimate from input tokens, maximum output, historical completion distribution, model profile, judge fan-out, and tool policy. Reserve conservatively, update profiles from actuals, and reconcile budget afterward. Poor estimates reduce utilization but do not violate isolation.”

### 9. Why not trust streaming aggregates for the final report?

**Candidate:** “Streaming state is optimized for freshness and can be affected by replay, lag, or implementation bugs. Finalization freezes an authoritative selected-result manifest, reconciles completeness, and runs a versioned deterministic reduction.”

### 10. How do you avoid judge position bias?

**Candidate:** “Blind candidate labels, randomize answer order using a recorded seed, track outcomes by presented position, and include swap tests in calibration. A biased or drifting judge triggers review or is removed in a new grader version.”

### 11. Why use paired statistics?

**Candidate:** “Candidate and baseline see the same examples, so per-example differences remove much of the difficulty variance and expose missing-pair errors. Comparing two independent overall averages wastes that structure.”

### 12. Can the system stop a run early?

**Candidate:** “Only under a predeclared valid sequential method, such as group-sequential boundaries or confidence sequences. Repeatedly checking an ordinary 95% interval and stopping when favorable inflates false positives.”

### 13. What happens when a run is cancelled while calls are in flight?

**Candidate:** “Cancellation increments an epoch. Workers stop on heartbeat, but an uncancellable provider call may finish. Its stale epoch prevents selection into the run; the attempt and cost remain auditable.”

### 14. What can be cached when only a gate threshold changes?

**Candidate:** “All selected results and aggregates can be reused if the statistical method and exclusions remain compatible. I create a new report and decision over the old immutable evidence; I never mutate the prior decision.”

### 15. How do you handle custom user code?

**Candidate:** “Require a signed immutable image, run it in a resource-limited sandbox with read-only scoped inputs and no network by default, cap output size, scan artifacts, and record the code/runtime digest in lineage.”

### 16. What if candidate errors are excluded and improve the apparent score?

**Candidate:** “Error and exclusion rates are first-class gated metrics. The policy defines permitted exclusions before launch, and candidate/baseline pairing prevents asymmetric silent dropping.”

### 17. How would the deployment system consume a decision?

**Candidate:** “It fetches a signed decision by digest, verifies tenant, candidate digest, suite policy, timestamp, and signature, and records consumption. It does not trust a mutable ‘latest pass’ label.”

### 18. Where would CPU inference fit?

**Candidate:** “The scheduler treats CPU, GPU, and external endpoints as compatible pools with different profiles. Embeddings, small judges, classifiers, deterministic graders, and quantized small models may be cost-effective on CPU. Scheduling uses measured token throughput, NUMA topology, batch regime, and memory rather than a hard-coded GPU preference.”

### 19. How do you debug a single surprising result?

**Candidate:** “Inspect its sealed request, output, trace, judge votes, and lineage, then create a child debug run with fuller tracing or cache bypass. The parent evidence remains unchanged.”

### 20. What is the biggest tradeoff in this design?

**Candidate:** “Reproducibility and audit add metadata, immutable storage, and final reconciliation cost. I accept that overhead for release decisions while keeping throughput practical through range planning, columnar shards, exact cache reuse, and provisional streaming views.”

---

## Common pitfalls

1. Treating the system as generic batch inference and ignoring experiment identity.
2. Allowing aliases such as `latest` to remain unresolved after run launch.
3. Trusting tenant identity supplied in request bodies.
4. Creating one relational task row and one queue message per model call at billion-task scale.
5. Confusing exactly-once logical selection with exactly-once execution.
6. Using model name and prompt text as the entire cache key.
7. Sharing cache entries across tenants without an explicit public namespace.
8. Using semantic caching underneath a scored exact evaluation.
9. Mixing latency from cached and uncached executions.
10. Mutating a sealed run to debug one example.
11. Counting retry attempts as independent samples.
12. Silently selecting the first of two divergent deterministic results.
13. Averaging baseline and candidate over different example sets.
14. Dropping failures or timeouts without gating exclusion/error rates.
15. Treating model-as-judge scores as unquestionable ground truth.
16. Keeping only majority judge output and discarding individual votes.
17. Ignoring candidate-order and judge-calibration bias.
18. Evaluating a release gate from an eventually consistent dashboard counter.
19. Applying a fixed-sample confidence interval during repeated early-stopping checks.
20. Letting one tenant's giant batch starve interactive reruns.
21. Retrying external calls without considering ambiguous completion and cost.
22. Failing to fence late workers after lease expiry or cancellation.
23. Proxying petabytes of artifacts through control-plane servers.
24. Running custom graders with broad network and credential access.
25. Claiming an opaque hosted model is reproducible months later.
26. Overwriting historical release decisions when policy changes.
27. Deleting attempt artifacts before the repair and audit window closes.
28. Omitting a recovery test that recomputes a report from sealed evidence.

---

## Suggested 45-minute delivery plan

| Time | Focus |
|---|---|
| 0–5 min | Clarify candidates, metric types, reproducibility, scale, and gate semantics |
| 5–7 min | Name dataset, candidate, grader, suite, run, logical task, attempt, artifact, aggregate, decision |
| 7–12 min | Define suite, run, status, result, rerun, cancellation, and report APIs |
| 12–25 min | Draw control plane, planner/scheduler, workers, artifacts, result selector, aggregators; trace one run |
| 25–31 min | Deep-dive exact caching, immutable identities, and partial recomputation |
| 31–37 min | Deep-dive fair scheduling, leases, retries, epochs, and provider outages |
| 37–43 min | Deep-dive judge calibration, paired statistics, reconciliation, and gates |
| 43–45 min | Requirements check, biggest tradeoff, and follow-up direction |

The interview time budget controls what you say live; it does not limit this educational walkthrough. In an interview, prioritize the “say aloud” summaries, one request trace, the scale calculations that force range planning and direct object storage, and two deep dives chosen from the interviewer's interest.

---

## Public references

- [Hello Interview — System Design Delivery Framework](https://www.hellointerview.com/learn/system-design/in-a-hurry/delivery) — used for phase order, approximate timing, simplest-complete-design-first structure, and NFR-driven deep dives.
- [Hello Interview — API Design](https://www.hellointerview.com/learn/system-design/core-concepts/api-design) — used for the concise operation-to-interface mapping and identity/security discussion.
- [Hello Interview — Data Modeling](https://www.hellointerview.com/learn/system-design/core-concepts/data-modeling) — used for naming core entities before adding design-relevant fields and indexes.
- [Kubernetes — Jobs](https://kubernetes.io/docs/concepts/workloads/controllers/job/) — public background on retryable finite workloads and completion semantics; this walkthrough's range and result-selection design is original.
- [OpenTelemetry — Traces](https://opentelemetry.io/docs/concepts/signals/traces/) — public terminology for traces and spans used in observability discussion.

