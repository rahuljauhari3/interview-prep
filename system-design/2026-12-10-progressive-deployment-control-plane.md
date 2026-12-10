# Design a Global Progressive Deployment Control Plane

**Difficulty:** Staff-level  
**Primary themes:** distributed orchestration, databases, queues, caching, reliability, consistency, observability, and operational safety  
**Interview time budget:** approximately 45 minutes  
**Educational walkthrough:** intentionally more detailed than a 45-minute spoken answer

This walkthrough uses the public Hello Interview delivery sequence while keeping the problem, dialogue, calculations, and design original. Their guidance recommends identifying a small set of functional and non-functional requirements, naming core entities early, defining the client interface, building the simplest complete design, and then hardening it in deep dives. genui{"citation":{"refs":["turn700972881search0","turn700972881search5"]}} Their data-modeling guidance similarly recommends naming entities first and adding fields when the high-level design reveals the queries and state transitions that require them. genui{"citation":{"ref":"turn700972881search1"}}

Recent repository walkthroughs covered a serverless AI inference platform, API usage metering and quotas, global IP address management, production traffic replay, bulk export, a database query governor, and an online secondary-index builder. A repository search found no walkthrough centered on progressive software rollout orchestration. This problem therefore rotates from yesterday’s accelerator-serving data plane into a consistency- and reliability-heavy deployment control plane.

---

## Interviewer prompt

> Design a global progressive deployment platform used by engineering teams to roll an immutable software release across a large fleet. A team should be able to define canary and regional waves, automatically evaluate health metrics between waves, pause or resume a rollout, and safely roll back. The system must tolerate duplicate messages, controller crashes, regional disconnection, and slow or unhealthy targets without exceeding the rollout’s configured blast radius.

## Targeted clarifying questions and assumed interviewer answers

**Candidate:** “What are we deploying to: virtual machines, Kubernetes clusters, edge devices, or all of them?”  
**Interviewer:** “Focus on services running across Kubernetes-like clusters, but keep the target adapter extensible. The platform coordinates rollouts; it does not implement the container runtime.”

**Candidate:** “Does the platform build artifacts?”  
**Interviewer:** “No. Assume a trusted artifact registry produces immutable image digests and attestations. Our system selects and rolls out an existing release.”

**Candidate:** “Which user-visible operations matter most?”  
**Interviewer:** “Create and start a rollout from an immutable plan, observe its state, and pause, resume, or roll it back.”

**Candidate:** “What does progressive mean here?”  
**Interviewer:** “A plan can define a canary and subsequent waves by cluster, region, percentage, or label. Each wave has concurrency limits, soak time, and health gates.”

**Candidate:** “Does a rollout update individual pods directly?”  
**Interviewer:** “No. It updates a target controller’s desired release generation. The regional or cluster controller performs the local replacement and reports status.”

**Candidate:** “What safety promise is more important than speed?”  
**Interviewer:** “Never deliberately advance beyond the plan’s maximum in-flight or unhealthy target budget. A stale controller must not be able to resume an old rollout generation after pause or rollback.”

**Candidate:** “Should rollback restore the previous release everywhere atomically?”  
**Interviewer:** “No global atomic switch is possible. Rollback is another progressive operation with higher priority and a newer generation. The system should stop further forward progress immediately and converge targets back safely.”

**Candidate:** “How are health gates evaluated?”  
**Interviewer:** “Use metrics such as error rate, latency, crash rate, and request volume. Support absolute thresholds and comparison against a stable baseline. Missing or late telemetry must have explicit behavior.”

**Candidate:** “Do we need exactly-once command delivery?”  
**Interviewer:** “No. Delivery may be at least once, but commands and state transitions must be idempotent and fenced.”

**Candidate:** “What is the regional failure model?”  
**Interviewer:** “The global control plane can lose contact with a region. Existing healthy workloads should continue serving. A disconnected region must not autonomously advance into new rollout waves unless the plan explicitly grants bounded offline authority.”

**Candidate:** “Who supplies tenant and actor identity?”  
**Interviewer:** “Authentication. Never trust tenant, approver, or operator identity from a request body.”

> **What I would say aloud:** “I’ll treat safety as the primary invariant: the desired release for each target changes through a versioned, fenced state machine, and the coordinator never opens a new wave unless the durable rollout state and telemetry gate permit it. I’ll first build create, execute, and control operations end to end, then deep-dive on duplicate-safe orchestration, metric gates, and regional failures.”

---

# 1. Requirements (~5 minutes)

## 1.1 Core functional requirements

### FR1 — Create and start an immutable rollout plan

An authorized operator chooses an immutable release digest, a stable baseline release, a target selector, rollout waves, concurrency and failure budgets, health gates, and an optional approval policy. Validation produces an immutable plan version. Starting it creates one rollout execution pinned to that version and to a frozen target snapshot or an explicitly defined dynamic-membership policy.

### FR2 — Execute progressive waves with automatic health gates

The system selects targets for the current wave, sends versioned desired-state commands through regional controllers, observes local deployment status, waits for required soak time and telemetry completeness, evaluates health gates, and either advances, pauses, or initiates rollback.

### FR3 — Observe and control a rollout

Users can inspect wave and target progress, failures, gate evidence, approvals, and audit history. Authorized users can pause, resume, cancel before change, or roll back. Every mutation is idempotent and records the authenticated actor.

## 1.2 Quantified non-functional requirements

Use interview assumptions that affect architecture:

1. **Scale:** 50,000 services, 5 million deployment targets across 30 regions, up to 10,000 concurrent rollouts, and 100,000 target-state transitions per second during peak release windows.
2. **Control latency:** p99 under 2 seconds for a pause or rollback request to become durable; p99 under 5 seconds for a connected regional controller to observe the newer rollout generation.
3. **Safety:** no more than the configured `max_in_flight` targets or `max_unhealthy` targets per rollout scope; stale coordinators and duplicate commands must not violate these budgets.
4. **Availability and durability:** 99.99% control API availability; no acknowledged plan, operator action, or target desired-state transition may be lost after a single availability-zone failure.
5. **Observability:** every automatic advance or rollback must retain its exact plan version, target snapshot, metric query, input window, watermark, result, and decision for at least one year.

