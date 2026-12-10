# AI inference systems briefing — December 10, 2026

## Executive delta

The most important new item is **[Rearchitecting the KV Cache for On-CPU LLM Serving](https://arxiv.org/abs/2612.12029)**, released December 7 and now indexed in the systems literature feed.

The paper introduces **TileKV**, a vLLM prototype for Intel AMX CPUs. Its central result is more important than the headline “up to 48.3× goodput”: **a prefix-cache hit is not necessarily cheap on a CPU**.

Existing serving engines generally optimize prefix caches around two GPU-derived assumptions:

1. cache capacity is the dominant constraint;
2. the amount of new work can be approximated by counting new tokens.

TileKV shows both assumptions can fail on CPUs. A request may skip recomputing an 8K-token prefix yet still reread that prefix dozens of times while its new tokens attend over it. On the tested Xeon, one hit request with roughly 100 new tokens over an 8K cached prefix extended a step beyond 260 ms—3.1× to 5.5× the time of a comparable decode-only step. Every decode request sharing that step inherited the delay. genui{"citation":{"ref":"turn247150047view3"}}

TileKV addresses this with three coupled changes:

- **shared-read hit attention**, which batches query rows and GQA heads so many attention operations reuse each prefix read;
- **engine-native INT8 KV**, which AMX multiplies directly instead of converting FP8/BF16 on every read;
- **context-aware step formation**, which predicts step time from both new tokens and cached-context reads.

| Contribution | Importance | Portability to EPYC | Assessment |
|---|---|---:|---|
| Cached-context read budget | Very high | High conceptually | Changes CPU scheduling model |
| Shared-read hit attention | Very high | Medium-high | Kernel depends on matrix-engine geometry |
| Engine-native INT8 KV | High | Medium | Requires native INT8 matrix path |
| Context-aware step formation | Very high | High | Applicable beyond Intel AMX |
| Up to 48.3× goodput | Promising but workload-specific | Low as a portable number | Driven partly by baseline SLO collapse |

## 1. A cache hit can still be a bandwidth-heavy operation

**Importance: Very high for CPU prefix caching**

Prefix caching avoids recomputing the cached portion of a prompt. It does **not** eliminate attention over that prefix.

For a hit request with `N_new` new tokens and `N_cached` cached tokens, the request still performs work proportional to:

```text
N_new × N_cached × attention_width
```

On a GPU, high HBM bandwidth and wide kernels often make this manageable. On a CPU, the prefix may reside in LLC but not in each core’s private cache. A poorly shaped kernel can therefore move the same prefix repeatedly from LLC into private caches.

The paper’s motivating example uses 99 new tokens, an 8K cached prefix and four query heads sharing each KV head:

- vLLM processes one query head at a time in small token pieces;
- this produces 52 passes over the prefix;
- TileKV stacks rows across tokens and GQA heads;
- the same work needs only two shared passes.

Hardware counters support the explanation. For 99 new tokens over an 8K prefix, the baseline brought the prefix into cores’ L2 caches 20.8 times, versus 3.2 times for shared-read attention, even though both fetched it from memory fewer than 1.4 times. The optimization primarily removes **LLC-to-L2 traffic**, not DRAM traffic. genui{"citation":{"ref":"turn168069199view0"}}

### Why this matters for EPYC

This changes what to measure. DRAM bandwidth alone can miss the bottleneck.

For ZenDNN-style analysis, collect:

- L3/LLC-to-core traffic;
- L2 fill bandwidth;
- per-core prefix reread count;
- cache-line sharing across CCDs;
- remote-CCD and remote-socket reads;
- attention time per cached token;
- passes over each KV block;
- tile or vector-lane occupancy.

On EPYC, the corresponding failure may appear as repeated movement from the socket’s cache hierarchy or across CCD boundaries rather than Intel’s exact LLC-to-L2 behavior. A prefix that “fits in cache” is not enough. It must be consumed with a dataflow that shares each load across enough query work.

**Verdict:** cache capacity and cache-read efficiency are separate optimization dimensions.

## 2. Quantized KV is useful only if the execution unit consumes it natively

**Importance: High**

Quantizing KV reduces capacity and bandwidth requirements, but a smaller representation can lose if every read requires conversion.

The paper finds that vLLM’s FP8 KV path becomes less advantageous as the number of new tokens grows. At 2,048 new tokens, it runs at 0.92× the speed of the 16-bit path despite reading half as many KV bytes. The conversion cost is paid repeatedly. genui{"citation":{"ref":"turn168069199view0"}}

TileKV instead stores KV as INT8 with one scale per token and KV head:

```text
scale[token, head] = max(abs(KV[token, head])) / 127
```

AMX consumes the stored integers directly. Scaling is moved outside the integer matrix multiplication instead of restoring every element to a floating-point representation before use.

The format uses approximately 8.25 bits per value after accounting for scales, versus 16 bits for BF16. In the evaluation:

- an 80 GB cache holds 1.94× as many tokens;
- decode is 1.37× faster per cached token;
- hit attention is 1.49×–3.17× faster than the vLLM 16-bit baseline;
- the reported F1 change is +0.007, with a confidence interval spanning zero.

### Transferable rule

Choose cache precision from the full read path:

```text
effective_read_cost =
    bytes / delivered_bandwidth
  + conversion_cost
  + scaling_cost
  + repacking_cost
```

The nominal number of bits is insufficient.

For future AMD matrix engines or existing vector paths, evaluate whether INT8 KV can remain in its stored layout through:

- dot-product execution;
- softmax-related scale handling;
- value aggregation;
- head grouping;
- paged-block addressing.

If the backend expands INT8 to BF16 in a temporary buffer, the bandwidth reduction may be offset by conversion, extra writes and cache pollution.

**Verdict:** “lower-bit KV” is incremental; **engine-native lower-bit KV** is the substantive design.

## 3. Token-budget schedulers underprice cached context

**Importance: Very high for scalability and tail latency**

Yesterday’s briefing highlighted vLLM 0.35.0’s queued-token admission control. TileKV reveals the next limitation: even new-token counts do not describe CPU step cost when prefix hits are present.

A conventional scheduler might price a request as:

```text
cost ≈ new_tokens
```

TileKV instead models:

```text
step_time ≈
    linear_layer_cost(new_tokens)
  + attention_cost(new_tokens, cached_tokens)
  + decode_cost(active_sequences, context_lengths)
```

The scheduler admits hit requests and chunks of miss requests only while active decode requests are predicted to meet their TPOT SLO. It may delay a long prompt if adding it would lengthen the shared step too much, unless that prompt would otherwise miss its TTFT deadline.

The paper reports that token-only models have typical prediction errors of 19%–50%. Adding cached-context terms reduces them to 2%–10%. For steps with at most one prompt, TileKV’s model has 2.8% median error and 8.4% P90 error. genui{"citation":{"ref":"turn168069199view0"}}

### The unavoidable trade-off

Protecting decode latency can delay prefill:

- without context-aware formation, P90 TPOT reached 800 ms and then 1.36 s in one long-document test;
- with it, P90 TPOT stayed near the 100 ms target;
- TTFT attainment fell by as much as 8.3 percentage points because long misses waited for safe scheduling opportunities.

This is not a scheduler bug. It is explicit SLO arbitration between:

- decode interactivity;
- prompt admission;
- matrix-engine utilization;
- cache-read bandwidth.

### Recommended EPYC cost model

For a multi-socket CPU runtime, extend the model with locality:

```text
attention_cost =
    local_cached_bytes / local_read_bandwidth
  + remote_cached_bytes / remote_read_bandwidth
  + prefix_passes * fixed_kernel_overhead
  + conversion_and_scaling_cost
```

Calibrate it per model, KV format, NUMA placement and batch regime. Cached tokens on a remote socket should not have the same price as locally cached tokens.

**Verdict:** this is the paper’s most portable systems contribution.

## 4. Interpreting the 48.3× headline

**Importance: High for avoiding overgeneralization**

The prototype is evaluated on one CloudLab node with:

- one 28-core Intel Xeon Gold 5512U;
- AMX;
- 128 GB DDR5-4800 across eight channels;
- SMT disabled;
- Qwen3-8B as the main model;
- Llama-3.1-8B and Qwen3-30B-A3B as additional models;
- INT8 weights and activations in linear layers. genui{"citation":{"ref":"turn247150047view3"}}

Workloads include long-document QA, warm 4K–16K cached prefixes, ShareGPT conversations, SWE-bench agent traces and two production-derived Mooncake traces. Prefix-cached fractions range from 27% to 100%. genui{"citation":{"ref":"turn247150047view0"}}

### What is strong

- The paper studies actual serving SLO attainment, not only kernel throughput.
- It includes dense and MoE models.
- Workloads cover chat, long documents and agentic reuse.
- The ablation separates attention dataflow, KV format and scheduling effects.
- Accuracy is evaluated against 16-bit KV.
- Hardware counters support the cache-traffic explanation.

### What needs caution

- The 48.3× figure is a **goodput ratio at an SLO boundary**, not a 48.3× kernel speedup.
- Large ratios occur when the baseline’s SLO attainment collapses under interference.
- Evaluation uses one Intel CPU SKU and AMX-specific kernels.
- The primary models are 8B-class; behavior for larger dense models is not established.
- Output lengths are short in several high-prefix-reuse workloads.
- Popular-prefix replication across instances is left for future work.
- The prototype does not demonstrate the same gain on AMD, Arm SME or Power MMA.

The more portable measured result is that shared-read attention is 1.46×–4.12× faster for 16–512 new tokens over 4K–32K cached prefixes. That directly describes the kernel/dataflow gain without SLO-threshold amplification.

## 5. Implications for multi-instance CPU serving

TileKV runs behind a cache-aware router that sends a request to the instance holding its prefix. It intentionally keeps one cache per instance instead of adding a separate host-side KV store, because on a CPU server that extra store competes for the same DRAM capacity as the serving cache.

This has several implications for an NGINX-fronted multi-instance EPYC deployment:

1. **Routing affinity is necessary but insufficient.** Sending a request to the right cache avoids a miss, but the hit can still overload the instance’s cache-read budget.
2. **Instance load must include prefix-read cost.** Queue length alone can route new work toward an instance whose cached prefixes are expensive to consume.
3. **Replication needs a cost model.** Copying a popular prefix can reduce queueing but consumes DRAM and transfer bandwidth.
4. **Cache partitioning should follow locality.** Prefix blocks should remain close to the cores that execute their attention kernels.
5. **Per-instance goodput should be SLO-qualified.** Aggregate tokens/s can hide decode requests delayed by large hits.

A router score could be:

```text
score(instance, request) =
    predicted_queue_delay
  + predicted_step_cost(cached_tokens, new_tokens)
  + remote_locality_penalty
  + cache_miss_recompute_cost
```

The selected instance should minimize completion risk under both TTFT and TPOT targets, not simply maximize prefix overlap.

## 6. Highest-value prototype for ZenDNN-style work

Implement a prefix-hit attention microbenchmark before attempting the entire scheduler:

### Shapes

- cached prefix: 4K, 8K, 16K and 32K tokens;
- new tokens: 1, 16, 32, 64, 128, 512 and 2,048;
- GQA ratios: 1, 2, 4 and 8 query heads per KV head;
- KV formats: BF16, FP8 if available, INT8 with per-token/head scales;
- placement: same CCD, cross-CCD and cross-socket.

### Compare

1. head-at-a-time processing;
2. rows stacked across new tokens;
3. rows stacked across tokens and GQA heads;
4. direct INT8 consumption;
5. INT8 expanded to BF16 before multiplication.

### Measure

- kernel latency;
- prefix passes;
- L2 fills and LLC traffic;
- DRAM and inter-socket bytes;
- matrix-engine or vector utilization;
- conversion and scale-application time;
- energy per attended cached token.

If row stacking substantially reduces cache-hierarchy traffic on EPYC, the next step is a scheduler cost model based on measured cached-byte service time. If it does not, the bottleneck is likely different—NUMA placement, vector packing, memory bandwidth or synchronization—and TileKV’s AMX-specific kernel structure should not be copied blindly.

## Recommended reading

1. [Rearchitecting the KV Cache for On-CPU LLM Serving](https://arxiv.org/abs/2612.12029) — prioritize Sections 2.3, 3.2–3.4 and 5.3–5.4.
2. [TileKV PDF](https://arxiv.org/pdf/2612.12029) — figures 1, 15, 16 and 17 make the cache-traffic and scheduler arguments concrete.
3. [vLLM 0.35.0 release notes](https://github.com/vllm-project/vllm/releases/tag/v0.35.0) — compare its queued-token admission controls with TileKV’s cached-context-aware model.
4. [Cache-Resident LLM Inference in GB-Scale Last-Level Caches](https://arxiv.org/abs/2606.25353) — complementary work showing how keeping weights resident makes orchestration and cache interference first-order concerns.
5. [NUMA-Torch](https://arxiv.org/abs/2611.07105) — compiler-driven placement for multi-socket CPU prefill; useful for extending TileKV’s read model with NUMA locality.

## Bottom line

TileKV is the strongest CPU-inference paper in this week’s briefing set because it identifies a CPU-specific failure in a widely copied GPU abstraction:

> Prefix-cache capacity is not enough; the runtime must budget the time required to consume cached context.

The practical consequences are:

- count cached-context reads, not just new tokens;
- optimize LLC-to-core reuse, not only DRAM bandwidth;
- store KV in a format the execution unit consumes directly;
- schedule against predicted step time and explicit TTFT/TPOT trade-offs;
- include NUMA locality in routing and admission decisions.

For EPYC work, the key research question is not whether TileKV’s AMX kernel ports directly. It is whether the same repeated-prefix-read pathology appears across CCDs and sockets, and which row/head grouping best converts each cache-line fetch into the maximum useful attention work.
