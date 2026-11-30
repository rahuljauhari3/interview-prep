# Design a Global Trusted Time Service

**Difficulty:** Hard  
**Primary themes:** reliability, consistency, hierarchical caching, fault isolation, streaming telemetry, distributed databases  
**Interview time budget:** about 40–45 minutes  
**Educational walkthrough:** intentionally more detailed than what you would say in the interview

This walkthrough uses the sequencing recommended by Hello Interview’s public [System Design Delivery Framework](https://www.hellointerview.com/learn/system-design/in-a-hurry/delivery): requirements, core entities, interface, a simple end-to-end design, and then deep dives. The design and explanations below are original. The central interview habit is to complete a working baseline before hardening it; Hello Interview similarly recommends building the high-level design one requirement or endpoint at a time and using deep dives for bottlenecks and non-functional requirements.

---

## Interviewer prompt

> Design a global trusted time service for a cloud provider. Databases, authentication systems, schedulers, and observability pipelines should be able to ask for the current time. Ordinary wall-clock APIs return a precise-looking timestamp even when a machine’s clock is wrong. Our service must instead return time with a defensible error bound and remain useful through clock-source, network, host, availability-zone, and regional failures.

The interviewer is not asking you to redesign every detail of NTP, GPS, atomic clocks, or kernel timekeeping. The system-design problem is how to combine time sources, distribute trustworthy estimates at cloud scale, expose useful semantics, and fail safely.

## Targeted clarifying questions and assumed interviewer answers

**Candidate:** Who consumes this service: end-user devices, public internet clients, or workloads inside our cloud?

**Interviewer:** Workloads on our cloud hosts. There are about 500,000 physical hosts across 12 regions. Each host may run many containers or virtual machines.

**Candidate:** What operations matter most?

**Interviewer:** A workload needs a very fast `now()` call returning an earliest and latest possible UTC time. Hosts must continuously synchronize their local estimate. Operators need health and audit information explaining why an estimate is trusted or degraded.

**Candidate:** Is this a globally linearizable timestamp oracle that assigns a unique sequence number to every transaction?

**Interviewer:** No. It estimates physical UTC time. A database may use the uncertainty interval to build safe commit-wait or ordering rules, but this service does not serialize every transaction.

**Candidate:** What accuracy and latency should we target?

**Interviewer:** In healthy operation, keep the returned uncertainty half-width below 2 ms in-region. A local `now()` call should be under 50 microseconds at p99. Synchronization can happen in the background. During failures, widening the interval is acceptable; returning an unjustifiably narrow interval is not.

**Candidate:** Should reads remain available when a region is isolated?

**Interviewer:** Yes, in a bounded holdover mode. A host may continue serving estimates while its uncertainty grows according to measured oscillator drift. After a configured safety threshold, strict callers should receive an error; best-effort callers may receive a clearly degraded result.

**Candidate:** Do we protect against merely crashed sources or also sources that return plausible but incorrect time?

**Interviewer:** Protect against both. Assume a source, network path, or regional appliance can be faulty. We do not require arbitrary internet-scale Byzantine consensus, but one faulty source must not move a healthy regional estimate.

**Candidate:** Are leap seconds and clock steps in scope?

**Interviewer:** Yes at the contract level. The service must publish a consistent leap policy and must not make application-visible time move backward.

**Candidate:** Is precise hardware selection in scope?

**Interviewer:** Only enough to justify the architecture. You may assume each region can have several independent GNSS receivers and disciplined atomic or high-quality oscillator appliances.

**Candidate:** What can I leave out?

**Interviewer:** Hardware manufacturing, public time service for arbitrary internet users, billing, and a full distributed database built on top of the service.

### A concise opening to say aloud

> “I’ll separate physical-time estimation from transaction ordering. I’ll first define an interval-based contract, then design the local read path and the background synchronization path. The invariant I want to protect is not that time is always available with a tiny error bar; it is that any error bar we advertise is honest.”

---

# 1. Requirements (~5 minutes)

## Functional requirements

Prioritize three core behaviors:

1. **Get trusted current time.** A workload obtains an estimated UTC interval `[earliest, latest]`, plus health and provenance metadata. The midpoint is convenient; the interval is the contract.
2. **Synchronize and discipline host clocks.** Host agents continuously measure regional authorities, reject bad measurements, estimate offset and drift, and publish a monotonic local time model.
3. **Detect, isolate, and explain faults.** The system detects disagreeing sources or authorities, quarantines unsafe inputs, widens uncertainty during holdover, and exposes audit and health data.

## Non-functional requirements

1. **Accuracy:** in healthy operation, 99.99% of strict reads have uncertainty half-width `epsilon <= 2 ms`. We measure this against independent reference equipment, not merely agreement among our own servers.
2. **Read latency and scale:** local `now()` is p99 below 50 microseconds and supports at least 20 million reads per second fleet-wide. The common path cannot perform a network call.
3. **Availability:** best-effort reads are 99.999% available. Strict reads may fail when the service cannot prove the requested maximum uncertainty. Safety takes priority over strict-read availability.
4. **Monotonicity:** within one process or host epoch, observed time never moves backward. Across hosts, the service exposes uncertainty rather than pretending clocks are totally ordered.
5. **Fault tolerance:** tolerate loss of an availability zone, one bad regional time source, and at least 30 minutes of regional upstream isolation while returning a widening, explicitly degraded interval.

## Scope

### In scope

- UTC estimation and uncertainty bounds
- Source measurement, regional aggregation, host synchronization, and local serving
- Leap policy distribution
- Source and authority health, quarantine, audit, and alerting
- Strict and best-effort modes
- APIs that let databases wait until an uncertainty interval is safely in the past

### Out of scope

- A global sequence generator
- Transaction conflict detection or consensus for an application database
- Calendar/time-zone conversion
- Public NTP for consumer devices
- Hardware design and satellite operations
- Application log storage beyond time-service audit records

## Consistency and availability contract

The system returns an interval, not a single magical instant:

```text
true UTC time is expected to be within [earliest, latest]
midpoint = (earliest + latest) / 2
epsilon  = (latest - earliest) / 2
```

The critical contract is:

- **No false precision:** if evidence gets weaker, widen `epsilon` or fail strict reads.
- **Local monotonicity:** a host never publishes a lower earliest/midpoint/latest than permitted by its previous published model. Small corrections are slewed over time rather than applied as backward steps.
- **Bounded staleness of synchronization:** a read response includes `as_of_monotonic_ns` and `holdover_age_ms` so callers can distinguish fresh synchronization from extrapolation.
- **Partition behavior:** a region favors availability for best-effort reads by using holdover, but favors safety for strict reads. There is no claim of instantaneous cross-region clock equality.
- **Leap behavior:** every region uses the same versioned leap-smear policy. Clients never see a backward step caused by a leap second.

This is a PACELC-style tradeoff in practical terms: during a partition we trade precision for availability; even without a partition, tighter bounds require more frequent measurement and coordination, which costs bandwidth and can increase sensitivity to queueing delay.

### Interviewer/candidate dialogue

**Interviewer:** Why not promise strong consistency for time?

**Candidate:** “Physical clocks cannot be made perfectly simultaneous, and network delay is not exactly knowable. A strong global scalar timestamp would hide uncertainty. I would instead make uncertainty explicit and let a database derive stronger ordering by waiting until an earlier interval is definitely in the past.”

### What to say aloud

> “My safety property is that the actual UTC time lies inside the advertised interval under the fault model. My liveness property is that best-effort reads continue during bounded isolation, with a growing interval. Strict callers can set a maximum epsilon and fail closed.”

---

# 2. Core entities (~2 minutes)

Name the concepts before designing tables:

| Entity | Purpose |
|---|---|
| **TimeSource** | An independent upstream such as a GNSS receiver, atomic reference, or external calibrated source |
| **Measurement** | One request/response observation with send/receive monotonic times, source time, delay, and derived offset interval |
| **RegionalAuthority** | A server that combines independent sources and publishes a signed regional time model |
| **HostTimeModel** | The host agent’s current mapping from monotonic clock to estimated UTC plus uncertainty and drift |
| **LeapPolicy** | Versioned rules for handling announced leap seconds, including smear window and function |
| **HealthEpoch** | A versioned state describing active/quarantined sources and the evidence behind that decision |
| **AuditEvent** | Immutable record of model changes, quarantines, policy changes, and threshold violations |

Do not begin by drawing seven database tables. Measurements are high-volume telemetry; current policies and authority membership are small strongly controlled metadata; the host model is hot local state. Those access patterns imply different storage choices later.

### What to say aloud

> “The most important entity is the time model, not a timestamp row. It maps a stable monotonic counter to UTC and carries an uncertainty function. Measurements feed that model; leap policy and health epochs explain how it was produced.”

---

# 3. API or system interface (~5 minutes)

Identity comes from workload identity—such as a mutually authenticated service identity or node-issued credential—not from a caller-supplied `tenant_id`.

## 3.1 Local time read

This looks like an API, but the normal implementation is a language library reading a kernel or shared-memory page maintained by the host agent.

```text
TrustedTime.now(
  mode = STRICT,
  max_epsilon_ms = 2,
  require_health_epoch = optional
) -> TimeReading
```

Example response:

```json
{
  "earliest": "2026-11-30T05:02:09.123410Z",
  "latest": "2026-11-30T05:02:09.125870Z",
  "midpoint_unix_ns": 1796014929124640000,
  "epsilon_ns": 1230000,
  "status": "HEALTHY",
  "holdover_age_ms": 380,
  "model_epoch": 8842107,
  "leap_policy_version": 42,
  "authority_set_hash": "sha256:7db..."
}
```

If `epsilon > max_epsilon_ms`, strict mode returns:

```json
{
  "error": "PRECISION_UNAVAILABLE",
  "current_epsilon_ms": 8.7,
  "status": "REGIONAL_HOLDOVER",
  "retry_after_ms": 500
}
```

## 3.2 Wait until a timestamp is definitely in the past

```text
TrustedTime.after(timestamp) -> void
```

The library waits until `now().earliest > timestamp`. A distributed database can use this as a commit-wait primitive: after assigning commit timestamp `T`, it delays acknowledgment until every possible current time is greater than `T`. This does not itself provide transaction consensus, but it makes the physical-time ordering claim defensible.

## 3.3 Authority synchronization interface

Host agents use authenticated RPC, usually UDP with authenticated payloads or a tightly bounded RPC transport designed to avoid connection setup on every probe:

```text
GetTimeSample(request_id, client_send_monotonic_ns, model_epoch_seen)
  -> {
       request_id,
       authority_receive_monotonic_ns,
       authority_send_monotonic_ns,
       authority_utc_interval,
       authority_model_epoch,
       health_epoch,
       leap_policy_version,
       signature
     }
```

The client records its receive monotonic time. Four timestamps let it bound round-trip delay and estimate an offset interval; the signature and request ID prevent undetected tampering and replay.

## 3.4 Operator health API

```http
GET /v1/regions/{region}/time-health
Authorization: Bearer <operator identity>
```

```json
{
  "region": "us-east",
  "health_epoch": 9812,
  "status": "DEGRADED_ONE_SOURCE_QUARANTINED",
  "p999_epsilon_ms": 1.8,
  "authorities_healthy": 8,
  "authorities_total": 9,
  "source_disagreements": [
    {"source_id": "gnss-az2-b", "offset_ms": 37.2, "state": "QUARANTINED"}
  ]
}
```

## 3.5 Policy update interface

Leap policies and authority memberships are changed through a small administrative control plane with version preconditions and multi-party approval:

```http
PUT /v1/leap-policies/42
If-Match: 41
Idempotency-Key: 4cb1...
```

The data plane never accepts a leap policy from an individual time appliance. It only activates a signed policy version distributed by the control plane.

## Mapping interfaces to requirements

| Requirement | Interface |
|---|---|
| Get trusted current time | `TrustedTime.now()` |
| Synchronize hosts | `GetTimeSample` |
| Safe physical-time ordering | `TrustedTime.after(T)` |
| Explain and isolate faults | regional health API plus audit stream |
| Consistent leap behavior | versioned policy update and local response metadata |

### What to say aloud

> “I’m keeping the read interface tiny because its implementation must be local. The response includes an interval and model epoch. The network API is on the background synchronization path, where delay and failure are expected rather than paid by every application read.”

---

# 4. Data flow

There are two deliberately separate flows.

## Synchronization flow

1. Hardware sources feed signed or physically protected readings to authorities in at least three availability zones.
2. Each authority measures several independent sources and converts each observation into a possible UTC interval.
3. It rejects impossible or outlying intervals, combines the surviving set, and publishes a signed regional model.
4. Host agents probe several authorities, calculate delay/offset bounds, fit offset and frequency drift, and publish a new `HostTimeModel` atomically.
5. Applications read that model locally and combine it with the host’s monotonic counter.

## Telemetry and control flow

1. Sources, authorities, and host agents emit measurement summaries and state transitions to a durable event stream.
2. Stream processors compute disagreement, epsilon, drift, holdover, and fleet coverage metrics.
3. An anomaly service recommends or automatically applies narrowly scoped quarantine according to policy.
4. Operators inspect evidence; control-plane changes create signed health or leap-policy epochs.
5. Authorities and agents watch for new epochs and activate them only after signature and compatibility checks.

The telemetry stream may lag without stopping time reads. The signed local model is the serving dependency; observability is not placed synchronously in that path.

---

# 5. High-level design (~10–15 minutes)

## Scale estimates that change the design

Assume:

- 500,000 physical hosts across 12 regions
- average 40 application time reads per second per host, with bursts much higher
- host synchronization every 10 seconds in healthy mode
- 9 regional authorities per region, spread across 3 zones
- each host samples 3 authorities per synchronization round

Application reads:

```text
500,000 hosts × 40 reads/s = 20,000,000 reads/s average
```

If each read were an RPC, even a healthy service would add network latency and require a huge serving fleet. A shared-memory model makes a read a few local memory operations plus arithmetic. This estimate directly decides the architecture.

Background probes:

```text
500,000 hosts / 10 s × 3 samples = 150,000 authority samples/s fleet-wide
≈ 12,500 samples/s per region on average
≈ 1,400 samples/s per authority before skew and redundancy
```

This load is manageable, but simultaneous retries after an outage could multiply it. Agents therefore use stable jitter, exponential backoff, and authority-specific load feedback.

Telemetry, assuming one 300-byte summary per host per 10 seconds:

```text
50,000 summaries/s × 300 bytes ≈ 15 MB/s before replication
≈ 1.3 TB/day raw
```

We retain compact summaries in the hot analytics store and push compressed detailed samples to cheaper object storage. We do not put every raw measurement in a relational control-plane database.

## Compact architecture

```mermaid
flowchart TD
    S["Independent time sources"] --> A["Regional authority quorum"]
    C["Signed control plane"] --> A
    A --> H["Host time agent"]
    H --> L["Local shared-memory model"]
    L --> W["Workloads and databases"]
    A --> E["Telemetry event stream"]
    H --> E
    E --> O["Health, audit, and alerts"]
```

The arrows do not mean the authority quorum executes consensus on every read. They mean authorities independently gather overlapping evidence and publish models; hosts sample multiple authorities and accept only a model supported by policy.

## Operation 1: return trusted current time

Start with the simplest complete local read:

1. The host agent owns a small shared-memory page. It writes the next complete model into an inactive slot, verifies its checksum, and flips an atomic generation pointer.
2. The application library reads the generation, model fields, and generation again. If the generations differ, it retries, avoiding a torn read.
3. It reads the host’s monotonic counter `m_now`.
4. It computes UTC midpoint using a linear model:

```text
utc_midpoint(m_now) = base_utc + (m_now - base_monotonic) × rate
```

5. It grows uncertainty from the last synchronization:

```text
epsilon_now = base_epsilon
            + elapsed × drift_bound
            + read_and_model_margin
```

6. It applies a monotonic publication floor so the returned interval does not move backward within the host epoch.
7. In strict mode it compares `epsilon_now` with `max_epsilon`; otherwise it returns the interval and health status.

Relevant `HostTimeModel` fields appear because this component needs them:

```text
host_id
boot_id
model_epoch
base_monotonic_ns
base_utc_ns
rate_ppb
base_epsilon_ns
drift_bound_ppb
valid_until_monotonic_ns
health_epoch
leap_policy_version
authority_set_hash
status
checksum
```

`boot_id` matters because a monotonic clock is only meaningful within a boot epoch. A model from a previous boot must never be reused.

**Candidate:** “This satisfies the 20 million reads per second requirement because the data plane for reads is replicated all the way onto each host. There is no cache miss that falls through to a remote database; if the local model is invalid, strict mode fails.”

## Operation 2: synchronize a host

Now add the background path that creates the local model:

1. The agent chooses three authorities from distinct zones using a signed membership snapshot. Selection is sticky enough to avoid constant churn but rotates periodically to reveal hidden faults.
2. It sends probes with random jitter. For each response it records local send and receive monotonic timestamps.
3. Each observation yields an **offset interval**, because the request could have spent an unknown portion of its round trip in either direction. A larger round-trip delay produces a wider interval.
4. The agent discards unauthenticated, replayed, stale-epoch, excessive-delay, and rate-incompatible samples.
5. It combines overlapping intervals from multiple authorities. It does not simply average them: an extreme faulty value could pull an average.
6. Across multiple rounds it estimates frequency error—how fast the local oscillator runs relative to the references—and a conservative drift bound.
7. It creates a candidate model. A validator checks continuity, maximum correction rate, minimum supporting authorities, leap-policy compatibility, and uncertainty.
8. The agent slews small corrections and atomically publishes the model. A large discontinuity places the host in degraded state instead of stepping application-visible time backward.

Relevant `Measurement` fields:

```text
request_id
host_id
authority_id
client_send_monotonic_ns
client_receive_monotonic_ns
authority_utc_earliest_ns
authority_utc_latest_ns
authority_model_epoch
round_trip_ns
derived_offset_low_ns
derived_offset_high_ns
signature_valid
rejection_reason
```

## Operation 3: construct a regional authority model

A region needs no single trusted appliance:

1. Each of nine authorities is placed across three zones and has independent network and power paths.
2. Authorities read multiple source classes—for example, separate GNSS receivers plus local atomic or high-stability oscillators. Diversity matters because five receivers sharing one antenna or firmware are not five independent failure domains.
3. Each authority converts source evidence into intervals and selects a region of overlap supported by the configured minimum number and diversity of sources.
4. Authorities cross-check one another. A model is publishable only when enough authorities across zones support a compatible interval and health epoch.
5. The authority signs a response containing its model epoch, source-set digest, uncertainty, and leap policy version.

The baseline can use a small consensus group for **configuration and health epochs**, but not for every timestamp sample. Consensus determines who is authorized and which policy is active; physical measurements determine the interval.

Relevant `RegionalAuthority` state:

```text
authority_id
region
zone
model_epoch
base_monotonic_ns
base_utc_ns
epsilon_ns
drift_bound_ppb
source_set_hash
health_epoch
leap_policy_version
signature_key_id
status
```

## Operation 4: detect and explain faults

Serving stays independent, but every component emits compact telemetry:

- accepted and rejected interval widths
- source-to-ensemble offset
- round-trip-delay distributions
- oscillator frequency and temperature correlation
- host epsilon and holdover age
- model publication failures
- active health, membership, and leap-policy versions

Events are partitioned by `region/authority_id` or `region/host_bucket`, not by a single global key. Stream processors compute rolling quantiles and disagreement graphs. Durable audit events record only state changes and supporting evidence digests, keeping the operator view tractable.

`AuditEvent` fields include:

```text
event_id
event_time_interval
actor_identity
region
object_type
object_id
old_state
new_state
reason_code
evidence_uri
health_epoch
previous_event_hash
signature
```

The hash link makes silent deletion or reordering detectable; it is an audit aid, not a substitute for replicated immutable storage.

## Baseline request trace

For a strict database read:

1. The database calls `TrustedTime.now(STRICT, 2 ms)`.
2. The library reads one coherent model generation and the monotonic counter.
3. It calculates midpoint and uncertainty; suppose epsilon is 1.1 ms.
4. It returns `[T-1.1 ms, T+1.1 ms]` with model and health epochs.
5. No network, authority, event stream, or database is touched synchronously.

For a database committing at timestamp `Tc`:

1. Transaction consensus decides the write and chooses `Tc` according to the database’s rules.
2. Before acknowledging externally, it calls `TrustedTime.after(Tc)`.
3. The library waits until the local reading’s `earliest > Tc`.
4. The database can then say that a later transaction beginning after the acknowledgment will observe physical time after `Tc`, assuming its transaction protocol uses the contract correctly.

### What to say aloud

> “The architecture is hierarchical: independent sources to regional authorities, authorities to host agents, and host agents to local readers. Each level caches a time model, but unlike an ordinary cache the model has an expiration and an uncertainty growth function. The read path is local; safety comes from the background evidence and fail-closed checks.”

---

# 6. Deep dives (~10–15 minutes)

## Deep dive 1: one bad source must not corrupt regional time

### Where the baseline breaks

If we average source timestamps, one receiver that jumps 30 seconds can move the average. If we always choose the lowest-latency source, a compromised or misconfigured nearby appliance wins. If all sources share one antenna, firmware, power supply, or network path, apparent redundancy is illusory.

### Plausible approaches

| Approach | Strength | Failure |
|---|---|---|
| Single “best” source | simple, narrow nominal error | single point of corruption |
| Arithmetic mean | smooths random noise | extreme faulty values influence result |
| Median of scalar timestamps | resists a minority of outliers | discards uncertainty width and path delay information |
| Interval intersection with quorum support | preserves uncertainty and fault threshold | may widen or become unavailable when evidence does not overlap |
| Full Byzantine consensus on every reading | formal agreement under a model | agreement on a wrong physical value is still possible; too expensive and conceptually insufficient |

### Selection

Use **quorum-supported interval selection** plus failure-domain diversity.

Every measurement represents a possible interval rather than a point. Choose the narrowest interval supported by at least the configured number of independent sources, with rules such as “at least three sources, at least two source classes, across two zones.” This resembles interval-consensus algorithms such as Marzullo’s algorithm: find a region covered by enough input intervals. Add conservative margins for calibration and unmodeled delay.

Then apply temporal checks:

- maximum plausible offset change per second
- maximum frequency-rate change
- persistence before quarantine or reinstatement
- comparison with an independent shadow reference
- correlation detection, so multiple devices with identical movement do not falsely count as independent

### Evolved design

```mermaid
flowchart LR
    G["GNSS sources"] --> I["Interval selector"]
    O["Oscillator sources"] --> I
    P["Peer authorities"] --> I
    I --> M["Signed regional model"]
    I --> Q["Quarantine evidence"]
```

Keep automatic action bounded. The anomaly processor may quarantine one source if the remaining diverse quorum is healthy. It must not automatically quarantine half a region in response to one correlated metric; broad action requires operator approval or a pre-authorized emergency policy.

### Failure modes and responses

| Failure | Detection | Response |
|---|---|---|
| One source jumps | interval disagreement and rate check | quarantine source; maintain service from remaining quorum |
| Slow source drift | residual trend against diverse ensemble | increase source error bound, then quarantine after persistence |
| GNSS spoofing affects a site | correlated GNSS movement, disagreement with oscillators/other sites | down-weight that source class and widen epsilon |
| Authority signing key compromise | impossible signature origin or security alert | revoke key in new health epoch; hosts reject future responses |
| Split evidence with no quorum overlap | interval selector cannot prove a range | authority enters unsafe/degraded state; strict reads eventually fail |
| False positive quarantine | shadow measurements later agree | hysteresis and staged reinstatement; preserve evidence for review |

### Observability

Track source residuals by source class, overlap count, selected interval width, rejected-source count, common-mode correlation, and time-to-quarantine. Alert on the **fleet epsilon distribution**, not merely whether authority processes are up.

### Tradeoff

The system intentionally widens uncertainty or reduces strict availability during ambiguous evidence. That is the right trade because an unavailable clock is visible; a confidently wrong clock can corrupt leases, certificates, database ordering, and incident timelines.

### What to say aloud

> “Consensus can make servers agree, but it cannot prove that the agreed value is UTC. I need diverse physical evidence. I’ll combine intervals with quorum support, enforce independence across failure domains, and prefer a wider honest answer over a narrow average.”

## Deep dive 2: partitions, drift, and honest holdover

### Where the baseline breaks

During regional isolation, the last synchronized timestamp becomes stale. Simply adding elapsed monotonic time assumes the local oscillator runs at exactly the correct rate. Real oscillators drift with temperature, aging, load, and hardware variation. If the service keeps returning the old 1 ms epsilon, it violates its core contract.

### Plausible approaches

| Approach | Availability | Safety/precision |
|---|---|---|
| Stop immediately when upstream is lost | low | safe but unnecessarily disruptive |
| Freeze last epsilon | high | unsafe; error grows invisibly |
| Fixed worst-case drift | high | safe but often becomes imprecise too quickly |
| Per-host learned drift with conservative bound | high | better precision; requires careful calibration and guardrails |
| Cross-region network fallback | useful for long outages | WAN asymmetry can create much wider bounds |

### Selection

Use per-host drift estimation with a conservative hardware-class floor, and cross-region samples only as an additional wide-bound signal.

Suppose a host’s conservative drift bound is 20 parts per million. After 30 minutes:

```text
drift error <= 20 × 10^-6 × 1,800 seconds
            <= 0.036 seconds = 36 ms
```

Add the last model’s 1.5 ms uncertainty and margins, and the interval is at least about 38 ms wide on each side. This arithmetic changes a product decision: a strict database asking for 2 ms must fail well before 30 minutes, while log timestamping in best-effort mode may continue with a 38+ ms bound.

High-quality regional appliances may have far better holdover, so authorities can remain accurate longer than commodity hosts. Hosts should continue sampling reachable in-region authorities even when the region loses external sources; the authority uncertainty itself grows according to its oscillator class, then host uncertainty composes on top.

### Uncertainty composition

For a host sample:

```text
host_epsilon ≈ authority_epsilon
             + network_delay_bound
             + host_measurement_error
             + elapsed_since_sample × host_drift_bound
```

Do not use standard deviation alone. The API contract needs a conservative bound under an explicit fault model, not merely a 68% statistical confidence interval.

### State machine

```mermaid
stateDiagram-v2
    [*] --> Healthy
    Healthy --> Holdover: upstream quorum lost
    Holdover --> Healthy: quorum restored and validated
    Holdover --> Degraded: strict epsilon exceeded
    Degraded --> Unsafe: validity horizon exceeded
    Unsafe --> Healthy: fresh model passes continuity checks
```

- **Healthy:** fresh multi-authority support; normal epsilon.
- **Holdover:** extrapolating a valid model; epsilon grows.
- **Degraded:** best-effort reads continue; strict target cannot be met.
- **Unsafe:** no defensible bound within configured maximum; fail even best-effort modes that require bounded time.

Recovery is not an instant clock step. If fresh time differs from the extrapolated model but intervals overlap, slew toward it within a maximum rate. If intervals do not overlap, flag a discontinuity, fail strict reads, and require a controlled rebase. Applications see monotonic time, and audit data records the gap.

### Leap seconds

Choose one published, versioned smear function across the fleet. Authorities express UTC according to that policy during the smear window, and responses include `leap_policy_version`. Agents refuse to mix samples from incompatible versions. A staged rollout verifies that all authorities and host agents understand version 42 before it becomes active.

### Reliability and observability

Metrics:

- holdover age by hardware class
- predicted time until each strict SLO is breached
- epsilon growth slope
- model discontinuity count
- agents on stale leap or membership versions
- recovered offset versus predicted interval

The most revealing validation is after recovery: was the fresh reference inside the interval we had advertised during holdover? Any miss is a safety incident and forces wider drift models.

### Tradeoff

Per-device calibration improves availability but risks overfitting recent benign behavior. A minimum drift floor by hardware class and regular fault injection prevent the learned model from becoming overconfident.

### What to say aloud

> “Holdover is a lease on accuracy, not a permanent cache entry. Its uncertainty grows with elapsed time and drift. I can quantify when a 2 ms caller must fail while allowing less sensitive callers to continue with an explicit degraded interval.”

## Deep dive 3: prevent retry storms and make the fleet operable

### Where the baseline breaks

At 500,000 hosts, an authority restart or network flap can synchronize retries. If every agent immediately probes three servers, healthy authorities may be overwhelmed just when they are recovering. Telemetry can also overload the event stream, and a control-plane outage must not invalidate an otherwise safe local model.

### Plausible approaches

| Approach | Benefit | Cost |
|---|---|---|
| Fixed synchronized interval | easy to reason about | thundering herd |
| Random interval only | spreads average load | unstable and hard to reproduce |
| Stable per-host jitter + exponential backoff | spreads load predictably | slightly slower recovery for some hosts |
| Push every new model to all hosts | rapid updates | 500,000 persistent fan-out connections and correlated updates |
| Hierarchical relays | lower authority load | adds another trust and failure layer |

### Selection

Use pull-based probing with stable jitter, adaptive intervals, and explicit authority load shedding. Add regional relay tiers only if direct authority capacity or network topology requires them.

An agent derives jitter from `hash(host_id, authority_id, day)` so the distribution is stable but rotates over time. On failures it uses exponential backoff with full jitter. Authorities return load hints and may shed best-effort extra samples while preserving a minimum cadence for diverse clients.

Agents synchronize faster when:

- drift is uncertain
- temperature changes rapidly
- a model is near its precision threshold
- the host recently booted

They synchronize slower when a long history shows stable drift and authorities are overloaded. The lower frequency is capped so observability and fault detection remain timely.

### Queue and storage design

The telemetry event stream is partitioned and durable, but it is not infinitely reliable by wishing:

- producers batch and compress summaries
- authority health transitions get a higher-priority topic than routine samples
- consumers checkpoint offsets and are idempotent by `event_id`
- poison events go to a dead-letter topic with schema version and error reason
- lag causes dashboards to become stale, not serving to stop
- object storage retains raw compressed samples for incident reconstruction

The strongly consistent control-plane database holds only small metadata:

```text
LeapPolicy(version PK, effective_at, smear_start, smear_end, function, signatures)
AuthorityMembership(region, epoch, authority_id, zone, public_key, state)
HealthDecision(region, epoch, object_id, action, evidence_digest, approvals)
```

Reads are cached locally as signed snapshots. A control-plane partition therefore freezes the last valid membership and policy; it does not make all time reads depend on a remote SQL database. Expiring snapshots prevent indefinite use.

### Overload behavior

Priority order:

1. maintain existing signed models and local reads
2. serve minimum synchronization probes
3. serve bootstrapping hosts
4. publish health transitions
5. accept routine telemetry
6. accept diagnostic high-frequency samples

Bootstrapping deserves special handling because a new host has no calibrated model. Reserve authority capacity, require multiple authority samples, and keep strict reads unavailable until the initial uncertainty is proven.

### Regional and zone failures

- **Authority process failure:** clients choose another authority from the signed set.
- **Zone failure:** policies require support from surviving zones; capacity planning keeps each region below 50% authority utilization in normal operation.
- **Whole-region isolation:** in-region authorities enter holdover; hosts continue to use them while epsilon grows.
- **Region destruction:** workloads fail over to another region and bootstrap from that region’s local authorities. A model is never copied across a host boot identity.
- **Control-plane outage:** signed snapshots remain valid until their explicit expiry; emergency changes wait or use a separately tested break-glass signing path.

### SLOs and alerts

Use SLOs that describe trust, not only uptime:

- fraction of strict reads meeting requested epsilon
- p50/p99/p99.99 epsilon by region and hardware class
- percentage of hosts with three-zone authority coverage
- false-bound rate discovered by independent validation
- authority sample success and delay distribution
- time to detect and quarantine a faulty source
- telemetry consumer lag and audit-pipeline freshness

Page immediately on evidence that true reference time fell outside an advertised interval. Ticket or shed load for ordinary telemetry lag. These are not equivalent severities.

### What to say aloud

> “The local model removes read traffic, but synchronization is still a fleet-scale fan-out problem. Stable jitter, adaptive cadence, and reserved bootstrap capacity prevent synchronized recovery from becoming an outage. The telemetry queue is deliberately off the serving path.”

---

# 7. Final design

## Concise final architecture

- Deploy diverse physical time sources and nine regional authorities across three zones per region.
- Use quorum-supported interval selection rather than averaging scalar timestamps.
- Store membership, public keys, health decisions, and leap policies in a small strongly consistent control plane; distribute them as signed, expiring snapshots.
- Run a host time agent on every physical host. It probes multiple authorities, bounds network delay, estimates offset and drift, and atomically publishes a `HostTimeModel`.
- Serve application `now()` calls from shared memory using the host monotonic clock. Return `[earliest, latest]`, epsilon, health, holdover age, and model epochs.
- Slew small corrections, never step time backward, and fail strict reads when the requested precision cannot be proved.
- During isolation, extrapolate in holdover while uncertainty grows from conservative drift bounds.
- Stream measurement summaries and state transitions asynchronously for anomaly detection, quarantine, auditing, and capacity management.

## Requirements check

| Requirement | Design response |
|---|---|
| Trusted current time | interval API backed by a signed, validated local time model |
| Host synchronization | multi-authority background probes plus offset/drift estimation |
| Fault isolation and explanation | diverse quorum, quarantine epochs, immutable evidence-backed audit events |
| `epsilon <= 2 ms` healthy target | regional authorities, low-delay in-region probes, calibrated drift, continuous validation |
| p99 local read below 50 μs | shared-memory model and monotonic-counter arithmetic; no RPC |
| 20M reads/s | per-host replication of the serving model |
| Best-effort 99.999% availability | local reads and bounded holdover |
| Safety for strict callers | maximum-epsilon check and fail-closed behavior |
| Monotonic reads | slew, publication floor, and boot-scoped model epochs |
| Zone/source failure tolerance | authorities and source diversity across zones and source classes |

## Final 60-second answer to say aloud

> “I designed a hierarchy that moves trust close to the caller. Diverse physical sources feed regional authorities; hosts sample several authorities and build a local mapping from monotonic time to UTC. Applications read that model from shared memory, so 20 million reads per second do not become network traffic. Every result is an interval with a model epoch and health status. During a partition, holdover uncertainty grows according to conservative oscillator drift; strict callers fail when their requested epsilon can no longer be proven. Quorum-supported interval selection isolates one bad source, signed control-plane epochs prevent unauthorized membership or leap changes, and asynchronous telemetry provides detection and audit without entering the serving path.”

---

## Realistic interviewer follow-up questions and strong sample answers

### 1. Why is a median not sufficient?

**Strong answer:** “A median can reject scalar outliers, but our observations have different uncertainty widths due to source quality and network delay. Treating them as intervals preserves what each observation can actually prove. I also need source independence rules; five correlated GNSS receivers should not outvote an independent oscillator merely because five values share the same wrong median.”

### 2. Does signing a timestamp make it accurate?

**Strong answer:** “No. A signature proves which authority produced the statement and protects integrity and replay fields. Accuracy comes from measurement, calibration, diverse evidence, delay bounds, and conservative drift. A signed wrong timestamp is still wrong.”

### 3. Why not make one global consensus cluster assign timestamps?

**Strong answer:** “It would add WAN latency, cap throughput, and still would not prove physical UTC. Consensus can provide a logical total order, which is useful for some databases, but this prompt asks for physical time. Regional measurement plus explicit uncertainty scales better; applications that need total order should add consensus or logical clocks.”

### 4. Can two hosts return overlapping intervals?

**Strong answer:** “Yes, and that is expected. Overlap means the service cannot prove their physical-time order. A caller must not break the tie using interval midpoints. It can wait until intervals no longer overlap, use commit-wait, or use a logical/consensus order.”

### 5. How would a database use this without violating serializability?

**Strong answer:** “Trusted time alone does not give serializability. The database still needs consensus, concurrency control, and conflict handling. Time can choose externally meaningful commit timestamps. Before acknowledging commit `T`, it waits until the local earliest possible current time exceeds `T`; the database protocol must also ensure later transactions respect that timestamp.”

### 6. How do you handle a host suspension or VM migration?

**Strong answer:** “The physical host agent owns the authoritative model. A VM-facing virtual clock gets a migration epoch and is invalidated across suspend/resume or host migration until continuity is re-established. Monotonic counters that pause or change basis cannot reuse the old linear mapping. Strict calls fail during rebootstrap.”

### 7. What if network delay is asymmetric?

**Strong answer:** “A round-trip observation cannot know exact one-way delay without additional assumptions. I bound the offset using the interval consistent with the full round trip, so asymmetry widens uncertainty rather than silently biasing the midpoint. I filter high-delay paths and deploy authorities close to hosts, but I do not claim symmetry as a safety fact.”

### 8. Why use an event stream for measurements?

**Strong answer:** “Measurements are append-heavy, partitionable, and consumed by multiple independent functions: anomaly detection, dashboards, audit enrichment, and offline calibration. A durable stream decouples producers and supports replay. It remains off the read path, so consumer lag degrades observability rather than time availability.”

### 9. How would you test the safety property?

**Strong answer:** “Use independent calibrated references and verify they fall within every advertised interval. Inject source jumps, slow drift, GNSS loss, asymmetric delay, packet reordering, host temperature changes, control-plane staleness, zone loss, and long holdover. The key assertion is coverage, not just small average error. Any reference outside the interval is a high-severity failure.”

### 10. What happens if the wall clock must be corrected backward?

**Strong answer:** “I do not step the application-visible clock backward. If the corrected interval overlaps the current model, I slow the rate and slew toward it. If it does not overlap, I enter discontinuity state, fail strict calls, publish a new epoch, and rebase under controlled policy. Audit records tell consumers that continuity was lost.”

### 11. How do you choose the holdover expiry?

**Strong answer:** “It is derived from the caller’s precision target and the model’s uncertainty-growth function, then capped by a policy maximum. For a base 1.5 ms epsilon and 20 ppm drift, a 2 ms strict target expires in roughly 25 seconds before extra margins. Best-effort consumers may continue much longer with a larger bound.”

### 12. What would you change for a public internet time API?

**Strong answer:** “I would add edge termination, abuse protection, public-key distribution, client diversity, and much wider network-delay assumptions. Browser and mobile clients cannot trust local monotonic behavior or network symmetry as strongly. The current local shared-memory path and workload identity assumptions are specific to managed cloud hosts.”

### 13. How do you prevent a bad control-plane update?

**Strong answer:** “Use version preconditions, schema validation, multi-party approval for leap and membership changes, staged regional rollout, signed immutable versions, automatic rollback before effective time, and break-glass keys stored separately. The data plane activates only compatible, correctly signed versions and reports adoption before cutover.”

### 14. Would you use PTP or NTP?

**Strong answer:** “That is a deployment choice below the architectural contract. PTP with hardware timestamping can provide tighter datacenter bounds, while NTP-style exchanges are easier to deploy broadly. I would support a measurement adapter for either, but normalize both into authenticated intervals with known error budgets. I would choose based on the 2 ms SLO, network hardware, and operational cost rather than name-dropping a protocol.”

### 15. What is the biggest hidden risk?

**Strong answer:** “Correlated failure masquerading as independent agreement—shared antenna, firmware, power, network, or leap configuration. Capacity redundancy is not trust diversity. I would model failure domains explicitly in quorum policy and regularly test common-mode faults.”

---

## Common pitfalls

1. **Returning a scalar timestamp with no uncertainty.** This hides the central distributed-systems problem.
2. **Confusing physical time with a global sequence number.** Logical clocks and consensus solve different problems.
3. **Putting an RPC on every `now()` call.** The scale and latency requirements immediately rule this out.
4. **Averaging sources.** Averages are easily pulled by a bad source and ignore evidence intervals.
5. **Counting correlated sources as independent.** Redundancy must span actual failure domains.
6. **Freezing uncertainty during an outage.** Holdover accuracy decays with oscillator drift.
7. **Making telemetry a serving dependency.** Dashboards may lag without invalidating a safe local model.
8. **Stepping time backward.** Slew corrections or expose a discontinuity epoch.
9. **Treating signatures as proof of accuracy.** They prove origin and integrity, not truth.
10. **Claiming the system alone gives serializable transactions.** Databases still need concurrency control and consensus.
11. **Ignoring bootstrap.** A newly booted host has no valid drift model and must fail strict reads until calibrated.
12. **Using tiny average error as the only metric.** Safety depends on interval coverage, including tail and injected-failure cases.

---

## Interview pacing versus this walkthrough

In a 40–45 minute interview:

- Spend about 5 minutes on requirements and the interval contract.
- Spend about 2 minutes naming entities.
- Spend about 5 minutes on the local API, synchronization RPC, and identity.
- Spend 10–15 minutes building source → authority → host agent → local-reader flow.
- Use the final 10–15 minutes for two deep dives: bad-source isolation and holdover. Bring in fleet-scale retry control if the interviewer asks about operations.

Do not try to say every paragraph above. The educational version is longer so you can understand and defend the choices. In the interview, keep returning to three anchors: **honest uncertainty, local reads, and diverse evidence**.

---

## Public references

- [Hello Interview — System Design Delivery Framework](https://www.hellointerview.com/learn/system-design/in-a-hurry/delivery)
- [Hello Interview — Core Concepts Quick Reference](https://www.hellointerview.com/learn/system-design/in-a-hurry/core-concepts/quick-reference)
- [RFC 5905 — Network Time Protocol Version 4](https://www.rfc-editor.org/rfc/rfc5905)
- [Google Research — Spanner: Google’s Globally-Distributed Database](https://research.google/pubs/spanner-googles-globally-distributed-database/)
- [NIST — Introduction to UTC and Time Dissemination](https://www.nist.gov/pml/time-and-frequency-division/popular-links/time-frequency-z)