## 1.3 Scope

**In scope**

- immutable plans and rollout executions;
- canary, percentage, label, cluster, and regional waves;
- target desired-state coordination and status reporting;
- automated metric gates, soak periods, and approvals;
- pause, resume, cancellation, rollback, and audit;
- multi-tenant fairness, regional disconnection, and disaster recovery.

**Out of scope**

- artifact building, vulnerability scanning, signing, or registry storage;
- container scheduling inside a cluster;
- general CI pipelines or arbitrary DAG workflow execution;
- service-mesh traffic splitting implementation, although an adapter may call one;
- application database migration orchestration;
- secrets distribution and end-user billing.

## 1.4 Consistency and availability contract

| State | Contract | Consequence |
|---|---|---|
| Plan and release identity | Immutable after validation; strongly consistent publication | Every decision is reproducible against exact inputs |
| Rollout control state | Linearizable per rollout for start, pause, resume, advance, and rollback | Two operators or coordinators cannot advance conflicting generations |
| Target desired state | Monotonic generation with compare-and-swap; local adapters reject stale generations | Delayed commands cannot undo pause or rollback |
| Target observed state | Eventually consistent, monotonic per target attempt where possible | Dashboards may lag, but observed state cannot authorize unsafe advancement without completeness checks |
| Command delivery | At least once, idempotent by `(rollout_id, target_id, generation)` | Duplicate queue messages are harmless |
| Gate telemetry | Eventual with explicit watermark and missing-data policy | No decision silently treats absent telemetry as healthy |
| Regional partition | Existing workloads continue; forward advancement stops unless bounded offline authority was pre-issued | Favor safety and availability of running services over rollout progress |
| Rollback | Newer desired-state generation, not time travel | Stale forward commands are fenced automatically |

The system is strongly consistent for low-volume decisions that change blast radius, but eventually consistent for high-volume status and telemetry. That separation is central: a slightly stale dashboard is tolerable; an unsafe wave advance is not.

> **What I would say aloud:** “I’m not asking for a global transaction across five million targets. I need a linearizable decision per rollout, monotonic desired generations per target, and explicit evidence before opening the next bounded wave.”

---

# 2. Core entities (~2 minutes)

| Entity | Purpose |
|---|---|
| **Release** | Immutable artifact digest and provenance selected for deployment |
| **RolloutPlan** | Immutable wave, budget, gate, approval, and rollback policy |
| **Rollout** | One execution of a plan against a target snapshot |
| **Wave** | Ordered rollout stage with selectors, limits, soak time, and gates |
| **Target** | Cluster/workload deployment unit controlled through a regional adapter |
| **TargetAction** | Versioned desired-state command and its execution status |
| **GateEvaluation** | Reproducible metric evidence and pass/fail/inconclusive decision |
| **ControlEvent** | Authenticated pause, resume, approval, cancellation, or rollback action |

The important distinction is between desired state and observed state. Desired state is the fenced control instruction. Observed state is what the target last reported and can lag or disappear.

> **What I would say aloud:** “A wave is not just a percentage. It is a bounded authorization to change a particular target set, plus the evidence required before the next authorization is issued.”

---

# 3. API or system interface (~5 minutes)

The API gateway derives `tenant_id`, actor identity, roles, and permitted environments from the validated access token or workload identity. The body cannot assert an approver or tenant.

## 3.1 Create a rollout plan — FR1

```http
POST /v1/rollout-plans
Authorization: Bearer <token>
Idempotency-Key: checkout-2026-12-10-plan-01
Content-Type: application/json

{
  "service": "checkout",
  "environment": "production",
  "release_digest": "sha256:7fc1...b902",
  "baseline_digest": "sha256:9ad4...113e",
  "target_selector": {"labels":{"tier":"api"}},
  "membership": "SNAPSHOT_AT_START",
  "waves": [
    {
      "name":"canary",
      "selector":{"regions":["us-east"],"percent":1},
      "max_in_flight":10,
      "max_unhealthy":1,
      "soak_seconds":600,
      "gates":["error-rate","p99-latency"]
    },
    {
      "name":"regional-10-percent",
      "selector":{"percent":10},
      "max_in_flight":200,
      "max_unhealthy":5,
      "soak_seconds":900,
      "gates":["error-rate","p99-latency","crash-loop"]
    },
    {
      "name":"global",
      "selector":{"remaining":true},
      "max_in_flight":1000,
      "max_unhealthy":20,
      "soak_seconds":900,
      "approval":{"role":"release-manager"}
    }
  ],
  "on_gate_failure":"PAUSE",
  "rollback":{"max_in_flight":2000,"priority":"EMERGENCY"}
}
```

```json
{
  "plan_id":"plan_01JF2A",
  "plan_version":1,
  "state":"VALIDATING",
  "plan_hash":"sha256:0fa8...291c"
}
```

Validation checks release attestations, selector scope, wave coverage, conflicting targets, gate definitions, permissions, and that budgets are internally possible.

## 3.2 Start a rollout — FR1 and FR2

```http
POST /v1/rollouts
Authorization: Bearer <token>
Idempotency-Key: checkout-prod-rollout-117
Content-Type: application/json

{
  "plan_id":"plan_01JF2A",
  "plan_version":1,
  "change_ticket":"CHG-8842"
}
```

```json
{
  "rollout_id":"rol_01JF2G",
  "state":"PLANNING",
  "control_generation":1,
  "target_snapshot_id":"snap_01JF2H",
  "target_count":48217
}
```

If the plan version is omitted or stale, the API rejects the call rather than silently using a newer plan.

## 3.3 Read rollout state — FR3

```http
GET /v1/rollouts/rol_01JF2G?include=waves,gates
```

