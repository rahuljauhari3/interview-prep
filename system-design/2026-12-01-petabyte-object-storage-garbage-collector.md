# Design a Petabyte-Scale Object Storage Garbage Collector

**Difficulty:** Hard  
**Primary themes:** databases, queues, consistency, reliability, large-scale batch processing, caching  
**Interview time budget:** about 40–45 minutes  
**Educational walkthrough:** intentionally more detailed than what you would say during the timed interview

This walkthrough follows the public [Hello Interview System Design Delivery Framework](https://www.hellointerview.com/learn/system-design/in-a-hurry/delivery): establish requirements, name core entities, define the interface, build the simplest complete design one operation at a time, and then harden it in deep dives. Hello Interview also recommends introducing relevant fields beside the components that need them instead of prematurely writing a complete schema. The problem and explanations below are original.

---

## Interviewer prompt

> Design a garbage-collection service for a multi-tenant cloud object platform. Products such as a container registry, build cache, backup service, and ML model registry store immutable blobs in object storage. Their metadata references those blobs through manifests. Uploads can fail, manifests can be replaced, retention policies can expire, and application bugs can leave objects orphaned. We need to reclaim unreferenced objects at petabyte scale without deleting anything that is still live.

The core difficulty is not issuing `DELETE` calls. It is proving that an object is unreachable while references are changing concurrently and work is distributed across fallible workers.

## Targeted clarifying questions and assumed interviewer answers

**Candidate:** Are objects mutable, or can I assume content-addressed immutable blobs?

**Interviewer:** Blob payloads are immutable and identified by a digest. Metadata records and manifests are mutable and can point to new blob versions.

**Candidate:** Which objects count as live?

**Interviewer:** Anything reachable from a committed tenant root, protected by an active upload lease, retained by policy, under legal hold, or already quarantined for investigation.

**Candidate:** Does the garbage collector own the product metadata stores?

**Interviewer:** No. Each product exposes a consistent root snapshot or change-log contract. The GC platform standardizes the protocol but does not replace every product database.

**Candidate:** What scale should I design for?

**Interviewer:** About 100 billion object versions, 20 PB stored, 5 billion manifest or reference changes per day, and 12 regions. Individual tenants range from a few objects to billions.

**Candidate:** What is the safety requirement?

**Interviewer:** Do not permanently delete a live object. A false deletion is much worse than retaining garbage. Objects must spend at least seven days in reversible quarantine before physical deletion.

**Candidate:** How quickly should garbage be reclaimed?

**Interviewer:** Ninety-nine percent of newly eligible bytes should enter quarantine within 24 hours. Permanent deletion may occur after the seven-day safety window.

**Candidate:** Must the system remain available during a regional outage?

**Interviewer:** Foreground object reads and writes must remain available. Garbage collection can pause. A region must never delete based on incomplete cross-region evidence.

**Candidate:** Are cross-tenant references allowed?

**Interviewer:** Physical blobs may be deduplicated globally, but logical references are tenant-scoped. Deletion requires proving that no tenant or system root references the physical object.

**Candidate:** Are object-store listings perfectly consistent?

**Interviewer:** Assume inventory snapshots and event feeds are eventually consistent. The metadata catalog is authoritative for committed references; listings alone are not sufficient proof for deletion.

**Candidate:** What should I leave out?

**Interviewer:** Object erasure coding, user-facing file semantics, billing details, and the internals of each product’s metadata database.

### A strong opening to say aloud

> “I’ll treat deletion as a proof pipeline, not a single query. The safe asymmetry is that a false positive in liveness wastes storage, while a false negative can destroy customer data. I’ll first build a mark-and-quarantine flow, then address concurrent reference creation, scale, and recovery from partial failures.”

---

# 1. Requirements (~5 minutes)

## Core functional requirements

1. **Discover live objects.** Periodically obtain consistent root snapshots from registered products, traverse manifests, and produce a complete reachability set for a collection epoch.
2. **Reclaim unreachable objects safely.** Identify candidates that are absent from the live set, revalidate them, place them in reversible quarantine, and permanently delete them only after the safety window.
3. **Operate and explain collection.** Support pause, legal hold, restore from quarantine, progress inspection, retry, and an auditable explanation for why every object was retained or deleted.

## Quantified non-functional requirements

1. **Safety:** no permanent deletion of an object that was live under the declared consistency contract. Ambiguity retains the object.
2. **Scale:** support 100 billion object versions, 20 PB stored, and 5 billion reference mutations per day without a single global scan bottleneck.
3. **Reclamation latency:** 99% of newly eligible bytes enter quarantine within 24 hours; physical deletion occurs after at least seven days.
4. **Availability isolation:** GC control-plane target is 99.9%, but object reads/writes must not synchronously depend on GC. Collection pauses safely during metadata, queue, or regional failures.
5. **Auditability:** every destructive transition is attributable to a GC epoch, policy version, evidence digest, and worker attempt; audit events are retained for at least seven years.

## Scope

### In scope

- Registration of root providers and their snapshot/change-log contracts
- Mark, candidate discovery, quarantine, revalidation, and physical deletion
- Upload leases, retention policies, legal holds, and cross-tenant physical deduplication
- Distributed coordination, retry, checkpointing, throttling, and observability
- Restore from quarantine during the safety window

### Out of scope

- User-visible folder operations
- Blob chunking, replication, and erasure coding
- Product-specific metadata schema internals
- Billing chargeback calculations
- Secure media sanitization beyond invoking the object store’s version deletion

## Consistency and availability contract

The GC uses a **snapshot plus write-barrier contract**:

1. At collection epoch `E`, each root provider returns a consistent snapshot position `S_E` and all roots visible at that position.
2. Any reference created after `S_E` must appear in a durable change stream before the provider acknowledges the foreground mutation.
3. The collector marks everything reachable from the snapshot and unions references from the post-snapshot change stream through a published high-water mark.
4. An object is only a deletion candidate if it existed before the epoch boundary and is absent from that complete union.
5. Before quarantine and again before permanent deletion, the system performs a current authoritative reference check or uses a provider-signed negative-reference proof.

Availability choices:

- Foreground metadata and object operations remain available as long as their own product dependencies are healthy.
- If a root provider cannot produce a complete snapshot or change-stream frontier, GC for the affected scope pauses.
- During partitions, the system prefers retaining garbage over guessing that it is unreferenced.
- Collection is eventually consistent with respect to reclamation, but destructive transitions are guarded by strongly consistent state changes and generation checks.

### Interviewer/candidate dialogue

**Interviewer:** Isn’t a seven-day delay enough to prevent races?

**Candidate:** “It reduces risk but does not prove safety. A reference could be created one second before deletion, or a delayed event could remain invisible for more than seven days. The grace window is defense in depth; the primary safety mechanism is a complete snapshot-plus-delta view and a final authoritative recheck.”

### What to say aloud

> “My consistency contract makes foreground writes participate only by durably recording new references. If that barrier cannot be guaranteed, the collector must stop for that scope. GC availability is intentionally lower than customer-data safety.”

---

# 2. Core entities (~2 minutes)

| Entity | Meaning |
|---|---|
| **PhysicalObject** | Immutable object-store version identified by digest and storage generation |
| **Manifest** | Immutable or versioned metadata node containing references to objects or other manifests |
| **Root** | Committed entry point supplied by a product, tenant, or system policy |
| **RootProvider** | Product adapter that supplies consistent snapshots, deltas, and current reference checks |
| **CollectionEpoch** | One bounded mark/sweep attempt with snapshot positions and policy version |
| **MarkRecord** | Evidence that an object is reachable in an epoch |
| **Protection** | Upload lease, retention deadline, legal hold, investigation hold, or quarantine hold |
| **DeletionCandidate** | Object absent from proven liveness, moving through candidate and quarantine states |
| **WorkShard** | Idempotent unit of traversal, inventory join, revalidation, or deletion work |
| **AuditEvent** | Immutable record explaining a state transition and its evidence |

Do not yet expand these into every column. Their access patterns differ: roots and epochs are small control metadata; marks and inventory are enormous batch datasets; candidate state needs transactional compare-and-set updates; work shards belong in a durable queue.

### What to say aloud

> “The key nouns are roots, epochs, marks, protections, and candidates. A blob is not garbage merely because no recent read exists. It is garbage only when it is absent from a complete reachability proof and has no independent protection.”

---

# 3. API or system interface (~5 minutes)

The caller’s tenant and operator identity are derived from authenticated workload identity. The API never trusts a `tenant_id` in a request body as authorization.

## 3.1 Register a root provider

```http
POST /v1/root-providers
Authorization: Bearer <platform-operator identity>
Idempotency-Key: 8b11...
```

```json
{
  "name": "container-registry",
  "regions": ["us-east", "eu-west"],
  "snapshot_endpoint": "spiffe://registry/gc-snapshot",
  "delta_stream": "references.registry.v3",
  "negative_check_endpoint": "spiffe://registry/gc-reference-check",
  "contract_version": 3
}
```

Response:

```json
{
  "provider_id": "rp_71f",
  "status": "VALIDATING",
  "required_checks": ["snapshot_repeatability", "delta_barrier", "negative-proof"]
}
```

Registration is administrative. The system runs contract tests before the provider becomes eligible for destructive collection.

## 3.2 Start a collection epoch

```http
POST /v1/collections
Authorization: Bearer <operator identity>
Idempotency-Key: 430f...
```

```json
{
  "scope": {"region": "us-east", "object_prefix": "2f/"},
  "mode": "MARK_AND_QUARANTINE",
  "policy_version": 91,
  "max_delete_bytes": 50000000000000
}
```

```json
{
  "collection_id": "gc_20261201_2f",
  "state": "ACQUIRING_SNAPSHOTS",
  "created_at": "2026-12-01T07:05:00Z"
}
```

The API normally creates scheduled epochs; manual use is valuable for incident response and rehearsals.

## 3.3 Inspect progress and evidence

```http
GET /v1/collections/gc_20261201_2f
```

```json
{
  "state": "REVALIDATING",
  "snapshot_providers_ready": 41,
  "snapshot_providers_total": 41,
  "mark_frontier": "100%",
  "inventory_join_frontier": "96.8%",
  "marked_objects": 8173400291,
  "candidate_objects": 12308114,
  "candidate_bytes": 9410000000000,
  "quarantined_bytes": 8120000000000,
  "blocked_reason": null
}
```

Large candidate lists use cursor pagination, not offset pagination, because collection state changes during processing.

## 3.4 Place or release a legal hold

```http
PUT /v1/objects/{digest}/protections/legal-hold
If-Match: <object-protection-version>
Authorization: Bearer <authorized compliance identity>
```

```json
{
  "case_id": "case_4401",
  "expires_at": null,
  "reason": "litigation hold"
}
```

The response returns a monotonically increasing protection version. GC includes it in later compare-and-set operations.

## 3.5 Restore an object from quarantine

```http
POST /v1/quarantined-objects/{storage_generation}/restore
Authorization: Bearer <tenant or operator identity>
Idempotency-Key: 0ff2...
```

```json
{
  "reason": "manifest reference was delayed",
  "target_state": "ACTIVE"
}
```

The service restores the exact storage generation, creates a protection, and emits a high-severity safety event. It does not silently overwrite a newer object version.

## 3.6 Internal root-provider contract

```text
BeginSnapshot(collection_id, scope)
  -> snapshot_id, snapshot_position, root_partitions[], signature

ListRoots(snapshot_id, partition, cursor)
  -> roots[], next_cursor, checksum

GetReferenceDeltas(after_position, through_position, partition)
  -> references[], completeness_proof

CheckReferences(object_ids[], minimum_position)
  -> per-object {referenced, observed_position, proof_version}
```

Internal calls use mutually authenticated RPC. The provider’s reply is bound to the collection, scope, and position so evidence cannot be replayed into another epoch.

## Mapping interfaces to requirements

| Functional requirement | Interface |
|---|---|
| Discover live objects | provider snapshot and delta contract |
| Reclaim unreachable objects | collection creation plus internal candidate state machine |
| Operate and explain collection | progress, legal-hold, restore, and audit APIs |

### What to say aloud

> “The public API controls collection and protections; the correctness-critical interface is the root-provider contract. It gives the collector a consistent starting point, a durable stream of new references, and a current reference check before destructive actions.”

---

# 4. Data flow

This is a processing pipeline, so state the flow before drawing services:

1. Acquire signed snapshot positions from every root provider in scope.
2. Enumerate roots and traverse manifest graphs in parallel.
3. Deduplicate visits and write partitioned mark records.
4. Consume post-snapshot reference deltas through a frozen high-water mark and add them to the live set.
5. Obtain a partitioned object inventory for objects created before the epoch boundary.
6. Join inventory against marks and independent protections to produce candidates.
7. Perform a current authoritative reference check and transactional generation check.
8. Move safe candidates into reversible quarantine and record evidence.
9. After seven days, recheck references and protections using current high-water marks.
10. Permanently delete the exact storage generation, then retain a deletion receipt and audit event.

Any missing snapshot partition, corrupt manifest, unclosed delta gap, failed join partition, or unavailable recheck blocks destructive progress for that scope.

---

# 5. High-level design (~10–15 minutes)

## Scale estimates that change concrete decisions

Assume:

- 100 billion object versions
- average metadata inventory row of 120 bytes
- average compressed mark row of 24 bytes
- 5 billion reference mutations per day
- collection target of 24 hours

Full inventory metadata:

```text
100B × 120 bytes = 12 TB per complete inventory snapshot
```

Full raw mark output if 70% of objects are live:

```text
70B × 24 bytes = 1.68 TB before indexes and replication
```

Required average inventory comparison rate:

```text
100B objects / 86,400 seconds ≈ 1.16 million objects/s
```

Reference-change ingestion:

```text
5B / 86,400 ≈ 58,000 changes/s average
```

Consequences:

- One relational table scan and one coordinator cannot handle collection.
- Inventory, marks, and joins belong in partitioned batch storage and workers.
- The delta stream is substantial but much smaller than a full daily scan, making incremental collection valuable.
- Exact per-object network calls for all 100B objects are impossible; authoritative checks are reserved for candidates, which should be a small percentage.
- Tenant and hash-prefix sharding must be part of the first complete design, not an afterthought.

## Compact architecture

```mermaid
flowchart TD
    P["Root providers"] --> C["GC coordinator"]
    C --> Q["Durable work queues"]
    Q --> M["Mark and join workers"]
    M --> B["Batch mark and inventory store"]
    B --> D["Candidate state service"]
    D --> O["Object store quarantine"]
    P --> D
    D --> A["Audit and safety monitoring"]
```

The foreground object-serving path is intentionally absent. GC observes metadata and changes object lifecycle state, but ordinary reads and writes do not call the GC coordinator.

## Operation 1: safely accept an uploaded object

Start with how garbage is created.

1. A product requests an upload lease before or while writing a blob.
2. The object store writes immutable generation `G`, initially tagged `STAGED`.
3. The product commits a manifest reference in its authoritative metadata database.
4. In the same transaction, it writes an outbox record containing `(provider, logical_object, physical_digest, generation, metadata_position)`.
5. An outbox relay publishes the reference to the durable delta stream.
6. Only after the database transaction commits does the product report the manifest operation successful.
7. The upload lease remains valid long enough for the outbox to be published and consumed. The committed reference, not lease expiry, becomes the long-term liveness source.

The outbox avoids a dangerous dual-write gap where metadata commits but the change stream does not.

Relevant fields introduced beside the product adapter:

```text
RootProvider
  provider_id
  contract_version
  snapshot_endpoint
  delta_stream
  active_regions
  status

ReferenceDelta
  provider_id
  metadata_position
  root_id
  physical_digest
  storage_generation
  operation
  transaction_id
```

Relevant object identity:

```text
PhysicalObject
  physical_digest
  storage_generation
  region
  created_at
  size_bytes
  encryption_domain
  lifecycle_state
```

The storage generation is essential. A digest can be reuploaded or represented by a different encrypted physical version. Delete operations must target the version that was proved unreachable, not “whatever currently uses this key.”

### Candidate statement

> “The foreground write path does not synchronously wait for a GC service, but it must durably couple metadata commit with a reference event through an outbox. An uncommitted upload is protected by a lease and later reclaimed as staged garbage.”

## Operation 2: mark all live objects for an epoch

1. The coordinator creates `CollectionEpoch E` in a strongly consistent metadata database.
2. It freezes the scope, policy version, object creation cutoff, and provider membership set.
3. It calls `BeginSnapshot` for every provider. An epoch cannot become destructive until all required providers report ready.
4. Each root partition becomes an idempotent `MARK_ROOTS` work shard in a durable queue.
5. Workers enumerate roots, fetch manifests, verify checksums, and traverse referenced manifests and objects.
6. They emit mark records partitioned by `hash(physical_digest, generation)` and deduplicate repeated graph visits.
7. When root traversal finishes, the coordinator records a delta high-water mark for each provider.
8. Delta workers consume every new reference from the snapshot position through that high-water mark and add corresponding marks.
9. Partition reducers produce sorted, immutable mark runs and a signed completeness manifest.

Collection metadata:

```text
CollectionEpoch
  collection_id
  scope
  state
  object_creation_cutoff
  policy_version
  provider_membership_hash
  provider_snapshot_positions
  provider_delta_high_water_marks
  mark_manifest_uri
  completeness_digest
  created_at
```

Work state:

```text
WorkShard
  collection_id
  stage
  partition_id
  input_range
  state
  attempt
  lease_owner
  lease_expires_at
  checkpoint
  output_digest
```

Workers use leases, but correctness does not depend on exactly-once delivery. A shard may run twice; deterministic output paths contain the collection and partition, and completion uses compare-and-set plus output digests.

## Operation 3: find candidates with a distributed join

1. The object store exports an immutable inventory snapshot divided by the same digest prefix used by mark runs.
2. The inventory includes only exact storage generations and reports an inventory frontier.
3. Join workers merge the sorted inventory and mark runs partition by partition.
4. An object is retained if it has a mark, was created after the epoch cutoff, has an active protection, belongs to an incomplete provider scope, or has an ambiguous identity.
5. Remaining objects become `PROPOSED` candidates in the transactional candidate service.

Protection fields:

```text
Protection
  physical_digest
  storage_generation
  protection_type
  owner_scope
  effective_at
  expires_at
  version
  legal_case_id
```

Candidate fields:

```text
DeletionCandidate
  physical_digest
  storage_generation
  collection_id
  state
  candidate_reason
  mark_manifest_digest
  inventory_snapshot_id
  protection_version_seen
  provider_frontiers_seen
  quarantine_at
  delete_not_before
  state_version
```

A Bloom filter may accelerate the join by quickly retaining likely-live objects. It cannot be the only persisted evidence. False positives are safe but waste space; implementation mistakes, incomplete construction, or mismatched partitions could turn a supposed negative into dangerous evidence. The exact sorted mark run and completeness manifest remain authoritative.

## Operation 4: revalidate and quarantine

1. Revalidation workers batch candidate IDs by root provider and call `CheckReferences` at or beyond the epoch’s high-water mark.
2. If any provider says referenced, is behind, or is unavailable, the candidate is retained or deferred.
3. The candidate service transactionally checks the latest protection version and exact storage generation.
4. It moves `PROPOSED → QUARANTINING` with compare-and-set on `state_version`.
5. The object store changes the exact version to a quarantine namespace or adds a deny-delete lifecycle hold. Quarantine must be reversible and must prevent accidental lifecycle expiration.
6. The worker records the quarantine receipt, then moves the candidate to `QUARANTINED` with `delete_not_before >= now + 7 days`.
7. If the workflow crashes between the object-store change and candidate update, reconciliation uses the idempotency token and quarantine receipt to finish safely.

Reads during quarantine depend on product semantics. The safest default is that an unexpected foreground read or reference to a quarantined object triggers automatic restore and a safety alert rather than returning permanent data loss.

## Operation 5: permanently delete after the safety window

1. A delayed queue or periodic scanner selects quarantined candidates whose safety window expired.
2. The system refreshes provider delta high-water marks and repeats batched authoritative reference checks.
3. It checks legal holds, retention, incident freezes, and quarantine restore requests.
4. A transaction moves `QUARANTINED → DELETE_AUTHORIZED` and binds authorization to the exact generation, evidence digest, and expiry.
5. The deleter calls version-specific delete with an idempotency token.
6. It records the object-store deletion receipt and moves the candidate to `DELETED`.
7. Audit records and minimal tombstone metadata remain, but object payload and encryption material are removed according to policy.

## Baseline trace

For an orphaned 800 MB model layer:

1. Its last manifest is replaced after retention expires.
2. The next epoch snapshot and delta union contain no path to its exact generation.
3. The inventory/mark merge emits it as a candidate.
4. Current reference checks are negative, and there is no protection.
5. It enters quarantine and remains recoverable for seven days.
6. No new reference or restore request appears.
7. Final checks remain negative; the exact generation is deleted and an audit receipt remains.

### What to say aloud

> “The simplest complete system is mark, exact join, authoritative recheck, quarantine, wait, recheck, and version-specific delete. Every stage is restartable. If a stage cannot prove completeness, it retains data and stops destructive progress for that scope.”

---

# 6. Deep dives (~10–15 minutes)

## Deep dive 1: concurrent references and the deletion race

### Where the baseline breaks

Suppose marking finishes at noon, a product references an apparently dead object at 12:01, and sweeping deletes it at 12:02. A snapshot-only mark is internally consistent yet stale. A seven-day grace period moves the race but does not remove it.

### Plausible approaches

| Approach | Advantage | Problem |
|---|---|---|
| Stop all reference writes during GC | simple proof | unacceptable availability and global coordination |
| Reference counts updated synchronously | fast candidate test | lost/duplicated updates and cross-store transactions can corrupt counts |
| Snapshot only plus long grace | operationally easy | no proof against new references or delayed events |
| Snapshot plus durable write barrier/delta | concurrent writes remain available | providers must implement a strict contract |
| Final current reference check only | catches many races | per-object checks are expensive and a reference can race after the check |

### Selection

Use snapshot plus durable post-snapshot deltas, then add a short-lived **deletion intent barrier** for the final transition.

The candidate service publishes a `DELETE_INTENT(object, generation, intent_version)` before final delete. Root providers must check this intent when committing a new reference:

- If there is no intent, commit normally with an outbox reference event.
- If an intent exists, atomically cancel or fence the intent before acknowledging the new reference.
- If fencing is temporarily unavailable, fail or delay only that rare reference operation; do not guess.

The delete authorizer succeeds only if its intent version remains current and uncancelled. This narrows coordination to candidate objects rather than placing every ordinary write in a global transaction.

### Evolved final-delete sequence

```mermaid
sequenceDiagram
    participant D as Delete authorizer
    participant I as Intent service
    participant P as Root providers
    participant O as Object store
    D->>I: Create intent for generation G
    D->>P: Check references at frontier F
    P-->>D: Negative proofs
    D->>I: Seal intent if still uncancelled
    D->>O: Delete exact generation G
    O-->>D: Deletion receipt
```

If a product tries to create a reference before the intent is sealed, it cancels the intent and wins. After sealing, new references are rejected until deletion completes or the intent expires. The foreground impact is limited to references to objects already deep in the deletion pipeline.

### Why not rely only on reference counting?

Reference counts are useful hints, but they are dangerous as sole deletion evidence:

- a retry can double-increment or double-decrement;
- a lost decrement leaks space;
- a lost increment deletes live data;
- manifest graphs can contain cycles;
- cross-region and cross-product changes need atomicity;
- rebuilding corrupted counts still requires reachability scanning.

Use counts to prioritize likely garbage, then prove unreachability with snapshot/delta collection.

### Failure modes

| Failure | Safe behavior |
|---|---|
| Provider delta stream has a gap | freeze affected scope before candidate authorization |
| New reference races with open intent | provider cancels intent; candidate returns to retained state |
| Provider unavailable during final check | defer deletion |
| Intent service partitioned | no new authorization; existing unsealed intents expire |
| Delete succeeds but receipt response is lost | reconcile exact generation using idempotency token and object-store version state |
| Stale worker attempts delete | generation and intent-version preconditions reject it |

### Observability

Track delta gaps, intent cancellations, references to quarantined objects, provider check latency, candidates deferred for stale frontiers, and stale-worker rejection rates. An intent cancellation is normal occasionally; a spike may reveal a product publishing references too late.

### Tradeoff

The intent barrier adds a small availability dependency to rare references that target deletion candidates. That is preferable to coordinating all reference writes or accepting deletion races.

### What to say aloud

> “Snapshot plus deltas closes the long race, while a per-candidate delete intent closes the final check-to-delete race. I’m concentrating strong coordination only on objects about to be destroyed.”

## Deep dive 2: scanning 100 billion objects economically

### Where the baseline breaks

A daily full traversal and exact join can move terabytes of metadata and revisit stable graphs repeatedly. One hot tenant can dominate workers. Random per-object lookups turn a sequential data problem into billions of network calls.

### Plausible approaches

| Approach | Benefit | Cost/risk |
|---|---|---|
| Daily global full scan | simple completeness model | expensive and slow |
| Reference counts only | cheap steady state | unsafe as sole truth |
| Incremental mutation processing only | low scan cost | bugs or missed events accumulate forever |
| Generational GC | focuses on likely garbage | still needs periodic full verification |
| Tenant/hash partitioned mark-sweep | horizontally scalable | requires aligned partitioning and skew control |

### Selection

Combine generational collection with periodic full verification:

- **Young generation:** staged uploads, recently dereferenced objects, and expired cache entries; collect hourly.
- **Mature generation:** stable committed blobs; collect incrementally based on reference changes.
- **Full verification:** scan all roots and inventory weekly or monthly, depending on risk and cost.

The change stream feeds a **suspect index** when a reference is removed or a protection expires. This prioritizes candidates but does not authorize deletion. Periodic full scans repair missed hints and validate provider contracts.

### Partitioning

Partition work by `(region, encryption_domain, digest_prefix)` with tenant-aware quotas:

- Region keeps data movement local.
- Encryption domain prevents incorrect cross-domain deduplication decisions.
- Digest prefix distributes immutable objects evenly.
- Tenant quotas stop a billion-object tenant from starving smaller tenants.

Root traversal is less uniform than digest partitioning. Workers first expand manifests, then shuffle discovered object IDs into digest partitions for the merge join.

### Caching and deduplication

Manifest traversal repeatedly encounters popular base layers. Use a content-addressed traversal cache:

```text
manifest_digest -> sorted child digest list, parser_version, checksum
```

Because manifests are immutable, the parsed-child cache is safe across epochs when parser and contract versions match. Cache misses read the manifest once; cache corruption causes checksum failure and reparse, not deletion.

Workers also use local probabilistic sets to reduce duplicate queue messages. These are performance optimizations only. The durable exact mark output remains the correctness source.

### Join strategy

Use partition-aligned sorted runs:

1. Inventory export and mark reducers produce files sorted by `(digest, generation)`.
2. Workers perform linear merge joins with sequential object-store reads.
3. Output files contain candidates plus reason codes and evidence offsets.
4. Partition completion records input and output checksums.

At 1.16 million comparisons per second fleet-wide, 2,000 workers need only about 580 comparisons/s each on average; metadata bandwidth and skew, not CPU comparison, dominate. If each worker reads 20 MB/s, aggregate scan bandwidth is 40 GB/s. The platform schedules scans regionally and throttles them below object-store background bandwidth budgets.

### Hot-tenant and hot-manifest handling

- Split oversized root partitions dynamically.
- Use work stealing within a region.
- Cap concurrent manifest fetches per tenant.
- Detect extremely high-fan-out manifests and represent child ranges as resumable shards.
- Use a separate priority class for legal-hold or incident revalidation.

### Failure and retry

Queue delivery is at least once. Every shard has deterministic inputs and outputs, a lease, checkpoint, attempt number, and digest. Partial output is written to an attempt-scoped path and becomes visible only after an atomic manifest commit. A retry never appends blindly to a prior attempt.

### Observability

Monitor bytes scanned per reclaimed byte, mark amplification, duplicate-visit rate, cache hit rate, partition skew, queue age, worker throughput, object-store throttling, and candidate yield by generation. Cost per reclaimed TB is a first-class efficiency metric.

### Tradeoff

Generational hints reduce normal cost but add classification and repair complexity. Periodic full scans preserve a simple recovery path and expose silent drift.

### What to say aloud

> “At 100 billion objects, I want sequential partition-aligned joins, not random lookups. Mutation hints and generational policies reduce the common-case work, while periodic full mark-sweep remains the repair mechanism.”

## Deep dive 3: partial failures, quarantine, and operational proof

### Where the baseline breaks

The workflow crosses queues, databases, root providers, and object storage. Processes can crash after any side effect. Operators also need to answer, months later, why an object was deleted. Treating the workflow as one distributed transaction is impractical.

### Plausible approaches

| Approach | Benefit | Problem |
|---|---|---|
| Global two-phase commit | atomic-looking transition | unavailable participants block; object stores rarely participate |
| Best-effort scripts | simple | unrecoverable ambiguity and poor auditability |
| Durable state machine with idempotent steps | recoverable and scalable | requires reconciliation and explicit intermediate states |
| Workflow engine for every marked object | clear orchestration | 100B workflow instances are too costly |

### Selection

Use batch work shards for high-volume mark/join stages and durable per-candidate state machines only after the candidate set becomes small.

Candidate transitions:

```mermaid
stateDiagram-v2
    [*] --> Proposed
    Proposed --> Retained: reference or protection found
    Proposed --> Quarantining: checks pass
    Quarantining --> Quarantined: receipt recorded
    Quarantined --> Active: restore or new reference
    Quarantined --> DeleteAuthorized: grace and checks pass
    DeleteAuthorized --> Deleted: version delete receipt
```

Every transition uses compare-and-set on `state_version`. External side effects use stable idempotency keys derived from `(candidate_id, transition, version)`. Reconcilers compare candidate state with object-store lifecycle state and finish or reverse incomplete transitions.

### Quarantine choices

| Method | Restore speed | Cost | Risk |
|---|---|---|---|
| Metadata flag only | instant | low | unrelated lifecycle rules may still delete payload |
| Copy to quarantine bucket | clear isolation | doubles bytes temporarily and copying is slow |
| Version hold plus access policy | fast and space-efficient | requires strong versioned object-store controls |

Select a version-specific lifecycle hold plus quarantine tag when the object store guarantees that lifecycle deletion and overwrite cannot bypass it. For storage backends without that guarantee, copy critical classes to a separately governed quarantine bucket before deleting the original.

### Audit design

An `AuditEvent` records:

```text
event_id
candidate_id
object_digest
storage_generation
from_state
to_state
collection_id
policy_version
provider_frontiers
evidence_digest
worker_identity
attempt
event_time
previous_event_hash
deletion_receipt
```

Events are written through a transactional outbox with the candidate transition, streamed to immutable storage, and hash-linked per partition. Hash linking makes later tampering detectable but does not replace access controls, replication, or independent retention.

### Regional failure behavior

- A region may mark and join local objects while isolated, but cannot authorize deletion if required global-deduplication providers are unreachable.
- Collection epochs have scoped ownership leases. A replacement coordinator resumes from committed shard manifests.
- No second region takes over destructive work until the prior region’s authorization lease expires and the candidate state service confirms fencing.
- Object reads and writes remain independent; GC queue backlog is an operational issue, not a foreground outage.

### Backpressure

The candidate service watches object-store delete latency, provider-check latency, and audit-stream lag. It reduces authorization rate before queues become unbounded. Priorities are:

1. restore requests and intent cancellations
2. protection changes and safety events
3. reconciliation of ambiguous side effects
4. quarantine operations
5. permanent deletion
6. new low-value scans

Permanent deletion is the first destructive workload to pause under uncertainty.

### Safety monitoring

Key signals:

- foreground reads of quarantined objects
- reference events for quarantined or delete-intent objects
- restored bytes and restore reason
- candidates with incomplete evidence
- collection scopes paused by provider gaps
- candidate/object-store state mismatch
- deletions without receipts or audit events
- sampled proof replay failures
- reclaimed bytes, leaked bytes, and time-to-quarantine

Run continuous canaries: create objects with controlled root/reference histories, introduce delayed events and provider outages, and verify expected retain/quarantine/delete outcomes. Periodically replay evidence for a sample of deleted objects against archived root snapshots.

### Tradeoff

Quarantine temporarily delays storage savings and may retain several days of garbage. That cost purchases reversibility, incident detection time, and a cleaner operational boundary before irreversible deletion.

### What to say aloud

> “I won’t pretend the pipeline is one transaction. I’ll make each transition idempotent, persist intent before side effects, reconcile afterward, and quarantine before irreversible deletion. High-volume stages use batch manifests; only the much smaller candidate set gets per-object workflow state.”

---

# 7. Final design

## Concise final architecture

- Product adapters expose consistent root snapshots, durable post-snapshot reference deltas, and authoritative current reference checks.
- A coordinator creates scoped collection epochs and freezes provider membership, snapshot positions, policy, and object creation cutoff.
- Durable queues fan out root traversal, delta marking, partition reduction, inventory joins, revalidation, quarantine, and deletion.
- Mark and inventory datasets are partitioned identically and merge-joined sequentially.
- Active leases, retention, legal holds, recent creation, and incomplete evidence retain objects.
- Transactional candidate state plus version-specific object identity protects against stale workers.
- Snapshot-plus-delta closes the long concurrent-write race; per-candidate delete intents close the final check-to-delete race.
- Objects remain in reversible quarantine for at least seven days, then undergo a second current-reference and protection check.
- Idempotent side effects, receipts, reconciliation, and immutable audit events make partial failures recoverable and explainable.
- Foreground object operations never synchronously depend on GC; uncertainty pauses reclamation rather than risking data.

## Requirements check

| Requirement | Design response |
|---|---|
| Discover live objects | consistent roots, manifest traversal, delta union, exact mark runs |
| Safely reclaim unreachable objects | exact inventory join, revalidation, intent barrier, quarantine, second recheck |
| Operate and explain collection | progress APIs, protections, restore, receipts, durable audit |
| Zero live-object permanent deletions | ambiguity-retains rule, complete evidence contract, generation fencing |
| 100B objects / 20 PB | regional hash partitioning, batch stores, sorted merge joins, generational scans |
| 99% quarantined within 24 hours | approximately 1.16M comparisons/s fleet target plus parallel workers |
| Seven-day reversibility | version-specific lifecycle hold and restore workflow |
| Foreground availability isolation | GC is asynchronous and pauses on dependency failure |
| Auditability | evidence digests, policy/frontier versions, worker identity, deletion receipts |

## Final 60-second explanation to say aloud

> “I designed GC as a proof pipeline. Each product gives us a consistent root snapshot and durably logs references created afterward. Parallel workers traverse manifests, create exact partitioned mark sets, and merge them with an object inventory. Missing evidence retains data. Candidate objects get current provider checks and version/protection compare-and-set validation before reversible quarantine. After seven days, we repeat current checks and create a per-object delete intent so a racing new reference either cancels deletion or is fenced. Only then do we delete the exact storage generation. Batch stages are restartable and idempotent, per-candidate transitions are transactional, and the entire workflow stays off the foreground object-serving path.”

---

## Realistic interviewer follow-up questions and strong sample answers

### 1. Why not just use object-store lifecycle rules?

**Strong answer:** “Lifecycle rules understand age and tags, not reachability across product manifests, upload leases, legal holds, and shared blobs. I can use lifecycle enforcement after GC produces a safe version-specific quarantine or deletion authorization, but age alone is not proof of garbage.”

### 2. Why is object-store listing insufficient?

**Strong answer:** “Listing tells me what payloads exist, not whether authoritative metadata references them. It may also lag. I use an immutable inventory snapshot as the sweep input, but liveness comes from root snapshots, reference deltas, protections, and current provider checks.”

### 3. What if the same physical blob is referenced by 10,000 tenants?

**Strong answer:** “The mark key is the physical digest plus storage generation. Any valid logical root marks it live. Deletion requires negative evidence from every provider and deduplication domain in scope. Tenant deletion removes that tenant’s logical reference, not the shared physical payload until the last reference is gone.”

### 4. How do you handle manifest cycles?

**Strong answer:** “Workers maintain a visited set keyed by immutable manifest identity. The durable mark output and deterministic partitioning make repeated visits harmless. A cycle terminates after all nodes are marked; depth and node limits protect against corrupt or malicious graphs, and exceeding them blocks deletion for that root.”

### 5. Could a Bloom filter cause data loss?

**Strong answer:** “A correctly built Bloom filter has false positives, which retain garbage, but no false negatives. However, incomplete construction, wrong versions, or partition mistakes can behave like false negatives. I therefore use it only as an accelerator and preserve exact sorted marks plus a completeness manifest as deletion evidence.”

### 6. Why not use reference counting as the main design?

**Strong answer:** “Counts are attractive for immutable DAGs, but cross-store dual writes, retries, and corrupted counters make a lost increment catastrophic. Counts are useful hints for prioritization. Periodic reachability scans provide a repair path and a stronger proof.”

### 7. How does the transactional outbox help?

**Strong answer:** “The product commits the metadata reference and an outbox row in one local database transaction. A relay can publish the row repeatedly with an idempotent transaction ID. That removes the gap where metadata commits but the GC delta event is lost.”

### 8. What if an object is uploaded but its manifest never commits?

**Strong answer:** “The upload lease protects it during the expected commit window. If the lease expires and no committed reference appears, it enters the young-generation candidate path. It still goes through version checks and quarantine, so a delayed recovery process can restore it.”

### 9. How would you make collection incremental?

**Strong answer:** “Use removed-reference events and expiring protections to populate a suspect index, cache traversal of immutable manifests, and collect young objects frequently. I still schedule periodic full root and inventory scans to repair missing hints and validate the snapshot/delta contract.”

### 10. What if a worker processes the same shard twice?

**Strong answer:** “Inputs and output locations are deterministic by collection, stage, and partition. Attempts write privately, then atomically commit an output manifest with a digest. Compare-and-set accepts one completion; duplicate output is discarded or verified identical.”

### 11. Why quarantine instead of deleting after two negative checks?

**Strong answer:** “The checks may share a systematic bug, provider contract violation, or policy error. Quarantine creates a detection window in which real reads, late reference events, and operators can expose the mistake. It is defense in depth against correlated failures.”

### 12. What if a root provider is permanently decommissioned?

**Strong answer:** “Provider removal is a controlled policy change, not an absence treated as zero roots. We freeze new writes, obtain a final signed snapshot and frontier, preserve its roots or formally migrate ownership, wait through a decommission grace period, and require approval before excluding it from the provider set.”

### 13. How do you prevent a stale coordinator from deleting?

**Strong answer:** “Epoch ownership and candidate transitions carry fencing tokens. Every authorization and object-store delete is conditioned on current collection ownership, candidate state version, intent version, and exact storage generation. An expired owner can calculate, but it cannot authorize a state change.”

### 14. Can GC run during a cross-region partition?

**Strong answer:** “Mark and local inventory work may continue and produce provisional candidates. Destructive authorization pauses if global shared-object providers, protection state, or required frontiers are unavailable. We trade reclamation latency for safety.”

### 15. How do you validate the design in production?

**Strong answer:** “Use controlled canary objects, shadow collections that never delete, proof replay, restore drills, injected delta gaps and worker crashes, and sampled comparison against product-owned liveness queries. A read or reference to a quarantined object is a high-severity correctness signal.”

### 16. What database do you use for candidate state?

**Strong answer:** “A horizontally partitioned transactional key-value or relational store with compare-and-set, secondary indexes by state/time, and change streams. The key is physical digest plus generation. I would not put 100B mark rows there; only candidates and control state require transactional per-item transitions.”

### 17. What happens when the audit stream is unavailable?

**Strong answer:** “The candidate transition and an audit outbox row commit together. The relay may lag, but the evidence is not lost. If the outbox backlog or immutable sink exceeds a safety threshold, destructive transitions pause while restores and retention continue.”

### 18. How do you estimate worker capacity?

**Strong answer:** “The fleet must compare roughly 1.16M inventory rows per second for a daily full pass. I would benchmark per-worker sequential read and merge throughput, then provision for peak skew and retries—perhaps 2× normal capacity. Object-store bandwidth and manifest fetch latency are likely the limits, so adaptive throttling matters more than raw CPU.”

---

## Common pitfalls

1. **Treating old objects as garbage.** Age is not reachability.
2. **Using eventually consistent listing as deletion proof.** Inventory is sweep input, not liveness truth.
3. **Ignoring concurrent new references.** Snapshot-only collection has a check-to-delete race.
4. **Deleting by key without storage generation.** A stale worker may delete a newly written version.
5. **Trusting reference counts completely.** Lost increments are catastrophic without a repair scan.
6. **Using a Bloom filter as the only correctness artifact.** It is an accelerator, not proof of complete marking.
7. **Putting all marks in the control-plane SQL database.** Batch data and transactional state need different stores.
8. **Assuming exactly-once queue delivery.** Design deterministic, idempotent shards for at-least-once execution.
9. **Skipping quarantine.** Negative checks can share systematic bugs.
10. **Letting missing providers mean zero references.** Missing evidence must stop deletion.
11. **Running one workflow per object from the beginning.** Use batch shards until the candidate set is small.
12. **Ignoring legal holds and upload leases.** Reachability is not the only protection.
13. **Coupling GC to foreground reads and writes.** A cleanup outage must not become a storage outage.
14. **Measuring only reclaimed bytes.** Monitor safety signals, proof completeness, cost, lag, and restores.

---

## Interview pacing versus this educational walkthrough

In a 40–45 minute interview:

- Spend about 5 minutes on requirements and the snapshot-plus-delta safety contract.
- Spend about 2 minutes naming roots, epochs, marks, protections, and candidates.
- Spend about 5 minutes on collection, protection, restore, and provider interfaces.
- Spend 10–15 minutes building upload protection, marking, join, quarantine, and deletion in that order.
- Spend the remaining 10–15 minutes on concurrent references and scale. Use partial-failure recovery if the interviewer probes reliability.

Do not attempt to recite the whole educational walkthrough. Keep returning to four anchors:

1. **Missing evidence retains data.**
2. **Snapshot plus deltas proves a stable live set.**
3. **Delete intents close the final race.**
4. **Quarantine makes mistakes reversible before permanent deletion.**

---

## Public references

- [Hello Interview — System Design Delivery Framework](https://www.hellointerview.com/learn/system-design/in-a-hurry/delivery)
- [Hello Interview — API Design](https://www.hellointerview.com/learn/system-design/core-concepts/api-design)
- [Hello Interview — Core Concepts Quick Reference](https://www.hellointerview.com/learn/system-design/in-a-hurry/core-concepts/quick-reference)

