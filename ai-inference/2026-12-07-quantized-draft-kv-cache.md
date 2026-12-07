# AI inference systems briefing — December 7, 2026

## Executive delta

The most useful addition since Friday is not a new serving-speed record. It is a careful result showing why a plausible memory optimization is **not yet a production performance optimization**.

[Memory-Efficient Speculative Decoding with Quantized Draft KV Cache](https://arxiv.org/abs/2611.20565) quantizes only the draft model’s KV cache while leaving the target cache and verification rule in BF16.

Across six target/draft pairs, K4V4 quantization reports:

- **66.20% less draft-cache memory**;
- **23.95% less combined target-plus-draft KV memory** on average;
- mean draft acceptance changing from **57.93% to 57.14%**;
- a real packed Qwen2.5-1.5B draft cache shrinking from **896.0 MiB to 260.2 MiB** at 32K context.

But the end-to-end prototype is **18–33% slower** than BF16 speculative decoding, which itself is slower than target-only decoding in the tested setup. Peak GPU memory is unchanged because the implementation first builds a BF16 draft cache and packs it afterward.

That makes this a strong engineering paper precisely because it separates three questions that are often conflated:

1. Can the state be represented in fewer bytes?
2. Does the representation preserve draft quality?
3. Does the implementation improve serving goodput or capacity?

The paper answers yes, mostly yes, and not yet.

| Finding | Importance | CPU relevance | Production implication |
|---|---|---:|---|
| Draft-only K4V4 cache | Medium-high | High | Promising capacity reduction |
| Quantizer geometry dominates K/V bit split | High | High | Layout must be co-designed with precision |
| Packed prototype slowdown | High | Direct | Do not deploy from byte savings alone |
| BF16-prefill peak-memory issue | High | Direct | Quantization must occur during cache construction |
| “Keys inherently need more bits” | Rejected as a universal rule | High | Depends strongly on grouping geometry |

## 1. Quantizing the draft cache is safer than quantizing the verifier

**Importance: Medium-high**

Two-model speculative decoding retains:

- the target model’s KV cache;
- the draft model’s separate KV cache.

The draft cache is an attractive compression target because the target still verifies every proposed token against its original cache. Quantization can lower proposal quality and acceptance, but it does not alter the target model’s mathematical correction rule.

This creates a useful asymmetry:

| Cache | Role | Precision consequence |
|---|---|---|
| Target KV | Defines verified output distribution | Precision affects correctness and final output |
| Draft KV | Generates candidates | Precision mainly affects acceptance and speed |
| Verification workspace | Checks multiple draft positions | Precision and layout affect verifier throughput |

The target cache remains authoritative. A degraded draft should reduce performance rather than silently change the intended distribution, assuming the verifier implementation itself is correct.

### Why this matters for CPU inference

CPU speculative decoding is frequently constrained by memory bandwidth rather than capacity alone. A smaller draft cache can help in two ways:

- increase the number of concurrent sequences that fit in local memory;
- reduce bandwidth consumed by draft attention.

However, a CPU implementation also pays for dequantization, metadata reads, unpacking, and potentially poor SIMD layout. If those costs sit on every draft token, compressed state can lower throughput even when it reduces bytes.

The relevant condition is:

`bandwidth_time_saved > unpack_time + metadata_time + conversion_time`

For short contexts or cache-resident working sets, the left side may be too small. For long contexts that spill beyond LLC or local NUMA capacity, it becomes more favorable.

## 2. Quantizer geometry changes the apparent K/V sensitivity

**Importance: High**

A naive experiment suggests keys require substantially more precision than values.

With a per-token symmetric quantizer and the same mean bit budget:

- K8V4 exceeds K4V8 acceptance by **10.87 percentage points** on average.

That conclusion nearly disappears when keys use grouped per-channel quantization:

- the K8V4-versus-K4V8 difference changes to **−0.25 percentage points**;
- every individual model-pair gap falls below one percentage point.

A controlled Qwen2.5 experiment changes only the key quantizer:

| Comparison | Per-token keys | Grouped per-channel keys |
|---|---:|---:|
| K8V4 − K4V8 acceptance | +28.70 pp | −0.33 pp |
| K4V2 − K2V4 acceptance | +15.05 pp | −3.66 pp |

The preferred bit allocation can therefore reverse without changing the model, prompts, value quantizer, or total bit budget.

### Mechanism

Per-token key quantization lets channel-specific outliers set the scale for an entire token vector. Grouping keys per channel over multiple tokens gives each channel a more appropriate range.

The proposed K4V4 layout uses:

- affine 4-bit keys grouped per channel over 32 tokens;
- affine 4-bit values grouped per token and head;
- the newest 128 key tokens retained in BF16;
- packed payloads plus BF16 scales and zero-points.

The broader lesson is:

> Precision cannot be evaluated independently of tensor layout, grouping axis, group size, metadata, and residual policy.

This applies directly to CPU kernel selection. An AVX-512 or AMX kernel may prefer a different grouping geometry from a GPU kernel, and changing layout can alter quality enough to invalidate a bit-width comparison.

### Practical CPU methodology

When evaluating KV quantization, sweep at least:

- key and value bit width separately;
- per-token versus per-channel grouping;
- group size;
- residual-window length;
- symmetric versus affine quantization;
- metadata precision;
- packed layout and alignment;
- dequantization fusion point;
- prompt length and generation length.

Hold all other variables fixed when attributing quality differences. Otherwise, a “keys need more bits” conclusion may actually be a “the key quantizer is badly grouped” conclusion.

## 3. Memory savings are real, but total benefit depends on draft share

**Importance: Medium-high**

Across six model pairs, draft-cache reduction is consistently about 66%, but combined KV savings vary from **11.30% to 33.17%** because the draft’s share of total KV differs.

| Target / draft pair | Draft share of combined BF16 KV | Combined KV saving |
|---|---:|---:|
| Qwen2.5 3B / 1.5B | 43.8% | 29.02% |
| Qwen2.5 7B / 3B | 39.1% | 25.96% |
| Qwen3 8B / 4B | 50.0% | 33.17% |
| Llama 3.1 8B / Llama 3.2 3B | 46.7% | 30.96% |
| OLMo 2 7B / 1B | 20.0% | 13.27% |
| SmolLM2 1.7B / 360M | 17.2% | 11.30% |

This prevents an easy reporting mistake. “66% less draft KV” does not mean “66% more serving capacity.”

A first-order capacity estimate is:

`total_KV_saving = draft_KV_fraction * draft_cache_saving`

Even that overstates production capacity if weights, activations, graph reservations, allocator fragmentation, or the target cache dominate device memory.

### Long-context result

For the Qwen2.5 3B/1.5B pair:

- combined KV memory falls by about 31% at 16K and 32K context;
- acceptance drops by 0.94 and 0.73 percentage points;
- the physically packed 32K draft cache uses 260.2 MiB instead of 896.0 MiB.

This establishes that the byte reduction is not merely analytical.

### EPYC implication

On CPU, calculate the benefit per NUMA-local instance:

`additional_sequences = floor(freed_local_bytes / state_bytes_per_sequence)`

Then verify that additional concurrency does not saturate memory bandwidth or increase remote accesses. A capacity win that moves the new sequences into bandwidth contention may reduce per-user latency and total goodput.

## 4. Why the prototype is slower

**Importance: High**

The end-to-end packed implementation exposes the gap between representation research and a production kernel.

At 1K and 16K context:

- packed K4V4 stores 67–71% fewer draft-cache bytes;
- it runs 18–33% slower than BF16 speculative decoding;
- BF16 speculative decoding is already slower than target-only decoding in the evaluated setup;
- peak GPU memory does not fall because BF16 prefill materializes the uncompressed cache before packing.

Likely cost centers include:

- quantization after cache construction;
- packing and unpacking;
- reading scales and zero-points;
- dequantization not fully fused with attention;
- small experimental batch size;
- target verification overhead exceeding saved draft-attention time;
- extra cache rollback and update work.

The authors explicitly treat the timings as preliminary. Their batched verifier also reproduces target-only output on only 2–5 prompts per setting out of 12 or 24, even with a BF16 draft. This means the prototype is not ready to support strong end-to-end correctness or speed claims.

### Required implementation changes

A serving-quality implementation should:

1. write quantized KV directly during prefill rather than creating a full BF16 cache;
2. fuse dequantization into the attention load path;
3. vectorize unpacking for the target ISA;
4. keep metadata contiguous and cache-friendly;
5. quantize only committed draft positions after rollback;
6. avoid requantizing incomplete groups;
7. integrate allocator accounting so reserved memory actually shrinks;
8. validate the verifier independently against tokenwise target decoding;
9. benchmark continuous batching and realistic concurrency;
10. measure p99 TPOT, not only mean continuation time.

For EPYC, direct packed writes are particularly important. Writing BF16 and then rereading it for quantization doubles avoidable DRAM traffic and can erase the bandwidth advantage before decoding begins.

## 5. Correctness requires auditing the verifier separately

**Importance: High**

The target cache remaining in BF16 preserves the intended correction rule, but it does not guarantee that an optimized batched verifier is bug-free or bit-identical.

The paper reports:

- all sequential-verifier trajectories matching the independent tokenwise target path;
- 38,400 audited checks in one evaluation;
- non-tie mismatches in some batched-verifier experiments;
- limited exact-output reproduction in the packed prototype.

This distinction matters operationally. Draft quantization and verifier correctness are separate axes:

| Draft quality | Verifier correctness | Outcome |
|---|---|---|
| High | Correct | High acceptance, correct output |
| Low | Correct | Lower speed, correct output |
| High | Incorrect | Fast but potentially wrong |
| Low | Incorrect | Slow and potentially wrong |

A production test suite should include:

- tokenwise target reference decoding;
- greedy exact-match tests;
- stochastic distribution tests;
- rollback boundary tests;
- full-accept and first-token-reject cases;
- long-context retrieval;
- near-tie logits;
- mixed batches with different accepted lengths;
- cache-cropping and allocator reuse;
- quantized group-boundary transitions.

**Verdict:** the paper’s verifier caveat is important. “Lossless speculative decoding” is a property of the complete correction implementation, not simply the decision to leave target KV in BF16.

## 6. What is substantive and what remains preliminary

### Substantive

- Cross-family evidence across six target/draft pairs.
- Physical packed-storage measurements.
- Controlled experiments isolating key quantizer geometry.
- Confidence intervals for acceptance differences.
- Explicit accounting for payload, scales, zero-points, and BF16 residual state.
- Released [implementation, launchers, tests, aggregation code, and output schemas](https://github.com/sgdescent/KV_Reduce).
- Honest reporting that the current prototype does not improve serving speed.

### Preliminary or unsupported

- Any claim that K4V4 currently increases production throughput.
- Any claim that theoretical KV-byte reduction equals peak-memory reduction.
- Universal preference for more key bits than value bits.
- Exact-output guarantees from the batched prototype.
- Generalization to high-concurrency serving, stochastic sampling, or CPU kernels without new experiments.
- Assuming a 128-token BF16 residual window is optimal; the paper finds no clear acceptance benefit from it.

## Recommended reading

1. [Memory-Efficient Speculative Decoding with Quantized Draft KV Cache](https://arxiv.org/abs/2611.20565) — prioritize Sections 5.1–5.3 and the prototype/verifier caveats.
2. [KV_Reduce implementation](https://github.com/sgdescent/KV_Reduce) — inspect the packed layout, tests, and launch configuration.
3. [KIVI: A Tuning-Free Asymmetric 2-bit Quantization for KV Cache](https://proceedings.mlr.press/v235/liu24bz.html) — background for per-channel key and per-token value grouping.
4. [vLLM heterogeneous KV-cache groups](https://vllm.ai/blog/2026-12-01-inferact-redhat-speculative-decoding) — shows why draft state should have an independent allocation policy.
5. [FlashOffloading](https://arxiv.org/abs/2611.07542) — compare compression with host-backed placement and phase-specific retrieval.

## Bottom line

The meaningful lesson is not merely that draft KV can be quantized. It is that **precision, grouping geometry, packed layout, allocator behavior, and verifier correctness form one system**.

For CPU inference work, the most valuable prototype is a direct-write K4V4 draft cache with:

- per-channel grouped keys;
- per-token values;
- ISA-specific fused unpack/dequantization inside attention;
- NUMA-local metadata and payloads;
- no intermediate BF16 cache;
- allocator-visible byte savings;
- independent verifier audits;
- concurrency sweeps that measure accepted tokens per second and p99 TPOT.

Do not declare success when stored tensors get smaller. The optimization becomes real only when it either admits more SLO-compliant requests or reduces memory traffic enough to improve goodput.
