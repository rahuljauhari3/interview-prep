# Design a Global Service Discovery and Health-Checking Platform

**Difficulty:** Senior / hard  
**Primary themes:** control plane versus data plane, leases, health detection, caching, consistency, multi-region reliability, load shedding, and observability  
**Interview time budget:** about 40–45 minutes  
**Educational walkthrough:** intentionally more detailed than what should be spoken during the interview

---

## Interviewer prompt

> Design a global service-discovery platform for a company running tens of thousands of services across multiple regions and availability zones. Service instances should register themselves, advertise metadata such as zone and protocol, renew their presence, and be removed when unhealthy. Clients should discover healthy endpoints with low latency and continue operating through control-plane failures. The system must avoid routing large amounts of traffic to stale or unhealthy instances.

This is not merely a key-value store. The core difficulty is deciding what “healthy” means, distributing rapidly changing membership without overwhelming clients, and choosing safe behavior when different parts of the system disagree.

## Targeted clarifying questions with assumed interviewer answers

**Candidate:** Who are the clients—human users, application processes, sidecars, or load balancers?

**Interviewer:** Primarily application-side libraries, service-mesh sidecars, and regional load balancers. Humans use an administrative API for debugging.

**Candidate:** Do instances explicitly register, or should the platform discover them from an orchestrator?

**Interviewer:** Support explicit registration and an adapter that watches orchestrators. Treat both as producers of the same desired registration state.

**Candidate:** What should discovery return?

**Interviewer:** Healthy endpoints plus metadata: region, zone, protocol, port, version, weight, and optional shard labels. Clients usually prefer local-zone endpoints, then local-region endpoints.

**Candidate:** Is DNS enough, or do clients need a richer API?

**Interviewer:** Provide an xDS-like streaming API or long-poll API for rich metadata, and an optional DNS compatibility layer. DNS is not the authoritative interface.

**Candidate:** What failure signals exist?

**Interviewer:** Instances renew a lease, regional probes perform active health checks, and clients may submit passive observations such as connection failures. Avoid letting one faulty client evict an instance globally.

**Candidate:** What scale should I use?

**Interviewer:** Assume 50,000 logical services, 10 million registered instances at peak, 5 million discovery clients, 2 million registration or renewal operations per second globally, and up to 20 million health observations per second. A regional evacuation may change one million endpoints within a minute.

**Candidate:** What are the latency and freshness expectations?

**Interviewer:** Cached reads should be sub-10 ms. Under normal conditions, 99.9% of membership changes should reach subscribed clients within five seconds. A definitively failed instance should stop receiving new traffic within ten seconds, while false-positive eviction must remain rare.

**Candidate:** Is global ordering required?

**Interviewer:** No. Preserve monotonic versioning per service and region. Clients must never roll back to an older snapshot, but independent services can evolve concurrently.

**Candidate:** What happens during a control-plane partition?

**Interviewer:** Existing clients should continue using a bounded-stale last-known-good configuration. New registrations may be restricted to the affected region. Prefer availability for discovery reads, but prevent split-brain writers from corrupting ownership.

**Candidate:** Are endpoint removals and additions equally urgent?

**Interviewer:** No. Removals caused by confirmed failure are urgent. Additions may propagate more conservatively so a new instance can warm up before receiving full traffic.

**Candidate:** What is out of scope?

**Interviewer:** Implementing the service mesh’s request proxy, certificate issuance, general-purpose configuration storage, and application-level load-balancing algorithms beyond publishing weights and locality metadata.

## How to frame the answer

