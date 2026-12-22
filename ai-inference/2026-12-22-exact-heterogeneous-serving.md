# AI inference systems briefing — December 22, 2026

## Executive delta

Three developments materially extend the previous briefing:

1. **[ZipBack: Agentic LLM Serving with Lossless KV Compression and Write-Back](https://arxiv.org/abs/2612.34404)** shows that host-KV policy matters before compression does. Write-through makes the host tier inclusive of GPU-resident state and can require up to twice the host memory of write-back to meet the same SLO. ZipBack combines write-back with lossless GPU compression and reports meeting the SLO with 2–2.9× less host memory than write-through.
2. **[TwinCore: Native-Exact Heterogeneous CPU–GPU Serving for Memory-Constrained MoE Models](https://arxiv.org/abs/2612.28716)** identifies a subtle correctness/performance coupling: ordinary CPU execution of cold experts can differ from GPU Tensor Core arithmetic, alter greedy token trajectories, and invalidate native GPU prefix caches. TwinCore implements AVX2 kernels designed to match GPU pre-sampling logits bit-for-bit.
3. **[Stacking LLM Inference Optimizations: When Individual Speedups Fail to Combine](https://arxiv.org/abs/2612.29477)** measures every combination of five inference controls and finds that “enable every optimization that wins alone” is often no better than a small random search.

The common lesson is that the serving system must preserve invariants across tiers:

```text
capacity policy + numerical behavior + optimization interactions
```

A host tier is not useful merely because it holds more bytes. It must preserve reusable state, avoid redundant copies, and interact predictably with batching, quantization, and speculation.

| Work | Core contribution | CPU relevance | Assessment |
|---|---|---:|---|
| ZipBack | Write-back, losslessly compressed host KV | Very high | Strong systems contribution |
| TwinCore | Bit-exact CPU execution for GPU-native MoE prefixes | Very high | Novel CPU–GPU co-design |
| Stacking optimizations | Measures non-compositional speedups | High methodologically | Rigorous negative result |

## 1. Write-through wastes host capacity near the working-set boundary

**Importance: Very high for host-memory tiering**

Most host-KV designs use write-through semantics:

```text
new KV page
  -> resident in GPU memory
  -> immediately copied to host memory
```

The host tier therefore contains a duplicate of the GPU tier. If GPU and host together can retain `G + H` bytes, write-through may provide substantially less than `G + H` bytes of unique state.

Write-back changes the relationship:

```text
new KV page
  -> remains only in GPU memory
  -> copied to host when evicted from GPU
```

The tiers become mostly exclusive, increasing unique working-set capacity without adding DRAM.

ZipBack distinguishes two workload regimes:

- **Reuse regime:** the active working set fits across GPU and host tiers. Performance is dominated by store/load overhead.
- **Recompute regime:** the working set exceeds combined capacity. State eviction causes repeated prefill and performance degrades sharply.

Write-through reaches the recompute regime sooner because host memory duplicates HBM contents. The paper reports that it can need up to twice the host memory of write-back to meet the same SLO.

### Why this matters for EPYC deployments

When host DRAM is large, it is tempting to dismiss duplication as harmless. That fails near the working-set knee, where a small loss of effective capacity causes nonlinear recomputation.

Track:

```text
physical_host_bytes
unique_host_bytes
bytes_duplicated_in_accelerator
restorable_unique_tokens
recomputed_tokens
```

The useful capacity metric is:

```text
effective_state_capacity =
  bytes belonging to complete, non-redundant restore points
```

This is stricter than allocated host bytes and complements Premix’s requirement that all dependent state classes align at a valid restore point.

## 2. Lossless compression is most useful when integrated with the write path

**Importance: High**

ZipBack compresses KV state on the GPU during eviction, writes compressed fixed-size objects to host memory, and decompresses during restore. It schedules compression in GPU idle intervals and bounds the resources used by decompression.

The reported fixed-slot format lets the host tier retain 1.4× as many tokens. Combined with write-back, ZipBack meets the evaluated SLO using 2–2.9× less host memory than write-through while matching or exceeding write-back throughput in the reuse regime.

The key systems contribution is not merely lossless compression. It is combining:

- exclusive tier semantics;
- predictable fixed-size allocation;
- bounded compression/decompression work;
- scheduling around foreground inference;
- avoidance of recomputation near capacity.

### CPU-side design question

ZipBack performs compression on the GPU. A CPU-centric or heterogeneous system should compare:

```text
GPU compression during eviction
CPU compression after DMA
direct storage compression
no compression
```

CPU compression may save accelerator cycles but consume memory bandwidth twice—once for the incoming uncompressed state and again for compression output. It may also create remote-NUMA traffic if the compression worker is not colocated with the destination memory or I/O device.

A topology-aware cost model is:

```text
compress_value = bytes_saved * future_transfer_cost_per_byte
               + capacity_value
               - compression_time
               - decompression_time
               - foreground_interference
```

Compression should be disabled when the working set fits comfortably and conversion overhead exceeds transfer savings.

## 3. Write-back introduces correctness and recovery obligations

**Importance: High for production deployment**

Write-back increases unique capacity but removes the host copy of accelerator-resident state. That creates operational questions absent from simple write-through designs:

- What happens when a worker or accelerator fails before dirty state is written back?
- Is KV state reconstructible from the request log, and at what latency cost?
- When should dirty state be flushed for long-lived or high-value sessions?
- How are model-version and cache-format changes handled?
- Can eviction and write-back complete without blocking decode?

A production policy may need selective durability:

| Session class | Policy |
|---|---|
| Short, cheap-to-recompute | Pure write-back |
| Long agent history | Early asynchronous flush |
| High-priority interactive session | Replicate latest restore point |
| Cold paused session | Compressed storage tier |

The correct decision depends on expected recomputation cost and failure probability, not only memory pressure.

## 4. TwinCore exposes numerical equivalence as a cache property

**Importance: Very high for heterogeneous CPU–GPU serving**

Cold-expert CPU execution is attractive when a MoE model exceeds VRAM. Instead of staging a rarely used expert to the GPU over PCIe, execute it against host-resident weights.

However, a conventional CPU kernel and GPU Tensor Core kernel may differ in:

- reduction order;
- rounding and accumulation;
- fused activation details;
- FP8/BF16 conversion;
- intermediate precision.

Small logit differences can change a greedy token. Once the trajectory diverges, later GPU-native prefix-cache entries no longer match the CPU-assisted conversation—even if the final answer remains semantically acceptable.

TwinCore therefore targets **native exactness**, not ordinary numerical closeness. It maps output channels across AVX2 lanes to mirror GPU arithmetic and fused activations, uses one host weight layout shared with the GPU, and falls back through an eligibility gate when exact execution cannot be guaranteed.

The paper reports bit-for-bit matching pre-sampling logits on every eligible step for Qwen4-35B-A3B-FP8 and the BF16 text component of Qwen3-Omni-30B-A3B-Instruct.

### Why tolerance-based validation is insufficient

Normal kernel validation asks whether:

```text
abs(cpu_output - reference) <= tolerance
```

Prefix reuse imposes a stricter end-to-end condition:

```text
argmax(cpu_logits) == argmax(gpu_logits)
for every token before the reused prefix boundary
```

Even this may be insufficient when sampling uses probabilities, seeds, or rejection logic. The exact required invariant depends on the serving protocol.

For a ZenDNN-style backend, add three validation levels:

1. tensor tolerance;
2. pre-sampling logit equivalence or bounded divergence;
3. full token-trajectory and cache-reuse equivalence.

## 5. CPU execution can beat staging without beating native GPU compute

**Importance: High for interpreting TwinCore**

TwinCore’s relevant baseline is GPU staging: moving a cold expert’s weights over PCIe before executing it. It is not claiming that AVX2 universally outperforms resident GPU execution.

At batch 16 for the 15 GiB FP8 configuration, the paper reports:

- 156.1 tokens/s;
- 2.10× throughput versus GPU staging;
- 97.8% of conventional hybrid throughput;
- 45.78% median online-serving throughput improvement.

For the 23 GiB BF16 setup, it reports 2.34× over staging. In shared-pool multi-turn chat, prefix reuse rises from 114 to 272 tokens per request and time to first visible token falls by 41.81%.

The last result depends on deterministic shared native prefix pools. Private branches see little difference, so the cache benefit is workload-specific.

### Practical placement rule

For each cold expert invocation, choose among:

```text
CPU execute
GPU stage then execute
retain or replicate on GPU
```

using:

```text
cpu_time = host_weight_read + cpu_kernel + synchronization

stage_time = PCIe_transfer + gpu_kernel + eviction_side_effects

replication_value = expected_future_calls * avoided_cost - VRAM_opportunity_cost
```

NUMA locality must be included in `host_weight_read`. A cold expert stored on the remote socket can erase the advantage.

## 6. Shared weight layout is a first-class co-design choice

**Importance: High for CPU memory efficiency**

TwinCore uses one host weight representation for CPU execution and GPU staging, avoiding duplicate layouts and repacking. This matters because heterogeneous runtimes often keep:

- a CPU-friendly packed layout;
- a GPU transfer/native layout;
- quantization scales and metadata;
- temporary repacking buffers.

Duplicated layouts can consume tens of gigabytes and add startup or first-use latency. But one shared layout can reduce CPU kernel efficiency if it is poorly matched to SIMD access.

The design objective is therefore:

```text
minimize:
  CPU execution time
  + GPU staging time
  + layout conversion
  + duplicate memory footprint
```

For EPYC, test whether a GPU-native layout can be consumed efficiently with AVX2/AVX-512 gather, shuffle, and block mapping, or whether limited selective repacking is still worthwhile.

## 7. Inference optimizations do not compose independently

**Importance: Very high for benchmarking methodology**

The stacking study evaluates all 32 combinations of:

- prompt-lookup speculation;
- SnapKV eviction;
- windowed attention;
- INT4 weights;
- batch size 1 or 8.

It spans three Qwen2.5 sizes and ten implementation/workload contexts.

The central negative result is that enabling every technique that helps in isolation can produce a poor stack. In one 7B CUDA-graph configuration, the best combination decodes 2.04× faster than the naive choice.

The mechanism is concrete: speculative verification increases the number of matrix rows per weight GEMM. That shape change can erase the advantage of INT4 under batching. Reducing verification from nine positions to three narrows the gap from 2.04× to 1.20×.

In vLLM, conditional slowdown appears in 11 of 13 calibrated Qwen settings. With batch size fixed, selecting all individually faster optimizations performs near-best about as often as random search with the same measurement budget.

### CPU implication

This is directly applicable to CPU inference because kernel selection is highly shape-dependent. Interactions can include:

- speculative length changing GEMM `M`;
- continuous batching changing cache locality;
- INT4 unpacking moving the bottleneck from DRAM to compute;
- prefix reuse shrinking prefill enough that setup overhead dominates;
- NUMA sharding changing reduction and synchronization costs;
- operator fusion increasing workspace or reducing parallelism.

Do not maintain an optimization registry of independent speedup percentages. Maintain measured compatible configurations keyed by workload regime.

## 8. Search the configuration space efficiently—but validate quality separately

**Importance: High**

Exhaustively testing every combination becomes impractical as controls grow. The study finds that backward elimination from the full stack locates the fastest combination in every measured context using 10–15 of 32 measurements.

But quality selection remains difficult. At a quality tolerance of 0.02, only 12 of 18 quality-filtered choices meet the constraint on held-out examples.

This implies separate search and validation loops:

```text
performance search
  -> candidate configurations
  -> held-out quality validation
  -> SLO and stability validation
  -> deployment
```

For CPU systems, the search key should include:

- model and quantization;
- prompt/output distributions;
- concurrency and batching;
- ISA and core count;
- NUMA placement;
- cache policy;
- speculative configuration;
- host-tier state policy;
- power/frequency policy.

## 9. Evidence quality and limitations

### ZipBack

**Strong points**

- Separates recompute and reuse regimes.
- Compares write-through and write-back semantics explicitly.
- Evaluates an agentic SWE-bench trace.
- Accounts for foreground interference from compression/decompression.
- Reports memory needed to meet an SLO, not only compression ratio.

**Limitations**

- Compression runs on GPU; CPU-only behavior is not established.
- Results are integrated with SGLang and may depend on its native host-tier implementation.
- Fixed-length lossless compression ratios can vary by model, precision, and state distribution.
- Failure semantics and durability of dirty state need production treatment.

### TwinCore

**Strong points**

- Treats deterministic equivalence as a system requirement.
- Evaluates FP8 and BF16 hybrid models.
- Reports both throughput and prefix-cache effects.
- Avoids duplicate host weight layouts.

**Limitations**

- The CPU kernel uses AVX2; transferability to other ISAs and GPUs is unproven.
- Eligibility restrictions and GPU recovery reduce universal applicability.
- Sparse-attention nondeterminism creates cases where even native GPU runs diverge.
- Online energy per request can rise because of CPU package power.
- Exactness is tied to particular deployed GPU arithmetic.

### Stacking study

**Strong points**

- Measures the complete combination grid.
- Reproduces a key effect on a second GPU.
- Identifies a mechanism rather than only reporting interaction.
- Includes quality filtering and held-out validation.

**Limitations**

- The grid covers five controls and Qwen2.5, not the full modern serving space.
- Results are context-specific by design.
- Backward elimination may not scale when interactions involve three or more controls with discontinuous effects.

## 10. Highest-value EPYC prototype

Build a CPU–GPU MoE serving experiment with an exclusive, compressed host state tier.

### CPU expert path

Compare:

1. standard CPU kernel with tolerance-based validation;
2. GPU-arithmetic-matching CPU kernel;
3. GPU weight staging;
4. permanently replicated hot experts.

### KV tier

Compare:

1. write-through, uncompressed;
2. write-back, uncompressed;
3. write-through, losslessly compressed;
4. write-back, losslessly compressed.

### Combined configuration search

Sweep:

- batch size;
- speculative length;
- weight precision;
- CPU expert threshold;
- KV tier policy;
- NUMA placement;
- prefix-cache granularity.

Use backward elimination or Bayesian search, but validate the final candidates on held-out conversations.

### Measure

- unique and duplicated host bytes;
- tokens retained before the recompute knee;
- host store/load bytes and operations;
- compression and decompression time;
- local and remote NUMA reads;
- PCIe bytes avoided;
- CPU/GPU expert execution time;
- bit-exact logit and token-trajectory match rate;
- preserved prefix-cache tokens;
- TTFT, TPOT, throughput, and SLO attainment;
- host and accelerator energy per request.

The decisive test is not a static microbenchmark. Replay multi-turn agent sessions until the combined state working set crosses host capacity, then observe whether write-back and compression delay the recompute cliff without making CPU/GPU numerical divergence destroy reuse.

## Recommended reading

1. [ZipBack](https://arxiv.org/abs/2612.34404) — prioritize the working-set regimes, write-through/write-back comparison, and SLO memory results.
2. [TwinCore](https://arxiv.org/abs/2612.28716) — focus on native-exact arithmetic, shared weight layout, eligibility gate, and prefix-reuse evaluation.
3. [Stacking LLM Inference Optimizations](https://arxiv.org/abs/2612.29477) — read the interaction mechanism, selection-rule replay, and held-out quality results.
4. [Building Agentic Inference Platforms: The Case for Storage](https://arxiv.org/abs/2612.29155) — supplies the broader capacity argument for external state tiers.
5. [Premix](https://arxiv.org/abs/2612.17776) — needed to extend write-back from ordinary KV blocks to complete hybrid-model restore points.

## Bottom line

Today’s work changes three assumptions:

```text
host cache capacity != allocated host bytes
numerically close CPU execution != reusable GPU-native trajectory
individual optimization speedups != combined-stack speedup
```

ZipBack shows that exclusive write-back policy can matter more than compression alone. TwinCore shows that heterogeneous CPU execution may need to reproduce accelerator arithmetic exactly when shared prefix caches depend on deterministic trajectories. The stacking study shows why both techniques must be benchmarked together with batching, quantization, and speculation rather than validated independently.

For CPU inference engineering, the highest-leverage next step is an integrated experiment measuring effective unique state capacity, CPU/GPU trajectory equivalence, and combined-configuration performance across the host-memory working-set boundary.
