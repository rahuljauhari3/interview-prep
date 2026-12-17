# AI inference systems briefing — December 17, 2026

## Executive delta

The most consequential new engineering material is **[Scaling Kimi K3.1 Pro on AMD Instinct MI355X with Multi-Node Disaggregated Inference in vLLM](https://vllm.ai/blog/2026-12-16-kimi-k31-pro-di-mi355x)**, published December 16 by AMD and the vLLM community.

The headline is a multi-node deployment of a 2.8T-parameter hybrid MoE model on 16–40 MI355X GPUs. The portable contribution is not the tokens-per-dollar claim. It is a detailed demonstration that large-scale agentic serving now depends on jointly optimizing:

- prefill/decode pool ratios;
- phase-specific parallelism;
- host-DRAM prefix caching;
- restore-aware admission and routing;
- hybrid-state transfer;
- narrow- versus wide-batch decode kernels.

The deployment pools roughly **1.8 TB of host DRAM per node**, about 9 TB in its largest 2-prefill/3-decode configuration. At concurrency 264, the host cache reportedly supplies 62.2% of queried prefill tokens. This makes the CPU memory subsystem part of the serving data plane rather than passive overflow capacity.

| Development | Importance | CPU relevance | Assessment |
|---|---:|---:|---|
| Multi-node P/D disaggregation on MI355X | High | Medium | Substantive deployment study |
| 1.8 TB/node host prefix tier | Very high | Very high | CPU memory topology becomes first-order |
| Restore-aware admission and routing | High | High | Directly transferable to CPU/hybrid serving |
| +21.9% to +48.4% per-GPU throughput | Configuration-specific | Low as a portable number | Valid only on the reported frontier |
| BubbleTune in-serving distillation | Medium-high | Indirect | Interesting capacity-reclamation idea |

## 1. Host DRAM is becoming an active serving resource

**Importance: Very high for CPU and NUMA engineering**

Kimi K3.1 Pro combines several state types:

- sparse-attention latent KV pages;
- Kimi Delta Attention recurrent checkpoints;
- speculative drafter sliding-window KV.

Returning agent sessions can carry histories exceeding 100K tokens over many tool-use turns. Recomputing these histories consumes accelerator time; retaining all state in HBM constrains concurrency. The vLLM deployment instead uses standalone MoRI-UMBP host-memory pools to retain evicted prefix state and restore it to prefill workers.

This changes the role of the host. The CPU is not merely launching kernels or holding cold overflow. Its memory channels, NUMA topology, pinned-memory behavior, and I/O paths determine how much accelerator recomputation can be avoided.

The relevant capacity equation is no longer just:

```text
HBM capacity / bytes per active request
```

It becomes:

```text
effective reusable capacity =
    HBM-resident state
  + host state whose restore time is cheaper than recomputation
```

The second term is workload- and topology-dependent. A host-cache hit that arrives after the prefill GPU becomes idle may have less value than a smaller prefix already local to HBM.

### EPYC implication

For a multi-socket host, “1.8 TB available” is an incomplete description. Track at least:

```text
bytes per NUMA node
restore engine -> source NUMA distance
NIC/GPU -> memory-controller affinity
local and remote sustained bandwidth
pinned-memory registration cost
concurrent restore interference
```

The optimal placement is likely to bind each cache shard to the NUMA node nearest the GPU or NIC rail that will restore it. A large shared pool with first-touch allocation can silently convert cache hits into remote-socket traffic.

## 2. Prefill/decode disaggregation only wins with regime-specific parallelism

**Importance: High for scalability**

The study does not use one topology across the performance frontier. Prefill workers run TP8, DCP8, and MegaMoE EP8 to handle 1M-token capacity. Decode changes with the target concurrency:

- **Low-concurrency, low-ITL mode:** DCP1, narrow active batches, draft length 7, and persistent decode kernels.
- **High-concurrency throughput mode:** DCP8, wider batches, draft length 4, fused recurrent-state verification, and multistream execution.

The prefill-to-decode ratio also changes:

```text
c8   -> 1P1D
c16  -> 1P2D
c48  -> 1P3D
c64  -> 1P2D
c264 -> 2P3D
```

This non-monotonic progression is important. There is no universal “best P:D ratio.” At low concurrency, protecting inter-token latency constrains active sequences per decode worker, so more decode replicas are needed. At high concurrency, sequence sharding raises decode capacity and shifts pressure back toward aggregate prefill and cache restoration.

### Transferable lesson

Phase disaggregation should be configured from measured service demand:

```text
required_prefill_capacity = arrival_rate * mean_uncached_prefill_work
required_decode_capacity  = arrival_rate * mean_generated_tokens
```

Then adjust for prefix-hit rate, restore latency, speculative acceptance, and the target TTFT/TPOT frontier. Static ratios derived from nominal token counts will miss changes in cache reuse and batch efficiency.

For CPU clusters, this supports separating compute-heavy prefill nodes from bandwidth-heavy decode nodes only when state-transfer cost is measured explicitly. A DRAM-rich decode node may be superior even with fewer cores if it avoids remote cache retrieval and preserves local bandwidth per request.

## 3. Cache restoration needs admission control and routing support

**Importance: High for tail latency**

The deployment combines host caching with Shortest-Prefill-First admission, load-aware routing, and temporary affinity. Component tests reportedly reduce post-restore waiting by 66.6% and P90 TTFT by 11.7%.

The systems point is stronger than the exact percentages: restoring a prefix is wasted if the request then waits behind a long prefill queue. Cache movement, queue selection, and execution admission must share one cost model.

A useful request cost is:

```text
request_ready_time =
    queue_delay
  + restore_time(latest_usable_prefix)
  + recompute_time(remaining_prefix)
```

Route to the worker minimizing ready time, not necessarily the worker with:

- the largest cached prefix;
- the shortest queue;
- the most free HBM;
- the closest host-cache replica.

Each is only one term in the objective.

This reinforces the conclusions from Premix and PressureCache. Premix defines jointly usable restore points for hybrid state; PressureCache warns that routing responses can destroy locality. The AMD deployment shows those concerns operating at multi-node scale with terabytes of host state.

## 4. Communication volume can be reduced by semantic prefix skipping

**Importance: Medium-high**

The study reports a 41% reduction in median RDMA write volume by skipping already available sparse-attention prefix state during prefill-to-decode handoff.

This is more interesting than generic compression because it uses semantic knowledge about what the destination already owns. For hybrid models, transfer protocols should identify state by logical restore point and state class rather than sending a monolithic byte range.

The same principle applies to CPU and CXL systems:

```text
transfer only missing state
  = required restore-point objects
  - destination-resident objects
```

Practical requirements include:

- stable content or block identifiers;
- versioning across model/runtime updates;
- per-state-type completeness checks;
- avoidance of duplicate host copies across workers;
- metrics for bytes requested, skipped, transferred, and consumed.

## 5. Read the economic results carefully

**Importance: High for separating engineering from promotion**

The reported frontier reaches 63.08M total tokens per dollar at concurrency 264, using the InferenceX reference price of $1.50 per GPU-hour. Across overlapping interactivity points, the authors report 21.9%–48.4% higher per-GPU throughput and tokens per dollar than their single-node MI355X baseline.

These numbers are useful for comparing configurations within the study, but they are not general hardware TCO results.

### Strong evidence

- The article exposes P:D layouts, concurrency, parallelism, cache configuration, and kernel paths.
- Reproduction recipes are published in the [vLLM Kimi K3.1 Pro recipe](https://recipes.vllm.ai/moonshotai/Kimi-K3.1-Pro).
- Results span interactive and throughput-oriented points rather than one peak.
- Real-weight GSM8K validation is reported for all five recipes.
- The article identifies a failed optimization: MegaMoE EP8 alone caused an 11% slowdown before collective removal and MXFP4 changes produced a net improvement.

### Caveats

- Tokens per dollar use a reference GPU price, not measured end-to-end infrastructure cost.
- Host servers, roughly 9 TB of DRAM, networking, power, and operational overhead are excluded from the headline ratio.
- AgentX sweeps use calibrated synthetic speculative-acceptance curves, although separate real-weight correctness tests are included.
- The results target one 2.8T hybrid model and a highly specialized MI355X stack.
- P90 interactivity varies substantially across frontier points; throughput comparisons must match latency targets.
- The largest configuration uses 40 GPUs, so small-cluster conclusions should not be inferred directly.

**Assessment:** rigorous vendor/community engineering material with strong reproduction detail. Treat the topology and scheduling lessons as portable; treat the economic headline as configuration-specific.

## 6. Secondary signal: training is entering the serving scheduler

**Importance: Medium-high strategically; indirect for CPU inference**

**[BubbleTune: Moving Agent Experience into Weights with Spare Serving Capacity](https://arxiv.org/abs/2612.21547)** proposes “in-serving distillation”: using idle accelerator intervals to generate, verify, and train on agent trajectories, then publishing a LoRA adapter without restarting the server.

The motivation is operationally credible. Storing agent experience as prompt text can add 17K–60K tokens after a few hundred tasks and reportedly raise P99 TTFT by up to 10×. Internalizing some experience into an adapter exchanges repeated prefill work for intermittent training.

On Qwen3-32B with four H200 GPUs, BubbleTune reports meeting serving SLOs while training on replayed traffic. Compared with co-located training, it reports 2.5–7.1× lower P99 latency; compared with sequential training, 48–88× lower P99 TTFT and 1.3–1.7× faster adapter updates.

The important systems idea is reclaiming **temporal slack**, not the exact ratios. A CPU serving cluster could similarly schedule low-priority work—cache repacking, quantization, model preparation, index construction, or background compilation—when measured bandwidth and queue headroom allow it.

The danger is assuming low utilization means free capacity. On CPU systems, background work can evict weights from LLC, consume DRAM bandwidth, trigger frequency changes, or introduce NUMA traffic even when core utilization appears low.

A safe controller should admit background work only when:

```text
predicted_foreground_p99_with_background <= SLO
```

and should monitor bandwidth, cache misses, memory-controller occupancy, and frequency—not CPU utilization alone.

## 7. Highest-value EPYC experiment

Reproduce the host-cache portion of the AMD design on a dual-socket EPYC server, even if the accelerator scale is smaller.

### Compare placements

1. one process-wide interleaved host pool;
2. first-touch allocation without explicit affinity;
3. GPU/NIC-local NUMA pools;
4. replicated hot prefixes plus sharded cold prefixes;
5. local DRAM with remote-socket spill;
6. local DRAM with CXL or storage spill.

### Compare routing policies

- shortest queue;
- largest cached prefix;
- cache-local worker;
- estimated ready-time routing;
- ready-time routing with restore-bandwidth pressure.

### Measure

- local and remote DRAM bytes;
- achieved bandwidth per NUMA node;
- restore size and restore latency distributions;
- prefix bytes skipped during transfer;
- accelerator idle time waiting for restores;
- recomputed tokens;
- post-restore queue delay;
- TTFT and TPOT at P50/P90/P99;
- throughput per accelerator and per host;
- host power and total cost per SLO-compliant token.

The experiment should report two hit rates:

```text
logical_hit_rate = requests with a reusable restore point / requests

timely_hit_rate = cache hits restored before recomputation would finish / requests
```

The second metric is what determines whether terabytes of host cache actually improve service time.

## Recommended reading

1. [AMD/vLLM multi-node MI355X deployment](https://vllm.ai/blog/2026-12-16-kimi-k31-pro-di-mi355x) — prioritize host-cache architecture, P:D topology changes, routing, and reproducibility sections.
2. [Kimi K3.1 Pro vLLM recipe](https://recipes.vllm.ai/moonshotai/Kimi-K3.1-Pro) — concrete configuration and deployment reference.
3. [Premix](https://arxiv.org/abs/2612.17776) — the dependency model needed to reason about hybrid restore points.
4. [PressureCache](https://arxiv.org/abs/2612.13943) — evidence that routing responses can lose more locality than they gain.
5. [BubbleTune](https://arxiv.org/abs/2612.21547) — read critically for its foreground/background scheduling mechanism and SLO controller.

## Bottom line

The major change is that host memory has moved from “capacity extension” to a **scheduled, routed, topology-sensitive serving tier** at multi-node scale.

The AMD/vLLM deployment demonstrates that accelerator throughput depends on whether the host tier can restore the correct hybrid state, over the correct rail, early enough to avoid recomputation and queue bubbles. Raw DRAM capacity is not the useful metric.

For CPU inference engineers, the transferable priorities are:

- partition host cache by NUMA and I/O affinity;
- model restore time against recomputation time;
- route using predicted request-ready time;
- transfer only missing restore-point objects;
- scale P/D resources from measured phase demand;
- include host memory, networking, and power in TCO.

The highest-leverage optimization is no longer another isolated attention kernel. It is making the entire host-memory path—from allocation and placement through restore and admission—predictable enough that accelerators never wait on a nominal cache hit.
