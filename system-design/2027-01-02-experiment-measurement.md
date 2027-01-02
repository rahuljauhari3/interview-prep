# Design an A/B Experiment Measurement Pipeline

## Interviewer prompt

**Interviewer:** Design a service that assigns shoppers to control or treatment and reports whether they placed an order within 24 hours. The product team wants a live dashboard, but it also needs a final report it can reproduce after the experiment ends. App events can arrive late, arrive out of order, or be sent more than once.

### Targeted clarifying questions

| Candidate | Assumed interviewer answer |
|---|---|
| What is randomized? | A signed-in account, not a session or device. Each account stays in its variant within an experiment. |
| Who belongs in the denominator? | Every account whose enrollment was committed, even if the product never rendered or the exposure beacon was lost. Show measured exposures separately as a diagnostic. |
| What counts as a conversion? | At least one authoritative order from the enrolled account in the 24 hours after enrollment. Additional orders do not change this binary metric. |
| How late can input arrive? | Allow 48 hours of reporting grace after an account’s outcome window closes. Data later than the final report’s input cut is not silently added to it. |
| Can the dashboard be approximate? | Temporary lag is fine. Counts should be exact for the processed inputs, with an explicit distinction between provisional and final. |
| Is enrollment allowed to block checkout? | No. If enrollment cannot be confirmed quickly, the product may use its default experience. Checkout and order creation are outside this service. |

