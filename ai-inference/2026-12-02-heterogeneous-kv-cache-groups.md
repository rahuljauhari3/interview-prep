# AI inference systems briefing — December 2, 2026

## What changed since yesterday

Two December 1 engineering releases add an important layer beneath yesterday’s discussion of adaptive speculative decoding:

1. **vLLM now plans target-model and draft-model KV caches independently.** A speculator no longer needs to copy the target model’s attention architecture or inherit its cache block geometry.
2. **Amazon Ergo provides a demanding production case for selective KV precision, private draft-cache pools, adaptive verification, and session-affine routing.** The useful contribution is the serving design, not the day-zero model-support headline.

No new CPU-specific paper published since the previous briefing appears comparably consequential. Today’s update is therefore focused on these two developments rather than padding the briefing with weaker incremental releases.

| Development | Importance | CPU relevance | Evidence quality |
|---|---|---:|---|
| Heterogeneous KV-cache groups in vLLM | High | High architectural relevance | Released implementation and reproducible commands |
| Amazon Ergo serving design | High for MoE and long context | Medium-high conceptually | Vendor measurements; detailed configuration |
| DSpark/DFlash2 checkpoints | Medium-high | Medium | Open checkpoints and multi-workload benchmarks |
| Day-zero model compatibility itself | Low | Low | Primarily a product-support claim |

## 1. KV-cache planning becomes an explicit per-group policy

**Importance: High**

