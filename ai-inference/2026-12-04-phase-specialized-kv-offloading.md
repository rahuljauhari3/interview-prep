# AI inference systems briefing — December 4, 2026

## Executive delta

Yesterday’s briefing covered host DRAM as a cold tier for paused agent sessions. A closely related but architecturally distinct paper deserves separate attention:

**[FlashOffloading: Low-Latency KV Cache Offloading for Long-Context LLM Serving](https://arxiv.org/abs/2611.07542)** makes host DRAM the authoritative KV store for **active** requests during both prefill and decode. It does not merely spill inactive sessions.

Its central insight is that prefill and decode require different offload mechanisms:

- **Prefill:** move whole layers through a bounded set of rotating device buffers, hiding transfers behind layer computation.
- **Decode:** keep a hot subset in device memory, retrieve only the model-selected sparse entries, fuse cache lookup into top-k selection, and overlap remaining transfers inside attention.

On an Ascend 910C prefill/decode-disaggregated deployment serving GLM-5.2 with MTP3 speculative decoding, the authors report up to:

- **1.38× prefill throughput**;
- **1.91× decode throughput** under a 30 ms TPOT constraint;
- **1.68× decode throughput at 64K context**;
- support for 512K- and 1M-token sequences that do not fit in the baseline device-memory budget;
- up to **98% overlap of miss-loading time**.

| Development | Importance | CPU relevance | Maturity |
|---|---|---:|---|
| Phase-specialized full KV offload | High | Direct architectural relevance | Open implementation in vLLM-Ascend |
| Bounded four-buffer prefill pipeline | High | High for CPU–accelerator systems | Evaluated end to end |
| Exact sparse decode retrieval | High for native sparse attention | Medium-high | Model-dependent |
| “Less HBM is enough” hardware conclusion | Speculative | Medium | Not established across workloads |

## 1. Full offload is different from a cold session cache

**Importance: High**

A cold-session cache stores inactive state outside device memory and reloads it when a request resumes. FlashOffloading goes further:

- host DRAM holds the authoritative KV representation;
- active prefill does not retain the complete history in device memory;
- active decode retains only a hot working set plus the indexer state;
- correctness is preserved because retrieval follows the model’s native sparse-attention selection.

This distinction matters because a paused-session tier solves capacity between turns, while FlashOffloading attacks the device-memory footprint **during** execution.

For GLM-5.2, the paper estimates approximately 95.23 KiB of KV and index state per token in BF16. That corresponds to roughly:

| Context | Approximate full KV footprint per request |
|---:|---:|
| 64K tokens | 6.09 GiB |
| 512K tokens | 48.76 GiB |
| 1M tokens | 97.52 GiB |

The reported production configurations leave only about 20.12 GiB of KV budget per prefill rank and 29 GiB per decode rank after weights, activations, and runtime reservations. A one-million-token request therefore cannot be admitted even at batch size one without changing placement.

### Why higher capacity often fails to produce higher throughput

Naive offload increases feasible batch size but also increases TPOT:

`throughput = batch_size / TPOT`

If cache management and transfers raise TPOT faster than capacity raises batch size, nominally higher concurrency produces no useful throughput gain.

FlashOffloading therefore treats the optimization target as **goodput under a TPOT constraint**, not maximum admitted batch size. That is the correct framing for production CPU and heterogeneous serving as well.

A CPU offload design should be rejected if it makes more requests fit but pushes p99 TPOT beyond the service objective.

## 2. Prefill needs a bounded layerwise pipeline

**Importance: High**

Prefill has large, coarse memory accesses and substantial per-layer computation. FlashOffloading exploits that structure with four device-side layer buffers:

- the first layer remains resident;
- three buffers rotate across later layers;
- loads, current-layer computation, and completed-layer writeback are pipelined;
- the complete historical cache remains in host DRAM.

The overlap condition is approximately:

`H2D_time + synchronization_time <= independent_compute_window`

If the copy path serializes host-to-device and device-to-host movement, writeback time must also fit inside the window.

This is a more useful model than asking whether peak PCIe or interconnect bandwidth exceeds the average KV rate. Transfers are hidden only when they arrive before the consuming layer and buffer reuse does not overwrite state still being read or written.

### CPU and EPYC implications

For a GPU or accelerator attached to an EPYC host, the relevant topology is not “host memory” as one uniform tier. A production implementation should place buffers according to the accelerator’s PCIe root complex and NUMA locality:

```text
accelerator rank
    -> local PCIe root
    -> local NUMA node
    -> pinned host KV arena
    -> transfer workers pinned to local cores
```

Remote-socket host pages can cut effective transfer bandwidth and add interconnect traffic that is invisible in a device-only profile.

The prefill pipeline should therefore measure:

- achieved H2D and D2H bandwidth per accelerator;
- local versus remote host-page placement;
- transfer completion jitter;
- copy-engine contention;
- buffer-wait time;
- layer compute window;
- page-registration and pinning overhead;
- total memory-channel bandwidth consumed by concurrent ranks.

For CPU-only inference, the same pattern becomes a cache-to-DRAM or local-to-remote-NUMA software pipeline. The benefit is less obvious because compute and state movement share the same memory hierarchy. It is viable only if data staging improves locality enough to offset the extra copy.

### Practical decision rule

For each layer:

`exposed_transfer = max(0, transfer_time + sync_time - compute_window)`

Sum exposed transfer across layers rather than using total bytes divided by theoretical bandwidth. This identifies which layers actually stall the pipeline and whether an additional buffer or different placement is worthwhile.

**Verdict:** the bounded-buffer design is substantive and transferable. The four-buffer count is configuration-specific; the overlap model is the durable contribution.

## 3. Decode offload becomes practical only with native sparse attention

**Importance: High, but model-dependent**

Decode is harder than prefill because:

- each step has little independent computation;
- selected entries are known only after the attention indexer runs;
- misses are fine-grained, approximately kilobyte-scale;
- attention cannot begin until required entries arrive.

FlashOffloading relies on GLM-5.2’s native sparse attention. A lightweight indexer chooses the top 2,048 historical positions required for exact attention. The full KV history remains in host DRAM, while device memory holds:

- the full indexer state;
- a larger hot KV cache;
- exact selected entries needed for the current step.

This preserves model-defined attention rather than approximating it with a separate retrieval heuristic.

The design introduces three notable mechanisms:

1. **Reverse sparse index:** maps historical token positions to hot-cache slots.
2. **Fused miss lookup:** checks cache residency during top-k selection, avoiding a separate lookup pass.
3. **CopySFA-style overlap:** fine-grained miss transfers are overlapped inside sparse attention rather than serialized entirely before it.

The paper reports cache-management overhead in the hundreds of microseconds and up to 98% overlap of miss-loading time.

### Why cache size and lookup cost must be decoupled

A larger hot cache lowers the miss rate, but conventional metadata lookup often becomes more expensive as the cache grows. If cache-management latency scales with cache capacity, the design trades transfer time for lookup time.

The reverse index makes residency lookup depend primarily on selected positions rather than scanning the hot cache. This is a general principle for CPU caches as well:

> Capacity metadata should not sit on the token-critical path in proportion to total cache size.

For an EPYC implementation, the reverse map should be partitioned or replicated by NUMA node. A single shared metadata structure can turn a bandwidth optimization into a cache-coherence bottleneck.

### Limits of transferability

This exact design depends on native sparse attention. Dense attention needs every historical KV entry, so a small hot cache cannot preserve exact computation.

For dense models, the options remain less attractive:

- stream the full history every step;
- execute attention near host memory;
- compress or quantize KV;
- use approximate sparsity;
- recompute selected state;
- adopt a model architecture with bounded, recurrent, or native sparse state.

**Verdict:** highly substantive for DSA-style models, but it should not be generalized to dense attention without changing either computation placement or model semantics.

## 4. Prefill and decode should not share one offload policy

**Importance: High**

The paper’s strongest systems argument is that one cache policy cannot efficiently serve both phases.

| Property | Prefill | Decode |
|---|---|---|
| Access granularity | Coarse, layerwise | Fine, selected positions |
| Compute window | Large | Small |
| Transfer strategy | Pipeline whole-layer buffers | Load exact misses |
| Useful device residency | Small rotating buffer pool | Hot token cache |
| Primary risk | Late preload or unsafe buffer reuse | Lookup overhead and serialized misses |
| Optimization target | Chunk throughput and TTFT | TPOT-constrained goodput |

This should influence serving APIs. “KV offload enabled” is too coarse a configuration flag. A runtime needs phase-specific controls for:

- buffer count;
- pinned-memory allocation;
- cache-slot budget;
- eviction policy;
- sparse-index placement;
- transfer concurrency;
- prefetch distance;
- speculative width;
- SLO guardrails.

For CPU inference, add NUMA policy and memory-tier policy to that list.

### Interaction with speculative decoding

FlashOffloading evaluates MTP3 speculative decoding. Speculation changes both sides of the tradeoff:

- verification advances multiple tokens per target step;
- each step may request more KV-related work;
- accepted-token count changes effective throughput;
- larger verification batches can create more compute with which to overlap transfers.

The correct objective is:

`goodput = accepted_output_tokens / wall_time`

not target forward passes per second or raw cache-transfer bandwidth.

A CPU implementation should sweep speculative width jointly with hot-cache size. Optimizing them independently can choose a draft width whose verification traffic overwhelms the transfer pipeline.

## 5. What the evaluation establishes—and what it does not

### Substantive evidence

- The design is integrated into an [open vLLM-Ascend release](https://github.com/vllm-project/vllm-ascend/tree/releases/v0.30.0).
- It is evaluated end to end on prefill/decode-disaggregated Ascend 910C deployments.
- Results are reported under a 30 ms TPOT constraint rather than capacity alone.
- The system preserves the native sparse-attention selection set.
- The paper separately explains buffer scheduling, cache lookup, eviction, and transfer overlap.

### Important caveats

- Evaluation centers on GLM-5.2, Ascend 910C, and native sparse attention.
- The reported maximum 1.38× and 1.91× gains are configuration-specific upper points.
- Host DRAM capacity, bandwidth, pinning limits, and NUMA placement are not portable across platforms.
- Full host authority increases dependence on the host and interconnect; failures or stalls there now affect active requests.
- Speculative decoding, sparse selection, and offload are co-tuned, making isolated attribution harder.
- The paper argues that future accelerators may ship with less HBM, but one workload and platform do not establish that hardware conclusion.
- Dense, full-attention models do not inherit the decode result directly.

## Recommended reading

1. [FlashOffloading paper](https://arxiv.org/abs/2611.07542) — read Sections 2.2–2.3 for the phase distinction, then the prefill and decode designs.
2. [vLLM-Ascend implementation](https://github.com/vllm-project/vllm-ascend/tree/releases/v0.30.0) — verify configuration and integration details.
3. [FlashOffloading RFC: layerwise and sparse KV offload](https://github.com/vllm-project/vllm/issues/48203) — useful engineering context behind the integration.
4. [SGLang’s host-tier Ergo report](https://www.sglang.io/blog/amazon-ergo-day0-support) — compare active full offload with cold-session HiCache tiering.
5. [ScoutAttention](https://arxiv.org/abs/2603.27138) — complementary CPU-side precomputation for KV offload.

## Friday synthesis

This week’s strongest inference-systems theme is not another kernel or quantization format. It is that **KV state is becoming an explicitly managed distributed object**:

- vLLM introduced independently planned cache groups for target and draft state.
- SGLang demonstrated typed pools plus a pinned-host tier for paused sessions.
- FlashOffloading makes host DRAM authoritative for active prefill and sparse decode.
- Adaptive speculative verification ties compute decisions to live serving cost.

For an engineer working on EPYC inference, the next high-value prototype is a phase-aware, NUMA-aware KV manager with:

- layerwise rotating buffers for accelerator prefill;
- separate global, sliding-window, recurrent, and draft pools;
- socket-local metadata and reverse indices;
- cold-session tiering;
- explicit transfer-overlap telemetry;
- admission control based on p99 TPOT, not memory capacity alone.

The most revealing benchmark would compare four modes on the same workload:

1. full local residency;
2. cold-session offload only;
3. active prefill offload;
4. active prefill plus exact sparse-decode offload.

Report usable concurrency, avoided recomputation, exposed transfer time, local/remote DRAM traffic, throughput, TTFT, and p99 TPOT. That would show whether host memory is genuinely increasing goodput or merely allowing more requests to wait simultaneously.