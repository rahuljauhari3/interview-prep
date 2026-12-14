# AI inference systems briefing — December 14, 2026

## Executive delta

The most useful addition since Friday’s KVCC briefing is **[Understanding the Effectiveness and Limitations of Resource-Aware Routing in LLM Serving](https://arxiv.org/abs/2612.13943)**.

The paper introduces **PressureCache**, an experimental router combining:

- estimated KV-prefix locality;
- current inference load;
- operating-system measurements of external CPU pressure.

The important result is negative. External CPU pressure changed **16.7%–30.0% of routing decisions**, but only one of four primary comparisons met the paper’s predefined latency-improvement criteria. Equivalent routing policies also showed substantial run-to-run P95 variability: 3.6% for Qwen2.5-7B and 12.5% for Mistral-7B. genui{"citation":{"ref":"turn706766961view0"}}

This matters because resource-aware routing is intuitively attractive: avoid an instance whose host CPUs are busy. The paper shows that three separate claims must be established:

1. the telemetry detects contention;
2. the router responds appropriately;
3. the response improves end-to-end latency after accounting for lost cache locality, redistributed load and execution variance.

Demonstrating the first two does not prove the third.

| Finding | Importance | CPU relevance | Assessment |
|---|---|---:|---|
| CPU pressure changes routing | Medium | Direct | Mechanism works |
| Latency improvement is inconsistent | High | Direct | Strong warning against heuristic claims |
| Policy-equivalent P95 varies by 3.6%–12.5% | High | Direct | Requires repeated statistical evaluation |
| Uncached-token load beats request count conceptually | High | Direct | Better load unit, still incomplete |
| Pressure penalty bounded to one request | Medium | Direct | Safe heuristic, not calibrated latency cost |

## 1. Resource pressure, inference load and cache locality are competing signals

**Importance: High for multi-instance serving**

A distributed inference router typically wants to send a request to the instance that:

- already holds its reusable prefix;
- has the least outstanding work;
- has sufficient host and accelerator resources.

These goals can conflict. Redirecting a request away from a CPU-contended instance may:

- discard a valuable prefix hit;
- increase prefill work on the destination;
- move load toward a previously balanced instance;
- alter which prefixes remain resident later;
- change subsequent routing decisions.

PressureCache models the route cost as a combination of cache-miss cost, inference-load cost and a bounded CPU-pressure term:

```text
route_cost(instance) =
    cache_miss_cost
  + inference_load_cost
  + gated_cpu_pressure_penalty
```

Its pressure gate activates only when pressure is both sustained and meaningfully higher than on peer instances. Hysteresis prevents rapid route oscillation. The pressure penalty is capped at the modeled cost of one additional in-flight request. genui{"citation":{"ref":"turn706766961search1"}}

That cap is deliberately conservative, but it is a design parameter—not an empirically measured conversion from CPU pressure to serving latency.

### Practical implication

Do not assign arbitrary weights to cache affinity, queue depth and CPU utilization, then declare success because traffic moves away from a stressed host.

Calibrate each signal in common units such as predicted completion time:

```text
predicted_cost =
    queue_delay
  + uncached_prefill_time
  + cached_context_read_time
  + decode_service_time
  + resource_interference_penalty
```

The route should change only when the predicted benefit exceeds both migration/locality loss and measurement uncertainty.

## 2. Raw CPU utilization is not external contention

**Importance: High**

An inference server can legitimately use most assigned CPU capacity for:

- tokenization;
- request preprocessing;
- attention or full CPU inference;
- sampling and detokenization;
- KV transfer and compression;
- network and frontend processing.

Penalizing high total utilization can therefore route away from an efficiently busy instance rather than a disrupted one.

PressureCache estimates external pressure by comparing total activity on the cores assigned to an instance with CPU time attributable to the serving process and its descendants. This is stronger than treating `%CPU` as contention.

For an EPYC deployment, external pressure telemetry should distinguish:

- serving-process cycles;
- colocated-process cycles;
- steal time or hypervisor interference;
- memory-bandwidth pressure;
- remote-NUMA traffic;
- LLC occupancy and eviction;
- run-queue delay;
- frequency throttling;
- interrupt and network-processing load.

CPU-cycle pressure alone will miss a neighbor saturating DRAM channels or Infinity Fabric while using relatively few cores.

### Better pressure model

Use a vector rather than one scalar:

```text
pressure = {
  runnable_delay,
  local_bandwidth_utilization,
  remote_numa_bytes,
  llc_miss_rate,
  frequency_headroom,
  network_queueing
}
```

Then estimate the effect on the request’s actual phase. Prefill may be compute-sensitive; decode may be memory-sensitive; a prefix hit may be LLC-to-core-bandwidth-sensitive, as TileKV showed.

**Verdict:** pressure must be workload-phase-aware, not merely host-aware.

## 3. Outstanding uncached tokens are better than request counts—but still incomplete

**Importance: High**

PressureCache compares load estimation based on:

1. number of in-flight requests;
2. outstanding uncached prefill tokens.

The second is conceptually stronger. Two requests can have equal count but radically different work:

```text
request A: 16K prompt, 15K cached
request B: 16K prompt, no cached prefix
```

Request B has far more prefill work.

However, this week’s prior results show that uncached tokens are not a complete CPU cost model:

- TileKV shows that cached tokens still consume attention read bandwidth;
- cache-resident inference shows that placement changes weight and activation costs;
- hybrid/Mamba models carry recurrent state unlike transformer KV;
- quantized KV may add conversion and repacking overhead.

The next load metric should therefore be:

```text
outstanding_work =
    uncached_tokens * measured_prefill_cost
  + cached_tokens_to_attend * measured_cache_read_cost
  + expected_decode_tokens * measured_decode_cost
  + locality_penalty
```

For CPU-only inference, calibrate each term per socket, model, batch range and cache format.

## 4. Routing decisions reshape future cache state

**Importance: High for stateful and agentic workloads**

Routing is not a sequence of independent choices. Each decision changes:

- which instance computes a prefix;
- where the resulting KV remains cached;
- per-instance queue depth;
- cache eviction order;
- the locality available to later turns.

PressureCache maintains a router-side prefix ledger because it cannot directly inspect every vLLM cache entry. Ledger capacity approximates cache capacity and uses LRU eviction. Actual reuse is later checked against cached-token counts reported by vLLM. genui{"citation":{"ref":"turn706766961search1"}}

This introduces two sources of error:

- the ledger can disagree with the engine’s real cache state;
- a route that looks beneficial now can reduce future hit probability.

For multi-turn agents, a one-step latency objective can be shortsighted. A better router should estimate session-level cost:

```text
session_cost = current_request_cost
             + expected_future_locality_loss
```

That favors sticky placement when a session is likely to return, unless resource pressure is severe enough to justify breaking affinity.

### Practical router design

Use three thresholds:

1. **observe:** record pressure but preserve affinity;
2. **degrade:** stop placing unrelated new sessions on the instance;
3. **divert:** break prefix affinity for returning sessions only when predicted delay exceeds recomputation or transfer cost.

This reduces the chance that transient pressure destroys useful cache placement.

## 5. Execution variance can be larger than the claimed improvement

**Importance: Very high for performance engineering**

The paper’s most valuable methodological result is the policy-equivalent baseline. Independent executions of the same logical routing policy show relative within-seed P95 latency standard deviations of:

- **3.6%** for Qwen2.5-7B;
- **12.5%** for Mistral-7B.

A reported 5% tail-latency gain may therefore be real for one model and indistinguishable from noise for another. genui{"citation":{"ref":"turn706766961academia5"}}

Sources of variance include:

- asynchronous request completion;
- changing continuous batches;
- cache eviction sequences;
- kernel timing variation;
- host scheduling;
- routing feedback loops;
- allocator state;
- model-specific execution behavior.

### Recommended evaluation protocol

For every routing policy:

- replay identical arrival traces and prefix choices;
- use multiple seeds;
- repeat each policy under homogeneous conditions;
- report confidence intervals for p50, p95 and p99;
- separate detection rate, routing-change rate and latency effect;
- record cache hit tokens, not only hit requests;
- record offered load and completed SLO-qualified goodput;
- compare effects against policy-equivalent variance.

A useful acceptance condition is:

```text
measured_improvement > baseline_variability + operational_margin
```

Do not ship a more complex router merely because its mean curve is marginally lower.

**Verdict:** repeated controls are part of the system design, not optional statistical polish.

## 6. How strong is the evidence?

The study runs four controlled experiments comprising 320 runs and 169,908 requests. It uses two independent vLLM instances, each with a dedicated GPU and assigned CPU cores under Slurm and Apptainer. Each instance maintains its own KV cache. genui{"citation":{"ref":"turn706766961search6"}}

### Strong points

- It reports a negative result instead of optimizing only for a headline win.
- It separates contention detection, routing response and latency outcome.
- It measures policy-equivalent variability.
- It evaluates both request-count and uncached-prefill load signals.
- It uses repeated trials and explicit improvement criteria.

### Limitations

- CPU pressure is injected around GPU-backed serving, not CPU-only LLM execution.
- Only two serving instances are studied.
- Router-side cache residency is approximate.
- The pressure penalty is heuristic rather than learned from service-time measurements.
- Results cover two 7B-class models and may not generalize to large MoE or hybrid architectures.
- Memory-bandwidth and NUMA contention are not the primary controlled signals.
- The paper is a single-author preprint and currently lacks independent reproduction.

**Assessment:** substantive as an evaluation and methodology paper; not evidence that PressureCache itself should be deployed unchanged.

## 7. Highest-value EPYC experiment

Reproduce the study in a CPU-only, multi-instance setup where interference is more directly coupled to inference.

### Topology

- one model instance per NUMA node or CCD group;
- local weight and KV allocation;
- router with prefix affinity;
- controlled CPU, DRAM and remote-NUMA interference.

### Contention modes

1. compute pressure on assigned cores;
2. local DRAM-bandwidth pressure;
3. remote-socket traffic;
4. LLC-thrashing colocated workload;
5. network/frontend pressure.

### Policies

- round robin;
- least in-flight requests;
- prefix affinity plus in-flight load;
- prefix affinity plus uncached-token load;
- phase-aware predicted service time;
- service time plus multidimensional resource pressure.

### Metrics

- TTFT and TPOT distributions;
- SLO-qualified goodput per socket;
- cached and uncached prompt tokens;
- local and remote bytes;
- LLC-to-core traffic;
- queueing versus execution time;
- routing-change rate;
- affinity breaks;
- future-session cache-hit loss;
- policy-equivalent variance.

The most useful outcome would be a break-even surface:

```text
divert when:
predicted_contention_delay
>
prefix_recompute_or_transfer_cost
+ future_locality_loss
+ uncertainty_margin
```

That converts resource-aware routing from a weighted heuristic into a measurable decision rule.

## Secondary engineering signal: llama.cpp Hexagon work

The December 14 llama.cpp pre-release adds Hexagon HVX optimizations for flash attention and tiled matrix multiplication, including native INT8 operations, packed weight DMA and multi-head GQA processing. genui{"citation":{"ref":"turn302940103search1"}}

This is relevant to edge inference, but it is not yet a general CPU-server advance:

- the target is Qualcomm Hexagon/HVX rather than x86 server CPUs;
- the release note does not provide end-to-end benchmark results;
- several changes are kernel-enablement work rather than a serving-system design.

The interesting connection to TileKV is architectural: pack multiple GQA heads so each KV read or DMA transfer serves more useful computation. Treat it as an implementation signal worth watching, not a validated performance breakthrough.

## Recommended reading

1. [Understanding the Effectiveness and Limitations of Resource-Aware Routing in LLM Serving](https://arxiv.org/abs/2612.13943) — prioritize Sections 3, 5 and the policy-equivalent variability analysis.
2. [PressureCache PDF](https://arxiv.org/pdf/2612.13943) — inspect the routing-cost construction and repeated-run methodology.
3. [TileKV](https://arxiv.org/abs/2612.12029) — provides the missing cached-context read cost needed for a CPU-aware router.
4. [KVCC](https://arxiv.org/abs/2612.16243) — relevant for integrating cache and routing policies without maintaining per-method engine forks.
5. [llama.cpp releases](https://github.com/ggml-org/llama.cpp/releases) — follow the Hexagon HVX work, but wait for reproducible end-to-end results.

## Bottom line

PressureCache’s key lesson is that **resource-aware routing must prove outcome improvement, not merely telemetry sensitivity**.

A good production router needs to answer:

- Is the measured pressure external to inference?
- Which inference phase will it slow?
- Is avoiding it worth losing prefix locality?
- How will the route alter future cache and queue state?
- Is the expected gain larger than normal execution variance?

For EPYC deployments, the most promising next step is a router based on predicted service time using uncached prefill work, cached-context read cost and NUMA-local resource pressure. The route should break affinity only when the predicted benefit clears a statistically derived uncertainty margin.

That is less glamorous than an adaptive heuristic, but it is far more likely to improve p99 latency without quietly sacrificing cache reuse and cluster goodput.