```json
{
  "rollout_id":"rol_01JF2G",
  "state":"SOAKING",
  "control_generation":7,
  "current_wave":{"index":1,"name":"regional-10-percent"},
  "counts":{
    "eligible":4822,
    "pending":3100,
    "in_flight":185,
    "healthy":1528,
    "unhealthy":4,
    "unknown":5
  },
  "gate":{
    "state":"WAITING_FOR_WATERMARK",
    "window_end":"2026-12-10T05:24:00Z",
    "telemetry_complete_through":"2026-12-10T05:22:41Z"
  }
}
```

Large target lists use cursor pagination and filters:

```http
GET /v1/rollouts/rol_01JF2G/targets?state=UNHEALTHY&limit=100&cursor=...
```

## 3.4 Pause, resume, and rollback — FR3

```http
POST /v1/rollouts/rol_01JF2G:pause
Authorization: Bearer <token>
Idempotency-Key: incident-772-pause
If-Match: "control-generation-7"

{"reason":"Elevated checkout timeout rate"}
```

```json
{
  "rollout_id":"rol_01JF2G",
  "state":"PAUSING",
  "control_generation":8
}
```

```http
POST /v1/rollouts/rol_01JF2G:rollback
Authorization: Bearer <token>
Idempotency-Key: incident-772-rollback
If-Match: "control-generation-8"

{
  "scope":"ALL_CHANGED_TARGETS",
  "reason":"Confirmed release regression"
}
```

```json
{
  "rollout_id":"rol_01JF2G",
  "state":"ROLLING_BACK",
  "control_generation":9,
  "rollback_release_digest":"sha256:9ad4...113e"
}
```

`If-Match` makes operator races visible. Idempotency handles transport retries. Authorization is derived from authentication and policy, not from a body field claiming a role.

> **What I would say aloud:** “Pause returns when the newer generation is durable, not when every in-flight pod has stopped. The status shows convergence separately. That keeps the API fast while making the safety boundary precise.”

---

# 4. Data flow

This system is an orchestration pipeline, so the data flow is useful.

## 4.1 Plan and start flow

1. Authenticate the operator and validate environment permissions.
2. Validate release digest, attestations, wave selectors, budgets, gates, and approval policy.
3. Persist an immutable plan and outbox event atomically.
4. On start, resolve the target selector from inventory and create a deterministic target snapshot.
5. Partition the snapshot by region and target shard; store immutable manifests in object storage with indexed metadata in SQL.
6. Create the rollout state at generation 1 and enqueue the first reconciliation tick.

## 4.2 Wave execution flow

1. The coordinator reads the durable rollout state and current wave.
2. It computes available forward budget from durable counts and active reservations.
3. It reserves a bounded target batch and writes target actions plus outbox messages transactionally.
4. Regional dispatchers deliver desired-state generations at least once.
5. Regional controllers apply the desired release through local platform adapters and report monotonic status.
6. Projectors update rollout counts and append status events.
7. When all required targets are terminal or the wave budget blocks, the coordinator begins or continues soak.
8. Gate evaluators wait for metric watermarks, run reproducible queries, and store evidence.
9. A passing gate plus required approval advances the wave in one linearizable state transition. A failure pauses or starts rollback according to policy.

## 4.3 Rollback flow

1. A user or policy changes the rollout to `ROLLING_BACK` and increments the control generation.
2. Forward reservations become invalid; no new forward target action may commit under an older generation.
3. Reconciler creates higher-generation actions that restore each changed target’s recorded baseline digest.
4. Regional adapters reject delayed forward commands because their generation is lower.
5. Rollback progress and health remain observable; failures are retried and escalated.

---

# 5. High-level design (~10–15 minutes)

Build the simplest complete design one operation at a time.

## 5.1 Compact architecture

```mermaid
flowchart TB
    User["CLI / release UI"] --> API["Control API"]
    API --> DB["Plan + rollout SQL"]
    DB --> Outbox["Transactional outbox"]
    Outbox --> Queue["Partitioned command queues"]
    Queue --> Regional["Regional rollout controllers"]
    Regional --> Targets["Cluster target adapters"]

    Targets --> Status["Status event stream"]
    Status --> Projector["State projectors"]
    Projector --> DB
    Metrics["Metrics backends"] --> Gates["Gate evaluator"]
    Gates --> DB
    DB --> Coord["Fenced rollout coordinators"]
    Coord --> DB
```

The control plane’s source of truth is the database, not the queue and not a coordinator’s memory. Queues accelerate delivery; reconciliation repairs missed or duplicate work.

## 5.2 Operation 1: create and start a rollout

### Plan store

A multi-AZ relational database is a good initial choice because the control path needs transactions, uniqueness, approvals, audit joins, and compare-and-swap transitions. Writes are small compared with status events.

Relevant fields appear when needed:

```text
Release(
  tenant_id, service_id, release_digest,
  registry_uri, attestation_digest, created_at
)

RolloutPlan(
  tenant_id, plan_id, version, plan_hash,
  service_id, environment, release_digest, baseline_digest,
  target_selector_json, membership_mode,
  waves_json, failure_policy_json, rollback_policy_json,
  state, created_by, created_at
)

Rollout(
  tenant_id, rollout_id, plan_id, plan_version,
  target_snapshot_id, state, current_wave,
  control_generation, coordinator_epoch,
  created_by, created_at, updated_at
)
```

The plan uses an immutable version rather than being edited in place. A new plan version can be created, but a running rollout remains pinned.

### Target inventory and snapshot

Inventory changes continually. If wave membership were re-evaluated on every tick, autoscaling or label edits could move targets between waves and make the blast radius unknowable. The default is `SNAPSHOT_AT_START`.

The planner queries inventory, sorts targets by stable ID, and assigns each target to a wave using a deterministic hash and selector rules. A large snapshot is written as immutable, checksum-protected manifests in object storage. SQL stores manifest pointers and summary counts:

```text
TargetSnapshot(
  snapshot_id, rollout_id, inventory_version,
  target_count, manifest_uri, manifest_digest, created_at
)

TargetSnapshotShard(
  snapshot_id, shard_id, region,
  target_count, manifest_uri, digest
)
```

