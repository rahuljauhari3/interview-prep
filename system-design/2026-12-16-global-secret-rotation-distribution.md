# Design a Global Secret Rotation and Distribution Platform

**Difficulty:** Senior / Staff  
**Primary themes:** consistency, availability, encrypted caching, reliable queues, secret rotation, leases, multi-region failover, security boundaries, observability  
**Interview time budget:** 40–45 minutes  
**Educational walkthrough:** intentionally more detailed than what you would say during the interview

This walkthrough follows the public [Hello Interview delivery framework](https://www.hellointerview.com/learn/system-design/in-a-hurry/delivery): clarify requirements, name the core entities, define the interface, build the simplest complete design one operation at a time, and use deep dives to harden the load-bearing decisions. It also follows their guidance to begin with a complete functional design before adding caches, queues, and other complexity, and to introduce important data-model fields beside the components that need them. The prompt, dialogue, scale assumptions, design, and tradeoffs below are original.

---

## Interviewer prompt

> Design a global platform that stores application secrets and safely distributes them to workloads. A customer should be able to create a secret, allow selected workloads to read it, rotate it without downtime, and revoke it during an incident. The platform serves workloads in multiple regions and must continue operating through ordinary host, zone, and network failures.

Examples include database passwords, API tokens, signing credentials, and application configuration that must not appear in source code or container images.

## Targeted clarifying questions and assumed interviewer answers

### Product and actors

**Candidate:** Who writes secrets, and who reads them?

**Interviewer:** Human or automated administrators write them through a control-plane API. Application workloads read them through an authenticated local agent or SDK. Workloads do not supply a user ID in the request body; identity comes from authenticated workload credentials.

**Candidate:** Should the service generate arbitrary credentials, or only store values supplied by customers?

**Interviewer:** Support both customer-supplied opaque values and a rotation plugin that can generate and install database credentials. Focus on storage and distribution first; then deep-dive on rotation.

**Candidate:** Is reading a historical secret version allowed?

**Interviewer:** Administrators may inspect metadata for prior versions, but ordinary workloads receive only the active version or an explicitly permitted overlap version during rotation. Plaintext historical values are not exposed through the normal API.

### Consistency and failure behavior

**Candidate:** What must happen immediately after a normal update?

**Interviewer:** The writer should read the new version immediately. Other healthy regions should converge within 30 seconds. During a network partition, ordinary reads may temporarily return the last authorized version, but the response must expose freshness.

**Candidate:** Is emergency revocation different from normal rotation?

**Interviewer:** Yes. For a declared emergency revoke, stop issuing the revoked version globally within 60 seconds. If a region cannot prove that its policy and revocation state are fresh enough, it must fail closed for that secret instead of serving an old value.

**Candidate:** Can the service return an old cached secret when its control plane is unavailable?

**Interviewer:** For ordinary secrets, yes, within a customer-defined offline lease, such as five minutes. For high-sensitivity secrets, fail closed when freshness cannot be established.

### Scale and latency

**Candidate:** What scale should I design for?

**Interviewer:** Assume 100,000 tenants, 100 million secret versions retained, 10 million active workloads, 2 million reads per second globally at peak, 2,000 writes or rotations per second, and ten regions.

**Candidate:** What latency and durability targets matter?

**Interviewer:** Regional secret reads should be under 20 ms p99 when warm. Control-plane writes should finish under 500 ms p99 in the home region. Accepted writes must survive a zone failure. Target 99.99% read availability for ordinary secrets and 99.9% for writes.

### Scope

**Candidate:** Should I design billing, a full UI, certificate issuance, and hardware security modules themselves?

**Interviewer:** No. Include auditability, authorization, encryption boundaries, and key-management integration. Treat the underlying HSM/KMS as an external trusted dependency. Skip billing, UI, and general PKI.

**Candidate:** Do clients receive long-lived plaintext files?

**Interviewer:** Prefer in-memory delivery or a memory-backed volume managed by a node agent. Explain what happens when a process needs file semantics.

> **What I would say aloud:** “I see two different contracts: normal distribution favors regional availability with bounded staleness, while emergency revocation favors safety and may deliberately reduce availability. I’ll keep those paths explicit rather than claiming one consistency mode fits both.”

---

# Candidate walkthrough

## 1. Requirements (~5 minutes)

### Core functional requirements

I would prioritize three requirements:

1. **Create and version a secret.** An authenticated administrator can create a secret, add a new immutable version, define access policy, and choose normal or high-sensitivity availability behavior.
2. **Authorize and distribute the active value.** An authenticated workload can fetch or watch the versions it is allowed to use through a nearby regional endpoint. Identity is derived from mutual TLS or a signed workload token, never trusted from a caller-provided field.
3. **Rotate and revoke safely.** The platform can coordinate a zero-downtime credential rotation, preserve an overlap window when required, retry failed steps, and stop serving a revoked version within the emergency bound.

### Quantified non-functional requirements

- **Scale:** 2 million peak reads/s, 2,000 version or policy writes/s, 10 million active workloads, 100 million retained versions, ten regions.
- **Latency:** regional warm reads below 20 ms p99; control-plane writes below 500 ms p99 in the secret's home region.
- **Availability:** 99.99% ordinary reads, 99.9% writes. A regional read path should not synchronously depend on a remote control plane or KMS call.
- **Durability:** an acknowledged version survives any single-zone loss; ciphertext and metadata are replicated across at least three zones before acknowledgment.
- **Propagation:** normal updates reach healthy regions within 30 seconds; emergency revocation stops new issuance within 60 seconds or makes an uncertain region fail closed.
- **Security and audit:** no plaintext in durable application databases, queues, logs, metrics, or audit records. Every value read, policy change, rotation, revoke, and administrative break-glass action produces a tamper-evident audit event.

### Scope

In scope:

- opaque secret values;
- immutable versions and one logical active pointer;
- workload authentication and authorization;
- regional encrypted caches;
- push notifications plus pull/reconciliation;
- automated database-credential rotation;
- audit, revocation, and multi-region recovery.

Out of scope:

- implementing the cloud KMS/HSM;
- general certificate authority and PKI;
- billing and UI details;
- redesigning every target database's credential API;
- protecting a workload after its own process is fully compromised.

### Consistency and availability contract

The key is to define consistency per operation.

| Operation | Contract | Availability choice |
|---|---|---|
| Create version / change policy | Linearizable within the secret's home shard | Reject or redirect if the authoritative shard cannot form quorum |
| Writer reads after write | Read-your-writes using returned `commit_token` | Route to home or a replica known to have applied the token |
| Ordinary workload read | Latest regionally applied authorized version; bounded by offline lease | Serve last known value while lease and policy epoch remain valid |
| Watch notification | At least once; may be duplicated or coalesced | Client always re-fetches by version/epoch |
| Emergency revoke | Monotonic revocation epoch; no serving if freshness proof exceeds 60 seconds | Fail closed when safety is uncertain |
| Audit search | Eventual projection over immutable accepted events | Search may lag; accepted audit events must not disappear |

“Linearizable” means operations appear to occur in one real-time-consistent order. We need it only for the authoritative pointer and policy transitions of one secret, not for every read worldwide.

> **What I would say aloud:** “The control plane gives strong ordering per secret. The data plane is a regional materialized view with explicit freshness. Emergency revocation changes the rule: once the maximum uncertainty window expires, stale service is worse than an error.”

---

## 2. Core entities (~2 minutes)

Start with nouns, not a full schema:

- **Tenant** — isolation, quota, billing, and administrative boundary.
- **Secret** — stable logical name and availability/security policy.
- **SecretVersion** — immutable ciphertext plus version metadata.
- **AccessPolicy** — which workload identities may perform which operations.
- **WorkloadIdentity** — authenticated service, namespace, environment, and attestation claims.
- **Rotation** — durable multi-step workflow that installs and activates a new credential.
- **Revocation** — monotonic safety barrier that forbids a version or identity.
- **AuditEvent** — immutable record of a security-relevant decision.

I would not fully normalize these yet. Fields appear when a component needs them.

> **What I would say aloud:** “The stable Secret is separate from immutable SecretVersion objects. That makes rollback, overlap, auditing, and cache keys explicit instead of mutating sensitive bytes in place.”

---

## 3. API or system interface (~5 minutes)

The administrator API is REST or gRPC. The high-volume workload path is gRPC over mutual TLS, with HTTP as an optional compatibility layer. Following [Hello Interview's API guidance](https://www.hellointerview.com/learn/system-design/core-concepts/api-design), the resources map to the core entities; the interview goal is a clear contract, not exhaustive endpoint design.

### Authentication rule

The gateway authenticates the administrator or workload and constructs an internal principal:

```json
{
  "tenant_id": "t_42",
  "principal_id": "spiffe://acme/prod/payments/api",
  "claims": {
    "environment": "prod",
    "region": "us-east-1",
    "node_pool": "payments"
  },
  "credential_epoch": 81
}
```

The client never sends `tenant_id` or `principal_id` as authoritative body fields. If an endpoint contains a tenant in its path, the gateway verifies it matches the authenticated principal.

### 3.1 Create a secret

```http
POST /v1/secrets
Authorization: Bearer <admin-token>
Idempotency-Key: 1b997b0e-...
Content-Type: application/json

{
  "name": "payments/prod/database",
  "value_base64": "c3VwZXItc2VjcmV0",
  "availability_mode": "BOUNDED_STALE",
  "offline_lease_seconds": 300,
  "policy": {
    "readers": ["spiffe://acme/prod/payments/*"]
  }
}
```

```json
{
  "secret_id": "sec_7F2",
  "version": 1,
  "state": "ACTIVE",
  "policy_epoch": 1,
  "revocation_epoch": 0,
  "commit_token": "shard-14:982771"
}
```

The idempotency key is scoped to authenticated tenant and operation. Retrying the same request returns the original result; reusing the key with different content returns a conflict.

### 3.2 Add a version

```http
POST /v1/secrets/sec_7F2/versions
If-Match: "secret-generation-12"
Idempotency-Key: 4ab45242-...

{
  "value_base64": "bmV3LXNlY3JldA==",
  "activation": "PENDING"
}
```

```json
{
  "version": 2,
  "state": "PENDING",
  "secret_generation": 13,
  "commit_token": "shard-14:983010"
}
```

`If-Match` prevents two administrators from unknowingly overwriting the active-version decision. Version bytes are immutable once stored.

### 3.3 Read the active secret

```http
GET /v1/secrets/by-name/payments%2Fprod%2Fdatabase:value
Authorization: Workload <signed-token>
X-Min-Commit-Token: shard-14:983010
```

```json
{
  "secret_id": "sec_7F2",
  "version": 2,
  "value_base64": "bmV3LXNlY3JldA==",
  "lease_expires_at": "2026-12-16T07:12:00Z",
  "policy_epoch": 4,
  "revocation_epoch": 9,
  "served_from_region": "us-east-1",
  "applied_commit_token": "shard-14:983114"
}
```

The agent keeps the value only until `lease_expires_at`. `X-Min-Commit-Token` is optional and enables read-your-writes or “not older than this change” semantics.

Possible errors:

- `403` authenticated but not authorized;
- `409` requested minimum commit token has not arrived locally, with retry/home-region hint;
- `423` secret revoked or freshness proof expired;
- `429` tenant quota exceeded;
- `503` high-sensitivity secret cannot be served safely.

### 3.4 Watch for changes

```protobuf
rpc WatchSecrets(WatchRequest) returns (stream SecretNotice);

message WatchRequest {
  repeated string secret_names = 1;
  map<string, int64> last_versions = 2;
  int64 last_policy_epoch = 3;
}

message SecretNotice {
  string secret_id = 1;
  int64 version = 2;
  int64 policy_epoch = 3;
  int64 revocation_epoch = 4;
  string resume_cursor = 5;
}
```

Notices do not contain plaintext. They are hints: on duplicate, gap, or reconnect, the agent re-fetches and re-authorizes.

### 3.5 Start a managed rotation

```http
POST /v1/secrets/sec_7F2/rotations
Idempotency-Key: rot-dec-16

{
  "plugin": "postgres_dual_user",
  "target_ref": "dbtarget_18",
  "overlap_seconds": 900,
  "validation": {"query": "SELECT 1"}
}
```

```json
{
  "rotation_id": "rot_991",
  "state": "GENERATING",
  "attempt": 1,
  "status_url": "/v1/rotations/rot_991"
}
```

### 3.6 Emergency revoke

```http
POST /v1/secrets/sec_7F2/revocations
Idempotency-Key: incident-8421

{
  "versions": [2],
  "reason": "suspected_exposure",
  "mode": "EMERGENCY"
}
```

```json
{
  "revocation_epoch": 10,
  "effective_at": "2026-12-16T07:08:12Z",
  "global_deadline": "2026-12-16T07:09:12Z"
}
```

---

## 4. Data flow

This system has two pipelines worth naming.

### Distribution flow

1. Authenticate and authorize an administrator write.
2. Encrypt the new version with a per-version data-encryption key.
3. Commit immutable ciphertext, active pointer/policy metadata, idempotency result, and outbox record atomically.
4. Publish the change to a partitioned durable log.
5. Regional projectors apply ordered metadata and ciphertext references to regional stores.
6. Regional agents receive a non-secret notice, re-authenticate, re-authorize, fetch, and atomically replace their in-memory value.
7. Reconciliation repairs missed or out-of-order notifications from the regional store.

### Managed rotation flow

1. Acquire one fenced rotation lease for the secret.
2. Generate a candidate credential and store it as a pending version.
3. Install the candidate in the target system without removing the old credential.
4. Validate the candidate directly against the target.
5. Atomically activate the new secret version and start the overlap window.
6. Observe adoption or wait the configured grace period.
7. Disable the old target credential, revoke the old secret version, and close the workflow.
8. Retry idempotently or enter manual remediation if a step cannot be proven safe.

> **What I would say aloud:** “The secret value never rides on the notification stream. Notifications carry identity, version, and epochs; the authorized regional read path returns plaintext over a protected channel.”

---

## 5. High-level design (~10–15 minutes)

The Hello Interview delivery guidance recommends building a simple complete design one operation at a time. I will first make create/read work, then add watches, then rotation and revoke.

### Compact architecture

```mermaid
flowchart TD
    A["Admins and rotation plugins"] --> B["Home-region control plane"]
    B --> C["Metadata quorum + ciphertext store"]
    B --> D["Outbox to durable change log"]
    D --> E["Regional projectors"]
    E --> F["Regional encrypted store + epoch cache"]
    G["Workload agent or SDK"] --> H["Regional data-plane gateway"]
    H --> F
    H --> I["Regional key broker"]
    J["KMS or HSM"] --> I
    E --> G
```

The control plane is authoritative. Regional data planes are derived serving systems. The underlying KMS protects wrapping keys; it is not called for every workload read.

### Operation 1: create a secret

1. A global gateway authenticates the admin and maps the secret name to a **home shard** using `hash(tenant_id, secret_id)`.
2. The control-plane service authorizes `secret:create` against the tenant policy.
3. It generates a random data-encryption key (DEK) for the version and encrypts the plaintext using authenticated encryption such as AES-GCM. Authenticated encryption detects ciphertext or metadata tampering.
4. It sends the DEK to KMS/HSM to be wrapped under a tenant key-encryption key (KEK). “Envelope encryption” means bulk data is encrypted by a DEK, while the much smaller DEK is encrypted by a KEK.
5. One transaction commits metadata, ciphertext, wrapped DEK, active pointer, policy, idempotency result, and an outbox row.
6. The transaction is quorum-replicated across three zones before returning.
7. The outbox publisher emits a change record after commit. If publishing fails, a sweeper retries; the database commit remains the source of truth.

Relevant fields introduced here:

```text
Secret(
  tenant_id, secret_id, name,
  active_version, generation,
  policy_epoch, revocation_epoch,
  availability_mode, offline_lease_seconds,
  home_shard, created_at
)

SecretVersion(
  secret_id, version,
  ciphertext_uri, ciphertext_hash,
  wrapped_dek, kek_id, encryption_context_hash,
  state, created_at, created_by
)

Outbox(
  shard_id, commit_sequence, event_type,
  object_id, generation, payload_hash, published_at
)
```

The encryption context binds `(tenant_id, secret_id, version, algorithm)` to the ciphertext. Moving ciphertext to another identity makes decryption fail.

### Operation 2: distribute and read

Each region consumes the durable change log in shard order. A projector writes:

- secret metadata and active pointer;
- policy bytecode or normalized policy;
- revocation barriers;
- ciphertext and wrapped-DEK references;
- highest contiguous `applied_commit_token` per shard.

The workload calls a regional data-plane gateway:

1. The gateway validates the workload credential locally against cached trust bundles and checks credential revocation/expiry.
2. The authorization engine evaluates the authenticated claims against the locally applied policy epoch.
3. It checks that the requested version is active or in an allowed overlap set and not blocked by a revocation epoch.
4. It reads ciphertext from the regional encrypted store.
5. A **key broker** unwraps the DEK. It caches plaintext DEKs only in protected memory for a short TTL, scoped by tenant, key ID, and encryption context.
6. The gateway decrypts into a bounded memory buffer and returns the value over mutual TLS. Application logs redact the body by construction.
7. It emits an audit decision asynchronously through a local durable spool. Security-deny events may use a higher-priority path.

For file-oriented applications, a privileged node agent writes to a memory-backed volume, applies restrictive permissions, fsyncs, and atomically renames `secret.tmp` over `secret`. Disk-backed volumes and world-readable environment variables are disallowed by default.

### Operation 3: watches and refresh

A regional watch gateway holds streams from agents. Projectors publish compact notices keyed by secret ID. The gateway fans notices out to subscribed authorized agents.

This is deliberately at least once. If the same notice is delivered twice, fetching version 8 twice is harmless. If an agent detects a resume-cursor gap, it lists current metadata for its subscribed names and rebuilds local state.

The agent keeps:

```text
AgentLease(
  secret_id, version, value_handle,
  policy_epoch, revocation_epoch,
  obtained_at, lease_expires_at,
  source_region, applied_commit_token
)
```

The `value_handle` refers to protected memory or a memory-backed file, not a value printed in state inspection.

### Operation 4: rotate

The rotation orchestrator stores a durable state machine. Workers are stateless and may receive a step more than once.

```text
Rotation(
  rotation_id, secret_id, target_ref,
  plugin, state, attempt,
  candidate_version, old_version,
  lease_owner, lease_generation, lease_expires_at,
  overlap_deadline, next_step_at,
  last_error_class
)
```

Every target-side mutation includes a stable operation ID when the target supports one. When it does not, the plugin first reads target state and uses deterministic credential names such as `secret-hash/rotation-id`. A worker may crash after installing a credential but before acknowledging; the retry detects the existing installation instead of creating another.

A fencing token is a monotonically increasing lease generation. Once attempt 12 takes over, a paused attempt 11 cannot publish an activation result. The control-plane transaction checks `lease_generation = 12` before advancing state.

### Operation 5: emergency revoke

Revocation is not merely a cache deletion. The control plane commits a new monotonic `revocation_epoch` and forbidden-version set. Regional projectors give these events priority and record the time of their newest validated revocation frontier.

Every read compares:

- credential epoch;
- local policy epoch;
- secret revocation epoch;
- regional revocation-frontier age;
- the agent's presented lease epochs.

After the 60-second safety bound, a region without a fresh revocation frontier refuses high-sensitivity reads and refuses to renew ordinary leases for the affected secret. Existing plaintext already copied into a compromised process cannot be remotely erased; the platform can stop re-issuance, expire agents, and revoke the target credential.

> **What I would say aloud:** “The source of truth is the home-shard quorum. The regional store is a replayable projection. An outbox closes the database-to-log gap, watches are only hints, and agents reconcile from versioned state.”

---

## Scale estimates that change the design

### Read path

Assume 2 million peak reads/s across ten regions:

```text
2,000,000 / 10 = 200,000 reads/s per average region
```

A large region might receive 30%, or 600,000 reads/s. A remote KMS call per read would be too slow, expensive, and availability-coupled. It also would not meet 20 ms p99 during KMS throttling. Therefore:

- ciphertext and authorization state are regional;
- regional key brokers unwrap and cache DEKs briefly;
- agents watch and cache leased values locally, turning repeated application reads into memory access.

If ten million agents refresh an average of 20 secrets every five minutes:

```text
10,000,000 × 20 / 300 ≈ 666,667 refreshes/s
```

This is already a large fraction of the read target even with no application-driven fetches. Add 20% randomized jitter and watch-triggered refresh so agents do not synchronize at exact lease boundaries.

### Storage

Suppose 100 million retained versions average:

- 4 KiB ciphertext and envelope metadata;
- 1 KiB control metadata, policy references, and indexes.

```text
100,000,000 × 5 KiB ≈ 500 GiB logical
```

With three-zone replication and regional copies, storage is multiple terabytes but not the limiting factor. Read fan-out, key operations, authorization evaluation, and audit volume dominate.

### Change propagation

At 2,000 writes/s, assume 2 KiB of non-secret metadata per change:

```text
2,000 × 2 KiB ≈ 4 MiB/s logical metadata stream
```

That is modest. Partition by home shard, retain a replay window, and optimize for ordered recovery and low tail propagation rather than raw bandwidth. Ciphertext objects can replicate separately by immutable URI and hash.

### Audit volume

Auditing every one of 2 million reads/s as an individual 500-byte event would produce:

```text
2,000,000 × 500 B ≈ 1 GB/s
≈ 86 TB/day before replication
```

We still need accountability, but must distinguish security requirements:

- retain every administrative write, rotation step, deny, break-glass action, and high-sensitivity read;
- for high-volume ordinary reads, aggregate signed counters by principal/secret/time bucket while retaining sampled request detail, unless regulation requires per-read logs;
- let tenants opt into full read auditing with explicit cost and capacity isolation.

The arithmetic changes the audit design from one synchronous central row per read to regional append-only buffers, aggregation, and tenant-specific policy.

---

## 6. Deep dives (~10–15 minutes)

I would lead three deep dives: regional consistency and revocation; key handling and cache safety; and rotation correctness under failure.

## Deep dive 1: regional reads, stale state, and emergency revocation

### Where the baseline breaks

The baseline asynchronously copies state to regions and caches values in agents. That creates several races:

- version 9 arrives before policy epoch 14;
- a policy revoke arrives after an agent has cached a five-minute lease;
- a region is partitioned and keeps issuing the old credential;
- a watch notice is lost;
- failover replays an older active pointer;
- an administrator mistakes “cache invalidated” for “secret no longer usable.”

### Plausible approaches

| Approach | Advantages | Problems |
|---|---|---|
| Synchronous global quorum on every read/write | Simple fresh-state story | Cross-region latency, weak partition availability, expensive at 2M reads/s |
| Pure eventual replication with TTL caches | Fast and available | Cannot make a bounded emergency-revoke promise |
| Home-region linearizable control plane + versioned regional projections | Fast reads, ordered writes, replayable state | Requires explicit epochs, freshness tracking, and fail-closed rules |
| Push invalidation only | Low normal latency | Lost connection or process pause can preserve unsafe state |

### Selection

Use a home-region authoritative shard and regional projections, but distribute **versioned safety barriers**:

```text
SafetyState(
  secret_id,
  active_version,
  allowed_overlap_versions,
  policy_epoch,
  revocation_epoch,
  min_credential_epoch,
  source_commit_token,
  source_signed_at
)
```

Regional projectors apply changes only when prerequisites are present. An activation event references its required policy epoch and ciphertext hash. If either is missing, the event waits in a dependency buffer and triggers repair fetch.

Agents may cache ordinary values until the shortest of:

- secret lease TTL;
- workload credential expiry;
- policy maximum offline age;
- target credential overlap deadline.

Push shortens staleness; the lease bounds it. Periodic pull repairs missed pushes.

For emergency revoke, regional gateways require a signed, recent **revocation frontier heartbeat** from the authoritative stream. If frontier age exceeds 60 seconds, the gateway stops issuing affected high-sensitivity values. Ordinary modes can also be configured fail closed. This converts an unknowable partition into a visible availability failure instead of silent unsafe service.

### Multi-region failover

The home shard replicates to a designated secondary region. Promotion requires:

1. loss of the old leader lease;
2. a consensus-controlled region epoch increment;
3. a recovered log at or beyond the last durable commit;
4. new writes stamped with the new region epoch.

Regional projectors reject events from lower epochs after seeing a higher one. A stale former leader cannot overwrite the active pointer.

### Failure modes and observability

Track:

- propagation p50/p95/p99 by region and event class;
- oldest revocation-frontier age;
- regions in fail-closed mode;
- dependency-buffer count and age;
- agent lease age and refresh failures;
- watch disconnects, cursor gaps, and reconciliation repairs;
- stale-epoch and lower-region-epoch rejections;
- time from revoke commit to last issuance by region.

Run continuous canaries that create, rotate, revoke, and attempt forbidden reads from every region. A dashboard that says the stream is healthy is not enough; exercise the security outcome.

> **What I would say aloud:** “Push gives speed, leases give a bound, and reconciliation gives repair. For emergency revoke, a missing freshness proof is not evidence of no change, so the safe response is to stop issuing.”

## Deep dive 2: envelope encryption, key caching, and blast radius

### Where the baseline breaks

Calling KMS for every request fails the latency and availability targets. Caching decrypted values everywhere improves latency but creates a large exfiltration blast radius. A single global wrapping key makes rotation and tenant isolation dangerous.

### Plausible approaches

| Approach | Advantages | Problems |
|---|---|---|
| Store plaintext in an encrypted database volume | Operationally simple | DB process, backup tooling, and query paths can see plaintext |
| Direct KMS encrypt/decrypt per secret read | Strong central key control | KMS latency, throttling, cost, and regional dependency |
| Envelope encryption with regional key brokers | Fast bulk crypto, scoped caches | More key lifecycle and memory-hardening complexity |
| Client-side encryption only | Service never sees plaintext | Hard rotation, policy enforcement, and heterogeneous client support |

### Selection and hierarchy

Use envelope encryption:

```text
HSM root
  -> regional/tenant KEK
      -> per-version DEK
          -> secret ciphertext
```

The KMS/HSM controls KEKs. A DEK is random per version, which limits the amount of ciphertext under one key and enables crypto-shredding by destroying the wrapped DEK when retention policy allows.

The regional key broker:

- runs on hardened nodes with a narrow identity;
- requests unwrap only after receiving an authorization decision token bound to tenant, secret, version, and encryption context;
- stores DEKs in locked memory with short TTL and size limits;
- zeroizes buffers on eviction and process shutdown;
- never exposes a generic “decrypt arbitrary bytes” API;
- rate-limits by tenant and detects unusual key-use patterns.

Plaintext values may be cached only in workload agents, scoped to authorized local processes and a bounded lease. The shared regional gateway should stream plaintext and immediately release its buffer rather than maintain a general plaintext cache.

### Key rotation

Rotating a KEK does not require decrypting and re-encrypting every secret value. Rewrap each DEK under the new KEK:

1. unwrap DEK inside KMS/HSM under old KEK;
2. wrap under new KEK;
3. write a new envelope generation with compare-and-set;
4. retain the old envelope until regional adoption and rollback window pass;
5. disable old KEK only after a complete inventory proves no live envelope depends on it.

This is a background queue with idempotent `(secret_version, target_kek_generation)` tasks. A poison item goes to a quarantine queue and blocks retirement of the old KEK, not the entire migration.

### Security limitations

The system cannot revoke bytes already copied by a compromised application. It can:

- stop new reads and lease renewals;
- revoke the workload identity;
- rotate the downstream credential;
- invalidate node-agent memory;
- preserve audit evidence.

Being precise about that boundary is stronger than claiming “instant revocation.”

### Failure modes and observability

- KMS throttling: serve only already-unwrapped DEKs within policy; backpressure new cold reads.
- Key broker compromise: tenant-scoped KEKs and short-lived DEKs reduce radius; rotate affected hierarchy.
- Wrong encryption context: authenticated decryption fails and pages security operations.
- Memory dump risk: locked memory, process isolation, core-dump disablement, short TTLs, zeroization.
- Envelope migration gap: inventory compares every live version's KEK generation before retirement.

Metrics include unwrap rate, cache hit rate, KMS latency/throttles, DEK cache entries and age, decryption failures, old-envelope backlog, key-broker authorization rejects, and unusual principal/secret access fan-out.

> **What I would say aloud:** “Encryption at rest is not enough if the database process sees plaintext. Envelope encryption keeps durable stores ciphertext-only, while a narrow key broker amortizes KMS calls without becoming a generic decryption oracle.”

## Deep dive 3: correct zero-downtime rotation under retries and partial failure

### Where the baseline breaks

A naive rotation does:

```text
change database password -> update secret store
```

If the process crashes between those steps, either applications have a secret the database rejects or the database accepts a credential the secret service never published. Retrying a non-idempotent “create user” call may create duplicates. Removing the old credential too early causes an outage; retaining it forever defeats rotation.

### Approaches

| Approach | Advantages | Problems |
|---|---|---|
| Replace one credential in place | Simple | No safe overlap; crash creates ambiguity |
| Two alternating credentials/users | Zero-downtime overlap and rollback | Target must support two principals or keys |
| Versioned credential with target transaction | Strong atomicity if available | Most external targets cannot join our transaction |
| Human-run rotation | Handles unusual systems | Slow, inconsistent, hard to audit at scale |

### Selection

Prefer two-slot rotation where targets allow it. Model rotation as a saga: a sequence of local transactions with compensating or repair actions, not a distributed transaction across the secret store and external database.

State transitions:

```mermaid
stateDiagram-v2
    [*] --> Generating
    Generating --> Installing
    Installing --> Validating
    Validating --> Activating
    Activating --> Overlap
    Overlap --> RetiringOld
    RetiringOld --> Completed
    Generating --> Failed
    Installing --> NeedsRepair
    Validating --> NeedsRepair
    Activating --> NeedsRepair
```

Each step records:

- expected previous state;
- stable operation ID;
- lease generation;
- target-observed fingerprint, never plaintext;
- attempt count and classified error;
- next retry time.

The queue is at least once. Exactly-once delivery is neither assumed nor sufficient because the external target may commit before the worker crashes. Safety comes from idempotent state transitions and observation.

### Ambiguous outcomes

Suppose `InstallCandidate` times out. The worker must not immediately generate another password. It queries the target using the deterministic candidate principal or operation marker:

- if installed and fingerprint matches, advance to validation;
- if absent, retry installation;
- if present but mismatched, stop in `NEEDS_REPAIR` and alert;
- if target state is unreadable, retry with backoff while keeping the old credential active.

Activation is one home-shard transaction that changes `active_version`, allowed overlap set, generation, and outbox event. A stale worker cannot activate because the fencing generation no longer matches.

### Queueing, fairness, and backpressure

Partition work by target account or secret so two rotations cannot mutate the same target concurrently. Use weighted fair queues by tenant with per-plugin concurrency limits. Database APIs often have much lower capacity than the secret platform.

Retries use exponential backoff with jitter and a maximum deadline. New rotations and retries should not share one unbounded FIFO: reserve capacity for fresh work, aging retries, and emergency rotations. A target outage should fill that target's queue, not consume all global workers.

### Reliability and observability

Track:

- rotations by state and age;
- step latency and attempts by plugin/target;
- ambiguous outcomes and repair queue depth;
- lease expirations and stale-fence rejects;
- overlap deadline violations;
- adoption percentage by secret version;
- target authentication failures after activation;
- oldest credential age and rotations missing policy SLA.

Test crash points before and after every external call and every state commit. Use fake targets that commit then drop the connection, delay responses, duplicate success, return stale reads, and become unavailable mid-overlap.

> **What I would say aloud:** “I won’t promise exactly-once rotation. I’ll promise that every step is replayable, externally observable, fenced, and does not retire the known-good credential until the candidate is validated and activated.”

---

## Reliability, consistency, and operational checklist

### Component failures

| Failure | Behavior |
|---|---|
| Control-plane instance crash | Request retries with idempotency key; another stateless instance continues |
| Metadata leader failure | Consensus elects a zone peer; writes pause briefly, reads use regional state |
| Outbox publisher failure | Unpublished rows remain durable and are retried |
| Change-log partition unavailable | Home commit succeeds only if outbox is durable; propagation lag alerts; emergency policy may block unsafe reads |
| Regional projector crash | Resume from highest contiguous cursor; idempotent generation checks discard duplicates |
| Watch gateway loss | Agents reconnect with cursor and reconcile current state |
| KMS unavailable | Warm DEKs continue only inside allowed TTL; cold reads fail or degrade according to secret mode |
| Entire region loss | Workloads route to another region; agents retain values only until lease expiry |
| Target database outage during rotation | Keep old credential active, back off candidate steps, expose stuck state |
| Audit sink outage | Local append-only spool buffers; high-sensitivity operations can fail closed if audit durability policy requires it |

### Disaster recovery

- Metadata: cross-region continuous copy and tested quorum snapshot restore.
- Ciphertext: immutable objects replicated by hash; verify checksums and envelope references.
- Change log: retain enough for regional rebuild; keep periodic signed metadata snapshots.
- Audit: separate append-only account/storage boundary with retention lock.
- Recovery drills: rebuild an empty regional projection, validate sampled ciphertext hashes, authorize canary workloads, and measure recovery point and time.

### SLOs and alerts

User-visible SLOs:

- warm regional read latency and success by availability mode;
- write latency/durability acknowledgment;
- propagation lag;
- emergency revoke completion;
- rotation success within policy window.

Correctness indicators:

- active pointer referencing missing ciphertext;
- authorization decision against stale policy beyond bound;
- issued version lower than revocation barrier;
- duplicate or skipped home-shard sequence;
- old-epoch leader or worker commit rejection;
- audit acceptance gaps;
- target credential and active-secret fingerprint mismatch.

Do not place secret names, plaintext, ciphertext, tokens, or full principals in high-cardinality metrics. Use opaque IDs and carefully access-controlled logs.

---

## 7. Final design

### Concise final design

> “I use a home-region, per-secret authoritative control plane backed by a three-zone quorum. Secret values are immutable versions encrypted with per-version DEKs; only ciphertext, wrapped DEKs, hashes, and metadata are durable. A transaction commits the version, active pointer or policy change, idempotency result, and outbox record. A partitioned durable log builds regional encrypted projections with commit, policy, and revocation epochs. Workloads authenticate through short-lived identities to a regional data plane; authorization is local, a hardened key broker unwraps and briefly caches DEKs, and agents receive leased plaintext in protected memory. Watches are at-least-once hints, while cursors and reconciliation repair gaps. Normal reads favor availability within an explicit offline lease; emergency revocation uses a fresh signed frontier and fails closed after 60 seconds when state is uncertain. Rotation is a fenced, idempotent saga with candidate installation, validation, atomic activation, overlap, and old-credential retirement. Multi-region epochs, immutable audit events, replayable projections, capacity isolation, and failure-injection drills complete the reliability story.”

### Requirements check

| Requirement | How the design satisfies it |
|---|---|
| Create/version secrets | Immutable versions, envelope encryption, home-shard transaction, idempotency |
| Authorized regional reads | Auth-derived identity, local policy projection, encrypted regional store, key broker |
| Rotate without downtime | Two-slot saga, validation, atomic activation, overlap, fenced retirement |
| Emergency revoke | Monotonic epoch, priority propagation, frontier freshness, fail-closed deadline |
| 2M reads/s and <20 ms p99 | Agent leases, regional serving, DEK cache; no synchronous remote control/KMS call on warm path |
| Durable writes | Three-zone quorum, immutable ciphertext, outbox |
| 30-second normal convergence | Partitioned log, regional projectors, watch hints, reconciliation |
| 99.99% ordinary read availability | Regional isolation and bounded offline leases |
| Auditability | Immutable admin/rotation/high-sensitivity events; scalable read aggregation policy |

---

## Realistic interviewer follow-up questions with strong sample answers

### 1. Why not use a globally consistent database for everything?

**Candidate:** “I could use one for control metadata, but not every 2-million-per-second read. Cross-region quorum latency and partition behavior would violate the data-plane goals. I need strong ordering per secret at write time, then regional versioned projections for scale. The important part is making staleness visible and bounding it by policy.”

### 2. Can you guarantee a revoked secret is unusable after 60 seconds?

**Candidate:** “I can guarantee our service stops issuing or renewing it, and that a cooperating agent expires it. I cannot erase bytes from a compromised process. For a usable end-to-end revoke, I must also disable or rotate the credential at the target system. I would state those boundaries explicitly in the SLO.”

### 3. What if version 12 arrives in a region before policy epoch 30?

**Candidate:** “The activation record declares its required policy epoch and ciphertext hash. The projector does not expose version 12 until both prerequisites are present and verified. It buffers the dependency, requests repair, and keeps serving the prior valid state within its lease.”

### 4. Why keep an outbox if the log is durable?

**Candidate:** “The problem is the gap between two durable systems. If I commit the database and crash before publishing, the secret exists but regions never learn about it. If I publish first, consumers can observe an uncommitted value. Committing an outbox row in the same transaction makes publication retryable.”

### 5. Is the watch stream exactly once?

**Candidate:** “No. It is at least once and may coalesce changes. Every notice carries versions and epochs, clients make idempotent fetches, and a cursor gap triggers reconciliation. Exactly-once transport would not remove the need to handle a crash after applying but before acknowledging.”

### 6. How do you prevent one tenant from exhausting KMS or rotation workers?

**Candidate:** “Use per-tenant token buckets, weighted fair queues, maximum concurrent cold unwraps, DEK-cache quotas, and per-target/plugin rotation concurrency. Reserve emergency capacity. Meter actual resource use, and make overload explicit with throttling rather than evicting another tenant's safety state.”

### 7. How would you support a workload with no network for an hour?

**Candidate:** “That is a product policy choice, not a hidden retry detail. The customer may grant an hour-long offline lease for an ordinary secret, accepting slower revoke, or choose fail-closed high sensitivity. The response carries the expiry; the agent must stop serving after it. For frequently disconnected devices, I would consider device-bound encryption and a different threat model.”

### 8. Could an administrator roll back to an old version?

**Candidate:** “Metadata may reactivate an old immutable version only if it is not revoked, its encryption envelope remains valid, policy permits rollback, and a new generation is committed. I would not decrement the version or revocation epoch. The action produces a new audit event and active-pointer generation.”

### 9. How do you rotate the platform's own credentials?

**Candidate:** “Bootstrap identities must be outside the ordinary dependency cycle: short-lived node identities from an attested identity service, HSM-backed control-plane credentials, overlapping trust bundles, and staged rollouts. The secret platform may distribute secondary credentials, but it cannot be the sole root for the identity required to start itself.”

### 10. How do you handle policy-cache invalidation races?

**Candidate:** “I never key authorization only by secret ID. Decisions and leases are bound to policy and revocation epochs. A cached allow from epoch 8 cannot authorize a response whose required epoch is 9. Push removes old entries quickly, while epoch checks prevent their reuse.”

### 11. What database would you choose?

**Candidate:** “A consensus-replicated relational or transactional key-value store works for the control plane because I need conditional updates, idempotency records, and an outbox transaction. The selection matters less than partitioning by tenant/secret and preserving per-secret transactions. Ciphertext can live in the same store at this scale or immutable object/blob storage with transactional references.”

### 12. What if the target system supports only one password?

**Candidate:** “True zero-downtime rotation may be impossible. Options are a maintenance window, a proxy that accepts both credentials during migration, or a target-specific atomic credential swap if supported. The platform should surface the target's capability and resulting availability contract rather than pretending the generic saga fixes it.”

### 13. Would you cache plaintext at the regional gateway?

**Candidate:** “Not generally. It increases the shared blast radius. I cache wrapped or unwrapped DEKs briefly in a hardened broker and let the authorized workload agent cache plaintext under a lease. If extreme latency requires gateway plaintext caching, it must be opt-in, memory-only, tightly tenant-scoped, short-lived, and separately threat-modeled.”

### 14. How do you prove a regional rebuild is correct?

**Candidate:** “Start from a signed snapshot at commit token S, replay the ordered log after S, verify contiguous cursors and object hashes, compare sampled secret metadata against the home shard, and run authorization/revoke canaries. Only advertise the region after its revocation frontier and projection checksum pass.”

### 15. What would you simplify for a mid-level interview?

**Candidate:** “One home region, three-zone transactional metadata, encrypted versions, an outbox to a regional replica, workload-authenticated reads, short leases, and a simple two-slot rotation worker. I would mention multi-region epochs and emergency fail-closed behavior as extensions, then deep-dive where the interviewer probes.”

---

## Common pitfalls

1. Saying “encrypt the database” without defining who can see plaintext.
2. Trusting `tenant_id`, `service_id`, or roles supplied in the request body.
3. Calling a remote KMS synchronously for every read at 2 million reads/s.
4. Treating push invalidation as a bounded revocation guarantee.
5. Claiming the platform can erase a value already copied by a compromised process.
6. Mutating secret values in place instead of using immutable versions.
7. Allowing an activation record to become visible before its policy and ciphertext prerequisites.
8. Dual-writing the metadata database and change log without an outbox.
9. Promising exactly-once watch or rotation execution.
10. Retiring the old target credential before the candidate is validated and adopted.
11. Retrying an ambiguous external mutation without first observing target state.
12. Using a lease without a fencing token; a paused worker can later commit stale work.
13. Logging plaintext, tokens, full secret names, or sensitive principals in traces and metrics.
14. Auditing every high-volume read synchronously through one central database.
15. Ignoring synchronized agent refreshes at lease boundaries.
16. Making every region writable without a conflict/order model for one secret.
17. Failing open for high-sensitivity secrets when revocation freshness is unknown.
18. Disabling an old KEK before proving every live DEK envelope has been rewrapped.
19. Designing rotation as one happy-path script rather than a durable state machine.
20. Spending the interview on cryptographic algorithm trivia before completing create, read, rotate, and revoke.

---

## Suggested 45-minute delivery plan

| Time | What to cover |
|---|---|
| 0–5 min | Clarify actors, three functions, scale, normal versus emergency consistency contract |
| 5–7 min | Name Secret, SecretVersion, Policy, WorkloadIdentity, Rotation, Revocation, AuditEvent |
| 7–12 min | Create/version, read/watch, rotate, revoke interfaces; state that identity comes from auth |
| 12–25 min | Draw control plane, ciphertext store, outbox/log, regional projection, gateway, key broker, agent; trace operations |
| 25–32 min | Deep-dive regional freshness, leases, epochs, and emergency fail-closed behavior |
| 32–38 min | Deep-dive envelope encryption and KMS/DEK caching |
| 38–43 min | Deep-dive idempotent fenced rotation and ambiguous outcomes |
| 43–45 min | Requirements check, tradeoffs, invite interviewer probes |

The interview budget is a delivery constraint, not a limit on this educational walkthrough. In the interview, use the short “say aloud” statements, draw the compact design, and let the interviewer choose which deep dive to expand.

---

## Public references

- [Hello Interview — System Design Delivery Framework](https://www.hellointerview.com/learn/system-design/in-a-hurry/delivery) — used for the phase order, approximate time allocation, building the simplest complete design first, and reserving complexity for deep dives.
- [Hello Interview — API Design](https://www.hellointerview.com/learn/system-design/core-concepts/api-design) — practical guidance for mapping core entities to interface resources and keeping this section concise.
- [SPIFFE — Workload Identity Overview](https://spiffe.io/docs/latest/spiffe-about/overview/) — public reference for authenticated workload identities rather than caller-supplied service names.
- [Kubernetes Secrets Store CSI Driver — Concepts](https://secrets-store-csi-driver.sigs.k8s.io/concepts.html) — public example of mounting external secrets into pod volumes through a node-level provider.
- [AWS KMS — Envelope Encryption](https://docs.aws.amazon.com/kms/latest/developerguide/concepts.html#enveloping) — public explanation of data keys and key-encryption keys.

