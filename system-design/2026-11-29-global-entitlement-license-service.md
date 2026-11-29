# Design a Global Entitlement and License Service

**Difficulty:** Senior / advanced  
**Themes:** authorization data modeling, strong writes, cached decisions, quota leases, offline licenses, multi-region reliability

> **Interview budget:** about 45 minutes: requirements 5, entities 2, interfaces 5, high-level design 10–15, deep dives 10–15, close 3.  
> **Learning walkthrough:** this is intentionally more detailed than a timed answer. The “say aloud” passages are the compact interview track.

This walkthrough follows the public [Hello Interview System Design Delivery Framework](https://www.hellointerview.com/learn/system-design/in-a-hurry/delivery): clarify requirements, identify core entities, define interfaces, build a complete baseline operation by operation, and then harden its bottlenecks. The scenario and explanations are original.

## Interviewer prompt

> Design a global entitlement and license service for a multi-product SaaS company. Products call it to determine whether a user or organization may use a feature, how much quota remains, and whether an offline application has a valid license. Administrators can grant, schedule, and revoke entitlements after purchases or contract changes.

## Targeted clarifying questions and assumed answers

**Candidate:** What decisions must it make?  
**Interviewer:** Boolean features, product editions, scoped permissions, and metered limits such as 10,000 API calls or 500 seats per month.

**Candidate:** Who changes entitlements?  
**Interviewer:** Billing systems create grants automatically. Authorized customer and internal administrators assign seats or revoke access. Every mutation is auditable.

**Candidate:** How quickly must changes propagate?  
**Interviewer:** Upgrades may take up to a minute. Security revocations must affect online checks globally within 10 seconds.

**Candidate:** What is the scale?  
**Interviewer:** 100 million users in 10 million organizations, 2 million decision checks per second at peak, 2,000 mutations per second, and 200,000 quota operations per second.

**Candidate:** Must products call synchronously every time?  
**Interviewer:** No. Online services may use local caches or signed snapshots. Some desktop and edge products can be offline for seven days.

**Candidate:** What happens during an outage?  
**Interviewer:** It depends on the feature. Convenience features may use a last-known allow. Security-sensitive features fail closed. Hard quota must not over-allocate materially.

**Candidate:** Can access be inherited?  
**Interviewer:** Yes. Users inherit organization plans, groups, add-ons, promotions, or overrides. Explicit denies and emergency suspensions take precedence.

**Candidate:** Do we design pricing or invoicing?  
**Interviewer:** No. Billing is upstream; this service turns contracts into effective access.

**Candidate:** Are scheduled changes and bundles required?  
**Interviewer:** Yes. Grants may start later, expire, be superseded, or include multiple products.

**Candidate:** What is out of scope?  
**Interviewer:** Authentication, payment collection, product business logic, and a detailed admin UI.

### Frame it aloud

> “I’ll separate an authoritative entitlement control plane from a high-volume decision data plane. The control plane needs strong, audited mutations. The data plane needs two-million-per-second local checks, fast revoke, and explicit fail-open or fail-closed rules. I’ll complete grant, evaluate, and quota paths first, then deepen cache correctness, quota consistency, and multi-region/offline behavior.”

---

## 1. Requirements (~5 minutes)

### Core functional requirements

1. **Manage entitlements:** trusted billing systems and authorized administrators create, schedule, modify, and revoke grants, assignments, denies, and tenant suspensions.
2. **Evaluate access:** products ask whether the authenticated principal may use a feature in a tenant/resource context and receive the decision, reason, limit, and policy version.
3. **Reserve or consume quota:** products atomically consume metered capacity and inspect remaining allowance without double-charging retries.

Offline licenses are a mode of access evaluation, not a separate core product requirement.

### Quantified non-functional requirements

1. **Scale:** 2 million checks/s, 200,000 quota operations/s, 2,000 mutations/s, and 10× short read bursts during launches.
2. **Latency:** regional evaluation p99 under 20 ms; product-to-service p99 under 75 ms; quota reservation p99 under 100 ms; mutation acknowledgement p99 under 500 ms.
3. **Availability:** decision API 99.999%, quota API 99.99%, mutation API 99.95%. Regional failures must not stop policy-appropriate decisions.
4. **Freshness and correctness:** ordinary grants visible globally within 60 seconds; security revoke within 10 seconds. No stale allow beyond that bound for fail-closed features. Mutations are serializable per tenant.
5. **Quota and recovery:** retries never double-consume. Overshoot stays below a configured bound, such as 0.1% or 100 units, whichever is smaller. Read failover RTO under one minute; acknowledged mutations have RPO 0.

### Consistency/availability contract

| Surface | Contract | Failure behavior |
|---|---|---|
| Grant/revoke mutation | Strong, serializable per tenant; idempotent | Acknowledge only after cross-region quorum commit |
| Normal access check | Versioned snapshot, normally seconds fresh | Use bounded-stale state per feature policy |
| Emergency deny | Visible to online checks within 10 seconds | Fail closed if freshness cannot be proven |
| Hard quota | Atomic authority or bounded regional lease | Reject rather than invent unlimited capacity |
| Offline license | Signed snapshot with expiry and revoke epoch | Valid only until bounded expiry |
| Audit | Append-only and complete for acknowledged changes | Indexing may lag, source record may not be lost |

We do not promise global linearizability for two million reads per second. A strongly consistent control plane emits monotonically versioned snapshots. The data plane evaluates them locally, while a small emergency-deny channel supplies tighter negative semantics.

**Say aloud:**

> “The control plane is CP: I would rather reject a conflicting contract change than create two histories. The decision plane is highly available and snapshot-based. Fast security revoke is a negative override. Quota uses a stronger authority because eventual counters can over-allocate.”

### Scale estimates that change the design

Assume an evaluation request/response is 1 KB. Two million checks/s is about **2 GB/s** before protocol overhead, so a central database call per check is impossible.

If one core safely performs 50,000 compiled evaluations/s, peak requires 40 fully utilized cores. With 4× headroom, replication, and failover, deploy roughly 160–240 evaluator cores globally.

Ten million organization snapshots at 20 KB each total **200 GB**. This fits in distributed regional caches, but not every product process. One hundred million 1 KB user deltas add roughly **100 GB**.

Mutations at 2,000/s and 2 KB of source/audit data produce about 346 GB/day before compression and replication. Long-term audit belongs in object storage.

Quota traffic at 200,000/s cannot update one global SQL row per plan. We need sharded authorities and regional allocations for hot accounts.

These numbers force compiled snapshots, L1/L2 caches, sharded quota ownership, and tiered audit storage.

---

## 2. Core entities (~2 minutes)

- **Principal** — user, service account, device, group, or organization.
- **ProductFeature** — namespaced capability and its failure semantics.
- **EntitlementGrant** — allow, deny, edition, add-on, or numeric limit.
- **Assignment** — maps users/groups to organization grants or seats.
- **EntitlementSnapshot** — compiled, immutable effective policy.
- **QuotaAccount** — allowance, period, and consumption state.
- **LicenseToken** — signed offline claims.
- **AuditEvent** — immutable record of who changed what and why.

**Say aloud:**

> “The source of truth is grants and assignments. The read model is a compiled snapshot. I do not want every request recursively traversing groups, contracts, and overrides.”

---

## 3. API or system interface (~5 minutes)

Use REST for control resources and compact gRPC/HTTP for hot product calls. Following [Hello Interview API guidance](https://www.hellointerview.com/learn/system-design/core-concepts/api-design), caller identity comes from authentication, not a body field.

### 3.1 Create a grant

~~~http
POST /v1/organizations/org_42/entitlement-grants
Authorization: Bearer <billing-service-token>
Idempotency-Key: order_9831_line_7
If-Match: "tenant-version-481"

{
  "product": "analytics",
  "feature": "advanced_exports",
  "effect": "ALLOW",
  "valid_from": "2026-12-01T00:00:00Z",
  "valid_until": "2027-12-01T00:00:00Z",
  "source": {"type": "ORDER", "reference": "order_9831"},
  "reason": "Annual enterprise contract"
}
~~~

~~~json
{"grant_id":"gr_01K...","tenant_version":482,"status":"SCHEDULED"}
~~~

If-Match prevents overwriting a newer tenant version. The idempotency key makes billing retries safe.

### 3.2 Emergency suspend

~~~http
POST /v1/organizations/org_42/suspensions
Authorization: Bearer <security-admin-token>
Idempotency-Key: incident_INC-8192

{
  "scope": {"product": "analytics"},
  "effective_at": "2026-11-29T05:13:00Z",
  "reason_code": "SECURITY_INCIDENT"
}
~~~

~~~json
{
  "suspension_id":"sus_01K...",
  "tenant_version":483,
  "revocation_epoch":19,
  "propagation_deadline":"2026-11-29T05:13:10Z"
}
~~~

A narrow security role may increase the revoke epoch. This endpoint has an independently measured propagation SLO.

### 3.3 Evaluate access

~~~http
POST /v1/entitlements:evaluate
Authorization: Bearer <product-service-token>

{
  "subject_token": "signed-user-context",
  "organization_id": "org_42",
  "checks": [
    {"product":"analytics","feature":"advanced_exports",
     "resource":{"project_id":"prj_9"}},
    {"product":"analytics","feature":"monthly_export_rows"}
  ]
}
~~~

~~~json
{
  "decisions": [
    {
      "feature":"advanced_exports",
      "allowed":true,
      "reason":"ORG_PLAN",
      "snapshot_version":482,
      "expires_at":"2026-11-29T05:14:00Z"
    },
    {
      "feature":"monthly_export_rows",
      "allowed":true,
      "limit":10000000,
      "remaining_approximate":7812291,
      "snapshot_version":482
    }
  ],
  "revocation_epoch":18
}
~~~

The principal is validated from the signed subject token. Batching amortizes network overhead. Reason and versions make decisions debuggable.

### 3.4 Reserve quota

~~~http
POST /v1/quota-accounts/org_42:reserve
Authorization: Bearer <product-service-token>
Idempotency-Key: export_job_771_attempt_1

{
  "feature":"monthly_export_rows",
  "amount":250000,
  "reservation_ttl_seconds":900
}
~~~

~~~json
{
  "reservation_id":"qres_01K...",
  "granted":true,
  "amount":250000,
  "remaining_after_reservation":7562291,
  "quota_version":911827
}
~~~

The caller later commits actual usage or releases unused capacity. Reserve is safer than “check then increment,” which races.

### 3.5 Issue an offline license

~~~http
POST /v1/organizations/org_42/offline-licenses
Authorization: Bearer <license-admin-token>

{
  "device_public_key_thumbprint":"sha256:...",
  "products":["edge_desktop"],
  "requested_validity_seconds":604800
}
~~~

The response is a signed token containing selected claims, device binding, snapshot version, revoke epoch, issuance/expiry, and signing key ID.

### Interface mapping

| Requirement | Interface |
|---|---|
| Grant/revoke | grant resource and suspension endpoint |
| Evaluate | batched evaluate API or signed snapshot |
| Quota | reserve, commit, release |
| Offline | license issue and refresh |

---

## 4. Data flow

1. Billing/admin commits a source mutation.
2. The transaction appends audit and an outbox record.
3. The outbox publishes EntitlementSourceChanged(tenant, version).
4. A compiler loads relevant grants, assignments, groups, feature definitions, and precedence.
5. It produces an immutable deterministic snapshot.
6. Regional distributors update L2 caches and push version watermarks.
7. Product SDKs call an evaluator or evaluate a short-lived signed subset locally.
8. Emergency suspension additionally enters a high-priority deny stream.

**Say aloud:**

> “Mutation success means source, audit, and outbox committed. Evaluation catches up through compiled snapshots. Emergency deny uses a smaller priority channel so security revoke is not blocked behind normal recompilation.”

---

## 5. High-level design (~10–15 minutes)

### Baseline architecture

~~~mermaid
flowchart TB
    A["Billing and admins"] --> C["Entitlement control API"]
    C --> S["Source DB and audit"]
    S --> O["Transactional outbox"]
    O --> M["Snapshot compiler"]
    M --> P["Snapshot store and stream"]
    P --> E["Regional evaluators and caches"]
    R["Product services"] --> E
    R --> Q["Quota service"]
    Q --> D["Sharded quota store"]
    E --> V["Emergency deny map"]
~~~

### Operation 1: mutate grants

The gateway authenticates the caller, derives actor/roles, validates product keys, and routes the tenant to its control-plane shard.

In one serializable transaction the control service:

1. verifies If-Match;
2. checks the idempotency key;
3. inserts or supersedes the grant;
4. increments tenant_version;
5. appends audit;
6. inserts an outbox record;
7. commits before responding.

~~~text
EntitlementGrant
  grant_id, tenant_id
  grantee_type, grantee_id
  product_key, feature_key
  effect, value?
  scope_expression?
  valid_from, valid_until?
  precedence
  source_type, source_reference
  supersedes_grant_id?
  created_by_actor, created_at
  source_version

TenantVersion
  tenant_id
  current_version
  revocation_epoch
  suspended
  home_region

AuditEvent
  audit_id, tenant_id
  actor_id_from_auth
  action
  before_hash, after_hash
  reason, request_id
  committed_version, committed_at
~~~

Use distributed SQL or sharded relational storage. This path needs uniqueness, transactions, conditional versions, idempotency, and atomic audit/outbox writes. Partition by tenant.

### Operation 2: compile snapshots

Outbox events are keyed by tenant so one worker processes that tenant in order. Compilation resolves direct grants, organization plans, group/user assignments, deny precedence, scheduled validity, bundle expansion, resource scopes, and feature failure policy.

The compiler is deterministic. Given source version N, catalog version P, and compiler version C, it produces identical bytes and checksum.

~~~text
EntitlementSnapshot
  tenant_id
  snapshot_version
  source_version
  compiler_version
  product_catalog_version
  revocation_epoch
  effective_from
  compiled_feature_rules
  principal_deltas
  fail_policy_by_feature
  checksum, created_at
~~~

Store immutable snapshot blobs and a strongly consistent latest-version pointer. Publish tenant, version, checksum, and object reference.

Compilation shifts work from the 2M/s read path to the 2K/s write path.

### Operation 3: evaluate

The nearest evaluator:

1. validates product identity and subject token;
2. checks L1 process cache;
3. checks regional L2 on miss;
4. fetches immutable snapshot if needed;
5. checks emergency denies;
6. evaluates compiled rules with resource context;
7. returns decision, reason, version, epoch, and expiry.

~~~text
snapshot:{tenant}:{version}
latest:{tenant} -> version
principal-delta:{tenant}:{principal}:{version}
emergency-deny:{tenant}:{epoch}
~~~

Immutable versioned keys avoid stale overwrite. Latest changes monotonically. L1 uses a short TTL and bounded admission; L2 holds the broader regional set. Last-known snapshots remain usable only until each feature’s maximum age.

### Operation 4: quota

The entitlement result identifies quota account and limit, but does not authorize consumption. The quota service hashes account ID to an authority shard.

An atomic reservation:

1. checks idempotency;
2. conditionally locks/updates the account;
3. verifies consumed + reserved + request <= allowance;
4. creates a reservation with expiry;
5. returns remaining capacity.

~~~text
QuotaAccount
  quota_account_id, tenant_id
  feature_key
  period_start, period_end
  allowance, consumed, reserved
  strategy
  version

QuotaReservation
  reservation_id
  quota_account_id
  idempotency_key
  requested_amount
  committed_amount?
  status, expires_at, created_at
~~~

A sweeper releases expired reservations with idempotent compare-and-set. Start with one logical authority per account; regional leases come in the deep dive.

### Operation 5: offline licenses

The license service filters current snapshot claims to features allowed offline, binds them to a device public key, and asks an HSM-backed signer to sign.

~~~text
LicenseTokenClaims
  token_id, tenant_id
  device_key_thumbprint
  product_feature_claims
  snapshot_version
  revocation_epoch
  issued_at, not_before, expires_at
  offline_max_age
  key_id
~~~

The application validates signature, product audience, time, and device proof locally. Seven days is the absolute maximum; strict features may allow only hours or no offline use.

### Completeness checkpoint

- mutations and audit work;
- snapshots compile/distribute;
- checks are fast;
- quota avoids check-then-act;
- offline clients get bounded signed claims.

Now harden the risky assumptions.

---

## 6. Deep dives (~10–15 minutes)

### Deep dive 1: cache correctness and 10-second revocation

#### Baseline break

A 60-second L1 TTL violates emergency revoke. Purging all snapshots on every ordinary update creates storms. Push-only invalidation can be missed. Mutating one cache key allows a delayed old message to overwrite a new value.

#### Compare approaches

| Approach | Benefit | Cost |
|---|---|---|
| Tiny TTL everywhere | Simple bound | Cache churn and source load |
| Push only | Fast | Missed by disconnected instances |
| Poll every check | Fresh | Adds a hop and defeats local reads |
| Versioned snapshots + deny overlay | Fast positives, tight negatives | Two layers |

#### Selection

Ordinary changes use immutable versioned snapshots, compare-if-greater latest pointers, push watermarks, and periodic polling/TTL repair.

Emergency changes increment a revocation epoch in the control transaction and publish a compact deny record to a high-priority replicated stream. Evaluators keep this map in memory. A strict feature rejects an allow derived from an older epoch. If the evaluator cannot prove revoke-feed freshness, that feature fails closed.

~~~mermaid
flowchart LR
    C["Control transaction"] --> S["Snapshot pipeline"]
    C --> R["Priority revoke stream"]
    S --> E["Versioned cache"]
    R --> D["Deny overlay"]
    E --> X["Decision"]
    D --> X
~~~

Feature definitions carry policy:

~~~text
FeatureDefinition
  feature_key
  default_effect
  failure_mode
  max_snapshot_age
  max_revocation_age
  offline_allowed
  quota_strategy
~~~

A regulated export fails closed; a dashboard theme may use last-known for 30 minutes; a trial banner may fail open.

For stampedes: stale-while-safe refresh, single-flight loading, TTL jitter, prefetch changed tenants, and protect the snapshot store. Never evict emergency denies under ordinary pressure.

Failure modes:

- missed invalidation: polling repairs;
- out-of-order update: compare-if-greater;
- corrupt snapshot: checksum fails and prior safe version remains;
- revoke lag: strict decisions fail closed;
- compiler lag: ordinary upgrades delay, but control source stays correct.

Observe commit-to-snapshot time, regional version age, revoke p99/max, decisions by snapshot age, fail-closed count, cache hit rates, checksum failures, and distribution backlog.

**Say aloud:**

> “I do not shrink every TTL to solve revoke. Positive policy is an immutable cached snapshot. A small deny overlay with a monotonic epoch overrides stale allows. Strict features fail closed if that overlay is not provably fresh.”

### Deep dive 2: quota at 200,000 operations/s

#### Baseline break

One authority per account is exact but adds WAN latency and can become hot. Eventual counters have unbounded overshoot. Check-then-increment races. A retry after timeout can double-charge.

#### Alternatives

| Method | Correctness | Tradeoff |
|---|---|---|
| Strong central counter | Exact | WAN and hot-key limit |
| Eventual regional counters | Available | Unbounded overshoot |
| Escrow/regional leases | Bounded | Reconciliation and stranded units |
| Approximate sampling | Cheap | Only soft limits |

#### Select by quota class

1. Hard scarce quota: sharded atomic reservations.
2. High-rate bounded quota: escrowed regional leases.
3. Soft usage threshold: approximate local counters plus aggregation.

Escrow divides the global invariant into locally spendable rights. If allowance is 10M and regions receive 4M, 3M, and 2M, the remaining 1M stays central. A partitioned region cannot exceed its lease.

~~~text
QuotaLease
  lease_id
  quota_account_id
  region
  granted_units
  consumed_units
  lease_epoch
  expires_at
  status
~~~

The global authority grants fenced leases, transfers only proven unspent rights, holds safety reserve, and rejects stale-epoch reports. Regional services reserve atomically against local leases and request refill early.

Lease size trades availability against stranded capacity. If the overshoot/stranding budget is 10,000 units, use 2,000-unit chunks and cap simultaneous outstanding refills to five. Never reissue unconfirmed units merely because a wall-clock timeout passed; fencing must prove the old holder cannot spend.

Reservation state:

~~~mermaid
stateDiagram-v2
    [*] --> ACTIVE
    ACTIVE --> COMMITTED
    ACTIVE --> RELEASED
    ACTIVE --> EXPIRED
    COMMITTED --> [*]
    RELEASED --> [*]
    EXPIRED --> [*]
~~~

Transitions are compare-and-set. The idempotency key returns the original result on retry.

Period boundaries use new account keys rather than resetting a counter in place. Late commits refer to the original reservation period.

Failures:

- hot account: leases or dedicated shard;
- global lease authority down: spend existing lease, then reject hard quota;
- sweeper lag: conservative reserved capacity hurts availability, not correctness;
- reconciliation mismatch: freeze refills and replay reservation journal.

Observe reserve latency, rejection reason, idempotency hits, hot keys, lease remaining, refill time, stranded units, expiry lag, and drift.

**Say aloud:**

> “Hard quota cannot be an eventual increment. I start with atomic reservations. For globally hot accounts, I distribute escrowed rights. That trades stranded capacity for regional latency while mathematically bounding total spend.”

### Deep dive 3: multi-region control and offline safety

#### Baseline break

Independent regional writers create conflicting contract versions. One writer region creates an outage dependency. Offline clients cannot learn revoke state. Signing-key compromise has a large blast radius.

#### Control-plane alternatives

| Model | Benefit | Cost |
|---|---|---|
| One write region | Simple | Region dependency |
| Active-active last-write-wins | Available | Incorrect contract history |
| Tenant home group with consensus | Strong order, scalable | WAN mutation latency |

Choose tenant-sharded consensus groups across three regions. Mutations commit to quorum before acknowledgement, giving RPO 0. Reads never wait for this quorum.

During partition, the minority rejects mutations. That is intentional. For security emergencies, a separate highly available kill switch may add temporary denies only; it cannot grant access. Monotonic deny is safer than arbitrary edits during partition.

#### Offline impossibility and mitigation

A disconnected device cannot receive immediate revoke. Say this plainly.

- seven-day absolute maximum, shorter by feature;
- bind token to device public key;
- exclude destructive, regulated, and high-cost features;
- require online heartbeat for higher-risk tiers;
- store highest seen revoke epoch and reject rollback;
- use secure clock/rollback resistance where available;
- check token deny list upon reconnect.

If the business requires 10-second revocation, that feature is online-only.

#### Signing lifecycle

- HSM-backed private keys;
- separate keys per environment and risk domain;
- distribute next public key before rotation;
- short-lived leaf keys certified by offline root;
- key ID in each token;
- emergency stop-issuance and key-revoke procedure;
- dual-control administration and immutable audit.

Do not reuse one signing key for offline licenses and unrelated tokens.

#### Recovery tests

- kill a control leader and verify tenant versions;
- partition one region and confirm minority mutations reject;
- lose distribution and verify watermark repair;
- rotate keys across old/new clients;
- simulate clock rollback and copied token;
- replay source changes and reproduce snapshot checksums;
- measure revoke propagation in all regions.

Observe quorum latency, version gaps, compiler checksum mismatch, deny-epoch age, license expiry horizon, HSM errors, key adoption, and audit archive completeness.

**Say aloud:**

> “I pay cross-region consensus cost only on rare control writes. Offline revoke has a fundamental bound: disconnected clients cannot learn new facts. Therefore expiry and feature policy define risk; ten-second-revoke features remain online-only.”

---

## 7. Final design, requirements check, follow-ups, and pitfalls

### Concise final design

~~~mermaid
flowchart TB
    A["Trusted mutation clients"] --> C["Quorum control plane"]
    C --> B["Grants, audit, outbox"]
    B --> P["Snapshot compiler"]
    P --> S["Immutable distribution"]
    S --> E["Regional/local evaluators"]
    C --> R["Priority revoke overlay"]
    R --> E
    X["Product services"] --> E
    X --> Q["Quota authorities"]
    Q --> L["Regional escrow leases"]
    E --> O["Offline licenses"]
~~~

The control plane serializes tenant mutations through cross-region quorum and atomically records audit/outbox. Deterministic compilers produce immutable versioned snapshots. Regional evaluators serve from L1/L2 memory and update latest pointers monotonically. A priority deny overlay supplies sub-10-second revoke. Quota uses reservations and bounded escrow leases. Offline tokens contain selected claims, device binding, expiry, and revoke epoch.

### Requirements check

| Requirement | Evidence |
|---|---|
| Manage grants/revokes | Serializable mutation, idempotency, audit, outbox |
| Evaluate access | Compiled snapshots, local caches, decision reasons |
| Consume quota | Atomic reservations, period keys, escrow leases |
| 2M checks/s | Memory evaluation and batching |
| p99 under 20 ms | No control DB on hit path |
| 10-second revoke | Priority deny stream and fail-closed epoch |
| 99.999% decisions | Multi-region evaluators and feature failure policy |
| RPO 0 mutations | Cross-region quorum before acknowledge |
| Offline 7 days | Signed device-bound risk-filtered claims |
| Bounded quota | Single authority or escrow rights |

### Strong close

> “The architecture separates source policy from compiled decisions. WAN consensus applies only to rare mutations; two million checks per second are local memory operations. Immutable versions make caches safe, a deny overlay closes the revoke gap, and escrow bounds quota. The explicit tradeoff is that offline and fail-open modes cannot provide immediate revocation, so every feature declares its freshness and failure contract.”

## Interviewer follow-ups with strong answers

### Why not query a generic policy engine every time?

It may evaluate compiled rules, but should not fetch groups and contracts on every check. At 2M/s, network traversal dominates. Compile once per change and evaluate locally with explicit compiler/evaluator versions.

### How do deny and allow precedence work?

Version it centrally. Example: emergency suspension, explicit scoped deny, user override, add-on, organization plan, default. Reject ambiguous equal-precedence conflicts or resolve deterministically. Return the winning reason.

### Why is remaining quota approximate in evaluate?

It is for UI only. Only reserve makes an atomic capacity decision. This prevents check-then-act races.

### What if the compiler is buggy?

Source grants remain authoritative. Shadow the new compiler, compare decisions/checksums, canary tenants, and roll the latest pointer back to a prior immutable snapshot while rebuilding.

### Can a revoked user use an old local snapshot?

Only within ordinary staleness for permissive features. Security revoke is checked through the independent deny epoch. Strict features reject if epoch freshness is unknown. Offline clients are bounded by token expiry.

### How do you handle millions of memberships?

Compile organization rules once and store membership as versioned principal deltas or compressed sets. Large dynamic groups may use trusted attributes. Enforce snapshot size limits.

### Why separate grant and quota stores?

Workloads differ. Grants need rich serializable validation at 2K/s. Quota needs high-rate per-key atomics at 200K/s. Choose storage by access pattern.

### How are billing retries deduplicated?

Scope idempotency key to caller and tenant, store request hash/result in the transaction, and reject key reuse with a different payload. Also uniquely constrain order/line references.

### What if one region has no lease but another has spare quota?

Refill or safely transfer via global authority. Until then, hard quota may reject despite spare global capacity. That stranded capacity is the price of partition-safe boundedness.

### How do scheduled grants activate on time?

Snapshots contain not-before/expiry, so trusted server time can activate them without an exact-second rebuild. A scheduler recompiles around boundaries. Offline tokens also carry signed time bounds.

### How can a product avoid network calls?

An SDK holds a signed short-lived snapshot subset and deny watermark. It evaluates locally when feature policy permits. Strict checks and quota reservations stay online.

### Is audit truly immutable?

Application rows prohibit update/delete; archive committed ranges to retention-locked cross-account object storage, checksum them, and reconcile sequences. Immutability is a set of controls, not a magical database flag.

### How are entitlement administrators authorized?

Use a separate root identity/authorization path, scoped roles, step-up auth, and dual control for high-risk actions. Do not recursively depend on this service for its root administration.

### What would you build first at startup scale?

One region, PostgreSQL for grants/audit/outbox/quota, a JSON snapshot compiler, Redis L2, and process L1. Preserve idempotency, tenant versions, immutable keys, and feature failure policy. Add consensus, escrow, and HSM offline signing later.

## Common pitfalls

1. Querying the source database on every decision.
2. Confusing authentication with entitlement.
3. One global fail-open/fail-closed rule.
4. Using TTL as the entire revoke design.
5. Mutable snapshot cache keys.
6. Eventually consistent hard quota.
7. Check then increment.
8. Missing idempotency on grants or quota.
9. Claiming immediate offline revoke.
10. One giant snapshot containing every membership.
11. Cross-region consensus on every read.
12. Returning no decision reason/version.
13. Treating audit as ordinary mutable rows.
14. Mixing pricing with enforcement.

## 45-minute delivery map

| Minute | Action |
|---:|---|
| 0–5 | Clarify grants, revoke, quota, offline, scale, failure policy |
| 5–7 | Name grants, assignments, snapshots, quota, license, audit |
| 7–12 | Define mutation, evaluate, reserve, offline interfaces |
| 12–16 | Build quorum mutation with audit/outbox |
| 16–20 | Add deterministic compilation and distribution |
| 20–24 | Add evaluator caches, quota, and license issuance |
| 24–31 | Deep dive cache versions and deny overlay |
| 31–37 | Deep dive reservations and escrow |
| 37–42 | Deep dive consensus and offline limits |
| 42–45 | Check requirements and state tradeoffs |

## Final practice cue

> “Strongly order rare policy changes, compile immutable snapshots, evaluate locally, override stale allows with a fresh deny epoch, and reserve scarce quota atomically. Availability, freshness, and offline capability are feature-specific contracts.”