Deterministic hashing means a retry produces the same percentage sample. Explicit target IDs and region rules are resolved before percentages, so waves do not overlap.

### Start transaction

Starting a rollout transactionally inserts:

- the rollout at generation 1;
- an idempotency record;
- an audit event;
- an outbox event requesting planning/reconciliation.

The outbox closes the database/queue dual-write gap. A relay publishes until acknowledged; consumers deduplicate.

**Trace:** user starts rollout → API validates immutable plan → inventory snapshot is materialized → SQL commits rollout/outbox → coordinator receives tick → canary becomes eligible.

## 5.3 Operation 2: execute the first wave

### Coordinator ownership

Rollouts are sharded by `hash(rollout_id)`. A coordinator owns a shard through a short lease, but the lease alone is not the safety boundary. It acquires a monotonically increasing `coordinator_epoch`; all state mutations include the expected epoch and control generation.

If an old coordinator resumes after a pause, its conditional update fails because either the epoch or generation changed.

### Budget reservation

The naive flow “read in-flight count, then enqueue 10 targets” races when two coordinators act concurrently. Instead reserve budget and target actions in one transaction:

```text
WaveState(
  rollout_id, wave_index,
  eligible_count, reserved_count, in_flight_count,
  healthy_count, unhealthy_count, unknown_count,
  state, soak_started_at, version
)

TargetAction(
  rollout_id, target_id, action_generation,
  control_generation, direction,
  desired_release_digest, baseline_release_digest,
  state, attempt, regional_queue,
  reservation_expires_at, last_error, updated_at
)

UNIQUE(rollout_id, target_id, action_generation)
```

The transaction locks or conditionally updates `WaveState`, verifies:

```text
in_flight + reserved + batch_size <= max_in_flight
unhealthy <= max_unhealthy
rollout.state == RUNNING
control_generation == expected_generation
coordinator_epoch == expected_epoch
```

Then it creates actions, increments `reserved_count`, and emits outbox rows. Reservations expire and are reconciled if delivery never begins.

### Regional command delivery

Commands are partitioned by region and target shard. A regional controller receives:

```json
{
  "rollout_id":"rol_01JF2G",
  "target_id":"cluster-us-east-42/checkout",
  "action_generation":3,
  "control_generation":7,
  "direction":"FORWARD",
  "desired_release_digest":"sha256:7fc1...b902",
  "baseline_release_digest":"sha256:9ad4...113e"
}
```

The target adapter stores the highest accepted generation. If it receives the same generation and payload, it returns the existing result. If it receives a lower generation, it rejects it as stale. If the same generation has a different payload, it raises an invariant violation.

### Local execution

The regional controller updates the local workload’s desired image digest using the platform’s own optimistic concurrency control. It reports stages such as `ACCEPTED`, `APPLYING`, `READY`, `UNHEALTHY`, or `FAILED`. It does not invent global rollout decisions.

Status events include target-local sequence numbers and action generation. Projectors ignore duplicates and older sequences, then update the target view and aggregate counts.

**Trace:** coordinator reserves ten canaries → outbox publishes commands → regional controller deduplicates → local adapter changes workload → status stream reports readiness → projector updates wave counts.

## 5.4 Operation 3: soak, evaluate, and advance

Once all canary actions are terminal and unhealthy targets are within budget, the coordinator moves the wave into `SOAKING` and records `soak_started_at`. It does not sleep in a process; a durable timer or delayed queue wakes reconciliation.

The gate evaluator stores definitions separately:

```text
GateDefinition(
  tenant_id, gate_id, version,
  metric_source, query_template,
  comparison_mode, threshold,
  minimum_volume, missing_data_policy
)

GateEvaluation(
  evaluation_id, rollout_id, wave_index,
  gate_id, gate_version,
  window_start, window_end, telemetry_watermark,
  candidate_query_hash, baseline_query_hash,
  candidate_value, baseline_value, sample_count,
  decision, reason, evidence_uri, created_at
)
```

After the soak window ends and the metrics source reports a watermark beyond `window_end + allowed_lateness`, evaluators run the exact versioned query. The result is `PASS`, `FAIL`, or `INCONCLUSIVE`; missing data is never silently converted into pass.

When all required gates pass and approval is present, one SQL transaction checks the rollout generation and moves `current_wave` forward. It writes an audit decision and outbox tick. If a gate fails, policy changes the rollout to `PAUSED` or `ROLLING_BACK` in the same transaction.

## 5.5 Operation 4: pause, resume, and rollback

### Pause

Pause performs a linearizable state transition and increments `control_generation`. Incrementing the generation fences any coordinator decisions made from the previous state. No new forward reservations may commit.

Already applying targets may be allowed to finish because interrupting halfway can be less safe. The plan can define `pause_behavior` as:

- `STOP_NEW`: stop new actions, let active actions finish;
- `CANCEL_NOT_STARTED`: also revoke accepted but unapplied actions;
- `EMERGENCY_FREEZE`: adapter-specific best effort.

The default is `STOP_NEW`.

### Resume

Resume revalidates artifact availability, approvals, budgets, target health, and plan policy. It increments generation again and returns to reconciliation. It does not replay previously completed actions.

### Rollback

Rollback changes the rollout state and increments generation. Each target action records the baseline digest observed before forward change. The rollback reconciler creates higher-generation actions for targets whose desired or observed state reached the candidate.

A rollback command outranks a delayed forward command because it has a higher action and control generation. The local adapter’s stale-generation check provides the final fence.

Rollback itself is bounded. Reverting every cluster simultaneously may overload the registry, scheduler, or application dependencies. An emergency policy can use larger concurrency but still retains a limit.

## 5.6 Read models and caches

The normalized control tables are optimized for safe writes, not dashboards. Status consumers build denormalized views keyed by rollout and target state. Summary counts are cached for seconds, but every control mutation reads authoritative state from SQL.

Safe cache candidates:

- immutable plan versions;
- immutable target snapshot manifests;
- release attestations until revocation epoch changes;
- dashboard summaries with visible freshness timestamp;
- target inventory for planning, pinned by inventory version.

