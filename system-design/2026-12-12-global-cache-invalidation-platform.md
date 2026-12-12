# Design a Global Cache Invalidation Platform

**Difficulty:** Senior-level  
**Primary themes:** caching, queues, global fan-out, consistency, reliability, idempotency, observability

> **Interview time vs. study depth:** In an actual 45–60 minute interview, budget about 5 minutes for requirements, 2 minutes for entities, 5 minutes for interfaces, 10–15 minutes for the baseline design, and 10–15 minutes for deep dives. This walkthrough is deliberately longer so you can understand the decisions behind the shorter spoken version.

## Why this problem today

Recent walkthroughs focused on online database repartitioning, progressive deployment, serverless inference, API metering, IP address management, traffic replay, bulk export, query governance, secondary-index construction, and an LLM prefix cache. Today rotates to a global caching and queueing problem: invalidating stale content quickly without turning every purge into an unbounded broadcast storm.

The structure follows the public [Hello Interview delivery framework](https://www.hellointerview.com/learn/system-design/in-a-hurry/delivery): requirements, entities, interface, a simple working design built operation by operation, and deep dives that evolve the baseline. Hello Interview’s public guidance also recommends using the API to drive the high-level design and adding schema fields when the relevant component appears. The problem, explanations, dialogue, tradeoffs, and examples below are original.

---

## Interviewer prompt

> Design a global cache invalidation platform used by a CDN and internal application caches. A publisher should be able to purge one cache key, all objects with a tag, or a bounded key prefix. The platform must propagate invalidations to hundreds of thousands of cache servers quickly, survive disconnected regions, and let operators determine whether a purge has completed.

## Targeted clarifying questions with assumed interviewer answers

**Candidate:** Are we building the cache data plane or only the invalidation control and delivery plane?

**Interviewer:** Focus on invalidation. Assume cache nodes already support get, put, delete, and metadata such as object version and tags.

**Candidate:** Which invalidation selectors are required?

**Interviewer:** Exact key, tag, and bounded prefix. Do not support arbitrary regex. A request may contain up to 1,000 exact keys or 100 tags.

**Candidate:** What does “completed” mean? Must every node acknowledge before the API returns?

**Interviewer:** The create API should return quickly. For the standard tier, 99.99% of reachable nodes should apply the purge within 30 seconds and all reachable nodes within 5 minutes. A strict mode should prevent stale content from being served immediately after the purge is committed, even if background deletion takes longer.

**Candidate:** How can strict mode work for disconnected cache nodes?

**Interviewer:** You may change the cache-read protocol. It is acceptable for an isolated node to stop serving affected content if it cannot verify freshness.

**Candidate:** What is the scale?

**Interviewer:** 300 regions or points of presence, 500,000 cache processes, 50 billion cached objects, 50,000 invalidation requests per second at peak, and bursty events where one customer purges millions of objects.

**Candidate:** Are cache keys globally unique?

**Interviewer:** Scope them by tenant and cache namespace. The same user-visible URL may map to multiple variants such as language, encoding, or device class.

**Candidate:** Are tags stored centrally?

**Interviewer:** You choose. Objects may have up to 20 tags. Explain how tag and prefix invalidation avoid a global scan.

**Candidate:** What availability and ordering guarantees matter?

**Interviewer:** Invalidation submission should be 99.99% available. For overlapping requests, a later object fill must not resurrect a version invalidated by an earlier purge. Duplicate delivery is expected.

**Candidate:** What is out of scope?

**Interviewer:** Cache replacement policy, origin storage, pricing, arbitrary content search, and deciding when publishers should purge.

**What I would say aloud:** “I want to separate logical invalidation from physical deletion. The correctness primitive will be a monotonic version or generation checked on reads and fills; queue fan-out will make deletion fast but won’t be the only safety mechanism.”

---

## 1. Requirements (~5 minutes)

### Core functional requirements

1. **Submit an invalidation** for exact keys, tags, or a bounded prefix and receive a durable operation ID.
2. **Propagate and apply invalidations globally** while preventing an invalidated object from being reintroduced by a concurrent or delayed fill.
3. **Observe and operate invalidations**: query progress, retry safely, enforce tenant limits, and diagnose regions or nodes that are behind.

### Quantified non-functional requirements

| Goal | Target | Design consequence |
|---|---:|---|
| Submission availability | 99.99% monthly | Multi-AZ stateless API and replicated durable ingress log |
| Standard propagation | 99.99% of reachable nodes in 30 s; all reachable nodes in 5 min | Hierarchical regional fan-out, batching, retry, anti-entropy |
| Strict freshness | After commit, stale data must not be served by a node that has observed or can validate the committed generation | Read-time generation checks; fail closed when freshness cannot be established |
| Throughput | 50,000 requests/s peak; 10× bursts for 60 s | Append-only ingress, partitioning, batching, tenant quotas |
| Control latency | Create p99 under 200 ms; status p99 under 500 ms | Do not synchronously wait for global acknowledgements |
| Durability | No committed invalidation lost; duplicates allowed | Replicated log and idempotent consumers |

### Scope and consistency/availability contract

We offer two modes:

- **STANDARD:** asynchronous invalidation. Most nodes delete quickly, but an isolated node may serve stale data until it receives the purge or its object TTL expires. This favors availability and meets the 30-second/5-minute propagation targets.
- **STRICT:** the purge transaction advances a strongly consistent selector generation. Cache nodes must prove a candidate object’s generation is current before serving it. A node that cannot refresh required metadata within a short grace interval treats the entry as a miss and goes to origin; it does not serve potentially stale data. This favors freshness over isolated-node availability.

Within a tenant namespace, invalidations for the same exact key or selector are observed in increasing generation order. Delivery can reorder, but applying `max(current_generation, received_generation)` makes the state monotonic. The system guarantees at-least-once delivery and exactly-once effects, not exactly-once messages.

### Scale estimates that change the design

**Naive broadcast is impossible.** At 50,000 invalidations/s and 500,000 cache processes:

```text
50,000 × 500,000 = 25 billion node deliveries per second
```

Even a 100-byte message would imply 2.5 TB/s before protocol overhead. We need hierarchical fan-out, batching, selector generations, and lazy/read-time enforcement.

**Metadata size is manageable if it is selector-level, not object-level.** Suppose 100 million active strict selectors retain 32 bytes of generation metadata:

```text
100,000,000 × 32 bytes ≈ 3.2 GB raw
```

With indexes and replication it may be tens of gigabytes—reasonable for a sharded metadata service. Tracking 50 billion individual objects centrally would be far larger and place the control plane on every cache read.

**Tag expansion can explode.** A popular tag might match 20 million objects. Expanding it into 20 million key messages adds queue and index load precisely during incidents. We should invalidate the tag generation in O(1), let nodes lazily reject old objects, and perform physical deletion in the background.

**Acknowledgements require aggregation.** If 500,000 nodes acknowledge every request, acknowledgements are another broadcast-scale workload. Acknowledge batches and aggregate through node → regional collector → global status rather than store one row per node per purge indefinitely.

**What I would say aloud:** “The scale calculation rules out direct per-request broadcast. I’ll distribute compact monotonic generations and use physical deletion as an optimization.”

---

## 2. Core entities (~2 minutes)

Start with the nouns, without prematurely expanding every table:

- **CacheNamespace** — tenant-scoped cache domain and policy.
- **CacheObject** — key, variants, payload, TTL, tags, and the generations captured when filled.
- **InvalidationRequest** — selector, consistency mode, operation state, and idempotency identity.
- **SelectorGeneration** — monotonic generation for an exact key, tag, or prefix.
- **DeliveryBatch** — compact set of invalidations sent to a region or node group.
- **RegionalCheckpoint** — highest log positions and batch status applied in a region.
- **CacheNode** — region, subscription shards, health, and last heartbeat.

**What I would say aloud:** “The two important entities are the invalidation request for workflow and the selector generation for correctness. Delivery batches and checkpoints are derived operational state.”

---

## 3. API or system interface (~5 minutes)

The caller’s `tenant_id`, roles, and allowed namespaces come from the authenticated token. They are never accepted as authoritative fields in the request body.

### Submit an exact-key invalidation

```http
POST /v1/cache-namespaces/product-pages/invalidations
Authorization: Bearer <publisher-token>
Idempotency-Key: 01JH2K...
Content-Type: application/json

{
  "selector": {
    "type": "KEYS",
    "keys": [
      "/products/sku-123?lang=en&encoding=br",
      "/products/sku-123?lang=es&encoding=br"
    ]
  },
  "mode": "STRICT",
  "reason": "price correction"
}
```

```http
HTTP/1.1 202 Accepted
```

```json
{
  "invalidation_id": "inv_7c91",
  "state": "COMMITTED",
  "committed_generation": 48102,
  "status_url": "/v1/cache-namespaces/product-pages/invalidations/inv_7c91"
}
```

The same `Idempotency-Key` and canonical request hash return the same operation. Reusing the key with different content returns `409 Conflict`.

### Submit a tag invalidation

```http
POST /v1/cache-namespaces/product-pages/invalidations

{
  "selector": {
    "type": "TAG",
    "tags": ["catalog-version:884", "brand:acme"]
  },
  "match": "ANY",
  "mode": "STANDARD"
}
```

For `ANY`, an object matching either tag becomes invalid. Supporting arbitrary Boolean expressions would complicate generation checks; keep the first version to `ANY` or `ALL` over at most 100 tags.

### Submit a bounded prefix invalidation

```http
POST /v1/cache-namespaces/product-pages/invalidations

{
  "selector": {
    "type": "PREFIX",
    "prefix": "/products/category/shoes/",
    "max_depth": 4
  },
  "mode": "STANDARD"
}
```

The namespace defines a normalized key format. Prefixes must end at configured path boundaries; a caller cannot submit the empty prefix without a privileged “purge namespace” role.

### Read status

```http
GET /v1/cache-namespaces/product-pages/invalidations/inv_7c91
```

```json
{
  "invalidation_id": "inv_7c91",
  "state": "PROPAGATING",
  "mode": "STRICT",
  "committed_at": "2026-12-12T06:58:12Z",
  "regions_total": 300,
  "regions_applied": 296,
  "reachable_nodes_estimate": 498210,
  "nodes_applied_estimate": 497992,
  "p50_apply_ms": 840,
  "p99_apply_ms": 9200,
  "lagging_regions": ["af-south-2", "ap-east-3"],
  "strict_freshness_active": true
}
```

Progress counts are operational estimates; strict correctness comes from committed generations, not the dashboard.

### Internal cache-node interface

```protobuf
rpc SubscribeInvalidations(SubscribeRequest)
    returns (stream InvalidationBatch);

rpc AckBatch(AckBatchRequest) returns (AckBatchResponse);

rpc GetSelectorGenerations(GenerationRequest)
    returns (GenerationResponse);

rpc FetchGenerationSnapshot(SnapshotRequest)
    returns (stream SnapshotChunk);
```

A batch carries `namespace_id`, selector hashes, generation numbers, ingress log positions, and checksum. Node authentication uses mutual TLS and short-lived workload identities.

**What I would say aloud:** “The user API is asynchronous because global completion takes seconds or minutes. The response distinguishes the correctness milestone—generation committed—from the operational milestone—deletions propagated.”

---

## 4. Data flow

1. Authenticate and authorize the publisher; normalize the selector.
2. Enforce quotas, request size, and dangerous-prefix policy.
3. Deduplicate by idempotency key.
4. In one durable commit, create the invalidation and advance selector generation(s).
5. Append an event to a partitioned global invalidation log.
6. Fan the event to regional logs, batching compatible selectors.
7. Regional distributors push batches to cache-node subscription groups.
8. Nodes update local generation tables atomically, evict matching entries opportunistically, and acknowledge a batch checkpoint.
9. Regional collectors aggregate progress and publish status.
10. Anti-entropy compares checkpoints and generation digests, repairing missed batches or installing a compact snapshot.

---

## 5. High-level design (~10–15 minutes)

Following the delivery approach, build the simplest complete system one operation at a time.

```mermaid
flowchart TD
    P["Publisher"] --> A["Invalidation API"]
    A --> G["Generation Store"]
    A --> L["Global Invalidation Log"]
    L --> R["Regional Fan-out"]
    R --> N["Cache Nodes"]
    N --> C["Regional Ack Collector"]
    C --> S["Status Store"]
    A --> S
```

### Operation 1: commit an exact-key invalidation

The API gateway authenticates the caller, derives tenant and namespace, rate-limits by tenant, and forwards a canonicalized request to the Invalidation API.

Introduce the fields needed now:

```text
InvalidationRequest {
  invalidation_id
  tenant_id, namespace_id
  selector_type
  normalized_selectors[]
  mode
  state
  idempotency_key
  canonical_request_hash
  committed_generations[]
  created_by, created_at
}

SelectorGeneration {
  namespace_id
  selector_type
  selector_hash
  generation
  last_invalidation_id
  updated_at
}
```

For a strict request, a transaction in a consensus-backed or serializable sharded metadata store performs compare-and-increment for each selector, writes the request, and writes an outbox event. The outbox avoids a dual-write bug where metadata commits but queue publication fails. A relay publishes committed outbox rows to the global invalidation log and marks them sent idempotently.

For standard requests, we still allocate a monotonic generation. This prevents a delayed cache fill from resurrecting old data even if readers do not synchronously verify the generation on every hit.

The API returns `202` once generation and outbox state are durable—not after worldwide delivery.

### Operation 2: populate and read a cache object safely

The invalidation design must change fills; otherwise this race loses:

1. cache miss begins an origin fetch under generation 9;
2. publisher commits purge generation 10;
3. slow origin response writes the old representation into cache after the purge.

Each object stores the selector generations captured at fill time:

```text
CacheObjectMetadata {
  namespace_id
  canonical_key
  variant_key
  object_version
  key_generation
  prefix_generation_vector[]
  tag_generations[]
  tags[]
  expires_at
  payload_checksum
}
```

On fill, the cache node reads relevant generations before fetching origin, then checks again before publishing the object. If any generation advanced, it discards or refetches the response. The second check is essential.

On a cache hit:

- STANDARD mode compares the object against the node’s local generation table. Propagation delay can therefore permit bounded staleness.
- STRICT mode requires the node’s generation view to be sufficiently fresh. It may use a short-lived signed freshness lease, such as “this namespace’s generation shard is current through log position 7,841,992 until time T.” If the lease expires and the node cannot refresh, it treats the object as a miss rather than serving it.

This converts physical delete from the correctness mechanism into memory reclamation.

### Operation 3: global propagation without a broadcast storm

Partition the global log by `(tenant_id, namespace_id, selector_hash_prefix)` so overlapping selectors retain order while unrelated tenants scale independently. A globally replicated log or a home-region log with durable cross-region replication can work. We will use one home region per namespace plus replicated metadata, because strict ordering across active-active writers is otherwise expensive.

Each of 300 regions runs a fan-out consumer. It reads global partitions assigned to namespaces present in that region and writes a regional durable log. Regional distributors batch events for 10–50 ms or until a size limit, then push one batch to subscription groups.

Do not create one queue per cache process. Instead:

- a regional log is partitioned into, say, 1,024 delivery shards;
- each cache process subscribes to shards for namespaces it stores;
- distributors maintain long-lived streams and send compressed batches;
- nodes acknowledge the highest contiguous batch sequence per delivery shard.

```text
DeliveryBatch {
  region_id
  delivery_shard
  first_seq, last_seq
  invalidations[] {
    namespace_id
    selector_type
    selector_hash_or_value
    generation
    invalidation_id
  }
  checksum
}
```

Duplicates are safe: a node applies `local_generation = max(local_generation, received_generation)`. Out-of-order batches may update generations immediately, but the contiguous checkpoint advances only when gaps close.

### Operation 4: apply invalidations at a cache node

The node first persists the new generations to a small local database or replicated in-memory table with a write-ahead log. Only then does it acknowledge. It can immediately stop serving objects with older metadata.

Physical eviction happens asynchronously:

- exact key: delete from the main key index;
- tag: enqueue the tag’s local posting list for deletion;
- prefix: scan the local ordered key index within prefix bounds;
- broad selector: rely on generation mismatch and reclaim during normal eviction/compaction.

This ordering matters. If a node deletes objects first and crashes before persisting the generation, a stale fill can reappear after restart.

### Operation 5: status and completion

Per-node acknowledgements are aggregated. A regional collector tracks active nodes from service discovery and their highest contiguous batch sequences. Every few seconds it reports compact regional summaries:

```text
RegionalCheckpoint {
  region_id
  delivery_shard
  contiguous_seq
  active_nodes
  nodes_at_or_above_seq
  oldest_lag_seconds
  digest
  updated_at
}
```

The status service maps an invalidation’s global log position to regional checkpoints and reports approximate node coverage. A region is `APPLIED` when all currently reachable nodes that advertise the namespace have acknowledged the relevant position. Nodes offline longer than a policy threshold are classified separately, not silently counted as complete.

### Operation 6: recovery and anti-entropy

Push delivery alone is insufficient. A node reconnects with its per-shard checkpoint. If retained logs cover the gap, the distributor replays batches. If the gap is older than retention or too large, the node downloads a versioned generation snapshot plus subsequent log tail.

Nodes periodically exchange or report generation digests—Merkle-tree roots over selector-generation shards. A mismatch triggers subtree comparison and repair. This catches software bugs or storage corruption that acknowledgements alone miss.

**Dialogue**

**Interviewer:** Why keep both a generation store and an invalidation log?

**Candidate:** “The generation store is the current correctness state; the log is the ordered distribution and recovery history. A transactional outbox binds them so a committed generation is eventually published even if the API crashes.”

---

## 6. Deep dives (~10–15 minutes)

### Deep dive 1: preventing stale resurrection and defining strict freshness

#### Where the baseline breaks

Deleting cached objects does not protect against concurrent fills, delayed writes, process restarts, missed invalidations, or a node disconnected during the purge. A fast deletion pipeline can still be incorrect.

#### Plausible approaches

| Approach | Advantages | Problems |
|---|---|---|
| Delete messages only | Simple | Missed messages and fill races resurrect stale content |
| Very short object TTLs | No invalidation state | Higher origin load; cannot guarantee immediate freshness |
| Versioned cache keys | Excellent when publisher knows content version | Requires every client/URL to carry new version; broad tag purge awkward |
| Selector generations | Monotonic, compact, works with lazy deletion | Read/fill path must compare relevant generations |

#### Selection

Use selector generations, with versioned URLs encouraged when the product can support them. Versioned URLs are ideal for immutable assets; invalidation remains necessary for mutable URLs, emergency purges, authorization changes, and mistakes.

#### Generation comparison

An object is valid only if all captured generations equal or exceed the minimum current generations:

```text
valid(object) =
  object.key_generation    >= current(key)
  AND every object tag generation >= current(tag)
  AND every applicable prefix generation >= current(prefix)
```

Because generations only increase, duplicated or reordered messages cannot make an object valid again.

For strict freshness, cache nodes obtain signed freshness leases from regional generation replicas. A lease includes namespace, metadata-shard version, log position, expiry, and signature. The regional replica issues it only after confirming it has applied the globally committed position required for that namespace.

The strict invalidation API should return only after the authoritative generation transaction commits. A cache node with a lease predating that commit could still serve stale data until its lease expires. Therefore the contract must state the maximum lease duration—for example 250 ms—or the purge service must revoke leases through a low-latency epoch channel before returning. The simpler interview choice is:

- strict create p99 may be up to 500 ms;
- lease duration is 200 ms;
- the API waits until the old lease epoch is no longer valid before declaring `strict_freshness_active=true`.

This produces a clear bound rather than claiming instantaneous global knowledge. If a node’s clock is unreliable, use server-issued monotonic lease deadlines and a conservative skew allowance; nodes with excessive skew fail closed for strict hits.

#### Fill race protocol

1. Read current selector generations `G0`.
2. Fetch origin with an optional origin version/ETag.
3. Read generations `G1`.
4. Publish only if `G1 == G0`; otherwise discard and retry.
5. Store the origin version as additional protection against an older response overwriting a newer one.

Use singleflight per cache key so thousands of misses after a purge share one origin fetch. Add randomized soft-expiry and request coalescing to avoid a thundering herd.

#### Failure modes and observability

- expired freshness lease: strict hit becomes a miss;
- generation replica lag: stop issuing leases, alert, shed nonessential work;
- clock skew: reject lease, fall back to origin;
- generation-store quorum loss: existing strict leases expire; new strict purges fail rather than claim success;
- fill retry storm: cap retries and serve origin response without caching.

Track strict lease issuance latency, lease refresh failures, stale-object preventions, generation lookup p99, discarded fills, origin amplification, and fail-closed misses.

**What I would say aloud:** “Deletion is an optimization. The monotonic generation check is the invariant that prevents a stale object from becoming valid again.”

### Deep dive 2: tag and prefix invalidation without central expansion

#### Where the baseline breaks

A tag can match millions of objects across thousands of nodes. Expanding a tag centrally into exact keys creates huge queues, requires a globally current reverse index, and delays the moment correctness takes effect.

#### Plausible approaches

| Approach | Advantages | Problems |
|---|---|---|
| Central tag-to-key index, expand every purge | Precise deletion list | Very large index and burst amplification |
| Scan all cached objects | No index | O(total objects), far too slow |
| Per-node reverse indexes | Deletion work local to stored objects | Extra memory and update cost on fills |
| Tag/prefix generations plus lazy cleanup | O(1) logical invalidation | Old bytes remain until reclaimed |

#### Selection

Commit tag or prefix generation centrally for immediate logical invalidation. Maintain optional local indexes for fast memory reclamation. Do not require a complete global object list.

For tags, each node maintains a compact posting list from `tag_hash` to local object IDs. For common tags with millions of entries, use segmented append-only postings and tombstone segments during eviction. If index memory exceeds a threshold, the node may skip eager deletion and rely on generation checks plus normal cache eviction.

For prefixes, canonical keys are stored in an ordered local index. A prefix maps to a range `[prefix, prefix_successor)`. Bounded path-depth rules prevent accidental root purges and make authorization understandable.

The harder issue is determining which prefix generations apply during a read. Checking every historic prefix is impossible. Use a per-namespace prefix trie in the generation service and distribute a compact trie snapshot to nodes. Lookup cost is O(key length), returning generations on the path. Updates are small deltas; broad purges modify one trie node.

Limit pathological metadata:

- maximum active tags per object: 20;
- maximum strict prefixes per namespace: configurable, such as 100,000;
- collapse redundant prefixes: invalidating `/a/` at generation 12 can subsume older child prefixes for correctness;
- garbage-collect generation records only after maximum object TTL plus offline-node retention;
- privileged approval for namespace-wide purges.

#### Hot selector protection

A major publisher may invalidate the same tag thousands of times per second. Coalesce pending events to the highest generation before regional delivery. Do not coalesce across a required audit boundary: status retains individual request IDs but delivery can send one record containing `generation=900` that subsumes 801–899.

Use per-tenant token buckets and weighted-fair scheduling. Reserve a small emergency lane for security purges, protected by stricter authorization and audit requirements, so a bulk marketing purge cannot block credential-revocation content.

#### Tradeoff

Lazy invalidation means stale bytes consume cache capacity temporarily. Eager local cleanup improves hit rate and memory reuse but is not required for freshness. This is a deliberate separation of correctness and efficiency.

Metrics: selectors committed/s, coalescing ratio, tag posting-list bytes, prefix-trie size, eager-delete backlog, lazy-invalid bytes, tenant throttles, and origin miss amplification.

**What I would say aloud:** “I invalidate the selector, not every object name. Nodes can reclaim matching bytes locally, but a single generation update makes all old matches logically invalid.”

### Deep dive 3: queue fan-out, regional outages, and completion semantics

#### Where the baseline breaks

A central broker with 500,000 consumers becomes a connection, bandwidth, and acknowledgement bottleneck. A regional partition can last hours, nodes can churn, and log retention is finite. Counting every disconnected node as incomplete forever makes status useless; ignoring them makes it misleading.

#### Plausible approaches

| Approach | Advantages | Problems |
|---|---|---|
| Central queue to every node | Simple topology | Global bottleneck and blast radius |
| Best-effort pub/sub | Low latency | Missed messages lack repair path |
| Hierarchical durable logs | Regional isolation, batching, replay | More components and checkpoint management |
| Periodic full snapshots only | Simple recovery | Slow propagation and expensive snapshots |

#### Selection

Use a durable global log, per-region durable logs, streaming node delivery, hierarchical acknowledgement aggregation, and generation snapshots for gaps beyond retention.

The global log is partitioned and replicated across three availability zones. Regions pull rather than requiring the global service to maintain 500,000 push connections. Within a region, distributors are stateless over the regional log and rebalance delivery shards through leases.

#### Ordering and checkpoint rules

- Preserve order per `(namespace, selector_hash)` partition.
- A node may apply a higher generation before a missing lower generation because `max` is safe.
- Advance the replay checkpoint only through the highest contiguous batch sequence.
- Acknowledge after local generation persistence, before or after physical deletion.
- Retain regional logs for, say, 24 hours and global logs for 7 days; older reconnects install snapshots.

#### Completion states

Expose explicit milestones:

```text
COMMITTED       generation durable
REGIONAL        every healthy region ingested the event
QUORUM_APPLIED  propagation SLO reached (for example 99.99% reachable nodes)
APPLIED         all currently reachable subscribed nodes acknowledged
EXPIRED         operation left detailed tracking retention
```

Report offline nodes separately. A node returning after `APPLIED` cannot serve old strict data because its freshness lease is expired; before joining traffic it must catch up or install a snapshot.

#### Regional outage

If a region is disconnected:

- STANDARD caches may continue serving based on local state and TTL; status shows the region as unreachable.
- STRICT caches lose freshness leases and fail closed to origin or a healthy neighboring region.
- the regional log resumes from its global checkpoint after reconnect;
- if the gap exceeds retention, install the latest generation snapshot, verify its digest, then replay the tail.

#### Backpressure and overload

Regional consumers publish lag. When lag rises, the global tier increases batching and coalesces selectors to highest generations. Per-tenant fair queues prevent a single bulk purge from starving others. If a node cannot keep up, distributors stop buffering unbounded data per connection; they disconnect it and require checkpoint replay.

Dead-letter queues are appropriate for malformed events but not for transient delivery failures. A committed, valid invalidation cannot be abandoned in a DLQ; retry or snapshot repair must eventually convey its effect.

#### Reliability and observability

Measure end-to-end commit-to-apply histograms by region and tenant, global/regional log lag, connected subscribers, replay rate, snapshot installs, checksum errors, generation-digest mismatches, batch compression, ack lag, and SLO burn rate. Trace one sampled invalidation through API, outbox, global offset, regional offset, and node checkpoint using the same operation ID.

Alert on:

- strict generation committed but no global-log publication;
- any healthy region beyond its 30-second SLO;
- regional checkpoint regression;
- large digest mismatch;
- subscriber population dropping unexpectedly;
- origin load spikes correlated with purges.

**What I would say aloud:** “The log gets an event close to every region, regional streams get it close to every node, and anti-entropy proves we can repair what streaming missed.”

---

## 7. Final design, requirements check, follow-ups, and pitfalls

## Concise final design

The platform accepts authenticated, tenant-scoped exact-key, tag, and bounded-prefix invalidations. A serializable metadata transaction deduplicates the request, advances monotonic selector generations, and writes an outbox event. The API returns after that correctness state is durable.

An outbox relay publishes to a partitioned global log. Each region pulls relevant partitions into a regional durable log, coalesces and batches events, and streams them to cache nodes. Nodes persist `max(local_generation, received_generation)` before acknowledging, reject cached objects carrying older key/tag/prefix generations, and delete matching bytes asynchronously.

Strict freshness uses short-lived generation-view leases. After a purge commits and old leases expire, a node unable to refresh treats the object as a miss rather than serving potentially stale data. Standard mode favors availability and accepts bounded propagation delay.

Hierarchical checkpoints aggregate progress without a per-request global acknowledgement explosion. Replay repairs short outages; versioned generation snapshots and Merkle-digest anti-entropy repair long gaps or corruption. Tenant quotas, fair scheduling, selector coalescing, and adaptive batching protect the service during purge storms.

```mermaid
flowchart TD
    A["Authenticated Purge API"] --> M["Generation Metadata + Outbox"]
    M --> G["Partitioned Global Log"]
    G --> R["Regional Logs and Fan-out"]
    R --> N["Generation-aware Cache Nodes"]
    N --> K["Aggregated Checkpoints"]
    K --> O["Status and SLO Monitoring"]
```

## Requirements check

| Requirement | How it is satisfied |
|---|---|
| Exact-key purge | Key generation plus optional direct local deletion |
| Tag purge | O(1) tag-generation commit; per-node posting lists for cleanup |
| Prefix purge | Prefix-trie generation; local ordered-index cleanup |
| Fast global propagation | Global-to-regional durable logs, streaming, batching, coalescing |
| No stale resurrection | Fill-time double generation check and monotonic object metadata |
| Strict freshness | Short freshness leases; fail closed on unverifiable cache hits |
| High submission availability | Stateless multi-AZ API and replicated metadata/log |
| Duplicate and reordered delivery | Idempotent `max` generation updates and contiguous checkpoints |
| Regional outage recovery | Replay within retention; snapshot plus tail beyond retention |
| Observable completion | Explicit milestones and hierarchical regional/node checkpoints |

## Realistic interviewer follow-up questions with strong sample answers

### 1. Why not rely exclusively on TTLs?

**Strong answer:** “TTLs bound staleness but do not satisfy emergency or strict purges unless they are extremely short, which destroys cache efficiency and overloads origin. I still use TTL as a safety bound and garbage-collection aid, while generations provide explicit invalidation.”

### 2. Does strict mode really guarantee immediate global invalidation?

**Strong answer:** “No distributed system can make disconnected nodes learn an event instantaneously. The precise contract is that after the strict commit barrier and old freshness leases expire—bounded here at roughly 200 ms—nodes may serve only from a generation view certified current. Isolated nodes fail closed. I would state that bound explicitly rather than claim magic immediacy.”

### 3. How do cache variants work?

**Strong answer:** “The canonical object identity includes dimensions that affect representation—language, encoding, device class, authorization cohort where caching is allowed. A publisher can invalidate one full variant key or a base resource tag shared by all variants. Normalization rules are versioned per namespace so producer and cache agree.”

### 4. What if a node receives generation 12 before generation 11?

**Strong answer:** “It can safely apply 12 because generations are monotonic and 12 subsumes 11. It does not advance its contiguous replay checkpoint past the missing batch, so reconnect and audit still repair the gap. Correctness and transport bookkeeping are separate.”

### 5. How would you purge the entire namespace?

**Strong answer:** “Maintain a namespace generation captured by every object. A privileged namespace purge increments that one value, logically invalidating everything in O(1). Require elevated authorization, confirmation, low rate limits, and a full audit trail because origin load may spike.”

### 6. How do you stop a purge from causing an origin outage?

**Strong answer:** “Use request coalescing, soft expiry, randomized refill, origin concurrency budgets, and stale-if-error only where the consistency policy permits it. Broad purges can be staged for standard mode. Security-sensitive strict purges prioritize freshness and may shed load rather than serve stale content.”

### 7. Where is the linearization point?

**Strong answer:** “For a selector, it is the serializable generation update. Any fill that began earlier must recheck before publication. Strict read enforcement becomes globally effective at the documented lease-expiry barrier.”

### 8. How do you garbage-collect old generation metadata?

**Strong answer:** “Keep it at least through maximum object TTL, maximum supported offline period, log retention, and clock-skew margin. Before deletion, compact generations into namespace or trie snapshots. A returning node installs a current snapshot rather than assuming a missing record means generation zero.”

### 9. Would you use Kafka?

**Strong answer:** “Kafka or a similar partitioned log fits global and regional durable streams, but naming it is less important than the semantics: partition ordering, replay, retention, consumer checkpoints, backpressure, and cross-region durability. Node delivery likely uses custom long-lived gRPC streams backed by the regional log rather than one Kafka consumer group per process.”

### 10. What if the generation transaction commits but the service crashes before publishing?

**Strong answer:** “The event is in the same transaction’s outbox. A relay retries publication with the invalidation ID as the deduplication key. Strict readers are already protected by the authoritative generation and lease barrier; delayed publication mainly delays eager local cleanup and standard-mode propagation.”

### 11. Why not maintain a global tag-to-object index?

**Strong answer:** “It would be expensive to keep consistent with 50 billion churn-heavy objects and would turn a popular-tag purge into millions of messages. Selector generations make correctness O(1); local indexes only cover objects a node actually stores and are optional for reclamation.”

### 12. How would you test this system?

**Strong answer:** “Use deterministic race tests for fill-versus-purge, property tests that generations never decrease, fault injection between metadata and outbox relay, reordered and duplicated batches, region disconnection beyond retention, node restart before acknowledgement, corrupt snapshots, and load tests measuring origin amplification during broad purges.”

## Common pitfalls

1. **Broadcasting every invalidation directly to every cache node.** The fan-out arithmetic is untenable.
2. **Equating deletion with correctness.** Concurrent fills can resurrect stale objects.
3. **Claiming exactly-once delivery.** Use at-least-once messages with idempotent monotonic effects.
4. **Expanding popular tags into millions of keys centrally.** Commit a tag generation instead.
5. **Ignoring prefix lookup cost.** Use normalized boundaries and a compact prefix trie.
6. **Acknowledging before persisting local generation state.** A restart can forget the purge.
7. **Treating status estimates as the source of truth.** Correctness comes from generations and leases.
8. **Calling a purge globally instantaneous.** State a concrete lease or propagation bound and isolation behavior.
9. **Forgetting tenant fairness.** One bulk customer can starve urgent purges.
10. **Buffering infinitely for slow nodes.** Disconnect and replay from durable checkpoints.
11. **Having no recovery beyond log retention.** Provide generation snapshots plus tail replay.
12. **Deleting generation records too early.** Offline nodes or long-lived objects can become incorrectly valid.
13. **Ignoring origin load after broad purges.** Add singleflight, refill smoothing, and origin budgets.
14. **Supporting arbitrary regex invalidation.** It creates unpredictable scans and authorization hazards.

## A polished 90-second closing summary

> “I separated logical invalidation from physical eviction. The API authenticates the publisher, normalizes exact-key, tag, or bounded-prefix selectors, advances monotonic selector generations in a serializable metadata store, and writes an outbox event. That generation update is the correctness point; the API does not wait for 500,000 nodes.
>
> “The outbox feeds a partitioned global log. Regions pull into local durable logs, coalesce and batch events, and stream them to cache nodes. Nodes persist the highest generation before acknowledging, compare object key, tag, and prefix generations on reads, and delete matching bytes asynchronously. Cache fills read generations before the origin request and recheck before publishing, preventing an in-flight old response from resurrecting purged data.
>
> “Standard mode favors availability with bounded propagation delay. Strict mode uses short-lived freshness leases, so after the commit barrier a disconnected node fails closed instead of serving unverifiable content. Hierarchical checkpoints provide status, while replay, snapshots, and Merkle-digest anti-entropy repair missed delivery. Tenant quotas, weighted fairness, batching, and selector coalescing keep purge storms from overwhelming queues or origins.”

## Public guidance referenced

- [Hello Interview — System Design Delivery Framework](https://www.hellointerview.com/learn/system-design/in-a-hurry/delivery)
- [Hello Interview — API Design for System Design Interviews](https://www.hellointerview.com/learn/system-design/core-concepts/api-design)
- [Hello Interview — Data Modeling for System Design Interviews](https://www.hellointerview.com/learn/system-design/core-concepts/data-modeling)
- [Hello Interview — What Is Expected at Each Level](https://www.hellointerview.com/blog/the-system-design-interview-what-is-expected-at-each-level)
