# Design a Global Data Lineage and Impact Analysis Platform

**Difficulty:** Senior-level  
**Primary themes:** metadata pipelines, graph databases, queues, idempotency, consistency, reliability, indexing, observability

> **Interview-time budget vs. this walkthrough:** In a 45–60 minute interview, spend roughly 5 minutes on requirements, 2 minutes on core entities, 5 minutes on interfaces, 10–15 minutes on the simplest complete design, and 10–15 minutes on deep dives. This educational version is intentionally fuller than what you would say aloud.

## Why this problem today

Recent repository walkthroughs covered global cache invalidation, online database repartitioning, progressive deployment, serverless inference, API metering, traffic replay, bulk exports, secondary-index construction, and data-quality monitoring. Today rotates toward a graph-shaped metadata system: ingesting lineage from heterogeneous tools and answering impact-analysis queries over a continually changing dependency graph.

The presentation follows the public [Hello Interview delivery framework](https://www.hellointerview.com/learn/system-design/in-a-hurry/delivery): clarify requirements, identify entities, define the contract, build a complete baseline one operation at a time, and then evolve it through deep dives. Hello Interview’s guidance also recommends introducing detailed fields alongside the components that need them and using API operations to drive the high-level design. The walkthrough itself is original.

---

## Interviewer prompt

> Design a global data-lineage platform for a large company. It should ingest metadata from warehouses, streaming systems, orchestration tools, dashboards, and ML pipelines; show upstream and downstream dependencies; and answer questions such as, “Which dashboards and models will break if this column changes?”

## Targeted clarifying questions and assumed interviewer answers

**Candidate:** What granularity of lineage is required?

**Interviewer:** Dataset-level lineage is required. Column-level lineage is required when connectors can provide it, but the system should represent partial or unknown lineage explicitly.

**Candidate:** Are updates pushed or discovered by polling?

**Interviewer:** Both. Tools can emit lineage events, connectors can poll APIs, and query-log parsers can infer lineage from SQL.

**Candidate:** What are the main user operations?

**Interviewer:** Search for an asset, view its immediate graph, run bounded upstream or downstream impact analysis, and inspect why an edge exists. Platform teams also need ingestion status and replay.

**Candidate:** How fresh must lineage be?

**Interviewer:** Event-based sources should appear within 60 seconds at p99. Poll-based connectors may lag by 15 minutes. Impact analysis should make its freshness watermark visible.

**Candidate:** What scale should I assume?

**Interviewer:** 100 million assets, 2 billion active edges, 5 million metadata changes per minute at peak, 50,000 graph queries per second, and 100,000 tenants or organizational scopes.

**Candidate:** How large can an impact query be?

**Interviewer:** Interactive queries default to four hops and 10,000 returned nodes. Larger analyses are asynchronous exports.

**Candidate:** What consistency is required?

**Interviewer:** Ingestion can be eventually consistent, but a user should never see an edge attributed to the wrong tenant. Replayed events must not duplicate edges. Deletions and renames must converge correctly.

**Candidate:** Are cycles possible?

**Interviewer:** Yes. Views, feedback pipelines, and orchestration dependencies can create cycles. Traversal must terminate.

**Candidate:** Is authorization inherited through the graph?

**Interviewer:** No. Users may learn that a restricted downstream dependency exists, but not its sensitive name or metadata unless authorized. Explain authorization during traversal.

**Candidate:** What is out of scope?

**Interviewer:** Executing data pipelines, fixing broken assets, enforcing data contracts, and storing the actual table contents.

**What I would say aloud:** “This is a metadata graph, not a data warehouse. I’ll separate immutable ingestion facts from a materialized current graph so replay is safe and impact queries remain fast.”

---

## 1. Requirements (~5 minutes)

### Core functional requirements

1. **Ingest and reconcile lineage metadata** from push events, polling connectors, and SQL/query-log inference.
2. **Discover and traverse dependencies**: search for assets, show direct lineage, and run bounded upstream/downstream impact analysis with edge evidence.
3. **Operate the platform safely**: monitor connector freshness, replay events, handle deletes/renames, isolate tenants, and expose confidence and freshness.

### Quantified non-functional requirements

| Goal | Target | Design consequence |
|---|---:|---|
| Event freshness | p99 under 60 s from accepted event to queryable graph | Durable partitioned log and continuously updated graph projection |
| Interactive query latency | p95 under 500 ms for ≤4 hops and ≤10,000 results | Bounded traversal, adjacency-oriented storage, caching |
| Ingestion throughput | 5 million changes/minute ≈ 83,000/s; design for 250,000/s bursts | Partitioned queues, batching, idempotent consumers |
| Availability | 99.9% ingestion API; 99.95% graph reads | Multi-AZ services; reads may use last materialized graph during ingestion impairment |
| Durability | No acknowledged lineage fact lost; duplicate delivery expected | Replicated append log and deterministic event identity |
| Tenant isolation | Zero cross-tenant data leakage | Tenant in every key, partition, index, authorization check, and cache key |

### Scope and consistency/availability contract

The ingestion API provides durable acceptance: after success, the event is in a replicated log. The current graph is eventually consistent and exposes a watermark such as “materialized through 12:04:31 UTC.” Read-your-writes is optional: callers may pass the accepted log position and request that a query wait up to two seconds for the projection to reach it.

Within one source connector, changes for the same asset are processed in source-version order. Across independent sources, the reconciler applies deterministic precedence and confidence rules. We do not promise one global order across all metadata changes.

Graph reads favor availability. If projection workers are delayed, users can query the last materialized graph with a visible stale watermark. Authorization fails closed: if policy evaluation is unavailable and cached authorization has expired, restricted attributes are hidden.

### Scale estimates that affect design

- `5,000,000 / 60 ≈ 83,333` metadata changes/s. At 2 KB/event, average ingress is about **167 MB/s** before replication. A single relational writer is not appropriate; use a partitioned log and batch consumers.
- `2 billion` edges at roughly 100 bytes of compact adjacency metadata is **200 GB raw**. With reverse adjacency, indexes, versions, and 3× replication, practical storage is multiple terabytes—large but tractable as a sharded graph projection.
- 50,000 queries/s × even 1,000 visited nodes averages **50 million node visits/s**. Query bounds and adjacency locality matter more than graph-theory sophistication.
- A single widely used source table may have millions of downstream assets. Returning them interactively is impossible; cap responses, rank results, and move exhaustive analyses to asynchronous jobs.
- Caching a 4-hop result is risky because every adjacent edge change could invalidate it. Cache asset summaries and first-hop adjacency aggressively; cache deeper traversals briefly with graph-version watermarks.

**What I would say aloud:** “The numbers lead me to an event-sourced ingestion path and a separate graph read model. The graph is a projection we can rebuild, not the only copy of lineage truth.”

---

## 2. Core entities (~2 minutes)

- **Tenant** — isolation boundary and policy scope.
- **Asset** — table, column, topic, job, dashboard, model, feature, or file collection.
- **LineageEdge** — directed dependency from upstream asset to downstream asset.
- **Evidence** — connector record, SQL statement, job run, or manual assertion supporting an edge.
- **Connector** — metadata producer, cursor, health, and freshness policy.
- **LineageEvent** — immutable accepted fact or retraction.
- **GraphSnapshot/Watermark** — projection version visible to queries.
- **ImpactJob** — asynchronous analysis exceeding interactive limits.

**What I would say aloud:** “Evidence is separate from the edge because several sources may assert the same dependency. Removing one assertion should not delete an edge still supported elsewhere.”

---

## 3. API or system interface (~5 minutes)

Identity and `tenant_id` are derived from the authenticated principal. Connectors use workload identities with namespace-scoped permissions.

### Ingest lineage events

```http
POST /v1/lineage-events:batch
Authorization: Bearer <connector-token>
Idempotency-Key: batch-20261213-000481
Content-Type: application/json

{
  "source": "snowflake-prod-us",
  "events": [
    {
      "event_id": "01JH6A2Y8T9K",
      "source_version": 884102,
      "type": "UPSERT_EDGE",
      "upstream": {"urn": "urn:table:sales.orders"},
      "downstream": {"urn": "urn:view:finance.daily_revenue"},
      "edge_type": "READS_FROM",
      "evidence": {
        "kind": "QUERY",
        "query_id": "q_9918",
        "observed_at": "2026-12-13T07:02:11Z"
      }
    }
  ]
}
```

```json
{
  "accepted": 1,
  "rejected": 0,
  "ingress_partition": 412,
  "through_position": 91822018
}
```

The event ID is stable across retries. The batch key deduplicates whole-request retries; event IDs deduplicate partial retries.

### Search assets

```http
GET /v1/assets:search?q=daily%20revenue&type=TABLE,VIEW,DASHBOARD&limit=20
```

```json
{
  "results": [
    {
      "asset_id": "ast_72",
      "urn": "urn:view:finance.daily_revenue",
      "display_name": "finance.daily_revenue",
      "type": "VIEW",
      "owner": "finance-data",
      "certification": "VERIFIED"
    }
  ],
  "graph_watermark": "2026-12-13T07:02:29Z"
}
```

### Traverse lineage

```http
POST /v1/assets/ast_72/lineage:traverse
Content-Type: application/json

{
  "direction": "DOWNSTREAM",
  "max_hops": 4,
  "max_nodes": 10000,
  "asset_types": ["VIEW", "DASHBOARD", "MODEL"],
  "minimum_confidence": 0.8,
  "include_evidence": true
}
```

```json
{
  "root": "ast_72",
  "nodes": [
    {"asset_id":"ast_93","type":"DASHBOARD","display_name":"Executive Revenue"}
  ],
  "edges": [
    {
      "edge_id":"edge_601",
      "from":"ast_72",
      "to":"ast_93",
      "type":"CONSUMED_BY",
      "confidence":0.98,
      "evidence_count":3
    }
  ],
  "truncated": false,
  "graph_watermark": "2026-12-13T07:02:29Z"
}
```

### Column-change impact analysis

```http
POST /v1/assets/col_orders_total/impact-analyses

{
  "change": {"type":"BREAKING_TYPE_CHANGE","from":"DECIMAL(12,2)","to":"STRING"},
  "max_hops": 6,
  "include_low_confidence": false
}
```

Small analyses return `200`. Large ones return `202` with an `impact_job_id` and status URL.

### Connector status and replay

```http
GET /v1/connectors/snowflake-prod-us/status
POST /v1/connectors/snowflake-prod-us:replay
```

Replay accepts a source cursor range and requires elevated authorization. It creates new delivery attempts but preserves original event IDs.

**What I would say aloud:** “The interface has one write contract—immutable lineage events—and two read contracts—search and bounded traversal. Large graph expansion becomes an asynchronous job rather than breaking the interactive SLO.”

---

## 4. Data flow

1. Connectors emit or discover metadata changes.
2. The ingestion API authenticates, validates, assigns a receipt position, and appends to a replicated log.
3. Normalizers convert source-specific identifiers and schemas into canonical asset URNs and event types.
4. Identity resolution maps URNs to stable asset IDs and records aliases/renames.
5. Reconciliation updates evidence, derives the current edge state, and emits projection changes.
6. Graph writers update forward and reverse adjacency plus asset summaries.
7. Search indexers update searchable documents.
8. Query services run authorized, bounded traversals against the materialized graph.
9. Reconciliation and anti-entropy jobs compare event-derived state with graph shards and repair divergence.

---

## 5. High-level design (~10–15 minutes)

Build the design around each operation.

```mermaid
flowchart TD
    C["Connectors"] --> I["Ingestion API"]
    I --> L["Partitioned Event Log"]
    L --> N["Normalize and Reconcile"]
    N --> F["Immutable Fact Store"]
    N --> G["Sharded Graph Projection"]
    G --> Q["Graph Query Service"]
    N --> S["Search Index"]
    S --> Q
```

### Operation 1: accept a lineage fact

The API verifies the connector identity, derives tenant and allowed source namespaces, validates the batch, and appends events to a replicated partitioned log. Partition by `(tenant_id, canonical_asset_hash)` so changes affecting the same asset tend to stay ordered while tenants scale independently.

Introduce event fields:

```text
LineageEvent {
  tenant_id
  event_id
  source_id
  source_version
  event_type
  upstream_urn?
  downstream_urn?
  edge_type?
  evidence_payload
  event_time
  accepted_at
  schema_version
}
```

The API acknowledges only after replication to a quorum. It does not wait for graph mutation.

### Operation 2: normalize and resolve identities

Different systems may call the same table `prod.sales.orders`, `snowflake://prod/sales/orders`, or an internal UUID. A normalizer chosen by `source_id` and `schema_version` converts these into canonical URNs.

An Asset Registry maps `(tenant_id, canonical_urn)` to stable asset IDs:

```text
Asset {
  tenant_id
  asset_id
  canonical_urn
  aliases[]
  asset_type
  source_system
  display_name
  schema_fingerprint?
  owner_id?
  classification_labels[]
  lifecycle_state       // ACTIVE, DELETED, MERGED
  source_version
  updated_at
}
```

Use conditional upserts keyed by tenant and URN. Rename events create a new alias pointing to the stable ID when the source provides stable identity; otherwise record an explicit merge candidate for review. Silently guessing identity from names could join unrelated assets.

### Operation 3: reconcile evidence into current edges

Persist immutable normalized facts in cheap object storage or a wide-column fact store before updating the graph. This provides replay and audit.

```text
Evidence {
  tenant_id
  evidence_id
  edge_key
  source_id
  source_version
  kind
  confidence
  observed_at
  valid_from
  valid_to?
  payload_uri
}

LineageEdge {
  tenant_id
  edge_id
  from_asset_id
  to_asset_id
  edge_type
  confidence
  evidence_count
  first_seen_at
  last_seen_at
  state              // ACTIVE, RETRACTED
  edge_version
}
```

The logical edge key is a hash of tenant, upstream ID, downstream ID, and edge type. Multiple evidence records can support the same edge. A source retraction closes only that evidence. The derived edge becomes retracted when no valid evidence remains, subject to source precedence and grace policies.

Consumers are at-least-once. Conditional updates on `(event_id)` and monotonic `source_version` give exactly-once effects. Events older than the stored source version go to an audit stream but do not overwrite newer state.

### Operation 4: materialize forward and reverse adjacency

The graph projection stores both directions because upstream and downstream traversals are first-class:

```text
ForwardAdjacency  key=(tenant_id, from_asset_id, edge_bucket)
                  values=[to_asset_id, edge_id, type, confidence, version]

ReverseAdjacency  key=(tenant_id, to_asset_id, edge_bucket)
                  values=[from_asset_id, edge_id, type, confidence, version]
```

Hash-bucket adjacency for supernodes so one asset with millions of edges does not create a single oversized row or hot partition. A degree summary tells the query planner how many buckets exist.

Updating two directions is a dual-write risk. The reconciler emits one `GraphChange` to a projection log. Independent idempotent writers update forward and reverse stores, each recording the graph-change position. Query responses use a stable watermark that both projections have passed. Anti-entropy later repairs mismatches.

### Operation 5: search and immediate lineage

An asynchronous indexer writes asset name, URN, type, owner, labels, and descriptions to a tenant-partitioned search index. Search results may lag the asset registry but expose their watermark.

For one-hop lineage, the query service reads the relevant adjacency buckets in parallel, joins compact asset summaries from a multi-get store, applies authorization, and returns paginated results.

Cache asset summaries and one-hop adjacency by `(tenant, asset, direction, graph_version)`. Short TTLs and versioned cache keys avoid complex invalidation.

### Operation 6: bounded impact traversal

Run breadth-first search because users care about hop distance. Maintain a visited set to terminate cycles. At each frontier:

1. fetch adjacency buckets in batched multi-gets;
2. filter by edge type, confidence, and tenant;
3. evaluate authorization in batches;
4. add unseen nodes to the next frontier;
5. stop at `max_hops`, `max_nodes`, time budget, or cost budget.

Return `truncated=true` and a continuation token containing an encrypted traversal cursor if a limit is reached. Do not pretend the partial result is complete.

Column impact first follows column-to-column edges. When column lineage is unknown, it may conservatively lift to the containing dataset edge and label the result `POSSIBLE_IMPACT` rather than `CONFIRMED_IMPACT`.

### Operation 7: large asynchronous analysis

An impact-job service snapshots the graph watermark, partitions a large frontier across workers, and writes deduplicated visited nodes to a job-specific distributed set. Results go to object storage with a signed download URL. Using one fixed watermark makes the export internally explainable even while the live graph changes.

**Dialogue**

**Interviewer:** Why not write connector events directly into a graph database?

**Candidate:** “The append log and immutable facts absorb bursts, enable replay, and preserve evidence. The graph is an optimized current-state projection that I can rebuild or change without asking every connector to resend history.”

---

## 6. Deep dives (~10–15 minutes)

### Deep dive 1: idempotent ingestion, ordering, deletes, and reconciliation

#### Where the baseline breaks

Connectors retry batches, polling windows overlap, events arrive late, and a source may send a full snapshot after incremental events. Blind upserts duplicate evidence, resurrect deleted edges, or let old metadata overwrite new metadata.

#### Plausible approaches

| Approach | Advantages | Problems |
|---|---|---|
| Exactly-once broker claims | Simple story | End-to-end side effects still retry; external sources do not participate |
| Last-write-wins by arrival time | Easy | Network delay can make old state win |
| Source versions + idempotent event IDs | Deterministic per source | Requires connectors to expose or synthesize stable versions |
| Periodic full rebuild only | Converges eventually | Expensive and too stale for 60-second SLO |

#### Selection

Use stable event IDs, per-source monotonic versions, at-least-once delivery, and periodic snapshot reconciliation.

Each connector maintains a durable cursor. For sources without a sequence number, synthesize a version from `(snapshot_epoch, object_revision)` and include a content hash. The consumer transaction checks:

```text
if event_id already applied: acknowledge duplicate
else if source_version < stored_source_version: record late event, do not mutate current state
else: persist evidence/current state and applied event marker atomically
```

Deletes are tombstones, not immediate hard deletes. Keep them longer than maximum replay and connector-outage windows. Otherwise an old replay can resurrect an asset. Hard deletion occurs through a compaction policy after references and legal-retention requirements clear.

For polling connectors, a snapshot has `snapshot_id` and a completion marker. Only after the full snapshot completes may reconciliation retract prior source evidence absent from that snapshot. This avoids mass deletion if a poll stops halfway.

The transactional-outbox pattern publishes graph changes from reconciled state without a database/queue dual-write gap. A sweeper republishes unsent outbox rows. Downstream projection writes are conditional on `graph_change_id`.

#### Failure modes

- connector repeats a week of history: dedup markers and versions prevent duplicated edges;
- partial snapshot: no completion marker, so absence does not retract data;
- poison event: quarantine with error details while later unrelated partitions continue;
- schema version unknown: store raw event durably, alert, replay after deploying parser;
- fact store unavailable: stop graph mutation because replay/audit truth would be missing.

#### Observability

Track accepted vs. applied events, duplicate ratio, late-event ratio, per-source cursor lag, normalization failures, snapshot completeness, outbox age, projection lag, tombstone counts, and reconciliation drift.

**What I would say aloud:** “I don’t need exactly-once transport. I need deterministic identity, source ordering, and idempotent state transitions so retries have exactly-once effects.”

### Deep dive 2: scalable graph traversal and supernodes

#### Where the baseline breaks

A naïve recursive query can explode exponentially. Shared reference tables or popular topics become supernodes with millions of edges. Cycles can loop forever, and authorization checks can dominate latency.

#### Plausible approaches

| Approach | Advantages | Problems |
|---|---|---|
| General-purpose graph database | Natural query language and indexes | Hot supernodes, tenant scaling, and cost need careful control |
| Relational edge table with recursive SQL | Familiar operations | Deep traversal and high fan-out become expensive |
| Sharded adjacency store + query service | Predictable multi-get traversal and scale | Application implements BFS, limits, and joins |
| Precompute all transitive closure | Fast reads | O(N²) worst case and expensive invalidation |

#### Selection

Use a sharded adjacency-oriented store for the large online graph, plus a traversal service. A specialized graph database could implement the same model at smaller scale, but the interview design should make partitioning and limits explicit.

For normal nodes, keep all adjacency in a small number of rows. For supernodes, bucket edges by hash and maintain degree estimates, asset-type histograms, and sampled/top-ranked neighbors. The planner can reject or asynchronously execute a query estimated above its cost budget.

Traversal uses:

- breadth-first search for minimum hop distance;
- a compressed visited set, switching from in-memory hash set to distributed bitmap/set for large jobs;
- batched adjacency reads per frontier;
- bounded parallelism to avoid turning one request into thousands of storage calls;
- deadline propagation and cancellation;
- result ranking by hop, edge confidence, asset criticality, and type.

Authorization is evaluated during expansion, not only at the end. Batch policy checks for frontier nodes. For unauthorized assets, return a redacted placeholder only if policy permits existence disclosure, and do not traverse through it unless a separate “may traverse hidden dependency” permission exists. Otherwise a hidden node could leak its neighborhood.

#### Caching

Cache first-hop adjacency and asset summaries because they are reused and easy to version. Cache complete traversals only for seconds and key them by tenant, root, filters, authorization-scope hash, and graph watermark. Never reuse a result across authorization contexts.

Precompute limited artifacts for common questions—such as downstream critical dashboards within two hops—but avoid full transitive closure. Update these artifacts asynchronously and label their watermark.

#### Failure modes and observability

- hot root overloads a shard: adjacency buckets, replicas, request coalescing, and per-root rate limits;
- traversal exceeds limit: return partial result with explicit truncation;
- one graph shard times out: retry within deadline, then return `partial=true` with missing-shard information;
- authorization service slow: use short-lived tenant-scoped policy cache; fail closed for sensitive metadata;
- cache stampede after graph version change: singleflight and jittered TTL.

Track nodes/edges visited per query, branching factor by hop, storage multi-get latency, supernode frequency, truncated queries, policy-check latency, cache hit rate, partial results, and cost-budget rejections.

**What I would say aloud:** “The product asks for impact analysis, not arbitrary unbounded graph computation. Explicit hop, node, time, and cost limits are part of the API contract.”

### Deep dive 3: projection consistency, evidence confidence, and repair

#### Where the baseline breaks

Forward and reverse adjacency can diverge; search may lag the graph; two connectors may contradict each other; inferred SQL lineage can be wrong; and a projection bug can corrupt millions of edges.

#### Plausible approaches

| Approach | Advantages | Problems |
|---|---|---|
| One transactional graph store for everything | Strong local consistency | Limits write scale and couples ingestion to query availability |
| Independent projections with no common version | Scalable | Users receive internally inconsistent answers |
| Versioned projection log + watermarks | Scalable and explainable | Readers may wait or use a slightly stale common watermark |

#### Selection

Use an immutable normalized fact store, a versioned graph-change log, independently scalable projections, and common stable watermarks.

Each graph change has a monotonically increasing position within its tenant shard. Forward, reverse, asset-summary, and search projections publish their consumed positions. The query service chooses a watermark supported by the projections it needs. Read-your-writes queries may wait for a supplied ingress position to become visible, within a deadline.

Evidence confidence is source-aware:

- explicit orchestration metadata: high confidence;
- successfully parsed warehouse query plan: high/medium;
- SQL text inference with unresolved dynamic SQL: medium/low;
- manual assertion: configurable, with author and expiry.

Combine independent evidence without merely summing scores. Store the explanation: sources, observations, parser versions, and last-seen times. Users should be able to answer “why is this edge here?”

When sources conflict, do not erase inconvenient evidence. For example, one connector retracts an edge while a query log observed it yesterday. Close the retracted evidence, retain the query evidence until its expiry, recompute confidence, and show the edge’s evidence breakdown.

#### Anti-entropy and rebuild

Partition the fact-derived expected edge set and graph projection into the same logical hash ranges. Periodic jobs compute counts and Merkle digests. A mismatch drills down to edge keys and emits repair changes. This avoids scanning all 2 billion edges for every check.

Because immutable facts are retained, a new projection version can be shadow-built:

1. snapshot the fact-store position;
2. bulk build graph shards;
3. replay changes after the snapshot;
4. compare sampled and digest results with the old projection;
5. atomically switch query routing by projection version;
6. retain the old version for rollback.

For destructive parser bugs, quarantine the faulty parser version, replay affected raw events with the fixed version, and allow reconciliation to emit corrections. Do not manually patch billions of graph rows without preserving provenance.

#### Reliability and SLOs

If ingestion is down, reads continue from the last graph watermark. If the graph store is impaired, serve cached first-hop data where policy permits and reject large traversals. If search is down, direct asset-by-URN lookup and traversal still work. Projection lag burns the freshness SLO even if APIs remain up.

Alert on watermark lag, forward/reverse digest mismatch, fact-to-projection drift, confidence distribution shifts, parser-version error spikes, graph repair volume, and cross-tenant key invariant violations.

**What I would say aloud:** “I accept eventual consistency, but I make it measurable. Every answer carries a watermark, every edge carries evidence, and every projection can be rebuilt from immutable facts.”

---

## 7. Final design, requirements check, follow-ups, and pitfalls

## Concise final design

Connectors push events or poll external systems. The ingestion API authenticates each connector, derives tenant scope, validates schema, and durably appends stable event IDs to a partitioned replicated log. Normalizers convert source-specific identifiers into canonical URNs; the Asset Registry resolves stable IDs and aliases.

Reconciliation stores immutable evidence and derives current edges using source versions, tombstones, completion-marked snapshots, confidence, and precedence rules. A transactional outbox publishes graph changes. Independent idempotent projectors maintain forward and reverse adjacency, asset summaries, and search documents while publishing common watermarks.

The query service searches assets and performs bounded, authorized breadth-first traversals. Adjacency bucketing handles supernodes; visited sets terminate cycles; query budgets prevent explosion. Large impact analyses use asynchronous workers at a fixed graph watermark.

Immutable facts, versioned projections, watermarks, Merkle anti-entropy, and shadow rebuilds make the graph replayable and repairable. Each answer exposes freshness; each edge exposes evidence and confidence; every storage and cache key includes the tenant boundary.

```mermaid
flowchart TD
    C["Push, Poll, and Query-log Connectors"] --> L["Durable Lineage Event Log"]
    L --> R["Normalize, Resolve, Reconcile"]
    R --> F["Immutable Facts and Evidence"]
    R --> P["Versioned Projection Log"]
    P --> G["Forward and Reverse Graph"]
    P --> S["Asset Search Index"]
    G --> Q["Authorized Bounded Traversal"]
    S --> Q
```

## Requirements check

| Requirement | How the design satisfies it |
|---|---|
| Heterogeneous ingestion | Versioned connector schemas and canonical normalization |
| Dataset and column lineage | Typed assets/edges; partial column lineage represented explicitly |
| Durable, replayable changes | Replicated event log plus immutable normalized facts |
| Duplicate-safe processing | Stable event IDs, source versions, conditional state transitions |
| Upstream/downstream queries | Forward and reverse sharded adjacency |
| Fast bounded impact analysis | BFS, batching, visited set, limits, adjacency caching |
| Large exhaustive analysis | Asynchronous jobs at a fixed graph watermark |
| Deletes and renames | Tombstones, aliases, stable source identity, snapshot completion markers |
| Explainable edges | Separate evidence records, confidence, parser/source provenance |
| Tenant isolation | Tenant-scoped keys, indexes, caches, partitions, and traversal authorization |
| Freshness and repair | Projection watermarks, lag metrics, Merkle anti-entropy, shadow rebuilds |

## Realistic interviewer follow-up questions with strong sample answers

### 1. Why not use Neo4j or another graph database?

**Strong answer:** “A graph database may be an excellent implementation choice, especially at smaller scale. I would still need to explain tenant partitioning, supernodes, bounded traversal, ingestion replay, authorization, and projection recovery. My logical design does not depend on a brand; at this scale I’m making adjacency sharding explicit.”

### 2. How do you prevent cycles from looping forever?

**Strong answer:** “Every traversal maintains a visited asset-ID set and a maximum hop count. Seeing a previously visited node may still produce a cycle edge in the response, but it does not add the node to the next frontier.”

### 3. What happens if column lineage is unavailable?

**Strong answer:** “Represent it honestly. Dataset-level lineage remains active; column impact may conservatively lift through the dataset dependency and label results as possible rather than confirmed. Unknown is a modeled state, not an empty result.”

### 4. How do you handle dynamic SQL?

**Strong answer:** “Prefer executed query plans or engine metadata over static text. If only text is available, store parser version, unresolved references, and a lower confidence. Runtime-observed dependencies can later add stronger evidence to the same edge.”

### 5. How does read-your-writes work with eventual projections?

**Strong answer:** “The ingest response returns a log position. The caller may pass `wait_for_position`; the query service waits until required projections reach it, bounded by a timeout. Otherwise the response returns immediately with its current watermark.”

### 6. How would you delete all data for one tenant?

**Strong answer:** “Because tenant is in every primary key and partition/index namespace, a deletion workflow can fence new ingestion, tombstone the tenant, delete fact/object-store prefixes, graph shards, search partitions, caches, and backups according to retention policy, then verify counts and digests. Shared unscoped indexes would make this dangerous, so I avoid them.”

### 7. How do you stop one supernode from overloading the graph store?

**Strong answer:** “Bucket its adjacency across shards, keep degree metadata, read buckets with bounded parallelism, paginate, rate-limit hot roots, cache common first-hop pages, and move exhaustive traversals to asynchronous jobs.”

### 8. What is the source of truth?

**Strong answer:** “The durable accepted events and normalized immutable evidence are replay truth. The graph is current derived state. External systems remain authoritative for their own metadata, which is why snapshot reconciliation is necessary.”

### 9. Can forward and reverse edges be briefly inconsistent?

**Strong answer:** “Physically, yes, because projections update independently. Queries use a common stable watermark both directions have reached. Anti-entropy repairs persistent mismatch. If a request needs only one direction, it can use that projection’s newer watermark.”

### 10. How do you secure restricted assets during traversal?

**Strong answer:** “Batch authorization at every frontier. Unauthorized attributes are redacted, and traversal through hidden nodes requires an explicit permission. Cache policy decisions only by tenant, principal/scope hash, resource classification, and policy version.”

### 11. How do you distinguish a deleted edge from a temporarily unobserved one?

**Strong answer:** “Explicit retractions close evidence immediately. For polling snapshots, absence only retracts after a completion marker proves the snapshot was complete. Query-log evidence has a documented expiry window rather than disappearing after one silent interval.”

### 12. How would you deploy a new SQL parser safely?

**Strong answer:** “Version parser output, shadow-process sampled events, compare edge and confidence diffs, then canary by source. Raw events are retained, so rollback changes routing to the prior parser and replay corrects affected facts.”

## Common pitfalls

1. **Writing connector events directly to the graph with no replay log.** Recovery and parser changes become painful.
2. **Treating asset names as stable identity.** Renames either lose history or join unrelated assets.
3. **Storing one evidence source directly on the edge.** Removing one source incorrectly deletes multi-source lineage.
4. **Claiming exactly-once message delivery.** Use at-least-once delivery with idempotent effects.
5. **Using arrival time as global truth.** Late events can overwrite newer source state.
6. **Retracting missing snapshot objects before snapshot completion.** A partial poll can erase the graph.
7. **Running unbounded recursive traversal.** Supernodes and cycles can exhaust the system.
8. **Forgetting reverse adjacency.** Downstream impact queries become expensive scans.
9. **Caching graph results without authorization scope.** This can leak restricted assets.
10. **Hiding eventual consistency.** Return graph watermarks and connector freshness.
11. **Treating unknown column lineage as no impact.** Represent uncertainty explicitly.
12. **Updating forward and reverse projections without repair.** Divergence is inevitable without watermarks and anti-entropy.
13. **Mixing tenants in keys or indexes.** A single missed filter becomes a data leak.
14. **Hard-deleting tombstones too soon.** Old replay can resurrect deleted assets.

## A polished 90-second closing summary

> “I designed lineage as an event-sourced metadata pipeline with a graph read model. Connectors push events, poll tools, or infer dependencies from query logs. The ingestion API derives tenant scope, validates stable event IDs and source versions, and appends to a replicated partitioned log. Normalizers produce canonical URNs; identity resolution maps them to stable asset IDs.
>
> “Reconciliation stores immutable evidence and derives current edges. Multiple evidence records can support one edge, so retracting one source does not erase other support. An outbox emits versioned graph changes to independent forward-adjacency, reverse-adjacency, asset-summary, and search projections. They publish watermarks so queries can expose freshness or wait briefly for read-your-writes.
>
> “Interactive impact analysis runs authorized, bounded BFS with visited sets, adjacency batching, supernode buckets, and strict hop/node/time budgets. Large analyses become asynchronous jobs at a fixed watermark. Immutable facts, snapshot reconciliation, tombstones, Merkle anti-entropy, and shadow projection rebuilds make retries, parser upgrades, and corruption recoverable. Every key, index, cache entry, and policy check remains tenant-scoped.”

## Public guidance referenced

- [Hello Interview — System Design Delivery Framework](https://www.hellointerview.com/learn/system-design/in-a-hurry/delivery)
- [Hello Interview — API Design for System Design Interviews](https://www.hellointerview.com/learn/system-design/core-concepts/api-design)
- [Hello Interview — Data Modeling for System Design Interviews](https://www.hellointerview.com/learn/system-design/core-concepts/data-modeling)
- [Hello Interview — What Is Expected at Each Level](https://www.hellointerview.com/blog/the-system-design-interview-what-is-expected-at-each-level)