Never use a stale dashboard cache to authorize a wave advance.

## 5.7 Scale estimates that change the design

### Estimate A — target action volume

Assume 5 million targets and a busy hour in which 20% receive one forward and possibly one rollback transition:

```text
5,000,000 × 20% × 2 = 2,000,000 target actions/hour
                         ≈ 556 actions/second average
```

But coordinated release windows and incidents can create 100–200× bursts, matching the 100,000 transitions/s requirement. This rules out one FIFO queue and one status consumer. Partition command and status streams by region and target hash.

### Estimate B — status-event amplification

If each action emits eight lifecycle events at 100,000 active transitions/s:

```text
100,000 × 8 = 800,000 status events/second
```

Writing every event synchronously into the relational control database would overwhelm the decision path. Keep the append stream durable, project only current target state and aggregate counts into serving stores, and archive raw events to object storage.

### Estimate C — target snapshot size

At 5 million targets, assume 150 bytes per compressed target entry:

```text
5,000,000 × 150 bytes ≈ 750 MB
```

One SQL row or in-memory coordinator object is inappropriate. Store partitioned immutable manifests in object storage and page shards through workers. SQL retains pointers, digests, and counts.

### Estimate D — pause fan-out

A pause should not send five million individual “stop” messages before returning. The durable generation update is O(1) per rollout. Regional controllers receive a compact rollout-generation invalidation, and individual stale actions fail their generation check. This is how the system meets the two-second durable pause SLO.

> **What I would say aloud:** “The pause estimate changes the design. Safety cannot depend on broadcasting millions of revocations. A single durable generation bump must fence the old work, while fan-out only accelerates convergence.”

---

# 6. Deep dives (~10–15 minutes)

## Deep dive 1 — Duplicate-safe orchestration, leases, and blast-radius enforcement

### Where the baseline breaks

Suppose the coordinator reads eight in-flight targets under a limit of ten and selects two more. It crashes after publishing commands but before recording them. A replacement also selects two. Now twelve targets change. Similarly, an old coordinator may resume after its lease expired, or a queue may redeliver a command after rollback.

The baseline breaks because it treats queue publication, budget accounting, and ownership as separate facts.

### Plausible approaches

| Approach | Strengths | Weaknesses |
|---|---|---|
| Single active coordinator process | Simple | Failover gap; paused process can return; bottleneck |
| Distributed lock only | Familiar | Lease expiry does not stop an old process from acting |
| Exactly-once queue | Attractive abstraction | Does not make external target side effects exactly once |
| Transactional reservations plus fencing generations | Explicit safety boundary; duplicate-tolerant | More state and reconciliation |

### Selection

Use **transactional budget reservations, transactional outbox, idempotent target actions, and fencing generations**.

The durable invariant is:

```text
forward_reserved + forward_in_flight <= wave.max_in_flight
and
unhealthy <= wave.max_unhealthy before any new reservation
```

Only the database transaction can grant reservations. The coordinator lease distributes work, but every mutation also checks `coordinator_epoch` and `control_generation`. This converts a stale owner into a harmless failed compare-and-swap.

### Reservation lifecycle

1. `RESERVED`: budget is consumed; outbox entry exists.
2. `DISPATCHED`: regional queue acknowledged publication.
3. `ACCEPTED`: target controller accepted the generation.
4. `APPLYING`: local rollout began.
5. `READY`, `UNHEALTHY`, `FAILED`, or `CANCELLED`: terminal for this action.

Reservations have expirations, but expiration does not blindly free budget. A reconciler checks regional status or target generation first. Otherwise a slow acceptance could be mistaken for absence and another target could be opened.

### Reconciliation

Periodic reconcilers compare:

- durable target actions;
- outbox publication status;
- regional controller acknowledgements;
- latest target generation/status;
- wave aggregate counts.

They republish missing messages, recompute drifted aggregates, and escalate ambiguous targets to `UNKNOWN`. Unknown targets consume safety budget until proved otherwise; optimism is unsafe during rollout.

### Rollback fencing

Rollback increments `control_generation` and creates target generations higher than forward actions. Regional controllers cache the newest rollout generation and adapters persist the newest target action generation. A command must pass both:

```text
command.control_generation >= regional_latest_rollout_generation
command.action_generation > target_latest_action_generation
```

Equal action generation is permitted only for identical idempotent replay.

### Failure modes

| Failure | Response |
|---|---|
| Coordinator crashes before commit | No reservation exists; replacement may retry |
| Commit succeeds, publish fails | Outbox relay republishes |
| Publish succeeds, acknowledgement lost | Duplicate command returns existing action state |
| Old coordinator resumes | Epoch/generation CAS fails |
| Regional controller restarts | Rebuild highest generations from durable local state and replay queue |
| Status event duplicated or reordered | Deduplicate by target action generation and local sequence |
| Aggregate counts drift | Rebuild from partitioned target current-state view |

### Observability

Measure reservation age, outbox lag, duplicate command rate, stale-generation rejection, coordinator epoch churn, ambiguous/unknown targets, invariant-check failures, aggregate repair count, and time from durable pause to last forward acceptance.

Page immediately on any observed `in_flight > max_in_flight`, because that is a correctness breach, not a normal capacity alert.

### Tradeoff

Unknown states conservatively consume budget and may stall a rollout during telemetry or controller trouble. That sacrifices rollout availability to preserve the blast-radius contract—the correct choice for a deployment safety system.

> **What I would say aloud:** “The queue is not my source of truth and the lease is not my fence. The database grants bounded reservations, and every later side effect carries a generation that the target verifies.”

## Deep dive 2 — Trustworthy metric gates with late, missing, and biased data

### Where the baseline breaks

A simple gate asks the metrics system for the last five minutes of error rate and advances if it is below 1%. That can be dangerously wrong:

- telemetry from the last minute may not have arrived;
- the canary may have too little traffic to reveal a regression;
- candidate and baseline may serve different request mixes;
- a regional monitoring outage can look like zero errors;
- repeated polling can yield different results after late data arrives;
- a global average can hide a severe regional regression.

