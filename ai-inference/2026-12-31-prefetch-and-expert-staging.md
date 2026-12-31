# AI inference systems briefing — December 31, 2026

**Since December 30:** I didn’t verify a new CPU inference breakthrough. Two engineering changes not covered in the previous briefing are worth testing: software prefetch for low-batch x86 speech-model decode, and a bounded host cache for disk-backed MoE expert weights. The former targets latency on a model that fits; the latter targets deployments where it doesn’t.

## CPU decode: prefetch can help before DRAM bandwidth is saturated

The December 27 [CrispASR engineering log](https://crispstrobe.github.io/CrispASR/HISTORY.html) describes a ggml change in that project that prefetches weights 2 KiB ahead in plain and packed layouts. On one four-vCPU Xeon setup, Qwen3-ASR 0.6B decode went from **22.6 to 15.9 ms/token** with plain weights, but only **19.0 to 16.7 ms/token** with packed weights. Whisper base showed no clear benefit. This is a useful controlled engineering result, not evidence of a general EPYC gain or a change in upstream llama.cpp.

**EPYC test:** Sweep prefetch distance with prefetch-off as the control, then repeat across thread counts and plain versus packed weights. Measure stalled cycles and memory-controller bandwidth together. If stalls fall without more bytes per token, the change is likely improving overlap; if added prefetch traffic hurts other replicas, keep it out of the default path.

## MoE deployment: budget host staging separately from device residency

The December 28 llama.cpp [b13758 preview](https://github.com/ggml-org/llama.cpp/releases/tag/b13758) adds a bounded host cache for routed expert weights backed by model storage. The [implementation and benchmark discussion](https://github.com/ggml-org/llama.cpp/pull/33248) is worth reading because the comparisons expose the trade-off: one contributor’s Apple M3 Pro experiment gained throughput at several device-cache sizes, but was effectively flat at 4 GiB and used roughly another half GiB of memory. The thread includes intermediate implementations; don’t treat those numbers as a release benchmark.

**Deployment test:** Compare the tagged build against the mmap baseline at equal total memory budgets, counting file-backed pages and staging buffers, not just RSS. Replay both stable and shifting expert routing; record major faults, device-cache misses, storage bytes per generated token, and p99 inter-token latency. Unlike yesterday’s Cardea work on request KV, this is about immutable weights competing for memory and I/O. Read the CrispASR log first for CPU kernel work, and the llama.cpp PR first if model fit is the blocker.
