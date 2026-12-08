# AI inference systems briefing — December 8, 2026

## Executive delta

No December 7–8 release surfaced that is more consequential for CPU inference than an earlier paper that this briefing had not yet covered:

**[Cache-Resident LLM Inference in GB-Scale Last-Level Caches](https://arxiv.org/abs/2606.25353)** reorganizes inference around the large 3D-stacked last-level caches of AMD EPYC 9684X CPUs.

Its main contributions are:

1. **Separate static-weight operators from attention and KV state.** One socket keeps reusable weights cache-resident; another owns KV state and executes attention.
2. **Synchronize on true sub-operator dependencies rather than every operator boundary.** Attention heads signal readiness independently, and reductions use bounded-fan-in trees.
3. **Use a pinned, static runtime instead of a generic OpenMP execution path.** This removes tens of microseconds—and occasionally more than 100 microseconds—per transformer block.

Measured against equally provisioned llama.cpp, the paper reports:

- **2.04×–11.51× lower TPOT** for deployed Llama-3.2-3B and Llama-2-7B configurations;
- the largest gains at latency-sensitive batch sizes;
- up to **13.9× modeled TPOT speedup** and **12.5× modeled throughput speedup** under validated extrapolation.

The important caveat is that weight–attention separation consumes an extra socket and often reduces throughput efficiency per socket. It is a latency and locality optimization, not free scaling.

| Contribution | Importance | CPU relevance | Evidence |
|---|---|---:|---|
| Weight–attention resource separation | High | Direct | End-to-end EPYC prototype |
| GB-scale LLC weight residency | High | Direct | Measured on EPYC 9684X |
| Sub-operator dependency scheduling | High | Direct | Specialized runtime and ablations |
| 2.04×–11.51× TPOT headline | Promising but configuration-specific | Direct | Measured for 3B/7B deployments |
| Up to 13.9× TPOT | Treat cautiously | Medium | Analytical extrapolation |

## 1. Cache residency changes the bottleneck

**Importance: High**

Conventional CPU decode repeatedly streams model weights from DRAM. Because GEMV and thin GEMM have limited reuse at small batch sizes, performance is dominated by data movement.

GB-scale LLC changes that regime. If a pipeline stage’s weights remain in LLC:

- DRAM bandwidth stops dominating weight-centric operators;
- kernel service time falls substantially;
- fixed runtime overhead and synchronization become visible;
- KV state can evict weights and destroy the intended residency.

This means a normal optimization sequence can become wrong. Improving a GEMV kernel further may have less impact than removing a barrier, avoiding cache pollution, or fixing thread placement.

For each stage, the relevant working-set condition is:

`weight_bytes + active_KV_bytes + runtime_state <= effective_LLC_capacity`

“Effective” capacity is smaller than the advertised cache size because of associativity, replacement behavior, other processes, metadata, and imperfect partitioning.

### Practical EPYC methodology

Measure residency rather than assuming it:

- LLC hit rate and bandwidth;
- DRAM bytes per decoded token;
- weight reloads per layer;
- KV-related evictions;
- socket-to-socket traffic;
- per-core L2 misses;
- barrier and scheduler time;
- stage-level TPOT.

A useful experiment is to warm the model stage, run steady-state decode, and compare DRAM traffic against the stage’s weight footprint. If weights are truly resident, steady-state DRAM reads should be dominated by KV and unavoidable runtime state rather than complete weight rereads.

**Verdict:** cache-resident CPU inference is a distinct execution regime. It requires a runtime designed around locality, not merely the same operator graph with a larger cache.

## 2. Pipeline parallelism creates a KV-pressure paradox

**Importance: High**

To fit model weights into cache, a natural strategy is to divide the model into more pipeline stages. Fewer layers per stage reduce each stage’s weight footprint.

But a pipeline of depth `p` needs roughly `p` in-flight requests to remain utilized. Each request carries its own KV state. Deeper pipelining therefore increases the aggregate KV footprint at each stage.

The paper’s key observation is that these effects can cancel:

- more stages reduce weight bytes per stage;
- more in-flight requests increase KV bytes;
- weights and KV still contend for the same LLC;
- adding stages may fail to relieve total cache pressure.

This is the scalability paradox of weight–KV colocation.

### Why this matters in practice

For a conventional pipeline, the cache budget should be modeled as:

`stage_weights + pipeline_depth * KV_per_request <= effective_LLC_capacity`

Optimizing only the first term can worsen the second.

For EPYC serving, sweep pipeline depth together with:

- batch size;
- context length;
- number of in-flight sequences;
- KV precision;
- pipeline-bubble fraction;
- LLC occupancy and DRAM spill;
- p95/p99 TPOT.

Do not select pipeline depth from model size alone.

## 3. Separate weights and attention when their working sets interfere

**Importance: High**

The prototype divides each transformer layer into two resource domains:

- **weight node:** QKV projection and FFN, with static weights kept cache-resident;
- **attention node:** KV ownership and attention computation.

On the dual-socket EPYC server:

- CPU1 acts as the weight socket;
- CPU2 acts as the attention socket;
- activations cross the socket boundary;
- dynamically growing KV no longer pollutes the weight socket’s LLC.

Additional attention nodes can expand KV capacity without deepening the weight pipeline.

### When separation helps

The paper’s own ablation is important:

| Workload | Geometric-mean per-block benefit at context 4096 |
|---|---:|
| Llama-3.2-3B | 1.00× |
| Llama-2-7B | 1.13× |
| Llama-2-70B | 1.16× |

For small models, batches, and contexts, colocation can already fit the working set. Cross-socket coordination then costs more than the avoided cache interference, and separation can slow execution.

As model size, context, or batch pressure grows, separation becomes more consistently useful.

### Decision rule

Use separation when:

`saved_weight_reload_time + saved_KV_interference > activation_transfer_time + coordination_time`

This must be measured at the target batch and context distribution.

### Cost-normalized interpretation

Weight–attention separation dedicates more sockets to one decoding stream. If latency improves sublinearly with socket count:

- per-request TPOT improves;
- throughput per socket may decline;
- cost per token may worsen;
- total cluster goodput depends on workload concurrency.

For production, report:

- tokens/s per socket;
- TPOT and tail latency;
- energy/token;
- cost per million tokens;
- usable concurrency under the SLO.

**Verdict:** separation is a pressure-triggered topology choice, not a universal default.

## 4. Once memory is fast, synchronization becomes expensive

**Importance: High**

Operator-centric tensor parallelism typically imposes a global barrier after each operator. That abstraction is convenient, but it synchronizes more work than the model semantics require.

Attention heads are independent. One head does not need to wait for all other heads before its downstream dependency can become ready.

The paper replaces operator-wide barriers with:

- per-head readiness signals;
- dependency-driven downstream execution;
- bounded-degree tree synchronization for operations that require the full embedding;
- deterministic shard-to-core mapping.

This reduces global fan-in and contention on shared completion state.

### CPU relevance

On a conventional DRAM-bound runtime, a 20–100 microsecond scheduler cost may be hidden beneath weight movement. After cache residency shortens the kernels, that same fixed cost becomes a large fraction of TPOT.

This is the same phenomenon seen in kernel fusion work:

> An optimization that removes memory time exposes orchestration time.

For ZenDNN-style runtimes, profile:

- barrier count per layer;
- threads arriving early versus late;
- lock and atomic contention;
- task-queue operations;
- wakeup and sleep transitions;
- core migrations;
- cross-CCD synchronization;
- time between producer completion and consumer start.

The scheduling unit should follow true data dependencies, but finer granularity is not automatically better. Too many readiness events can increase metadata and queue overhead. The goal is the coarsest unit that removes false dependencies.

## 5. Static pinned runtimes can beat general thread pools

**Importance: High for small-batch CPU serving**

The implementation uses permanently pinned threads and deterministic shard-to-core placement. Compared with OpenMP, the specialized runtime removes a mostly fixed overhead per transformer block:

- typically tens of microseconds;
- occasionally more than 100 microseconds.

The relative gain is greatest at small batch sizes because kernel work is short and fixed control overhead dominates.

This directly matches latency-sensitive serving, where accumulating large batches increases queueing delay even if it improves hardware utilization.

### Practical design principles

- Pin worker threads once during initialization.
- Keep shard ownership stable across tokens.
- Allocate weight and KV arenas before serving.
- Avoid work stealing across NUMA domains.
- Use per-domain queues or direct handoff.
- Reuse execution plans and synchronization objects.
- Keep token-critical metadata in local cache lines.
- Isolate tokenization, networking, and observability work from compute cores.

For multi-instance EPYC deployments, reserve cores per instance rather than allowing all instances to share a global OpenMP pool. Otherwise, the runtime can recreate the same cross-domain interference that cache residency was meant to remove.

## 6. How to interpret the reported speedups

### Strong evidence

- The prototype runs on [AMD EPYC 9684X](https://www.amd.com/en/products/processors/server/epyc/9004-series/amd-epyc-9684x.html) dual-socket nodes.
- End-to-end measurements cover Llama-3.2-3B and Llama-2-7B.
- The comparison uses equally provisioned llama.cpp.
- The paper includes ablations for weight–attention separation and runtime design.
- It explicitly identifies cases where separation is neutral or harmful.
- Gains shrink at larger batches, which is consistent with better weight amortization in the baseline.

### Caveats

- The largest 11.51× and 10.43× gains occur at batch size one.
- The 13.9× TPOT and 12.5× throughput maxima are model-based extrapolations, not direct end-to-end measurements.
- EPYC 9684X has unusually large 3D V-Cache; results do not transfer automatically to ordinary server CPUs.
- The specialized static runtime trades flexibility for lower overhead.
- Dedicated attention sockets can reduce resource efficiency.
- The evaluated Llama models and context lengths do not cover MoE, hybrid attention, or modern million-token agent workloads.
- The system’s pipeline and networking assumptions may not match a conventional single-node serving stack.

## Recommended reading

1. [Cache-Resident LLM Inference in GB-Scale Last-Level Caches](https://arxiv.org/abs/2606.25353) — prioritize Sections 2.3, 3, 4.1, and the weight–attention separation ablation.
2. [AMD EPYC 9684X product specifications](https://www.amd.com/en/products/processors/server/epyc/9004-series/amd-epyc-9684x.html) — hardware context for the cache-resident regime.
3. [ArcLight](https://arxiv.org/abs/2603.07770) — complementary NUMA-local graph partitioning for CPU inference.
4. [FlashOffloading](https://arxiv.org/abs/2611.07542) — compare cache-resident CPU execution with host-authoritative accelerator KV placement.
5. [Characterizing CPU-Induced Slowdowns in Multi-GPU LLM Inference](https://arxiv.org/abs/2603.22774) — broader evidence that host provisioning and control paths materially affect accelerator serving.

## Bottom line

The important CPU-inference lesson is that **weight locality, KV locality, and synchronization topology must be designed together**.

On an EPYC system with large LLC:

- keep reusable weights resident;
- prevent growing KV state from evicting them;
- separate attention only after measuring cache pressure;
- replace global barriers with dependency-aware coordination;
- use pinned deterministic workers;
- evaluate TPOT and goodput per socket, not speedup alone.

The highest-value prototype for a ZenDNN-style stack is a two-mode runtime:

1. **colocated mode** for small working sets, maximizing socket efficiency;
2. **weight–attention separated mode** for large contexts or cache pressure.

Switch modes using measured LLC misses, DRAM bytes per token, remote-socket traffic, and SLO headroom. The best topology is workload-dependent; the runtime should detect the regime rather than hard-code one architecture.
