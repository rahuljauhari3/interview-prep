# Design a Global Cloud Cost Allocation and Budget Guardrails Platform

**Difficulty:** Senior  
**Primary themes:** data pipelines, immutable evidence, versioned rules, queues, caching, consistency, reliability, and bounded overspend

> **Interview timing versus this walkthrough:** In a 45–60 minute interview, spend roughly 5 minutes on requirements, 2 minutes on entities, 5 minutes on interfaces, 10–15 minutes completing the baseline, and 10–15 minutes on the most important deep dives. This document is deliberately longer so that the reasoning, alternatives, failure modes, and follow-up answers are useful for study. Do not try to recite it verbatim.

This walkthrough follows the public [Hello Interview System Design Delivery Framework](https://www.hellointerview.com/learn/system-design/in-a-hurry/delivery): establish requirements, name the core entities, sketch the interface, build the simplest end-to-end design one operation at a time, and then harden the weakest parts. The problem, numbers, architecture, and explanations below are original.

---

## Interviewer prompt

> Design a platform for a large enterprise that imports cloud costs from AWS, Google Cloud, Azure, and internal infrastructure; assigns every cost to teams, products, and cost centers; lets users explore current and historical spend; and enforces budget guardrails.
>
> Provider exports arrive late and may later contain corrections, refunds, or credits. Allocation rules can change and shared costs may be split across many teams. The platform must preserve finance-grade evidence while giving engineering teams useful near-real-time budget signals.

The hard part is not drawing a dashboard. It is serving two truths without confusing them:

- an **authoritative financial view**, reproducible from provider evidence and approved rules; and
- a **provisional operational view**, fresh enough to warn or throttle before the final bill arrives.

---

## Targeted clarifying questions with assumed interviewer answers

**Candidate:** “Who are the main users?”  
**Interviewer:** “FinOps and finance administrators define allocation and budgets. Engineering leaders explore spend. Automated provisioning and deployment systems query guardrail decisions.”

**Candidate:** “Are we calculating public cloud prices from raw resource telemetry, or importing provider billing exports?”  
**Interviewer:** “Import provider billing exports as the financial source of truth. We may also ingest hourly usage estimates for fresher guardrails, but we do not recreate every provider pricing engine.”

**Candidate:** “What allocation dimensions matter?”  
**Interviewer:** “Tenant, legal entity, cost center, product, team, environment, and optionally workload. Direct tags and account ownership are common. Untagged and shared charges need rule-based splits.”

**Candidate:** “Can allocation rules be changed retroactively?”  
**Interviewer:** “Yes, but only through an explicit effective interval and an auditable recalculation. Published finance periods cannot silently change.”

**Candidate:** “What does a budget action do?”  
**Interviewer:** “At thresholds it may notify, require approval for new resources, reduce a quota, or deny a new deployment. It must never terminate existing production resources automatically in this interview.”

**Candidate:** “How exact must enforcement be?”  
**Interviewer:** “A monthly invoice and chargeback must reconcile exactly to imported authoritative evidence. A live guardrail may be conservative and can tolerate bounded overspend because cost data is delayed.”

**Candidate:** “What scale should I design for?”  
**Interviewer:** “Up to 50 enterprise tenants; 20 billion provider line items per month in aggregate; 500 million active resources; 200,000 budget evaluations per second at peak; and 10,000 interactive report queries per second.”

**Candidate:** “How fresh should data be?”  
**Interviewer:** “Provider-derived authoritative data should appear within 30 minutes of arrival. Operational estimates should reach guardrails within five minutes. Most dashboard queries should complete in under two seconds.”

**Candidate:** “What should remain out of scope?”  
**Interviewer:** “Cloud procurement, invoice payment, tax calculation, foreign-exchange trading, and resource termination. We expose actions to external deployment and quota systems.”

**Candidate:** “Is access tenant-wide?”  
**Interviewer:** “No. A user may see only selected legal entities or cost centers. Identity and tenant must come from authenticated claims, never from a trusted request-body field.”

### Scope statement to say aloud

> “I’ll design ingestion of versioned provider evidence, deterministic allocation into organizational dimensions, interactive cost reporting, and budget guardrails for new work. I’ll preserve authoritative and provisional amounts separately. I’ll leave invoice payment, tax, and destructive resource control out of scope.”

---

# 1. Requirements (~5 minutes)

## 1.1 Core functional requirements

Prioritize three capabilities.

### FR1 — Ingest and normalize cost evidence

- Import provider manifests and line items from object storage or export APIs.
- Preserve every received version and validate completeness, checksums, schema, and provenance.
- Normalize provider-specific fields without losing the original representation.
- Apply late charges, negations, refunds, credits, and replacements without destructive overwrites.

### FR2 — Allocate and query costs reproducibly

- Map normalized costs to organization dimensions using versioned, effective-dated rules.
- Support direct ownership, matching rules, fixed splits, proportional shared-cost splits, and an explicit unallocated bucket.
- Query spend by time, provider, service, account, product, team, cost center, environment, and allocation status.
- Recalculate a selected interval under a new draft rule set, compare it with the current publication, and explicitly publish it.

### FR3 — Evaluate budget guardrails

- Create budgets for a scope such as `(tenant, product, environment)` and a time window.
- Track authoritative spend plus a clearly labeled live estimate.
- Emit threshold transitions and return an allow, warn, require-approval, or deny-new-work decision.
- Keep decisions available during analytics or provider-export failures.

## 1.2 Quantified non-functional requirements

| Requirement | Target | Design consequence |
|---|---:|---|
| Volume | 20B source line items/month; 5× burst during month close | Partitioned object storage and stream processing; no row-at-a-time warehouse writes |
| Ingestion | authoritative data visible within 30 min of complete manifest arrival | Manifest-triggered parallel parsing and incremental materialization |
| Guardrail freshness | p99 ≤ 5 min from operational usage event; decision p99 < 50 ms | Separate streaming estimate path and local decision snapshots |
| Interactive query | p95 < 2 s for 90-day common reports; p99 < 8 s | pre-aggregations, columnar analytical store, result cache |
| Financial correctness | zero silent loss or double count; every published amount traceable to evidence and rule version | immutable raw evidence, exact IDs, conservation checks, publication manifests |
| Availability | guardrail reads 99.99%; ingestion/query 99.9% | multi-AZ decision cells; graceful degradation; asynchronous analytics |
| Isolation | one tenant’s burst or expensive query must not starve another | per-tenant quotas, weighted queues, workload pools, scoped cache keys |

## 1.3 Scale estimates that change the design

Assume 20 billion authoritative line items per 30-day month.

```text
20B / (30 × 86,400) ≈ 7,716 line items/s average
5× month-close burst ≈ 38,600 line items/s
```

If a normalized row averages 700 bytes before columnar compression:

```text
20B × 700 B ≈ 14 TB/month logical
At 4:1 columnar compression ≈ 3.5 TB/month
With raw evidence, indexes, aggregates, and replicas: plan for 10–15 TB/month
```

This does **not** justify putting every source row in an OLTP database. Raw files belong in immutable object storage, detail and aggregates in a partitioned analytical store, and only control metadata in a transactional database.

For guardrails, 200,000 evaluations/s at roughly 1 KB request and response is only hundreds of MB/s, but a centralized database lookup per decision would create a hot dependency. Budget snapshots must be pushed to regional evaluators and read from memory.

> **What I would say aloud:** “The source volume is large for row-oriented transactional storage but ordinary for partitioned columnar processing. The stricter design driver is the 50-millisecond guardrail path, so I’ll separate the financial data plane from a compact, pushed decision plane.”

## 1.4 Consistency and availability contract

Different data deserves different contracts.

| State | Contract |
|---|---|
| Imported evidence | immutable by `source_record_id` and `source_revision`; duplicate delivery is idempotent |
| Allocation publication | deterministic and immutable; exactly one active published version per tenant and accounting interval |
| Authoritative totals | eventually updated after a complete source revision; internally consistent to a publication watermark |
| Live estimate | monotonic only within an estimator epoch; explicitly provisional and reconcilable |
| Budget definition | linearizable update per budget; versioned snapshot distribution |
| Guardrail decision | locally available from a signed/versioned snapshot; bounded staleness and bounded overspend |
| Historical report | repeatable for an explicit `publication_id`; “latest” may advance between queries |

During a network partition, a regional guardrail cell may continue from its last unexpired snapshot and local allowance. It must not invent additional global budget capacity after its lease expires. Depending on policy, it either becomes conservative (`REQUIRE_APPROVAL`/`DENY_NEW_WORK`) or uses a configured emergency allowance.

The key promise is:

> Published finance views are correct and reproducible; live enforcement is highly available but explicitly bounded rather than falsely “exact.”

---

# 2. Core entities (~2 minutes)

Name the nouns before designing tables.

| Entity | Purpose |
|---|---|
| **SourceExport** | One provider manifest or export revision, including provenance and completeness state |
| **CostRecord** | Normalized, immutable charge, credit, refund, correction, or estimate |
| **ResourceIdentity** | Temporal mapping from provider resource/account metadata to enterprise ownership context |
| **AllocationRuleSet** | Immutable version of ordered match and split rules with an effective interval |
| **AllocationEntry** | A cost-record amount assigned to one target under one rule-set version |
| **Publication** | Frozen, queryable result for a tenant and accounting interval, with input and output watermarks |
| **Budget** | Scope, period, limit, thresholds, action policy, and version |
| **BudgetSnapshot** | Compact regional decision state: committed amount, estimate, reserved allowance, and expiry |
| **GuardrailDecision** | Auditable allow/warn/approval/deny result for an idempotent operation |

Why distinguish `CostRecord` from `AllocationEntry`? One provider charge may be split 40/35/25 among three teams. Copying or mutating the source record would destroy reconciliation. Instead:

```text
sum(AllocationEntry.amount for CostRecord X) == CostRecord.allocatable_amount
```

Every publication should satisfy that conservation invariant, including the explicit `UNALLOCATED` target.

> **What I would say aloud:** “The source record is evidence; the allocation entry is an interpretation. Keeping them separate lets me change rules without rewriting history and lets finance prove that allocations conserve every cent.”

---

# 3. API or system interface (~5 minutes)

External identity comes from a verified session or workload token. Examples show `tenant_id` in URLs for readability, but the service verifies it against authentication claims. Callers cannot select an arbitrary tenant in the body.

## 3.1 Register or discover an export

Usually a provider connector calls this after listing an object-store manifest.

```http
POST /v1/providers/aws/exports
Authorization: Bearer <connector-workload-token>
Idempotency-Key: aws-payer-44-2026-12-r17
Content-Type: application/json

{
  "provider_account_ref": "payer-44",
  "billing_period": "2026-12",
  "source_revision": "r17",
  "manifest_uri": "s3://cur-prod/2026-12/manifest-r17.json",
  "manifest_sha256": "c08f...91ab"
}
```

```json
{
  "export_id": "exp_01K...",
  "state": "DISCOVERED",
  "duplicate": false
}
```

The connector identity determines which provider accounts it may import. The API stores metadata, not file bytes.

## 3.2 Create and validate an allocation rule set

```http
POST /v1/allocation-rule-sets
Authorization: Bearer <finops-admin-token>
Idempotency-Key: december-reorg-v3
Content-Type: application/json

{
  "name": "2027 operating model preview",
  "effective_from": "2027-01-01T00:00:00Z",
  "effective_to": null,
  "base_publication_id": "pub_2026_12_v5",
  "rules": [
    {
      "priority": 10,
      "match": {"tag.cost_center": "payments"},
      "allocate": [{"target": "cc_payments", "percent": 100}]
    },
    {
      "priority": 200,
      "match": {"service": "shared-network"},
      "allocate_by_metric": {
        "target_set": "active_products",
        "metric": "egress_bytes",
        "window": "calendar_month"
      }
    }
  ]
}
```

```json
{
  "rule_set_id": "ars_0194",
  "version": 3,
  "state": "DRAFT",
  "validation": {
    "syntax": "PASS",
    "overlap_warnings": 2,
    "estimated_unallocated_percent": 1.8
  }
}
```

Rule order and rounding policy are part of the immutable version. Publishing requires a separate authorized operation.

## 3.3 Preview and publish recalculation

```http
POST /v1/recalculations
Authorization: Bearer <finops-admin-token>
Idempotency-Key: preview-2026-q4-v3
Content-Type: application/json

{
  "rule_set_id": "ars_0194",
  "interval": {"from": "2026-10-01", "to": "2026-12-31"},
  "mode": "PREVIEW"
}
```

```json
{
  "recalculation_id": "recalc_781",
  "state": "QUEUED",
  "status_url": "/v1/recalculations/recalc_781"
}
```

After review:

```http
POST /v1/recalculations/recalc_781/publish
Authorization: Bearer <finance-approver-token>
If-Match: "recalc-result-sha256:12df..."
Idempotency-Key: approve-recalc-781
```

The compare-and-publish step prevents approving a result that changed after review.

## 3.4 Query costs

```http
POST /v1/cost-query
Authorization: Bearer <engineering-leader-token>
Content-Type: application/json

{
  "time_range": {"from": "2026-12-01", "to": "2026-12-23"},
  "view": "AUTHORITATIVE",
  "publication": "LATEST_COMPLETE",
  "group_by": ["product", "service", "day"],
  "filters": {"environment": ["production"]},
  "metrics": ["net_cost", "amortized_cost"],
  "page_size": 500
}
```

```json
{
  "publication_id": "pub_2026_12_v8",
  "source_watermark": "2026-12-23T03:00:00Z",
  "currency": "USD",
  "provisional": false,
  "rows": [
    {"product":"checkout", "service":"compute", "day":"2026-12-22", "net_cost":"1842.17"}
  ],
  "next_cursor": "eyJrZXkiOi..."
}
```

The response always carries the publication and watermark. A cursor pins subsequent pages to that publication.

## 3.5 Create a budget

```http
POST /v1/budgets
Authorization: Bearer <finops-admin-token>
Idempotency-Key: checkout-prod-jan-budget
Content-Type: application/json

{
  "scope": {"product":"checkout", "environment":"production"},
  "period": "MONTHLY",
  "limit": {"amount":"500000.00", "currency":"USD"},
  "thresholds": [
    {"percent":80, "action":"WARN"},
    {"percent":95, "action":"REQUIRE_APPROVAL"},
    {"percent":100, "action":"DENY_NEW_WORK"}
  ],
  "max_regional_allowance": {"percent":2}
}
```

## 3.6 Evaluate a guardrail

```http
POST /v1/guardrails/evaluate
Authorization: Bearer <deployment-controller-token>
Idempotency-Key: deploy_8f2_attempt_1
Content-Type: application/json

{
  "operation": "CREATE_DEPLOYMENT",
  "resource_scope": {"product":"checkout", "environment":"production"},
  "estimated_incremental_cost": {"amount":"4200.00", "currency":"USD"}
}
```

```json
{
  "decision_id": "gdec_0171",
  "decision": "REQUIRE_APPROVAL",
  "budget_id": "bud_991",
  "budget_version": 7,
  "snapshot_version": 88412,
  "current_authoritative": "451230.44",
  "current_estimate": "22489.09",
  "reserved_after_decision": "8500.00",
  "snapshot_expires_at": "2026-12-23T05:15:00Z"
}
```

The platform reserves the estimated incremental cost when appropriate. A later settle/cancel call releases or replaces the reservation; otherwise it expires conservatively.

---

# 4. Data flow

This problem benefits from separating four flows.

1. **Authoritative ingestion:** provider export → immutable evidence → normalized records.
2. **Allocation:** normalized records + resource history + rule version → allocation entries → publication.
3. **Analytics:** publication → aggregates/indexes/cache → authorized query.
4. **Guardrails:** operational estimates + authoritative checkpoints + reservations → compact budget snapshot → regional decisions.

```mermaid
flowchart TD
    P["Provider exports"] --> I["Ingestion pipeline"]
    I --> E[("Immutable evidence lake")]
    E --> A["Allocation engine"]
    R["Versioned rules + ownership history"] --> A
    A --> W[("Published cost warehouse")]
    W --> Q["Query service + cache"]
    W --> B["Budget authority"]
    U["Operational usage estimates"] --> B
    B --> G["Regional guardrail cells"]
```

The authoritative and estimate paths meet at the budget authority, but an estimate never mutates evidence or masquerades as invoiced cost.

---

# 5. High-level design (~10–15 minutes)

Build the simplest complete design one operation at a time.

## 5.1 Operation 1: ingest one provider export safely

### Baseline components

- **Provider connector:** discovers manifests using workload identity.
- **Export API:** authenticates connector, deduplicates discovery, records state.
- **Control database:** relational, multi-AZ; stores export metadata and state transitions.
- **Object storage evidence lake:** stores original manifests/files under immutable versioned keys.
- **Durable work queue:** fans out file parsing.
- **Normalizer workers:** validate, parse, and write normalized columnar partitions.
- **Publication coordinator:** commits a normalized dataset only after completeness checks.

Relevant control metadata appears when the components need it:

```text
SourceExport
  export_id, tenant_id, provider, provider_account_ref
  billing_period, source_revision, manifest_digest
  discovered_at, state, expected_files, accepted_files
  input_bytes, record_count, source_watermark

SourceFile
  export_id, file_id, uri, expected_digest, observed_digest
  size, parse_state, output_partition_manifest
```

### Request and state trace

1. Connector lists provider export location and finds manifest `r17`.
2. It calls `POST /exports` with a stable idempotency key.
3. Export API inserts `SourceExport(state=DISCOVERED)` under a unique constraint on `(tenant, provider account, billing period, source revision)`.
4. A fetch worker copies the manifest and files to immutable evidence storage and verifies digests.
5. Once the manifest is valid, a transaction changes the export to `FETCHED` and creates outbox tasks for each file.
6. An outbox relay publishes parse tasks. Duplicate tasks are safe because `(export_id, file_id)` is unique.
7. Normalizers parse in parallel, preserve provider identifiers and decimal amounts, and emit partition manifests rather than millions of database inserts.
8. The coordinator checks expected versus accepted file count, byte count, per-file digest, record count, and schema errors.
9. It writes a normalized dataset manifest, then atomically marks the export `NORMALIZED` with that manifest digest.

Do not publish file outputs individually as “latest.” A partial export would temporarily understate cost. Readers see the previous complete revision until the new manifest commits.

### Baseline record fields

```text
CostRecord
  tenant_id, provider, provider_account_ref
  source_export_id, source_record_id, source_revision
  usage_start, usage_end, invoice_period, export_time
  resource_id, service, sku, region
  tags_snapshot, provider_hierarchy_snapshot
  charge_type: USAGE | CREDIT | REFUND | TAX | SUPPORT | CORRECTION
  gross_amount, credit_amount, net_amount, currency
  correction_of_record_id?, evidence_pointer
```

Use fixed-point decimal or integer minor units plus currency, never binary floating point for money.

> **What I would say aloud:** “I publish a manifest, not individual rows. The old complete revision remains readable while the new export parses, so retries and partial files cannot make the dashboard oscillate through incomplete totals.”

## 5.2 Operation 2: allocate one complete export

### Start with the simplest rule engine

The allocation coordinator selects:

- normalized dataset manifest `N`;
- resource-identity snapshot `H` valid for the usage interval;
- one immutable allocation rule set `R`;
- rounding policy and reporting currency policy.

It creates an `AllocationRun`:

```text
AllocationRun
  run_id, tenant_id, interval
  normalized_manifest_digest
  identity_snapshot_version, rule_set_id, rule_set_version
  state, partition_count, completed_partitions
  input_amount, output_amount, unallocated_amount
  result_manifest_digest
```

The run planner partitions input by tenant, billing period, provider, and a hash/range of source record ID. Workers apply ordered rules:

1. direct account/project ownership;
2. resource ownership valid at `usage_start`;
3. tag/label and service rules;
4. fixed or metric-weighted shared-cost rules;
5. explicit `UNALLOCATED` fallback.

Each output entry carries lineage:

```text
AllocationEntry
  publication_candidate_id, source_record_id
  target_type, target_id
  allocated_amount, currency
  rule_id, rule_set_version, identity_snapshot_version
  split_numerator, split_denominator, rounding_adjustment
```

For a $100 shared platform charge split by 50%, 30%, and 20%, output three entries referencing the same source. If rounding produces one leftover cent, assign it by a deterministic largest-remainder method and record the adjustment.

### Conservation before publication

Workers write immutable output partitions and partition summaries. The coordinator verifies:

```text
Σ source allocatable amount == Σ allocated amount
source record count == distinct processed source record count
every source record has ≥1 allocation entry
all output partitions match expected digests
```

Only then does it create a `Publication` manifest and make it active with one transactional compare-and-swap:

```text
Publication
  publication_id, tenant_id, interval
  source_watermarks, input_manifest_digest
  rule_set_version, identity_snapshot_version
  allocation_manifest_digest, aggregate_manifest_digest
  previous_publication_id, state, published_at, approved_by
```

The transactional database stores the active pointer; bulk data remains in analytical/object storage.

### Why the queue is not the source of truth

The queue delivers work at least once. `AllocationRun` plus immutable manifests determine truth. If a message disappears after a worker wrote output, the reconciler observes the partition manifest and marks it complete. If a worker dies before committing, the lease expires and another retries.

## 5.3 Operation 3: serve a cost query

### Baseline read path

1. Gateway authenticates user and derives tenant, allowed legal entities, and cost-center scopes.
2. Query service resolves `LATEST_COMPLETE` to a concrete `publication_id`.
3. It canonicalizes the query: publication, authorized scope, filters, grouping, metrics, currency view, page size.
4. It checks an encrypted tenant-scoped result cache.
5. On a miss, query planner chooses daily/monthly aggregate tables if they satisfy the request; otherwise it scans detailed columnar partitions.
6. Analytical store returns rows. Query service applies defense-in-depth row policy and response limits.
7. Result is cached under the full authorization and publication fingerprint.

Common aggregates:

```text
DailyCostAggregate
  publication_id, tenant_id, usage_day
  provider, account, service, region
  legal_entity, cost_center, product, team, environment
  gross_cost, credits, net_cost, amortized_cost
  source_record_count, unallocated_cost
```

The cache key must include at least:

```text
hash(tenant_id, principal_scope_fingerprint, publication_id,
     canonical_query, schema_version, currency_policy_version)
```

Never key only by the visible SQL or URL; two users may have different row entitlements.

The cursor includes the publication and last group key, signed by the service. New publications do not change an in-progress pagination session.

## 5.4 Operation 4: evaluate a budget guardrail

### Baseline budget authority

The budget service consumes publication changes and provisional usage aggregates. For every budget it calculates:

```text
effective_spend = authoritative_spend
                + provisional_delta_since_authoritative_watermark
                + outstanding_reservations
                + configured_safety_margin
```

It creates a compact signed snapshot:

```text
BudgetSnapshot
  budget_id, budget_version, scope_hash, period
  authoritative_amount, authoritative_watermark
  estimated_delta, estimate_watermark
  global_reserved, regional_allowance
  thresholds, action_policy
  snapshot_version, issued_at, expires_at, signature
```

Snapshots stream to regional guardrail cells. Each cell stores them in a replicated local key-value store and memory. Evaluation is a local lookup plus an atomic reservation against regional allowance.

### Decision trace

1. Deployment controller calls `evaluate` with authenticated identity, stable operation key, scope, and estimated incremental cost.
2. Regional cell finds matching budgets from an in-memory scope index.
3. It loads current snapshot and checks signature, version, and expiry.
4. Under an atomic compare-and-swap, it deduplicates the operation key and reserves cost from the region’s allowance.
5. It computes post-operation threshold and returns the strongest action across matching budgets.
6. It appends an auditable `GuardrailDecision` asynchronously; the local reservation state is synchronously replicated within the cell.
7. The caller later settles actual expected cost or cancels. Unsettled reservations expire after policy-defined time.

This baseline is complete: evidence arrives, cost is allocated and queried, and guardrails act without depending on the warehouse for every request.

---

# 6. Deep dives (~10–15 minutes)

## Deep dive 1 — Provider revisions, duplicates, and corrections without double counting

### Where the baseline breaks

Provider exports do not share one update model. One export may be a cumulative monthly snapshot whose new revision replaces the prior revision. Another may append correction rows that negate and replace previous charges. Files may be copied twice, arrive out of order, or be reissued with the same human-readable name.

If we naïvely append every cumulative revision, totals multiply. If we overwrite yesterday’s rows, we lose evidence and cannot reproduce an old publication. If we deduplicate by a weak tuple such as `(resource, hour, SKU)`, distinct valid charges may collapse.

### Plausible approaches

| Approach | Strength | Failure |
|---|---|---|
| Overwrite current table | simple latest query | destroys evidence and old publications |
| Append all files and sum | preserves bytes | cumulative revisions double count |
| Generic field-based dedup | provider-neutral | weak keys create false matches; schema changes break identity |
| Provider adapter + immutable revisions + active manifests | exact, auditable | adapter complexity and more storage |

### Selected design

Use a provider-specific adapter behind a normalized contract.

For each source, define:

- how an export revision is identified;
- whether it is cumulative, incremental, or corrective;
- its stable record identity when available;
- how corrections reference or negate prior records;
- what makes a manifest complete;
- the expected publication and invoice latency.

For a cumulative source, normalize every revision but publish only the selected complete revision for that provider account and billing period. Compute a partition-level diff from revision `r16` to `r17` to update downstream allocation incrementally, while retaining both manifests.

For an append/correction source, append distinct source records. A negation is a new record with its own ID and a lineage link to the original. The aggregate naturally becomes original + negation + replacement.

The authoritative identity hierarchy is:

1. provider-issued immutable line-item ID;
2. provider-documented compound key plus revision semantics;
3. as a last resort, a canonical record digest scoped to export revision—never a cross-revision assumption without evidence.

### Atomic state plus outbox

When an export becomes complete, the control transaction writes:

- the new selected source revision pointer;
- the normalized manifest digest;
- an outbox event `SourceRevisionSelected`.

Allocation work starts from that outbox. A crash cannot expose a pointer without eventually dispatching work. Duplicate dispatch is harmless because an allocation run is unique on `(tenant, source manifest, rule set, identity snapshot)`.

### Failure modes and recovery

| Failure | Response |
|---|---|
| Manifest arrives before all files | remain `FETCHING`; never publish partial revision |
| Same file delivered twice | digest and unique file identity return prior status |
| Parser crashes midway | immutable output attempt is orphaned; lease retry publishes one partition manifest |
| Provider silently changes a file under same URI | digest mismatch quarantines export; page operator |
| Later revision is smaller | accept only through documented cumulative semantics; compare anomaly thresholds |
| Correction references missing original | retain in suspense partition, alert, and retry after backfill |
| Queue unavailable after DB commit | outbox relay retries; reconciler scans old undispatched rows |

### Observability and invariants

Monitor per provider/account/period:

- discovery-to-complete and complete-to-visible latency;
- expected versus fetched files/bytes;
- revision record/amount delta;
- duplicates by reason;
- schema drift and quarantined amount;
- correction-reference miss rate;
- selected revision versus latest discovered revision;
- provider invoice total versus normalized authoritative total.

An unexplained 30% fall in a cumulative revision is not “fresh savings”; it is a reason to pause publication.

> **What I would say aloud:** “Exactly-once delivery is not my premise. I make evidence immutable, model each provider’s revision semantics explicitly, and atomically select complete manifests. At-least-once work can then be retried without creating two financial truths.”

## Deep dive 2 — Retroactive ownership and allocation rules with reproducible publications

### Where the baseline breaks

Suppose a resource moves from Team A to Team B on December 15, a tag is fixed on December 20, and finance later decides that shared networking cost should be split by egress rather than headcount from December 1. A current-state join assigns the entire month to the resource’s latest owner. Mutating old allocations makes yesterday’s board report irreproducible.

Shared-cost rules also create dependencies: a support charge may be proportional to each product’s directly allocated spend. If workers calculate it before direct costs finish, results vary by execution order.

### Plausible approaches

| Approach | Strength | Failure |
|---|---|---|
| Join against current resource table | easy | rewrites history accidentally |
| Mutate allocation rows in place | low storage | no reproducibility or safe approval |
| Event source every query | perfect raw history | too slow and costly for interactive reporting |
| Bitemporal inputs + immutable recalculation + publication pointer | reproducible and queryable | extra storage and lifecycle management |

### Selected design: bitemporal inputs

Maintain resource identity with two time dimensions:

- **valid time:** when ownership was true in the business world;
- **system time:** when the platform learned or approved it.

```text
ResourceIdentityVersion
  tenant_id, provider_resource_id
  valid_from, valid_to
  recorded_from, recorded_to
  account, product, team, cost_center, environment
  source, confidence, approved_by
```

This answers two different questions:

- “Using knowledge available on December 10, what report did we publish?”
- “Using corrected knowledge now, what should December have allocated?”

Rule sets are immutable and effective-dated. Editing creates a new version. A recalculation pins both the rule set and identity snapshot.

### Plan allocation as stages

Build a small dependency DAG of rule stages:

1. direct allocation;
2. fixed shared-cost allocation;
3. metric-dependent allocation, after its metric snapshot is complete;
4. spend-proportional allocation, after direct-cost aggregates are complete;
5. unallocated fallback and validation.

Reject cyclic dependencies such as “allocate platform cost proportional to totals that already include platform cost,” unless the rule defines a documented fixed-point method and convergence tolerance. In an interview, rejecting cycles is the safer scope.

Each stage writes immutable partitions keyed by recalculation and stage. Workers use leased tasks, but the stage coordinator advances only when all expected partitions and summaries exist.

### Preview, compare, approve, publish

A retroactive change follows this workflow:

1. Create `DRAFT` rule set.
2. Run a sampled preview for quick feedback.
3. Run full recalculation against pinned input manifests.
4. Produce a comparison report: amount moved by team, newly allocated/unallocated amount, top affected records, and invariant results.
5. Finance approver signs the exact result digest.
6. Publish a new immutable `Publication`; atomically move the “latest” pointer if its expected predecessor still matches.

If another source correction publishes during review, the compare-and-swap fails. The approver must either publish the pinned older-input result intentionally to a named version or rerun against the new source watermark. Silent rebasing is forbidden.

### Cache and query consequences

Publication IDs make invalidation simple. Cached results for old publications remain correct until retention expiry. “Latest” resolution has a short TTL or push invalidation, but once resolved, a query pins the ID.

For large recalculations, avoid flooding the live queue:

- separate interactive/source-update/recalculation pools;
- weighted fair scheduling by tenant;
- per-tenant maximum concurrent partitions;
- pause recalculation when query latency or fresh-data SLOs degrade;
- checkpoint stage manifests so a pause does not restart work.

### Reliability and observability

Key metrics and invariants:

- input versus output conservation by currency;
- number and amount of missing targets;
- rule hit distribution and shadowed-rule warnings;
- allocation fan-out per source record;
- stage queue age, retries, and stragglers;
- publication pointer conflicts;
- difference between draft and current by dimension;
- reproducibility audit: rerun sampled partitions and compare digest.

Backups are not enough. Periodically restore control metadata, fetch referenced evidence objects, rerun a historical sample, and verify the published digest.

> **What I would say aloud:** “I never edit a finance report in place. Every report pins source, ownership, rule, and metric versions. A retroactive change creates a new candidate, shows its delta, and moves the latest pointer only after approval.”

## Deep dive 3 — Low-latency guardrails with delayed data and bounded overspend

### Where the baseline breaks

Provider exports can lag hours. Even a five-minute usage estimate cannot know the final discounted or corrected price. Meanwhile, 200,000 decisions per second across regions cannot synchronously serialize on one global budget row. Independent regional decisions, however, can each spend the same remaining budget.

There is no architecture that offers exact global cost enforcement, 50-millisecond regional latency, partition availability, and delayed uncertain prices simultaneously. State the trade-off.

### Plausible approaches

| Approach | Consistency | Availability/latency | Problem |
|---|---|---|---|
| Global linearizable counter | strongest | WAN latency; global dependency | estimate still differs from final bill |
| Independent regional counters | available | excellent | unbounded aggregate overspend |
| Periodic snapshots only | simple | excellent | every region can act on same remaining amount |
| Escrowed regional allowances | bounded overspend | local fast path | stranded allowance and redistribution complexity |

### Selected design: hierarchical escrow

The budget authority is the owner of global remaining capacity. It delegates non-overlapping **allowances** to regions. If the budget has $50,000 remaining, it might allocate:

```text
us-east:     $20,000
us-west:     $10,000
eu-west:     $10,000
central reserve: $10,000
```

The sum of active regional allowances plus committed/reserved spend never exceeds the authority’s safe remaining estimate.

A region atomically deducts a caller’s reservation from only its allowance. It can decide locally without double spending another region’s share. When allowance falls below a threshold, the region requests more. The authority transfers rights from the central reserve or another region using epochs and idempotent transfer IDs.

### Fencing and lease epochs

Each allowance has `(budget_id, region, epoch, amount, expires_at)`. A newly issued epoch fences the old one. The regional cell includes epoch in reservation logs and sync messages. The authority rejects settlements from a stale epoch except as reconciled historical usage; it never reissues uncertain unused rights until the old lease expires plus clock-skew margin.

Cells use a consensus-replicated local store for reservation CAS operations. An in-memory cache accelerates reads, but reservation truth is not only in process memory.

### Conservative cost estimation

For a requested deployment, estimate expected monthly incremental cost from approved catalogs and resource shape. Apply configurable safety factors for:

- uncertain runtime hours;
- data transfer;
- regional price variation;
- missing discounts;
- stale usage telemetry.

The platform shows the estimate and margin; it does not claim invoice exactness. As actual operational usage arrives, settle reservations toward estimates. When authoritative cost catches up, replace the overlapping provisional delta instead of adding both.

Maintain watermarks:

```text
authoritative through T1
provisional usage for (T1, T2]
outstanding reservations after T2
```

This prevents double counting provisional usage already included in a new publication.

### Behavior during failures

| Failure | Policy |
|---|---|
| Analytics warehouse down | guardrails continue from pushed snapshots and local allowances |
| Estimate stream delayed | increase safety margin; expose stale watermark |
| Authority unreachable | spend existing unexpired allowance only |
| Regional allowance exhausted | request approval/deny new work; do not borrow implicitly |
| Snapshot expired | fail according to budget policy; production may warn while sandbox denies |
| Decision response times out | caller retries same idempotency key and receives same reservation/decision |
| Caller never settles | reservation expires after bounded TTL; anomaly metric records leak |
| Cell loses quorum | route to another cell in region; no single-node decisions |

### Bounded-overspend calculation

If policy gives each of five regions at most 2% of a $500,000 monthly budget as outstanding allowance, the worst simultaneous delegated exposure is:

```text
5 × 2% × $500,000 = $50,000
```

That 10% bound may be unacceptable. Instead allocate by observed demand with a global cap, for example 3% total outstanding regional allowance plus 1% emergency reserve:

```text
normal delegated exposure ≤ $15,000
emergency reserve ≤ $5,000
```

This arithmetic changes the design: `max_regional_allowance` cannot mean 2% independently in every region. The authority must enforce a global sum and distribute a shared pool.

### Threshold transitions and notification queues

Do not emit a notification on every evaluation above 80%. Persist a threshold state machine:

```text
BELOW_80 -> WARN_80 -> APPROVAL_95 -> DENY_100
```

Only transitions create outbox events. Use hysteresis before moving downward, for example from 80% warning back to normal only below 77%, preventing correction noise from flapping alerts. Notification delivery is asynchronous and at least once with `threshold_transition_id` as the deduplication key.

### Observability

Dashboards should expose:

- decision latency, result, and cache/snapshot age by region;
- allowance granted, reserved, settled, expired, and stranded;
- global conservation: authority reserve + regional rights + committed reservations;
- authoritative versus provisional drift;
- estimate error after reconciliation;
- threshold transition count and flapping;
- idempotency hit/conflict rate;
- fail-open/fail-closed decisions and reason;
- deny rate caused by stale data versus actual budget exhaustion.

> **What I would say aloud:** “I cannot make a delayed price signal globally exact. I can make the uncertainty explicit and bound concurrent overspend. The authority escrows non-overlapping allowance to regions; local cells spend only those rights and become conservative when rights or snapshots expire.”

---

# 7. Final design

## 7.1 Concise architecture

```mermaid
flowchart TD
    C["Provider connectors"] --> X["Export control + outbox"]
    X --> L[("Immutable raw lake")]
    X --> N["Parallel normalizers"]
    N --> D[("Normalized manifests")]
    D --> A["Versioned allocation DAG"]
    M["Identity + rule snapshots"] --> A
    A --> P[("Immutable publications")]
    P --> Q["Authorized query service"]
    Q --> K[("Scoped result cache")]
    P --> U["Budget authority"]
    S["Usage estimate stream"] --> U
    U --> G["Regional escrowed guardrails"]
```

### Final design narrative

1. Provider-specific connectors discover export manifests and register them idempotently.
2. The platform copies and verifies original files into immutable evidence storage.
3. At-least-once parse tasks create normalized columnar partitions; a complete manifest is the atomic visibility boundary.
4. Allocation runs pin source manifests, bitemporal ownership, metric snapshots, and an immutable rule set.
5. Staged workers write allocation entries with lineage. Conservation checks gate an immutable publication.
6. A transactional pointer selects the latest publication; old versions remain reproducible.
7. Query service resolves and pins a publication, enforces row scope, chooses aggregates or detail, and caches under tenant, authorization, publication, and query fingerprints.
8. Budget authority combines authoritative checkpoints, non-overlapping provisional deltas, reservations, and safety margins.
9. It escrows bounded allowances to multi-AZ regional cells. Cells make low-latency idempotent decisions without a WAN database call.
10. Outbox events, reconcilers, manifests, epochs, and invariants make retries safe and failures observable.

## 7.2 Requirements check

| Requirement | How the design satisfies it |
|---|---|
| Import multi-cloud costs | provider adapters, immutable evidence, normalized manifests |
| Handle late/corrected data | explicit revision semantics, correction lineage, new publications |
| Allocate direct/shared cost | ordered and staged rules, temporal identity, metric snapshots, deterministic rounding |
| Reproducible finance view | pinned inputs, immutable publication manifests, conservation and approval |
| Fast exploration | columnar store, aggregates, pruning, publication-scoped result cache |
| Fresh guardrails | estimate stream plus pushed budget snapshots |
| Low-latency decisions | regional in-memory index and locally replicated reservation state |
| Bounded consistency | escrowed allowance, expiries, epochs, conservative partition behavior |
| High availability | multi-AZ services, async analytics, old-complete publication fallback |
| Tenant isolation | claim-derived identity, scoped rows/caches, fair queues and workload pools |

## 7.3 A 90-second closing summary to say aloud

> “I separated evidence, interpretation, and enforcement. Provider files are copied and verified into immutable storage. Provider-specific adapters normalize complete revisions into manifest-addressed partitions. Allocation runs pin source, temporal ownership, metric, and rule versions, then publish only after amount conservation and completeness checks. Reports pin immutable publication IDs, use columnar aggregates, and cache under the caller’s authorization scope.
>
> “For guardrails, I do not pretend delayed billing data is exact. A budget authority combines the authoritative watermark, only the newer provisional interval, outstanding reservations, and a safety margin. It delegates non-overlapping allowances to regional multi-AZ cells, so decisions stay under 50 milliseconds and overspend is bounded during partitions. Versioned snapshots, lease epochs, idempotency keys, outboxes, reconcilers, and continuous invariants cover ambiguous retries and recovery.”

---

## Realistic interviewer follow-up questions with strong sample answers

### 1. Why not store all cost records in PostgreSQL?

**Strong answer:** “Control metadata benefits from transactions and indexes, but 20 billion monthly detail rows are scan-oriented and append-heavy. I keep source and normalized partitions in object/columnar storage, materialize aggregates in an analytical store, and keep manifests, approvals, pointers, budgets, and idempotency records in relational storage.”

### 2. What does “exactly once” mean here?

**Strong answer:** “Not exactly-once message delivery. It means one logical financial effect per source identity in a selected source revision. Immutable IDs, unique run keys, atomic state-plus-outbox, manifest publication, and conservation checks give that business property on top of at-least-once execution.”

### 3. How do you stop a Bloom filter false positive from dropping money?

**Strong answer:** “A Bloom filter may avoid a lookup on definite absence, but a positive must be verified in the exact identity index. Probabilistic structures cannot make the final financial deduplication decision.”

### 4. How do you handle currencies?

**Strong answer:** “Preserve original amount and currency. A reporting view may add converted amount using a pinned FX policy and rate version. Never overwrite source currency. Conservation is checked per currency before conversion; cross-currency totals identify their rate snapshot.”

### 5. What if a tag changes today but finance wants it applied to all of last month?

**Strong answer:** “That is an explicit retroactive identity or rule version, not an in-place update. Run a recalculation over the selected interval, show the delta, approve the exact result digest, and publish a new version. Existing publications remain reproducible.”

### 6. Can two rules match one line item?

**Strong answer:** “The rule language has explicit semantics: usually first terminal match by priority, while a split rule intentionally produces several entries. Validation warns about shadowed overlaps. The applied rule ID is stored on every allocation entry.”

### 7. How do proportional shared costs avoid recursion?

**Strong answer:** “Compile rules into stages and restrict the denominator to an earlier completed stage, such as direct spend. Reject dependency cycles by default. If the business requires iterative allocation, define convergence and rounding explicitly, but I would keep that outside the baseline.”

### 8. How do you prevent stale result-cache authorization?

**Strong answer:** “The key contains a principal-scope or entitlement-version fingerprint. An access revocation increments that version or invalidates the subject’s entries. Defense-in-depth row policies remain at the analytical layer. Highly sensitive exports can bypass shared caching.”

### 9. A user loads page two after a new publication. What happens?

**Strong answer:** “The signed cursor pins page one’s publication ID and last group key, so page two remains repeatable. A new query for `LATEST_COMPLETE` may resolve to the newer publication.”

### 10. Why not call the budget authority synchronously from every region?

**Strong answer:** “It would place WAN latency and one global failure domain on every deployment. Escrow gives each region disjoint rights, preserving local latency and partition availability while bounding total exposure.”

### 11. What if a region spends allowance and crashes before reporting it?

**Strong answer:** “Reservations are synchronously replicated inside the regional cell before success. The authority treats granted rights as unavailable globally until settlement or lease expiry plus skew margin. It never immediately reallocates merely because the region is unreachable.”

### 12. Would you fail open or fail closed on an expired snapshot?

**Strong answer:** “Make it budget-policy-specific. A production emergency path may return `REQUIRE_APPROVAL` with a small pre-authorized emergency allowance; a sandbox cost cap may deny. The response and audit event explicitly say the reason was stale control state.”

### 13. How do you prevent one month-close recalculation from hurting live data?

**Strong answer:** “Use separate workload pools, tenant-weighted queues, bounded concurrency and I/O, query admission control, and automatic pause when fresh-ingest or query SLOs degrade. Immutable stage manifests make pause/resume cheap.”

### 14. How do you delete tenant data while keeping financial audit obligations?

**Strong answer:** “Classify data by retention and legal basis. Delete optional labels and user metadata on schedule, tokenize resource identifiers where allowed, and retain minimum financial evidence under policy. Per-tenant encryption keys support crypto-erasure for data legally eligible for deletion. A deletion manifest records which objects and indexes were removed.”

### 15. How would you detect a silent allocation bug?

**Strong answer:** “Conservation by currency, processed-source uniqueness, rule-hit distributions, independent aggregate reconciliation, sampled deterministic reruns, and provider-invoice comparisons. A successful job status is insufficient; invariants gate publication.”

### 16. How does this evolve to 10× scale?

**Strong answer:** “Split tenants and periods into more immutable partitions, isolate very large tenants into dedicated pools, compact small files, preaggregate frequent dimensions, and move cold detail to object storage queried through a distributed engine. The control plane stays small because manifests reference bulk data.”

### 17. Is the live estimate monotonic?

**Strong answer:** “Not globally. Usage accumulation can be monotonic within an estimator epoch, but corrections, authoritative catch-up, reservation cancellation, and discounts can lower effective spend. Consumers see component watermarks and threshold hysteresis rather than relying on monotonic totals.”

### 18. How do you explain different dashboard and invoice totals?

**Strong answer:** “Return the publication, source watermarks, cost basis, invoice-versus-usage date, currency policy, and provisional flag. Provide a reconciliation view showing late usage, credits, taxes, support charges, corrections, and unallocated amount rather than presenting one unexplained number.”

---

## Common pitfalls

1. **Treating a provider export filename as a unique revision.** Use manifest identity and digest.
2. **Appending cumulative exports and summing them.** Model source revision semantics.
3. **Overwriting corrected rows.** Preserve original, negation, replacement, and lineage.
4. **Using floating point for money.** Use decimals/minor units and explicit rounding.
5. **Joining historical cost to current ownership.** Use valid-time and system-time snapshots.
6. **Mutating published allocations.** Create a new immutable publication.
7. **Publishing partial file or partition output.** Commit a complete manifest.
8. **Calling the queue the source of truth.** Durable keyed state and manifests drive reconciliation.
9. **Claiming exactly-once because the broker has transactions.** Define the business identity and end-to-end invariant.
10. **Letting allocation totals drift from source totals.** Gate publication on conservation.
11. **Ignoring shared-cost dependency cycles.** Compile stages and reject cycles.
12. **Caching without authorization in the key.** Include tenant, scope version, and publication.
13. **Letting pagination float across publications.** Pin the publication in the cursor.
14. **Adding provisional and authoritative data for overlapping time.** Reconcile with watermarks.
15. **Using one global budget counter on every request.** It violates the latency/availability target.
16. **Giving every region the full remaining budget.** Use non-overlapping escrowed rights.
17. **Reissuing unreachable regional allowance immediately.** Wait for fenced lease expiry.
18. **Failing open silently on stale budget state.** Make policy and reason explicit.
19. **Sending an alert on every over-threshold event.** Emit state transitions with hysteresis.
20. **Allowing backfills to share unbounded live capacity.** Separate pools and apply backpressure.
21. **Logging sensitive tags or full queries indiscriminately.** Redact and scope observability.
22. **Backing up without restore/reproduction drills.** Test historical reconstruction.

---

## References and further reading

- [Hello Interview — System Design Delivery Framework](https://www.hellointerview.com/learn/system-design/in-a-hurry/delivery)
- [Hello Interview — Core System Design Concepts](https://www.hellointerview.com/learn/system-design/in-a-hurry/core-concepts)
- [AWS — What are Cost and Usage Reports?](https://docs.aws.amazon.com/cur/latest/userguide/what-is-cur.html)
- [Google Cloud — Structure of Standard Billing Export](https://docs.cloud.google.com/billing/docs/how-to/export-data-bigquery-tables/standard-usage)
- [FinOps Framework — Allocation capability](https://framework.finops.org/framework/capabilities/allocation/)

The provider references motivate the realistic assumptions that exports can be cumulative, delayed, refreshed, or corrected. The architecture does not depend on any one cloud’s exact schema.
