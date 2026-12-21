# AI inference systems briefing — December 21, 2026

## Executive delta

The strongest weekend research is **[Building Agentic Inference Platforms: The Case for Storage](https://arxiv.org/abs/2612.29155)**, submitted December 17. It argues that persistent agent sessions create an inference-state capacity problem that should be decoupled from accelerator procurement: inactive KV state can live in a shared storage tier whose capacity and bandwidth scale independently from compute.

A second paper, **[Characterizing Communication in Distributed Large Language Model Inference](https://arxiv.org/abs/2612.27520)**, adds an important qualification. Communication overhead is not determined by bytes alone. In one comparison, Qwen3-235B transfers 33% fewer KV bytes than DeepSeek-V3 but issues roughly 22× more copy operations. A storage tier with adequate aggregate bandwidth can therefore still fail because of small-transfer rate, setup cost, and software overhead.

The practical synthesis is:

```text
useful state tier = enough capacity
                  + enough bandwidth
                  + enough operations per second
                  + predictable restore latency
```

For CPU/EPYC systems, this makes DRAM, CXL, and NVMe placement an admission-and-scheduling problem, not merely a cache-allocation problem.

| Development | Importance | CPU relevance | Assessment |
|---|---:|---:|---|
| External shared tier for agent state | Very high | Very high | Strong capacity-model contribution |
| Communication call-count characterization | High | High | Important correction to bandwidth-only models |
| EvoServe agent-driven tuning | Medium | Medium | Promising workflow; limited evaluation |
| OpenAI–Etched kernel optimization | Medium-high strategically | High for tool development | Impressive vendor result; not independently reproducible |

## 1. Agentic inference changes state capacity from active concurrency to session population

**Importance: Very high**

Traditional KV sizing focuses on concurrently decoding requests. Agent sessions behave differently:

- contexts grow across many turns;
- sessions pause for tool calls or human input;
- inactive sessions still need their state later;
- the inactive working set can greatly exceed active HBM capacity.

Keeping every paused session in accelerator memory wastes expensive capacity. Dropping it forces repeated prefill when the session resumes. Adding more GPU servers couples a memory-capacity problem to additional compute purchases.

The storage paper proposes a first-class shared state tier:

```text
active state      -> HBM or local DRAM
warm paused state -> shared DRAM / CXL / fast storage
cold state        -> capacity-oriented storage or recomputation
```

The important architectural change is independent scaling. If paused-state demand doubles but active token demand remains constant, the platform should add state capacity rather than accelerators.

### Capacity model

A first-order agent-state requirement is:

```text
retained_state_bytes =
    session_arrival_rate
  * mean_session_lifetime
  * mean_retained_bytes_per_session
```

The active fast-tier requirement is instead driven by simultaneous generation:

```text
fast_tier_bytes =
    active_concurrency
  * mean_active_state_bytes
```

Conflating these quantities leads either to excessive HBM provisioning or frequent recomputation.

### EPYC implication

Large EPYC hosts already provide a natural intermediate tier between accelerator HBM and storage. But aggregate host capacity should be split conceptually:

- **execution DRAM:** weights, active KV, activations, runtime workspaces;
- **warm-state DRAM:** paused-session restore points likely to resume soon;
- **transfer buffers:** pinned or registered regions for GPU/NIC movement;
- **cold spill:** CXL or NVMe-resident state.

Without explicit reservations, a growing warm-state cache can crowd active inference into remote NUMA memory or trigger allocator fragmentation.

## 2. Storage is useful only inside the restore-versus-recompute window

**Importance: Very high for tier selection**

An external state tier is beneficial only when loading cached state is cheaper than recomputing it:

```text
restore_time(state) < recompute_time(prefix)
```

Restore time includes more than sequential bandwidth:

```text
restore_time =
    lookup_and_metadata_time
  + request_setup_time
  + bytes / effective_bandwidth
  + queueing_on_storage_or_network
  + destination_registration_or_copy
  + format_conversion
```

For short prefixes, recomputation may win. For long agent histories, storage can avoid substantial prefill. The crossover point depends on model size, prefill hardware, state format, tier locality, and contention.

The eviction policy should therefore rank state by expected saved service time per retained byte:

```text
state_value =
    resume_probability
  * max(0, recompute_time - restore_time)
  / retained_bytes
```

This extends Premix’s restore-point abstraction. Store complete, jointly usable restore points—not independent KV fragments that cannot resume hybrid-model execution.

## 3. Bandwidth alone is the wrong communication metric

**Importance: High**

The communication-characterization study examines aggregated and disaggregated inference on A100 and B200 systems. Its most useful findings are structural:

- prefill dominates collective **volume**;
- decode generates most collective **calls**;
- changing parallelism can produce 2.28× as many calls for only 10.1% more bytes;
- KV transfers can have disproportionate copy-operation counts relative to volume.

The Qwen3-235B versus DeepSeek-V3 example is particularly important: Qwen transfers fewer bytes but issues approximately 22× more copy operations.

That means this model is incomplete:

```text
transfer_time ~= bytes / bandwidth
```

A more realistic model is:

```text
transfer_time ~= operation_count * per_operation_overhead
              + bytes / effective_bandwidth
              + queueing_and_synchronization
```

### CPU and storage consequence

Small state objects can overwhelm:

- storage IOPS;
- RPC handling;
- DMA submission queues;
- memory registration caches;
- CPU cores processing completions;
- metadata stores.

The remedy may be coalescing rather than higher bandwidth. Group state objects by restore point, destination, and expected resume time, then issue larger transfers where latency permits.

Measure:

```text
bytes/s
operations/s
bytes/operation
setup latency
completion-processing CPU time
queue depth
tail restore latency
```

## 4. Phase-aware communication matters more than one universal transport policy

**Importance: High for disaggregated systems**

Prefill and decode create different network demands:

| Phase | Dominant characteristic | Preferred optimization |
|---|---|---|
| Prefill | Larger collective volume | Bandwidth, topology, fewer copies |
| Decode | Many small collective calls | Low setup latency, persistent paths, fusion |
| P/D handoff | KV/state movement | Restore-point coalescing, destination awareness |
| Storage restore | Bursty reads | Admission control, prefetch, operation aggregation |

A transport optimized for large prefill collectives may perform poorly for token-step decode synchronization. Likewise, a storage path that streams large objects efficiently may suffer when hybrid state is split into many small blocks.

For EPYC-connected accelerators, pin communication workers and completion queues to the NUMA node nearest the relevant NIC/GPU. Otherwise, each small operation can also incur remote-memory traffic, amplifying call-count overhead.

## 5. The scheduler must treat paused sessions as future work, not passive data

**Importance: Very high**

Once state moves to a shared tier, the scheduler must decide when to restore it. Restoring too late leaves compute idle; restoring too early consumes fast-tier capacity and bandwidth that active requests need.

A useful restore deadline is:

```text
latest_prefetch_start =
    predicted_execution_start
  - predicted_restore_time
  - safety_margin
```

This requires predictions for:

- session resume probability and timing;
- queue progress;
- restore bandwidth under contention;
- destination capacity;
- whether recomputation would be cheaper.

Admission should reserve both compute and state capacity. A request is not ready merely because a worker has GPU/CPU cycles; its restore point must be local by its scheduled start.

The relevant hit metric is therefore:

```text
timely_restore_rate =
  sessions whose state arrived before scheduled execution
  / resumed sessions
```

Raw storage hit rate can look excellent while TTFT remains poor.

## 6. Evidence quality: the storage paper is a model, not a deployed system result

**Importance: High for interpreting the contribution**

### What is strong

- It identifies a genuine mismatch between persistent session population and active compute demand.
- It separates state capacity scaling from accelerator scaling.
- It develops upper and lower bounds for useful storage performance.
- The argument aligns with emerging host-cache and multi-tier implementations in vLLM.
- It focuses on avoided prefill rather than nominal cache capacity.

### What remains open

- The paper is primarily analytical; it does not provide a full production implementation.
- Real resume distributions may be tenant- and application-specific.
- Security, isolation, deletion, and encryption costs for shared KV state need treatment.
- Failure recovery and consistency across model-version changes are nontrivial.
- Storage economics must include host CPUs, NICs, DRAM, SSD endurance, and operational overhead.
- Hybrid-model state cannot always be represented as ordinary transformer KV blocks.

**Assessment:** a substantive architectural argument and capacity model, not evidence that any particular storage product improves production inference.

## 7. Secondary signal: agent-driven kernel and system optimization

Two recent reports show optimization loops becoming more automated.

### OpenAI and Etched

OpenAI reports that its models created a numerically accurate Kimi-K3 Gated MLA kernel for previously unseen Etched hardware and reached 97% of an estimated roofline in 28 hours. It also reports:

- 14.2% higher Kimi-K3 prefill throughput than an optimized baseline;
- DeepSeek-V3.1 decode improvements of 27%, 49%, and 116% at concurrencies 1, 16, and 256;
- a 21.25% Kimi KDA decode improvement at concurrency 8.

Read: **[From better models to faster inference with Etched](https://openai.com/index/faster-inference-with-etched/)**.

This is interesting for CPU kernel work because it suggests an automation loop over documentation, code generation, compilation, measurement, and numerical validation. But it is a vendor-reported result with no public code, absolute throughput, optimization cost breakdown, or independent reproduction.

“97% of roofline” should also be treated carefully. The result is only as meaningful as the roofline model, workload shape, and measured bottleneck. Near-roofline performance for one kernel does not imply near-optimal end-to-end serving.

### EvoServe

**[EvoServe](https://arxiv.org/abs/2612.27311)** uses a coding agent, profiling feedback, persistent experimental memory, and human approval to iteratively optimize SGLang deployments. Across two configurations it reports throughput increases from 1.14 to 2.14 QPS on RTX PRO 5000 and 28.81 to 34.34 QPS on H20.

The useful contribution is its workflow:

```text
profile -> form hypothesis -> implement -> benchmark
        -> validate quality -> human approval -> retain evidence
```

For ZenDNN-style optimization, the persistent evidence ledger is more important than autonomous code generation. It should record failed shapes, ISA constraints, numerical tolerances, NUMA placement, compiler versions, and confidence intervals so the agent does not rediscover the same regressions.

## 8. Highest-value EPYC prototype

Build a three-tier state service around a CPU or hybrid inference stack:

1. NUMA-local DRAM;
2. remote-socket or CXL memory;
3. local NVMe or shared storage.

### State unit

Store complete restore points containing all required state classes, with:

- model and runtime version;
- logical prefix identity;
- tensor layout and precision;
- dependency/completeness metadata;
- expected recomputation cost;
- last access and predicted resume probability.

### Compare policies

- LRU by bytes;
- prefix length;
- recomputation cost per byte;
- expected saved time per byte;
- saved time with operation-count penalty;
- saved time with NUMA and bandwidth pressure.

### Workloads

- many short active sessions;
- few long active sessions;
- thousands of paused agents with tool delays;
- synchronized resume burst;
- mixed tenants with different resume distributions;
- model upgrade invalidating some cached state.

### Measure

- tier capacity and occupancy;
- logical and timely restore rates;
- restore bytes and operations per second;
- bytes per operation;
- recomputed tokens;
- active compute idle time awaiting state;
- local and remote DRAM traffic;
- storage queue depth and P99 restore latency;
- CPU overhead for metadata and completions;
- TTFT/TPOT goodput;
- total cost per completed agent task.

The decisive test is a resume storm. A tier may handle steady-state bandwidth but collapse when many paused sessions reactivate simultaneously and generate millions of small state operations.

## Recommended reading

1. [Building Agentic Inference Platforms: The Case for Storage](https://arxiv.org/abs/2612.29155) — prioritize the capacity model and useful storage-performance bounds.
2. [Characterizing Communication in Distributed LLM Inference](https://arxiv.org/abs/2612.27520) — focus on collective call counts, KV-copy granularity, and phase differences.
3. [AMD/vLLM multi-node MI355X deployment](https://vllm.ai/blog/2026-12-16-kimi-k31-pro-di-mi355x) — concrete evidence that large host-memory tiers can avoid GPU recomputation.
4. [Premix](https://arxiv.org/abs/2612.17776) — required for storing complete hybrid-model restore points rather than unusable fragments.
5. [OpenAI–Etched kernel optimization](https://openai.com/index/faster-inference-with-etched/) — read as an early vendor case study, not an independently validated benchmark.
6. [EvoServe](https://arxiv.org/abs/2612.27311) — useful for the iterative profiling and evidence-retention workflow.

## Bottom line

The major change is that agentic inference state is outgrowing accelerator-attached memory as a platform resource. A shared storage tier can break the coupling between paused-session capacity and accelerator count.

But “add storage” is not sufficient. The communication study shows that models transferring fewer bytes can still issue dramatically more copy operations. Capacity and bandwidth models must include operation rate, setup overhead, CPU completion cost, and tail restore latency.

For CPU inference, the design rule is:

```text
retain complete restore points
  -> place them in the cheapest tier that can meet the restore deadline
  -> model bytes and operation count
  -> prefetch based on scheduled execution
  -> recompute when restore is slower
```

The most valuable next prototype is a NUMA-aware, three-tier state service evaluated under paused-agent resume storms—not another steady-state bandwidth benchmark.
