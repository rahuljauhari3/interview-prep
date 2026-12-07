# Design a Global Cloud IP Address Management Service

**Difficulty:** Senior  
**Primary themes:** databases, interval allocation, consistency, multi-region control planes, caching, queues, reconciliation, reliability  
**Interview time budget:** roughly 45 minutes  
**Educational walkthrough:** intentionally more detailed than the spoken interview answer

This walkthrough follows the public [Hello Interview system-design delivery framework](https://www.hellointerview.com/learn/system-design/in-a-hurry/delivery): clarify requirements, identify core entities, define the external contract, build the simplest complete design one operation at a time, and use deep dives to harden the important bottlenecks. The problem, dialogue, assumptions, APIs, calculations, and design are original.

---

## Interviewer prompt

> Design a global, multi-tenant IP address management service for a cloud provider. Organizations provision IPv4 and IPv6 CIDR ranges into hierarchical pools, then allocate non-overlapping subnets to resources such as virtual networks, Kubernetes clusters, and data-center fabrics.
>
> The service must handle concurrent allocations from many regions, support release and quarantine before reuse, expose utilization and allocation history, and reconcile its records with the actual cloud resources.

The system is a control plane. It assigns address ranges and publishes allocation events; it does not forward packets or program every router directly.

## Targeted clarifying questions and assumed interviewer answers

**Candidate:** “Does non-overlap apply globally, per customer, or per routing domain?”  
**Interviewer:** “Within a routing scope. Two disconnected scopes may intentionally reuse private space. Allocations inside one scope must never overlap.”

**Candidate:** “Do clients request an exact CIDR, or can they ask for any block of a given prefix length?”  
**Interviewer:** “Support both. Most callers request ‘allocate any `/20` from this pool’; advanced callers may request an exact aligned CIDR.”

**Candidate:** “Do pools form a hierarchy?”  
**Interviewer:** “Yes. An organization may provision `10.0.0.0/8`, delegate `/12` pools to regions, then allocate `/20` networks to projects.”

**Candidate:** “Should creating the cloud network and reserving the CIDR be one atomic transaction?”  
**Interviewer:** “No distributed transaction is available. IPAM reserves first, then an external resource controller creates the network. Design for failures and reconciliation.”

**Candidate:** “Can a released block be reused immediately?”  
**Interviewer:** “No. Default quarantine is 24 hours because routes, DNS, security policies, and caches may still reference it. Policies can extend the delay.”

**Candidate:** “What scale should I assume?”  
**Interviewer:** “Ten million organizations, one billion active allocations, 50,000 allocation or release operations per second globally at peak, and 500,000 read queries per second.”

**Candidate:** “What latency and availability matter?”  
**Interviewer:** “Reads should usually finish within 100 ms. Allocation p99 should be under 500 ms in the pool’s home region. The service should remain available through an availability-zone failure. During a full region partition, it is acceptable to reject writes for affected pools rather than risk overlap.”

**Candidate:** “Do we need IPv4 and IPv6?”  
**Interviewer:** “Yes. Use one conceptual model, but do not assume a 128-bit IPv6 space can be represented by enumerating addresses.”

**Candidate:** “Must the service optimize address packing?”  
**Interviewer:** “Avoid needless fragmentation and support placement strategies, but correctness is more important than finding the mathematically perfect packing.”

**Candidate:** “Can allocations be resized?”  
**Interviewer:** “Not in place for the core design. Allocate a replacement, migrate, then release the old block. You may discuss expansion as a follow-up.”

**Candidate:** “Who is allowed to allocate?”  
**Interviewer:** “Identity comes from workload or user authentication. Tenant, scope, pool, project, quota, and policy authorization must all be enforced.”

## Scope boundary

In scope:

- create routing scopes and hierarchical pools;
- provision one or more CIDRs into a pool;
- allocate any suitable CIDR or reserve an exact CIDR;
- bind a reservation to a cloud resource;
- release, quarantine, and later return space to availability;
- read allocation, pool utilization, and history;
- enforce quotas, placement rules, idempotency, tenancy, and audit;
- publish durable events and reconcile with resource inventories.

Out of scope for the core design:

- packet forwarding, BGP, route-table programming, or SDN data-plane convergence;
- assigning individual host IP addresses through DHCP;
- public Regional Internet Registry workflows and legal ownership transfer;
- NAT gateway design;
- automatically renumbering running networks;
- optimizing arbitrary non-CIDR intervals.

> **What I would say aloud:** “The key invariant is scoped non-overlap. I’m designing a strongly consistent allocator and lifecycle control plane, not a router. I will prefer write unavailability over two active resources receiving overlapping prefixes.”

---

# 1. Requirements (~5 minutes)

## 1.1 Core functional requirements

Prioritize three:

1. **Manage hierarchical address pools.** An authorized administrator creates a routing scope, provisions CIDRs, delegates child pools, and attaches rules such as allowed prefix lengths, regions, project tags, and quarantine duration.
2. **Allocate and release without overlap.** A caller requests either an exact CIDR or any block of a prefix length. The service atomically reserves one valid block, supports idempotent retries, binds it to a resource, and moves released blocks through quarantine before reuse.
3. **Read, audit, and reconcile state.** Clients query allocations and utilization; operators inspect immutable history; background reconcilers compare IPAM state with actual resources and repair or flag drift.

Secondary requirements:

- dry-run placement explaining why a request would or would not fit;
- reserve blocks for future expansion;
- usage thresholds and low-capacity alerts;
- bulk import of existing networks with overlap detection;
- asynchronous event subscriptions for resource controllers and analytics.

## 1.2 Quantified non-functional requirements

1. **Correctness:** within a routing scope, two `RESERVED` or `ACTIVE` allocations must never overlap. Allocation state transitions and idempotency are strongly consistent. Stale availability displays are permitted but stale writes are not.
2. **Scale:** one billion active allocations; 50,000 allocation/release writes per second globally; 500,000 reads per second; up to one million allocations in a very large pool; both 32-bit IPv4 and 128-bit IPv6 prefixes.
3. **Latency:** same-home-region allocation p99 under 500 ms; allocation reads p99 under 100 ms; pool utilization p99 under 200 ms and at most 30 seconds stale; change events normally visible within 5 seconds.
4. **Availability:** read APIs 99.99%; mutation APIs 99.95%. Survive a database node or availability-zone loss without violating overlap safety. Under uncertain cross-region ownership, fail closed for writes to the affected pool.
5. **Durability and recovery:** committed allocation loss probability below 1 in 100 million; recovery-point objective near zero for authoritative records; recovery-time objective under 15 minutes for a regional control-plane failure.
6. **Lifecycle:** released blocks remain quarantined for 24 hours by default; reconciliation detects most resource/IPAM drift within 10 minutes; audit history retained for seven years.

## 1.3 Scale estimates that change design choices

### Authoritative metadata size

Assume 1 billion active and historical hot allocation records, averaging 350 bytes for keys, prefix bounds, state, owner, versions, timestamps, and index overhead:

\[
10^9 \times 350\ \text{bytes} = 350\ \text{GB}
\]

With three replicas and secondary indexes, budget roughly 1.5–2 TB. This is large but manageable in a sharded relational or distributed SQL system. The challenge is not raw bytes; it is transaction contention on popular pools.

### Read versus write path

At 500,000 reads/s and a 95% cache hit rate:

\[
500{,}000 \times 5\% = 25{,}000\ \text{database reads/s}
\]

Caching allocation-by-ID, resource bindings, policy snapshots, and utilization rollups materially protects the database. We do **not** cache-and-commit availability decisions because two callers could allocate the same stale free block.

### Prefix representation

An IPv6 `/48` contains:

\[
2^{128-48}=2^{80}
\]

addresses. Enumeration is impossible. Store normalized `(family, start_128, prefix_length)` and operate on prefix intervals or a binary trie. A prefix of length `p` covers an aligned interval of size `2^(bits-p)`.

### Hot-pool contention

If 10% of global writes target one popular pool, that pool sees 5,000 mutations/s. Serializing every allocation through one row lock or one leader transaction is a bottleneck. The design needs pre-partitioned allocation units or delegated subpools while retaining non-overlap guarantees.

### Event volume

At 50,000 mutations/s and about 500 bytes per audit/outbox event:

\[
50{,}000 \times 500 = 25\ \text{MB/s}
\]

A durable log handles this comfortably. Audit storage should compact old records into immutable object-store files rather than keeping seven years in the OLTP database.

> **What I would say aloud:** “The estimates tell me that metadata size is manageable, but a single popular pool can be a serialization hotspot. I’ll keep exact allocation in transactions, cache reads and summaries, and introduce delegated allocation shards only in the deep dive.”

## 1.4 Consistency and availability contract

| Operation | Consistency | Availability behavior |
|---|---|---|
| Allocate or reserve exact CIDR | Serializable within the allocation authority | Reject or retry when authoritative quorum/owner is uncertain |
| Release or bind resource | Linearizable state transition per allocation | Retry safely using idempotency key and version |
| Pool/policy update | Strongly consistent | New allocations use one committed policy version |
| Get allocation by ID | Read-your-writes for caller; otherwise may use follower/cache | Fall back to authoritative read when token requires freshness |
| Search/list allocations | Snapshot or eventual | Pagination may be slightly stale but never fabricates an allocation |
| Utilization/forecast | Eventual, ≤30 seconds stale | Serve rollup cache during analytics lag |
| Audit history | Append-only and durable | May appear a few seconds after the transaction |
| Reconciliation status | Eventual | Drift is surfaced, not silently overwritten |

CAP is not a single switch for the entire product. Allocation safety is consistency-favoring; dashboards and search are availability-favoring.

---

# 2. Core entities (~2 minutes)

- **Tenant** — organization, quota, billing, and authorization boundary.
- **RoutingScope** — a network domain inside which active prefixes may not overlap.
- **AddressPool** — hierarchical allocation container with policy and one or more provisioned CIDRs.
- **PoolPrefix** — a CIDR owned by a pool, either provisioned from outside or delegated by a parent pool.
- **Allocation** — a reserved or active CIDR assigned to a request, child pool, or resource.
- **ResourceBinding** — association between an allocation and an external cloud resource.
- **Quarantine** — a released CIDR that is temporarily unavailable for reuse.
- **AllocationRequest** — durable idempotency and workflow record for one mutation.
- **PolicyVersion** — immutable allowed prefix lengths, placement, tags, quotas, and quarantine rules.
- **AuditEvent** — append-only record of actor, intent, previous state, new state, and reason.

The important nouns are **scope**, **pool**, and **allocation**. A pool organizes capacity; an allocation consumes capacity; the scope defines the overlap boundary.

> **What I would say aloud:** “I separate a pool’s provisioned prefixes from allocations. That lets a parent delegate a prefix to a child pool using the same allocation invariant used for a resource.”

---

# 3. API and system interface (~5 minutes)

Use REST for the public control plane and events for asynchronous integration. Identity and tenant come from verified authentication claims, not request bodies.

## 3.1 Create a pool — FR1

```http
POST /v1/scopes/scope_corp/pools
Authorization: Bearer <token>
Idempotency-Key: 01K...
Content-Type: application/json

{
  "name": "us-east-production",
  "parent_pool_id": "pool_global_private",
  "requested_prefixes": [
    {"family": "IPV4", "prefix_length": 12},
    {"family": "IPV6", "prefix_length": 48}
  ],
  "policy": {
    "allowed_allocation_prefix_lengths": {
      "IPV4": {"min": 20, "max": 28},
      "IPV6": {"min": 56, "max": 64}
    },
    "required_tags": {"region": "us-east", "environment": "prod"},
    "quarantine_seconds": 86400,
    "placement": "LOWEST_ADDRESS_FIRST"
  }
}
```

```json
{
  "pool_id": "pool_ue1_prod",
  "state": "PROVISIONING",
  "request_id": "req_501"
}
```

Creating a child pool may require allocating CIDRs from its parent, so it uses the same durable workflow as a resource allocation.

## 3.2 Allocate any suitable CIDR — FR2

```http
POST /v1/pools/pool_ue1_prod/allocations
Authorization: Bearer <token>
Idempotency-Key: create-vpc-7f91

{
  "prefix_length": 20,
  "family": "IPV4",
  "purpose": "VIRTUAL_NETWORK",
  "project_id": "project_payments",
  "tags": {"region": "us-east", "environment": "prod"},
  "client_reference": "vpc-create-7f91",
  "lease_seconds": 900
}
```

```json
{
  "allocation_id": "alloc_a72",
  "cidr": "10.48.32.0/20",
  "state": "RESERVED",
  "lease_expires_at": "2026-12-07T05:15:00Z",
  "version": 1
}
```

`Idempotency-Key` is scoped to authenticated tenant plus operation. Repeating the same key and semantically identical request returns the same allocation. Reusing it with a different payload returns `409 Conflict`.

The optional short reservation lease prevents abandoned create workflows from holding capacity forever. Lease expiry does not immediately free the CIDR; it moves through reconciliation and quarantine.

## 3.3 Reserve an exact CIDR

```http
POST /v1/pools/pool_ue1_prod/allocations
Idempotency-Key: reserve-db-network-4

{
  "requested_cidr": "10.48.64.0/21",
  "purpose": "RESERVATION",
  "project_id": "project_database",
  "tags": {"region": "us-east", "environment": "prod"}
}
```

Possible conflict response:

```json
{
  "code": "CIDR_UNAVAILABLE",
  "message": "Requested prefix overlaps unavailable space",
  "conflict": {
    "type": "ACTIVE_ALLOCATION",
    "overlapping_cidr": "10.48.68.0/22"
  }
}
```

Do not reveal another tenant’s resource details. Within the same authorized scope, the API may expose the conflicting prefix and owner according to role.

## 3.4 Bind reservation to a resource

```http
PUT /v1/allocations/alloc_a72/binding
If-Match: "allocation-version-1"
Idempotency-Key: bind-vpc-983

{
  "resource_type": "VIRTUAL_NETWORK",
  "resource_id": "vpc_983",
  "resource_region": "us-east-1",
  "resource_generation": "7"
}
```

```json
{
  "allocation_id": "alloc_a72",
  "cidr": "10.48.32.0/20",
  "state": "ACTIVE",
  "version": 2
}
```

The caller must prove ownership of the resource or use a trusted workload identity. An arbitrary resource ID is not accepted.

## 3.5 Release an allocation

```http
POST /v1/allocations/alloc_a72/transitions
If-Match: "allocation-version-2"
Idempotency-Key: delete-vpc-983

{
  "to": "RELEASING",
  "reason": "RESOURCE_DELETED",
  "resource_generation": "8"
}
```

```json
{
  "allocation_id": "alloc_a72",
  "state": "QUARANTINED",
  "quarantine_until": "2026-12-08T05:03:00Z",
  "version": 3
}
```

The service checks resource deletion or waits for a trusted controller event. A user cannot free an active subnet merely to steal its CIDR for a second resource.

## 3.6 Read pool state — FR3

```http
GET /v1/pools/pool_ue1_prod?consistency=EVENTUAL
```

```json
{
  "pool_id": "pool_ue1_prod",
  "scope_id": "scope_corp",
  "state": "ACTIVE",
  "policy_version": 12,
  "prefixes": ["10.48.0.0/12", "2001:db8:1200::/48"],
  "utilization": {
    "ipv4_allocated_addresses": 6291456,
    "ipv4_available_addresses": 10485760,
    "largest_available_block": "/17",
    "fragmentation_score": 0.18,
    "as_of": "2026-12-07T05:03:10Z"
  }
}
```

Allocation lookup:

```http
GET /v1/allocations/alloc_a72
```

List with stable cursor pagination:

```http
GET /v1/pools/pool_ue1_prod/allocations?state=ACTIVE&limit=100&cursor=...
```

## 3.7 Dry-run placement

```http
POST /v1/pools/pool_ue1_prod/allocation-plans

{
  "family": "IPV4",
  "prefix_length": 18,
  "tags": {"region": "us-east", "environment": "prod"}
}
```

```json
{
  "feasible": true,
  "candidate_cidr": "10.55.0.0/18",
  "policy_version": 12,
  "expires_at": "2026-12-07T05:03:35Z",
  "warning": "PLAN_IS_NOT_A_RESERVATION"
}
```

A plan is advisory. A later allocation may select a different block because concurrent writes can consume the candidate.

---

# 4. Optional data flow

A short flow is useful because resource creation is a saga across IPAM and an external cloud controller.

## Allocation and binding flow

1. Client submits an idempotent allocation request.
2. API authenticates identity, derives tenant, and authorizes scope/pool/project.
3. Allocator validates immutable policy version and quota.
4. Authoritative transaction selects and reserves one non-overlapping prefix.
5. Transaction also writes request outcome, audit data, and an outbox event.
6. API returns the reservation.
7. External controller creates the virtual network using that CIDR.
8. Controller binds the allocation to the verified resource.
9. Outbox consumers update caches, utilization rollups, search indexes, alerts, and history.

## Release flow

1. Resource controller requests release or emits a deletion event.
2. IPAM verifies resource identity/generation and moves allocation to `RELEASING`.
3. Reconciler confirms the resource and routes are gone.
4. Allocation moves to `QUARANTINED` until a policy-defined deadline.
5. A timer worker claims the due quarantine row and, in an authoritative transaction, returns the prefix to free space.
6. Events invalidate caches and update utilization.

> **What I would say aloud:** “Allocation and cloud-resource creation cannot be one transaction. I reserve first, create externally, bind afterward, and rely on leases plus reconciliation to clean abandoned reservations without ever double-allocating.”

---

# 5. High-level design (~10–15 minutes)

Build the simplest complete working system one API operation at a time.

## 5.1 Compact baseline architecture

```mermaid
flowchart TB
    C["Cloud controller / operator"] --> G["Global API gateway"]
    G --> A["IPAM API + authorization"]
    A --> D[("Authoritative allocation DB")]
    A --> K[("Read cache")]

    D --> O["Transactional outbox relay"]
    O --> Q[("Durable event log")]
    Q --> U["Utilization + search projections"]
    Q --> H["Audit history archiver"]
    Q --> V["Resource reconciler"]

    U --> K
    V --> R["Cloud resource inventory"]
    V --> D
```

The authoritative database is on the mutation path. Cache and projections accelerate reads but never grant a CIDR.

## 5.2 Operation 1: create a scope and pool

The **global API gateway** authenticates user or workload identity and routes the request to the pool’s home region. The **IPAM API** derives `tenant_id`, checks organization roles, evaluates quota, and canonicalizes every CIDR.

Canonicalization rules include:

- validate address family and prefix length;
- zero all host bits;
- represent the address as a 128-bit unsigned value; map IPv4 into a separate family, not an overlapping IPv6 namespace;
- calculate inclusive start and exclusive end;
- reject a child prefix not contained in its parent;
- reject overlapping provisioned prefixes within one pool unless they represent the same idempotent request.

Relevant fields emerge at the database boundary:

```text
RoutingScope(
  tenant_id, scope_id, name, scope_type,
  home_region, state, version, created_at
)

AddressPool(
  tenant_id, scope_id, pool_id, parent_pool_id,
  home_region, state, current_policy_version,
  allocation_shard_count, version, created_at
)

PoolPrefix(
  tenant_id, scope_id, pool_id, family,
  start_hi, start_lo, prefix_length,
  end_hi, end_lo, source_allocation_id, state
)

PolicyVersion(
  tenant_id, pool_id, version,
  allowed_prefix_lengths, required_tags,
  placement_strategy, quarantine_seconds,
  quota_ref, created_by, created_at
)
```

For IPv6, `start_hi/start_lo` and `end_hi/end_lo` are two unsigned 64-bit words or native 128-bit numeric values. End may require a sentinel for the end of the full address space.

Creating a top-level pool provisions externally owned CIDRs after validation. Creating a child pool calls the same allocator used by resources and creates an allocation with purpose `CHILD_POOL`. The child becomes `ACTIVE` only when all requested parent allocations commit.

One transaction writes pool metadata, allocation request outcome, audit row, and outbox row. This prevents a pool from existing without its delegation event or vice versa.

## 5.3 Operation 2: allocate one prefix

Start with a correctness-first design using a relational transaction per pool partition.

The **Allocation Service** performs:

1. Look up `(tenant_id, idempotency_key)`.
2. If a completed request exists with the same payload digest, return its allocation.
3. Load the pool and its committed policy version.
4. Check tags, prefix length, project quota, and pool state.
5. Select one aligned free prefix.
6. Atomically mark that prefix unavailable and insert the allocation.
7. Insert request outcome, audit entry, and outbox entry.
8. Commit and return.

Relevant records:

```text
AllocationRequest(
  tenant_id, idempotency_key, operation,
  payload_digest, pool_id, state,
  allocation_id, response_digest,
  created_at, expires_at
)

Allocation(
  tenant_id, scope_id, pool_id, allocation_id,
  family, start_hi, start_lo, prefix_length,
  end_hi, end_lo, purpose, project_id,
  state, policy_version, lease_expires_at,
  quarantine_until, version, created_at
)

ResourceBinding(
  tenant_id, allocation_id, resource_type,
  resource_id, resource_region,
  resource_generation, verified_at
)
```

### Simplest free-space model

For an initial moderate-scale pool, store disjoint maximal free prefixes:

```text
FreePrefix(
  tenant_id, pool_id, family,
  start_hi, start_lo, prefix_length,
  allocation_shard, generation
)
```

To allocate `/20` from a free `/16`:

1. transaction locks a suitable free prefix;
2. recursively splits `/16 -> two /17 -> ... -> two /20`;
3. chooses one `/20` according to placement policy;
4. retains the unused buddy prefixes as free rows;
5. inserts the allocation and deletes the consumed free row.

This is the **buddy allocation** idea: an aligned prefix splits into two equal child prefixes; two free siblings can merge back into their parent. It maps naturally to CIDR.

For an exact request, calculate its ancestry, find a containing free prefix, split around the requested path, and consume precisely that leaf.

The transaction uses row-level locking or serializable isolation. A database exclusion constraint over interval ranges can serve as a defense-in-depth invariant, but the free-prefix mutation is the primary allocator mechanism.

### Response and state

The allocation begins `RESERVED`. It is already unavailable to other callers. A later verified bind changes it to `ACTIVE` using compare-and-set on `version`.

## 5.4 Operation 3: bind to a resource

The controller calls `PUT /binding` with its workload identity. IPAM verifies:

- authenticated controller is authorized for the project;
- resource exists in the stated region;
- its configured CIDR equals the reserved CIDR;
- resource generation is current;
- reservation has not entered release processing.

A transaction inserts `ResourceBinding`, changes `RESERVED -> ACTIVE`, cancels the reservation-expiry timer, increments allocation version, and writes audit/outbox rows.

If the controller’s response was lost, the idempotency key returns the same binding. If a second resource tries to bind, the unique active binding and state precondition reject it.

## 5.5 Operation 4: release and quarantine

Never delete the allocation row immediately. State transitions are explicit:

```mermaid
stateDiagram-v2
    [*] --> RESERVED
    RESERVED --> ACTIVE: verified bind
    RESERVED --> ABANDONED: lease expired
    ACTIVE --> RELEASING: delete requested
    ABANDONED --> QUARANTINED: reconcile
    RELEASING --> QUARANTINED: resource absent
    QUARANTINED --> RELEASED: timer + final check
    RELEASED --> [*]
```

In `RELEASING`, the prefix remains unavailable. A **Resource Reconciler** queries or consumes the cloud inventory. Once it proves the bound resource generation is gone, it sets `QUARANTINED` with `quarantine_until`.

A delayed queue may wake the release worker, but the database deadline is authoritative. Queues can duplicate or lose a timer notification; a periodic scanner queries due quarantine buckets as a backstop.

At quarantine expiry, one transaction:

1. locks the allocation and validates state/deadline;
2. performs a final resource check or verifies a fresh deletion attestation;
3. changes allocation to `RELEASED`;
4. inserts its CIDR into `FreePrefix`;
5. repeatedly merges it with a free buddy of the same prefix length;
6. emits `PrefixAvailable`.

Historical data moves later to immutable archive storage, but the allocation ID remains resolvable for audit.

## 5.6 Operation 5: read allocations and utilization

Allocation-by-ID and resource-to-allocation lookups are cache-friendly. Use cache-aside with short TTL and event-driven invalidation. Keys always include tenant and scope.

For read-your-writes, the mutation response contains a commit token or allocation version. A subsequent read can request `min_version=2`; if cache/follower is behind, route to the leader or wait briefly.

Utilization is derived asynchronously from allocation events:

```text
PoolUtilization(
  tenant_id, pool_id, family,
  allocated_address_count, reserved_address_count,
  quarantined_address_count, available_address_count,
  largest_free_prefix_length, free_prefix_histogram,
  fragmentation_score, projection_offset, updated_at
)
```

For IPv6, counts may exceed 64 bits; use arbitrary-precision integers or report counts by prefix histogram. Operators often care more about “how many `/56` blocks remain?” than the astronomical raw address count.

List/search APIs read from a denormalized search projection. The exact allocation API reads authoritative state when freshness is required.

## 5.7 Operation 6: publish events and reconcile

The database transaction includes an outbox row:

```text
OutboxEvent(
  shard_id, event_id, tenant_id, aggregate_type,
  aggregate_id, aggregate_version, event_type,
  payload_ref, created_at, published_at
)
```

An outbox relay publishes at least once to a durable event log. Consumers deduplicate by `event_id` or apply only increasing `aggregate_version`.

Consumers include:

- cache invalidator;
- utilization projector;
- search indexer;
- quota accountant;
- audit archiver;
- capacity alerting;
- cloud resource controller;
- reconciliation scheduler.

The **Reconciler** compares three facts:

1. IPAM allocation state;
2. cloud resource inventory and generation;
3. recent controller workflow/request state.

It classifies, rather than blindly mutates:

- `RESERVED_WITHOUT_RESOURCE` — wait for lease, then abandon;
- `RESOURCE_WITHOUT_ALLOCATION` — quarantine the resource from further automation and alert/import;
- `CIDR_MISMATCH` — critical conflict; block new dependent provisioning;
- `ACTIVE_RESOURCE_DELETED` — begin release;
- `RELEASED_BUT_RESOURCE_PRESENT` — severe safety incident; remove prefix from free space immediately and investigate;
- `DUPLICATE_RESOURCE_CIDR` — critical data-plane risk.

---

# 6. Deep dives (~10–15 minutes)

## Deep dive A: fast allocation without overlap or pathological fragmentation

### Where the baseline breaks

The simple `FreePrefix` buddy allocator is correct, but a pool with one million allocations can suffer from:

- row-lock contention on the lowest-address free prefix;
- expensive searches for the requested size;
- many small fragments that cannot satisfy a large request despite high total free capacity;
- exact-CIDR requests colliding with automatic placement;
- database index amplification from repeated split/merge operations.

### Plausible representations

| Representation | Advantages | Problems |
|---|---|---|
| Scan active allocation intervals | Simple storage | Allocation search becomes expensive; race requires range locking |
| Bitmap of smallest units | Fast tests and atomic bits | Huge for IPv6 or fine granularity; mixed sizes need care |
| Binary prefix trie | Natural containment and longest-prefix operations | Pointer-heavy; persistent concurrent updates are complex |
| Buddy free-prefix table | Natural CIDR split/merge; compact for large free ranges | Hot rows; fragmentation and database write churn |
| Pre-delegated allocation shards | Parallel writers and bounded contention | Capacity can be stranded across shards; rebalancing is complex |

### Selection

Use a **hybrid buddy allocator with size-class indexes and delegated shards**.

For each pool and family:

- store disjoint maximal free prefixes;
- index by `(pool_id, shard_id, prefix_length, start)`;
- pre-delegate large non-overlapping parent prefixes to allocation shards;
- route a request deterministically to a few candidate shards based on project/request hash;
- within a shard, perform the split transaction under one shard leader;
- maintain per-size free counts and largest-block summaries as hints, not authority.

An allocation shard is an ownership boundary over a disjoint prefix. Two shard leaders cannot allocate the same address space because their delegated parents do not overlap. This converts one 5,000 writes/s hot pool into, for example, 64 shards averaging 78 writes/s.

### Placement strategies

Support explicit strategies:

- **LOWEST_ADDRESS_FIRST:** deterministic and packs allocations, leaving large free space at the high end;
- **BEST_FIT:** choose the smallest free prefix that can satisfy the request, limiting unnecessary splitting;
- **SPREAD_BY_ZONE:** place tagged projects into different delegated parents for failure-domain or routing policy;
- **RESERVE_ADJACENT:** prefer a location with an available buddy to support likely expansion;
- **RANDOMIZED_CANDIDATES:** choose among several suitable blocks to distribute lock pressure.

The default can be best-fit plus lowest-address tie-break. A tenant can reserve expansion blocks explicitly rather than relying on a heuristic promise.

### Fragmentation

Total free addresses are insufficient as a capacity signal. Track:

- largest free block;
- number of free blocks by prefix length;
- requested-size success rate;
- split and merge rate;
- stranded capacity by allocation shard;
- a fragmentation score such as `1 - largest_free_block / total_free_space`, interpreted carefully.

If one shard lacks a `/18` while another has several, a rebalancer can transfer an entirely free delegated parent between shard owners. Never move active allocations automatically. Shard transfer uses a state machine:

`OWNED -> DRAINING -> FROZEN -> TRANSFERRED -> OWNED`

The old owner stops new allocations, completes in-flight transactions, proves the prefix has no active children, and commits a fencing epoch before the new owner serves it.

### Defense-in-depth overlap check

Even with free-prefix ownership, the transaction checks for interval overlap against authoritative active states. In a database that supports exclusion constraints or serializable range predicates, encode the invariant. This is not a substitute for the allocator, but it turns allocator bugs into transaction failures rather than network conflicts.

### Failure modes

- **Split transaction crashes:** atomic transaction leaves either old free parent or new children plus allocation, never both.
- **Duplicate request on another shard:** global tenant-scoped idempotency record resolves before placement.
- **Stale shard owner:** fencing epoch prevents writes after ownership transfer.
- **Summary says capacity exists but allocation fails:** retry another shard, refresh summary, return a precise capacity error.
- **Exact prefix crosses shard boundary:** reject invalid delegation layout or route to the common parent owner; shards align on CIDR boundaries.

> **What I would say aloud:** “I scale writes by partitioning the scarce resource itself. Each allocator owns disjoint parent prefixes, so parallelism does not weaken overlap safety. Cached size summaries guide placement, but only the shard transaction grants capacity.”

## Deep dive B: multi-region consistency and failover

### Where the baseline breaks

If every region independently allocates from the same global pool using asynchronously replicated state, a network partition can let two regions choose the same CIDR. Last-write-wins cannot repair two already-created networks.

### Plausible approaches

| Approach | Write availability | Safety | Tradeoff |
|---|---:|---:|---|
| Multi-primary eventual replication | High | Unsafe | Concurrent regions can overlap |
| Global consensus for every allocation | Moderate | Strong | Cross-region latency and quorum dependency |
| Single home-region leader per pool | High near home | Strong | Remote writes pay routing latency; home failure needs failover |
| Pre-delegate disjoint regional prefixes | High | Strong within delegation | Can strand capacity; cross-region rebalancing needed |

### Selection

Combine **home-region consensus** with **disjoint regional delegation**.

- Each scope/pool has metadata authority in a home region backed by a three-AZ consensus group.
- Large global parents delegate non-overlapping child prefixes to regional pools.
- Regional allocations transact only within that region’s delegated space.
- Cross-region readers use replicas/caches.
- Changing delegation or pool ownership requires a globally ordered control transaction and fencing epoch.

Most writes therefore avoid cross-continent consensus, while no two regions allocate from the same prefix.

### Region failure

Pool metadata includes `(home_region, owner_epoch, replica_set)`. A disaster-recovery region has synchronous or near-synchronous replicated log/state depending on the required RPO.

Failover process:

1. Confirm the old region is fenced from database and API writes through an external quorum/lease service.
2. Promote the DR replica only with a higher `owner_epoch`.
3. Global routing sends writes to the new owner.
4. Allocation transactions include the epoch; stale owners are rejected by storage.
5. Rebuild caches and resume timer/reconciliation workers from durable checkpoints.

If fencing cannot be proven, reads continue from replicas but writes for that pool fail closed. This meets the explicit consistency-over-availability contract.

### Why not a time-based lease alone?

Clocks and partitions can create ambiguity. A lease helps liveness but storage must still enforce a monotonic fencing token. An old owner with delayed packets cannot commit after a new owner takes over.

### Cross-region pool transfer

To transfer a delegated prefix:

1. mark delegation `DRAINING` under global authority;
2. stop new allocations in source;
3. wait for in-flight transactions and event replication;
4. require no active allocations, or migrate through explicit customer workflow;
5. commit new region plus incremented epoch;
6. activate destination allocator.

Capacity planning should prefer creating regional delegations large enough to avoid frequent transfers. AWS’s public IPAM model similarly describes hierarchical scopes, pools, and allocations; our implementation choices are original, but the domain vocabulary matches real IPAM systems ([AWS IPAM concepts](https://docs.aws.amazon.com/vpc/latest/ipam/how-it-works-ipam.html)).

### Observability

Track leader/owner epoch, consensus latency, replication lag, rejected stale-epoch writes, cross-region routing latency, unavailable pools, failover duration, shard capacity imbalance, and read staleness. Alert immediately if two authorities claim the same ownership epoch.

> **What I would say aloud:** “I do not solve a network partition by merging conflicting CIDRs later. I prevent concurrent authority with disjoint delegation, consensus inside the owner region, and fencing epochs during failover.”

## Deep dive C: lifecycle correctness across IPAM and cloud resources

### Where the baseline breaks

The authoritative allocation transaction cannot atomically create a VPC. Failures produce ambiguous states:

- IPAM reserved a block but the controller crashed before network creation;
- the network exists but binding response was lost;
- a user deleted the network directly, bypassing IPAM;
- a stale delete event arrives after a newer resource generation reused the same resource ID;
- quarantine expired while a route or resource still exists.

Immediate reuse can cause traffic to reach the wrong tenant, which is more serious than leaked capacity.

### Plausible approaches

| Approach | Advantages | Problems |
|---|---|---|
| Distributed transaction across IPAM and every cloud service | Theoretical atomicity | Services and databases do not share one transaction manager |
| Create resource first, register later | Simple controller | Resource can exist with an untracked or conflicting CIDR |
| Reserve first, bind after, compensate/reconcile | Safe capacity ownership | Temporary leaks; requires state machine and workers |

### Selection

Use a **reservation saga**, generation-aware bindings, quarantine, and continuous reconciliation.

#### Reservation lease semantics

`RESERVED` owns the CIDR exclusively. The lease is a cleanup deadline, not permission for another caller to steal it at expiry. When expired:

1. transition to `ABANDONED_PENDING_CHECK`;
2. query resource inventory by client reference, CIDR, project, and workflow ID;
3. if a matching resource exists, repair the binding;
4. otherwise quarantine before release.

This handles a lost bind response without reallocating a live network.

#### Generation-aware deletion

Bindings include immutable resource UID and generation, not only a human-readable name. A deletion event for generation 7 cannot release an allocation bound to generation 9. Transition conditions include allocation version and bound generation.

#### Quarantine and final check

Quarantine absorbs delayed route withdrawal, DNS caches, security-policy propagation, and late events. Before returning a CIDR to free space, the worker checks:

- no active binding in IPAM;
- no resource inventory match;
- no pending create workflow with the allocation/client reference;
- no hold placed by network operations;
- quarantine deadline and policy version satisfied.

If an external inventory is unavailable, extend quarantine rather than reuse blindly.

#### Reconciliation at scale

Do not scan one billion rows continuously. Use layers:

- event-driven reconciliation on resource create/delete and workflow timeout;
- time-bucketed indexes for expiring reservations and quarantine;
- incremental inventory checkpoints per account/region;
- risk-prioritized scans for recently changed or inconsistent items;
- slow full sweeps by partition to prove eventual coverage.

Partition reconciliation work by `(tenant, region, resource_type)` in a durable queue. Jobs are at least once; state transitions are idempotent and version-checked. A dead-letter stream retains repeatedly failing inventory lookups for operator action.

### Drift policy

The reconciler never silently imports or deletes a suspicious active resource. Safe automatic repairs include:

- repair a missing binding when request ID, tenant, CIDR, and resource UID all match;
- advance `RELEASING -> QUARANTINED` when deletion is authoritatively confirmed;
- re-enqueue a missing outbox projection event.

Human approval or incident handling is required for:

- resource exists with unallocated CIDR;
- two resources report one CIDR in the same scope;
- released CIDR still advertised;
- tenant or generation mismatch;
- allocator invariant failure.

### Audit and recovery

Every transition records actor/workload, request ID, previous and new version, policy version, reason, and evidence reference. Daily audit partitions are hashed, signed, and archived to retention-locked object storage.

During disaster recovery, rebuild projections from authoritative allocation snapshots plus the ordered mutation log. Reconciliation with cloud inventory is the final check before resuming aggressive reuse.

### Observability

Measure reservation age, bind success time, abandoned-reservation rate, quarantine backlog, overdue timers, inventory API errors, drift counts by class, automatic repair success, manual-review queue age, and released-prefix reuse delay. A sudden rise in abandoned reservations may indicate a controller outage rather than allocator failure.

> **What I would say aloud:** “A lease expiry starts investigation; it does not free the block. I only reuse after generation-aware resource checks and quarantine, because a leaked CIDR wastes capacity but a premature reuse can misroute customer traffic.”

---

# 7. Final design, requirement check, follow-ups, and pitfalls

## 7.1 Concise final design

1. Authenticated callers operate within tenant-qualified routing scopes, the explicit boundary for overlap.
2. Hierarchical pools own provisioned prefixes and immutable policy versions.
3. Idempotent allocation requests enter a serializable transaction that selects one aligned free prefix, inserts a reservation, and writes audit/outbox data.
4. Free capacity uses a buddy-style prefix representation with size indexes. Popular pools delegate disjoint parents to fenced allocation shards.
5. A resource controller creates the external resource after reservation, then binds using verified resource UID and generation.
6. Release is a state machine: active, releasing, quarantined, and finally released. Timers are durable deadlines, with queue notifications plus scanning backstops.
7. Home-region consensus and disjoint regional delegations provide multi-region safety. Ownership changes use monotonic fencing epochs.
8. Caches and projections serve high-volume reads, utilization, and search; they never authorize allocations.
9. A transactional outbox feeds cache invalidation, rollups, search, audit archive, quotas, and alerts with idempotent consumers.
10. Event-driven and periodic reconciliation compare IPAM state with cloud inventory, automatically repairing only unambiguous cases.

## 7.2 Evolved architecture

```mermaid
flowchart TB
    G["Global authenticated API"] --> H["Pool home-region router"]
    H --> P["Policy + allocation service"]

    P --> S1["Allocator shard A\nCIDR delegation + epoch"]
    P --> S2["Allocator shard B\nCIDR delegation + epoch"]
    S1 --> DB[("Serializable authoritative DB")]
    S2 --> DB

    DB --> X["Outbox relay"]
    X --> L[("Durable mutation log")]
    L --> C[("Read cache + search")]
    L --> U["Utilization projections"]
    L --> A["Immutable audit archive"]

    L --> R["Reconciliation + timer workers"]
    R --> I["Regional cloud inventories"]
    R --> DB
```

## 7.3 Requirements check

| Requirement | Design evidence |
|---|---|
| Hierarchical scopes and pools | Scope, pool, parent allocation, immutable policy model |
| No overlapping active prefixes | Disjoint free-prefix ownership, serializable transaction, interval invariant |
| Any-size and exact allocation | Buddy split path plus exact containing-prefix split |
| Idempotent retry | Tenant-scoped request key and payload digest committed with result |
| Resource binding | Verified UID/generation and conditional state transition |
| Safe release | Releasing state, authoritative resource check, quarantine, final check |
| Multi-region | Home authority, regional delegation, consensus, fencing epochs |
| 50,000 writes/s | Pools and hot parents partitioned into disjoint allocator shards |
| 500,000 reads/s | Cache-aside, follower reads, search/utilization projections |
| Utilization and history | Event-driven rollups, histograms, immutable audit archive |
| Failure recovery | Outbox, durable log, lease recovery, timer scan, reconciliation |
| Tenant isolation | Identity-derived tenant, tenant-qualified keys, scoped authorization |

## 7.4 A strong 60-second closing answer

> “The central invariant is that active or reserved CIDRs cannot overlap within a routing scope. I keep that invariant in serializable allocator transactions; caches only serve reads and placement hints. Pools form a hierarchy, and free capacity is represented as maximal CIDR buddies that split on allocation and merge after safe release. To scale hot pools, I delegate disjoint parent prefixes to fenced allocator shards, so parallel writers never own the same address space. Multi-region pools have a home consensus authority or explicit disjoint regional delegations; uncertain ownership rejects writes. Resource creation is a saga: reserve first, bind a verified resource generation, and on deletion move through reconciliation and quarantine before returning capacity. A transactional outbox drives projections, audit, and reconciliation without dual-write loss.”

## 7.5 Realistic interviewer follow-up questions with strong sample answers

### 1. “Why not store one row per IP address?”

**Strong answer:** “It is wasteful for IPv4 and impossible for IPv6. A `/48` has `2^80` addresses. The unit of allocation is an aligned CIDR prefix, so I store prefix bounds and use split/merge operations or a trie.”

### 2. “How do you test whether two CIDRs overlap?”

**Strong answer:** “Normalize both into the same family and half-open intervals `[start, end)`. They overlap when `a.start < b.end && b.start < a.end`. For equal-family prefixes, containment can also be tested by comparing the first `min(prefixA, prefixB)` bits. Canonicalization must zero host bits first.”

### 3. “What isolation level do you need?”

**Strong answer:** “Serializable behavior within an allocation shard. Row locks on disjoint free prefixes may implement it efficiently, and an interval exclusion invariant provides defense in depth. Snapshot isolation alone can permit write skew if two transactions independently conclude that one range is free.”

### 4. “Can Redis allocate the CIDRs?”

**Strong answer:** “It can accelerate counters or a carefully designed bitmap for a bounded pool, but I would not make an ordinary cache the only durable source of address ownership. The authoritative transaction, idempotency result, audit, and recovery state belong in replicated durable storage.”

### 5. “How does the buddy allocator merge?”

**Strong answer:** “For a prefix at length `p`, compute its sibling by toggling the bit at position `p`. If the sibling is a maximal free prefix of the same length, delete both and insert their parent at `p-1`; repeat upward until the buddy is unavailable or the pool boundary is reached.”

### 6. “What if a pool is 70% free but cannot allocate a `/16`?”

**Strong answer:** “That is fragmentation. Total free addresses do not imply a sufficiently large aligned block. I expose largest-free-prefix and size histograms, reserve contiguous capacity for predictable large requests, pack smaller allocations, and rebalance only fully free shard delegations. I do not move active customer networks automatically.”

### 7. “What happens if the API times out after committing?”

**Strong answer:** “The caller retries the same idempotency key. The allocation request and result were committed in the same transaction, so the service returns the original allocation rather than consuming another prefix.”

### 8. “Could two disconnected networks reuse `10.0.0.0/8`?”

**Strong answer:** “Yes, if they are separate routing scopes. Non-overlap is enforced within a scope. Connecting or merging scopes requires an overlap analysis and possibly renumbering before the relationship is allowed.”

### 9. “How would you expand a `/20` to a `/19`?”

**Strong answer:** “The current `/20` can expand in place only if its buddy `/20` is free, policy permits `/19`, and the resulting `/19` remains inside the pool/shard boundary. I would implement expansion as a conditional transaction. Otherwise allocate a new `/19`, migrate the resource, then release the old `/20`.”

### 10. “What if a region is partitioned from the global control plane?”

**Strong answer:** “It can continue allocating only from an already delegated regional prefix under a valid fenced local authority. It cannot acquire new global delegation. If local consensus or ownership is uncertain, writes stop while reads may continue.”

### 11. “How do you handle public IP ownership?”

**Strong answer:** “Add provenance and advertisement state to top-level prefixes, validate registry/import evidence, and separate ownership from internal delegation. Public advertisement workflows are asynchronous and stricter, but descendant allocation uses the same scoped non-overlap machinery.”

### 12. “Why quarantine for 24 hours?”

**Strong answer:** “The precise value is policy, not a universal constant. Quarantine protects against delayed route withdrawal, DNS/security caches, late controller events, and uncertain inventory. High-risk public or shared networks may require longer; a verified isolated test network may allow shorter.”

### 13. “How do utilization counters stay correct?”

**Strong answer:** “They are projections from versioned allocation events and may be stale. Consumers deduplicate events or apply increasing aggregate versions. Periodic recomputation from authoritative partitions detects drift. Allocation correctness never depends on the counter.”

### 14. “How do you migrate allocator shards?”

**Strong answer:** “Only fully free delegated parents move automatically. Mark the delegation draining, stop new work, wait for in-flight transactions, freeze with a fencing epoch, commit the new owner, then activate. An active allocation migration is a customer-visible renumbering workflow, not metadata reassignment.”

### 15. “What are your most important alerts?”

**Strong answer:** “Any overlap invariant violation, dual ownership epoch, released prefix with a live resource, duplicate live CIDR in inventory, outbox lag, overdue quarantine, allocation failure despite advertised capacity, high abandoned-reservation rate, and replication lag near failover thresholds.”

### 16. “Would you use a trie in memory?”

**Strong answer:** “Yes as an allocator shard’s reconstructed working index or read-optimized snapshot. But its mutations still need a durable serializable log/transaction. On restart, load a checkpoint and replay committed changes. An in-memory trie alone is not enough.”

## 7.6 Common pitfalls

1. Treating non-overlap as a global rule and preventing legitimate reuse across disconnected scopes.
2. Treating non-overlap as merely eventual within one connected scope.
3. Using a stale cache to grant an allocation.
4. Claiming that last-write-wins can repair overlapping live networks.
5. Enumerating addresses, especially for IPv6.
6. Forgetting CIDR alignment and failing to zero host bits.
7. Using signed integer comparison incorrectly for 128-bit addresses.
8. Storing only prefix text without normalized numeric bounds.
9. Checking overlap and inserting in separate non-serializable steps.
10. Using snapshot isolation without guarding write skew.
11. Locking one pool row for every mutation and ignoring hot-pool throughput.
12. Sharding randomly without first giving shards disjoint address ownership.
13. Moving allocator ownership without a fencing epoch.
14. Automatically transferring a prefix that still contains active allocations.
15. Returning a dry-run candidate as if it were reserved.
16. Reusing an expired reservation immediately without checking for a created resource.
17. Releasing based on resource name rather than immutable UID and generation.
18. Deleting allocation history instead of preserving lifecycle and audit evidence.
19. Treating a timer queue as the sole source of truth for quarantine deadlines.
20. Letting duplicate queue events decrement utilization twice.
21. Reporting only total free addresses and hiding fragmentation.
22. Assuming an IPv6 raw address count is a useful operational metric.
23. Writing allocation state and publishing its event as unrelated dual writes.
24. Allowing arbitrary caller-supplied tenant identity.
25. Silently auto-repairing ambiguous drift that could conceal an active conflict.
26. Running full scans continuously instead of event-driven, time-bucketed, and incremental reconciliation.
27. Forgetting that scope connection/merge requires overlap analysis.
28. Discussing BGP and packet forwarding before completing the allocator control plane.

---

## Interview pacing versus this educational version

In a 45-minute interview:

- **0–5 min:** clarify scope boundary, hierarchy, exact versus automatic allocation, lifecycle, scale, and consistency.
- **5–7 min:** name scope, pool, prefix, allocation, binding, quarantine, request, policy, and audit entities.
- **7–12 min:** define pool, allocation, binding, release, read, and dry-run APIs.
- **12–24 min:** build the baseline from authenticated API through serializable buddy allocation, binding, release/quarantine, cache, outbox, and reconciliation.
- **24–40 min:** deep-dive on hot-pool sharding/fragmentation, multi-region ownership/fencing, and resource lifecycle reconciliation.
- **40–45 min:** verify requirements, answer one or two probes, and give the 60-second close.

This document is intentionally longer because it teaches the alternatives, invariants, failure modes, and interview phrasing that would be compressed into whiteboard notes during the timed session.

## Public references

- [Hello Interview — System Design Delivery Framework](https://www.hellointerview.com/learn/system-design/in-a-hurry/delivery)
- [AWS — What is IPAM?](https://docs.aws.amazon.com/vpc/latest/ipam/what-it-is-ipam.html)
- [AWS — How IPAM works](https://docs.aws.amazon.com/vpc/latest/ipam/how-it-works-ipam.html)
- [AWS — Allocate CIDRs from an IPAM pool](https://docs.aws.amazon.com/vpc/latest/ipam/allocate-cidrs-ipam.html)
- [RFC 4632 — Classless Inter-domain Routing](https://www.rfc-editor.org/info/rfc4632/)

