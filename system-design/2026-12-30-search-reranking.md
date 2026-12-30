# Design a Deadline-Aware Search Reranking Service

## Interviewer prompt

**Interviewer:** Our search engine already retrieves candidate documents. Design a shared service that uses a machine-learning model to reorder those candidates before they reach the user. Search must stay responsive during traffic spikes, worker failures, and model releases. If reranking cannot finish in time, search can show the original retrieval order.

### Targeted clarifying questions

| Candidate | Assumed interviewer answer |
|---|---|
| Do I own retrieval, indexing, or model training? | No. An authorized search backend sends a query and up to 40 already-authorized candidates in retrieval order. An offline team supplies trained model artifacts. |
| What does inference do? | A cross-encoder scores each query–document pair by reading the two texts together. Return the best 10. We are not generating text or building an index. |
| Can I rerank only the first few candidates under load? | Not silently. For this design, score the whole request with one model version or return the original order and label the fallback. |
| What traffic and hardware should I assume? | 1,500 searches/s at peak, up to 40 candidates per search, three serving zones in one region. Start with CPU inference. |
| Who can release models, and can we roll back? | An authenticated operator can gradually shift traffic to a preloaded candidate model or revert to a warm stable version. In-flight requests need not switch versions. |

*Difficulty: senior. Focus: CPU inference, tail latency, and safe model rollouts. The timings are for spoken delivery, not reading time. This walkthrough uses [Hello Interview’s Delivery Framework](https://www.hellointerview.com/learn/system-design/in-a-hurry/delivery) for its sequence: scope the problem, trace a complete baseline, then evolve it around the hardest requirements.*

## 1. Requirements (~5 minutes)

**Core functionality**

1. Rerank up to 40 candidates and return the top 10, scoring every candidate with the same model version.
2. Return the original top 10 with an explicit fallback marker when serving cannot finish safely before the deadline.
3. Let operators canary a model—send a small share of production requests to it—and roll back to a warm stable version.

**Quantified non-functional requirements**

| Target | What counts |
|---|---|
| Capacity | 1,500 valid requests/s, including a stress test where each request has 40 candidates. |
| Timely availability | 99.95% of eligible requests produce either a complete rerank or a labeled fallback within 120 ms, measured at the calling backend. |
| Full-quality delivery | At least 99% of eligible requests finish a complete model rerank within 120 ms at design peak under healthy operation. Fallbacks count as misses here. |
| Recovery and rollback | Restore the healthy-operation quality target within 30 seconds of losing one serving zone at design peak; stop assigning *new* requests to a rolled-back model within 60 seconds of policy commit. |

An eligible request is authenticated, valid, within its agreed traffic envelope, and arrives with at least 120 ms remaining in its search budget. Requests with less time still get best-effort fallback; track them separately. Report availability and full-quality rates alongside latency percentiles so fast fallbacks do not hide an inference outage.

**Contract.** A request uses one immutable model version or no model at all. Rollout policy converges across gateways; different requests can briefly see different versions. A policy update uses a conditional, strongly consistent write to avoid lost operator changes. During a control-plane partition, continue with the cached stable version, but stop assigning canaries when their policy expires. If the entire reranker is unreachable, the search backend already has retrieval order and falls back locally. Retrieval, training, and multi-region disaster recovery are out of scope.

> **Say aloud:** “I’m setting two success bars: give search an answer on time, and give it the better ranking almost every time. Those are different metrics.”

## 2. Core entities (~2 minutes)

| Entity | What it represents |
|---|---|
| Ranking request | One query, an ordered candidate set, a deadline, and an authenticated calling tenant. |
| Candidate | A document identifier and the bounded text the model may score. |
| Model version | An immutable bundle of model weights, tokenizer, input limits, and scoring configuration. |
| Rollout policy | Which version is stable, which is under test, and what fraction of eligible traffic to send to the candidate. |

A ranking request is transient. Model versions and rollout policies are durable. Nothing in the requirements requires storing raw queries or document excerpts after a response.

## 3. API or system interface (~5 minutes)

The gateway authenticates the search backend and derives its tenant identity and permitted corpus from the service principal. Corpus and experiment identifiers select resources; they do not confer permissions. The backend is responsible for upstream document authorization. A separate operator role is required to change rollout policy.

### Rerank, or return the retrieval order

```http
POST /v1/rerank
Authorization: Bearer <search-service-token>
Content-Type: application/json

{
  "corpus": "support",
  "query": "reset a locked account",
  "budget_ms": 120,
  "top_k": 2,
  "candidates": [
    {"id": "d7", "text": "Account security overview"},
    {"id": "d2", "text": "Steps to unlock your account"},
    {"id": "d9", "text": "Changing your email address"}
  ]
}
```

```json
{"mode":"reranked","model_version":"rank-17","results":["d2","d7"]}
```

```json
{"mode":"fallback","reason":"deadline_risk","results":["d7","d2"]}
```

Both are `200` for valid requests. The gateway rejects unauthorized corpora and malformed input rather than falling back on invalid requests. Candidate IDs must be unique, `top_k` is at most 10, and text lengths are capped. `budget_ms` can tighten, but not extend, the caller’s propagated RPC deadline. The caller also enforces its own timer; a network failure or missing response produces the same fallback locally. The scoring call has no durable effect, but automatic retries are disabled to avoid multiplying load.

### Shift or roll back traffic

```http
PUT /v1/rerank-policies/support
Authorization: Bearer <operator-token>
If-Match: "42"
Content-Type: application/json

{"stable_version":"rank-17","candidate_version":"rank-18","candidate_percent":5}
```

A successful write returns `200` with `ETag: "43"`. A stale revision returns `412`, prompting the operator to reread before retrying. Rollback is the same operation with the candidate cleared and its percentage set to zero; a single policy update changes both fields. Reject nonzero traffic to a version that has not passed readiness checks.

## 4. Data flow

Validate input → pin a model version → tokenize query–document pairs → score all pairs → sort by score, breaking ties by retrieval position → return the top results. If the deadline cannot be met, discard incomplete scores and return the original order.

## 5. High-level design (~10–15 minutes)

Start with a stateless gateway, a replicated pool of CPU workers, and a small transactional policy store. Initially, each worker scores one request at a time; it can evaluate the request’s pairs together. There is no durable inference queue: a request delayed past its deadline has no remaining user value.

```mermaid
flowchart TB
    S[Search backend] --> G[Rerank gateway]
    G --> W[CPU workers]
    O[Release controller] --> P[(Policy store)]
    P --> G
    O --> A[Model artifacts]
    A --> W
```

**Operation 1: Complete a rerank.** The gateway validates identity and payload, pins the selected version, and calls a ready worker with a deadline earlier than the caller’s. The worker loads the version’s tokenizer and model at startup, not on the request path. It builds and scores each pair, then returns scores tagged with candidate IDs and the loaded version. The gateway verifies that all candidate IDs are present exactly once and that the version matches, sorts, and returns the first `top_k` IDs. Every step after input validation is read-only with respect to durable state.

**Operation 2: Fall back.** The gateway retains the incoming order. For a 120 ms budget, start with an internal cutoff 90 ms after gateway receipt, reduced further if the caller’s remaining time is shorter. That leaves a nominal 30 ms of the original budget for transit and other overhead when the whole budget remains; tune it from caller-side measurements. If no worker is ready, the model errors, or the cutoff fires, return the original order. Cancel pending work and ignore late responses. Already-running CPU kernels may not stop immediately, so cancellation is not a substitute for admission control.

**Operation 3: Roll out or revert.** The controller resolves `model_version` to an artifact location, digest, tokenizer revision, and input shape limits. It preloads the model on a candidate pool and verifies warm-up requests. A policy row stores `corpus`, `revision`, `stable_version`, `candidate_version`, and `candidate_percent`. The gateway reads the policy from memory, refreshed from the store, and chooses a version using a deterministic bucket of the authenticated tenant and a backend-supplied experiment key. The key groups requests for a consistent experiment; it does not grant access. Rollback changes routing, not artifacts, and the stable pool stays warm.

> **Interviewer:** Why keep the original candidates at the gateway?
>
> **Candidate:** “Fallback should not depend on a worker or a second retrieval call. The gateway already has a usable ordering, and the search backend has it too if the gateway disappears.”

## 6. Deep dives (~10–15 minutes)

### A. Batch by work and deadline, not just request count

**Where the baseline breaks.** At peak, 1,500 requests/s × 40 pairs is 60,000 pair scores/s. A request with 40 long excerpts uses more compute than one with eight short excerpts. With padded batches, a long pair can also make every shorter pair in that batch more expensive. Request count alone is a poor load signal.

**Compare options.** A larger CPU fleet with one request per batch is simple and predictable but can leave throughput unused on small requests. Fixed-size batches improve utilization under steady load but wait too long when traffic thins. Deadline-aware microbatching fills batches across requests while limiting how long the oldest request waits.

**Choose bounded microbatching.** Tokenize on bounded CPU capacity, then bucket pairs by model version and sequence length. Pack requests into a batch using a measured cost limit for each length bucket; keep all pairs from a request together initially. Dispatch when full, when the oldest item has waited 3 ms, or earlier if the earliest deadline requires it. If the predicted queue plus execution time will not fit, fall back without enqueueing. Give each tenant a share of queued work measured in estimated pair cost so one large tenant cannot fill the service’s queues. The scheduler must consider the remaining deadline before dispatching; batching never resets that clock.

**Size the fleet from a benchmark assumption.** Suppose one worker scores 2,400 pairs/s on the representative stress-test length distribution, including tokenization, and the tail-latency knee begins near 70% utilization. Plan for `2,400 × 0.70 = 1,680` pairs/s per worker. `ceil(60,000 / 1,680) = 36` surviving workers. Deploying 20 per zone leaves 40 after losing one: 67,200 pairs/s of planned capacity. This sizes one full-load serving version; rollout overlap is extra. Validate with actual long-input mixes, zone skew, and simultaneous reconnects to workers. On multi-socket hosts, benchmark worker placement per NUMA node—CPU cores with nearby memory—and cap runtime threads so workers do not fight over the same cores.

Observe tokenization time, queue age, batch fill, padded-token ratio, and model runtime by length bucket. A fleet can look lightly utilized on average while long requests miss deadlines; break down full-quality delivery by request shape and tenant.

> **Say aloud:** “I’ll wait a few milliseconds to form a batch only when evidence says the batch still fits the oldest request’s deadline.”

### B. Make overload and a zone loss degrade predictably

**Where the baseline breaks.** A fixed round-robin gateway can keep sending work to a dead zone. Slow attempts consume the entire deadline, while retries can saturate surviving workers. A queue might look short by request count even when those requests contain thousands of expensive pairs.

**Compare options.** Hedging a slow call by sending a duplicate can help isolated stragglers, but doubles work precisely when saturated workers need relief. A durable queue preserves jobs, not interactive deadlines. Load-aware admission with local fallback gives up some reranks under unexpected load but protects search latency.

**Choose admission before execution.** Route to healthy workers using version-specific readiness and recent outstanding work. Bound queued work and per-tenant usage at the gateway and worker. Eject unhealthy zone endpoints quickly via health checks and observed connection failures, without waiting for DNS expiry. Keep surviving capacity already warm. Expire queued work before execution, avoid automatic retries, and let the caller fall back if the gateway is unreachable. An ordinary health check can say a worker is alive even when its predicted completion time exceeds the budget; admission must check both.

For a zone-loss drill, kill one serving zone during peak traffic. Measure timely availability at the search backend and how long it takes full-quality delivery to recover, including local fallbacks in the denominator. Alert on rising deadline-risk fallbacks before the 120 ms latency metric moves. Also track wasted CPU after cancellation and routing imbalance. The tradeoff is deliberate: fast fallback preserves availability but not ranking quality.

### C. Roll out without confusing quality changes with capacity loss

**Where the baseline breaks.** The new model can be more expensive or return worse rankings even though health probes pass. A gateway with a stale policy can keep routing to a model after rollback. Evicting the stable model during rollout turns rollback into a cold start.

**Compare options.** A fleet-wide replacement is cheap during steady state but gives the new model the whole blast radius. Shadowing scores a copy without changing results; it catches runtime and score drift, but costs compute and cannot measure user response to displayed rankings. A separate canary pool limits impact and allows a fair comparison at the cost of extra warm capacity.

**Choose isolated, versioned pools.** Preload and check the candidate pool in each zone. Use a preproduction relevance set and optionally a small, rate-limited shadow sample before 1%, 5%, and larger gated increments. Compare latency, fallback rate, and ranking quality against the stable cohort; one offline metric is NDCG@10, which rewards placing more relevant results near the top. Avoid claiming an online significance threshold without sample size and exposure data. Keep enough warm stable capacity to absorb the entire load on rollback; provision candidate capacity using its own benchmark rather than borrowing the stable pool’s throughput estimate.

Refresh policies every 5 seconds with an authoritative read. Allow a canary only with a policy observation no more than 30 seconds old; stale reads from followers cannot renew that timer. If refresh fails, use the last-known warm stable version. Require a fresh policy to start assigning canaries after gateway startup. In-flight requests remain on their pinned version and finish or fall back at their original deadline. Record assignment counts by revision and version, and drill rollback with a gateway isolated from the policy store to test the 60-second bound.

## 7. Final design, requirements check, and follow-ups

**Final design.** A stateless gateway pins one model version and sends bounded work to warm, versioned CPU pools. Short, deadline-aware batches improve efficiency. The gateway and the search backend both retain retrieval order for fallback. The control plane changes routing independently of serving and keeps stable capacity ready for rollback.

| Requirement | How to verify it |
|---|---|
| Score every candidate or fall back | Inject worker timeouts, missing scores, and mixed-version responses. Check that results are either complete or exactly the original top results. |
| 1,500 requests/s and 99% timely complete reranks | Load-test 40-candidate requests across realistic input lengths and collect caller-side outcomes. |
| 99.95% timely availability | Count both timely reranks and labeled fallbacks, including caller-local fallback, while testing gateway and worker faults. |
| Zone recovery within 30 s and rollback within 60 s | Kill a zone at peak and isolate a gateway during rollback; measure recovery and the last new assignment to the revoked version. |

**Interviewer:** What if the new model is twice as slow per pair?

**Candidate:** “Then a 5% request share might consume roughly 10% of the old model’s compute at the same workload, and its tail latency could still be worse. I benchmark the new version separately, size its pool from its own throughput, and hold the rollout if it misses either quality or serving targets.”

**Interviewer:** Why not return the partial scores when 39 of 40 pairs finish?

**Candidate:** “The missing candidate might be the best result. Our agreed contract doesn’t let me mix learned scores and retrieval order. If we later allow reranking a prefix, I’d define and evaluate that as a separate ranking policy.”

**Interviewer:** Would a score cache help?

**Candidate:** “Only if repeated query–document pairs are common. I’d measure reuse before adding it. A safe cache key needs the tenant scope, exact model inputs or their canonical fingerprints, and model version, including the tokenizer. A cache miss must still meet the deadline or fall back.”

**Interviewer:** Why use CPUs first?

**Candidate:** “That’s the interview constraint, and small batches with strict deadlines are worth benchmarking on CPUs. I’d compare cost per *timely complete rerank* at peak against an accelerator pool, including batching delay and the warm capacity needed to survive a zone loss.”

**Common pitfalls**

- Measuring only latency and declaring success when most responses are fallbacks.
- Sizing by requests/s without accounting for candidate count, input length, or padding.
- Retrying or hedging every slow inference during overload.
- Mixing scores from different model versions or changing versions mid-request.
- Testing rollback with healthy control-plane connectivity only, or assuming a cold stable pool can take peak traffic instantly.
