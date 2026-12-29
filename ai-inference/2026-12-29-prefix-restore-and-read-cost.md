# AI inference systems briefing — December 29, 2026

**Since December 28:** The most actionable upstream change I found is a llama.cpp fix that prevents some restored conversations from silently paying for full prefill. It is a targeted serving fix, not a faster attention kernel. The companion CPU research read is TileKV, an earlier December preprint that asks how expensive a prefix hit is even when reuse works.

## llama.cpp: full sliding-window state now survives slot save and restore

The December 28 [b13791 preview](https://github.com/ggml-org/llama.cpp/releases/tag/b13791) changes both cell recycling and serialization under `--swa-full`. Previously, the runtime allocated a full-size sliding-window cache but could still recycle or omit older cells. A restored conversation that branched before the live window could therefore fall back to full reprocessing. The [change and regression test](https://github.com/ggml-org/llama.cpp/pull/34469) preserve those cells without changing the attention mask.

**Deployment implication:** A cache hit on a prefix index is not proof that the state needed to resume from that prefix still exists. Replay saved conversations that branch both inside and outside the window. Log reused versus recomputed prompt tokens, p99 time to first token, serialized bytes, and restore time under a fixed memory budget. Full retention is worth enabling only when avoiding recompute pays for the extra memory and I/O on your traffic.

## Research read: TileKV treats prefix hits as bandwidth work

[Rearchitecting the KV Cache for On-CPU LLM Serving](https://arxiv.org/abs/2612.12029), submitted December 7, is background rather than a new publication today. It tackles repeated reads of cached prefixes, stores INT8 KV that the matrix engine can consume without widening at each read, and schedules steps using estimated cache-read time to protect decode latency. The authors report up to 48.3× goodput over their vLLM baseline on Intel AMX. That is a reported peak for SLO-constrained goodput, not a kernel speedup or an EPYC result.

**EPYC transfer test:** At fixed hit rate and model precision, vary suffix length and the mix of resumed prefills and live decodes. Compare baseline attention, prefix-read reuse, and direct INT8 consumption where supported. Track DRAM bytes per resumed request, conversion time, p99 time per output token, and requests meeting both latency targets. If INT8 saves capacity but adds conversion to the hot loop, test read reuse on its own before changing the cache format.

**Read first:** the llama.cpp regression test if you operate slot persistence; TileKV if warm-prefix requests still saturate socket bandwidth. The practical distinction is whether a hit avoids recomputation at all, and then how much reading the retained state actually costs.