This walkthrough uses the public [Hello Interview system-design delivery framework](https://www.hellointerview.com/learn/system-design/in-a-hurry/delivery): establish functional and non-functional requirements, identify core entities, define the interface, build a complete baseline one operation at a time, and then harden it through targeted deep dives. Hello Interview recommends introducing detailed fields alongside the components that need them and saving premature optimization for deep dives. The problem, dialogue, calculations, architecture, and tradeoffs below are original.

**What I would say aloud:**

> “I want to clarify the health and staleness contract first because discovery is useful only if clients know how much to trust it. I’ll separate the write-heavy control plane from the read-critical serving plane, build registration and watch flows end to end, and then deep-dive into failure detection, update fan-out, and regional partitions.”

---

# 1. Requirements (~5 minutes)

## 1.1 Core functional requirements

Prioritize three:

1. **Register and renew service instances.** An authenticated workload or orchestrator adapter creates a registration with locality, protocol, version, and routing metadata, then renews a bounded lease.
2. **Discover healthy endpoints.** A client fetches or subscribes to the endpoint set for a service and receives monotonic updates, weights, locality, and health state.
3. **Detect failures and safely update membership.** The platform combines lease expiry, active probes, and aggregated passive observations to remove or degrade unhealthy endpoints while limiting false positives.

Administrative debugging—listing endpoint evidence, forcing a drain, and viewing propagation state—is useful but secondary.

Out of scope:

- proxying application requests
- issuing workload certificates
- arbitrary service configuration
- autoscaling workloads
- enforcing application authorization
- guaranteeing that an endpoint marked healthy will succeed every request

## 1.2 Quantified non-functional requirements

| Concern | Target |
|---|---:|
| Registration scale | 10M instances; 2M register/renew operations/s globally |
| Observation scale | up to 20M passive health observations/s |
| Discovery latency | local cached lookup p99 under 10 ms |
| Propagation | 99.9% of normal membership changes visible within 5 s |
| Failure removal | confirmed failures stop receiving new traffic within 10 s |
| Availability | serving plane 99.999%; regional control plane 99.99% |
| Durability | committed registrations survive host/AZ loss; metadata recovery point near zero |
| False eviction | below 0.01% of healthy instances per day |
| Regional event | absorb 1M endpoint changes/min without global collapse |

Security and tenancy:

- Workload identity determines which service and namespace an instance may register.
- Clients may discover only authorized services.
- Registration metadata is bounded and schema-validated.
- All control-plane mutations are audited.
- A compromised client cannot directly mark an endpoint globally unhealthy.

## 1.3 Consistency and availability contract

Write this explicitly in the interview:

- **Registration ownership:** a service instance has one home region and one current lease epoch. Mutations within that region are linearizable for the instance key.
- **Discovery reads:** eventually consistent and locality-aware. Clients receive monotonic per-service versions and never accept a version lower than one already applied.
- **Removal semantics:** lease expiry alone moves an endpoint through `SUSPECT` before `UNHEALTHY` unless failure evidence is definitive. Confirmed process deregistration may remove immediately.
- **Availability during partition:** clients keep a last-known-good endpoint set until a bounded stale deadline. If every endpoint is stale, policy decides whether to fail closed or attempt stale endpoints; critical services configure this explicitly.
- **No global total order:** each service-region membership stream has an ordered version. A global view is the merge of independently versioned regional streams.
- **Control-plane acknowledgement:** a successful registration response means the registration and lease epoch are committed to a regional quorum, not that every client has applied the update.

The system is therefore strongly consistent for ownership and conditional mutation, eventually consistent for distribution, and highly available for reads.

**What I would say aloud:**

> “I’m not promising instantaneous global membership. The durable contract is linearizable ownership per instance in its home region, while discovery is monotonic and eventually consistent. Clients can serve bounded-stale last-known-good data during a control-plane outage.”

## 1.4 Scale estimates that change design decisions

### Lease-renewal pressure

If 10 million instances renew every 15 seconds:

\[
\frac{10{,}000{,}000}{15} \approx 667{,}000\ renewals/s
\]

The interviewer gave a 2 million operations/s peak, so a relational primary receiving one row update per renewal is not viable. Renewals also should not rewrite large service-membership snapshots. We need partitioned lease storage and a compact renewal path.

If each renewal causes a client-visible update, five million clients would be flooded even though nothing meaningful changed. Therefore **lease renewal is not a membership event**. Only state transitions or routing-metadata changes enter the distribution stream.

### Watch fan-out

Assume each client subscribes to 30 services:

\[
5{,}000{,}000 \times 30 = 150{,}000{,}000\ subscriptions
\]

Directly maintaining every subscription at a central cluster is risky. Place regional fan-out gateways near clients and aggregate subscriptions: one upstream watch per `(gateway shard, service)` can serve many downstream clients.

### Regional evacuation

One million endpoint changes in one minute is:

\[
\frac{1{,}000{,}000}{60} \approx 16{,}700\ membership changes/s
\]

If 100,000 clients watch affected services and every change is a full 20,000-endpoint snapshot, network amplification becomes catastrophic. Updates must be coalesced, delta-encoded, compressed, and protected by a snapshot fallback.

### Active-probe budget

Probing all 10 million instances every five seconds means:

\[
2{,}000{,}000\ probes/s
\]

At even 1 KB of request/response overhead, that is roughly 2 GB/s before transport overhead. It is possible globally but expensive. We should shard probes regionally, use protocol-specific lightweight checks, and adapt frequency based on stability and risk rather than probing every endpoint equally forever.

**What I would say aloud:**

> “The most important calculation is that 15-second leases already create roughly 667,000 renewals per second. Renewals cannot become discovery updates. The other key number is 150 million logical subscriptions, which motivates regional watch aggregation instead of a single global fan-out tier.”

---

# 2. Core entities (~2 minutes)

Start with nouns rather than a full schema:

- **Service** — a discoverable logical name and namespace.
- **ServiceInstance** — one routable process or pod with address, port, locality, version, and labels.
- **Lease** — renewable proof that the instance or its controller still owns the registration.
- **HealthEvidence** — active-probe, passive-client, orchestrator, or operator evidence.
- **EndpointState** — the derived routing state: warming, healthy, degraded, draining, suspect, or unhealthy.
- **MembershipVersion** — monotonically increasing version for a service-region endpoint set.
- **Subscription** — a client’s watch for a service, including locality and filtering constraints.
- **DrainPolicy** — optional graceful removal deadline and weight ramp.

Relationships:

- A service has many instances.
- An instance has one current lease but many historical lease epochs.
- Health evidence feeds the derived endpoint state.
- A membership version contains changes for one service and region.
- Many downstream subscriptions may share one upstream regional watch.

**What I would say aloud:**

> “I separate raw health evidence from derived endpoint state. That keeps one noisy signal from directly changing routing and lets us explain why an instance was marked unhealthy.”

---

# 3. API and system interface (~5 minutes)

Identity comes from authenticated workload credentials. A caller cannot choose an arbitrary owner namespace in the body.

## 3.1 Register an instance

```http
PUT /v1/services/payments/instances/10.42.7.19:8443
Authorization: Bearer <workload-identity-token>
If-Match-Lease-Epoch: 41
Content-Type: application/json

{
  "protocol": "grpc",
  "region": "us-east-1",
  "zone": "us-east-1b",
  "version": "2026.12.20-3",
  "weight": 25,
  "labels": {
    "shard": "payments-07",
    "capability": "refunds-v2"
  },
  "health_check": {
    "type": "grpc_health",
    "interval_seconds": 10,
    "timeout_ms": 800
  }
}
```

```http
200 OK

{
  "instance_id": "ins_01JH...",
  "lease_id": "lea_01JH...",
  "lease_epoch": 42,
  "expires_at": "2026-12-20T05:00:20Z",
  "state": "warming"
}
```

The gateway derives namespace, service-registration permissions, and home region from the token. The conditional epoch prevents a stale process from overwriting a newer incarnation using the same address.

## 3.2 Renew a lease

```http
POST /v1/leases/lea_01JH.../renew
Authorization: Bearer <workload-identity-token>
Content-Type: application/json

{
  "lease_epoch": 42,
  "observed_instance_nonce": "boot-f4c91"
}
```

```json
{
  "lease_epoch": 42,
  "expires_at": "2026-12-20T05:00:35Z"
}
```

Renewals are idempotent within an epoch. A stale epoch gets `409 Conflict` and must not resurrect an old instance.

For efficiency, sidecars or node agents may use a bidirectional stream that batches renewals for many local instances. The logical semantics stay the same.

## 3.3 Discover a snapshot

```http
GET /v1/discovery/payments?region=us-east-1&zone=us-east-1b&protocol=grpc
Authorization: Bearer <client-workload-token>
If-None-Match: "use1-payments-v981274"
```

```json
{
  "service": "payments",
  "region": "us-east-1",
  "version": 981275,
  "generated_at": "2026-12-20T05:00:08.114Z",
  "stale_after": "2026-12-20T05:00:38.114Z",
  "endpoints": [
    {
      "instance_id": "ins_01JH...",
      "address": "10.42.7.19",
      "port": 8443,
      "zone": "us-east-1b",
      "protocol": "grpc",
      "version": "2026.12.20-3",
      "weight": 25,
      "health": "healthy"
    }
  ]
}
```

`ETag` supports cheap polling and cache validation. The response includes a stale deadline so the client knows the contract rather than guessing.

## 3.4 Subscribe to changes

An xDS-like bidirectional stream is appropriate for sidecars:

```text
Client → Gateway
WatchRequest {
  service: "payments",
  locality: { region: "us-east-1", zone: "us-east-1b" },
  last_applied_version: 981275,
  supported_features: ["delta_v1", "zstd"]
}

Gateway → Client
MembershipDelta {
  service: "payments",
  base_version: 981275,
  version: 981279,
  added: [...],
  updated: [...],
  removed_instance_ids: [...],
  checksum: "sha256:...",
  stale_after: "..."
}

Client → Gateway
Ack { service: "payments", version: 981279 }
```

If the client’s base version is unavailable or its checksum diverges, the gateway sends a complete snapshot. ACKs provide propagation telemetry; they are not required to commit membership.

## 3.5 Submit passive health evidence

```http
POST /v1/health-observations:batch
Authorization: Bearer <sidecar-identity-token>
Content-Type: application/json

{
  "observations": [
    {
      "instance_id": "ins_01JH...",
      "window_start": "2026-12-20T05:00:00Z",
      "requests": 120,
      "connect_failures": 97,
      "timeouts": 8,
      "source_zone": "us-east-1a"
    }
  ]
}
```

Observations are aggregated and rate-limited. They are evidence, not direct eviction commands.

## 3.6 Drain an instance

```http
POST /v1/services/payments/instances/ins_01JH.../drain
Authorization: Bearer <operator-or-orchestrator-token>
Idempotency-Key: deploy-771-pod-19

{
  "deadline": "2026-12-20T05:02:00Z",
  "weight_ramp_seconds": 30,
  "reason": "rolling_deployment"
}
```

The endpoint weight falls to zero before removal, allowing existing requests or connections to finish.

**What I would say aloud:**

> “Snapshot GET is the recovery path, while a versioned delta stream is the steady-state path. Each delta names its base version, so a client cannot silently apply it to the wrong state. Lease epochs fence stale registrations.”

---

# 4. Optional data flow

This is a control-plane pipeline, so show both registration and read distribution.

```mermaid
sequenceDiagram
    participant I as Instance Agent
    participant R as Registration API
    participant Q as Regional Quorum Store
    participant H as Health Evaluator
    participant M as Membership Log
    participant G as Regional Watch Gateway
    participant C as Client Sidecar

    I->>R: Register + renew lease
    R->>Q: Conditional write with epoch
    Q-->>R: Quorum committed
    R-->>I: Lease + expiry
    Q->>H: Registration and lease events
    H->>M: Publish derived membership change
    M->>G: Ordered service-region delta
    G->>C: Coalesced versioned update
    C-->>G: ACK applied version
```

Renewals update lease liveness but produce no membership delta unless state changes. That separation is essential to keep the distribution plane stable.

---

# 5. High-level design (~10–15 minutes)

## 5.1 Compact architecture

```mermaid
flowchart TD
    A["Instances and orchestrator adapters"] --> B["Regional registration API"]
    B --> C[("Partitioned lease + registration store")]
    C --> D["Health evaluators"]
    E["Regional active probers"] --> D
    F["Passive observation stream"] --> D
    D --> G[("Versioned membership log")]
    G --> H["Regional materializers + snapshot cache"]
    H --> I["Watch / DNS gateways"]
    I --> J["Client-side caches and sidecars"]
```

The write-heavy **control plane** owns registrations, leases, health derivation, and membership versions. The **serving plane** materializes snapshots and distributes them through regional gateways. Existing clients do not query the quorum store on every application request.

## 5.2 Operation 1: register an instance

1. The instance agent authenticates using workload identity.
2. The gateway authorizes the service namespace and chooses the tenant/service home region.
3. Registration Service validates address scope, protocol, locality, labels, and health-check policy.
4. It conditionally creates or replaces the registration using an incarnation nonce and lease epoch.
5. The regional store replicates across three availability zones and commits on quorum.
6. The initial state is `WARMING`, with weight zero or a small canary weight.
7. Health Evaluator waits for sufficient positive evidence, then transitions it to `HEALTHY` and emits a membership event.

Relevant fields appear here:

```text
ServiceInstance {
  service_key,
  instance_id,
  address,
  port,
  protocol,
  region,
  zone,
  version,
  labels,
  desired_weight,
  incarnation_nonce,
  lease_epoch,
  state,
  state_version,
  registered_at
}

Lease {
  instance_id,
  lease_epoch,
  expires_at,
  last_renewed_at,
  owner_identity_hash
}
```

Partition the store by hash of `(service_key, instance_id)`, but maintain a service-to-instance materialized index for membership evaluation. Large services may receive dedicated virtual shards.

Why not publish the instance immediately at full weight? Registration proves identity, not readiness. The process may still be loading models, warming JIT caches, or establishing database pools.

## 5.3 Operation 2: renew leases efficiently

A node agent maintains a persistent stream and batches renewals for local instances. The server checks:

- identity matches registration owner or authorized orchestrator
- lease epoch equals current epoch
- renewal arrives before a permitted grace deadline
- instance is not administratively tombstoned

The store updates only compact lease fields. Bucket leases by expiry time so sweepers do not scan all 10 million instances:

```text
ExpiryBucketKey = (region, expiry_second, shard)
Value = [instance_id, lease_epoch]
```

A sweeper processes due buckets. Before marking an instance suspect, it rereads current lease epoch and expiry because an old bucket entry may remain after a renewal. Stale bucket entries become harmless no-ops.

This is cheaper than maintaining one globally sorted expiry index under hundreds of thousands of updates per second.

## 5.4 Operation 3: derive health state

The Health Evaluator consumes four evidence streams:

1. lease events
2. active probe results
3. passive client aggregates
4. orchestrator or operator signals

It maintains a small state machine per instance:

```mermaid
stateDiagram-v2
    [*] --> WARMING
    WARMING --> HEALTHY: readiness threshold
    HEALTHY --> DEGRADED: partial failure evidence
    HEALTHY --> SUSPECT: lease/probe threshold
    DEGRADED --> HEALTHY: recovery threshold
    DEGRADED --> SUSPECT: stronger evidence
    SUSPECT --> HEALTHY: recovery evidence
    SUSPECT --> UNHEALTHY: confirmation threshold
    HEALTHY --> DRAINING: graceful removal
    DRAINING --> UNHEALTHY: deadline or zero traffic
    UNHEALTHY --> [*]
```

Use hysteresis: the threshold to become unhealthy is different from the threshold to become healthy again. This prevents rapid flapping near a boundary.

On every state-changing decision, write:

```text
EndpointStateChange {
  instance_id,
  prior_state,
  new_state,
  state_version,
  decision_time,
  evidence_summary,
  evaluator_epoch,
  reason_code
}
```

Conditional writes ensure an old evaluator cannot overwrite a newer state. `evaluator_epoch` acts as a fencing token after shard leadership changes.

## 5.5 Operation 4: publish versioned membership

When routing-relevant state changes, Membership Publisher appends an event to a partitioned log keyed by `(service_key, region)`:

```text
MembershipChange {
  service_key,
  region,
  service_version,
  instance_id,
  operation: ADD | UPDATE | REMOVE,
  routing_fields,
  reason,
  created_at
}
```

The publisher obtains the next service-region version through the authoritative shard. Only state transitions and metadata changes increment it; lease renewals do not.

Materializers consume the log and maintain:

- latest full snapshot in a distributed regional cache
- recent deltas by version
- snapshot checksum
- last materialized log offset

Periodically create compact snapshots and truncate old deltas after all gateways have enough recovery coverage. Object storage retains longer checkpoints for disaster recovery.

## 5.6 Operation 5: discover and watch endpoints

Client startup:

1. Sidecar reads a local disk checkpoint if available.
2. It opens a stream to a nearby Watch Gateway.
3. Gateway authorizes the client and registers its service subscriptions.
4. For each service, it sends either deltas from the client’s last version or a full snapshot.
5. Client verifies base version and checksum, atomically swaps its in-memory endpoint set, persists a checkpoint asynchronously, and ACKs.
6. Application lookups read the local in-process or sidecar cache in microseconds; no network call is required per request.

Gateway fields:

```text
SubscriptionState {
  client_id_hash,
  service_key,
  locality,
  last_sent_version,
  last_acked_version,
  connection_epoch,
  connected_gateway
}
```

Gateways are disposable. ACK state is mainly observability, not correctness. A reconnecting client includes its own last-applied version.

DNS compatibility:

- publish healthy IPs as A/AAAA or SRV records
- use short but nonzero TTLs
- accept that DNS lacks rich health evidence, weights, reliable deletion speed, and ACK telemetry
- keep the streaming API authoritative

## 5.7 Operation 6: graceful drain

On a rolling deployment:

1. Orchestrator requests `DRAINING` with a deadline.
2. Membership Publisher first reduces weight toward zero.
3. Clients stop selecting the endpoint for new requests while existing connections may finish.
4. At deadline, registration is removed and its epoch is tombstoned.
5. A later process at the same address must register with a newer incarnation and epoch.

This avoids treating planned deployment as a sudden health failure.

## 5.8 Baseline summary

The baseline is now complete:

- instances register with fenced leases
- renewals scale independently of membership distribution
- multiple evidence sources derive explainable health state
- service-region logs provide ordered membership versions
- regional gateways fan updates to client-side caches
- clients keep bounded-stale last-known-good state during failures

Now deepen the three hardest non-functional requirements.

---

# 6. Deep dives (~10–15 minutes)

## Deep dive 1: failure detection without mass false positives

### Where the baseline breaks

Failure detection is an inference problem. Missing two lease renewals might mean the instance died, but it might also mean:

- the registration service is overloaded
- one availability zone lost connectivity to the control plane
- the node agent paused
- clocks drifted
- a probe cluster is broken
- the endpoint is healthy for local callers but unreachable from one probe zone

Immediately evicting on one signal can create a larger outage than the original fault.

### Plausible approaches

| Approach | Strength | Weakness |
|---|---|---|
| Lease expiry only | Cheap and simple | Confuses control-plane reachability with serving health |
| Active probes only | Direct end-to-end signal | Expensive; probe failures can cause mass eviction |
| Passive observations only | Reflects real traffic | Sparse for idle services; correlated client bugs |
| Multi-signal evaluator | Better confidence and explainability | More state, tuning, and delayed decisions |

### Selection: multi-signal, scoped failure detection

Use a weighted evidence model with hard safety rules rather than one opaque machine-learning score.

Example policy:

- explicit authenticated deregistration → immediate drain/remove
- orchestrator reports pod terminated → immediate remove after fencing check
- lease expired + active probes fail from at least two zones → unhealthy
- lease expired but application probes succeed → keep healthy with control-plane warning
- passive failures from one client or zone → locally eject at clients, do not globally remove
- passive failures from many independent zones and probe failures → global unhealthy

### Local versus global ejection

Clients should implement short-lived local outlier ejection. If one sidecar sees repeated connection failures, it temporarily avoids that endpoint without waiting for the global control plane. Its evidence is reported in aggregate.

The control plane performs global removal only when evidence is sufficiently independent. This hierarchy improves response time while containing a faulty client’s blast radius.

### Phi-accrual intuition

For heartbeat timing, a phi-accrual detector estimates how surprising the current silence is relative to that instance’s historical renewal distribution. Instead of a fixed “three missed heartbeats,” it outputs suspicion that rises as silence becomes less likely.

Use it carefully:

- clamp minimum/maximum timeouts
- never let it be the only evidence for global eviction
- reset history across process incarnation changes
- monitor detector decisions by region and agent version

You do not need to derive the full statistical formula in an interview. Explain that it adapts to observed jitter better than a single fixed timeout.

### Health-check scheduling

Use adaptive probing:

- healthy, stable endpoints: lower frequency
- warming, suspect, or recently recovered: higher frequency
- critical services: stricter interval and multi-zone probes
- empty or preproduction services: relaxed budget

Add jitter so all endpoints do not probe on exact ten-second boundaries. Partition ownership by consistent hash and use leases to assign probe shards. A probe result includes prober epoch so stale probers cannot publish current evidence.

### Avoiding flaps

- minimum consecutive success/failure counts
- hysteresis between unhealthy and recovery thresholds
- minimum dwell time in recovered state before full weight
- gradual weight ramp after recovery
- flap counter that quarantines unstable instances

### Failure modes and observability

- **Probe fleet broken:** compare probe failure rate with client success and lease renewal; circuit-break the evidence source.
- **One zone isolated:** scope evidence to source zone; do not globally evict endpoints reachable elsewhere.
- **Renewal backlog:** alert on server-side processing lag, not just expired leases.
- **Clock issues:** store server receipt time and use monotonic timers locally; monitor time offset.

Metrics:

- false eviction rate and operator reversals
- time from real process death to client removal
- state-transition counts by reason
- fraction of decisions supported by independent zones
- flap rate and recovery ramp duration
- lease-renewal processing delay

**What I would say aloud:**

> “A missed heartbeat proves only that the heartbeat path failed. I combine lease, active, passive, and orchestrator evidence. Clients can eject locally within milliseconds, but global removal requires independent evidence so one bad probe fleet cannot evacuate healthy capacity.”

## Deep dive 2: update fan-out, cache correctness, and thundering herds

### Where the baseline breaks

Five million clients with 150 million logical subscriptions cannot all reconnect to a central store after a gateway or region failure. A million endpoint changes can also produce huge redundant deltas. Full snapshots are simple but expensive; deltas are efficient but fragile when clients miss versions.

### Plausible approaches

| Approach | Benefit | Problem |
|---|---|---|
| Poll full snapshots | Simple recovery | Wasteful and slow at scale |
| Push every raw change | Fresh | Excessive fan-out; reconnect storms |
| Delta stream + snapshot fallback | Efficient and recoverable | Requires version/checksum discipline |
| Peer-to-peer distribution | Can reduce central bandwidth | Hard security, debugging, and convergence |

### Selection: hierarchical delta fan-out

Use three levels:

1. Authoritative membership log per service-region.
2. Regional materializers and watch gateways that aggregate identical subscriptions.
3. Node-local sidecar or agent that serves many application processes.

Gateways coalesce changes for a short window—perhaps 100–500 ms normally—and send one delta from version `v` to `v+n`. Urgent removals can bypass or shorten coalescing; additions can wait for readiness and warm-up.

### Delta correctness

Each delta carries:

- base version
- target version
- added/updated/removed instance IDs
- checksum of the resulting canonical set
- stale deadline

Client rules:

1. Reject target version less than or equal to current unless it is an idempotent resend.
2. If base version differs from current, request a snapshot.
3. Apply to a copy, verify checksum, then atomically swap.
4. Keep the previous valid snapshot until the new one is verified.

This prevents a partial update from destroying the only usable configuration.

### Cache hierarchy

- client in-memory cache: authoritative for the application request path
- node-local persisted checkpoint: fast restart and last-known-good
- gateway memory/cache: hot service snapshots and recent deltas
- regional distributed snapshot cache: gateway recovery
- object storage checkpoints: disaster recovery, not request serving

Use soft TTL plus explicit invalidation. Membership versions, not wall-clock timestamps, determine ordering.

### Reconnect storms

When a gateway fleet restarts:

- clients use exponential backoff with full jitter
- gateways issue randomized retry hints
- DNS or anycast spreads clients across healthy gateways
- connection admission reserves capacity for critical services
- node agents multiplex many application subscriptions over one connection
- gateways send snapshot references or compressed snapshots rather than regenerating them per client

### Large services

A service with hundreds of thousands of endpoints cannot be shipped wholesale to every client. Options:

- return locality-filtered subsets
- publish stable endpoint shards and let clients subscribe to a deterministic subset
- insert regional load balancers as the discovered endpoints
- use rendezvous hashing for shard affinity

Select based on whether clients truly need endpoint-level visibility. For enormous fleets, discovery should often return regional load-balancer endpoints, not every pod.

### Slow consumers

Do not retain unbounded per-client deltas. Keep only latest pending state or a bounded queue. If a client falls behind:

1. discard intermediate updates
2. send a coalesced delta if the base remains available
3. otherwise force a fresh snapshot

The desired state matters more than replaying every intermediate membership event.

### Serving-plane isolation

Watch gateways never synchronously query the quorum registration store for each client. They serve materialized state. If health evaluation or registration is impaired, distribution of the last committed snapshot continues.

Metrics:

- propagation latency from committed state change to client ACK
- clients by last-applied version lag
- snapshot fallback rate
- checksum mismatch rate
- reconnect attempts and rejected connections
- bytes per logical membership change
- slow-consumer resets

**What I would say aloud:**

> “I use deltas for efficiency but snapshots for truth recovery. Every delta names its base and target versions and carries a checksum. Clients apply it off to the side and atomically swap only after validation, so a malformed or out-of-order update cannot erase the last-known-good set.”

## Deep dive 3: multi-region partitions and safe stale serving

### Where the baseline breaks

During a region or WAN partition, several goals conflict:

- clients need endpoints to keep serving traffic
- instance registrations and health may change locally
- global consumers may not see those changes
- two control planes could both believe they own the same service or instance
- stale endpoints may be worse than no endpoints for some applications

### Regional ownership model

Each instance registration belongs to one home region. The home region’s quorum store assigns the current `lease_epoch`. A global directory maps service regions to their authoritative control-plane epochs.

Membership is naturally regional:

```text
GlobalServiceView = merge(
  us-east-1@epoch_91/version_981279,
  us-west-2@epoch_44/version_771102,
  eu-west-1@epoch_38/version_661921
)
```

There is no need for a synchronous global transaction on every renewal.

### Partition behavior

**Regional control plane unavailable, serving plane alive:**

- clients continue last-known-good data
- gateways extend stale serving only within configured maximum
- local outlier detection avoids endpoints that actually fail
- new registrations may be buffered only if a durable regional quorum still exists

**WAN partition, regional quorum healthy:**

- region continues local registration and health decisions
- remote regions retain the last imported regional snapshot
- clients prefer their local region
- when connectivity returns, merge by authoritative regional epoch/version

**Loss of regional quorum:**

- do not create new lease epochs or authoritative mutations
- serving plane may continue bounded-stale reads
- failover requires promotion of an approved secondary with a higher control-plane epoch

### Fencing promotion

To promote a secondary:

1. global directory grants region epoch `92`, greater than old `91`
2. secondary accepts writes only with epoch `92`
3. membership events and leases include region epoch
4. consumers reject future events from epoch `91`

This is fencing: a monotonically increasing token prevents an isolated former leader from making accepted current writes after failover.

It cannot retract network requests already sent or instantly update every client. That residual bounded staleness is part of the contract.

### Per-service stale policy

One rule does not fit all:

- **fail-open:** use stale endpoints while locally ejecting failures; suitable when availability is paramount
- **fail-closed:** stop after the stale deadline; suitable for security-sensitive or singleton control services
- **fallback:** redirect to a designated regional load balancer or secondary service
- **degraded:** use only endpoints with recent local success evidence

Return stale metadata to the client so policy is explicit.

### Split-brain health evidence

Health can differ by source locality. Store reachability dimensions instead of one universal boolean where necessary:

```text
Reachability {
  destination_instance,
  source_region,
  source_zone,
  status,
  evidence_window,
  confidence
}
```

The published endpoint set for a client locality may exclude an endpoint unreachable from that locality while retaining it elsewhere. Avoid global removal for a path-specific network fault.

### Disaster recovery

- replicate registration metadata and membership logs to an approved secondary
- checkpoint materialized snapshots in object storage
- regularly restore into an isolated environment
- verify that replay reproduces snapshot checksums
- test promotion with stale old-region processes still running

Metrics and alerts:

- regional epoch conflicts
- consumers receiving stale-epoch events
- services beyond stale deadline
- percentage of traffic using stale discovery data
- cross-region import lag
- local versus global health disagreement
- failover recovery time and snapshot checksum divergence

**What I would say aloud:**

> “I avoid synchronous global consensus for every heartbeat. Each region owns its instances, publishes an epoch and monotonic service versions, and clients merge regional views. A promoted region gets a higher fencing epoch, while serving policy explicitly decides whether stale endpoints fail open or closed.”

---

# 7. Finish

## 7.1 Concise final design

The system separates a write-heavy regional control plane from a highly available serving plane.

Instances or orchestrator adapters register through authenticated regional APIs. A partitioned multi-AZ quorum store records instance metadata and fenced lease epochs. Compact renewals update lease state without generating discovery events. Expiry buckets make lease sweeping scalable.

Health evaluators combine lease status, multi-zone active probes, passive client aggregates, and orchestrator evidence. They use conditional state transitions, hysteresis, and evaluator fencing epochs. Only routing-relevant changes enter an ordered membership log partitioned by service and region.

Regional materializers build checksummed snapshots and recent versioned deltas. Watch gateways aggregate subscriptions and distribute coalesced updates to sidecars. Clients validate base/target versions, atomically swap endpoint sets, and retain bounded-stale last-known-good snapshots. Optional DNS provides compatibility but not the strongest freshness contract.

Regions own their local registrations and publish regional epochs. WAN partitions do not require global renewal consensus. Approved failover assigns a higher fencing epoch, and consumers reject events from obsolete owners. Per-service stale policies choose fail-open, fail-closed, or fallback behavior.

## 7.2 Requirements check

| Requirement | Design response |
|---|---|
| Register and renew 10M instances | Partitioned lease store, batched streams, expiry buckets |
| Discover healthy endpoints | Materialized snapshots, delta watches, local caches |
| Combine health evidence safely | Multi-signal evaluator, scoped observations, hysteresis |
| Sub-10 ms lookup | In-process/sidecar cache on application path |
| Five-second propagation | Ordered logs, regional materializers, push gateways |
| Avoid false mass eviction | Independent evidence, local ejection, probe-source circuit breakers |
| Survive control-plane outage | Bounded-stale last-known-good snapshots |
| Prevent stale writers | Lease, evaluator, and regional fencing epochs |
| Absorb regional evacuation | Delta coalescing, compression, hierarchical fan-out |
| Explain decisions | Immutable evidence summaries and reason-coded transitions |

## 7.3 Realistic interviewer follow-up questions with strong sample answers

### Follow-up 1: Why not just use DNS?

**Candidate:**

> “DNS is useful for compatibility, but TTL caching makes urgent removals unreliable, and basic records do not carry rich locality, health, version, drain, or shard metadata. It also lacks client ACKs and delta recovery. I’d expose DNS as a derived view while keeping a versioned watch API authoritative.”

### Follow-up 2: Why are lease renewals not written to the membership log?

**Candidate:**

> “A successful renewal normally changes no routing state. Publishing roughly 667,000 no-op renewals per second would overload fan-out and clients. Renewals remain in the lease subsystem; only transitions such as warming-to-healthy, metadata changes, degradation, drain, or removal create membership events.”

### Follow-up 3: What if an instance renews after the sweeper marked it suspect?

**Candidate:**

> “The sweeper rechecks the current lease epoch and expiry before transitioning state. A late but valid renewal can move the endpoint through the recovery threshold; an old epoch is rejected. Hysteresis and gradual weight ramp prevent immediate full traffic after a transient gap.”

### Follow-up 4: Can passive health reports be trusted?

**Candidate:**

> “Not individually. I authenticate sources, batch and rate-limit observations, aggregate by independent source locality and client version, and look for minimum sample sizes. One client can eject locally, but global removal requires corroboration from independent clients, probes, leases, or the orchestrator.”

### Follow-up 5: How do clients avoid applying deltas out of order?

**Candidate:**

> “Every delta has a base and target service-region version. The client applies it only when its current version equals the base, verifies the resulting checksum, and atomically swaps. A gap or mismatch triggers a complete snapshot. The client never rolls back to a lower version.”

### Follow-up 6: What if a service has one million endpoints?

**Candidate:**

> “Most clients should not receive all one million. I’d publish locality-filtered subsets, deterministic shards, or regional load-balancer endpoints. If endpoint-level affinity is required, rendezvous hashing can assign a stable subset per client. The API contract needs to clarify why the client needs full visibility.”

### Follow-up 7: How do you roll out a bad health policy safely?

**Candidate:**

> “Version the evaluator policy, shadow-evaluate it without changing routing, compare decisions and false-positive indicators, then canary by service or region. State-change records include policy version. A kill switch can freeze global evictions and fall back to lease plus orchestrator evidence.”

### Follow-up 8: Why use a quorum store for registrations?

**Candidate:**

> “Ownership and lease epochs need conditional, linearizable mutation; two live incarnations at the same identity are dangerous. Quorum replication also survives an AZ failure. Discovery distribution itself does not synchronously read that store, so the correctness cost stays off the application request path.”

### Follow-up 9: What happens when the watch gateway loses a client ACK?

**Candidate:**

> “The gateway may resend the same target version; applying it is idempotent. If connection state is lost, the reconnecting client reports its own last-applied version. ACK state improves propagation telemetry but is not the source of truth.”

### Follow-up 10: How do you secure registration?

**Candidate:**

> “Workload identity binds the caller to an allowed namespace and service. The server validates address ownership, locality claims, ports, label size, and orchestrator context. Lease renewal must match owner identity and epoch. Every mutation is audited, and a caller cannot register arbitrary public or internal addresses outside policy.”

### Follow-up 11: How would you test regional failover?

**Candidate:**

> “I’d simulate lost quorum while old writers stay alive, promote a secondary with a higher epoch, and verify that consumers reject old-epoch events. I’d also test WAN partitions, gateway restarts, delayed deltas, checksum mismatches, probe-fleet outages, and million-endpoint evacuations. Recovery tests should compare reconstructed snapshot checksums with the source.”

### Follow-up 12: What is the most important SLO?

**Candidate:**

> “End-to-end routing freshness, measured from an authoritative endpoint-state commit until subscribed clients ACK or observe the new version. Server CPU and log lag are supporting indicators. For failure handling I’d pair freshness with false-eviction rate, because achieving fast removal by ejecting healthy capacity is not success.”

## 7.4 Common pitfalls

1. **Writing every heartbeat into the discovery stream.** Liveness renewal is not a membership change.
2. **Using one health signal as truth.** A broken probe fleet can remove an entire region.
3. **Letting one client globally evict an endpoint.** Passive evidence needs aggregation and independence.
4. **No fencing epochs.** Stale agents, evaluators, or failed-over regions can overwrite newer owners.
5. **Serving discovery from the registration database.** Application availability becomes coupled to the control plane.
6. **Sending only deltas with no snapshot recovery.** A missed version leaves a client permanently divergent.
7. **Sending only full snapshots.** Large services and regional evacuations create bandwidth explosions.
8. **Ignoring slow consumers.** Per-client queues grow without bound; desired-state coalescing is safer.
9. **Treating health as globally binary.** Network reachability may differ by source zone or region.
10. **Using wall-clock timestamps for ordering.** Use monotonic service versions and epochs.
11. **No explicit stale policy.** Clients improvise dangerous fail-open or fail-closed behavior.
12. **Publishing new instances at full weight.** Registration does not prove readiness.
13. **Removing planned deployments as failures.** Graceful drains need weight reduction and deadlines.
14. **Relying on short DNS TTLs for urgent correctness.** Resolver caching behavior is outside full control.
15. **Monitoring only component health.** The real SLI is committed-change-to-client-application latency.

## 7.5 A polished 60-second closing statement

> “I designed service discovery as a regional control plane feeding a separately scalable serving plane. Instances register with workload identity and fenced leases; compact renewals do not generate client updates. A health evaluator combines lease, active, passive, and orchestrator evidence with hysteresis, then writes routing changes to ordered service-region membership logs. Materializers produce checksummed snapshots and deltas, and regional gateways aggregate watches to millions of sidecars. Clients validate version chains, atomically swap local endpoint sets, and continue from bounded-stale last-known-good data during outages. Regional ownership avoids synchronous global heartbeat consensus, while fencing epochs make failover safe. The central tradeoff is fast failure removal versus false eviction, so I measure both propagation latency and decision accuracy.”

---

## Framework reference

- Hello Interview, [System Design Delivery Framework](https://www.hellointerview.com/learn/system-design/in-a-hurry/delivery). Used for the staged structure and approximate interview time allocation only; the service-discovery prompt, dialogue, estimates, architecture, and explanations are original.
