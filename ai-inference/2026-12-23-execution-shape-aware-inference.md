# AI inference systems briefing — December 23, 2026

## Executive take

Two substantive developments appeared since the December 22 briefing. Both reinforce the same systems principle: **the execution shape is now part of the model contract**.

1. vLLM demonstrated that exact ReLU² activation sparsity in Amazon Ergo can be converted into lower weight traffic with a gathered down-projection, but only below a workload-dependent crossover point.
2. vLLM's GLM-5.4 integration treats a looped decoder as 106 execution slots backed by only 78 stored layers, giving repeated passes separate attention state while sharing weights and sparse-attention selections.

Neither is a general-purpose CPU breakthrough. The important transferable result is architectural: inference runtimes increasingly need model-aware schedules that select kernels, storage layouts, and state lifetimes from the *actual active work per step*, rather than from static tensor shapes alone.

| Development | Assessment | CPU relevance |
|---|---|---|
| Exact-zero gathered MoE down-projection | **Substantive kernel result; experimental** | High: analogous to skipping weight panels when every routed token has a zero channel |
| Looped decoder represented as shared-weight execution slots | **Substantive runtime design; vendor-reported performance** | High: separates immutable packed weights from per-pass KV/state and avoids duplicate packing |
| GLM-5.4 headline throughput | **Useful deployment datapoint, not portable evidence** | Low: GB300/NVLink-specific and based on an unofficial AgentX run |

## 1. Exact activation zeros can reduce memory traffic—but sparsity must be evaluated per expert and per step

**What changed.** On December 22, vLLM published an implementation study for Amazon Ergo's routed experts. Ergo uses ReLU² between its expert up-projection and down-projection, creating exact zeros rather than approximate small values. In the reported measurements, 84–97% of routed-expert down-projection inputs were zero at batch size 16. The implementation forms the union of nonzero channels across all tokens routed to an expert, packs those activations, and gathers only the matching rows of the down-projection weight matrix.

This is lossless sparsity exploitation: no threshold, pruning, or fine-tuning is required. The relevant sparsity, however, is not the fraction of zeros in one token. It is the fraction of weight rows unused by **every token assigned to the same expert in the current step**:

\[
R_e = \bigcup_{t \in T_e}\{j : x_{t,j} \neq 0\}.
\]

Only rows outside \(R_e\) can be skipped. As the number of routes into one expert grows, the union expands and the benefit declines.

**Measured result.** The prototype reports 1.7–2.1× faster H200 GEMM2 kernels than the default Humming W4A8 path, but only 6–15% end-to-end TPOT improvement across batches 1–64. On two B200 nodes running AgentX, per-user decode improved 7–10% at 4–32 concurrent sessions. The runtime defaults back to dense execution above 64 tokens per step; in a longer random-prompt test, the dense path overtook the sparse path between 96 and 128 concurrent requests.

That gap between microkernel and end-to-end gains is the important result. The gather path adds index construction, activation packing, irregular loads, and output integration. An unfused Blackwell version was actually 10–13% slower end to end; inserting the sparse GEMM2 inside the existing fused MoE runner changed the result to a 1.12–1.30× MoE-stage speedup.

### Why this matters for CPU inference

The CPU analogue is attractive because quantized MoE decode is commonly bandwidth-bound, but it should not be implemented as generic CSR sparsity. The useful unit is a dynamically selected dense submatrix:

- Build one nonzero-channel mask per expert for the current microbatch.
- OR masks across routes to that expert.
- Convert the mask to runs or panel indices matching the packed-weight format.
- Execute a shortened-K dense kernel over gathered panels.
- Dispatch to the dense kernel when gather and packing costs exceed bytes avoided.

For AVX-512 or AMX, the decisive question is panel granularity. Fine-grained row skipping maximizes avoided DRAM traffic but can destroy contiguous loads, prefetch behavior, and tile utilization. Coarser 16/32/64-channel panels reduce metadata and packing overhead but may load mostly-zero panels. This should be modeled as:

\[
T_{sparse} = T_{mask} + T_{pack} + \frac{B_{kept}}{BW_{effective}} + T_{compute} + T_{merge},
\]

and selected only when \(T_{sparse} < T_{dense}\). The predictor can use routes per expert, kept-panel count, ISA, NUMA locality, and whether the packed weights are already resident in LLC.

A particularly useful CPU experiment would compare three representations: individual gathered rows, fixed-size gathered panels, and a dense fallback. Measure not only tokens/s but LLC misses, memory-controller reads, TLB pressure, branch misses, mask-build time, and p99 inter-token latency across realistic expert-load skew. The GPU result suggests that a static batch-size threshold is only a first approximation; the actual crossover depends on the per-expert union of active channels.