### Plausible approaches

| Approach | Strengths | Weaknesses |
|---|---|---|
| Fixed absolute threshold | Easy to explain | Ignores normal service baseline and sample size |
| Candidate vs. previous time window | No control group needed | Confounded by traffic seasonality and incidents |
| Candidate vs. concurrent baseline | Better controls shared traffic effects | Requires reliable release labels and comparable routing |
| Statistical test | Quantifies uncertainty | Easy to misuse; assumptions may not match traffic |
| Manual approval only | Human judgment | Slow and inconsistent; humans also miss weak signals |

### Selection

Use **versioned gates combining hard safety thresholds, concurrent-baseline comparison, minimum volume, watermarks, and an explicit inconclusive outcome**.

Example policy:

```text
FAIL if candidate_error_rate > 2%
FAIL if candidate_error_rate - baseline_error_rate > 0.5 percentage points
FAIL if candidate_p99 > baseline_p99 × 1.20
INCONCLUSIVE if candidate_requests < 10,000
INCONCLUSIVE if telemetry completeness < 99%
PASS otherwise
```

Hard thresholds prevent a bad baseline from excusing a bad candidate. Relative thresholds catch regressions when both values are normally small.

### Watermarks

A watermark is the event time through which the metric source believes data is sufficiently complete. The evaluator waits until:

```text
watermark >= evaluation_window_end + allowed_lateness
```

It stores the watermark and query hashes with the decision. Late data after the accepted watermark does not mutate old evidence silently. If policy requires re-evaluation, that creates a new evaluation version and may pause a later wave.

### Attribution

Every request metric needs stable labels such as service, region, release digest, and target cohort. The platform must verify that candidate targets actually emit the candidate release label. Otherwise a “healthy candidate” query might accidentally include baseline traffic.

For service-mesh traffic shifting, the rollout system should record both deployment percentage and observed candidate request percentage. If 10% of pods receive only 0.1% of traffic, time-based soak alone is insufficient.

### Missing-data policy

Choose per gate:

- `FAIL_CLOSED`: absence blocks or fails the rollout;
- `INCONCLUSIVE`: pause for human review or extend soak;
- `IGNORE_WITH_QUORUM`: acceptable only for optional signals when required signals are complete.

Error, crash, and availability gates should usually fail closed or become inconclusive. “No data means zero errors” is prohibited.

### Query isolation and reproducibility

Gate queries run in a dedicated workload class with reserved capacity so dashboard traffic cannot starve rollout safety. Each evaluation stores:

- metric backend and dataset generation;
- exact query template version and expanded query;
- target/release cohort definitions;
- time window, watermark, and lateness allowance;
- raw aggregate values and sample counts;
- decision engine version.

Large evidence payloads live in immutable object storage; SQL stores digest and pointer.

### Failure modes

| Failure | Response |
|---|---|
| Metrics backend unavailable | Gate becomes inconclusive; stop advancement |
| Partial regional telemetry | Evaluate per-region completeness; do not hide it in a global average |
| Candidate has too little volume | Extend soak, increase controlled traffic, or require manual decision |
| Query times out | Retry within bounded gate deadline, then inconclusive |
| Baseline is already unhealthy | Hard threshold can still fail; surface both candidate and baseline |
| Late data changes conclusion | Preserve old evidence; create a new evaluation and apply policy |

### Observability

Track watermark lag, completeness, query duration/error, gate inconclusive duration, candidate/baseline sample balance, decisions overturned by later evaluations, false rollback reviews, and advances performed under manual override.

### Tradeoff

Conservative gates slow releases and can pause healthy candidates during monitoring outages. Permissive gates turn missing observability into unbounded risk. The chosen design favors explicit delay over silently assuming health.

> **What I would say aloud:** “A gate is a consistency decision over eventually arriving evidence. I need a watermark, minimum volume, and an inconclusive state. Zero telemetry must never be interpreted as zero errors.”

## Deep dive 3 — Global scale, regional partitions, fairness, and recovery

### Where the baseline breaks

A single global coordinator and queue create several failure modes:

- one large rollout monopolizes workers and database locks;
- a network partition causes commands and statuses to accumulate;
- reconnecting regions produce a thundering herd;
- global outage blocks even regional status reporting;
- retrying every target immediately overloads registries and cluster APIs;
- a disconnected controller might continue advancing from stale policy.

### Plausible approaches

| Approach | Strengths | Weaknesses |
|---|---|---|
| Fully central orchestration | Simple global view | High latency and large failure domain |
| Fully autonomous regional rollout | Survives control outage | Hard to enforce global blast radius and approvals |
| Hierarchical control with bounded regional authority | Local delivery plus global safety | More explicit authority accounting and reconciliation |

### Selection

Use a **hierarchical control plane**:

- global/home-region control owns plan, rollout generation, wave advancement, approvals, and global budgets;
- regional controllers own bounded delivery and local retries;
- target adapters own idempotent local convergence;
- regional status streams replicate back asynchronously.

By default, a region has authority only for already-issued target actions. It cannot select additional targets while disconnected. For high-availability use cases, a plan may pre-allocate an offline regional budget token:

```text
OfflineAuthority(
  rollout_id, region, control_generation,
  max_additional_targets, expires_at, signature
)
```

The regional controller may spend that finite authority but cannot exceed it or use it after generation/expiry. Most production rollouts should disable offline advancement.

### Partitioning

- Rollout coordinators partition by rollout ID.
- Commands partition by region and target hash.
- Target status partitions by target ID so one target’s sequence stays ordered.
- Dashboard views partition by tenant/rollout.
- Raw audit and status events archive to time-partitioned object storage.

Avoid partitioning the command stream only by rollout: a massive global rollout would become a hot partition. Use `(region, target_shard)` while retaining rollout IDs in records.

### Fairness and quotas

Schedule reconciliations and commands with hierarchical fair sharing:

1. reserve capacity for emergency rollback and pause propagation;
2. allocate by tenant service class;
3. allocate among rollouts within a tenant;
4. rate-limit per region and target platform.

