# AI inference systems briefing — December 18, 2026

## Executive delta

Three new systems papers are worth reading:

1. **[Hybrid Inference: Serving LLMs on Local GPUs with SLO-Aware Remote Offloading](https://arxiv.org/abs/2612.26123)** introduces Nimbus, a calibrated router that keeps local inference saturated while offloading only requests predicted to miss their latency SLO locally.
2. **[RouteSizer: Sizing Wide Expert Parallelism from Routing Statistics in Mixture-of-Experts Inference](https://arxiv.org/abs/2612.28236)** predicts the busiest expert-parallel rank and expert redundancy from measured routing distributions. Its most important result is a failure: cross-corpus calibration succeeds in only 3 of 18 ordered workload pairs.
3. **[EvoDP: Capacity- and Prefix-Aware Decode Rank Scheduling for Disaggregated LLM Serving](https://arxiv.org/abs/2612.26085)** shows why greedy prefix affinity can overload individual decode ranks even when aggregate instance capacity remains available.

The combined lesson is sharper than any headline speedup:

```text
locality benefit is conditional on capacity
capacity prediction is conditional on representative calibration
```

For CPU inference, this points toward an SLO controller that treats local EPYC serving as the low-cost base tier, remote capacity as burst insurance, and NUMA-local cache affinity as a preference—not an absolute routing rule.

| Work | Main contribution | CPU relevance | Assessment |
|---|---|---:|---|
| Nimbus | Deadline-aware local/remote bursting | High | Substantive deployment policy |
| RouteSizer | Workload-calibrated MoE sizing | Medium-high | Rigorous, failure-reporting study |
| EvoDP | Capacity-safe prefix-aware decode routing | High | Strong scheduler contribution |
| vLLM Ascend async EPLB | Production load-balancing techniques | Indirect | Useful engineering writeup; hardware-specific |

## 1. Nimbus turns cloud bursting into a deadline decision

**Importance: High for efficient deployment**

Local inference is usually cheaper at steady load, but fixed local capacity creates queueing during bursts. An all-local policy violates tail-latency objectives; an all-remote policy controls latency but forfeits local-hardware economics and privacy.

Nimbus formulates the routing decision as:

```text
offload request if predicted_local_completion > request_deadline
```

The router uses a calibrated timing model and keeps the local system busy rather than reserving large idle headroom for possible bursts. Remote capacity absorbs only work that cannot finish locally within the SLO.

The paper evaluates two distinct settings:

- a datacenter deployment serving Qwen3.6-35B-A3B with SGLang on H100;
- a personal deployment serving GPT-OSS-20B through llama.cpp on a DGX Spark.

On an end-to-end SWE-bench Verified replay, Nimbus reportedly completes coding tasks 2.1× faster than serving every request locally. The more important comparison is the cost/SLO frontier rather than this single application number.

### Why the decision is harder than queue-length routing

Completion time depends on request shape and current execution state:

```text
predicted_local_completion =
    current_time
  + queue_wait
  + prefill_time(input_tokens, cache_state)
  + decode_time(predicted_output_tokens, batch_state)
```

The router must compare that estimate with remote latency, which includes network and provider uncertainty. A short request behind a long prefill may be worth offloading even when local utilization is moderate; a long request with a large local prefix hit may still belong locally during a burst.

### CPU-specific interpretation

For an EPYC deployment, “remote” need not mean a commercial API. It can mean:

- another NUMA-local instance on the same host;
- another CPU server;
- a GPU pool used only during bursts;
- a managed inference endpoint;
- a higher-cost accelerator cluster in another region.

A practical route score is:

```text
local_cost = queue_delay
           + topology_aware_prefill_time
           + topology_aware_decode_time
           + SLO_risk_penalty

remote_cost = network_latency
            + remote_queue_and_service_time
            + monetary_cost
            + privacy_or_policy_penalty
```

Offload only when the remote option has lower total policy cost—not merely when local utilization crosses a fixed threshold.

## 2. The timing model is the real dependency

**Importance: Very high**

Nimbus relies on a calibrated model of local execution time. This directly connects to the December 16 ServeRoofline briefing: analytical or learned predictions can fail when the deployment regime differs from calibration.

A routing error is asymmetric:

- **false local:** the request stays local and misses its deadline;
- **false remote:** the request meets its deadline but incurs avoidable cost or data exposure.

The controller should therefore estimate a latency distribution, not only a mean:

```text
offload if P(local_completion > deadline) > risk_threshold
```

For CPU inference, calibrate across:

- prompt length and predicted output length;
- prefix-hit length;
- batch size and continuous-batching occupancy;
- local versus remote NUMA placement;
- quantization and kernel path;
- memory-bandwidth pressure;
- simultaneous cache restores;
- background system load.

The model also needs online residual monitoring. If prediction error drifts after a runtime update, power-policy change, or workload shift, the router should widen its safety margin or trigger recalibration.

## 3. RouteSizer shows why workload identity belongs in the capacity model

**Importance: High for MoE deployment sizing**

MoE inference latency is often determined by the busiest expert-parallel rank because the layer waits for stragglers. Operators commonly choose expert replication, statistics-window length, and parallel width using fixed empirical constants.

RouteSizer instead estimates from observed routing distributions:

- the excess load of the busiest rank;
- how many distinct experts each rank touches;
- upper and lower bounds on replication required for balance;
- how much extra redundancy is introduced by even engine splitting.

On split-half checks, a Monte Carlo estimator predicts busiest-rank excess load within a few percent. Distinct experts touched are predicted within 2% for most evaluated model/corpus cells.

The crucial negative result is cross-corpus transfer:

```text
calibrate on corpus A -> serve corpus B
```

Only 3 of 18 ordered corpus pairs remain within the frozen load-prediction band. A fixed replication margin also fails on code prompts for two of three evaluated models.

### Practical consequence

Expert routing is a workload property, not only a model property. A capacity plan derived from chat traffic may fail for code, agents, retrieval-heavy prompts, or a tenant with specialized vocabulary.

For production sizing, maintain routing statistics by traffic class:

```text
tenant / application / prompt class
  -> expert frequency distribution
  -> rank-load tail estimate
  -> replication and placement requirement
```

Then test whether classes can safely share one calibration. Do not assume a single global histogram is representative.

### CPU relevance

On CPU MoE inference, expert imbalance compounds NUMA effects. If hot experts reside on one socket or memory node, the busiest rank can also become the highest remote-memory consumer.

Collect together:

- tokens routed per expert and rank;
- expert weight bytes read locally and remotely;
- rank service-time distribution;
- memory-controller bandwidth;
- synchronization wait at the MoE barrier.

Replication should optimize both load and locality. Copying a hot expert into each relevant NUMA domain may consume more memory but reduce remote weight traffic and barrier delay.

## 4. EvoDP makes prefix affinity capacity-safe

**Importance: High for disaggregated serving**

In data-parallel attention, a decode instance contains multiple ranks, each with an independent finite KV cache. A greedy cache-aware scheduler sends requests to the rank with the best prefix match.

That can create a pathological state:

```text
popular prefix
  -> repeated routing to one rank
  -> local KV exhaustion
  -> allocation queue grows
  -> other ranks remain available
  -> TTFT tail explodes
```

Load-only balancing avoids the hot rank but discards prefix locality and retransfers or recomputes state.

EvoDP combines:

- controller-side admission gated against asynchronous worker capacity;
- a bounded preferred-rank set;
- scoring based on locality and multiple resource loads;
- coordinated spill to another rank;
- protection for selected queue-head requests.

On GLM-5.3 across three prefill nodes and two decode nodes using 40 H200 GPUs, EvoDP reports 45.6% less logical KV traffic and 3.9% higher 4-second TTFT goodput than token-count balancing. Under memory pressure, it raises 4-second TTFT attainment to 92.0%, versus 84.3% for token balancing and 61.5% for cache-aware routing.

The exact numbers are hardware- and trace-specific. The portable insight is that cache affinity must be constrained by admission feasibility.

### CPU/NUMA scheduler equivalent

Treat each NUMA-local worker as a finite-capacity rank. Before honoring prefix affinity, verify:

```text
available_local_memory >= incremental_request_state
and
predicted_queue_delay <= affinity_benefit
```

Otherwise spill to another worker and decide whether to transfer, partially reconstruct, or recompute the prefix.

The relevant score is:

```text
rank_score =
    prefix_reuse_time_saved
  - queue_delay
  - memory_pressure_penalty
  - remote_access_penalty
  - spill_or_transfer_cost
```

## 5. The three papers describe one controller

Nimbus, RouteSizer, and EvoDP operate at different scopes but share a control structure:

| Scope | Preferred action | Constraint that can invalidate it |
|---|---|---|
| Local vs. remote deployment | Keep work local | Local deadline risk |
| MoE expert placement | Reuse calibrated layout | Workload distribution shift |
| Decode-rank routing | Follow prefix locality | Rank memory and queue capacity |

The unified decision sequence is:

```text
1. classify workload and select a valid calibration
2. predict service demand and uncertainty
3. test local admission against capacity and deadline
4. prefer cache/NUMA locality among feasible workers
5. spill within the cluster if locality would overload a worker
6. burst remotely if no local option can satisfy the SLO
7. observe prediction residuals and recalibrate
```

This is a better architecture than independent routers for prefix affinity, load balancing, and cloud bursting. Independent controllers can oscillate or work against one another.

## 6. Evidence quality and limitations

### Nimbus

**Strengths**

- Tests both datacenter and personal/local inference deployments.
- Evaluates replayed agentic coding traffic and end-to-end task completion.
- Optimizes cost under an explicit latency objective rather than raw throughput.
- Uses a calibrated timing model instead of a fixed utilization threshold.

**Limitations**

- Remote-provider behavior and pricing can change independently of the system.
- Output-length prediction error can dominate deadlines for long generations.
- Commercial API privacy, rate limits, and model-quality differences complicate offloading.
- The local systems are GPU-based; CPU-only validation remains open.

### RouteSizer

**Strengths**

- Reports failed criteria and cross-corpus failures explicitly.
- Validates across three MoE models and multiple corpora.
- Separates quantities explainable by routing statistics from those requiring more information.

**Limitations**

- Cross-node transfer of the step-time law remains open.
- Routing distributions can drift during deployment.
- Width selection and rearrangement period need signals beyond route statistics.

### EvoDP

**Strengths**

- Models both finite capacity and locality.
- Reports tail latency, SLO attainment, traffic, and goodput.
- Evaluates a large disaggregated configuration under memory pressure.

**Limitations**

- The evaluation uses one hybrid model and H200 cluster topology.
- Logical KV traffic is not identical to physical bytes or transfer time.
- Controller freshness and capacity-report lag need stress testing during failures.

## 7. Highest-value EPYC prototype

Build a two-level router over several NUMA-pinned CPU inference instances plus one remote overflow backend.

### Local level

For each instance, track:

- queue work in predicted milliseconds, not request count;
- free local KV/cache bytes;
- reusable prefix length;
- local and remote DRAM bandwidth pressure;
- predicted TTFT and TPOT distributions.

Use capacity-safe affinity similar to EvoDP.

### Global level

Estimate whether any local instance can finish before the deadline. If not, send the request to the remote tier using a Nimbus-style risk threshold.

### Workload calibration

Maintain separate calibration profiles for:

- short chat;
- long-context summarization;
- code generation;
- multi-turn agents;
- RAG with shared prefixes.

Measure cross-profile prediction error before merging profiles, following RouteSizer’s warning.

### Report

- local completion fraction;
- remote offload fraction and cost;
- SLO attainment at P50/P90/P99;
- false-local and false-remote decisions;
- prefix reuse preserved and lost;
- local/remote NUMA bytes;
- calibration error by workload class;
- performance during distribution shift;
- total cost per SLO-compliant request.

The key experiment is a burst that also changes workload mix—for example, steady chat followed by a code-agent burst. A controller calibrated only on arrival rate may fail because the service-time and MoE-routing distributions shift simultaneously.

## Recommended reading

1. [Hybrid Inference / Nimbus](https://arxiv.org/abs/2612.26123) — focus on the optimization formulation, calibrated timing model, policies, and SWE-bench replay.
2. [RouteSizer](https://arxiv.org/abs/2612.28236) — prioritize the cross-corpus failure table and the mapping from deployed constants to required statistics.
3. [EvoDP](https://arxiv.org/abs/2612.26085) — read the admission gate, preferred-rank scoring, spill mechanism, and memory-pressure evaluation.
4. [ServeRoofline](https://arxiv.org/abs/2612.25078) — complements Nimbus by showing how serving-time models fail outside their calibration regime.
5. [Premix](https://arxiv.org/abs/2612.17776) — supplies the restore-point abstraction needed for correct hybrid-state locality.

## Bottom line

The strongest change is the convergence of locality, capacity, and SLO prediction into one routing problem.

Nimbus shows that remote inference is most valuable as deadline-aware overflow, not a static fraction of traffic. RouteSizer shows that a capacity model calibrated on the wrong corpus can be confidently wrong. EvoDP shows that greedy cache affinity can overload one worker even when spare aggregate capacity exists.

For CPU inference, the design rule is:

```text
calibrate on representative traffic
  -> admit only where capacity is feasible
  -> optimize NUMA/cache locality among feasible workers
  -> burst remotely only when local deadline risk is unacceptable
```

This controller is likely to deliver more production value than another isolated kernel optimization because it prevents the nonlinear failures—queue explosions, remote-memory saturation, cache thrashing, and SLO misses—that dominate under real bursts.