**Read first:** [Exploiting Activation Sparsity in Amazon Ergo](https://vllm.ai/blog/2026-12-22-ergo-activation-sparsity), the [vLLM prototype PR](https://github.com/vllm-project/vllm/pull/73735), and the [Humming gathered-K kernel PR](https://github.com/vllm-project/humming/pull/281).

**Caveats.** The vLLM changes remain experimental/draft, the end-to-end tests are limited to Ergo and recent NVIDIA accelerators, and the accuracy evidence is much narrower than a full regression suite. This is a convincing mechanism and a credible prototype, not yet a generally deployable sparse-MoE result.

## 2. Looped models require runtimes to decouple stored layers from execution slots

**What changed.** GLM-5.4, documented by vLLM on December 23, stores 78 decoder layers but executes 106 layer slots per token. Its 28-layer middle block runs twice. The second cycle points at the same weights and reuses the first cycle's sparse-attention top-k selections, while maintaining a separate 128-token sliding-window KV bank.

vLLM represents this by unrolling the model into execution slots at build time. Repeated slots share loaded, quantized, and expert-balanced weights, but each owns the state whose lifetime really differs: attention objects, KV pages, and loop-gate state. That makes the forward path a conventional slot loop rather than embedding special recursion throughout the scheduler.

The later-cycle attention is also split into two logical banks:

- a prefix bank referencing first-cycle KV at the selected 2,048 positions;
- a local 128-token sliding-window bank for the second cycle.

The two attention results are merged in the compact 512-dimensional MLA latent space before the expensive up-projection, preserving one joint softmax while avoiding a duplicate projection. On AMD MI350, a fused dual-bank kernel reportedly reduced per-layer decode time 19.2% at concurrency 16. On Blackwell TP8, a latency-specialized decode path that fuses all-reduce, residual add, RMSNorm, quantization, and the loop update reduced median step time from 12.80 ms to 8.90 ms for one speculative session; the gain narrowed as concurrency increased.

### Why this matters for CPU and heterogeneous deployments

This is a clean runtime abstraction for any architecture with recurrent blocks, shared layers, adaptive depth, or repeated refinement:

```text
stored parameter object  -> packed once, placed once, shared by many slots
execution slot           -> pass identity, state ownership, routing metadata
state bank               -> lifetime, capacity, locality, and eviction policy
```

For CPU inference, duplicating a repeated block's packed weights would waste DRAM capacity and cache warmth. A slot-based graph can map both passes to the same NUMA-local packed-weight object while allocating pass-specific KV arenas. It also allows first-pass and second-pass slots to use different kernels: the first may build an index or full-context state; the second can consume reused indices plus a bounded local window.

The NUMA placement implication is subtle. Weight affinity should follow the shared parameter object, while KV affinity should follow the execution slot and request. Treating the loop as duplicated layers may place identical weights on multiple sockets unnecessarily; treating it as one recurrent node may obscure independent state lifetimes and create synchronization. Slots with shared immutable weights avoid both mistakes.

For a production CPU backend, I would add two runtime concepts:

1. **Parameter aliasing with one packing cache key.** The cache key should be the underlying parameter identity plus quantization/ISA layout, not the execution-slot number.
2. **Explicit state-bank descriptors.** Each slot declares full-context, selected-prefix, sliding-window, or transient state, enabling different allocators and NUMA policies.

The benchmark to run is not simply looped versus unlooped throughput. Compare duplicated-layer and aliased-slot implementations at equal numerics, tracking startup/packing time, resident DRAM, LLC reuse, remote-NUMA traffic, KV bytes per request, and p99 decode latency. This will show whether parameter sharing converts into real locality or merely adds pointer indirection.

**Read first:** [GLM-5.4 on vLLM: Day-0 Support for Large Looped Model](https://vllm.ai/blog/2026-12-23-glm54-day0) and its linked [deployment recipe](https://recipes.vllm.ai/).

**Caveats.** The architecture and integration details are substantive, but the performance numbers are publisher-run on GB300 NVL72 and described as unofficial AgentX results. The reported acceptance lengths for speculative decoding were measured separately on SPEED-Bench rather than the replayed AgentX traffic. Treat the design as portable; do not treat the headline 65.6K tokens/s/GPU or 465 tokens/s/user as portable.

## Practical priority for this week

The highest-value prototype for a CPU inference stack is a **shape-aware MoE dispatch layer** that chooses dense versus gathered-panel GEMM from the per-expert active-channel union, while keeping weight packing immutable and NUMA-local. The same metadata discipline will support looped-model execution slots later: immutable parameter objects, dynamic execution descriptors, and explicitly owned state banks.

The broader lesson from both developments is that static model graphs are becoming insufficient. Efficient runtimes need to expose dynamic work shape—routes, active channels, repeated passes, and state banks—to scheduling and kernel selection without letting model-specific logic leak through the entire serving stack.