Cost is target actions plus expected local load, not simply rollout count. One 100,000-target rollout must not crowd out a ten-target emergency rollback.

### Backpressure

Regional controllers advertise acceptance capacity and cluster API health. Dispatchers reduce command rate when:

- queue age grows;
- local platform APIs throttle;
- registry bandwidth saturates;
- target error rate rises;
- status lag makes budget accounting uncertain.

Backpressure converts excess work into queued desired state rather than uncontrolled retries. Exponential backoff includes jitter and retry budgets.

### Regional disconnection

When a region disconnects:

1. stop issuing new authority to it;
2. mark outstanding target states unknown after their freshness deadline;
3. retain their safety-budget consumption;
4. continue healthy workloads locally;
5. allow only already accepted actions or pre-issued offline authority;
6. on reconnection, exchange latest control and action generations before replay.

The regional controller first applies generation invalidations, then reconciles target state, then requests new work. It never drains an old queue blindly.

### Control-plane disaster recovery

Plans, rollout state, actions, audit, and outbox are synchronously replicated across zones and continuously copied to a secondary region. A disaster-recovery promotion uses a monotonically increasing control-plane epoch. Regional controllers reject commands from older epochs.

The RPO contract can be zero for acknowledged control transactions if the database provides synchronous cross-region replication, but that increases latency. A practical alternative is zero RPO within a home region and documented seconds of RPO for full regional loss. State this explicitly rather than accidentally promising both low latency and synchronous global durability.

### Failure modes

| Failure | Response |
|---|---|
| One tenant floods rollouts | Tenant quotas and weighted fair scheduling |
| Region disconnects | Freeze new authority; keep service running; reconcile generations on return |
| Queue backlog grows | Backpressure, bounded retries, priority for rollback/control invalidations |
| Control region fails | Promote fenced DR epoch; regional controllers reject old epoch |
| Target inventory changes mid-rollout | Snapshot membership remains stable; new targets follow explicit catch-up policy |
| Registry overload | Limit concurrent target actions and coordinate regional prefetch |

### Observability

Measure command and status queue age per region, target freshness, control-to-region propagation p99, authority tokens outstanding, fairness share error, per-tenant action rate, reconciliation backlog, platform throttle rate, regional disconnect duration, DR epoch changes, and recovery convergence time.

### Tradeoff

Hierarchical control permits fast regional delivery without giving regions unlimited independent authority. The price is more metadata and conservative stalls during partitions. That is appropriate because rollout progress is less important than protecting serving workloads.

> **What I would say aloud:** “A disconnected region can keep serving, but it does not get an unlimited blank check to continue deployment. Any offline progress must spend a signed, expiring, pre-allocated budget.”

---

# 7. Final design, requirements check, follow-ups, and pitfalls

## 7.1 Concise final design

The platform separates immutable rollout intent, strongly serialized control decisions, and eventually consistent execution evidence.

- Operators create immutable plans pinned to release digests, target membership rules, waves, budgets, gates, and rollback policy.
- Start materializes a deterministic target snapshot, creates a rollout generation, and emits reconciliation through a transactional outbox.
- Fenced coordinators reserve target batches transactionally so concurrent workers cannot exceed wave budgets.
- Partitioned queues deliver commands at least once to regional controllers. Target adapters persist the highest generation and converge local workloads idempotently.
- Status events flow through a durable stream into current-state projections, aggregate counts, dashboards, and long-term audit storage.
- Gate evaluators wait for telemetry watermarks and minimum volume, compare candidate against hard limits and concurrent baseline, and retain reproducible evidence.
- Pause and rollback increment a durable control generation, immediately fencing stale forward progress without broadcasting millions of synchronous revocations.
- Hierarchical fairness, backpressure, bounded offline authority, multi-AZ persistence, and disaster-recovery epochs contain failures while existing workloads continue serving.

```mermaid
flowchart LR
    Intent["Immutable plan"] --> Decision["Fenced rollout decision"]
    Decision --> Authority["Bounded target authority"]
    Authority --> Execute["Regional convergence"]
    Execute --> Evidence["Status + metric evidence"]
    Evidence --> Decision
```

## 7.2 Requirements check

| Requirement | Design mechanism |
|---|---|
| Create/start immutable rollout | Versioned plan, release digest, deterministic target snapshot, SQL transaction/outbox |
| Execute progressive waves | Transactional reservations, partitioned queues, regional controllers, soak timers |
| Observe and control | Current-state projections, audit events, pause/resume/rollback CAS APIs |
| 5M targets and burst transitions | Object-store manifests, stream partitioning, sharded projectors and dispatchers |
| Fast pause/rollback durability | O(1) control-generation update and compact invalidation |
| Blast-radius safety | Budget transaction, unknown-state conservatism, fencing generations |
| Reliable health gates | Watermarks, minimum volume, hard and relative thresholds, immutable evidence |
| Multi-AZ durability | Replicated SQL/streams, outbox, reconstructable read models |
| Regional partition behavior | Freeze new authority, bounded optional offline tokens, generation reconciliation |
| Tenant isolation | Authentication-derived identity, quotas, weighted fair scheduling |

## 7.3 Realistic interviewer follow-up questions with strong sample answers

### Follow-up 1: “Why snapshot targets instead of querying labels continuously?”

**Strong answer:** “A snapshot makes the blast radius reproducible. With continuous membership, autoscaling and label edits can move targets into or between waves while the rollout runs. I would support dynamic membership only through an explicit policy, such as new targets inheriting the baseline until the rollout finishes or joining a bounded catch-up wave.”

### Follow-up 2: “How does pause work if commands are already in queues?”

**Strong answer:** “Pause increments the rollout’s durable control generation. Regional controllers receive an invalidation quickly, but correctness does not depend on deleting queue messages. Every command includes its generation, and both regional controllers and target adapters reject stale generations. Already applying work follows the plan’s pause behavior.”

### Follow-up 3: “Can you guarantee exactly-once deployment?”