The most substantive item in [vLLM’s Kimi K3.1 Pro and Muse Spark Open speculative-decoding writeup](https://vllm.ai/blog/2026-12-01-inferact-redhat-speculative-decoding) is not the new draft checkpoints. It is the cache-management redesign needed to serve them.

Previously, vLLM planned the target and draft caches too much like one homogeneous object:

- layers in a group shared a block table;
- pages were constrained by common geometry;
- a heuristic based on the smallest compatible layer set influenced cache sizing;
- the draft model’s attention structure could therefore be forced to resemble the target’s.

That coupling is increasingly untenable for hybrid models. Kimi K3.1 Pro mixes 69 KDA linear-attention layers with 24 MLA layers, while its DSpark draft uses five grouped-query-attention layers with a 2,048-token sliding window. These three state types have different growth behavior, head geometry, and useful retention horizons.

The redesigned planner gives each KV-cache group its own:

- allocation policy;
- block size;
- layer membership;
- kernel page geometry;
- retention rule;
- validation step.

The target keeps four groups, while the sliding-window draft receives a fifth independent group. The draft cache no longer grows with the target context and no longer constrains the target’s page size.

### Reported effect

Relative to the earlier MLA-based preview draft, the same prefill/decode deployment can hold:

- **15% more KV-cache tokens on prefill workers**;
- **19% more KV-cache tokens on decode workers**.

vLLM’s NIXL connector can also transfer the draft group with the target state during prefill/decode disaggregation, including cases where the target and draft use different attention types and block sizes.

### Why this matters for CPU inference

This is directly transferable to CPU and heterogeneous inference. A single uniform page geometry is convenient for the allocator but often wrong for the model.

A CPU runtime should treat state as a set of typed pools:

| State group | Likely policy |
|---|---|
| Global-attention KV | Large capacity, compression or lower precision, NUMA-local placement |
| Sliding-window KV | Ring allocation with bounded residency |
| Linear/recurrent state | Fixed per-request allocation |
| Draft-model KV | Private pool sized by speculative horizon |
| Shared prefix pages | Read-mostly, reference-counted, routing-visible |
| Replay/verification workspace | Short-lived scratch local to the execution threads |

The key optimization target becomes **bytes retained per useful future token**, not simply aggregate cache hit rate.

On a multisocket EPYC system, independent groups should also carry placement constraints. A bounded draft window may fit entirely in a CCD- or socket-local pool, while long-lived global KV is distributed or compressed. Keeping those allocations separate prevents a large global-cache policy from pushing latency-sensitive draft state into remote memory.

A practical allocator interface would expose:

```text
group = {
  state_type,
  block_bytes,
  retention_horizon,
  precision,
  numa_policy,
  transfer_policy,
  eviction_cost
}
```

The scheduler can then compare recomputation, local retrieval, remote retrieval, and transfer costs per group rather than treating every cache page as interchangeable.

### What to measure on CPU

For ZenDNN- or llama.cpp-style backends, the useful experiment is a heterogeneous-cache A/B test:

- one uniform block allocator versus per-state-type pools;
- local and remote DRAM reads per generated token;
- fragmentation and unusable reserved capacity;
- prefix-cache hit rate by group;
- draft acceptance and verification cost;
- p50/p99 TTFT and inter-token latency;
- capacity before admission control begins;
- cost of moving each group between prefill and decode instances.

The expected gain is unlikely to come from a faster attention kernel. It should appear as higher effective capacity, fewer remote accesses, and a later admission-control cliff.

### Caveats

- The reported 15% and 19% capacity gains compare against a specific earlier draft architecture, not against all non-speculative deployments.
- The implementation is currently demonstrated on GPU-oriented vLLM and NIXL paths.
- More independently sized pools can increase allocator complexity and internal fragmentation if the grouping policy is poor.
- Cross-worker transfer now needs metadata compatibility per group, making failure recovery and version skew more complicated.

**Verdict:** a genuinely important serving abstraction. KV-cache policy is moving from one model-wide setting to a typed, pluggable plan.

## 2. Amazon Ergo combines selective precision, private draft state, and load-aware verification

**Importance: High as a systems case study**

The [Amazon Ergo vLLM engineering report](https://vllm.ai/blog/2026-12-01-amazon-ergo) describes a 1.1-trillion-parameter sparse MoE with roughly 55 billion active parameters per token and a one-million-token context window.

The architecture itself is unusual:

- 63 MoE layers with 256 routed experts, top-8 routing, and one shared expert;
- three sliding-window attention layers for every global-attention layer;
- only 16 layers retain full-context KV;
- a native five-layer DSpark speculator;
- MXFP4 or MXFP8 routed experts, while attention and shared experts remain BF16.

The inference-relevant design is the selective treatment of different state:

1. only the 16 global target layers and five draft layers use FP8 KV;
2. the 48 target sliding-window layers remain BF16 because their cache is naturally bounded;
3. the DSpark state receives a private sliding-window pool;
4. adaptive verification removes low-value speculative positions when the verifier becomes compute-bound;
5. sticky session routing preserves multi-turn prefix locality across data-parallel ranks.

### Reported results

On eight B300 GPUs:

| Mode | Concurrency | Result |
|---|---:|---:|
| No speculation | 1 | 101.4 tok/s/user |
| Fixed DSpark K=8 | 1 | 300.9 tok/s/user |
| Adaptive DSpark | 1 | 301.9 tok/s/user |
| No speculation | 256 | 7,600 tok/s aggregate |
| Fixed DSpark K=8 | 256 | 12,590 tok/s aggregate |
| Adaptive DSpark | 256 | 14,368 tok/s aggregate |

At concurrency 256, adaptive verification improves aggregate throughput by 1.89× over non-speculative serving and by 14.1% over fixed K=8. Selective FP8 caching plus the private draft pool expands reported KV capacity by 1.91× while preserving the evaluated BF16 accuracy.

The H200 deployment also reports roughly 98% prefix-cache hit rates for agentic workloads when `sticky_least_loaded` routing pins a multi-turn session to one data-parallel rank.

### Practical CPU implications

The transferable lesson is to optimize cache precision and retention **per state group**, not globally.

For CPU inference:

- quantize long-lived global KV only where bandwidth and capacity dominate;
- keep small sliding windows at a precision that minimizes conversion overhead;
- give the draft model a bounded private pool so it cannot distort target allocation;
- choose speculative depth from measured marginal verification cost;
- route sessions using locality plus load, rather than pure least-loaded routing.

The routing tradeoff is especially important. Pure locality can overload one socket or instance; pure load balancing destroys prefix reuse. A better score is:

`route_cost = queue_delay + transfer_cost + recompute_cost - locality_credit`

Each term should be estimated from the current request’s state groups. For example, a remote instance with no global-prefix state may still win if the local queue is long and the missing sliding-window state is cheap to rebuild.

For EPYC deployments with multiple vLLM-CPU or llama.cpp instances behind a proxy, record:

- session-affinity hit rate;
- queue delay introduced by affinity;
- bytes of reusable prefix state;
- state transfer or recomputation cost;
- NUMA location of reusable pages;
- p99 latency under skewed multi-turn traffic.

### What is promotional versus substantive

Substantive:

- selective KV precision by attention type;
- independent draft-cache allocation;
- adaptive verification at high concurrency;
- session-affine routing for prefix reuse;
- published commands, model formats, hardware layouts, and throughput points.

Treat cautiously:

- “day-zero” support as a performance claim;
- accuracy parity outside the reported evaluations;
- portability of B300 and H200 results to other accelerators;
- the implication that the same topology is optimal across agentic workloads.

**Verdict:** the serving composition is technically meaningful. The headline model scale is less important than the decision to make precision, allocation, speculation, and routing state-aware.

## 3. DSpark and DFlash2: draft architecture can now diverge from the target

**Importance: Medium-high**

The same [vLLM/Red Hat writeup](https://vllm.ai/blog/2026-12-01-inferact-redhat-speculative-decoding) releases two draft-model families:

- **DSpark** uses a parallel drafting backbone, a Markov head for dependencies among proposed tokens, and a confidence head for acceptance likelihood.
- **DFlash2** adds local dynamic convolutions and a candidate selector.

Kimi K3.1 Pro’s DSpark draft proposes seven tokens per call and reports acceptance lengths of 5.566 on GSM8K and 4.16 on SPEED-Bench coding. Muse Spark Open’s DFlash2 reports pooled acceptance length of 5.45 on MRCR inputs from roughly 132K to 1.04M tokens.

The important systems change is that the draft can use a compact attention architecture selected for drafting cost instead of mirroring the target. This expands the design space beyond “small copy of the target.”

For CPU drafting, this suggests intentionally asymmetric execution:

- a narrow, quantized CPU draft with bounded attention;
- a GPU or larger CPU verifier with global or hybrid attention;
- independent cache formats and retention windows;
- a confidence model that caps speculative depth before verification becomes expensive.

However, acceptance length remains insufficient as a selection metric. The deployment must measure:

`useful_speedup = accepted_tokens / (draft_time + verification_time + cache_overhead)`

The published Muse sweep is directionally stronger than a single acceptance benchmark because it covers ten datasets and concurrency from 1 to 32. Even so, its largest 3.53× improvement is a best observed point from single-trial measurements, not a universal expectation.

**Verdict:** useful open artifacts and a better architectural separation, but the cache-planning work is the more durable advance.

## Recommended reading order

1. [Speculative decoding for Kimi K3.1 Pro and Muse Spark Open](https://vllm.ai/blog/2026-12-01-inferact-redhat-speculative-decoding) — focus on the KV-cache group redesign and NIXL transfer path.
2. [Amazon Ergo day-zero serving report](https://vllm.ai/blog/2026-12-01-amazon-ergo) — read the selective-KV, private draft-pool, adaptive-verification, and routing sections.
3. [vLLM KV-cache documentation](https://docs.vllm.ai/en/stable/design/kv_cache_manager/) — useful implementation context for block tables and cache management.
4. [Speculators repository](https://github.com/redhat-et/ai-speculators) — code and training/evaluation context for the released draft models.

## Bottom line

The meaningful change since the previous briefing is that speculative serving is becoming **state-architecture-aware**.

The target, draft, global attention, sliding-window attention, and recurrent layers no longer need to share one cache geometry or precision policy. This matters for CPU inference because NUMA placement, quantization, retention, and transfer cost differ even more sharply across host-memory tiers.

The highest-value prototype for an EPYC serving stack is now a typed cache allocator with independent pools for global KV, bounded-window KV, recurrent state, draft KV, and replay workspace. Couple it with a locality-aware router and adaptive speculative depth. Measure the result through effective admitted concurrency and p99 latency—not allocator utilization or acceptance length alone.