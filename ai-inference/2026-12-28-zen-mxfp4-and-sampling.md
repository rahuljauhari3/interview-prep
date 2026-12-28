# AI inference systems briefing — December 28, 2026

**What changed since the December 25 briefing:** vLLM v0.36.0 is the release worth testing on EPYC. It adds upstream Zen MXFP4 serving through zentorch and makes host KV offload easier to measure. Separately, llama.cpp’s December 27 preview removes work from the sampling path. Neither release establishes a portable end-to-end speedup.

## 1. vLLM v0.36.0: upstream MXFP4 on Zen and better host-cache visibility

The December 25 [v0.36.0 release notes](https://github.com/vllm-project/vllm/releases/tag/v0.36.0) list [Zen MXFP4 serving via zentorch](https://github.com/vllm-project/vllm/pull/64429) and [CPU compressed-tensors support for FP8 W8A16 and MXFP4 W4A16](https://github.com/vllm-project/vllm/pull/72418). This is a deployment milestone, distinct from the ZenDNN 6.1 DA8W4 path discussed Friday: W4A16 uses 16-bit activations, so the two paths should not be treated as interchangeable benchmarks.

**EPYC test:** Compare the same checkpoint with and without the Zen path where both are supported; use BF16 as a separate quality baseline. Verify dispatch and measure packed resident bytes, memory-controller reads per generated token, and p99 inter-token latency across decode batch sizes. Repeat with socket-local replicas and a cross-socket configuration. A four-bit checkpoint buys little at runtime if expansion or remote reads erase the bandwidth savings.

The same release adds fine-grained hits for lazy CPU offload, coalesces adjacent hit ranges, and exposes resident, retained, hint, and drop metrics. That is incremental engineering with practical value: pair the new counters with **restored bytes and p99 resumed-turn TTFT**. A hit-rate gain can still hurt latency if it puts more traffic on the restore path. Read the release’s CPU and KV-offload sections first; compare under the same cache budget and replay trace.

## 2. llama.cpp: a cheaper top-k path for small models

The December 27 [b13735 preview](https://github.com/ggml-org/llama.cpp/releases/tag/b13735) selects top-k candidates directly from logits where possible, including tied-logit cases. Its release note reports **486 → 105 µs per position** for FP16-rounded Gemma 3 270M logits at k=40. That is a sampling microbenchmark, not a decode throughput result.

**Why it matters:** For small models and CPU drafters, sampler overhead can become visible once the forward pass is cheap. Profile sampling separately from model execution and check fast-path eligibility with your actual sampling chain. Test ties, fixed seeds, and fallback behavior before attributing any end-to-end win to the sampler. Start with the vLLM release for deployment; read the llama.cpp change if sampling is already visible in your profile.
