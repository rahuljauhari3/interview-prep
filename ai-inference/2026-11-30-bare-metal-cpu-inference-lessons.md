# AI inference systems briefing — November 30, 2026

## Executive view

No major new peer-reviewed or preprint systems result appeared over the weekend beyond the work covered on November 27. One open engineering project is nevertheless highly relevant to CPU inference: [llm.asm](https://github.com/alesha-pro/llm.asm), a specialized Qwen3-0.6B Q8_0 runtime implemented in x86-64 assembly and benchmarked on an AMD EPYC 7642.

The repository reports:

- **18–36% faster decode than llama.cpp** for its Linux-hosted AVX2 path across 1–40 threads;
- **31–54% faster decode than the same llama.cpp comparison** for its bare-metal/KVM path across 1–16 vCPUs;
- another roughly **10% over its Linux path** from the bare-metal configuration, attributed primarily to 2 MiB huge-page identity mapping;
- deterministic output across thread counts and 64/64 greedy-token agreement with a PyTorch reference.

This is substantive, inspectable engineering—not a general new inference architecture. The performance result combines a model-specific runtime, a different weight container, fused AVX2 kernels, head-major KV layout, parallel GQA, static memory planning, and huge pages. The evidence does **not** establish that removing Linux gives a general 54% inference improvement.

| Question | Assessment |
|---|---|
| Is the implementation real and available? | Yes; source, build scripts, weight exporter, and verification harnesses are public |
| Is the CPU result interesting? | Yes; 18–36% over llama.cpp from the Linux build is the cleanest comparison |
| Does bare metal explain the full gain? | No; most of the gain already exists in the specialized Linux runtime |
| Is it production-ready? | No; one small model, one quantization path, limited hardware and serving functionality |
| Most transferable lesson | Specialize the complete decode data path and remove generality-induced memory/layout costs before blaming the OS |

## llm.asm: what actually changed

[llm.asm](https://github.com/alesha-pro/llm.asm) implements the complete Qwen3-0.6B inference path without a general tensor runtime. The relevant pieces include:

- Q8_0 weights in a custom contiguous `.asmbin` format;
- AVX2/FMA/F16C kernels;
- an optional INT8×INT8 path using `vpmaddubsw` and `vpmaddwd`;
- FP16 block scales converted through `vcvtph2ps`;
- fused QKV and gate/up projections;
- contiguous head-major KV-cache layout;
- parallel grouped-query attention;
- raw Linux `clone` and `futex` threading in the hosted build;
- a static memory arena with no allocator in the token path.

A second build boots as a minimal Multiboot x86-64 kernel under KVM or suitable hardware. It enables AVX2, starts additional cores through APIC, receives model weights as an initrd, and identity-maps the working address space with 2 MiB pages.

The runtime binary is approximately 15 KB on Linux and 25 KB for the current bare-metal build. Those sizes exclude the roughly 614 MiB quantized model and the runtime arena. Binary size is therefore an implementation-complexity result, not a model-footprint result.

## Reported EPYC measurements

The repository reports Qwen3-0.6B Q8_0 decode on an AMD EPYC 7642 with 47 cores online. Tests use a 34-token prompt, 64 generated tokens, and three-run averages.

| Threads | llama.cpp Q8_0 | llm.asm Linux, optimized | Relative gain | Bare-metal/KVM |
|---:|---:|---:|---:|---:|
| 1 | 16.63 tok/s | 20.70 tok/s | +24.5% | 23.67 tok/s |
| 4 | 51.08 tok/s | 69.24 tok/s | +35.6% | 78.89 tok/s |
| 8 | 80.79 tok/s | 103.64 tok/s | +28.3% | 118.08 tok/s |
| 16 | 103.03 tok/s | 121.86 tok/s | +18.3% | 134.94 tok/s |
| 24 | 104.11 tok/s | 123.72 tok/s | +18.8% | 132.90 tok/s |
| 32 | 103.82 tok/s | 122.51 tok/s | +18.0% | 133.75 tok/s |
| 40 | 105.08 tok/s | 125.86 tok/s | +19.8% | Not reported |

The cleanest systems comparison is **llm.asm Linux versus llama.cpp Linux**. It keeps the operating system constant and shows that a narrow, model-specific runtime can outperform a general engine by 18–36%.

The bare-metal column is useful as a second experiment. It is about 10–14% faster than the optimized Linux build at the reported thread counts. The project attributes this increment mainly to 2 MiB huge-page identity mapping, but it does not isolate every difference between the hosted and bare-metal execution environments.

## Why the result matters in practice

### 1. Generality has a measurable CPU cost

llama.cpp supports many architectures, quantization formats, backends, dynamic batch shapes, model metadata, and deployment modes. llm.asm supports one tightly specified execution graph. That lets it choose:

- one physical weight layout per kernel;
- fixed offsets instead of general tensor descriptors;
- fused projections without graph dispatch;
- a KV layout matched to GQA access;
- static buffers and predictable synchronization.

For a ZenDNN-style backend, the lesson is not to rewrite the stack in assembly. It is to identify where general tensor abstractions survive into the hot path and prevent whole-model specialization.

Candidate targets include:

- packing Q/K/V and gate/up weights into a shared decode-oriented layout;
- generating a model-specific execution plan at load time;
- folding scale conversion and residual operations into the consuming kernel;
- selecting KV layout from attention topology rather than using a universal page format;
- allocating all steady-state decode workspaces up front;
- replacing per-operator scheduling with a fused layer-level executor.

### 2. Huge pages deserve an explicit inference benchmark

Decode repeatedly streams weights and touches KV state. Translation overhead can matter when the working set spans hundreds of megabytes or multiple gigabytes.

The reported bare-metal increment motivates a controlled Linux experiment:

1. default 4 KiB pages;
2. transparent huge pages;
3. explicit 2 MiB hugetlb pages;
4. 1 GiB pages where allocation and NUMA placement permit;
5. identical thread affinity and first-touch placement.

Measure:

- DTLB load misses and page walks;
- cycles stalled on translation;
- local and remote DRAM reads;
- tokens/s and energy/token;
- allocation failure and fragmentation behavior;
- p99 latency during concurrent requests.

A result under KVM should also distinguish guest huge pages from host backing. Identity mapping inside the guest does not guarantee the host uses equivalent large mappings.

### 3. Scaling plateaus expose the real bottleneck

Both engines flatten well before all 47 online cores are useful. llm.asm peaks near 40 threads in Linux and around 16 vCPUs in the reported bare-metal configuration.

That is consistent with a small Q8 model becoming memory-bandwidth- or synchronization-bound. More threads stop helping once weight streaming saturates available channels or parallel overhead approaches the remaining compute time.

For EPYC optimization, the relevant study is per CCD, NUMA node, and memory channel—not only total socket thread count. Benchmark:

- one instance per CCD or NUMA domain;
- replicated weights with local allocation;
- one cross-domain instance;
- SMT on and off;
- interleaved versus first-touch weight placement.

A general server may achieve higher aggregate throughput by running several locality-contained instances instead of one socket-wide decode.

## What is genuinely important versus promotional

### Substantive

- The source is public and small enough to audit.
- The Linux-hosted comparison shows a material improvement without relying on the bare-metal claim.
- Numerical checks include cosine similarity against reference logits, greedy-token agreement, and deterministic output across thread counts.
- The design demonstrates the cumulative value of layout, fusion, static planning, and threading specialization.
- The benchmark uses an AMD EPYC CPU, making it unusually relevant to server-class CPU inference work.

### Incremental or overstated

- “Up to 54% faster because Linux was removed” is not supported by the comparison structure. The optimized Linux build already provides most of the gain.
- The 25 KB operating-system figure excludes model weights and the roughly 449 MiB arena.
- Qwen3-0.6B with a 2,048-token default context is not representative of production-scale models or long-context serving.
- The runtime lacks continuous batching, paged KV, prefix reuse, cancellation, structured output, observability, fault isolation, and multi-tenant scheduling.
- Only one main CPU and short generation runs are reported; no confidence intervals, power measurements, or independent native-speed reproduction are available.
- The custom model container is about 9.5 MiB larger than the compared GGUF checkpoint, so storage formats are similar but not identical.

## Recommended reproduction plan

For a rigorous EPYC reproduction, use the public [llm.asm repository](https://github.com/alesha-pro/llm.asm) but avoid beginning with the bare-metal image.

### Phase 1: reproduce the Linux comparison

Pin:

- exact repository commit;
- exact llama.cpp commit and build flags;
- compiler or assembler versions;
- CPU governor and frequency settings;
- NUMA placement;
- model export command;
- prompt and output token counts.

Run at least 20 timed iterations after warm-up. Report median, p95, and dispersion rather than only a three-run mean.

### Phase 2: isolate the gain

Ablate one feature at a time:

| Feature | Measurement objective |
|---|---|
| FAST_Q8 INT8×INT8 kernel | Arithmetic-path gain |
| Fused QKV and gate/up | Dispatch and memory-traffic reduction |
| Head-major KV | Attention locality |
| Parallel GQA | Thread scaling |
| FP16 block scales | Conversion and bandwidth tradeoff |
| Static arena | Allocation and address stability |
| Huge pages | TLB and page-walk reduction |

Use `perf stat`, IBS where available, and memory-bandwidth counters. The most useful metrics are cycles/token, instructions/token, LLC misses/token, DTLB walks/token, and bytes read/token.

### Phase 3: test whether the result survives realism

Increase:

- prompt length;
- generated length;
- concurrent sequences;
- model size;
- context capacity;
- sampling complexity.

Then add the serving features that a production engine needs. This will reveal how much of the specialized advantage remains after batching, cancellation, dynamic sequence lengths, and page-based KV management are introduced.

## Worth reading

1. [llm.asm repository and benchmark methodology](https://github.com/alesha-pro/llm.asm) — primary source, code, measurements, and build instructions.
2. [Linux-hosted Qwen3 inference implementation](https://github.com/alesha-pro/llm.asm/tree/main/01-qwen3-inference) — focus on the optimized Q8 path and threading.
3. [Bare-metal implementation](https://github.com/alesha-pro/llm.asm/tree/main/02-baremetal-os) — useful for the memory-map and huge-page experiment, not as a production deployment template.

## Bottom line

The weekend result is best understood as a **whole-runtime specialization study**. It shows that, for a fixed small model, a carefully aligned weight format, fused AVX2 decode path, KV layout, static memory plan, and minimal threading runtime can outperform a mature general engine by roughly 18–36% on Linux. Huge-page bare-metal execution adds a further reported increment, but removing Linux is not the primary result.

For production CPU inference, the actionable next step is to reproduce the Linux comparison and ablate the sources of gain. If model-specific load-time planning, fused projections, and explicit huge-page-backed NUMA-local arenas recover most of the improvement inside a normal serving stack, that would be far more valuable than the novelty of a 25 KB bootable runtime.