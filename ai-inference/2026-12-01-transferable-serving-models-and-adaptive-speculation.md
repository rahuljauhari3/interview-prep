# AI inference systems briefing — December 1, 2026

## Executive view

Three developments from the November 30 announcement batch are worth attention:

1. **ServeCast predicts throughput, TTFT, and TPOT from a small set of microbenchmarks and can transfer its fitted timing coefficients between models on the same device.** This is the strongest new work for capacity planning and configuration search.
2. **RebaseKV moves exact prefill off the first-token critical path during multi-agent handoffs.** It decodes briefly from an aligned inherited cache while building the exact cache concurrently, then replays those tokens on exact state.
3. **vLLM moved suffix decoding fully onto the GPU and added load-adaptive verification.** The new implementation is operationally important because it remains beneficial at high concurrency, where verifying a fixed number of speculative tokens can become slower than ordinary decoding.

| Development | Importance | CPU relevance | Production status |
|---|---|---:|---:|
| ServeCast | High for deployment planning | High conceptually; evaluated on GPUs | Code-linked research model |
| RebaseKV | High for agent handoff latency | Medium-high for CPU/hybrid serving | Research prototype |
| GPU suffix decoding in vLLM 0.34 | High for repetitive workloads | Medium; design transfers, kernels do not | Released |
| Static-NPU tree verification | Medium; rigorous hardware-specific study | Methodological relevance | Research prototype |

## 1. ServeCast: transfer a serving model instead of profiling every model

**Importance: High**

