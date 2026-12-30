# AI inference systems briefing — December 30, 2026

**Since December 29:** The strongest research addition is Cardea: admit whole agent tasks against their KV footprint before their worker calls fan out. The most useful upstream change is a llama.cpp/OpenVINO fix for host-side blocking that device timers missed. Neither is a new EPYC kernel result.

## Cardea: queue tasks before they occupy KV

In [Thrashing in the KV Cache: Load Control for Multi-Agent LLM Serving](https://arxiv.org/abs/2612.45137), submitted December 28, the authors compare call-level scheduling with task-level admission on unmodified vLLM. A task waiting before admission holds no KV; a partly executed task can already occupy cache while its workers run and its final aggregation call waits. Reordering individual calls can change who waits without reducing the working set. Cardea caps in-flight tasks using cache capacity and estimated per-task KV footprint.

With bursty arrivals and a 2 GiB KV budget, the authors report **20.5 percentage points more tasks meeting all latency targets** on average across eight workload seeds, and **97% fewer preemptions** versus FCFS. This is a bounded preprint result, not a fleet-wide capacity estimate. Yesterday’s llama.cpp fix addressed state that should survive a restore; Cardea addresses how much state the system should admit in the first place.

**EPYC experiment:** Compare a fixed task cap with estimated KV-byte admission per NUMA-local replica. Replay identical bursts, including underestimated fan-out. Measure p99 job latency from initial arrival—including time at the admission gate—plus recomputed prompt tokens and remote DRAM reads. Otherwise, queueing outside the engine can look like a speedup without improving the user’s wait.

## llama.cpp/OpenVINO: device timings missed a host lock

The December 30 [b13812 preview](https://github.com/ggml-org/llama.cpp/releases/tag/b13812) skips a shared compilation mutex on cached static NPU executions when there are no restored host weights to release. Previously, a cached decode could finish on-device and still wait behind another context’s compilation, after the inference timer stopped. The release validates the fix with deliberately induced contention; its two-second watchdog is not a production latency measurement.

**Why it matters:** For mixed CPU/accelerator workers, put separate spans around device completion, host cleanup, and response emission. Test warm traffic while another model compiles or packs weights. Read Cardea first for capacity planning; read the OpenVINO release for a concrete example of diagnosing tail latency that kernel profiling cannot see.
