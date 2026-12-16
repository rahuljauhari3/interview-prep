# AI inference systems briefing — December 16, 2026

## Executive delta

Two developments are worth carrying forward since the previous briefing:

1. **[Estimating LLM Serving Latency Near and Beyond the Training Data](https://arxiv.org/abs/2612.25078)**, submitted December 15, tests how well analytical and learned models predict TPOT on unseen accelerators, model families, and deployment configurations. Its most useful result is negative: a learned correction that performs well near its training distribution can fail badly on a different serving regime. One short calibration run on the target NVIDIA GPU reduces median error below 7% in every blind NVIDIA test, while the corresponding AMD MI350X error remains 21.7–23.3%.
2. **[Downshift: Workload-Adaptive LLM Serving with Dynamic KV Precision](https://arxiv.org/abs/2612.18060)**, announced December 14 but omitted from yesterday’s briefing, turns KV precision into a runtime control variable. It lowers the precision of active requests under memory pressure instead of immediately preempting them, then writes new pages at higher precision after pressure falls.

The shared theme is that static configuration is increasingly the wrong abstraction. Hardware latency models need online calibration; KV representations need runtime adaptation. For CPU inference, the practical implication is not to copy the GPU mechanisms literally, but to expose equivalent control knobs—quantization, placement, batching, thread count, and kernel choice—to a measurement-driven controller.

| Development | Importance | Direct CPU relevance | Assessment |
|---|---:|---:|---|
| ServeRoofline cross-hardware validation | High | High methodologically | Substantive measurement study |
| One-run target calibration | Very high | Very high | Immediately transferable to EPYC |
| Downshift dynamic KV precision | High | Medium-high | Strong systems idea; GPU implementation |
| Headline SLO reductions | Workload-specific | Low as portable numbers | Require independent reproduction |

## 1. Cross-hardware performance prediction fails by deployment regime, not only device identity

**Importance: High for capacity planning and hardware selection**

The ServeRoofline study compares two approaches to TPOT prediction:

- a roofline-style analytical bound derived from public hardware specifications;
- learned corrections trained on measured serving runs.

The authors evaluate 3,286 public InferenceX runs, then conduct blind tests using 866 new runs across eleven GPUs from NVIDIA and AMD, released as **ServeRoofline-Bench**. They hold out individual GPUs, GPU families, models, and attention designs to test extrapolation rather than interpolation.

Near the training distribution, learned methods achieve median TPOT error of 11.7–12.4%, versus 68.5% for the raw analytical bound. That initially makes the learned correction look clearly superior.

The result reverses on the authors’ new measurements: a correction trained only on InferenceX overestimates latency on roughly nine out of ten runs. The important distribution shift is not simply “new GPU.” Most InferenceX examples use large models over four or eight GPUs and operate far below the theoretical roofline, while the new runs commonly use one or two GPUs and approach the bound more closely.

This means a model can know the accelerator and model family yet still extrapolate poorly because the target deployment occupies a different utilization regime.

### Why this matters in practice

Performance databases often represent a deployment with categorical fields such as:

```text
hardware + model + precision + batch size + sequence length
```

ServeRoofline suggests that this is incomplete. A useful predictor also needs features describing how the deployment relates to the machine’s limits:

```text
measured_latency / analytical_bound
memory_bandwidth_utilization
compute_utilization
communication_fraction
locality_and_parallelism_regime
```

Two configurations on the same processor can belong to different prediction regimes if one is memory-bound and local while the other is synchronization-bound or dominated by remote traffic.

## 2. One calibration run is more valuable than a large but mismatched corpus

**Importance: Very high for EPYC deployment work**

The most operationally useful result is the effect of one short run on the target device. Rescaling the analytical bound with that measurement produces median error below 7% in every blind NVIDIA test. Error on AMD MI350X remains 21.7–23.3%, which is materially worse and a warning against treating calibration as universally solved.

Adding 530 new runs to the training data also lowers median error from 63.0% to 11.5% on three GPUs excluded from training, provided the evaluated models are represented in the expanded data.

The engineering lesson is a hierarchy of trust:

1. use the analytical model to define a physical envelope;
2. use historical measurements to predict relative behavior;
3. run a small target-system calibration before making capacity or procurement decisions;
4. retain uncertainty intervals when the architecture or execution regime is underrepresented.

For an EPYC serving stack, calibration should not be a single arbitrary request. Use a compact basis covering the dominant bottleneck transitions:

| Calibration point | What it identifies |
|---|---|
| Batch 1, short context | launch, framework, and single-stream overhead |
| Batch 1, long context | KV-read and attention behavior |
| Moderate batch, short context | GEMM efficiency and thread scaling |
| Moderate batch, long context | sustained DRAM-bandwidth ceiling |
| Cross-NUMA placement | remote-memory and synchronization penalty |

A CPU predictor can start with:

```text
predicted_step_time = max(
    operations / effective_compute_rate,
    local_bytes / local_bandwidth
      + remote_bytes / remote_bandwidth
) + synchronization_cost + runtime_overhead
```

The calibration run should fit the effective rates and fixed costs, not replace the physical model with an unconstrained regression.

## 3. The study is useful, but it is not yet a universal serving oracle

**Importance: High for interpreting the claims**

### Strong evidence

- The evaluation explicitly tests held-out devices, GPU families, models, and attention designs.
- Blind measurements are separated from the public training corpus.
- Results include AMD MI350X rather than silently generalizing from NVIDIA.
- The benchmark and [ServeRoofline implementation](https://github.com/ymoslem/ServeRoofline) are released.
- The paper reports where learned correction hurts, not only where it wins.

### Limitations

- The evaluated hardware is accelerator-centric; there is no multisocket CPU serving validation.
- TPOT is the primary target. TTFT, queueing delay, preemption, and P99 behavior require separate models.
- Synthetic prompts preserve controlled shapes but do not reproduce every scheduler and prefix-reuse pattern.
- A calibration factor can become stale after runtime, kernel, firmware, topology, or power-policy changes.
- The MI350X result shows that one-run calibration can still leave errors above 20%.
- Predicting isolated or lightly loaded TPOT is not equivalent to predicting goodput under an SLO.

**Assessment:** this is a rigorous and useful measurement contribution. Its main advance is not a universally accurate predictor; it is evidence about when prediction methods fail and how cheaply they can be recalibrated.

## 4. Downshift makes KV precision a live scheduling primitive

**Importance: High for burst tolerance**

Conventional engines typically select one KV datatype at startup. If arrivals or unexpectedly long generations fill the KV cache during execution, the engine can admit fewer requests, offload state, or preempt running work.

Downshift adds another option: reduce the precision of existing KV state while requests remain active.

Its design includes:

- a nested INT8 representation that can free memory in place by dropping low-order bits;
- a mixed-precision attention kernel that keeps the batch under one CUDA graph;
- high-precision allocation for newly written pages after pressure subsides;
- optional deferred verification using spare compute.

Implemented on vLLM 0.26, Downshift reports a 54% lower latency-SLO miss rate than static FP8 KV and an 89% reduction relative to BF16 KV across five models and three workloads on RTX PRO 6000, H100, and H200 GPUs. For an agentic Qwen3-8B workload, the reported miss rate falls from 27% with FP8 offloading to 1% under the same host-memory budget.

These are meaningful within-paper results, but the exact ratios should not be projected to CPU serving. The portable contribution is the control policy:

```text
memory pressure rises
  -> lower representation cost for selected active state
  -> avoid or delay preemption
  -> restore higher precision for future state when pressure falls
```

## 5. CPU adaptation should choose among precision, placement, and recomputation

**Importance: Very high for a ZenDNN-style runtime**

On CPUs, lower KV precision can reduce DRAM traffic and enlarge the effective cache, but it can also lose if unpacking, dequantization, or mixed-format attention lacks an efficient vectorized kernel.

The controller therefore needs to compare several actions:

```text
action ∈ {
  keep_local_high_precision,
  quantize_local,
  move_remote_or_to_cxl,
  evict_and_recompute,
  preempt_request
}
```

For each candidate action, estimate:

```text
cost = conversion_time
     + future_kv_read_time
     + topology_penalty
     + recomputation_risk
     + quality_or_verification_cost
     + interference_to_active_requests
```

This connects Downshift to yesterday’s Premix result. Premix says dependent cache objects should be managed as jointly usable restore points. Downshift says their physical representation may change dynamically. A CPU implementation should adapt the complete restore point consistently rather than quantizing one state class while leaving the matching recurrent checkpoint unusable or expensive.

### Kernel implication

Dynamic precision is credible only if the runtime has kernels that consume the compressed representation directly. Otherwise the system saves capacity but pays repeated conversion cost on every decode step.

For AVX-512 or AMX systems, benchmark at least:

- packed INT8 KV consumed directly by attention;
- INT8-to-BF16 expansion into a reusable scratch buffer;
- per-block versus per-head scales;
- mixed-precision blocks within one request;
- the cost of in-place downshift under active decode;
- local versus remote NUMA placement at each precision.

## 6. A combined experiment worth running

The strongest near-term prototype is an online controller that uses a calibrated service-time model to choose KV state actions.

### Inputs

- free bytes per NUMA node;
- local and remote bandwidth pressure;
- active-request context lengths;
- latest usable restore point per request;
- KV precision and conversion cost;
- measured TPOT and P99 inter-token latency;
- queue depth and arrival burst estimate.

### Decisions

- retain BF16/FP16 locally;
- downshift selected restore points to INT8;
- demote state to remote DRAM or CXL;
- evict state and accept recomputation;
- reduce admission or preempt as a last resort.

### Experimental design

Run alternating steady and burst phases, with unpredictable output lengths. Compare:

1. fixed high-precision cache;
2. fixed INT8 cache;
3. static local/remote tiering;
4. pressure-triggered dynamic precision;
5. calibrated cost-based selection across precision and placement.

Report throughput and average latency, but optimize against:

- P99 TTFT;
- P99 TPOT;
- SLO miss rate;
- request preemptions;
- recomputed tokens;
- local and remote bytes read;
- conversion time;
- quality delta or verification rate;
- prediction error before and after calibration.

The critical question is not whether INT8 KV is faster in isolation. It is whether changing precision at runtime prevents a nonlinear latency collapse under burst pressure without moving the bottleneck into dequantization or remote memory.

## Recommended reading

1. [Estimating LLM Serving Latency Near and Beyond the Training Data](https://arxiv.org/abs/2612.25078) — read the holdout methodology, blind-test results, and calibration analysis first.
2. [ServeRoofline code](https://github.com/ymoslem/ServeRoofline) — useful as a starting point for adding CPU and NUMA-aware terms.
3. [ServeRoofline-Bench](https://huggingface.co/datasets/ymoslem/ServeRoofline-Bench) — treat it as an estimator benchmark, not a hardware leaderboard.
4. [Downshift](https://arxiv.org/abs/2612.18060) — focus on the nested representation, mixed-precision attention path, pressure controller, and quality evaluation.
5. [Premix](https://arxiv.org/abs/2612.17776) — yesterday’s main paper; combine its restore-point dependency model with dynamic precision decisions.

## Bottom line

The important change today is not another isolated kernel speedup. It is stronger evidence for **calibrated, runtime-adaptive inference systems**.

ServeRoofline shows that a sophisticated learned latency correction can be worse than a simple physical bound after a deployment-regime shift. A small target-system measurement often repairs much of that error, but the AMD results show that calibration uncertainty must remain explicit.

Downshift shows that KV precision need not be frozen at engine startup. Under burst pressure, representation can become a scheduling action alongside eviction, offload, and preemption.

For CPU inference, the useful synthesis is:

```text
physical model
  + small target calibration
  + live NUMA and bandwidth telemetry
  + dynamic precision/placement decisions
  = controller that adapts before tail latency collapses
```

The highest-value next step is to build this controller around end-to-end saved service time—not cache bytes, theoretical bandwidth, or microkernel throughput in isolation.