[ServeCast: Predicting LLM Serving Throughput and Latency Across Models from Microbenchmarks](https://arxiv.org/abs/2611.37708), submitted November 27 and announced November 30, models an inference server at two levels:

- a request-level state model covering admission, prefill, decode, suspension, and KV-memory constraints;
- a batch-iteration cost model based on model architecture, device compute, memory traffic, and three fitted timing coefficients.

The important design choice is the separation between:

- **explicit parameters** that change with the model or hardware, such as layer count, hidden dimensions, head counts, clock rate, and memory bandwidth;
- **fitted coefficients** that capture device/runtime efficiency and residual timing effects.

Because those fitted coefficients are intended to describe the execution stack rather than one model, ServeCast can calibrate them using one model and reuse them to predict another model on the same GPU.

### Reported accuracy

The evaluation covers:

- six models from 1.3B to 8B parameters;
- A100 40GB, H100 80GB, and RTX 3090 Ti GPUs;
- BurstGPT, Azure conversational, and ServeGen-derived workloads;
- vLLM serving with continuous batching and limited KV capacity.

When calibrated for the target model/device pair, aggregate mean absolute percentage error is:

| Metric | ServeCast | Vidur |
|---|---:|---:|
| Mean request throughput | 6.4% | 8.9% |
| TTFT | 11.9% | 25.0% |
| TPOT | 7.5% | 8.6% |

Under cross-model transfer, ServeCast keeps timing coefficients fitted on another model and updates only explicit architectural parameters. Its throughput and TPOT errors remain comparable to Vidur, even though Vidur is profiled separately for each model/device pair; ServeCast’s aggregate TTFT prediction remains more accurate.

The paper also reports approximately 13.1 seconds per predicted configuration versus 25.9 seconds for Vidur after profiling.

### Why this matters for CPU inference

CPU serving has a larger and more irregular configuration space than many single-GPU deployments:

- ISA path: AVX2, AVX-512, VNNI, AMX;
- thread count, SMT, and affinity;
- NUMA placement and weight replication;
- quantization format and packing;
- batch size and prompt/decode mix;
- memory-channel saturation;
- multi-instance versus socket-wide execution.

Exhaustively benchmarking each model, quantization, and topology is expensive. ServeCast suggests a better workflow:

1. microbenchmark the platform using a few representative shapes;
2. fit coefficients for compute efficiency, memory traffic, and runtime overhead;
3. substitute each candidate model’s explicit architecture and state size;
4. simulate workload traces and SLOs;
5. benchmark only the predicted Pareto frontier.

For EPYC, the model should be extended from a single aggregate memory bandwidth value to a topology-aware hierarchy:

- per-NUMA-node sustainable bandwidth;
- remote-socket bandwidth and latency;
- LLC/CCD residency effects;
- bandwidth sharing between concurrent instances;
- inter-socket reductions;
- page placement and migration.

The useful output is not merely predicted tokens/s. It should predict the boundary where increasing batch size changes the workload from bandwidth-bound to compute-bound, or where a socket-wide instance loses to several NUMA-local replicas.

### Caveats

- ServeCast is evaluated on GPUs, BF16 models, contexts up to 4,096 tokens, and vLLM. CPU kernels and long contexts may require additional terms.
- Cross-model transfer is on the same GPU and runtime. It does not establish transfer across different ISAs, backends, or kernel libraries.
- The evaluated models are dense and relatively small by current serving standards; MoE routing, recurrent state, sparse attention, speculative decoding, and disaggregated serving are not modeled.
- Mean percentage errors can hide large mistakes around admission thresholds or SLO cliffs.
- A model accurate for average TTFT/TPOT still needs validation for p95 and p99 latency.

**Verdict:** a substantive capacity-planning contribution. The most valuable idea is the separation of transferable runtime coefficients from explicit model/hardware parameters.

## 2. RebaseKV: overlap exact prefill with temporary stale-state decoding

**Importance: High for multi-agent serving**

[RebaseKV: Hiding Prefill Latency in Multi-Agent LLMs via Optimistic Cache Alignment](https://arxiv.org/abs/2611.35764), submitted November 26 and announced November 30, targets agent handoffs where most context is shared but a role prefix changes.

Exact prefix caching fails because the changed prefix invalidates downstream KV state. Full recomputation puts prefill directly on the next agent’s TTFT critical path. Reusing stale KV without correction is fast but can preserve the previous agent’s role and materially reduce accuracy.

RebaseKV uses an optimistic overlap:

1. position-adjust the previous agent’s cache;
2. start generating a short optimistic token window from inherited state;
3. build the exact new-prompt KV concurrently on the same GPU;
4. replay the optimistic tokens on the fresh cache;
5. continue from exact state.

The inherited cache only hides latency; it is not retained as the authoritative state.

### Reported results

In a five-agent GSM8K pipeline:

- foreground first-token latency falls from 135 ms to 46 ms, a 2.95× improvement;
- Qwen3-8B shows a reported 2.54× improvement;
- the exact prefill runs concurrently without a foreground stall in the evaluated configuration;
- replay costs about 28 ms;
- paired non-decode overhead is reported at roughly 0.4–0.7%.

The accuracy result needs careful reading. Making every handoff optimistic reduces Qwen2.5-7B GSM8K accuracy by a statistically significant 2.6 percentage points on avg@4. Routing a format-sensitive final decision-making agent through the exact path removes the observed difference in a smaller study. The method is therefore not universally accuracy-neutral; safe routing policy is part of the system.

### Practical implications for CPU and heterogeneous deployments

The general technique is **speculative state reuse with eventual exact repair**. It may be even more valuable when exact prefill runs on a separate resource:

- CPU drafts while a GPU constructs exact state;
- one NUMA node serves inherited state while another rebuilds;
- a decode pool emits early tokens while a prefill pool returns the authoritative cache;
- a local instance drafts while exact KV is fetched from a remote cache tier.

A viable implementation needs a latency inequality:

[
T_{exact prefill} leq K 	imes T_{optimistic decode}
]

where the optimistic window of (K) tokens must be long enough to hide the slowed concurrent prefill. If not, the request stalls before exact state is ready.

For EPYC, measure:

- concurrent prefill interference with optimistic decode;
- memory-bandwidth contention between the two paths;
- replay cost;
- local versus remote cache placement;
- mismatch rate by handoff type;
- p99 TTFT and total completion latency.

The scheduler should classify handoffs. Formatting, safety, routing, or final-answer agents should default to exact execution; intermediate brainstorming or retrieval agents may tolerate optimistic overlap.

### Caveats

- The main experiments use A100/A6000 GPUs and relatively short prefill times.
- Concurrent prefill slows from about 137–143 ms alone to 228–241 ms in the reported A6000 setup; overlap helps TTFT but consumes real device capacity.
- All-optimistic execution measurably reduces accuracy on the full GSM8K evaluation.
- The method assumes the optimistic window completes slowly enough to cover exact prefill but not so slowly that it removes the latency benefit.
- Multi-tenant continuous batching, preemption, prefix-cache eviction, and distributed KV transfer are not fully evaluated.

**Verdict:** a substantive latency-hiding pattern, but not free cache reuse. Production value depends on classifying which agent transitions can safely use optimistic state.

## 3. vLLM’s GPU suffix decoder adapts speculation to serving load

**Importance: High as a released serving improvement**

On November 30, vLLM published [Suffix Decoding on the GPU: Draft-Model-Free Speculation in Model Runner V2](https://vllm.ai/blog/2026-11-30-suffix-decoding-mrv2), documenting the implementation shipped in vLLM 0.34.

Suffix decoding needs no draft model. It finds earlier occurrences of the request’s current token suffix and proposes the continuation that followed them. The new implementation uses:

- a GPU kernel for matching against the request’s own history;
- a one-million-token default ring buffer of completed responses;
- two- and four-token hash indexes to find cross-request candidates;
- backward extension to verify actual suffix length;
- frequency voting over candidate continuations;
- online acceptance statistics to decide how many draft positions are worth verifying.

The previous implementation called a CPU suffix tree every step, requiring sampled tokens to return to the host and disabling asynchronous scheduling. The new path stays device-resident and keeps identical state on tensor-parallel ranks without extra collectives.

### The important result: verification depth must fall as concurrency rises

Fixed eight-token verification performs well for one request but becomes slower than no speculation at roughly 32 concurrent requests. Adaptive verification estimates acceptance by source, match length, and draft position, then trims slots whose expected benefit is below their batch-dependent verification cost.

For Qwen2.5-1.5B on an L4:

- the adaptive implementation reaches 5,104 output tokens/s at concurrency 256;
- no speculation reaches 4,181 tokens/s;
- the previous Arctic implementation reaches 3,502 tokens/s on its default backend;
- without adaptation, the new implementation reaches only 2,100 tokens/s.

For online Qwen2.5-7B serving, adaptive suffix decoding reports 1.22× throughput versus no speculation at concurrency 64, while fixed verification falls to 0.65×.

This is a useful correction to simplistic speculative-decoding benchmarks: acceptance length alone is not enough. Verification changes the target batch shape, so its cost rises when the server becomes compute-bound.

### CPU relevance

A CPU suffix matcher should not copy the GPU design literally. Host-side hash tables and suffix structures are natural on CPUs. The transferable ideas are:

- make drafting asynchronous with the target execution path;
- bound lookup cost independently of corpus size;
- learn acceptance online per workload/source;
- select verification depth from current batch cost, not a static (K);
- disable cross-request memory where tenant isolation is required.

For CPU serving, adaptive verification could use measured marginal cost curves for GEMV-to-GEMM transitions. At low concurrency, verifying more tokens amortizes weight reads. At high concurrency, the batch may already saturate vector compute or memory bandwidth, and additional speculative columns can lower goodput.

The cross-request corpus also creates an information-flow concern. vLLM notes that requests sharing the corpus can influence one another’s decode speed even though verification preserves the output distribution. Multi-tenant deployments should isolate corpora by tenant or set corpus capacity to zero.

### Caveats

- The reported implementation is NVIDIA GPU- and Triton-oriented.
- Benefits depend strongly on repetition: RL rollouts, code editing, agent loops, and templated output are favorable; open-ended chat is less predictable.
- The default cross-request corpus breaks strict seeded reproducibility because drafts depend on earlier requests.
- Adaptive verification requires an attention backend that supports variable-length replay through CUDA graphs.
- TTFT can increase by about one decode step even when TPOT improves.

**Verdict:** an important production engineering result. The advance is not suffix matching itself; it is removing host synchronization and adapting verification work to live server load.

## 4. Static-graph NPU study: the baseline can matter more than the tree

**Importance: Medium; useful methodology**

[Tree Speculative Decoding with In-Call KV Repair on a Commercial Static-Graph NPU](https://arxiv.org/abs/2611.35587) adapts tree verification to hardware where compiled query shape is fixed and the runtime owns physical KV layout.

The design packs repair rows and tree rows into one fixed 32-row call, uses per-token rotary tables and an ancestor mask, and repairs non-canonical KV positions during the next verification call.

On a Rebellions ATOM+ NPU:

- removing chunk-boundary replay improves the linear baseline from 59.3 to 92.3 tokens/s;
- the final tree verifier adds 12.2% on Qwen3-4B and 13.2% on Qwen3-8B over that stronger baseline;
- board energy/token falls by 10.0% and 11.1%.

The most valuable result is methodological: the baseline repair produced a 55.6% gain, much larger than the tree’s subsequent 12–13%. The paper also finds that changing compiled query shape alone changes floating-point outputs and caused one answer difference, independent of tree masking.

**Verdict:** hardware-specific, but rigorous. Any static-shape speculative-decoding report should publish verification shape, replay behavior, and numerical drift—not only acceptance and tokens/s.

## Recommended reading order

1. [ServeCast paper](https://arxiv.org/abs/2611.37708) — highest value for capacity planning and deployment search.
2. [vLLM GPU suffix-decoding engineering writeup](https://vllm.ai/blog/2026-11-30-suffix-decoding-mrv2) and [documentation](https://docs.vllm.ai/en/stable/features/speculative_decoding/suffix/) — most immediately deployable.
3. [RebaseKV paper](https://arxiv.org/abs/2611.35764) — read the concurrent timeline and paired accuracy tables, not only the TTFT headline.
4. [Static-NPU tree verification](https://arxiv.org/abs/2611.35587) — useful for baseline construction and numerical-correctness methodology.

## Bottom line

The most important change is that inference systems are beginning to **adapt decisions using lightweight models of their own execution**:

- ServeCast predicts deployment behavior from transferable timing coefficients.
- RebaseKV predicts that an exact cache will arrive before an optimistic window expires.
- vLLM estimates which speculative slots remain profitable at the current load.

For CPU inference, the highest-value next step is a ServeCast-like topology-aware model calibrated from ZenDNN microbenchmarks and hardware counters. Use it to predict when a workload crosses from memory-bound decode into compute-bound batching, and feed that prediction into adaptive speculative depth, NUMA placement, and multi-instance selection.