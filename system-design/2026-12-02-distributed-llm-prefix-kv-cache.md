# Design a Distributed Prompt-Prefix and KV-Cache Service for LLM Inference

**Difficulty:** Senior / Staff-leaning  
**Primary themes:** AI inference serving, caching, GPU memory, request routing, queues, reliability, consistency  
**Interview time budget:** roughly 35–45 minutes  
**Educational walkthrough:** intentionally more detailed than what you would say in the timed interview

## Framework note

This walkthrough follows the public [Hello Interview System Design Delivery Framework](https://www.hellointerview.com/learn/system-design/in-a-hurry/delivery): clarify and prioritize requirements, name the core entities, define the system interface, build an end-to-end design one requirement at a time, and then deepen the design around the most consequential bottlenecks. The explanations, numbers, dialogue, and design below are original.

Hello Interview also recommends quantifying non-functional requirements in the context of the particular system and treating the diagram as a communication tool rather than the final product. Its [API design guidance](https://www.hellointerview.com/learn/system-design/core-concepts/api-design) recommends a reasonable interface and then moving on to the harder system-specific decisions. We will use those ideas directly.

---

## Interviewer prompt

> Design a distributed prompt-prefix and KV-cache service for a large language model inference platform. The platform serves chat, retrieval-augmented generation, and agent workloads. Many requests share long prefixes—system prompts, tool definitions, few-shot examples, or document context. Reusing the model's computed key-value tensors should reduce time to first token and GPU computation. Design the cache, routing, APIs, and failure behavior at production scale.

The intentionally ambiguous phrase is **KV cache**. During autoregressive transformer inference, each processed token produces attention key and value tensors. Keeping those tensors lets later tokens attend to earlier tokens without recomputing the entire prefix. A reusable prefix cache stores the tensors for a prefix so another compatible request can begin decoding from that point.

## Targeted clarifying questions and assumed interviewer answers

### Product behavior

**Candidate:** Are clients explicitly reading and writing cache entries, or should caching be transparent behind an inference API?

**Interviewer:** Transparent. Clients submit inference requests. The serving platform decides whether and how to reuse a prefix.

**Candidate:** Should we cache only exact token-prefix matches, or also semantic matches between similar prompts?

**Interviewer:** Exact token-prefix matches only. A semantically similar prompt can produce different tensors and is unsafe for KV reuse.

**Candidate:** Can one request reuse the longest cached portion of its prompt, even when the entire prompt is not cached?

**Interviewer:** Yes. Longest-prefix reuse is central to the problem.

**Candidate:** Do we stream generated tokens?

**Interviewer:** Yes. Return a stream once decoding begins.

### Compatibility and isolation

**Candidate:** What determines whether cached tensors are reusable?

**Interviewer:** At minimum: exact model weights/version, tokenizer version, inference configuration that affects hidden state, adapter version, and the exact token sequence. Treat tenant security policy as part of compatibility too.

**Candidate:** May tenants share cache entries?

**Interviewer:** Private prefixes must never cross tenants. The platform may maintain a separate allowlisted public cache for platform-owned templates. Design tenant-private caching first.

**Candidate:** Do stochastic decoding parameters such as temperature affect the prefix KV tensors?

**Interviewer:** Not for a standard deterministic prefill of the same tokens, so temperature and top-p need not be in the prefix-cache identity. But anything that changes the forward pass—model revision, adapter, multimodal inputs, attention implementation with incompatible layout, or certain position settings—must be.

### Scale and service objectives

**Candidate:** What traffic and prompt sizes should I assume?

**Interviewer:** Assume 40,000 inference requests per second globally at peak, 10 regions, and 4,000 requests per second in a busy region. Median prompt is 3,000 tokens; p95 is 16,000. About 60% of prompt tokens belong to potentially reusable prefixes, but the actual hit rate depends on your design.

**Candidate:** What model fleet should I target?

**Interviewer:** Multiple model versions and adapters. Focus on one busy region containing roughly 2,000 accelerators, then explain regional isolation.

**Candidate:** What latency and availability matter?

**Interviewer:** Cache lookup should add no more than 10 ms at p99 when metadata is healthy. A hit should reduce time to first token materially. Inference availability should be 99.99%; cache failures must not make inference unavailable. No cross-tenant data exposure is acceptable.

### Durability and lifecycle

**Candidate:** Must cached tensors survive machine or regional failure?

**Interviewer:** They are derived data, so losing them is acceptable. Warm restart is useful, but correctness and inference availability matter more than durability.

**Candidate:** Should every prompt be cached?

**Interviewer:** No. Admission and eviction are part of the design. Avoid caching one-off prefixes or entries whose transfer cost exceeds recomputation.

### Scope

**Candidate:** May I assume model execution workers, authentication, quotas, and ordinary token streaming already exist?

**Interviewer:** Yes. Integrate with them. Do not design model training, model artifact distribution, billing, or RAG retrieval in depth.

**What I would say aloud:**

> I will treat this as a transparent optimization inside an existing inference platform. Correctness means a request either consumes tensors produced by an exactly compatible prefix or falls back to normal prefill. The cache is disposable; inference is not. I will focus on private tenant isolation, longest-prefix lookup, cache-aware routing, GPU-memory economics, and graceful fallback.

---

# 1. Requirements (~5 minutes)

## 1.1 Core functional requirements

Prioritize three capabilities:

1. **Serve an inference request with longest-prefix reuse.** Given an authenticated tenant, a model execution identity, and prompt tokens, find the longest compatible cached prefix, attach its KV blocks to a worker, prefill only the remaining suffix, and stream generated tokens.
2. **Populate and manage reusable cache entries transparently.** Record prefixes produced during successful prefill, apply admission policy, place blocks in accelerator memory and optionally host memory or local NVMe, and evict them under pressure.
3. **Route requests to exploit locality without breaking fairness.** Prefer a worker that already owns the useful KV blocks, but respect deadlines, tenant quotas, accelerator capacity, and model compatibility.

Secondary capabilities we acknowledge but will not foreground:

- tenant-scoped invalidation and deletion;
- cache introspection for operators, not raw tenant content;
- an allowlisted public-template cache;
- regional warmup for known hot prefixes.

## 1.2 Quantified non-functional requirements

1. **Correctness and isolation:** zero reuse across incompatible execution identities; zero private cross-tenant reuse. A false miss only wastes compute. A false hit can corrupt output or expose data, so false hits are unacceptable.
2. **Availability:** inference succeeds at **99.99%** monthly availability even if the cache directory or cache tiers fail. Cache reuse itself may have a lower SLO, such as 99.9%, because it is an optimization.
3. **Latency:** metadata lookup adds **≤10 ms p99** within a region. On a hit, routing plus transfer must be cheaper than recomputing the reused prefix. Token streaming begins after the residual prefill and first decode step.
4. **Scale:** **4,000 requests/s** in a busy region, roughly **12 million input tokens/s** at the 3,000-token median before reuse, and burst tolerance of 2× for several minutes.
5. **Freshness:** model or adapter rollout must prevent incompatible hits immediately by namespace change. Best-effort eviction of old namespaces may lag by hours because old entries are harmless once unreachable.

## 1.3 Scope boundary

In scope:

- regional cache directory and placement;
- exact longest-prefix matching;
- cache-aware scheduling;
- GPU/CPU/NVMe cache hierarchy;
- admission, eviction, reference counting, failure recovery;
- security boundaries and observability.

Out of scope:

- training and fine-tuning pipelines;
- distributing model weights;
- semantic response caching;
- retrieval quality;
- billing implementation;
- the transformer kernel itself, except where block layout affects caching.

## 1.4 Consistency and availability contract

The **compatibility decision is strongly correct**, while cache presence is **eventually consistent**.

- A worker may use a block only after verifying the full execution namespace and block token identity.
- Directory replicas may temporarily disagree about whether a block exists. A stale positive is resolved by asking the claimed owner for a lease; if the block is absent, treat it as a miss. A stale negative causes recomputation.
- Entry creation is not on a cross-region consensus path.
- Inference is fail-open with respect to cache availability: cache errors become misses.
- Security is fail-closed: missing tenant identity, unverified namespace, or hash mismatch prevents reuse.

This asymmetry is a major design insight: **availability can win for cache presence, but never for identity or tenant authorization**.

**What I would say aloud:**

> I am deliberately separating correctness from optimization. The directory can be eventually consistent because its mistakes degrade to a miss, but a worker verifies tenant, model namespace, and token-block identity before attaching tensors. If verification or lookup fails, we prefill normally and preserve inference availability.

---

# 2. Core entities (~2 minutes)

Name the nouns before designing tables.

| Entity | Purpose |
|---|---|
| **InferenceRequest** | Authenticated request containing tenant, model target, prompt, deadline, and generation parameters. |
| **ExecutionNamespace** | Immutable compatibility boundary: tenant security scope, model revision, tokenizer, adapter, tensor layout, attention/position configuration, and optional public/private scope. |
| **PrefixNode** | A node in the token-prefix index, usually representing a fixed-size block of tokens and pointing to its parent. |
| **CacheBlock** | KV tensors for one token block, with content identity, byte size, format, checksum, and lifecycle state. |
| **BlockReplica** | Physical placement of a cache block on a GPU, host-memory tier, or NVMe tier, with owner, generation, lease, and health. |
| **Worker** | Model-serving process with a loaded execution namespace, free KV pages, queue state, and cache inventory. |
| **AdmissionRecord** | Reuse observations and cost estimates used to decide whether a produced prefix should become shared cache state. |
| **Lease** | Short-lived right to pin one or more replicas while a request is routed, transferred, and attached. |

Do not begin with a giant schema. These entities give us the vocabulary to derive fields only when a component needs them.

**What I would say aloud:**

> The most important entity is the execution namespace. A prefix hash alone is not safe. The namespace makes compatibility explicit, and the cache blocks and prefix index live inside it.

---

# 3. API or system interface (~5 minutes)

Clients use the normal inference interface. Identity comes from the verified authentication token, not from a caller-controlled `tenant_id` field.

## 3.1 Submit and stream inference

```http
POST /v1/responses
Authorization: Bearer <tenant credential>
Idempotency-Key: 88ae66d1-...
Content-Type: application/json

{
  "model": "support-70b@2026-11-30",
  "adapter": "acme-helpdesk-v17",
  "input": [
    {"role": "system", "content": "You are Acme's support agent..."},
    {"role": "user", "content": "Why was my order delayed?"}
  ],
  "max_output_tokens": 500,
  "temperature": 0.2,
  "stream": true,
  "latency_class": "interactive"
}
```

The gateway derives:

```text
principal_id = auth.subject
tenant_id    = auth.tenant
policy_id    = auth.cache_policy
```

It rejects any body field attempting to override those values.

Initial streaming metadata, followed by token events:

```text
event: response.started
data: {
  "request_id": "req_01K...",
  "model_revision": "sha256:9d2...",
  "cache": {
    "status": "partial_hit",
    "matched_tokens": 2560,
    "source_tier": "gpu_local"
  }
}

event: response.output_text.delta
data: {"delta":"Your order..."}

event: response.completed
data: {"input_tokens":3012,"output_tokens":184}
```

The cache diagnostics may be omitted for ordinary clients or exposed only as aggregate counts to avoid leaking topology.

## 3.2 Cancel inference

```http
DELETE /v1/responses/{request_id}
Authorization: Bearer <tenant credential>
```

Cancellation stops decode, releases the request's cache-block leases, and leaves independently admitted shared blocks intact.

## 3.3 Tenant cache invalidation

This is an administrative control, useful after a policy change or security incident:

```http
POST /v1/cache/invalidations
Authorization: Bearer <tenant-admin credential>
Content-Type: application/json

{
  "scope": {
    "model_revision": "sha256:9d2...",
    "adapter_revision": "acme-helpdesk-v17"
  },
  "reason": "adapter retired"
}
```

```json
{
  "invalidation_id": "inv_01K...",
  "effective_namespace_epoch": 42,
  "status": "logically_invalidated"
}
```

The service increments a namespace epoch or adds a tombstone checked during admission. Logical invalidation is immediate; physical deletion is asynchronous.

## 3.4 Internal interfaces

Public REST is not ideal for high-frequency scheduler/worker coordination. Internal RPCs could be:

```protobuf
rpc FindLongestPrefix(FindPrefixRequest) returns (PrefixPlan);
rpc AcquireBlocks(AcquireRequest) returns (LeaseGrant);
rpc PublishBlocks(PublishRequest) returns (PublishResult);
rpc ReleaseLease(ReleaseRequest) returns (google.protobuf.Empty);
rpc ReportInventory(InventoryDelta) returns (Ack);
```

`FindPrefixRequest` contains the server-derived execution namespace and an ordered vector of block hashes. `PrefixPlan` contains matched block IDs, candidate replicas, and directory generations—not raw prompt text.

## 3.5 Mapping APIs to requirements

| Functional requirement | Interface |
|---|---|
| Reuse longest prefix and stream result | `POST /v1/responses` + internal `FindLongestPrefix` / `AcquireBlocks` |
| Populate/manage cache | internal `PublishBlocks`, `ReportInventory`, background eviction |
| Cache-aware routing | scheduler consumes `PrefixPlan` and worker load reports |
| Cancel and release resources | `DELETE /v1/responses/{id}` + `ReleaseLease` |
| Tenant invalidation | `POST /v1/cache/invalidations` |

**What I would say aloud:**

> Cache operations are internal because caching is transparent. The external API remains an ordinary streaming inference API. Tenant identity is derived from authentication, and internal lookup uses token-block hashes within a server-built execution namespace.

---

# 4. Data flow

This is a processing pipeline, so an explicit data flow helps.

1. Gateway authenticates the request and resolves immutable model and adapter revisions.
2. Tokenizer produces exact token IDs using the tokenizer version in the namespace.
3. The prefix planner groups tokens into fixed-size logical blocks, computes chained block hashes, and asks the directory for the longest cached prefix.
4. The scheduler scores candidate workers using local cached bytes, transfer cost, queue delay, deadline, and tenant fairness.
5. The chosen worker acquires leases on needed replicas. Remote blocks are transferred into local pages if worthwhile.
6. The worker verifies namespace, chained token hashes, tensor format, and checksum.
7. It attaches cached pages, prefills the uncached suffix, decodes, and streams tokens.
8. Newly computed full blocks become admission candidates. The worker publishes metadata only after their tensors are complete and immutable.
9. Admission and eviction controllers update placement asynchronously.

Notice the publication rule: a partially computed block is never discoverable.

---

# 5. High-level design (~10–15 minutes)

Build the smallest complete system one operation at a time.

## 5.1 Compact architecture

```mermaid
flowchart TB
    C["Client"] --> G["API gateway"]
    G --> P["Tokenizer + prefix planner"]
    P --> D["Regional cache directory"]
    P --> S["Cache-aware scheduler"]
    D --> S
    S --> W["Inference workers"]
    W --> T["GPU / RAM / NVMe cache tiers"]
    W --> Q["Admission + eviction events"]
    Q --> D
    W --> G
```

This diagram deliberately shows a regional design. Each region owns its inference fleet and directory; requests normally do not cross regions just to get a cache hit.

## 5.2 Operation 1: Resolve a safe execution namespace

The gateway resolves names such as `support-70b@2026-11-30` into immutable identifiers. A namespace could be represented as:

```text
namespace_id = H(
  tenant_scope,
  model_weight_digest,
  tokenizer_digest,
  adapter_digest,
  kv_dtype,
  tensor_layout_version,
  attention_kernel_compat_version,
  position_encoding_config,
  multimodal_encoder_digest,
  namespace_epoch
)
```

Important fields appear because the gateway and worker must agree on compatibility:

```text
ExecutionNamespace
- namespace_id
- tenant_scope            # tenant-private or allowlisted-public
- model_weight_digest
- tokenizer_digest
- adapter_digest
- tensor_layout_version
- namespace_epoch
- created_at, retired_at
```

Why use immutable digests rather than mutable labels? A deployment label can be repointed. Reusing cache tensors from the old weights after a label changes would be a silent correctness bug. The resolved digest makes rollout an atomic namespace switch.

## 5.3 Operation 2: Tokenize and construct prefix identities

The tokenizer returns token IDs. We divide them into, say, 16-token logical blocks. A cacheable prefix must end on a block boundary. The final partial block is computed normally but is not published until it fills.

Use chained hashes:

```text
h0 = H(namespace_id)
h1 = H(h0 || token_ids[0:16])
h2 = H(h1 || token_ids[16:32])
...
```

Each hash commits to the entire preceding sequence, not just the current block. Thus an identical 16-token block appearing after two different histories gets different identity because its KV tensors depend on all previous tokens.

Fields introduced for the directory:

```text
PrefixNode
- namespace_id
- block_hash
- parent_hash
- token_count_through_block
- compact_token_fingerprint
- popularity_sketch_key
- state                 # tentative, active, invalidated

CacheBlock
- namespace_id
- block_hash
- block_token_count
- kv_page_count
- byte_size
- kv_dtype
- tensor_layout_version
- checksum
- created_at
```

A cryptographic hash collision is extraordinarily unlikely, but correctness can be strengthened by storing an encrypted or compact token fingerprint and verifying it at attach time.

## 5.4 Operation 3: Find the longest cached prefix

The prefix planner sends the ordered block hashes to the regional directory. The directory partitions by `hash(namespace_id, first_block_hash)` or by namespace plus prefix-range. It walks until a block has no usable replica.

For a first complete version, implement directory entries in a replicated in-memory key-value service backed by a durable log or local snapshots:

```text
(namespace_id, block_hash) -> {
  parent_hash,
  token_count,
  replicas[],
  generation,
  invalidated
}
```

The lookup returns:

```json
{
  "matched_tokens": 2560,
  "blocks": ["b1", "b2", "..."],
  "candidate_placements": [
    {"worker":"w17","local_blocks":160,"queue_ms":23},
    {"worker":"w42","local_blocks":96,"queue_ms":4}
  ],
  "directory_generation": 8121
}
```

We do not require a database query per block. The client sends all chained hashes, and a shard performs a batched membership check or stores a compact trie/radix representation. The longest contiguous prefix is valid; a later isolated block cannot be used if an earlier block is absent.

## 5.5 Operation 4: Route with locality and load

Naively routing to the least-loaded worker destroys cache locality. Naively routing to the worker with the most cached blocks creates hotspots. Score both:

```text
estimated_finish_ms(worker) =
    queue_delay_ms
  + remote_transfer_ms(missing_cached_blocks)
  + residual_prefill_ms(uncached_tokens)
  + expected_decode_ms
  + fairness_penalty
```

The scheduler selects the lowest estimated finish time that meets the request deadline and tenant quota.

Worker data needed here:

```text
Worker
- worker_id, zone_id
- loaded_namespace_ids
- free_gpu_pages
- free_host_bytes
- queue_depth_by_latency_class
- estimated_queue_ms
- cache_inventory_digest
- heartbeat_generation
- draining
```

The scheduler needs only candidate inventories, not every block on every worker. The directory supplies workers hosting the matched prefix; normal load-aware candidates are added as a fallback.

**Example:** Worker A has the full 8 GB prefix locally but a 90 ms queue. Worker B has no local prefix, can receive it over a 100 GB/s fabric in roughly 80 ms plus overhead, and has no queue. Worker C has half locally and a 10 ms queue. The cost model may pick C. Cache affinity is a cost term, not an absolute rule.

## 5.6 Operation 5: Acquire, verify, and attach blocks

Before scheduling commits, the cache coordinator requests short leases from replica owners:

```text
Lease
- lease_id
- request_id
- block_ids[]
- replica_generation
- owner_worker_id
- expires_at
- state
```

The lease pins pages against eviction. It does not grant tenant access; authorization was already determined by namespace, and the worker rechecks it.

Possible paths:

1. **GPU-local hit:** increment page references and attach page-table entries. No tensor copy.
2. **Same-host RAM hit:** DMA blocks to free GPU pages, verify checksum, attach.
3. **Remote GPU/RAM hit:** transfer over RDMA or the cluster fabric, then verify and attach.
4. **NVMe hit:** read into pinned host memory, DMA to GPU, verify and attach.
5. **Miss or failed lease:** prefill tokens normally.

The worker never blocks indefinitely on a cache source. It uses a small cache deadline derived from the expected recomputation cost. For a short prefix, recompute immediately; for a 16k-token prefix, a longer transfer attempt can be rational.

## 5.7 Operation 6: Prefill residual tokens and stream decode

Suppose the prompt has 3,012 tokens and 2,560 matched tokens. The worker:

1. attaches cached KV pages for tokens 0–2,559;
2. prefills tokens 2,560–3,011;
3. starts autoregressive decode at token 3,012;
4. streams output token deltas through the gateway;
5. releases request-owned references when the request completes or is cancelled.

This path remains correct if every cache operation misses: prefill all 3,012 tokens and decode.

## 5.8 Operation 7: Publish newly computed blocks

Publishing everything would flood memory with one-hit entries. Initially, a worker may keep produced blocks as **ephemeral local pages** because they already exist for the active request. A block becomes directory-visible only if admission policy predicts reuse.

Publication is ordered:

1. Finish computing a full block.
2. Seal the tensor pages as immutable shared pages.
3. Compute checksum and record physical generation.
4. Emit `BlockReady` to an at-least-once event stream.
5. Directory upserts the placement idempotently using `(block_hash, worker_id, replica_generation)`.

```text
BlockReplica
- namespace_id, block_hash
- tier                  # gpu, host, nvme
- owner_worker_id
- device_id
- page_ids or object_locator
- replica_generation
- lease_count
- state                 # ready, evicting, absent, suspect
- last_verified_at
```

On eviction, the worker marks the local generation unavailable before freeing pages, then emits a removal event. If the event is lost, a directory lease attempt fails and the stale placement is lazily removed.

## 5.9 Regional behavior

Each region has an independent directory and cache fleet. Model and adapter digests are globally consistent, but private KV blocks are not copied cross-region on the request path.

Reasons:

- inter-region transfer latency often exceeds prefill savings;
- cache data is large;
- data-residency boundaries are simpler;
- regional failures remain isolated.

Known public templates may be prewarmed regionally from token IDs or by running synthetic prefill—not by treating cross-region KV state as authoritative.

---

# 6. Scale estimates that change design decisions

Estimates are useful only when they justify a choice.

## 6.1 Token workload justifies prefix reuse

Assumptions for one busy region:

- 4,000 requests/s peak;
- median 3,000 input tokens;
- 60% potentially reusable;
- target 35% realized token-hit ratio after admission and routing.

Raw prefill rate:

```text
4,000 requests/s × 3,000 tokens/request = 12,000,000 input tokens/s
```

Avoided prefill at 35% token-hit ratio:

```text
12,000,000 × 0.35 = 4,200,000 token-prefills/s avoided
```

Even if lookup and transfer consume several milliseconds, eliminating millions of token-prefills per second can materially reduce accelerator demand. This supports investing in a regional directory and locality-aware scheduler.

## 6.2 KV size forces block paging and selective admission

For a decoder-only transformer, approximate KV bytes per token:

```text
2 × layers × kv_heads × head_dim × bytes_per_element
```

Assume a grouped-query-attention model with:

- 80 layers;
- 8 KV heads;
- head dimension 128;
- 2 bytes per element.

```text
2 × 80 × 8 × 128 × 2 = 327,680 bytes/token ≈ 320 KiB/token
```

A 3,000-token prefix is about:

```text
3,000 × 320 KiB ≈ 938 MiB
```

A 16,000-token prefix is about 4.9 GiB. Exact numbers vary strongly by model architecture and quantization, but the order of magnitude is decisive: we cannot replicate every prefix broadly or store it as one monolithic object. We need page-sized blocks, admission, eviction, and limited replication.

At 16 tokens per logical block, one block is approximately 5 MiB in this example—large enough to amortize metadata, small enough for partial reuse and bounded fragmentation. A production engine may align logical blocks with its paged-attention page size.

## 6.3 Directory metadata is manageable; tensors are not

Suppose the region retains 20 million active cache blocks. If directory metadata averages 200 bytes including replicas and overhead:

```text
20,000,000 × 200 B ≈ 4 GB raw metadata
```

With 3× replication and indexing overhead, tens of GB remain feasible across a directory cluster. The tensors, however, could total petabytes without strict admission. This tells us to centralize searchable metadata but distribute tensor ownership across worker-local tiers.

## 6.4 Transfer-versus-recompute must be dynamic

An 800 MiB prefix over an effective 50 GB/s path takes at least:

```text
0.8 GB / 50 GB/s = 16 ms
```

Add queueing, DMA setup, and verification, perhaps yielding 25–40 ms. If recomputing that prefix on the selected model takes 100 ms, transfer wins. If the prefix is 100 tokens and recompute takes 2 ms, lookup and transfer lose.

Therefore the planner should set a minimum reusable-token or estimated-savings threshold and should compare measured transfer bandwidth with model-specific prefill throughput.

## 6.5 Lookup QPS favors batched hashes, not one RPC per block

At 4,000 requests/s and roughly 188 logical blocks per median prompt:

```text
4,000 × 188 = 752,000 block-membership checks/s
```

That is reasonable as batched in-memory work but terrible as 752,000 independent network round trips. One lookup request carries all chained hashes; the directory shard evaluates them in a batch.

**What I would say aloud:**

> The surprising number is KV size. Even with grouped-query attention, a long prefix can consume gigabytes. That rules out broad replication and whole-prefix objects. I will use immutable pages, a metadata directory, selective admission, and a transfer-versus-recompute cost model.

---

# 7. Deep dives (~10–15 minutes)

## Deep dive 1: Longest-prefix indexing, compatibility, and consistency

### Where the baseline breaks

A simple map from `hash(full_prompt)` to a tensor blob supports only full exact matches. It misses useful partial reuse. A map from individual token chunks to tensors is incorrect because a chunk's KV state depends on all previous tokens. A globally strongly consistent trie would make every block publication expensive and unnecessary.

### Plausible approaches

| Approach | Strengths | Weaknesses |
|---|---|---|
| Full-prompt hash map | Very simple; O(1) exact lookup | No partial hits; poor reuse for chat turns and variable user suffixes |
| Central token trie | Natural longest-prefix lookup | Huge pointer overhead; hotspot near popular roots; difficult sharding |
| Chained block hashes in distributed KV | Exact history binding; batched membership; easy partitioning | Client computes hashes; parent validation and ordered walk required |
| Content-addressed DAG plus per-namespace radix summaries | Compresses shared paths and supports efficient scans | More implementation complexity |

### Selected design

Use **chained block hashes** as canonical identities, plus shard-local radix/trie summaries as an optimization. The canonical directory remains a key-value mapping so it can be rebuilt and partitioned. A request sends the ordered hashes; the directory returns the longest contiguous run with a leasable replica.

Partitioning options:

1. Partition by namespace: simple, but one hot tenant/model can overload a shard.
2. Partition by final block hash: distributes load, but longest-prefix checks fan out.
3. Partition by a prefix of the first or early block hash, with virtual shards: keeps a common path mostly together while allowing hot namespaces to split.

Choose namespace plus an early-hash virtual bucket. The planner knows which buckets to query. Extremely hot public templates can be replicated as directory metadata.

### Avoiding false hits

Defense in depth:

1. Server constructs `namespace_id` from immutable digests and authenticated tenant scope.
2. Chained hash commits to all prior token blocks.
3. Directory returns namespace and block metadata.
4. Replica owner verifies its physical generation and namespace.
5. Destination verifies tensor checksum and compact token fingerprint.
6. Attach operation checks tensor layout and page count expected by the loaded model engine.

### Consistency behavior

- **Publish:** worker seals block, then asynchronously adds placement. Until visible, requests miss.
- **Evict:** worker marks local page generation evicting, refuses new leases, waits for active leases, frees it, and sends removal.
- **Stale positive:** lookup names an evicted replica; lease acquisition returns `NOT_FOUND` or generation mismatch; scheduler tries another replica or recomputes.
- **Stale negative:** directory has not learned about a new replica; recompute.
- **Model rollout:** new model digest creates a new namespace. No global invalidation transaction is needed.
- **Administrative invalidation:** namespace epoch increments. New requests use the new epoch; old data becomes unreachable and is garbage-collected later.

### Failure modes

- **Directory shard unavailable:** planner uses another replica; after a small deadline, cache miss.
- **Directory split-brain:** replica-generation verification prevents attachment to a freed/reused physical page.
- **Hash implementation mismatch:** version the hashing and block-layout algorithms inside the namespace.
- **Worker lies or is corrupted:** checksum catches transport corruption, but not all malicious behavior. Treat workers as trusted infrastructure; use host isolation and encrypted transport.

### Observability

Track:

- prefix lookup latency p50/p95/p99;
- request-hit rate and token-hit rate separately;
- matched-token histogram by namespace/model;
- stale-positive rate;
- verification-failure count;
- invalidation propagation time;
- directory shard QPS, memory, replication lag, and hot keys.

Token-hit rate matters more than request-hit rate: hitting 16 tokens on every request may look good but save almost no compute.

### Tradeoff

The selected design accepts false misses and duplicate computation to avoid coordination on the hot path. This is correct because KV state is derived data.

**What I would say aloud:**

> I would not store independent chunk hashes because attention state depends on history. Chained hashes give each block a content address that includes the entire prefix. Directory consistency can remain eventual because owners validate leases and generations; stale metadata becomes a miss, not a wrong attachment.

---

## Deep dive 2: Cache-aware routing without hotspots or starvation

### Where the baseline breaks

Least-queue routing spreads traffic but destroys reuse. Strict prefix affinity overloads a worker whenever a popular tenant template becomes hot. It can also violate fairness: a tenant with a hot cache could monopolize the worker holding that prefix, while an uncached tenant waits.

### Plausible approaches

| Approach | Strengths | Weaknesses |
|---|---|---|
| Least-loaded worker | Good load balance; simple | Low cache-hit rate and repeated prefill |
| Consistent hash on prefix | Stable affinity; good local hits | Hot prefixes create hot workers; ignores queue and model capacity |
| Central optimal scheduler | Can consider all costs | State volume, decision latency, and central bottleneck |
| Hierarchical cost-based scheduling | Balances locality, load, deadlines, and fairness | Requires calibrated estimates and more telemetry |

### Selected design

Use a **two-stage hierarchical scheduler**:

1. **Fleet/model scheduler:** choose a cell containing the required immutable model and adapter, sufficient quota, and healthy capacity.
2. **Cell scheduler:** score a small candidate set: workers holding the longest prefix, workers holding a shorter prefix, and a few least-loaded workers.

Score estimated finish time, not raw hit length:

```text
score = queue_ms
      + transfer_ms
      + residual_prefill_ms
      + expected_decode_ms
      + deadline_risk_penalty
      + tenant_fairness_penalty
      + fragmentation_penalty
```

The scheduler learns `prefill_tokens_per_ms` by model, batch size, and hardware; transfer throughput by source/destination tier; and queue service rates from recent observations.

### Coalescing concurrent misses

Imagine 5,000 requests arrive with the same new 8,000-token system prompt. Without coordination, all workers prefill it—the cache-stampede problem.

Options:

- distributed lock per prefix;
- singleflight within a worker only;
- route followers to the first producer;
- allow bounded duplicate fills.

Select **soft singleflight with bounded duplication**:

1. Directory marks a hot missing prefix as `FILLING` with a short owner lease.
2. A small number of producers—perhaps one per availability zone—compute it.
3. Followers either wait behind a short deadline, route to a producer that can batch prefill, or compute independently if waiting would violate latency.
4. Owner lease expiration recovers from producer failure.

We avoid a hard distributed lock because inference must not depend on one producer.

### Fairness and admission control

Use per-tenant token buckets for input-token and output-token budgets plus weighted fair queues per latency class. Cached input still consumes some scheduling budget because it uses memory bandwidth and scarce KV pages, but it can receive a discounted compute charge.

Reserve a fraction of GPU pages and execution slots for non-affinity work. This prevents a hot cached workload from occupying the entire worker.

### Hot-prefix replication

The controller observes request rate and saved-compute value. It replicates a hot prefix to more workers when:

```text
expected_saved_prefill_cost
  > replication_transfer_cost + memory_opportunity_cost
```

Replication is capped. Extremely hot stable public templates may be prewarmed; tenant-private prefixes remain inside tenant-authorized serving cells.

### Failure modes

- **Scheduler telemetry stale:** use conservative queue estimates and hedged candidate selection, not duplicate inference execution by default.
- **Chosen worker dies after leases:** retry routing; leases expire automatically.
- **Producer in `FILLING` dies:** fill lease expires; another producer takes over.
- **Hot prefix shifts suddenly:** replication lags; latency rises temporarily but normal prefill remains available.
- **Queue overload:** shed low-priority requests or return retryable overload before consuming cache leases.

### Observability

- estimated versus actual finish time;
- queue delay by model, tenant, and latency class;
- local/host/remote/NVMe hit ratios;
- bytes transferred per saved prefill token;
- hot-prefix skew and replica count;
- singleflight followers, wait time, duplicate fills;
- fairness SLOs and tenant throttling;
- p50/p95/p99 time to first token split into lookup, queue, transfer, residual prefill, and first decode.

### Tradeoff

Cost-based scheduling is harder than consistent hashing, but AI serving costs are heterogeneous. A one-dimensional routing rule leaves either GPUs or cache value underutilized.

**What I would say aloud:**

> Cache locality is one input to routing, not the routing rule. I will compare queueing, transfer, and residual-prefill time, then enforce tenant fairness. For a stampede, I use soft singleflight with a short fill lease and bounded duplicate producers so a failed cache fill never blocks inference.

---

## Deep dive 3: GPU-memory hierarchy, admission, eviction, and recovery

### Where the baseline breaks

An LRU cache in GPU memory treats every byte and hit equally. That is a poor fit because:

- prefixes differ dramatically in size;
- saved compute grows with prefix length and model cost;
- transferring a host-resident block has a cost;
- one-time long prompts can evict frequently reused templates;
- active requests pin pages;
- many entries share parent blocks.

### Plausible approaches

| Policy | Strengths | Weaknesses |
|---|---|---|
| Plain LRU | Simple and O(1) | Pollution by scans; ignores size and compute value |
| LFU | Protects frequent entries | Slow adaptation; metadata overhead; frequency alone ignores size |
| ARC / segmented LRU | Better scan resistance and adaptation | Still needs cost awareness |
| GreedyDual-Size / value-density | Considers value per byte and recency | Requires estimates; more controller complexity |

### Selected design

Use a cache hierarchy with a value-density admission/eviction policy:

1. **GPU HBM:** fastest, smallest, stores hot blocks and blocks pinned by active requests.
2. **Host pinned RAM:** larger, moderately fast staging tier.
3. **Local NVMe:** optional warm tier for expensive, repeatedly reused prefixes when load time still beats recomputation.
4. **No remote durable object store on the hot path:** the cache is derived, and storing vast per-request tensors durably can cost more than recomputation.

Estimate block value:

```text
value_density =
  predicted_reuse_count_in_window
  × saved_prefill_ms
  × accelerator_cost_weight
  / byte_size
  - expected_transfer_penalty
```

Use a small frequency sketch (TinyLFU-like) to avoid admitting one-hit blocks. Recency and aging let the cache adapt after traffic shifts.

### Prefix-aware eviction

Because later blocks depend on earlier ones, a long cached path is most useful when all ancestors are available. However, shared early blocks may serve many descendants.

Maintain:

- `active_lease_count` for in-flight users;
- `child_count` and approximate descendant popularity;
- `last_access` and decayed frequency;
- tier placement and transfer cost.

Evict leaf or low-value suffix blocks first when possible. Never evict a leased page. If a parent is removed from a tier, descendant entries in that tier may remain physically present but are not independently reusable unless the missing chain is available elsewhere; the value model should demote them together.

### Page allocation and fragmentation

Use fixed-size KV pages aligned with the inference engine's paged-attention allocator. Logical 16-token blocks map to a known number of pages. Workers share immutable page references across requests and use copy-on-write only if the engine needs to extend a final block.

Fixed pages avoid allocating variable multi-gigabyte blobs and allow partial transfer. A background compactor is usually unnecessary for fixed pages, but the worker must reserve emergency pages for uncached inference so cache occupancy cannot deadlock normal requests.

### Crash recovery

GPU cache:

- Worker restart loses HBM entries.
- Directory placements are tied to a worker incarnation and replica generation.
- A new incarnation starts with an empty inventory. Old leases and placements expire.

Host/NVMe cache:

- On restart, scan a local manifest containing block identity, namespace, checksum, tier locator, and generation.
- Verify entries lazily before first use.
- Reannounce them with the new worker incarnation.
- If manifest recovery is slow, start inference immediately with cache disabled and warm in the background.

Directory recovery:

- Replicate metadata across three nodes per shard.
- Persist an append log or periodic snapshot, but accept losing recent placement updates.
- Reconcile from worker inventory heartbeats.

### Backpressure and queues

Several asynchronous streams need bounded queues:

- block-ready events;
- placement-removal events;
- access-frequency samples;
- tier-promotion/demotion tasks;
- invalidation cleanup.

Use at-least-once delivery with idempotent keys. If the event queue is behind, workers continue inference and may stop admitting new shared entries. That prevents an optimization pipeline from consuming unbounded memory.

Priorities:

1. invalidation and security tombstones;
2. removal/reconciliation;
3. hot-prefix replication;
4. ordinary admission and analytics.

### Failure modes

- **HBM pressure:** reject new admissions, demote cold blocks, preserve emergency free pages.
- **Host tier unavailable:** skip it and either use GPU-local data or recompute.
- **NVMe corruption:** checksum fails; delete entry and recompute.
- **Event-bus outage:** local cache operates, directory updates pause, and workers stop expanding globally visible cache after a bounded buffer fills.
- **Lease leak:** TTL expiration; request completion also sends explicit release.
- **Eviction race:** generation compare-and-swap plus lease pinning prevents freed pages from being attached.
- **Tenant deletion:** increment namespace epoch immediately; asynchronous sweeper erases physical replicas and manifests.

### Observability

- HBM/host/NVMe occupancy and reserved headroom;
- admission and rejection rates by reason;
- eviction value, age, and bytes;
- predicted versus realized reuse;
- cache pollution rate;
- page fragmentation and allocation failures;
- event lag, reconciliation lag, orphan placements;
- checksum failures and recovery duration;
- saved accelerator milliseconds per GiB-hour of cache.

The final metric connects engineering to cost. A high byte hit rate is not necessarily valuable if it saves little accelerator time.

### Tradeoff

The hierarchy adds transfer paths and policy complexity, but it prevents expensive HBM from becoming the only place reusable state can live. The fail-open design ensures complexity cannot reduce inference correctness or availability.

**What I would say aloud:**

> LRU is not enough because a five-gigabyte prefix and a five-megabyte block have different opportunity costs. I would admit based on predicted saved prefill per byte, keep hot blocks in HBM, demote warm ones to host memory or NVMe, reserve pages for uncached requests, and make every asynchronous queue bounded.

---

# 8. Reliability, security, and observability summary

## Reliability principles

- Cache is never a required dependency for inference.
- Every remote cache action has a deadline and recompute fallback.
- Immutable blocks plus generation numbers simplify races.
- Short leases pin blocks; TTLs recover leaks.
- At-least-once events are idempotent.
- Directory state is reconciled from worker inventories.
- Regional cache failures do not spread globally.
- Capacity reserves protect the baseline uncached path.

## Security principles

- Tenant identity comes from authentication.
- Namespace includes tenant-private scope.
- Internal services use mutual authentication and authorization.
- Raw prompts are not stored in the directory or logs.
- Blocks are encrypted in transit; host/NVMe tiers use encryption at rest.
- Operational UIs expose hashes and aggregate metrics, not tokens or tensors.
- Public sharing is a separate allowlisted namespace, never an automatic deduction that two tenants happen to share tokens.
- Logical deletion is immediate through namespace epoch; physical erasure is audited asynchronously.

An important nuance: a cache-hit timing signal can reveal that a prefix was previously used. Tenant scoping prevents cross-tenant probing. Within a tenant, access policy may need finer project-level scopes for especially sensitive workloads.

## Key dashboards and alerts

| Area | Metrics | Example alert |
|---|---|---|
| User latency | TTFT decomposition, stream start p99 | Residual prefill or lookup exceeds budget |
| Effectiveness | token-hit rate, saved prefill ms, useful bytes | Saved compute per GiB-hour drops sharply |
| Correctness | verification failures, namespace mismatches | Any false-hit indicator pages immediately |
| Directory | p99 lookup, hot shards, stale positives | Lookup p99 >10 ms or stale positives spike |
| Scheduling | prediction error, queue skew, fairness | One tenant/model cell starves others |
| Storage | tier occupancy, admission, eviction, headroom | Emergency GPU page reserve below threshold |
| Pipelines | event lag, dropped samples, reconciliation | Removal queue lag risks many stale placements |
| Security | invalidation lag, denied cross-scope attempt | Any cross-tenant authorization denial anomaly |

Trace one request across gateway, planner, directory, scheduler, transfer, prefill, and decode with a common request ID. Sample traces heavily for errors and tail latency, lightly for routine successes.

---

# 9. Evolved final design

The final regional system contains:

1. **API gateway** authenticating callers, enforcing quotas, resolving immutable model/adapter revisions, and streaming results.
2. **Tokenizer and prefix planner** producing exact token IDs and chained block hashes inside a server-built execution namespace.
3. **Replicated regional cache directory** returning the longest contiguous prefix and candidate replicas; presence is eventually consistent.
4. **Hierarchical cache-aware scheduler** choosing a model cell and then a worker using queue, locality, transfer, residual-prefill, deadline, and fairness costs.
5. **Inference workers** verifying namespace, generation, token fingerprint, tensor layout, and checksum before attaching immutable KV pages.
6. **Tiered caches** in GPU HBM, pinned host memory, and optional local NVMe, with fixed pages, leases, reserved headroom, and value-density eviction.
7. **Admission and replication controller** using reuse sketches and saved-compute-per-byte estimates, with soft singleflight for hot misses.
8. **At-least-once event streams and reconciliation** for block publication, removal, access sampling, promotion, and invalidation; all consumers are idempotent and queues are bounded.
9. **Regional isolation** so cache outages or large tensor transfers do not become global dependencies.

```mermaid
flowchart TB
    subgraph Online["Synchronous request path"]
      G["Auth gateway"] --> P["Prefix planner"]
      P --> D["Cache directory"]
      P --> S["Cost scheduler"]
      D --> S
      S --> W["Model worker"]
      W --> G
    end
    subgraph Cache["Derived cache state"]
      H["GPU HBM"]
      R["Host RAM"]
      N["Local NVMe"]
      H <--> R
      R <--> N
    end
    W <--> H
    W --> E["Bounded cache events"]
    E --> D
```

The defining contract remains simple: **verified hit or ordinary prefill**.

---

# 10. Requirements check

| Requirement | How the design satisfies it |
|---|---|
| Longest exact-prefix reuse | Chained block hashes, batched directory lookup, and contiguous-prefix validation |
| Transparent population | Workers seal immutable pages and publish admitted blocks asynchronously |
| Cache-aware routing | Hierarchical estimated-finish-time scheduler with candidate replicas |
| 4,000 regional requests/s | Batched metadata checks, sharded in-memory directory, distributed tensor ownership |
| Lookup ≤10 ms p99 | Regional in-memory directory, one batched RPC, hot metadata replication |
| 99.99% inference availability | Cache deadlines, bounded queues, reserved pages, and recompute fallback |
| No incompatible or cross-tenant reuse | Auth-derived scope, immutable namespace digests, hash chain, checksums, generation verification |
| Fast model rollout | New immutable digest/epoch creates an unreachable namespace boundary immediately |
| Efficient memory use | Fixed pages, reuse-aware admission, tiering, value-density eviction, capped replication |
| Failure recovery | Lease TTLs, worker incarnations, inventory reconciliation, optional warm local manifests |

---

# 11. Realistic interviewer follow-ups with strong sample answers

## Follow-up 1: Why not put the entire KV cache in Redis?

**Strong answer:**

> The directory metadata can use a Redis-like in-memory system, but the tensors are the wrong workload for it. A single prefix can be hundreds of megabytes or several gigabytes, and the useful fast path is GPU-local page attachment. Centralizing tensors adds network copies, memory cost, and a bottleneck. I would centralize searchable metadata and leave tensor ownership distributed across GPU, host, and NVMe tiers near the workers.

## Follow-up 2: Can two tenants with the same system prompt share tensors?

**Strong answer:**

> Not automatically. Even exact equality would create timing and existence side channels, and the directory must not let one tenant name another tenant's blocks. Tenant scope is part of the namespace. I would support sharing only for platform-owned, explicitly allowlisted public templates in a separate namespace with clear policy and auditing.

## Follow-up 3: Why are temperature and top-p absent from the namespace?

**Strong answer:**

> They affect sampling during decode, not the deterministic KV tensors produced by prefilling the same input tokens on a standard model. I include parameters only if they change the forward pass or tensor layout. If the serving engine introduces a feature where a parameter does affect prefill, its compatibility version belongs in the namespace.

## Follow-up 4: How do you handle LoRA or another adapter?

**Strong answer:**

> The immutable adapter digest is part of the execution namespace because the adapter changes hidden states and therefore KV tensors. A mutable adapter name is resolved to a digest before lookup. Rolling out a new adapter naturally starts a new cache namespace.

## Follow-up 5: What happens when the directory says a block exists but the worker evicted it?

**Strong answer:**

> The scheduler acquires a short lease tied to the replica generation. The owner returns not-found or generation-mismatch, the stale placement is removed lazily, and the scheduler tries another replica or recomputes. A stale positive affects latency, not correctness.

## Follow-up 6: Do you need exactly-once block publication?

**Strong answer:**

> No. Use at-least-once delivery and idempotent upserts keyed by namespace, block hash, worker incarnation, and replica generation. Exactly-once infrastructure would add coordination without improving the derived-state semantics.

## Follow-up 7: How do you prevent cache stampedes?

**Strong answer:**

> A hot missing prefix gets a short `FILLING` lease and a bounded number of producers, such as one per zone. Followers may wait briefly, join a batched producer, or compute independently when their deadlines demand it. This is soft singleflight: it reduces duplicates without making the producer a required dependency.

## Follow-up 8: Would you copy a 5 GiB prefix to an idle worker?

**Strong answer:**

> Only if measured transfer time plus queueing is lower than residual prefill on another worker and the destination has enough pages without harming baseline capacity. The scheduler uses model-specific prefill throughput and current fabric bandwidth. For a one-off request or congested link, recomputation can be cheaper.

## Follow-up 9: How does continuous batching interact with affinity?

**Strong answer:**

> The worker's queue estimator must include batch formation. Requests with compatible model execution can still batch even with different prefix lengths under paged attention. I would not delay an interactive request excessively merely to form a perfect cache-affine batch; the cost model includes a small batching window and deadline risk.

## Follow-up 10: How would speculative decoding change the namespace?

**Strong answer:**

> The target model's prefix KV remains compatible if its forward-pass identity is unchanged. If we cache draft-model KV too, it needs a separate namespace containing the draft model revision and layout. The scheduler can independently decide whether target and draft caches are worth transferring.

## Follow-up 11: Could you cache outputs instead of KV tensors?

**Strong answer:**

> That is semantic or exact response caching, a different product with different correctness. Output reuse is sensitive to sampling, freshness, safety policy, and user context. KV reuse preserves normal decoding and therefore supports unique suffixes and outputs. Both could exist, but I would not substitute one for the other.

## Follow-up 12: How do you prove the cache improves cost?

**Strong answer:**

> Instrument an uncached counterfactual estimate using model-specific prefill curves and periodically run a small shadow sample without reuse. Compare saved accelerator milliseconds and TTFT against directory, transfer, memory-tier, and HBM opportunity costs. The north-star metric is saved accelerator cost per GiB-hour of cache, segmented by model and tenant class.

## Follow-up 13: What is the CAP choice?

**Strong answer:**

> There are two planes. Cache presence metadata favors availability and eventual consistency because a miss is safe. Namespace and authorization checks favor consistency and fail closed, because a wrong hit is unsafe. During a partition, a worker may reuse only locally verifiable blocks in the authenticated namespace; otherwise it recomputes.

## Follow-up 14: How do you delete a tenant's cached data quickly?

**Strong answer:**

> First increment the tenant namespace epoch or install a tombstone so new requests cannot address old entries. That is the immediate logical deletion. Then fan out physical erase jobs to worker manifests and tiers, track acknowledgments, retry idempotently, and produce an audit record. The old blocks are never reusable while cleanup proceeds.

## Follow-up 15: How would this work on CPU inference?

**Strong answer:**

> The compatibility and prefix-indexing design remains the same. The memory hierarchy changes: NUMA-local DRAM becomes the fastest tier, remote-socket access has a penalty, and NVMe may remain a warm tier. Scheduler cost should include NUMA placement and memory bandwidth. Because CPU prefill throughput and transfer economics differ, admission thresholds must be remeasured rather than copied from GPU serving.

---

# 12. Common pitfalls

1. **Confusing KV caching with response caching.** KV reuse avoids prefix computation but still runs decode.
2. **Hashing only the current token block.** KV state depends on the entire prefix; use a chained identity.
3. **Leaving model/adapter/tokenizer versions out of the key.** This creates silent wrong hits.
4. **Trusting caller-supplied tenant identity.** Derive scope from authentication.
5. **Assuming every hit is valuable.** A tiny prefix or slow transfer can cost more than recompute.
6. **Routing only by affinity.** Hot prefixes create overloaded workers and unfair queues.
7. **Routing only by load.** Repeated prefill destroys the cache's value.
8. **Using ordinary LRU for multi-gigabyte heterogeneous entries.** Consider saved compute per byte, frequency, and transfer cost.
9. **Publishing partially computed blocks.** Seal and checksum before directory visibility.
10. **Making the cache a required dependency.** Every failure must degrade to prefill unless security verification fails, in which case reuse is denied.
11. **Ignoring leases and page generations.** Eviction races can otherwise attach freed or repurposed pages.
12. **Using unbounded event queues.** An optimization subsystem can destabilize inference during outages.
13. **Reporting only request hit rate.** Track token-hit rate and saved accelerator time.
14. **Replicating private tensors across regions casually.** The latency, bandwidth, and residency costs usually outweigh benefits.
15. **Drawing many boxes without tracing a request.** The interviewer needs to hear state changes, failure behavior, and why each component exists.

---

# 13. A concise interview closing statement

> The design treats KV cache as large, derived, security-sensitive state. The gateway creates an immutable tenant-scoped execution namespace; the planner produces chained token-block hashes; a regional directory finds the longest contiguous prefix; and a cost-based scheduler balances locality with queueing, transfer, deadlines, and fairness. Workers acquire short leases and verify namespace, generation, layout, and checksums before attaching immutable pages. Admission is based on predicted saved prefill per byte, with GPU, host-memory, and NVMe tiers. Directory presence is eventually consistent, but compatibility and authorization are strict. Any cache failure becomes a normal prefill, preserving the inference SLO.

That closing statement is compact enough for an interview while demonstrating the important contracts and tradeoffs.

---

# 14. Interview pacing versus this educational walkthrough

In a 40-minute interview, a reasonable allocation is:

| Stage | Time | What to communicate |
|---|---:|---|
| Clarification + requirements | 5 min | Transparent exact-prefix reuse, tenant isolation, scale, fail-open cache contract |
| Core entities | 2 min | Namespace, prefix node, cache block, replica, worker, lease |
| Interface | 4–5 min | Streaming inference API and internal lookup/acquire/publish RPCs |
| High-level design | 10–13 min | Namespace → hashes → directory → scheduler → attach → residual prefill → publish |
| Deep dives | 12–15 min | Index correctness, routing/stampede, memory admission/eviction |
| Wrap-up | 2–3 min | Requirements check, failure fallback, key tradeoffs |

Do not attempt to say every paragraph above. The detailed version exists to teach the reasoning behind the concise interview delivery. In the live interview, state the contract, draw the smallest complete path, trace one example, and spend remaining time where the interviewer shows interest.

## Public guidance referenced

- [Hello Interview: System Design Delivery Framework](https://www.hellointerview.com/learn/system-design/in-a-hurry/delivery)
- [Hello Interview: API Design](https://www.hellointerview.com/learn/system-design/core-concepts/api-design)
- [Hello Interview: Data Modeling](https://www.hellointerview.com/learn/system-design/core-concepts/data-modeling)
- [Hello Interview: System Design Requirements Gathering](https://www.hellointerview.com/blog/system-design-requirements)

