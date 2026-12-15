# AI inference systems briefing — December 15, 2026

## Executive delta

The strongest new systems paper since the previous briefing is **[Premix: Towards Optimal Caching for Hybrid LLM Serving](https://arxiv.org/abs/2612.17776)**, submitted December 10 and announced December 14.

Premix addresses a failure mode specific to hybrid models that combine full attention with recurrent or sliding-window layers. Existing engines often manage transformer KV blocks and recurrent state independently. A prefix, however, is reusable only when the required state from **all** layer types is available at a consistent restore point.

This creates a distinction that conventional cache metrics miss:

```text
stored cache != usable restore point
```

An engine may retain many KV blocks and recurrent checkpoints while still being unable to resume from the latest prefix because the necessary pieces do not line up.

Premix introduces **RadixGraph**, which represents objects required together to form a restore point, dependencies between earlier and later checkpoints, memory occupied by each object, and the recomputation or loading cost if that object is lost. It then uses the same representation for eviction, GPU/host tier placement, prefetching, request scheduling, and data-parallel routing.

Across three hybrid models and realistic agentic workloads, the paper reports 2.8–7.1× higher throughput, 1.9–2.0× lower mean TTFT, and 2.2–3.5× lower P99 TTFT on average than the compared systems. These are substantive within-paper results, but they are B200- and workload-specific rather than portable CPU expectations. See the [arXiv abstract](https://arxiv.org/abs/2612.17776) and [full paper](https://arxiv.org/pdf/2612.17776).

| Contribution | Importance | CPU relevance | Assessment |
|---|---:|---:|---|
| Restore point as cache-management unit | Very high | High | Correct abstraction for hybrid state |
| Dependency-aware eviction | High | High | Avoids stranded cache fragments |
| Joint tiering, scheduling, and routing | Very high | High | Connects local decisions across the stack |
| Near-optimal eviction theorem | Medium-high | Indirect | Holds under restricted single-tier assumptions |
| 2.8–7.1× throughput claim | Workload-specific | Low as a portable number | B200 GPU evaluation |

## 1. Hybrid-model prefix reuse is a dependency problem

**Importance: Very high**

For a transformer-only model, prefix reuse primarily requires the KV blocks covering the matched prefix. A hybrid model can require several state classes:

- full-attention KV blocks;
- recurrent state for linear-attention or state-space layers;
- the preceding token window for sliding-window attention;
- model-specific metadata or speculative state.

Suppose an engine retains:

```text
KV blocks through token 16K
recurrent checkpoint through token 8K
sliding-window state through token 12K
```

The latest jointly usable restore point may be only 8K. Memory used by state beyond that point does not necessarily reduce recomputation.

Independent cache managers can therefore make locally reasonable but globally wasteful decisions: the KV manager keeps popular recent blocks, the recurrent-state manager evicts the corresponding checkpoint, and neither object is independently useless—but together they no longer provide the intended prefix hit.

Premix encodes these relationships with two edge types:

- **requires:** objects that must coexist for a restore point to be usable;
- **derives:** relationships describing how one retained checkpoint changes the value of another.

The cache value of an object is therefore relational rather than fixed. An early checkpoint may save no work while a later restore point exists, then become valuable immediately when the later point is evicted.

**Verdict:** hybrid cache eviction cannot be reduced to independent LRU queues or per-object value scores.

## 2. The useful metric is recoverable work, not stored bytes

**Importance: High for routing and capacity planning**

Cache occupancy, matched-prefix tokens, hit-request count, and bytes retained by each state type do not directly measure how much execution can be skipped.

Premix instead values a restore point by the service time it saves after accounting for dependencies and recovery cost:

```text
restore_value =
    avoided_recomputation_time
  - loading_or_migration_time
```

The policy then prefers objects with high recoverable work per byte while respecting which objects must remain together.

This sharpens the previous briefing’s routing conclusion. Routing to the replica with the longest matched prefix is insufficient if that replica lacks the recurrent or sliding-window state needed to resume there. A better objective is:

```text
route_cost(replica) =
    queue_delay
  + restore_point_load_time
  + recomputation_after_latest_usable_point
  + locality_or_resource_pressure_penalty
```

For CPU systems, make restore cost topology-aware:

```text
restore_cost =
    local_bytes / local_bandwidth
  + remote_numa_bytes / remote_bandwidth
  + storage_bytes / storage_bandwidth
  + conversion_and_repacking_cost
```

## 3. Tiered caching requires keep, demote, and drop decisions

**Importance: Very high for CPU and heterogeneous deployment**

In a single-tier cache, eviction is a keep-or-drop decision. With accelerator HBM, host DRAM, CXL memory, or SSD, the policy must choose among keeping in the fast tier, demoting to a slower tier, and discarding for later recomputation.

Premix prices accelerator-resident objects by the cost of moving them to host memory and host-resident objects by the recomputation avoided if they remain available. The same logic is especially relevant to CPU deployments, where a “slower tier” may be another NUMA node, remote-socket DRAM, CXL-attached memory, local NVMe, or a distributed cache.

For each state object, compare:

```text
demote_cost + future_restore_cost
versus
drop_cost + future_recompute_cost
```

### EPYC-specific implication

NUMA placement can be treated as fine-grained tiering: local-node state is the fastest tier; remote locality domains and sockets are progressively more expensive; CXL or storage is slower still. But dependency groups complicate placement. Splitting the KV blocks and recurrent checkpoint of one restore point across sockets may leave the point technically usable but operationally expensive.

A topology-aware extension should assign a joint placement cost to the complete restore point, rather than optimizing each object independently.

## 4. Cache management, scheduling, and routing need one cost model

**Importance: Very high**

Premix extends RadixGraph beyond eviction because cache policy alone cannot eliminate head-of-line blocking.

Queued requests reveal which restore points will soon be needed. A coordinated scheduler can protect objects for imminent requests, prefetch them before execution, allow long recomputation to yield at a chunk boundary, and serve a full-hit request without discarding the interrupted request’s recurrent state.

Across data-parallel replicas, Premix estimates the latest usable restore point plus its transfer or recomputation cost. It routes using recoverable work rather than matched-prefix length alone and migrates only the selected restore point when migration is cheaper.

Without a shared model, eviction can remove state the scheduler expects, routing can select a replica with a long but unusable prefix, and prefetch can consume bandwidth needed by active decode. The system-wide objective is closer to:

```text
minimize:
  queue_delay
  + state_restore_time
  + recomputation_time
  + interference_to_active_requests
```

## 5. What “near-optimal” actually means

**Importance: High for interpreting the claim**

Premix proves a competitive guarantee for its RadixGraph eviction algorithm relative to the best deterministic online algorithm under a restricted model. The theorem applies to an idealized single-tier setting with specified dependency structure and modeled eviction/recomputation costs.

It does **not** prove that the complete system—including tiering, scheduling, prefetching, and distributed routing—is near-optimal.

The empirical offline-optimum comparison is separate. Its simulator knows the complete future request sequence and chooses actions minimizing recomputation plus loading. Premix reports closing 59%–99% of the gap between vLLM and that non-deployable oracle. This is strong evidence that dependency-aware caching captures much of the available opportunity, but it remains trace- and configuration-specific.

## 6. Evaluation strength and limitations

The experiments use Qwen3.8-27B, GLM-5.3-Flash, and Muse Spark Open on NVIDIA B200 GPUs, with one production-derived computer-use trace plus TraceLab and AgentX public agent traces.

The production trace reportedly has a median 59K-token context with roughly 1K new tokens, and 96.4% of prompt tokens are reusable. The paper states that no prompt or user content was collected; the evaluation synthesizes tokens while preserving prefix relationships.

### Strong evidence

- It targets real hybrid architectures rather than treating all state as transformer KV.
- It compares against vLLM, SGLang, and Marconi.
- It evaluates both single-replica and data-parallel deployments.
- Ablations cover hierarchical caching, coordinated scheduling, and routing.
- An offline optimum supplies a useful upper-bound comparison.
- Mean and P99 TTFT are reported alongside throughput.

### Caveats

- All hardware measurements use B200 GPUs.
- No CPU-only or CPU–GPU collaborative path is evaluated.
- Headline ratios grow near saturation, where baselines incur expensive recomputation.
- Synthesized tokens preserve structure but not necessarily every production execution effect.
- The theorem covers a narrower model than the complete implementation.
- Agent traces with extremely high reuse favor sophisticated prefix caching.
- Implementation complexity and scheduler overhead need independent validation.

**Assessment:** a substantive systems advance. The abstraction is broadly relevant; the exact speedups are not portable to EPYC.

## 7. Relationship to the previous briefings

| Work | Problem exposed | Required response |
|---|---|---|
| vLLM hybrid cache work | Recurrent state needs checkpoint retention | Manage cache classes explicitly |
| [TileKV](https://arxiv.org/abs/2612.12029) | Cached context is expensive to consume on CPUs | Price cache-read time, not only capacity |
| [KVCC](https://arxiv.org/abs/2612.16243) | Cache research is hard to integrate | Compile policies into engine lifecycle hooks |
| [PressureCache](https://arxiv.org/abs/2612.13943) | Routing response may not improve latency | Include locality loss and uncertainty |
| Premix | Independently retained cache pieces may be unusable | Manage complete restore points and dependencies |

Together they suggest a more complete CPU-serving path:

```text
request
  -> find latest jointly usable restore point
  -> estimate topology-aware restore/recompute cost
  -> route to the best locality domain
  -> schedule without violating active TPOT SLOs
  -> execute with cache-native attention kernels
  -> retain/demote/drop dependent state as a group
```

## 8. Highest-value EPYC prototype

Build a simplified RadixGraph for one hybrid model with two state classes: full-attention KV blocks and recurrent checkpoints.

### Compare policies

- independent LRU per state class;
- shared memory pool with independent values;
- dependency-aware restore-point eviction;
- dependency-aware eviction plus NUMA-aware placement.

### Memory configurations

- one NUMA node only;
- local plus remote-socket DRAM;
- local DRAM plus CXL or a simulated slower tier;
- constrained local capacity forcing demotion.

### Workloads

- long shared system prompt;
- multi-turn agent with tool gaps;
- branching conversations;
- mixed short chat and long agent sessions;
- working set just below and just above local capacity.

### Measure

- stored tokens versus jointly reusable tokens;
- latest usable restore-point length;
- stranded bytes with incomplete dependencies;
- recomputed tokens;
- local, remote, and tier-transfer bytes;
- mean and P99 TTFT;
- TPOT interference during prefetch or recomputation;
- throughput per socket;
- energy per completed session.

The key new metric should be:

```text
usable_cache_efficiency =
  bytes participating in a valid restore point
  / total retained cache bytes
```

This exposes deployments that report high occupancy or matched-prefix length while retaining state that cannot actually resume execution.

## Recommended reading

1. [Premix paper](https://arxiv.org/abs/2612.17776) — prioritize the RadixGraph model, hierarchical caching, scheduling/routing sections, and optimality appendix.
2. [Premix PDF](https://arxiv.org/pdf/2612.17776) — inspect the restore-point example, end-to-end curves, and ablations.
3. [TileKV](https://arxiv.org/abs/2612.12029) — complements Premix by modeling the CPU cost of consuming a cached prefix.
4. [KVCC](https://arxiv.org/abs/2612.16243) — relevant to expressing dependency-aware policies without engine forks.
5. [PressureCache](https://arxiv.org/abs/2612.13943) — a useful caution when incorporating restore-point locality into distributed routing.

## Bottom line

Premix changes the correct unit of hybrid-model caching from an individual KV block or recurrent checkpoint to a **jointly usable restore point**.

That has direct practical consequences:

- measure reusable work, not stored bytes;
- evict dependent cache objects together;
- choose tiers using restore-versus-recompute cost;
- route using the latest usable restore point, not matched-prefix length;
- coordinate cache policy with scheduling and prefetching;
- include NUMA locality in the value of a restore point.

For CPU inference, the most important extension is to combine RadixGraph’s dependency model with TileKV-style cached-context service time. A restore point can be complete yet still be expensive if its objects are remote, require conversion, or force repeated cache-hierarchy reads.

The eventual scheduler should value a restore point by **how much end-to-end service time it saves from its actual placement**, not merely by how many tokens or bytes it represents.
