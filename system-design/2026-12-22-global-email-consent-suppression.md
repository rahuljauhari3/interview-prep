# Design a Global Email Consent, Unsubscribe, and Suppression Platform

**Difficulty:** Medium–Senior  
**Primary themes:** low-latency caching, consistency, databases, durable queues, policy evaluation, privacy, reliability, and multi-region operation  
**Interview time budget:** roughly 40–45 minutes  
**Educational walkthrough:** intentionally more detailed than what you would say in the interview

## How to use this walkthrough

This original problem follows the public [Hello Interview System Design Delivery Framework](https://www.hellointerview.com/learn/system-design/in-a-hurry/delivery): clarify and prioritize requirements, name the core entities, define the system interface, build the smallest complete design one operation at a time, and then harden the important non-functional requirements. The framework recommends tracing requests and state changes explicitly, introducing schema fields beside the components that need them, and reserving scale-driven complexity for the deep dives. The prompt, dialogue, calculations, APIs, architecture, and tradeoffs below are original.

The time labels describe how to pace a real interview. They are not limits on this study document. In an interview, you would compress the reasoning, draw while talking, and leave space for the interviewer to probe.

---

## Interviewer prompt

> Design a global platform that decides whether an email may be sent to a recipient. Users must be able to unsubscribe or update topic preferences. Sending systems must receive a low-latency allow-or-deny decision before sending. The platform must also ingest hard bounces and spam complaints from delivery providers and suppress future messages safely.

The company operates many products and brands, sends billions of emails per day, and has services in several regions. A delayed marketing email is tolerable. Sending after a confirmed unsubscribe or spam complaint is not.

## Targeted clarifying questions and assumed interviewer answers

**Candidate:** “Are we designing email delivery itself?”  
**Interviewer:** “No. We decide eligibility and provide evidence for the decision. A separate delivery system renders and sends the message.”

**Candidate:** “What are the core user-facing actions?”  
**Interviewer:** “A person can unsubscribe or update preferences. Internal senders can check eligibility. Delivery providers can report bounces and complaints.”

**Candidate:** “Are preferences platform-wide or sender-specific?”  
**Interviewer:** “Both. A user may opt out of one topic, one brand, or all marketing from a tenant. Hard bounces and spam complaints can create broader platform suppressions.”

**Candidate:** “Do transactional messages follow the same rules as marketing?”  
**Interviewer:** “The caller declares a registered message class. Marketing preferences normally do not block required transactional messages, but hard-bounce and abuse suppressions do. Policy is versioned and centrally controlled.”

**Candidate:** “May the caller simply pass a user ID?”  
**Interviewer:** “Identity must be derived from authentication for an account settings page. Public unsubscribe links use opaque, signed, single-purpose tokens. Internal senders pass a tenant-scoped recipient key, not a caller-chosen user identity.”

**Candidate:** “How quickly must an unsubscribe become effective?”  
**Interviewer:** “Within five seconds in every healthy sending region. If a region cannot prove it is current, it should stop marketing sends rather than risk violating the preference.”

**Candidate:** “What about an email already handed to a provider before the unsubscribe?”  
**Interviewer:** “We cannot recall it. Define the guarantee at the eligibility-check and send-handoff boundary, and minimize the gap.”

**Candidate:** “What scale should we assume?”  
**Interviewer:** “Ten billion eligibility decisions per day, peaks around 600,000 decisions per second, and up to 5,000 preference or feedback updates per second during incidents or large campaigns.”

**Candidate:** “Are decisions one recipient at a time?”  
**Interviewer:** “Support both single and batch checks. Campaign systems commonly check batches of up to 1,000 recipients.”

**Candidate:** “Must every provider event be processed exactly once?”  
**Interviewer:** “Providers retry and may reorder events. The resulting suppression state and audit trail must be correct; physical processing may be at least once.”

**Candidate:** “How long do we retain data?”  
**Interviewer:** “Keep policy-changing evidence and audit records for seven years, subject to privacy requirements. Keep raw provider payloads for 30 days.”

**Candidate:** “Do we need to provide preference-center UI?”  
**Interviewer:** “Only the APIs and link flow. UI rendering is out of scope.”

**Candidate:** “Should users be allowed to resubscribe after a complaint or hard bounce?”  
**Interviewer:** “A normal preference opt-out may be reversed with verified consent. Provider abuse suppressions require a stricter administrative or re-verification flow.”

### What I would say aloud

> “I’ll design a global policy service with three operations: mutate consent, check send eligibility, and ingest provider feedback. The authoritative preference history is durable and auditable, while decisions are served from regional materialized profiles. A deny rule wins over an allow at the same or broader scope. I’ll first build a correct regional system, then deep-dive on cache freshness, high-volume batch checks, and idempotent feedback processing.”

---

# 1. Requirements (~5 minutes)

## Functional requirements

Keep the functional scope to three load-bearing requirements.

### FR1. Manage consent and unsubscribe preferences

A recipient can:

- unsubscribe from a topic, brand, or all tenant marketing;
- view current preferences;
- resubscribe to a reversible preference using verified consent.

Authenticated settings derive the subject from the access token. Public one-click links use signed, expiring tokens bound to the recipient, tenant, message, and allowed action.

### FR2. Decide whether a proposed email may be sent

An authenticated sending service supplies:

- tenant and registered sending application from workload identity;
- a tenant-scoped recipient key;
- message class, brand, and topic;
- campaign and policy context.

The service returns `ALLOW`, `DENY`, or `UNKNOWN`, with a reason, policy version, subject version, and a short-lived decision token. Batch decisions are supported.

### FR3. Ingest delivery feedback and create suppressions

The platform ingests signed provider events such as:

- hard bounce;
- soft bounce;
- spam complaint;
- provider block or invalid-recipient signal.

It deduplicates and classifies events, evolves suppression state, records evidence, and propagates the result to every sending region.

## Supporting requirements

- Provide an audit explanation for every decision.
- Enforce a centrally versioned precedence policy for scope and message class.
- Allow authorized operators to quarantine a tenant or campaign during an abuse incident.
- Export aggregate suppression and decision metrics without exposing recipient addresses.
- Support deletion or anonymization workflows while retaining legally required evidence.

## Out of scope

- Rendering, queuing, or transmitting email.
- Campaign audience selection and scheduling.
- Inbox placement optimization.
- Managing provider reputation or choosing a delivery provider.
- Designing legal policy; we implement a supplied, versioned policy.
- Recalling messages already handed to a delivery provider.
- SMS and push notifications, though the model could later be generalized.

## Quantified non-functional requirements

1. **Decision scale and latency:** 10 billion checks per day; 600,000 decisions/s peak. Regional single-recipient checks have p99 below 20 ms; batches of 1,000 have p99 below 150 ms.
2. **Update propagation:** a successfully acknowledged unsubscribe or complaint blocks new marketing handoffs in all healthy sending regions within 5 seconds. A region that cannot prove freshness returns `UNKNOWN` or `DENY`, never a speculative marketing `ALLOW`.
3. **Availability:** decision API availability is 99.99% monthly. Preference mutation and feedback ingestion are 99.95%; queued provider events may be processed asynchronously.
4. **Correctness:** no policy-compliant sender receives an `ALLOW` after the update’s effective time for a rule that should deny the message. Provider events may be processed at least once, but their materialized effect is idempotent.
5. **Durability and audit:** zero acknowledged preference loss after one availability-zone failure. Retain policy-changing evidence for seven years and raw provider payloads for 30 days.

## Scale estimates that change the design

### Eligibility decisions

Ten billion decisions per day gives:

\[
10{,}000{,}000{,}000 / 86{,}400 \approx 115{,}741 \text{ decisions/s average}
\]

The stated peak is 600,000 decisions/s. If callers batch an average of 200 recipients, the network request rate is only about 3,000 batch requests/s, but the system still evaluates 600,000 recipient-policy combinations per second. We need compact, precomputed recipient profiles, batch-aware routing, and regional memory or cache reads. We cannot execute a multi-table SQL query per recipient.

### Storage

Assume 2 billion distinct tenant-recipient subjects and an average materialized profile of 300 bytes including keys, versions, and rule summaries:

\[
2 \text{ billion} \times 300 \text{ bytes} = 600 \text{ GB raw}
\]

With indexes, replication, and overhead, plan for several terabytes globally. That fits a partitioned key-value store and regional caches, not a single in-memory instance. Historical audit events are much larger and belong in an append-oriented store plus object storage.

### Updates

At 5,000 preference or feedback updates/s, assume three durable writes or events per update—authoritative state, outbox/log, and audit projection:

\[
5{,}000 \times 3 = 15{,}000 \text{ write operations/s}
\]

The write path is far smaller than the decision path, but each update must invalidate or replace cached allows globally. This makes propagation and correctness more important than raw write throughput.

### Decision-token gap

If the delivery service checks eligibility and waits 30 seconds before handing off, an unsubscribe can occur in the gap. The system cannot revoke a decision already returned unless the sender participates. We therefore issue a decision token valid for at most two seconds for marketing messages and require handoff before expiry. A sender must recheck after expiry.

## Consistency and availability contract

- **Preference mutation is linearizable per subject and scope.** Concurrent updates use a subject version or idempotency key. The successful response identifies `effective_at` and the new version.
- **A deny takes precedence.** Platform abuse suppression outranks tenant, brand, and topic consent. Within the same scope, the later valid state transition wins according to its version.
- **Eligibility is bounded-staleness with fail-closed behavior.** A healthy regional decision plane applies updates within five seconds. If its replication watermark is older than the permitted bound, marketing checks return `UNKNOWN` or `DENY`.
- **Audit projections are eventual.** The interactive decision includes the exact versions used. A human-readable audit page may lag by up to one minute.
- **Availability tradeoff:** during a partition, transactional messages may use a separately defined safe policy, but marketing availability is sacrificed rather than serving an unproven allow.

The important phrase is “no `ALLOW` after effective time,” not “all replicas are always strongly consistent.” We obtain the product guarantee with an acknowledgement barrier, versioned regional state, freshness watermarks, and fail-closed evaluation.

### What I would say aloud

> “The read path is enormous, so I’ll use regional materialized profiles. However, a stale allow is dangerous. The mutation response will only claim an effective time after the update is durably committed and healthy serving regions have crossed its propagation barrier. A region behind its watermark fails closed for marketing. Progress and audit views may lag; eligibility may not silently do so.”

---

# 2. Core entities (~2 minutes)

The public framework recommends naming the domain nouns before elaborating the full schema. Start with:

- **Subject** — a tenant-scoped, privacy-preserving identifier for a recipient.
- **PreferenceRule** — allow or deny intent at tenant, brand, or topic scope.
- **Suppression** — a stronger block caused by complaint, hard bounce, abuse, or an operator action.
- **PolicyVersion** — the precedence and message-class rules used by evaluators.
- **FeedbackEvent** — an immutable provider observation such as a complaint or bounce.
- **DecisionRecord** — sampled or compliance-required evidence of an eligibility result.
- **AuditEvent** — an immutable record of who or what changed state.

Do not build a complete normalized schema yet. We will introduce the fields when the write service, evaluator, and feedback pipeline need them.

### What I would say aloud

> “I separate a preference from a suppression. Preferences express reversible user intent; suppressions carry stronger evidence and different recovery rules. PolicyVersion determines precedence, while the materialized subject profile lets the hot read path avoid joining these entities on every decision.”

---

# 3. API or system interface (~5 minutes)

Use HTTPS/JSON for settings and provider webhooks. Use an internal batch-capable gRPC API for eligibility. The public [Hello Interview API guidance](https://www.hellointerview.com/learn/system-design/core-concepts/api-design) emphasizes defining a reasonable contract and moving on to the architectural decisions; the interfaces below focus on correctness-relevant fields.

## FR1: Unsubscribe or update a preference

### Authenticated settings flow

```http
PUT /v1/me/email-preferences/brands/storefront/topics/promotions
Authorization: Bearer <user-token>
Idempotency-Key: 1df41e5d-0ca7-4261-a58d-9ad53669ba26
If-Match: "subject-version-81"
Content-Type: application/json

{
  "state": "DENY",
  "source": "PREFERENCE_CENTER"
}
```

```http
HTTP/1.1 200 OK
ETag: "subject-version-82"

{
  "state": "DENY",
  "scope": {
    "tenant": "commerce",
    "brand": "storefront",
    "topic": "promotions"
  },
  "subject_version": 82,
  "effective_at": "2026-12-22T05:00:04Z",
  "propagation_status": "EFFECTIVE"
}
```

The authoritative subject and tenant come from authentication and account mapping, not from the body. `If-Match` prevents an old settings screen from overwriting a newer change. The idempotency key makes a network retry safe.

### Public one-click unsubscribe

```http
POST /v1/public/unsubscribe
Content-Type: application/json

{
  "token": "eyJhbGciOiJFZERTQSIsImtpZCI6IjIwMjYtMTItMjIifQ..."
}
```

```http
HTTP/1.1 200 OK

{
  "status": "UNSUBSCRIBED",
  "scope": "TENANT_MARKETING",
  "effective_at": "2026-12-22T05:00:04Z"
}
```

The token is signed and contains or references:

- a random token ID;
- tenant-scoped subject ID;
- permitted unsubscribe scope;
- source message and campaign IDs;
- issued and expiry times;
- key ID and nonce.

It does not expose the raw address in the URL. The endpoint is idempotent: clicking twice returns the already-effective state. A token may authorize only a deny, never a resubscribe.

## FR2: Check eligibility

Internal gRPC-style request:

```text
BatchCheckEligibility {
  request_id: "send-batch-01KFC..."
  message_context: {
    tenant_id: "commerce"        // verified against workload identity
    sending_app: "campaign-v3"   // derived from workload identity
    message_class: MARKETING
    brand_id: "storefront"
    topic_id: "promotions"
    campaign_id: "winter-sale-2026"
  }
  recipients: [
    {subject_key: "tnt_7:9be1..."},
    {subject_key: "tnt_7:af44..."}
  ]
}
```

```text
BatchCheckEligibilityResponse {
  policy_version: 417
  region_watermark: 982771250
  results: [
    {
      subject_key: "tnt_7:9be1..."
      decision: DENY
      reason: TOPIC_UNSUBSCRIBED
      subject_version: 82
      decision_token: "dt_01KFC..."
      expires_at: "2026-12-22T05:04:12.000Z"
    },
    {
      subject_key: "tnt_7:af44..."
      decision: ALLOW
      reason: NO_APPLICABLE_DENY
      subject_version: 11
      decision_token: "dt_01KFD..."
      expires_at: "2026-12-22T05:04:12.000Z"
    }
  ]
}
```

The sender must present the unexpired decision token to the delivery handoff service. The token binds the decision to subject, tenant, message class, brand, topic, campaign, policy version, subject version, and expiry. A caller cannot reuse an allow for a different topic.

`UNKNOWN` is distinct from `DENY` for observability and retry behavior. Marketing senders treat both as “do not hand off.” Transactional handling follows a separately approved policy.

## FR3: Ingest provider feedback

```http
POST /v1/providers/mail-provider-a/events
Provider-Signature: t=1797916032,v1=...
Content-Type: application/json

{
  "provider_event_id": "evt_a8c7f2",
  "event_type": "SPAM_COMPLAINT",
  "occurred_at": "2026-12-22T05:06:51Z",
  "provider_message_id": "msg_7840",
  "recipient": "encrypted-or-tokenized-provider-value",
  "tenant_reference": "commerce",
  "metadata": {"feedback_type": "abuse"}
}
```

```http
HTTP/1.1 202 Accepted

{
  "accepted": true,
  "event_id": "fb_01KFE..."
}
```

`202` means the signed event is durably accepted, not that every regional evaluator has applied it. For a complaint, the processor creates a suppression and drives the same global propagation barrier used by unsubscribe. Provider retries use the stable provider event ID; if a provider lacks one, derive a fingerprint from provider, message, recipient token, type, and timestamp bucket.

## Read preferences and audit explanation

```http
GET /v1/me/email-preferences
Authorization: Bearer <user-token>
```

```json
{
  "subject_version": 82,
  "rules": [
    {
      "scope": {"brand": "storefront", "topic": "promotions"},
      "state": "DENY",
      "source": "PREFERENCE_CENTER",
      "updated_at": "2026-12-22T05:00:01Z"
    }
  ],
  "as_of": "2026-12-22T05:08:00Z"
}
```

An internal audit endpoint accepts a decision token or decision ID and explains the exact policy and rule versions used. It is access-controlled and never returns a raw address to unauthorized operators.

### What I would say aloud

> “The write API uses optimistic concurrency and idempotency. Public links carry a signed single-purpose capability rather than a user ID. The internal check is batch-oriented and returns a short-lived token bound to the complete message context. Provider webhooks acknowledge durable ingestion and are deduplicated asynchronously.”

---

# 4. Optional data flow

This system has two important flows, so a brief data-flow step is useful.

## Preference-change flow

1. Authenticate the user or verify a signed unsubscribe token.
2. Normalize the requested scope and validate policy.
3. Commit a versioned preference event and current state.
4. Append an outbox event atomically.
5. Publish the update to a partitioned global change log.
6. Regional materializers update subject profiles and deny caches.
7. Wait for the required regional propagation barrier.
8. Return the effective version and time.

## Eligibility flow

1. Authenticate the sending workload and validate its registered message class.
2. Route each subject key to the correct cache shard.
3. Load the regional materialized subject profile and tenant policy.
4. Verify the region’s replication watermark and policy version.
5. Evaluate deterministic precedence.
6. Return a decision and short-lived signed token.
7. Delivery handoff validates the token before accepting the message.

## Provider-feedback flow

1. Verify the provider signature and enforce replay bounds.
2. Durably append the raw event reference.
3. Deduplicate and resolve the tenant-scoped subject.
4. Classify severity and update suppression state idempotently.
5. Propagate the new subject version to regional evaluators.
6. Store auditable evidence and expire raw payloads after 30 days.

### What I would say aloud

> “All three flows converge on one versioned subject profile. Writes originate as durable events; regional evaluators consume materialized state. The delivery handoff validates a short-lived decision token, so eligibility and actual send acceptance are separated by only a bounded interval.”

---

# 5. High-level design (~10–15 minutes)

Build a complete baseline one functional requirement at a time. The public delivery framework recommends explicitly tracing state and responses from the API inward before adding optimization.

## Compact baseline architecture

```mermaid
flowchart TB
    U["Preference UI / links"] --> G["Global API gateway"]
    G --> P["Preference service"]
    P --> D[("Authoritative preference DB")]
    D --> O["Transactional outbox"]
    O --> L[("Partitioned change log")]
    L --> M["Regional materializers"]
    M --> C[("Regional profile cache")]
    S["Sending services"] --> E["Eligibility service"]
    E --> C
    E --> K["Decision-token signer"]
    W["Provider webhooks"] --> I["Feedback ingestor"]
    I --> L
```

The architecture separates:

- a **control/write plane** that owns durable consent and suppression history;
- a **regional decision plane** optimized for high-volume reads;
- an **event plane** that reliably propagates changes and rebuilds projections.

## Operation 1: update a preference

### Step 1: authenticate and resolve the subject

The Global API Gateway terminates TLS, applies request limits, and forwards trusted identity claims.

- For account settings, the service maps `(tenant_id, authenticated_user_id)` to a subject key.
- For a public link, it verifies signature, expiry, action, tenant, token ID, and nonce.
- For internal administration, workload identity and scoped authorization determine which subjects and rule types may be changed.

The canonical subject key is a tenant-scoped HMAC of a normalized delivery address or an internal stable recipient ID:

```text
subject_key = HMAC(tenant_subject_key, normalize(email_address))
```

This is not anonymous—the organization can still test a known address—but it avoids spreading raw addresses through caches, queues, logs, and metrics. Key version is carried so keys can rotate.

### Step 2: transactionally change authoritative state

Start with a relational database because preference changes require uniqueness, optimistic concurrency, idempotency, and audit relationships. Partition or shard later by subject hash.

Relevant fields appear here:

```text
Subject
  subject_key
  tenant_id
  key_version
  current_version
  home_shard
  created_at

PreferenceRule
  rule_id
  subject_key
  scope_type        // TENANT, BRAND, TOPIC
  scope_id
  message_class     // usually MARKETING or a subclass
  state             // ALLOW, DENY
  source
  consent_evidence_id
  subject_version
  created_at
  superseded_at

IdempotencyRecord
  principal_id
  idempotency_key
  request_hash
  response_reference
  expires_at

AuditEvent
  audit_id
  subject_key
  actor_type
  actor_id
  action
  old_state_hash
  new_state_hash
  subject_version
  occurred_at
```

Use append-only rule versions rather than overwriting evidence. A current-state index points to the latest active rule for `(subject_key, scope_type, scope_id, message_class)`.

In one transaction:

1. compare expected `current_version` if supplied;
2. insert the new rule version;
3. advance the subject version;
4. append the audit record;
5. insert an outbox event;
6. store the idempotency result.

The transaction returns a durable version, but the API may not yet claim global effectiveness.

### Step 3: propagate without a dual write

Publishing to a broker after committing the database creates a crash gap. Use a transactional outbox:

```text
OutboxEvent
  event_id
  subject_key
  subject_version
  event_type
  payload_reference
  created_at
  published_at
```

The relay publishes to a durable change log partitioned by `subject_key`. Partitioning preserves order for one subject while spreading unrelated subjects. Duplicate publication is expected; regional consumers apply only versions newer than their current version.

### Step 4: materialize a compact profile

Each region consumes the log and writes a flattened profile:

```text
EligibilityProfile
  subject_key
  subject_version
  platform_suppression_mask
  tenant_marketing_state
  denied_brand_ids
  denied_topic_ids
  consent_overrides
  evidence_summary_hash
  updated_at
  source_log_offset
```

For subjects with many topic rules, store a compact sorted set or a pointer to an overflow object. Most profiles are small.

Materializers update the regional key-value store and invalidate or replace L1 cache entries. They also report per-partition applied offsets to a Regional Watermark Service.

### Step 5: establish effectiveness

The Preference Service records the log offset for the update. A Propagation Coordinator waits until every required healthy sending region reports an applied offset at or beyond that event’s offset for its partition. It then marks the mutation `EFFECTIVE` and returns `effective_at`.

If one region is unhealthy, policy has two choices:

- remove it from the healthy sending set and force its send gateways to fail closed; or
- delay the acknowledgement.

The user should not receive a success claiming global effect while a stale region continues marketing sends.

For a simple baseline, this barrier can be omitted and the API can promise five-second eventual propagation. We add it because the correctness requirement explicitly says no allows after the acknowledged effective time.

## Operation 2: check eligibility

### Step 1: authenticate the sender and normalize context

The Eligibility Service verifies workload identity, derives tenant and application, and checks that the application is authorized to claim the requested message class, brand, and topic. Otherwise a marketing system could label a campaign `TRANSACTIONAL` to bypass consent.

The normalized evaluation input is:

```text
(subject_key, tenant, message_class, brand, topic,
 campaign, policy_version, current_time)
```

### Step 2: batch-route profile reads

For a batch of 1,000, compute the cache shard for every subject, group keys by shard, and issue parallel multi-get operations. Do not make 1,000 serial calls.

Use two regional cache layers:

- a tiny per-process **L1** cache with a one- or two-second TTL and update invalidations;
- a replicated, sharded **L2 profile store/cache** holding materialized profiles.

The durable regional materialized store is the recovery source for L1. The global event log and authoritative database can rebuild the regional store.

### Step 3: verify freshness before allowing

Each request carries or looks up the current required policy version. The Eligibility Service also checks its region’s log-lag watermark.

```text
if policy_version < required_policy_version:
    return UNKNOWN

if regional_replication_lag > 5 seconds:
    return UNKNOWN for marketing
```

A cache hit is not sufficient; the cache entry includes subject version and source offset. During a targeted propagation barrier, an update can also place a subject in a small high-priority deny map before the full profile is rebuilt.

### Step 4: evaluate deterministic precedence

A simple policy might be:

1. platform abuse quarantine → `DENY` all classes covered by the quarantine;
2. hard bounce or spam complaint → `DENY` according to provider policy;
3. tenant-wide marketing deny → `DENY` marketing;
4. brand deny → `DENY` that brand’s marketing;
5. topic deny → `DENY` that topic;
6. verified consent override where legally permitted → `ALLOW`;
7. tenant default policy → `ALLOW` or `DENY`.

The evaluator is a pure function over a versioned profile and policy. It returns the winning rule ID or reason code. This makes decisions reproducible in tests and audits.

### Step 5: issue a decision token

For an allow, sign a compact token containing:

```text
decision_id
subject_key_hash
tenant_id
message_class
brand_id
topic_id
campaign_id
subject_version
policy_version
region_watermark
issued_at
expires_at
```

The Delivery Handoff Service validates signature, context, and expiry. Marketing tokens live for at most two seconds. A deny token may live longer for diagnostic caching because stale deny is safe for consent, although resubscribe latency still has a product target.

Sample a configurable fraction of allows and all denies into `DecisionRecord` storage. The token itself carries enough evidence for the immediate handoff without synchronously writing a record per decision.

## Operation 3: ingest feedback

### Step 1: verify and durably accept

Provider-specific adapters verify signatures, timestamp skew, IP or certificate policy, schema, and payload size. They encrypt raw payloads into 30-day object storage and append a normalized envelope to a replicated ingestion log before returning `202`.

```text
FeedbackEvent
  internal_event_id
  provider_id
  provider_event_id
  tenant_id
  subject_key
  provider_message_id
  type
  occurred_at
  received_at
  raw_payload_uri
  payload_hash
```

A unique key on `(provider_id, provider_event_id)` makes retries idempotent. The log is partitioned by `subject_key` after identity resolution so events for a subject are processed in order where possible.

### Step 2: classify and update suppression state

A Feedback Processor maps provider-specific codes into canonical types. It may resolve the subject from a provider message ID through a short-retention message-to-subject mapping service, avoiding raw addresses in events.

Relevant suppression fields:

```text
Suppression
  suppression_id
  subject_key
  scope_type          // PLATFORM, TENANT, ADDRESS
  suppression_type    // HARD_BOUNCE, COMPLAINT, ABUSE, OPERATOR
  severity
  state               // ACTIVE, REVIEW, CLEARED
  evidence_event_id
  first_seen_at
  last_seen_at
  subject_version
  cleared_by
  cleared_at
```

The state transition is conditional and monotonic by severity unless an authorized re-verification workflow clears it. Duplicate complaints update `last_seen_at` without creating contradictory active rows. A late soft bounce cannot clear a newer hard-bounce suppression.

The write transaction increments subject version and emits the same outbox event as a preference update. Regional propagation therefore uses one correctness mechanism.

## Baseline completeness check

The baseline now supports:

- authenticated and one-click unsubscribe;
- versioned preference history and audit;
- regional batch eligibility decisions;
- short-lived send evidence;
- durable, idempotent complaint and bounce ingestion;
- global propagation of both preferences and suppressions.

Only after this complete path is visible should we deepen cache correctness, read scaling, and asynchronous failure recovery.

### What I would say aloud

> “The authoritative write path appends versioned rules and an outbox event. A subject-ordered log builds regional flattened profiles. Eligibility performs batch multi-gets, evaluates a pure versioned policy, and signs a two-second decision token. Provider events enter a durable log, become idempotent suppression transitions, and reuse the same propagation path.”

---

# 6. Deep dives (~10–15 minutes)

## Deep dive 1: safe caching without sending after unsubscribe

### Where the baseline breaks

Suppose a regional L1 cache holds `ALLOW` for Alice for 60 seconds. Alice unsubscribes, the database commits, but the invalidation message is delayed. The sender reads the stale allow and hands off another campaign. A normal cache-aside design violates the core requirement.

There is also a check-to-send race:

1. sender checks at time T and receives `ALLOW`;
2. user unsubscribes at T+1 second;
3. sender hands off at T+30 seconds.

Perfect cache invalidation alone cannot solve a permit already returned to a caller.

### Plausible approaches

| Approach | Benefit | Problem |
|---|---|---|
| Long-TTL cache-aside | Very fast and simple | Stale allows violate the contract |
| Short TTL only | Bounds staleness | At 600k decisions/s, even a 5-second TTL causes heavy misses; clock-bound is not acknowledgement-bound |
| Push invalidation only | Fast in normal operation | Messages can be delayed or lost; no proof a region applied the update |
| Read authoritative global database | Strong current read | Latency, availability, and cost are poor at 600k/s; cross-region quorum on every send |
| Versioned profiles + update barrier + fail-closed watermarks | Fast regional reads with an explicit safety contract | More coordination; marketing availability drops during lag |

### Selection

Choose **versioned regional profiles, a propagation barrier for acknowledged mutations, freshness watermarks, high-priority deny updates, and short-lived handoff tokens**.

The pieces solve different races:

- Subject version prevents an older event from overwriting newer state.
- Per-log-partition applied offsets prove regional materialization progress.
- The mutation barrier defines when the update becomes globally effective.
- Fail-closed evaluation prevents a lagging region from inventing allows.
- A two-second decision token bounds the check-to-handoff gap.
- The Delivery Handoff Service validates the token, so callers cannot ignore expiry.

### Deny fast path

When an unsubscribe or complaint enters the log, regional consumers first write a small record:

```text
DenyOverride(subject_key, minimum_subject_version, reason, expires_after_profile_version)
```

Only then do they rebuild the full profile. The evaluator checks the deny map before L1. Once the full profile at or above the version is installed, the override can be removed. This prioritizes safety under backlog.

For a resubscribe, do not use the same shortcut. Removing a deny waits until the complete profile and policy are validated. It is acceptable for a stale deny to delay mail; a stale allow is the unsafe direction.

### Regional watermark semantics

A single region-wide minimum offset can become overly conservative because one cold partition stalls all sends. Track watermarks per log partition. A subject hashes to one partition, so the evaluator checks the relevant partition’s freshness. Cache entries carry the source offset.

For policy changes affecting every subject, distribute a versioned policy bundle through a separate high-priority channel. The evaluator allows only when it has the required policy version. Global policy activation uses a barrier similar to preference changes.

### Region failure and membership

The Propagation Coordinator maintains a signed list of **eligible sending regions**. If a region cannot consume updates or report watermarks:

1. remove it from the eligible set using a strongly controlled operation;
2. configure its Delivery Handoff Service to reject marketing tokens;
3. allow the global barrier to proceed for remaining healthy regions;
4. require full catch-up before re-admission.

Otherwise one failed region could block every unsubscribe indefinitely, or worse, continue sending stale decisions.

### What exactly is guaranteed?

Be candid:

- If an email was handed to a provider before `effective_at`, it may still arrive.
- After `effective_at`, healthy handoff services will not accept a marketing token based on older state.
- A compromised sender that bypasses the handoff service is a security/governance violation; network policy should prevent direct provider access.
- During proof loss, the system prefers `UNKNOWN`/deny over marketing availability.

### Metrics and alerts

Track:

- preference commit-to-effective latency;
- event-to-deny-map and event-to-full-profile latency;
- per-partition replication lag;
- stale-version rejection count at handoff;
- allow tokens expired before handoff;
- `UNKNOWN` rate by region and reason;
- sends accepted using a subject version older than the latest effective version—this should be zero.

### What I would say aloud

> “TTL is not my correctness mechanism. I define effectiveness using a propagation barrier. Each region proves the relevant log partition has applied the subject version; a lagging region fails closed. A high-priority deny map protects the profile-rebuild gap, and the two-second signed token bounds the check-to-send race.”

## Deep dive 2: serving 600,000 decisions per second efficiently

### Where the baseline breaks

Even with regional caches, naive per-recipient RPCs, JSON-heavy profiles, and one cache node will fail. Batch requests can scatter across hundreds of shards. A major campaign can create a cache stampede for recipients that have no explicit rules. Tenant-wide policy lookup can become a hot key.

### Data layout options

| Layout | Strength | Weakness |
|---|---|---|
| Normalize rules and join at read time | Flexible, compact writes | Too many reads and joins for the hot path |
| One flattened profile per subject | One key read and deterministic evaluation | Write amplification when policy representation changes |
| Global Bloom filter of suppressed subjects | Very memory efficient; no false negatives if built correctly | False positives suppress allowed email; updates and scoping are awkward |
| Cache final decision by full context | Fastest repeated campaign checks | Huge key cardinality and dangerous invalidation surface |

Choose a **flattened subject profile** plus small separately cached tenant/policy bundles. Cache final denies opportunistically, but evaluate allows from versioned profiles so scope and evidence remain explainable.

### Partitioning

Partition profiles by:

```text
hash(tenant_id || subject_key) % shard_count
```

Virtual shards allow redistribution without changing every key. Replicate each shard across availability zones. Batch routers group keys by shard and send parallel multi-get requests with bounded concurrency.

Do not partition only by tenant: one large tenant would become a hot shard. Including the subject spreads campaign traffic. Tenant policy is small and replicated to every evaluator process.

### Capacity estimate

Suppose the service runs in three major sending regions, with 40%/35%/25% of peak traffic. The busiest region handles:

\[
600{,}000 \times 0.40 = 240{,}000 \text{ decisions/s}
\]

If an L2 cache shard safely performs 30,000 profile lookups/s at the required p99, eight shards cover the arithmetic minimum. Use at least 24–32 virtualized serving shards for headroom, rebalancing, AZ loss, and uneven keys.

If profiles average 300 bytes, 240,000 L2 reads/s transfers about:

\[
240{,}000 \times 300 = 72 \text{ MB/s}
\]

before protocol overhead. This is manageable across a fleet, but batch encoding and binary profiles matter. Sending a 5 KB JSON document per recipient would increase bandwidth by more than an order of magnitude.

### L1 and L2 behavior

The process-local L1 cache:

- stores decoded immutable profile objects;
- has a one- or two-second TTL;
- is invalidated by subject-version updates;
- never serves an allow if its source partition watermark is unsafe;
- uses bounded memory and admission by frequency.

The L2 store:

- holds every active materialized profile and an explicit default-profile marker;
- supports batch multi-get;
- uses conditional writes on subject version;
- replicates across zones;
- exposes source offset and checksum.

An explicit default marker prevents repeated misses for subjects without rules. It still carries a subject version and source offset, so “no record” never silently means “allowed.”

### Cache stampede protection

When an entry is absent:

- coalesce concurrent loads with singleflight per key;
- cap fallback concurrency;
- use randomized refresh-ahead for popular profiles;
- return `UNKNOWN` instead of overwhelming the durable store;
- rebuild missing profiles from a regional materialized database, not from cross-region SQL.

### Hot global and tenant rules

A platform abuse block or tenant-wide marketing shutdown affects millions of subjects. Rewriting every profile would be slow and expensive. Keep three evaluation layers:

1. platform policy bundle;
2. tenant/brand policy bundle;
3. subject profile.

Each bundle is immutable and versioned. The eligibility token records all versions. Global activation waits until evaluators have the new bundle. This avoids billions of profile rewrites while maintaining reproducibility.

### Batch sizing and tail latency

A batch of 1,000 should not wait forever for one slow shard. Use:

- a strict deadline propagated to shard calls;
- parallel groups with bounded fan-out;
- partial `UNKNOWN` results for timed-out subjects;
- result order keyed by subject rather than position alone;
- adaptive batch splitting when a request touches too many shards.

Do not retry a slow shard repeatedly inside the 150 ms budget; retries can amplify an overload. Marketing callers may retry only `UNKNOWN` recipients later.

### Optional probabilistic filters

A regional Bloom filter can quickly identify subjects that **may** have platform suppressions. Bloom filters have false positives but no false negatives when correctly built. A positive must still read the profile; a negative can skip one suppression-store lookup. Never use a filter positive as the only audit reason, and never rely on a mutable filter alone for the unsubscribe guarantee.

### Observability

Measure:

- decision p50/p95/p99 by batch size;
- profiles evaluated per second, not only request RPS;
- L1 and L2 hit rates separated into allow and deny;
- multi-get shard fan-out and slowest-shard time;
- bytes per profile and decode time;
- cache-version mismatch and conditional-write rejection rate;
- `UNKNOWN` rate and fallback saturation;
- per-tenant traffic share and quota rejections.

### What I would say aloud

> “I materialize one compact profile per tenant-subject and evaluate it with small versioned policy bundles. Batch routers group 1,000 recipients by profile shard and use multi-get. L1 improves latency but is never trusted without a safe watermark. Explicit default profiles prevent negative-cache stampedes, and partial unknowns protect tail latency under a slow shard.”

## Deep dive 3: reliable feedback processing, audit, and privacy

### Where the baseline breaks

Providers retry webhooks, deliver events out of order, use different taxonomies, and occasionally omit stable IDs. A complaint may arrive after a later administrative correction. A replay attack could submit an old signed payload. Storing raw addresses in logs and queues creates a privacy incident. Finally, writing suppression state and publishing a cache invalidation as separate actions creates a dual-write failure.

### Ingestion guarantees

Return `202` only after the normalized envelope is durably replicated. Do not wait for full suppression propagation on the provider connection; providers have short timeouts and will retry.

At-least-once delivery is acceptable because processing is idempotent:

```text
dedupe_key = (provider_id, provider_event_id)
```

If no provider ID exists:

```text
fingerprint = H(provider, message_id, subject_key,
                canonical_type, occurred_at_bucket, payload_hash)
```

The fallback may collapse legitimate duplicate observations, so preserve raw evidence and track the dedupe method.

### Event-time and severity semantics

Do not use “last timestamp wins” across event types. Define a state machine:

- soft bounce increments a rolling failure counter and may create a temporary suppression;
- repeated soft bounces can escalate;
- hard bounce activates a strong suppression;
- spam complaint activates an abuse suppression;
- verified re-consent can clear only preference denies, not abuse evidence;
- an authorized review may clear a hard suppression with a new audit event.

Every transition includes both `occurred_at` and `processed_at`. A late lower-severity event cannot downgrade a newer or stronger state. Clearing is an explicit compensating event, never deletion.

### Transactional state and outbox

Within one authoritative shard transaction:

1. insert or confirm the deduplicated feedback event;
2. evaluate the suppression state transition;
3. append a new suppression version if needed;
4. increment subject version;
5. append an audit event;
6. insert an outbox record.

The outbox relay may publish twice. Regional materializers apply `subject_version` conditionally, so duplicate or reordered delivery does not regress state.

If the database and immutable evidence log are separate, the ingestion log remains the replayable source. A reconciler compares accepted log offsets with processed offsets and replays gaps.

### Dead-letter and quarantine behavior

Events can fail because of an unknown tenant, missing message mapping, corrupt schema, or unsupported provider code.

- Retry transient dependency failures with exponential backoff and jitter.
- Put structurally valid but unresolved events in a quarantine topic with encrypted payload references.
- Send malformed or unauthenticated traffic to security metrics, not a normal retry loop.
- Alert on oldest unprocessed complaint, not only queue depth.
- Provide an operator replay tool that preserves original event identity.

A complaint should receive higher processing priority than a soft bounce because its correctness impact is greater.

### Privacy design

- Normalize and HMAC addresses at the trusted edge; use tenant-scoped keys.
- Keep raw addresses only in systems that already need them for delivery or account mapping.
- Encrypt raw provider payloads with envelope encryption and a 30-day lifecycle rule.
- Avoid subject IDs in metric labels; use bounded tenant or region dimensions.
- Redact request bodies and tokens from logs.
- Separate operational access from privacy/compliance access.
- Rotate HMAC keys by storing key version and supporting dual lookup during migration.

HMACs are pseudonymous, not anonymous. Access controls and retention still apply.

### Audit and deletion tension

The system may need to honor deletion while retaining evidence that an address must not be contacted. Options include:

1. retain the raw address—simple but privacy-heavy;
2. delete everything—risks recontacting a suppressed address;
3. retain a narrowly scoped keyed digest and legal evidence metadata.

Choose the third when policy permits. Delete account-linked profile data and raw payloads, but retain a tenant- or platform-scoped suppression digest, reason class, evidence hash, and expiry/legal basis. Key separation prevents easy cross-tenant correlation. The exact retention rule is supplied by legal policy, not invented by the system designer.

### Multi-region recovery

Authoritative subject shards replicate synchronously across zones. The change log and raw evidence storage are multi-AZ. Regional materialized stores are disposable projections.

After losing a decision region:

1. remove it from eligible sending membership;
2. stop its marketing handoff service;
3. route checks to another region if latency permits;
4. rebuild its profiles from a snapshot plus change-log tail;
5. verify per-partition checksums and watermarks;
6. re-admit it only after policy and log versions are current.

After losing an authoritative shard leader, fail over within the region using consensus replication. During leader ambiguity, reject preference mutations for affected subjects rather than accept conflicting versions. Existing decision planes may continue only while their watermarks remain within the bounded-staleness contract.

### Failure-mode table

| Failure | Effect | Detection | Safe recovery |
|---|---|---|---|
| API crashes after preference commit | Client may retry | Idempotency record and trace | Retry returns same subject version |
| Outbox publishes twice | Duplicate update events | Duplicate-event metric | Conditional subject-version apply |
| Regional consumer stalls | Profile becomes stale | Partition watermark lag | Marketing checks fail closed for affected partitions |
| L1 invalidation is lost | Old cache entry remains | Version mismatch / TTL | Watermark and deny map prevent unsafe allow; short TTL replaces entry |
| Provider retries complaint | Duplicate webhook | Dedupe hit rate | Same suppression state, no duplicate side effect |
| Feedback event cannot resolve subject | Complaint propagation delayed | Oldest quarantine age | Retry mapping; operator resolution and replay |
| Policy rollout is partial | Regions disagree | Policy-version barrier | Old regions return unknown; activate only after barrier |
| Decision token is replayed | Duplicate handoff attempt | Token ID / send idempotency | Delivery handoff deduplicates and checks context/expiry |
| Regional cache is lost | Elevated unknown/latency | Cache/store health | Route away or rebuild from snapshot and log |
| HMAC key rotates | Lookup mismatch risk | Dual-read migration metrics | Versioned keys and controlled re-key job |

### End-to-end observability

Core service-level indicators:

- decision availability and p99 latency;
- mutation commit and commit-to-effective latency;
- provider accept latency and complaint-to-effective latency;
- fraction of marketing decisions that are `UNKNOWN`;
- regional and per-partition replication lag;
- stale token and context-mismatch rejections at handoff;
- feedback dedupe, quarantine, and retry rates;
- profile rebuild backlog and checksum mismatches;
- audit explanation success rate;
- raw payload retention-policy violations.

Trace IDs connect mutation, outbox event, log offset, regional apply, decision, and handoff. Structured logs carry opaque subject hashes only. Sample allows, but record every deny and every mutation at the required audit tier.

### What I would say aloud

> “Provider delivery is at least once, so the durable event ID and subject-version transition provide idempotency. Severity is a state machine, not timestamp overwrite. The authoritative transaction updates suppression, audit, and outbox together. Raw payloads are encrypted and short-lived; pseudonymous suppression evidence is retained only according to policy.”

---

# 7. Finish

## Concise final design

The completed system has:

1. A **Global API Gateway** that authenticates account users, internal workloads, operators, and signed public unsubscribe capabilities.
2. A sharded, multi-AZ **Preference Service** and relational authoritative store for versioned rules, suppressions, idempotency records, and audit events.
3. A **transactional outbox** and subject-partitioned global change log that remove the database-to-broker dual-write gap.
4. Regional **Materializers** that build compact, versioned eligibility profiles and high-priority deny overrides.
5. Per-partition **watermarks** and a propagation coordinator that define when mutations become globally effective.
6. A regional, batch-aware **Eligibility Service** with L1 and L2 profile caches, deterministic versioned policy evaluation, and fail-closed marketing behavior during lag.
7. A **Decision Token Signer** and mandatory Delivery Handoff Service that bind allows to context and limit the check-to-send gap to two seconds.
8. A durable **Feedback Ingestion Pipeline** that verifies provider signatures, deduplicates at-least-once events, applies severity-aware suppression transitions, and reuses the normal propagation path.
9. Immutable **Audit and Evidence Stores**, encrypted raw payload storage with lifecycle deletion, and privacy-preserving subject identifiers.
10. Reconcilers for outbox gaps, consumer lag, quarantined events, regional rebuilds, retention, and audit projections.

```mermaid
flowchart LR
    subgraph W["Write and event plane"]
        API["Preference API"] --> DB[("Rules + suppressions")]
        DB --> OUT["Outbox"]
        OUT --> LOG[("Subject change log")]
        FB["Provider feedback"] --> LOG
    end
    subgraph R["Regional decision plane"]
        LOG --> MAT["Materializer"]
        MAT --> PROF[("Profiles + deny map")]
        SEND["Senders"] --> ELIG["Eligibility service"]
        ELIG --> PROF
        ELIG --> TOK["Short-lived token"]
        TOK --> HAND["Delivery handoff"]
    end
```

## Requirements check

| Requirement | Design response |
|---|---|
| Manage preferences | Auth-derived identity or signed deny-only link; versioned append-only rules; optimistic concurrency |
| Check eligibility | Regional batch service, flattened profiles, deterministic policy, short-lived decision token |
| Ingest bounces/complaints | Signed durable webhook ingestion, dedupe, severity state machine, suppression outbox |
| 600k decisions/s | Regional sharding, batch multi-get, compact binary profiles, L1/L2 caching |
| p99 <20 ms single / <150 ms batch | Local evaluation, parallel shard groups, bounded deadlines, no SQL joins |
| Effective globally within 5 s | Subject-ordered log, deny fast path, partition watermarks, acknowledgement barrier |
| No unsafe stale allow | Fail-closed marketing behavior and mandatory token validation at handoff |
| 99.99% decision availability | Multi-AZ regional planes, replicated caches, routing; safe unknown during proof loss |
| Audit and durability | Multi-AZ authority, immutable version history, evidence hashes, seven-year audit retention |
| Privacy | Tenant-scoped HMAC identifiers, encrypted payloads, redaction, key versioning, limited retention |

## Realistic interviewer follow-up questions with strong sample answers

### 1. “Why not just use Redis with a five-second TTL?”

**Strong answer:**

> “A TTL bounds cache age under healthy clocks, but it does not define when an acknowledged update became effective, and it does not solve the check-to-send gap. I use Redis-like storage as a serving layer, but correctness comes from subject versions, propagation watermarks, a mutation barrier, fail-closed evaluation, and a short-lived token validated at handoff.”

### 2. “Does fail-closed behavior violate the 99.99% availability target?”

**Strong answer:**

> “The API can remain available and return `UNKNOWN`, but product success for marketing is lower during lag. That is an intentional consistency-over-availability choice. I would measure both transport availability and decisive-answer availability. We can route to a current region, but we should not turn uncertainty into an allow merely to preserve the number.”

### 3. “How can a global barrier finish if one region is down?”

**Strong answer:**

> “The barrier covers regions currently authorized to hand off marketing email. A failed region is removed from that membership and its handoff service is fenced to reject marketing. The update can then become effective across the remaining healthy set. The region must catch up and pass a watermark check before rejoining.”

### 4. “Could a sender lie and call marketing email transactional?”

**Strong answer:**

> “The sender does not have arbitrary authority over class. Workload identity maps to registered templates and permitted message classes. The eligibility service validates the claimed class, and the signed decision token binds it. Delivery handoff rejects a mismatch.”

### 5. “Why return a decision token instead of only `ALLOW`?”

**Strong answer:**

> “A bare allow can be cached or reused indefinitely by the caller. The token binds the complete context, policy and subject versions, and a two-second expiry. The only network path to providers goes through a handoff service that validates it, making the freshness contract enforceable rather than advisory.”

### 6. “What happens when a user resubscribes?”

**Strong answer:**

> “A verified consent event appends a new preference version. It can supersede reversible preference denies according to policy, but it cannot silently clear complaint, hard-bounce, or abuse suppressions. Resubscribe propagation favors safety: we remove the deny only after the complete versioned profile is installed, so temporary under-sending is possible.”

### 7. “How do you process events that arrive out of order?”

**Strong answer:**

> “I do not use last timestamp wins across unlike event types. A severity-aware state machine decides transitions. Subject-version conditional writes serialize materialized state. A late soft bounce cannot clear a hard bounce, and a clear is an explicit authorized compensating event.”

### 8. “Would a Bloom filter improve the read path?”

**Strong answer:**

> “It can skip some suppression-store lookups because a correct Bloom filter has no false negatives, but positives need confirmation and false positives should not be the sole audit reason. It is an optimization, not the authority or invalidation mechanism. The flattened profile already gives one read, so I would add a filter only if measurement shows value.”

### 9. “How do you rebuild a lost regional profile store?”

**Strong answer:**

> “Restore a consistent profile snapshot with its per-partition log offsets, replay the change-log tail, compare shard checksums and watermarks, warm critical tenant policies, and keep the region out of sending membership until every required partition and policy version is current.”

### 10. “What if the provider webhook is accepted but processing stops?”

**Strong answer:**

> “The replicated ingestion log is the durable handoff. Consumer offsets and oldest-event age reveal the stall. Processing resumes from the last committed offset; dedupe keys and conditional suppression transitions make replay safe. Complaints receive priority over lower-severity feedback.”

### 11. “Can you guarantee that no email arrives after unsubscribe?”

**Strong answer:**

> “Not for mail already handed to an external provider before the effective time. My enforceable boundary is provider handoff. After the acknowledged effective time, healthy handoff services reject marketing tokens based on older state. I would state that limitation explicitly rather than promise recall the system cannot provide.”

### 12. “Why retain a suppression digest after a deletion request?”

**Strong answer:**

> “Deleting every trace could cause the system to contact the address again. Where legal policy permits, retain only a narrowly scoped keyed digest, reason class, and evidence metadata, with separate keys and access controls. The product and legal team define the basis and retention; the architecture supports both erasure and do-not-contact safety.”

### 13. “How would you extend this to SMS and push?”

**Strong answer:**

> “Generalize subject destinations and channel-specific policy bundles, but do not assume identical semantics. SMS has different consent and carrier feedback; push tokens rotate and expire. The event, version, materialization, and decision-token architecture can be shared while precedence and evidence remain channel-specific.”

### 14. “Where would you rate-limit?”

**Strong answer:**

> “At the gateway by authenticated principal, at eligibility by tenant and sending app, at provider ingestion by provider, and at shard fallback paths. Batch limits protect fan-out. Rate limiting must not block legitimate unsubscribe clicks, so that endpoint gets separate abuse controls and reserved capacity.”

## Common pitfalls

1. **Treating a cache TTL as a compliance guarantee.** TTL does not prove global application or close the check-to-send race.
2. **Trusting caller-supplied tenant, user, or message class.** Derive identity and privileges from authentication and registered workload policy.
3. **Returning an allow with no expiry or evidence.** The sender can reuse it after state changes.
4. **Using a queue as the source of truth.** The authoritative versioned rule and suppression state own the decision; the queue propagates changes.
5. **Assuming exactly-once webhook delivery.** Providers retry. Make state transitions idempotent and auditable.
6. **Using last-write-wins for complaints and bounces.** Different severities require a state machine, not timestamp overwrite.
7. **Overwriting old consent rows.** Append versions so the system can explain what was known and why a decision was made.
8. **Putting raw email addresses in cache keys, logs, queues, or metrics.** Use tenant-scoped pseudonymous identifiers and strict retention.
9. **Rewriting billions of profiles for every platform policy change.** Evaluate small versioned global and tenant bundles alongside subject profiles.
10. **Returning success before defining effectiveness.** Distinguish durable commit from global serving effect.
11. **Letting one stale region block forever or keep sending forever.** Fence it from sending membership, catch it up, and re-admit deliberately.
12. **Serially checking recipients in a campaign batch.** Group by shard and multi-get in parallel with a deadline.
13. **Caching only explicit suppressions and treating a miss as allow.** Materialize an explicit default profile with a version and source offset.
14. **Ignoring resubscribe asymmetry.** Stale deny costs delivery; stale allow violates consent. Optimize and recover in the safe direction.
15. **Promising no post-unsubscribe delivery without defining the boundary.** External providers make recall impossible after handoff.

## Thirty-second closing summary

> “I designed a global consent and suppression platform with a strongly versioned write plane and regional materialized decision planes. Preferences and provider feedback become append-only subject events through a transactional outbox. Regional consumers install compact profiles and deny overrides, while partition watermarks and an acknowledgement barrier define when an update is globally effective. Eligibility performs batch cache reads, evaluates an immutable policy, and issues a two-second token that the delivery handoff must validate. A lagging region fails closed for marketing. Provider feedback is durably ingested, deduplicated, and applied through a severity-aware state machine. This gives high read scale without weakening unsubscribe correctness, auditability, or privacy.”

## Public framework reference

- Hello Interview, [System Design Delivery Framework](https://www.hellointerview.com/learn/system-design/in-a-hurry/delivery), accessed December 22, 2026. Used for the delivery order, pacing, operation-by-operation high-level design, and deep-dive structure.
- Hello Interview, [API Design](https://www.hellointerview.com/learn/system-design/core-concepts/api-design), accessed December 22, 2026. Used for the bounded interface-design step. All domain details and solution reasoning in this walkthrough are original.
