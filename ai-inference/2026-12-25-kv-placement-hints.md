# AI inference systems briefing — December 25, 2026

I didn’t verify a new CPU kernel or benchmark result since December 24 that would change an EPYC deployment decision. The most useful addition is a recent paper on **predicting when an agent will need its KV cache back**. It complements yesterday’s Perry result: Perry reduces interference while restoring KV; this paper asks which KV should be kept closer in the first place.

## Research pick: model hints for KV placement

In [Model as Inference Advisor](https://arxiv.org/abs/2612.33167) (submitted December 20), Huang et al. use structured hints from the serving model to inform hierarchical KV-cache scheduling. The premise is that the same tool can return quickly or slowly depending on the task, so tool identity and request history alone can miss useful context. On Terminal-Bench, the authors report reductions of up to 28.7% in mean time to first token and 9.1% in mean job completion time versus their vLLM baseline. The smaller job-level gain is the more relevant number for an agent deployment. These are preprint results on one benchmark, not evidence of p99 gains or robustness under overload.

**What I’d test:** Replay tool-return traces against recency, a per-tool return-time predictor, and model hints under the same host-memory budget. Keep hints advisory: a bad prediction should cost a cache miss, not pin pages indefinitely or bypass admission control. Measure p99 resumed-turn TTFT and whole-job latency alongside bytes moved speculatively, useful prefetch rate, and pinned-memory occupancy per NUMA node. Include bursty returns and deliberately wrong hints. If a cheap predictor captures most of the gain, use it before adding a model-dependent serving contract.

## CPU deployment reference: qualify the backend, not just the precision

AMD’s [ZenDNN 6.1 engineering note](https://www.amd.com/en/developer/resources/technical-articles/2026/performance-qualified-fp16-inference-and-expanded-quantization-o.html) (December 3; background, not a new release today) is the more relevant read for immediate EPYC work. It documents the move from functional to performance-qualified FP16 on sixth-generation EPYC, dynamic A8/W4 support for dense and MoE models, and CPU speculative decoding in the supported vLLM stack. Treat that as a list of paths to validate, not a portable speedup claim.

For a rollout, confirm the dispatched kernel, then compare BF16, FP16, and A8/W4 at matched quality on the target SKU. Separate cold packing from steady-state serving, low-batch decode from batched prefill, and one NUMA-local replica from a cross-socket configuration. For speculation, report accepted output tokens per second at the same p99 inter-token latency target; acceptance rate alone does not tell you whether drafting and verification pay for themselves.

**Reading priority:** Read the MIA paper if cache placement is your bottleneck; read the ZenDNN note first if you’re deciding what to benchmark on EPYC. Neither changes a production default without a matched workload test.