*Difficulty: senior. Focus: streaming correctness, skew, and reproducible analytics. The timing labels are the interview speaking budget; the full walkthrough is study material. The structure follows [Hello Interview’s Delivery Framework](https://www.hellointerview.com/learn/system-design/in-a-hurry/delivery): build one complete operation at a time before adding scale mechanisms.*

## 1. Requirements (~5 minutes)

**Core functionality**

1. Enroll an eligible account once per experiment and return its stable variant.
2. Accept client exposure observations and authoritative order events; publish provisional counts by variant.
3. Close enrollment and publish a versioned final report with a reproducible input cut.

**Non-functional targets**

| Dimension | Design target |
|---|---|
| Enrollment | p99 under 100 ms at 8,000 enrollment calls/s, measured at the product backend in-region. |
| Event ingestion | Sustain 60,000 events/s, including a single experiment that attracts 40% of those events. |
| Live dashboard | p95 event-to-visibility under 120 seconds from durable ingestion under healthy peak load. Show progress or stale status, not a claim of completeness. |
| Finalization | Publish within 30 minutes after the last outcome window and 48-hour grace period have ended, assuming required inputs are available. |
| Single-zone durability | Lose zero acknowledged enrollments or accepted events after the loss of one availability zone. |

**Consistency and availability.** Enrollment and variant identity are strongly consistent per experiment and account. An enrollment timeout is ambiguous: an account may already be enrolled; retry with the same account and experiment. The product may render the default experience on timeout, but any committed enrollment stays in the assigned arm for the primary analysis. The dashboard is eventually consistent; a final revision is immutable. Missing input delays finalization. We exclude anonymous identity stitching, arbitrary metric definitions, automatic significance decisions, and regional disaster recovery.

> **Say aloud:** “My numerator is accounts with an order, not number of orders. My denominator is enrolled accounts, not the subset whose app reported an exposure.”

## 2. Core entities (~2 minutes)

- **Experiment:** Eligibility rules, variant weights, an enrollment interval, and a metric definition.
- **Enrollment:** One committed assignment of one account to a variant in one experiment.
- **Observation:** A measured exposure or an authoritative order, with stable identity and event time.
- **Report revision:** Counts labeled provisional or final; a final revision has a manifest describing the input cut.

Keeping enrollment and exposure distinct matters. For example, if treatment makes a page slower and its exposure beacon fires less often, restricting analysis to accounts with beacons can change who is counted in each arm.

## 3. API or system interface (~5 minutes)

The product backend calls enrollment with a verified user assertion bound to its authenticated service identity. The API derives the account and tenant from that assertion and the service grant. Exposure identity also comes from a verified account context. Only the authenticated orders service can submit order events; it supplies the account from its authoritative order record. Only an authorized analyst can read a report.

### Enroll

```http
POST /v1/experiments/express-checkout/enrollments
Authorization: Bearer <product-service-token>
X-User-Assertion: <verified-account-assertion>
Content-Type: application/json

{}
```

```json
{"enrollment_id":"en32","variant":"treatment","enrolled_at":"2027-01-02T15:00:00Z"}
```

Return `201` for a new committed enrollment and `200` for an existing one, even after enrollment closes. An ineligible account or a new request after closing receives `409` with a reason. A retryable `503` does not imply the original write was rolled back.

### Submit an observation

```http
POST /v1/events
Authorization: Bearer <orders-service-token>
Content-Type: application/json

{"kind":"order","event_id":"order-582","account_ref":"acct-44",
 "occurred_at":"2027-01-02T16:00:00Z"}
```

```json
{"event_id":"order-582","status":"accepted"}
```

Return `202` after durable append; processing happens later. An exposure uses the same endpoint with `kind: "exposure"`, an enrollment ID, and its own stable event ID; the service checks the enrollment against the authenticated account. Producers retry with the original identity and payload. Conflicting payloads for one producer/event ID are flagged and withheld from automatic finalization until resolved.

### Read a report

```http
GET /v1/experiments/express-checkout/report?view=live
Authorization: Bearer <analyst-token>
```

```json
{"state":"provisional","as_of":"2027-01-02T16:01:00Z",
 "arms":{"control":{"enrolled":100,"converted":7},
         "treatment":{"enrolled":102,"converted":9}}}
```

`as_of` is the publication time, not an event-time completeness claim. `view=final` returns a revision ID and its input-cut metadata when ready, or `202` with `{"state":"pending"}`. Analysts fetch a named final revision to reproduce specific results.

## 4. Data flow

Commit enrollment → publish committed changes and incoming observations → match observations to enrollments → update provisional counts → close input at a recorded boundary → reconcile and publish the final revision.

## 5. High-level design (~10–15 minutes)

Start with a transactional regional database, an ingestion API, and a background aggregation worker. Keep the initial implementation simple: a single database can hold input events, enrollment, and report state before we split throughput across dedicated components.

```mermaid
flowchart TB
    P[Product backend] --> A[Experiment API]
    E[Event producers] --> A
    A --> D[(Regional database)]
    D --> W[Aggregation worker]
    W --> D
    U[Analyst dashboard] --> A
```

**Operation 1: Enroll an account.** Load the experiment’s eligibility and immutable variant weights. Map a deterministic hash of experiment and account to an allocation bucket. In a transaction, check for an existing enrollment, then admit a new row only if the experiment is open at the transaction’s authoritative admission point. Store `(experiment_id, account_id)` as a unique key; store `variant`, `enrollment_id`, `enrolled_at`, and `allocation_version`. Freeze weights for the life of this exercise. A stable bucket alone is not enough: the committed enrollment is evidence that the account belongs in the denominator.

**Operation 2: Ingest and compute.** Store observations by `(producer_id, event_id)` with `account_id`, `kind`, `occurred_at`, and `accepted_at`. Deduplicate retries, and maintain per-account outcome state for each enrollment. For an order to qualify, its trusted event time must be at or after enrollment and strictly before enrollment plus 24 hours. Live counts remain provisional because orders may arrive later. If an order arrives before the aggregator sees its enrollment, keep it in an indexed event store and reevaluate on enrollment arrival. Persist counts by experiment and arm so an analyst request does not scan raw events.

**Operation 3: Finalize and read.** At enrollment close, reject new memberships and identify the final enrollment snapshot. Wait until the last possible 24-hour outcome window and the 48-hour grace period end. Agree on an input cut, run a reconciliation from retained inputs, and write the final revision and its manifest atomically. In the single-store baseline, record a retained snapshot or materialized immutable input export for replay. The API keeps returning the provisional result if the final revision is not ready; the final endpoint reports pending.

> **Interviewer:** “An order arrived first. Is it automatically before enrollment?”
>
> **Candidate:** “No. Arrival order is a transport detail. I use the order’s trusted occurrence time and the recorded enrollment time to decide attribution.”

## 6. Deep dives (~10–15 minutes)

### A. Partition the event path without breaking the join

**Where the baseline breaks.** At an assumed 500 bytes per event, 60,000 events/s is 30 MB/s of payload. Sustained for a full day that would be about 2.6 TB before indexes or replication; peak may not last all day, but even a short burst makes row-by-row ingest and dashboard aggregation compete with enrollment.

**Compare options.** One partition per experiment gives an easy total within the partition, but a hot experiment would produce 24,000 events/s. Partitioning by event ID spreads writes but scatters related observations. Partitioning by tenant and account keeps order and enrollment data for each account together without concentrating the hot experiment on one key.

**Choose a replicated event log and keyed processing.** Publish enrollment rows through transactional change-data capture, which reads committed changes from the enrollment database. Append observations with durable multi-zone acknowledgment, and archive the log for replay. Normalize and route both streams by tenant and account to workers; separate topics need not be ordered relative to one another. Store recent unmatched orders by account, and on either side's arrival reevaluate the join. Maintain a binary conversion flag per enrollment and partition-local arm counters. When the flag first becomes true, increment the local counter in the same recoverable state update. Emit absolute, versioned counter snapshots per partition, so retrying a snapshot does not increment a dashboard total twice.

If a representative partition can safely process 2,000 events/s after benchmarking join and state-write costs, 30 perfectly balanced partitions would cover 60,000 events/s with no margin. Start with 48, or 96,000 events/s of nominal aggregate capacity, and test skew, enrollment traffic, and zone-loss placement separately. A single account sending disproportionate traffic is still a hot key; cap abusive input at ingestion and monitor per-partition rates, consumer age, and state-store growth.

### B. Close the report on a reproducible input cut

**Where the baseline breaks.** Stopping the live counter at a wall-clock deadline may omit queued events that were accepted before cutoff. Rerunning later over everything in storage may include arrivals the first report excluded. Neither gives a reproducible result.

**Compare options.** A watermark estimates progress in event time and is useful for provisional dashboards, but it cannot prove a device will never send another event. Waiting indefinitely maximizes eventual completeness but gives no reporting deadline. A declared acceptance cutoff plus a recorded input manifest makes the report reproducible with an explicit late-data policy.

**Choose a cutoff and a manifest.** Close enrollment against an authoritative policy gate. Capture the committed enrollment population, then wait through the last outcome window and grace period. Use durable ingestion timestamps for eligibility and record a barrier offset for every observation partition after the cutoff. Read through each barrier, include only records durably accepted by the cutoff, and verify that the archive covers every required offset. Record the enrollment snapshot reference, offsets, cutoff, metric definition version, and reconciliation code version in the manifest. If an input partition has not reached its barrier, leave the report pending. Publish the results and manifest via a single revision pointer update; retries can stage identical results without exposing partial counts.

**Worked example.** Enrollment is Monday at noon UTC. An order placed Tuesday at 11:55 UTC qualifies on outcome time even if it arrives Wednesday. An order placed Tuesday at 12:05 does not qualify even if it arrives instantly. If an otherwise qualifying order arrives after the report’s acceptance cutoff, it is excluded from that revision; an explicit correction can publish a new revision with a new manifest.

Track late arrivals beyond cutoff, archive gaps, conflicting duplicates, live-versus-final deltas, and enrollment-to-exposure ratios by arm. Measure time to final from grace-period end, not from when the batch job finally starts. The tradeoff is that late input can change our best estimate later, but it cannot silently rewrite a published result.

> **Say aloud:** “Event time decides whether the order qualifies. Durable acceptance time decides which report may include it. I need both.”

## 7. Final design, requirements check, and follow-ups

**Final design.** Keep enrollment in a strongly consistent, multi-zone store. Send observations to a durable log and join them by account for provisional reporting. Reconcile final counts from a frozen enrollment population and a versioned manifest of retained inputs.

| Requirement | How to verify |
|---|---|
| Stable assignment and low enrollment latency | Retry after dropping a committed response, switch devices, and load-test at 8,000 calls/s. |
| Exact binary outcomes and live visibility | Send duplicate and out-of-order events under a 60,000 events/s skewed load; compare to a reference calculation and measure visibility lag. |
| Reproducible final by deadline | Pause a partition before its barrier, restore it, then rerun against the named manifest and compare counts. |
| No acknowledged loss after one zone fails | Kill a zone around commit and log acknowledgment; verify input replay and enrollment state. |

**Interviewer:** Why not show order count divided by exposures?

**Candidate:** “That answers a different question and may compare different populations if treatment changes exposure reporting. The primary metric compares all enrolled accounts in their assigned groups. I still show exposure counts to debug delivery.”

**Interviewer:** Can the live conversion rate fall even though no orders were deleted?

**Candidate:** “Yes. New enrollments increase the denominator before their 24-hour windows mature. I label the live view provisional and show the share of accounts whose observation windows have closed.”

**Interviewer:** What if the system commits enrollment but the product times out and displays control?

**Candidate:** “The account stays in its assigned arm. That preserves the randomized comparison, though actual treatment delivery may be lower than intended. I’d monitor assignment-versus-exposure differences and investigate a large gap.”

**Common pitfalls**

- Using client-supplied variant labels as the source of truth.
- Counting duplicate orders or counting multiple orders as multiple converted accounts.
- Matching on arrival time or dropping an order because enrollment has not reached the consumer.
- Treating a live progress estimate as proof of final completeness.
- Calling a report reproducible without retaining the input manifest and metric version.