**Strong answer:** “No. Delivery and local execution may be retried. I guarantee idempotent desired-state convergence: the same generation and payload can be replayed, lower generations are rejected, and conflicting payloads at the same generation are invariant violations. User-visible target state converges once even if physical calls happen more than once.”

### Follow-up 4: “What if a target reports ready and then becomes unhealthy during soak?”

**Strong answer:** “Readiness is not the final gate. The projector can update current target health, and the metric gate covers the soak window. If unhealthy count exceeds budget, the coordinator pauses immediately. A later regression after wave advancement can be caught by continuous post-advance gates and trigger pause or rollback.”

### Follow-up 5: “How would traffic shifting fit?”

**Strong answer:** “Model it as another versioned target action through a traffic adapter. Deployment readiness and traffic percentage are separate dimensions. A wave can require candidate capacity ready first, then shift traffic gradually. Health gates should use observed request share, not configured share alone.”

### Follow-up 6: “What happens when the monitoring system is down?”

**Strong answer:** “The gate becomes inconclusive and forward progress stops. Existing services remain available. We reserve query capacity for gates and may allow an authenticated, audited manual override if policy permits, but absence of metrics never becomes a pass.”

### Follow-up 7: “Would you store all target actions in one SQL database?”

**Strong answer:** “I would begin with partitioned relational tables for control correctness, but at five million targets and high event volume, raw statuses belong in a durable stream and object storage. Current target-action state can move to a sharded transactional KV store if SQL partition throughput becomes the bottleneck, while rollout decisions and budgets remain in strongly consistent shards.”

### Follow-up 8: “How do you avoid a hot rollout partition?”

**Strong answer:** “Control decisions for one rollout are intentionally serialized, but bulk execution is not. Snapshot shards, commands, and statuses partition by region and target hash. The coordinator issues bounded manifests rather than writing every target itself. Aggregate updates can use shard counters reconciled into an authoritative total.”

### Follow-up 9: “Can rollback exceed the forward max-in-flight?”

**Strong answer:** “Yes, if the immutable policy defines a larger emergency rollback budget, because rapid risk reduction may justify higher load. It still remains bounded to protect registries, clusters, and dependencies. Rollback also gets scheduler priority over normal forward actions.”

### Follow-up 10: “How do approvals avoid races?”

**Strong answer:** “An approval is bound to the rollout, exact plan version, current wave, control generation, and evidence digest. Advancing checks those fields transactionally. A pause, plan change, or new gate evaluation invalidates stale approval rather than reusing a generic yes.”

### Follow-up 11: “How would you test the system?”

**Strong answer:** “Use state-machine and property tests for invariants such as never exceeding reserved budget and never accepting lower generations. Add fault injection around every commit/publish boundary, duplicate and reorder commands/statuses, pause coordinators, partition regions, delay telemetry, and run shadow rollouts against simulated targets. Production uses tiny internal canaries for control-plane releases.”

### Follow-up 12: “What is the most important alert?”

**Strong answer:** “A safety-invariant breach: actual or reserved forward targets above the configured budget, or acceptance of a stale generation. Queue latency matters, but it should not page ahead of evidence that the control system changed more targets than authorized.”

## 7.4 Common pitfalls

1. **Making the queue the source of truth.** Queues deliver work; durable rollout and action state define truth.
2. **Using a lease without fencing.** An expired coordinator can resume unless mutations and targets verify epochs/generations.
3. **Reading a counter and publishing separately.** Concurrent schedulers can exceed the blast radius.
4. **Claiming exactly-once deployment.** Use idempotent convergence under at-least-once delivery.
5. **Treating pause as deleting queued messages.** A durable generation bump is the scalable safety fence.
6. **Using live target membership by default.** Membership drift destroys reproducibility.
7. **Treating missing telemetry as healthy.** Gates need watermarks, minimum volume, and `INCONCLUSIVE`.
8. **Comparing only with yesterday’s time window.** Concurrent baseline better controls shared incidents and traffic changes.
9. **Storing millions of target IDs in one SQL row or coordinator heap.** Use immutable partitioned manifests.
10. **Writing every raw status event into the control database.** Stream and project high-volume evidence.
11. **Allowing a disconnected region unlimited autonomy.** Offline authority must be bounded, signed, and expiring.
12. **Rolling back everything simultaneously.** Emergency rollback is higher priority but still needs capacity limits.
13. **Using stale dashboard data to advance.** Decisions read authoritative state and immutable gate evidence.
14. **Ignoring target-local optimistic concurrency.** The adapter must not overwrite unrelated local changes blindly.
15. **Leaving manual overrides unaudited.** Bind them to actor, evidence, generation, reason, and expiry.

## 7.5 A practical 45-minute delivery plan

| Interview minute | Focus |
|---|---|
| 0–5 | Clarify target type, immutable artifacts, wave semantics, gates, rollback, and safety contract |
| 5–7 | Name release, plan, rollout, wave, target, action, gate evaluation, and control event |
| 7–12 | Define create/start, status, pause/resume, and rollback APIs |
| 12–25 | Build plan/start, bounded wave execution, gate/advance, and rollback paths |
| 25–34 | Deep dive on reservations, outbox, idempotency, generations, and reconciliation |
| 34–40 | Deep dive on metric watermarks, minimum volume, and evidence |
| 40–44 | Discuss partitions, fairness, backpressure, and DR |
| 44–45 | Summarize invariants and check requirements |

The interview time budget determines how much you say, not how much you understand. In the room, explain the baseline end to end, make the safety invariant explicit, and choose the two deepest areas the interviewer signals interest in. This written version stays detailed so you can practice compressing it without losing the reasoning.

## Public framework references

- [Hello Interview — System Design Delivery Framework](https://www.hellointerview.com/learn/system-design/in-a-hurry/delivery)
- [Hello Interview — Data Modeling for System Design Interviews](https://www.hellointerview.com/learn/system-design/core-concepts/data-modeling)
- [Hello Interview — API Design for System Design Interviews](https://www.hellointerview.com/learn/system-design/core-concepts/api-design)

