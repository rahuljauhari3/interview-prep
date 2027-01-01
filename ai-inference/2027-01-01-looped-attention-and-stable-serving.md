# AI inference systems briefing — January 1, 2027

**Since December 31:** llama.cpp v1.3.0 gives operators a stable tag for several recently previewed changes. The strongest research read is ROLM, a December 29 preprint not covered in the last briefing: it reduces repeated KV reads in looped models by approximating attention on most passes. Neither is a measured EPYC speedup.

## Research: shared weights don’t eliminate repeated KV reads

[Read Once, Loop Many](https://arxiv.org/abs/2612.46794) addresses a different problem from sharing packed weights between execution slots. Even when cached keys and values are unchanged across loops, changing queries make naïve attention-output reuse inaccurate. ROLM uses full attention on selected passes and, on others, scores context chunks and recomputes attention for the most promising chunk. The authors report attention traffic at 15% of baseline and 3.3× faster decode steps on Huginn, plus 1.7× on Dory2.0-4B at 128K context. These are preprint results for an approximate method, not bitwise equivalence or a speedup for arbitrary looped architectures.

**EPYC test:** First measure DRAM bytes per output token for exact attention with NUMA-local KV, including contexts that spill beyond LLC. Then compare chunk reuse at matched context and batch sizes, tracing router cost and p99 inter-token latency. Include long-context retrieval cases where evidence moves between chunks. If KV rereads are not the bottleneck, or the quality regression is unacceptable, keep exact attention.

## Deployment: llama.cpp v1.3.0 is a stable test target

The December 31 [v1.3.0 release](https://github.com/ggml-org/llama.cpp/releases/tag/v1.3.0) rolls up the disk-backed MoE host tier discussed yesterday, plus mapped-file sparse-KV offload, persistent server prompt caching, and shared-prefix/preemption scheduling. The news is the stable release, not a second MoE-cache advance. Expert weights and request KV are distinct, but their disk-backed paths can compete for the same storage bandwidth.

**Rollout test:** Pin the tag and enable one feature at a time. On a mixed workload with expert misses and resumed long prompts, compare p99 time to first token, p99 inter-token latency, and NVMe queue time against an equal-memory baseline. Then enable both tiers to check for interference. Read ROLM for the algorithm; read the release’s Core and Server notes for what to canary.
