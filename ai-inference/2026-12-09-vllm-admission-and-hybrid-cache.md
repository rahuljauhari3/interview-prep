# AI inference systems briefing — December 9, 2026

## Executive delta

The main change since yesterday’s cache-resident EPYC briefing is the December 8 release of **[vLLM 0.35.0](https://github.com/vllm-project/vllm/releases/tag/v0.35.0)**.

This is a large integration release—1,709 commits from 571 contributors—so most of the changelog is model enablement and hardware-specific kernel work. The two changes with broad systems significance are narrower:

1. **Queue admission control is now explicit.** Operators can cap both queued requests and queued tokens rather than allowing unbounded work to accumulate ahead of the engine.
2. **Hybrid/Mamba prefix caching is becoming state-aware.** Internal recurrent-state checkpoints can be retained during prefill, avoiding replay from the beginning of a cached prefix.

The release reports a **9%–25% TTFT improvement** from internal Mamba prefill checkpoints. It also adds `--max-num-queued-reqs` and `--max-num-queued-tokens`, deterministic prefix-cache hashing, and a configurable checkpoint-retention interval. genui{"citation":{"ref":"turn416358767view2"}} genui{"citation":{"ref":"turn416358767view3"}}

| Change | Importance | CPU relevance | Assessment |
|---|---|---:|---|
| Request/token admission limits | High operationally | Direct | Small API change with large tail-latency implications |
| Internal Mamba prefill checkpoints | High for hybrid models | Indirect but portable | Substantive state-management change |
| Deterministic prefix-cache hashing | Medium | Direct | Reliability improvement for distributed caches |
| CPU wheels and image | Low as an advance | Direct | Packaging, not a performance result |
| Hardware-specific kernel claims | Medium within named platforms | Indirect | Do not generalize beyond reported configurations |

## 1. Token-based admission control is more useful than request-count limits

**Importance: High for production serving**

A request count is a poor proxy for queued work. Ten 1,000-token prompts and ten 100,000-token prompts present radically different demands for:

- prefill FLOPs;
- activation workspace;
- KV or recurrent-state allocation;
- scheduler occupancy;
- time before the request becomes decode-ready.

The new `--max-num-queued-tokens` limit lets the frontend reject or shed load using a quantity more closely related to required work. `--max-num-queued-reqs` remains useful as a guard against control-plane overhead and large numbers of small requests.

The practical queue constraint is:

```text
admit(request) only if
queued_requests + 1 <= request_limit
and
queued_prompt_tokens + request_prompt_tokens <= token_limit
```

This is still only a coarse approximation. For hybrid models, equal token counts can imply different memory and execution costs depending on:

- cached-prefix coverage;
- attention versus recurrent layers;
- multimodal embeddings;
- speculative-decoding configuration;
- requested output length;
- tenant priority and SLO.

### Recommended extension

For a mature serving stack, replace raw token accounting with weighted work units:

```text
estimated_work =
    uncached_prefill_tokens * prefill_cost
  + expected_decode_tokens * decode_cost
  + state_bytes * memory_pressure_cost
```

On CPU clusters, calibrate `prefill_cost` and `decode_cost` per NUMA topology and active batch range. A token processed through remote DRAM or across sockets is not equivalent to one served from local memory.

### Why this matters for EPYC inference

An overloaded CPU server often degrades gradually rather than failing immediately:

- continuous batching grows;
- LLC reuse deteriorates;
- remote-NUMA traffic rises;
- decode slices become less regular;
- p99 inter-token latency expands;
- queued work consumes memory needed by active sequences.

Admission control can preserve a stable operating point before the runtime enters that collapse regime. The right target is not maximum queue depth; it is the largest admitted workload that keeps local-memory traffic, TPOT and queueing delay inside the SLO envelope.

**Verdict:** this is one of the most practically important changes in the release, even though it is only two flags.

## 2. Mamba prefix caching requires checkpoints, not just cached pages

**Importance: High for hybrid-model serving**

Transformer prefix caching stores reusable KV blocks. A recurrent or state-space layer behaves differently: its current state summarizes all preceding tokens. If a cached prefix ends at token `N`, resuming efficiently requires the recurrent state at or near `N`, not merely the input tokens.

Without internal checkpoints, a cache hit may still require replaying the recurrent layers from the start of the prefix. That reduces the value of prefix reuse, especially for long shared system prompts and agent histories.

vLLM 0.35.0 adds internal prefill checkpoints and exposes `prefix_cache_retention_interval`. The release reports 9%–25% better TTFT from this work, while noting that hybrid models using EAGLE or MTP may need denser retention restored automatically. genui{"citation":{"ref":"turn416358767view3"}}

### The systems trade-off

Let:

- `S` be recurrent-state bytes per checkpoint;
- `L` be cached-prefix length;
- `I` be the checkpoint interval.

Then retained checkpoint memory is approximately:

```text
checkpoint_bytes ≈ S * ceil(L / I)
```

A smaller interval:

- consumes more cache memory;
- reduces replay after a prefix match;
- can improve TTFT;
- may lower total prefix-cache capacity.

A larger interval does the opposite.

The optimum therefore depends on prefix-length and reuse-distance distributions, not just model architecture.

### CPU-specific interpretation

For CPU and heterogeneous deployments, place recurrent checkpoints according to the compute that resumes from them:

- local DRAM if CPU layers consume the state;
- pinned host memory if it must be transferred to an accelerator;
- socket-local allocation when recurrent layers are partitioned by NUMA node;
- a slower tier only when transfer plus replay is cheaper than retaining the state locally.

Measure:

- checkpoint bytes per cached token;
- replayed tokens per prefix hit;
- TTFT saved per retained MiB;
- local versus remote checkpoint reads;
- eviction pressure on transformer KV blocks;
- recomputation time after partial-prefix matches.

**Verdict:** this is a real architectural development. Hybrid-model cache managers must treat recurrent checkpoints and attention KV as different state classes with different retention economics.

## 3. Deterministic cache identity removes a distributed-serving footgun

**Importance: Medium**

The release makes the `NONE_HASH` prefix-cache hash deterministic by default. Distributed KV-cache deployments no longer need to coordinate `PYTHONHASHSEED` merely to ensure that identical prefixes receive identical identities. genui{"citation":{"ref":"turn416358767view2"}}

This is not a performance breakthrough, but it prevents a particularly expensive failure mode:

- workers disagree about cache identity;
- expected remote hits become misses;
- prefill is recomputed;
- hit-rate dashboards appear inexplicably low;
- performance varies across restarts.

For multi-instance CPU serving behind a router, stable prefix identity is a prerequisite for cache-aware routing. It should still be combined with:

- model and tokenizer version in the cache key;
- adapter identity;
- prompt-template version;
- KV precision and layout;
- attention backend compatibility;
- tenant isolation boundaries.

## 4. What is relevant—but not a general breakthrough

### CPU packaging

The release publishes CPU images and wheels for x86-64, Arm64 and macOS. This lowers deployment friction but does not establish a CPU throughput improvement. genui{"citation":{"ref":"turn416358767view1"}}

Do not infer better EPYC performance from artifact availability. Validate:

- ISA dispatch;
- BLAS and allocator selection;
- OpenMP/thread-pool behavior;
- NUMA placement;
- quantization backend coverage;
- model-specific fallbacks.

### Accelerator-specific speedups

The broader release includes specialized kernels and execution paths for NVIDIA Blackwell/Hopper and AMD MI355X, including P/D disaggregation and sparse-attention work for new large hybrid models. These developments matter for heterogeneous fleet operators, but their headline gains are tied to named models, precisions and accelerator topologies. genui{"citation":{"ref":"turn416358767view4"}}

Treat them as evidence of increasing specialization, not portable speedups.

### Release scale

“1,709 commits” is evidence of engineering activity, not performance. Large release volume also increases regression surface. Before production rollout, run workload-level comparisons rather than relying on isolated PR benchmarks.

## 5. Suggested validation plan

For a ZenDNN/vLLM-style CPU deployment, test 0.35.0 against the current production version with three workload classes:

| Workload | Key variable | Primary metric |
|---|---|---|
| Short interactive prompts | Request concurrency | p99 TPOT and rejection rate |
| Long shared prefixes | Cache hit length | TTFT and DRAM bytes/request |
| Hybrid/Mamba model | Checkpoint interval | TTFT saved per GiB of cache |

Instrument:

- queued requests and queued tokens;
- admitted and rejected work by tenant;
- queueing delay separate from execution time;
- prefix-cache hit length, not only hit count;
- recurrent-checkpoint occupancy;
- replayed prefill tokens after cache hits;
- KV/checkpoint evictions;
- NUMA-local and remote reads;
- tokens/s per socket;
- p50/p95/p99 TTFT and TPOT.

The most useful experiment is a controlled overload sweep. Increase offered load until the system violates its SLO, then compare:

1. no admission limit;
2. request-count limit only;
3. request and token limits;
4. weighted admission based on uncached tokens and expected state bytes.

This will show whether the new controls merely reject earlier or actually preserve more completed goodput under the latency target.

## Recommended reading

1. [vLLM 0.35.0 release notes](https://github.com/vllm-project/vllm/releases/tag/v0.35.0) — read the prefix-caching, scheduling, CPU and serving sections first.
2. [Queue admission-control change #49445](https://github.com/vllm-project/vllm/pull/49445) — useful for understanding enforcement semantics and metrics.
3. [Mamba internal prefill checkpoints #52789](https://github.com/vllm-project/vllm/pull/52789) — the most substantive cache-management change in this update.
4. [Cache-Resident LLM Inference in GB-Scale Last-Level Caches](https://arxiv.org/abs/2606.25353) — yesterday’s CPU-focused item; use it to connect admission limits with LLC residency and pipeline pressure.
5. [NUMA-Torch](https://arxiv.org/abs/2611.07105) — complementary compiler-driven placement work for multi-socket CPU prefill.

## Bottom line

The important change is not another kernel speedup. It is that serving control is moving closer to the actual units of cost:

- tokens rather than request counts;
- recurrent checkpoints rather than generic “prefix cache” entries;
- deterministic cache identity rather than process-local defaults.

For an experienced CPU-inference engineer, the highest-value follow-up is to combine token-based admission with NUMA-aware memory-pressure signals. Reject or reroute work before queued prompts force active weights, KV blocks or recurrent checkpoints out of their intended locality domain.

The next step beyond vLLM’s coarse controls is a cost-aware admission controller using uncached prefill tokens, expected output length, state bytes, socket-local capacity and current bandwidth pressure. That is likely to preserve more useful goodput than either unrestricted queuing or a fixed request-count cap.
