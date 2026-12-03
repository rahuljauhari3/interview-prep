# AI inference systems briefing — December 3, 2026

## What changed since yesterday

Yesterday’s briefing covered vLLM’s independently planned KV-cache groups for target and draft models. One important December 1 engineering report was not included: [SGLang’s Amazon Ergo deployment](https://www.sglang.io/blog/amazon-ergo-day0-support).

The model-support headline is promotional. The useful systems results are not:

1. **Pinned CPU memory functions as an effective L2 KV tier for paused agent sessions.** On a 64-session workload, expanding GPU L1 and enabling host-memory L2 raised prefix-cache hits from 52.6% to 98.2% and reduced step latency from 269 seconds to 75.3 seconds.
2. **Hybrid attention is served with two cache pools rather than one model-wide policy.** Global KV grows with context; sliding-window KV is reclaimed immediately after leaving the 512-token window.
3. **Host scheduling overhead remains material even in heavily optimized accelerator deployments.** Graph consolidation removed 819 kernel launches per speculative verification step, and caching a grammar mask reduced reported GPU idle time from 20.2% to 2.4%.
4. **Large vocabularies create a separate scaling problem.** Ergo’s roughly 2.1-billion-parameter LM head is sharded inside attention data-parallel groups to avoid a wider all-gather.

No new CPU-specific research paper announced since the previous briefing appears more consequential. This update therefore analyzes the host-memory, control-plane, and topology lessons in the SGLang report rather than repeating the Ergo model description.

| Development | Importance | CPU relevance | Evidence quality |
|---|---|---:|---|
| Host-memory KV tier for agent sessions | High | Direct | Released implementation; one detailed benchmark |
| Separate global and sliding-window pools | High | Direct architectural relevance | Released implementation |
| Removal of host scheduling stalls | High | Direct | Component-level measurements |
| Data-parallel LM-head sharding | Medium-high | Relevant to large-vocabulary models | Released configuration |
| Vera Rubin versus GB300 headline throughput | Low for this briefing | Low | Vendor-tuned hardware comparison |

## 1. CPU memory becomes a session-capacity tier, not merely an offload fallback

**Importance: High**

SGLang’s HiCache deployment uses pinned host memory as an L2 behind GPU-resident L1. Evicted KV pages spill to CPU memory and return to HBM when a paused session resumes. The implementation reports bit-exact parity for L2-to-L1 reloads and for an L3-to-L2-to-L1 path across BF16 and FP8 KV formats.

The concrete evaluation uses:

- 64 agent sessions;
- eight GB300 GPUs;
- an initial working set of 8.22 million tokens;
- 120 GiB of host-memory L2 per rank, or 480 GiB per four-GPU node.

Expanding L1 and enabling L2 changes:

| Metric | Baseline | Expanded L1 + host L2 |
|---|---:|---:|
| Prefix-cache hit rate | 52.6% | 98.2% |
| Step latency | 269 s | 75.3 s |

That is a 3.57× reduction in step latency for the reported workload.

### Why this matters

Agentic traffic has a different temperature distribution from ordinary continuous batching:

- active sessions read their KV every decode step;
- sessions waiting on tools or users retain substantial state but generate no immediate bandwidth demand;
- resumed sessions need their old context once, after which their active tail becomes hot again.

Treating every retained token as equally hot wastes scarce high-bandwidth memory. Evicting all inactive state and recomputing it wastes prefill capacity. A host tier is attractive because paused-session state is capacity-sensitive but not continuously bandwidth-sensitive.

The relevant placement inequality is:

`reload_time < recompute_time + queueing_penalty`

But that is insufficient on its own. The tier is valuable only when reload traffic does not disrupt active decode:

`reload_bandwidth + active_decode_bandwidth <= sustainable_socket_bandwidth`

For a CPU-centric deployment, both terms consume the same DRAM channels. A GPU deployment moves the hot working set back into HBM; a CPU-only server cannot create that separation unless it uses NUMA nodes, CXL memory, compressed tiers, or local NVMe deliberately.

### Practical EPYC design

A multisocket host should distinguish at least four states:

| State | Preferred placement |
|---|---|
| Active decode KV | Local DRAM on the serving NUMA node |
| Paused-session KV | Remote socket, CXL memory, compressed DRAM, or NVMe depending on resume probability |
| Shared immutable prefix | Replicated or reference-counted near likely consumers |
| Sliding-window tail | Small socket-local ring buffer |

Promotion should occur before the request reaches the decode queue when possible. Tool completion, user activity, or an upstream agent handoff can act as a prefetch signal.

A useful admission and promotion score is:

`priority = resume_probability * recompute_cost - transfer_cost - interference_cost`

This is more useful than LRU alone because a large prefix with high recomputation cost may deserve promotion before a recently paused but cheap session.

### Measurements that matter

For an EPYC prototype, record:

- local and remote DRAM bytes during promotion;
- effective promotion bandwidth under concurrent decode;
- resume latency by cache tier;
- recomputation time for the same prefix;
- page-pinning and registration overhead;
- cache-hit rate weighted by avoided prefill FLOPs;
- tool-wait duration distribution;
- p99 inter-token latency of already-active sessions during promotions;
- capacity lost to fragmentation and duplicate prefixes.

A raw cache-hit rate can mislead. Reusing a 100K-token prefix is more valuable than reusing a short system prompt, and a remote hit may be slower than recomputing a small prefix locally.

### Caveats

- The 3.57× latency reduction combines a larger L1 with host L2; it does not isolate the marginal contribution of host memory.
- The benchmark reports a 64-session step time, not a full latency distribution or cost-normalized goodput.
- GB300-to-host transfer behavior does not directly predict CPU-only, PCIe-only, or CXL performance.
- Pinned memory improves transfer behavior but reduces memory available to the OS and can create operational pressure at large allocations.
- A 98.2% hit rate does not show whether promotions interfere with unrelated active sessions.

**Verdict:** substantive. This is a credible production example of tiering by session temperature, with enough configuration detail to motivate reproduction on CPU and heterogeneous nodes.

## 2. Hybrid attention requires separate lifetime policies

**Importance: High**

Ergo has 48 sliding-window attention layers with a 512-token window and 16 global-attention layers. SGLang maintains two KV pools:

- a full-length pool for global layers;
- a bounded pool for sliding-window layers, whose entries are freed immediately after they leave the window.

With FP8 KV:

- the global layers store about 32 KiB per token;
- a one-million-token session therefore uses about 32 GiB for global KV;
- the sliding-window layers add roughly 48 MiB per sequence regardless of total context length.

This asymmetry is why one allocator policy is structurally wrong. The global pool is a capacity-planning problem. The sliding-window pool is a fixed working-set problem.

SGLang’s Unified Radix Cache spans both pools so shared prompts, tool definitions, and repository context remain reusable across turns. Across 39,553 requests from four DeepSWE runs on eight GB300 GPUs, the reported prefix-cache hit rate was 99.04%–99.08%.

### CPU implications

For CPU inference, the allocator should encode state lifetime explicitly:

```text
global_kv:
  growth: linear_with_context
  eviction_cost: high
  tiering: enabled
  compression: candidate

sliding_window_kv:
  growth: bounded
  eviction: deterministic
  tiering: usually_disabled
  placement: local

recurrent_state:
  growth: fixed_per_request
  eviction_cost: model_specific
  placement: local_or_replicated
```

Deterministic expiry is valuable. Sliding-window pages should bypass a general LRU structure because their death time is known when allocated. This reduces metadata traffic, lock contention, and eviction scans.

For NUMA placement, the bounded pool should remain attached to the threads executing attention. Global pages are better candidates for striped placement or a colder tier because their capacity dominates and each token may touch only a subset depending on the attention pattern.

### What to benchmark

Compare a unified generic allocator with typed pools while holding kernels constant:

- allocator CPU time per token;
- page-table and metadata cache misses;
- lock contention at high concurrency;
- internal fragmentation;
- remote-NUMA reads;
- promotion traffic;
- capacity before request admission fails;
- tail latency during mass session resumption.

**Verdict:** a durable systems principle. State lifetime should be part of the allocation API, not inferred indirectly from model name or layer index.

## 3. Host launch and control overhead can erase kernel gains

**Importance: High for end-to-end efficiency**

The SGLang report attributes major GB300 gains to eliminating host-side stalls and keeping prefill, decode, and speculative verification inside graphs.

Reported component changes include:

- consolidating speculative verification removes **819 kernel launches per step**;
- folding draft full attention into the GQA query group makes that component **3.4× faster** at batch 32 and 135K context;
- caching the strict-thinking grammar mask reduces reported GPU idle time from **20.2% to 2.4%**;
- graphing cached prefill spans reduces their latency by roughly one-third to one-half;
- graph execution lowers a 140K-token needle workload’s latency by 38%.

The precise GPU numbers are hardware-specific, but the lesson is directly applicable to CPU serving: orchestration overhead scales with operators, draft positions, grammar constraints, and parallel groups even when each individual action looks cheap.

### CPU analogue

On CPUs, the equivalent overhead appears as:

- thread-pool wakeups;
- task-graph scheduling;
- allocator calls;
- repeated tensor-view construction;
- barrier entry and exit;
- NUMA-unaware work stealing;
- logits postprocessing and grammar-mask generation;
- excessive small kernel dispatches;
- serialization between sampling and the next decode step.

A fused GEMM improvement will not move end-to-end latency if the execution path repeatedly leaves optimized kernels and returns through Python, RPC, or a global scheduler.

For ZenDNN-style optimization, collect both hardware counters and control-path timing:

| Layer | Measure |
|---|---|
| Kernel | cycles, IPC, vector utilization, cache misses |
| Runtime | dispatch count, task creation, barriers, allocator time |
| Serving | queue delay, batching delay, tokenization, sampling |
| Topology | remote reads, cross-socket wakeups, migrations |
| End-to-end | TTFT, TPOT, p95/p99 latency, goodput |

A useful diagnostic is the fraction of wall time in optimized kernels. If it falls as features such as speculative decoding or constrained generation are enabled, the next optimization target is execution fusion or cached control state, not another microkernel.

### Caveats

- The component gains were measured in a highly tuned Blackwell configuration and may not compose multiplicatively.
- Removing launch overhead on a GPU is not identical to reducing task dispatch on a CPU.
- Grammar-mask caching can increase memory use and requires exact invalidation when schemas or parser states differ.
- CUDA graphs trade flexibility for lower launch overhead; CPU runtimes need a different mechanism, such as compiled execution plans or reusable task graphs.

**Verdict:** substantive engineering evidence. The control path must be profiled as aggressively as the numerical kernels.

## 4. Large vocabularies create a separate distributed bottleneck

**Importance: Medium-high**

Ergo’s vocabulary contains roughly 262K entries. Its LM head is about 2.1 billion parameters, large enough that a conventional cross-group gather becomes expensive. SGLang shards the LM head within each attention data-parallel group using `--enable-dp-lm-head`, avoiding an all-gather across the wider deployment.

This matters because model parallelism is often chosen around attention and MoE experts, while the vocabulary projection and sampling path are treated as secondary. At large vocabulary sizes, that assumption breaks.

### CPU and distributed-serving implications

For CPU inference:

- vocabulary projection may become a material fraction of decode time even when MoE reduces active FFN compute;
- sharding the output matrix can reduce memory footprint per socket but introduces top-k or sampling collectives;
- replicating the head avoids communication but consumes bandwidth and capacity;
- speculative verification multiplies the number of positions projected per step;
- structured decoding adds masking work over the same large vocabulary.

Benchmark the LM head separately across:

- batch size;
- speculative width;
- vocabulary shard count;
- local versus distributed top-k;
- BF16, INT8, and lower-bit weight formats;
- NUMA replication versus partitioning.

The correct topology may differ between prefill, ordinary decode, and speculative verification. A static “same tensor parallelism everywhere” policy can be wasteful.

**Verdict:** not a new algorithm, but an important deployment constraint that is easy to miss when optimizing attention and experts.

## What is incremental or promotional

Treat these claims cautiously:

- Day-zero compatibility is useful operationally but is not evidence of superior serving efficiency.
- Vera Rubin’s headline per-GPU throughput is based on per-concurrency tuned configurations and includes cached input tokens; it should not be compared casually with output-token-only results.
- The reported hardware curves select the best measured configuration at each concurrency.
- Single-stream and aggregate-throughput numbers use different operating points.
- Model accuracy was checked separately from the performance sweep, so it does not validate every optimized configuration.

The host-tier benchmark, cache-pool design, launch-count reduction, and explicit topology choices are the parts worth carrying into other systems.

## Recommended reading order

1. [SGLang and Miles Add Day-0 Support for Amazon Ergo](https://www.sglang.io/blog/amazon-ergo-day0-support) — read the hybrid KV caching, GB300 optimization, and benchmark-methodology sections.
2. [SGLang HiCache documentation](https://docs.sglang.io/advanced_features/hicache.html) — implementation and configuration context for host and storage tiers.
3. [Unified Radix Cache in SGLang](https://www.sglang.io/blog/unified-radix-cache) — background on prefix reuse across hybrid state types.
4. [Yesterday’s vLLM cache-group report](https://vllm.ai/blog/2026-12-01-inferact-redhat-speculative-decoding) — compare vLLM’s independent cache groups with SGLang’s dual-pool and tiered approach.

## Bottom line

The meaningful update is that CPU resources are re-entering high-end inference systems in two distinct roles:

1. **capacity plane:** pinned host memory retains cold agent state and prevents expensive re-prefill;
2. **control plane:** host scheduling, grammar processing, and launch orchestration determine whether accelerators remain busy.

For an EPYC-oriented stack, the highest-value experiment is a temperature-aware session cache with socket-local hot KV, a colder host/CXL/NVMe tier, deterministic sliding-window reclamation, and promotion triggered before session resumption. Evaluate it together with the control path. The real success metric is avoided recomputation without degrading active-session p99 TPOT—not cache-hit rate alone.