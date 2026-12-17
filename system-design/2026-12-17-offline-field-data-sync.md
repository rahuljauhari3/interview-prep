# Design an Offline-First Field Data Collection and Synchronization Platform

**Difficulty:** Senior  
**Primary themes:** offline synchronization, consistency, conflict resolution, resumable uploads, queues, caching, idempotency, reliability, observability  
**Interview time budget:** 40–45 minutes  
**Educational walkthrough:** intentionally more detailed than what you would say during the interview

This walkthrough uses the public [Hello Interview System Design Delivery Framework](https://www.hellointerview.com/learn/system-design/in-a-hurry/delivery): clarify requirements, identify core entities, define interfaces, build the simplest complete design one operation at a time, and then harden the design through focused deep dives. It also follows their advice to introduce important schema fields beside the components that need them and to reserve premature complexity for the deep-dive phase. The problem, dialogue, estimates, architecture, and tradeoffs below are original.

---

## Interviewer prompt

> Design an offline-first platform used by field workers to collect structured forms, photos, signatures, and GPS evidence. Workers may remain disconnected for days, edit the same assigned record from multiple devices, and reconnect over slow or unreliable networks. Supervisors need a near-real-time web view when connectivity exists, a defensible audit history, and a way to resolve conflicts without silently losing work.

Examples include disaster inspections, utility maintenance, healthcare outreach, agricultural surveys, and insurance claims.

## Targeted clarifying questions with assumed interviewer answers

### Product behavior

**Candidate:** What are the three most important user actions?

**Interviewer:** A supervisor publishes form definitions and assigns work. A field worker downloads assignments, edits and submits them offline, including attachments. The platform synchronizes changes and shows supervisors current state plus unresolved conflicts.

**Candidate:** Is this collaborative character-by-character editing?

**Interviewer:** No. Most edits are structured field changes or repeatable-section changes. Two devices may edit the same record while disconnected, but sub-second co-editing is not required.

**Candidate:** Can a form definition change while a worker is offline?

**Interviewer:** Yes, but an in-progress response remains pinned to the form-definition version with which it was created. Migration to a new form version is explicit.

**Candidate:** Are attachments part of the same atomic submission as the structured form?

**Interviewer:** A final submission is valid only when required attachments are durably present, but large attachment bytes may upload separately and resumably.

### Conflict semantics

**Candidate:** What should happen if two devices edit different fields?

**Interviewer:** Merge automatically when the changes do not conflict. If both edit the same non-mergeable field from the same base, preserve both values and surface a conflict. Never silently use device clock time as the only winner.

**Candidate:** Can some fields have domain-specific merge rules?

**Interviewer:** Yes. A form may declare `MAX`, `MIN`, set union, append-only observation, or manual resolution. Signatures, final approval, and safety-critical fields should usually require explicit resolution.

**Candidate:** Can a submitted record be edited?

**Interviewer:** A field worker cannot mutate a finalized submission in place. Corrections create a new amendment version. A supervisor may reject a submission and reopen a new draft generation.

### Identity and authorization

**Candidate:** How is user and tenant identity established while offline?

**Interviewer:** The device periodically obtains a signed offline capability scoped to tenant, user, device, assignments, operations, and expiry. The server derives identity from the authenticated session and signed capability; it does not trust `user_id` or `tenant_id` from a mutation body.

**Candidate:** What if a device is reported stolen?

**Interviewer:** Stop accepting new sync sessions for its device key immediately. Mutations created before revocation may be quarantined for review rather than silently discarded, because the device may have held legitimate unsynced work.

### Scale, latency, and availability

**Candidate:** What scale should I design for?

**Interviewer:** Assume 20 million registered workers, 5 million daily active workers, 50 million active assignments, 500 million structured mutations per day, 50 million attachments per day, and 5 PB of new attachment data per month. Peak reconnect storms can reach 500,000 sync sessions per minute.

**Candidate:** What are the latency and durability goals?

**Interviewer:** Local edits must complete under 50 ms because they should not require the network. When online, a normal delta sync should complete under 2 seconds p95, excluding large attachment transfer. Acknowledged server mutations must survive a zone failure. Supervisor views should reflect healthy-region changes within 10 seconds.

**Candidate:** What availability contract matters?

**Interviewer:** Local create and edit remain available offline. The regional sync API targets 99.95%. Publishing assignments and finalizing submissions may pause if the authoritative database cannot safely commit.

### Scope

**Candidate:** Should I design the form builder UI, maps, analytics warehouse, and image recognition?

**Interviewer:** No. Define how form schemas are versioned, but skip UI internals. Focus on offline storage, synchronization, attachments, conflicts, finalization, and audit. Analytics and ML are downstream consumers.

> **What I would say aloud:** “The client is not a cache of the server; while disconnected it is an independent replica that accepts writes. I therefore need an operation log, stable identities, explicit merge rules, and a synchronization protocol—not just last-write-wins REST updates.”

---

# Candidate walkthrough

## 1. Requirements (~5 minutes)

### Core functional requirements

1. **Publish and distribute versioned assignments.** Supervisors publish immutable form-definition versions and assign records to workers. Devices incrementally download authorized assignments and schema versions.
2. **Capture and synchronize offline work.** A device stores structured edits and attachment manifests locally, then uploads idempotent mutations and resumable attachment chunks when connectivity returns.
3. **Merge, resolve, and finalize.** The service automatically merges independent edits, preserves conflicting values, supports explicit resolution, and finalizes a submission only when its validation and required attachments are complete.

### Quantified non-functional requirements

- **Offline latency and availability:** local edits under 50 ms and available without network for up to seven days.
- **Scale:** 500 million structured mutations/day, 50 million attachments/day, 5 PB/month new blobs, and reconnect bursts of 500,000 sessions/minute.
- **Online latency:** ordinary delta sync below 2 seconds p95, excluding bulk attachment bytes; healthy-region supervisor projection lag below 10 seconds.
- **Durability:** server-acknowledged mutations survive a single-zone loss; device mutations remain durable across app restarts before server acknowledgment.
- **Correctness:** no acknowledged mutation is silently lost; duplicate delivery is harmless; finalization is linearizable per response; conflict resolution is auditable.
- **Security:** tenant and actor identity come from authentication or a signed offline capability. Device data is encrypted at rest and remotely revocable for future sessions.

### Scope

In scope:

- form-schema versioning;
- assignment snapshots and delta synchronization;
- local durable operation log;
- structured merge and conflict handling;
- resumable attachment upload;
- immutable final submissions and amendments;
- device revocation, authorization, audit, and repair.

Out of scope:

- form-builder frontend details;
- real-time cursor-level collaboration;
- OCR or image inference;
- analytical dashboards beyond operational status;
- cellular network implementation;
- remote deletion guarantees after a malicious user has copied plaintext outside the application.

### Consistency and availability contract

Consistency differs by operation:

| Operation | Contract | Availability choice |
|---|---|---|
| Local draft edit | Durable on one device immediately | Available offline |
| Mutation ingestion | At-least-once transport, exactly-once logical application by `mutation_id` | Regionally available while the tenant's home shard is reachable |
| Draft read | Convergent merged state plus explicit unresolved conflicts | May be stale across regions; freshness cursor is exposed |
| Finalize submission | Linearizable compare-and-set on response generation | Fails rather than finalize from uncertain or incomplete state |
| Assignment publication | Strong commit in authoritative tenant shard | May pause during quorum loss |
| Supervisor list/search | Eventual projection, normally under 10 seconds | Can serve a visible stale watermark |
| Device revocation | Strong on new sessions; quarantined handling for pre-revocation offline work | Prefer security over sync availability |

“Exactly-once logical application” does not mean the network delivers once. The client may retransmit a mutation many times, but a unique key makes every retry return the same committed outcome.

> **What I would say aloud:** “Drafts are convergent and may expose conflicts. Finalization is different: it is a single authoritative state transition that verifies the expected generation, validation result, and attachment frontier.”

---

## 2. Core entities (~2 minutes)

- **Tenant** — isolation and policy boundary.
- **User** and **Device** — authenticated actor and device-key identity.
- **FormDefinition** — immutable versioned field schema and merge rules.
- **Assignment** — work item assigned to one or more actors.
- **Response** — stable logical form response with draft/finalized generations.
- **Mutation** — immutable device operation against a known base frontier.
- **Attachment** — content-addressed blob plus upload and validation state.
- **Conflict** — preserved competing values requiring automatic or human resolution.
- **SyncCursor** — server/client progress through an ordered change feed.
- **AuditEvent** — immutable security and lifecycle record.

Do not elaborate every column yet. The design will reveal which versions, hashes, and epochs matter.

> **What I would say aloud:** “Response is the logical object; Mutation is the immutable fact. I can rebuild a response from its accepted mutations and snapshots, while conflicts remain first-class records rather than overwritten history.”

---

## 3. API or system interface (~5 minutes)

Mobile synchronization benefits from a bidirectional streaming RPC, but an HTTP batch API is easier to illustrate and works over unreliable networks. Attachments use direct object-storage upload URLs. Following [Hello Interview's API guidance](https://www.hellointerview.com/learn/system-design/core-concepts/api-design), these interfaces map directly to the named entities and requirements.

### Identity derivation

An online request uses the device's mutual-TLS certificate or signed access token. The gateway derives:

```json
{
  "tenant_id": "t_802",
  "user_id": "u_91",
  "device_id": "dev_44",
  "device_key_epoch": 7,
  "roles": ["field_worker"],
  "assignment_scope": ["district_12"]
}
```

While offline, the client signs mutations with its device key and includes a server-signed capability:

```json
{
  "capability_id": "cap_381",
  "device_id": "dev_44",
  "allowed_assignment_ids": ["as_17", "as_18"],
  "allowed_operations": ["EDIT", "ATTACH", "SUBMIT_INTENT"],
  "issued_at": "2026-12-16T15:00:00Z",
  "expires_at": "2026-12-23T15:00:00Z",
  "policy_epoch": 31
}
```

The server verifies the signed capability and device signature. Body fields never override the authenticated tenant, user, or device.

### 3.1 Open a sync session

```http
POST /v1/sync/sessions
Authorization: Device <signed-token>
Content-Type: application/json

{
  "client_instance_id": "install_8bc",
  "last_server_cursor": "p12:00877102",
  "known_schema_versions": {
    "inspection-v4": 4
  },
  "pending_mutation_count": 142,
  "supported_protocol_version": 3
}
```

```json
{
  "session_id": "syn_992",
  "server_cursor": "p12:00877911",
  "max_batch_bytes": 1048576,
  "max_mutations": 500,
  "upload_concurrency": 3,
  "device_status": "ACTIVE",
  "server_time": "2026-12-17T05:01:02Z"
}
```

The client uses server time only for display and lease estimation. Merge correctness does not depend on synchronized wall clocks.

### 3.2 Pull assignment and response deltas

```http
GET /v1/sync/changes?after=p12%3A00877102&limit=500
Authorization: Device <signed-token>
```

```json
{
  "changes": [
    {
      "change_id": "p12:00877103",
      "type": "ASSIGNMENT_UPSERT",
      "assignment_id": "as_17",
      "response_id": "resp_55",
      "form_id": "inspection-v4",
      "form_version": 4,
      "response_frontier": {"server": 19, "dev_21": 8}
    }
  ],
  "next_cursor": "p12:00877602",
  "has_more": true
}
```

The cursor is opaque to clients. A response frontier summarizes mutation progress required to compare bases.

### 3.3 Push a batch of mutations

```http
POST /v1/sync/mutations:batchApply
Authorization: Device <signed-token>
Content-Type: application/json

{
  "session_id": "syn_992",
  "mutations": [
    {
      "mutation_id": "dev_44:000001882",
      "response_id": "resp_55",
      "base_frontier": {"server": 19, "dev_21": 8},
      "form_version": 4,
      "operation": {
        "type": "SET_FIELD",
        "field_id": "transformer_condition",
        "value": "DAMAGED"
      },
      "capability_id": "cap_381",
      "device_sequence": 1882,
      "created_monotonic_ms": 7788201,
      "signature": "base64-signature"
    }
  ]
}
```

```json
{
  "results": [
    {
      "mutation_id": "dev_44:000001882",
      "status": "APPLIED_WITH_CONFLICT",
      "commit_cursor": "p12:00877912",
      "response_generation": 27,
      "conflict_ids": ["conf_77"]
    }
  ],
  "server_cursor": "p12:00877912"
}
```

Possible per-mutation results include `APPLIED`, `DUPLICATE`, `APPLIED_WITH_CONFLICT`, `REJECTED_SCHEMA`, `QUARANTINED_REVOKED_DEVICE`, and `REJECTED_SCOPE`.

### 3.4 Start or resume an attachment upload

```http
POST /v1/attachments/uploads
Authorization: Device <signed-token>
Idempotency-Key: dev_44-photo-887

{
  "response_id": "resp_55",
  "attachment_id": "att_887",
  "content_length": 18420122,
  "sha256": "d7b6...2f",
  "media_type": "image/jpeg",
  "required_for_field": "damage_photo"
}
```

```json
{
  "attachment_id": "att_887",
  "upload_id": "upl_201",
  "chunk_size": 4194304,
  "uploaded_parts": [1, 2],
  "part_urls": [
    {"part": 3, "url": "https://object-store/...signed..."}
  ],
  "expires_at": "2026-12-18T05:00:00Z"
}
```

Complete upload:

```http
POST /v1/attachments/att_887:complete

{
  "upload_id": "upl_201",
  "parts": [
    {"part": 1, "etag": "..."},
    {"part": 2, "etag": "..."},
    {"part": 3, "etag": "..."}
  ],
  "sha256": "d7b6...2f"
}
```

The server verifies the final object hash asynchronously before marking it `AVAILABLE`.

### 3.5 Resolve a conflict

```http
POST /v1/responses/resp_55/conflicts/conf_77/resolutions
Authorization: Bearer <supervisor-token>
Idempotency-Key: resolve-conf-77-v1

{
  "expected_conflict_generation": 1,
  "choice": "CUSTOM",
  "value": "DAMAGED_AND_ISOLATED",
  "reason": "Reviewed photos and contacted worker"
}
```

```json
{
  "conflict_id": "conf_77",
  "state": "RESOLVED",
  "response_generation": 28,
  "commit_cursor": "p12:00877940"
}
```

### 3.6 Finalize a submission

```http
POST /v1/responses/resp_55/finalizations
Authorization: Device <signed-token>
Idempotency-Key: dev_44-submit-1889

{
  "expected_response_generation": 28,
  "expected_frontier": {"server": 21, "dev_21": 8, "dev_44": 1888},
  "required_attachment_ids": ["att_887"],
  "submission_signature": "base64-signature"
}
```

```json
{
  "submission_id": "sub_410",
  "response_id": "resp_55",
  "submission_version": 1,
  "state": "FINALIZED",
  "content_hash": "419a...c2",
  "commit_cursor": "p12:00877951"
}
```

If the generation changed, conflicts remain, or an attachment is unavailable, return `409` with current generation and missing prerequisites.

> **What I would say aloud:** “The unit of idempotency is the immutable mutation ID, not the HTTP request. A retried batch can mix duplicates and new operations, so the server returns a result for each mutation.”

---

## 4. Data flow

This problem benefits from a short processing flow.

### Downstream synchronization

1. Authenticate device and validate its key epoch.
2. Read the client's opaque cursor.
3. Fetch authorized assignment, schema, policy, conflict, and response changes after that cursor.
4. Send bounded pages with checksums.
5. Client applies each page in one local transaction and advances its cursor only after commit.

### Upstream synchronization

1. Read unsent mutations from the device's durable local log.
2. Sign and batch them by size and count.
3. Server authenticates, deduplicates, authorizes, validates schema, and merges each operation.
4. Commit accepted mutations, response state/conflict changes, audit record, and outbox record atomically.
5. Return per-mutation results and the resulting server cursor.
6. Client marks mutations acknowledged in one local transaction but retains them through a repair window.

### Attachment flow

1. Create an attachment manifest and resumable upload session.
2. Upload chunks directly to object storage, retrying individual parts.
3. Complete the manifest with part ETags and whole-object hash.
4. Scanner verifies hash, media type, malware policy, and metadata policy.
5. Attachment becomes `AVAILABLE`; finalization may now proceed.

> **What I would say aloud:** “Structured mutations use the low-latency sync path. Large bytes bypass application servers and upload directly to object storage, but an attachment manifest remains in the authoritative response state.”

---

## 5. High-level design (~10–15 minutes)

Following the delivery framework, start with the simplest complete system and evolve it one operation at a time.

### Compact architecture

```mermaid
flowchart TD
    A["Mobile app: local DB + operation log"] --> B["Regional sync gateway"]
    B --> C["Mutation service + merge engine"]
    C --> D["Tenant-sharded authoritative DB"]
    D --> E["Transactional outbox + change log"]
    E --> F["Sync-feed and supervisor projections"]
    A --> G["Direct resumable blob upload"]
    G --> H["Object storage + validation workers"]
    H --> D
```

### Device-side foundation

The application uses a transactional embedded database. Its tables include:

```text
LocalResponse(
  response_id, assignment_id,
  form_id, form_version,
  materialized_json,
  server_frontier, local_generation,
  finalization_state
)

LocalMutation(
  mutation_id, response_id,
  device_sequence, base_frontier,
  operation_type, operation_payload,
  capability_id, signature,
  sync_state, created_monotonic_ms
)

LocalAttachment(
  attachment_id, response_id,
  encrypted_file_path, sha256, size,
  upload_id, uploaded_part_bitmap,
  server_state
)

LocalSyncState(
  feed_partition, applied_cursor,
  last_success_at, retry_after
)
```

When the user changes a field, one local transaction:

1. allocates the next device sequence;
2. appends an immutable mutation;
3. applies it to the local materialized response;
4. commits both before updating the UI.

This yields sub-50-ms local writes and prevents a crash between displaying an edit and recording it.

### Operation 1: publish and download assignments

A supervisor creates a form definition and assignment in the tenant's home shard. Form definitions are immutable by `(form_id, version)`. Editing a schema publishes version 5 rather than mutating version 4.

One authoritative transaction writes:

```text
FormDefinition(
  tenant_id, form_id, version,
  schema_json, validation_rules,
  merge_rules, schema_hash,
  state, published_at
)

Assignment(
  tenant_id, assignment_id,
  assignee_scope, form_id, form_version,
  response_id, generation,
  state, due_at
)

Outbox(
  partition_key, commit_sequence,
  object_type, object_id, generation,
  event_payload, published_at
)
```

The outbox publisher writes assignment changes to a durable log partitioned by tenant and stable assignment hash. A feed projector produces device-readable deltas filtered by assignment scope.

The device requests changes after its cursor. It applies a page transactionally, verifies the page checksum, then advances its local cursor. If it crashes first, it safely replays the same page.

### Operation 2: accept a structured mutation

The regional gateway authenticates the device and routes the mutation by `(tenant_id, response_id)` to the response's authoritative shard.

For each mutation, one database transaction:

1. checks whether `(tenant_id, mutation_id)` already exists;
2. verifies the device signature, capability scope, expiry, and policy epoch;
3. verifies the response is still an editable draft generation;
4. checks that the operation is valid for the pinned form version;
5. compares its `base_frontier` with already accepted mutations;
6. invokes the field's merge rule;
7. stores the immutable mutation and any new conflict;
8. updates the response's materialized state and frontier;
9. writes audit and outbox records;
10. returns the committed result.

Relevant server fields:

```text
Response(
  tenant_id, response_id,
  assignment_id, form_id, form_version,
  generation, state,
  materialized_json, frontier,
  unresolved_conflict_count,
  required_attachment_count,
  available_attachment_count,
  content_hash
)

Mutation(
  tenant_id, mutation_id,
  response_id, device_id, actor_id,
  device_sequence, base_frontier,
  operation_type, operation_payload,
  capability_id, policy_epoch,
  accepted_at, commit_sequence
)

Conflict(
  conflict_id, response_id, field_path,
  base_value_hash, candidate_values,
  generation, state,
  merge_rule, resolved_by,
  resolution_mutation_id
)
```

The transaction's unique constraint makes duplicate mutation delivery harmless.

### Operation 3: merge non-conflicting changes

Suppose device A and B both start from frontier F:

- A changes `pole_height`;
- B changes `transformer_condition`.

These touch different field paths, so both apply. The merged response contains both edits.

If both change `transformer_condition` from the same base to different values, the merge engine creates a conflict with both candidates. The current supervisor view can show the base, candidates, actors, and evidence. It does not overwrite one with wall-clock last-write-wins.

Repeatable sections require stable item IDs generated by the client, not array positions. Two devices can add different inspection observations and set union merges them. Deleting an item creates a tombstone so a delayed edit does not silently resurrect it.

### Operation 4: upload attachments

The attachment service creates a manifest row before issuing signed part URLs:

```text
Attachment(
  tenant_id, attachment_id,
  response_id, field_id,
  expected_size, expected_sha256,
  object_key, upload_id,
  uploaded_parts, state,
  scanner_generation, created_by
)
```

Bytes upload directly to regional object storage. The client can ask which parts already exist and resume only missing chunks. Completion publishes a validation job. The scanner streams the object, verifies the whole-object hash and size, applies malware and media policies, strips prohibited metadata when configured, and conditionally changes `UPLOADED` to `AVAILABLE`.

Retries are idempotent by attachment ID and scanner generation. An old scanner cannot overwrite a later quarantine decision.

### Operation 5: finalize

Finalization is one linearizable transaction on the response row:

```text
if state != DRAFT: return prior idempotent result or conflict
if generation != expected_generation: conflict
if unresolved_conflict_count != 0: conflict
if available_attachment_count < required_attachment_count: conflict
if validation(response, pinned_schema) fails: conflict

state = FINALIZED
submission_version += 1
content_hash = canonical_hash(response + attachment hashes + schema hash)
append Finalization + Audit + Outbox
```

The immutable content hash makes the submitted package defensible. Later correction creates an amendment referencing the prior submission; it never edits the finalized bytes in place.

### Operation 6: project supervisor views

The outbox feeds a durable event log. Projectors build:

- assignment lists by status, worker, region, and due date;
- conflict inboxes;
- attachment-processing status;
- operational metrics and analytics feeds.

These are eventual projections. Their API includes `as_of_cursor` and `projection_lag_ms`. A supervisor opening one response can request an authoritative read if freshness matters.

> **What I would say aloud:** “The authoritative database stores immutable mutations plus a materialized response for fast reads. The event log is downstream of the commit through an outbox; it is not a second independently written source of truth.”

---

## Scale estimates that change concrete decisions

### Structured mutation throughput

```text
500,000,000 mutations/day ÷ 86,400 ≈ 5,800 mutations/s average
```

Assume an 8× daytime/reconnect peak:

```text
5,800 × 8 ≈ 46,400 mutations/s peak
```

One primary database cannot safely absorb every mutation, conflict update, audit write, and index update. Partition authoritative data by tenant and response hash across many shards. Keep all mutations for one response in one shard so merge and finalization remain local transactions.

### Reconnect storm

```text
500,000 sessions/minute ≈ 8,333 new sessions/s
```

If every client immediately requests 5 MB of deltas:

```text
8,333 × 5 MB ≈ 41.7 GB/s
```

Therefore:

- page deltas incrementally;
- compress repeated schema and field identifiers;
- cache immutable form definitions and assignment snapshots at regional edges;
- use randomized reconnect backoff and server-provided retry hints;
- prioritize small mutation acknowledgments over large snapshot downloads;
- cap concurrent sessions and bytes per tenant rather than accepting an unbounded storm.

### Attachment storage and bandwidth

```text
5 PB/month ÷ 30 ≈ 167 TB/day
167 TB/day ÷ 86,400 ≈ 1.9 GB/s average upload
```

At a 5× peak, ingress approaches 10 GB/s before replication. Application servers must not proxy attachment bytes. Use direct multipart upload to regional object storage, lifecycle policies, background replication, and bandwidth-aware client scheduling.

With 50 million attachments/day:

```text
5 PB/month ÷ 1.5 billion attachments/month ≈ 3.3 MB average attachment
```

That average hides large videos and tiny signatures, so support multipart above a threshold and single-part upload below it.

### Device operation-log storage

If a worker creates 100 structured mutations/day at 1 KiB each for seven offline days:

```text
100 × 1 KiB × 7 ≈ 700 KiB
```

Structured operations are cheap to retain. Attachments dominate local storage. The client should keep encrypted attachments until server availability is confirmed and a configurable local-retention period passes, while warning early about disk pressure.

### Server mutation retention

At 500 million mutations/day and roughly 1.5 KiB per compressed mutation plus indexes:

```text
500,000,000 × 1.5 KiB ≈ 715 GiB/day logical
```

Keeping years of raw operations in the hot OLTP database is expensive. Retain recent operations and unresolved-conflict history hot, periodically create immutable response snapshots at exact frontiers, archive older signed operation segments to object storage, and preserve audit retention according to tenant policy.

---

## 6. Deep dives (~10–15 minutes)

I would proactively choose three deep dives: merge correctness, synchronization under unreliable networks, and attachments plus finalization.

## Deep dive 1: conflict detection and deterministic merge

### Where the baseline breaks

A naive API stores the entire form JSON and accepts whichever write has the latest timestamp. That fails because:

- device clocks may be wrong or malicious;
- two users may edit independent fields and one full-document write erases the other;
- array indexes shift when offline users add or delete items;
- a late edit can resurrect deleted data;
- safety-critical values should not be silently selected;
- retry order can change the result.

### Plausible approaches

| Approach | Advantages | Problems |
|---|---|---|
| Whole-document last-write-wins | Very simple | Silent data loss; clock dependence |
| Optimistic locking, reject stale whole document | Strong and understandable | Offline users face excessive conflicts, even on independent fields |
| Generic CRDT for every field | Automatic convergence | Complexity, metadata cost, poor fit for signatures and domain validation |
| Typed operation log with schema-declared merge rules | Fine-grained, deterministic, domain-aware | Requires stable field/item IDs and careful rule evolution |

### Selection

Use typed immutable operations and per-field merge policy.

Examples:

| Field type | Default merge |
|---|---|
| Single-choice condition | Manual conflict when concurrent values differ |
| Tags / observed hazards | Set union with explicit remove tombstones |
| Maximum measured water level | `MAX` if domain explicitly permits it |
| Free-text notes | Append separate attributed notes; do not merge arbitrary strings |
| Repeatable observations | Map by stable item ID, then merge item fields |
| Signature | Never auto-merge |
| Approval/finalization | Authoritative compare-and-set |

### Determining concurrency

Each response carries a version frontier. Conceptually it is a version vector: the greatest accepted sequence from each replica/device relevant to that response.

If mutation B's base frontier includes mutation A, B happened after A and is not concurrent. If neither frontier contains the other, the operations are concurrent.

We do not need an unbounded vector of every device forever. Most responses involve few devices. Compact retired device entries into a server snapshot component after all mutations through a frontier are archived and no valid offline capability predates that frontier.

### Determinism

All replicas must compute the same result regardless of delivery order. Therefore:

- operations have stable IDs;
- merge functions are pure and versioned;
- commutative operations such as set union and maximum are safe to reorder;
- non-commutative concurrent edits create an explicit conflict instead of guessing;
- conflict IDs derive from response, field path, base frontier, and candidate mutation IDs;
- resolution is itself an immutable mutation that references the conflict generation.

### Schema evolution

Every response is pinned to a form version and every operation uses stable `field_id`, not display label. A new schema may rename a label without changing the field identity. Removing or changing a field's semantics requires a new field ID or explicit migration.

Migration is a versioned transformation:

```text
(response_id, source_schema_hash, target_schema_hash, migration_id)
```

It produces a new response generation and an audit record. It does not reinterpret old mutations using new rules.

### Failure modes and observability

Monitor:

- conflicts per 1,000 mutations by field/form/device cohort;
- automatic merge rate versus manual resolution rate;
- mutation base age and frontier width;
- duplicate mutation rate;
- deterministic-replay hash mismatches;
- migrations failing validation;
- tombstone count and compaction age;
- responses with conflict age above SLA.

Continuously rebuild sampled responses from archived snapshot plus mutations and compare the canonical content hash with the materialized row. A mismatch indicates a correctness bug, not merely lag.

> **What I would say aloud:** “I use causality to decide whether edits are concurrent, not timestamps. Commutative domain-approved operations merge automatically; ambiguous concurrent edits become first-class conflicts.”

## Deep dive 2: reliable synchronization, deduplication, and backpressure

### Where the baseline breaks

Mobile networks produce every inconvenient failure:

- request reaches the server, response is lost;
- connection changes from Wi-Fi to cellular mid-batch;
- batches arrive twice or out of order;
- client crashes after applying a download page but before recording its cursor;
- a device reconnects after months with a cursor older than log retention;
- millions of clients reconnect after a regional outage;
- one tenant's giant backlog starves interactive sync for others.

### Protocol choices

| Approach | Advantages | Problems |
|---|---|---|
| REST overwrite per record | Familiar | Poor retry and merge semantics |
| One long-lived WebSocket only | Efficient while connected | Fragile for background mobile apps and network changes |
| Bidirectional gRPC stream only | Natural flow control | Some mobile/proxy environments terminate streams |
| Resumable paged batch protocol, optionally upgraded to stream | Robust and widely compatible | More cursor and batch state |

### Selection

Use a resumable batch protocol as the correctness foundation. A stream is an optimization that carries the same batches and cursors.

#### Upload correctness

- Every device has a stable ID and monotonically increasing local sequence.
- `mutation_id = device_id + device_sequence` is globally unique within the tenant.
- A unique database constraint deduplicates mutations.
- The server stores the result of the first application so a retry receives the same semantic result.
- A batch is not assumed atomic; each mutation receives a status because one may be invalid while others are safe.
- The client acknowledges locally only after the entire server response is committed to its embedded database.

#### Download correctness

- The feed cursor identifies a position in a partitioned authorized change feed.
- Every page includes start cursor, end cursor, count, and checksum.
- The client applies objects and advances the cursor in the same local transaction.
- Duplicate pages are idempotent by object generation/change ID.
- A detected cursor gap triggers retry; an expired cursor triggers a scoped snapshot followed by deltas.

#### Snapshot recovery

The server periodically builds tenant/assignment-range snapshots at cursor S. A client whose cursor is outside retention receives:

1. immutable snapshot manifest and checksum;
2. authorized snapshot chunks;
3. log deltas after S.

The client does not delete unsent local mutations when installing a snapshot. It overlays/rebases them against the new base and uploads them, potentially creating conflicts.

### Backpressure and fairness

At the gateway, enforce separate budgets for:

- session creation;
- mutation operations;
- download bytes;
- attachment-signing requests;
- authoritative reads.

Use weighted fair queuing by tenant with minimum shares. Small interactive mutation batches should not wait behind multi-gigabyte snapshot recovery. Return `Retry-After`, maximum page size, and randomized backoff. Clients persist retry state across restarts.

During a storm:

- admit sessions gradually;
- coalesce assignment notifications;
- serve immutable schemas and snapshots from edge/object caches;
- reduce speculative prefetch;
- protect the authoritative mutation path;
- shed optional supervisor live updates before rejecting acknowledged field mutations.

### Multi-region routing

Devices connect to the nearest healthy regional gateway, but a response has one authoritative home shard at a time. Remote gateways forward mutation batches over the backbone or return a sticky routing hint. This avoids active-active conflicts inside the server database while still allowing offline concurrency at the application layer.

Regional failover uses a shard epoch. After promotion, new commits carry the higher epoch. The former primary cannot accept lower-epoch writes. Clients can retry unchanged mutation IDs against the new owner.

### Observability and tests

Metrics:

- session-open and sync latency percentiles;
- mutations uploaded, applied, duplicated, rejected, and quarantined;
- bytes and operations per tenant;
- retry rate and oldest unsynced mutation age;
- cursor gap, snapshot fallback, and snapshot checksum failure rates;
- gateway queue depth and fair-share throttling;
- regional forwarding latency and shard-epoch rejections;
- number of devices close to capability expiry while offline.

Test with a network fault harness that drops responses after server commit, duplicates batches, reorders pages, corrupts checksums, changes IPs, pauses clients for seven days, and reconnects millions of simulated devices.

> **What I would say aloud:** “The protocol makes both directions resumable. Uploads deduplicate by mutation identity; downloads advance a cursor only in the same transaction that applies the page. Streaming improves latency but is not required for correctness.”

## Deep dive 3: attachments, validation, and atomic finalization

### Where the baseline breaks

If attachments flow through sync servers, large uploads exhaust memory and bandwidth. If finalization trusts that an upload was requested, a submission may reference missing, partial, corrupted, or malicious bytes. If garbage collection deletes an object too early, a valid offline retry can reference a vanished attachment.

### Approaches

| Approach | Advantages | Problems |
|---|---|---|
| Proxy bytes through application API | Simple authorization point | Expensive bottleneck and retry amplification |
| Direct single PUT | Efficient for small files | Restarts large transfer from zero |
| Direct multipart upload + authoritative manifest | Resumable, scalable, verifiable | Requires upload-state cleanup and completion verification |
| Embed attachment in mutation log | Atomic-looking | Bloats database/log and makes retries expensive |

### Selection

Use direct multipart upload and a small authoritative attachment manifest.

State machine:

```mermaid
stateDiagram-v2
    [*] --> Declared
    Declared --> Uploading
    Uploading --> Uploaded
    Uploaded --> Validating
    Validating --> Available
    Validating --> Quarantined
    Uploading --> Expired
    Available --> Retained
    Expired --> Deleted
```

### Resumability and integrity

- The device computes a whole-file SHA-256 while encrypting/staging locally.
- Server chooses a stable object key derived from tenant and attachment ID, not user filename.
- Client uploads numbered parts and persists their ETags.
- On reconnect, it lists committed parts and sends only missing ones.
- Completion verifies declared size and whole-object hash.
- Object metadata is not trusted as the only authority; the manifest state controls visibility.

Content addressing can deduplicate identical blobs within one tenant if policy permits, but cross-tenant deduplication leaks equality and complicates deletion. Default to tenant-scoped deduplication or no deduplication.

### Validation pipeline

Completion emits an outbox event to a validation queue. Workers:

1. stream and hash the object;
2. validate media signature rather than filename extension;
3. scan for malware;
4. apply size/dimension/duration rules;
5. remove disallowed metadata or create a sanitized derivative;
6. conditionally mark the attachment available.

Queue delivery is at least once. The transition checks `scanner_generation` and existing state. A repeated scan may write the same result; an older result cannot undo a quarantine.

### Finalization barrier

A final submission references attachment IDs and expected hashes. In one response-shard transaction, finalization verifies that every required manifest is `AVAILABLE`, owned by the same tenant/response, and matches the expected hash.

The canonical submission hash covers:

```text
form schema hash
+ canonical structured response
+ ordered list of attachment IDs and hashes
+ response frontier
+ submission version
```

The finalization transaction does not include blob bytes. It only commits authoritative references to already durable verified objects.

### Garbage collection

Uploads may be abandoned. A safe collector:

1. marks expired upload sessions;
2. checks no live response, finalization, amendment, legal hold, or audit retention references the attachment;
3. waits beyond the maximum offline capability and retry window;
4. writes a tombstone;
5. deletes object parts idempotently;
6. audits the deletion.

Finalized attachments follow retention policy and legal holds. Deleting a local device copy is separate from server retention.

### Failure modes and observability

- Object store outage: structured edits continue; finalization waits.
- Scanner backlog: show `PROCESSING`, preserve uploaded object, scale workers by media class.
- Corrupted part: retry only the failed part; whole hash catches incorrect assembly.
- Signed URL leakage: short expiry, restricted object key and operation, content-length constraints.
- Duplicate completion: manifest compare-and-set returns the original result.
- Device disk pressure: prioritize required evidence, warn user, and avoid deleting unacknowledged files.

Track upload throughput, resume ratio, part retry rate, completion-hash failures, scanner queue age, quarantine rate, orphan bytes, time from declared to available, finalizations blocked by attachments, and garbage-collection lag.

> **What I would say aloud:** “Blob upload and form finalization are not one distributed transaction. I establish a durable verified attachment first, then atomically finalize references to it in the response shard.”

---

## Reliability, security, and operational details

### Component failure behavior

| Failure | Behavior |
|---|---|
| Mobile app crashes during edit | Local transaction contains both materialized edit and operation, or neither |
| Upload response is lost | Same mutation ID returns prior result |
| Download page is replayed | Generations/change IDs make application idempotent |
| Sync gateway fails | Client reconnects to another instance with persisted cursors |
| Authoritative shard loses a replica | Quorum continues; acknowledged writes survive one zone loss |
| Outbox publisher fails | Committed rows remain and are retried |
| Projector fails | Resume from durable cursor; rebuild projection if necessary |
| Object store temporarily fails | Structured mutations continue; upload/finalization retry |
| Entire region fails | Route to another gateway; promoted shard epoch fences old owner |
| Device key revoked | Reject new sessions; quarantine signed pre-revocation work for policy review |

### Device security

- Use OS hardware-backed key storage where available.
- Encrypt the local database and attachment staging files.
- Bind offline capability to device public key, user, assignment scope, policy epoch, and expiry.
- Minimize capability duration according to expected disconnection.
- Require online reauthentication for high-risk operations such as supervisor approval.
- Redact sensitive field values and attachment URLs from logs and crash reports.
- On remote revoke, stop future sync and mark local data inaccessible when the managed device next receives policy. Do not claim this can erase copies already extracted by an attacker.

### Audit model

Audit events include:

- assignment publication and reassignment;
- device enrollment/revocation;
- mutation acceptance, rejection, and quarantine;
- automatic merge rule and version;
- conflict creation and resolution;
- attachment declaration, quarantine, and deletion;
- finalization and amendment;
- break-glass access.

Store immutable audit events separately from mutable projections. Include actor/device identity, capability and policy epoch, source mutation ID, server commit cursor, previous/new state hashes, and reason codes—but not secret field plaintext unless explicitly required and separately protected.

### Disaster recovery

- Authoritative shards: multi-zone replication plus cross-region log/snapshot recovery.
- Mutation archive: immutable compressed segments with checksums.
- Attachments: regional durability plus replication according to tenant residency policy.
- Feed snapshots: reproducible from authoritative state and outbox history.
- Recovery drill: restore a sampled tenant, replay mutations, reconstruct response hashes, verify attachment manifests/objects, and compare final submission hashes.

---

## 7. Final design

### Concise final design

> “Each mobile device is an offline-capable replica with an encrypted transactional database, an immutable operation log, stable device sequences, and resumable attachment state. Supervisors publish immutable form versions and assignments to a tenant-sharded authoritative database. Devices pull cursor-based delta pages and push signed, idempotent field operations. The server routes all mutations for one response to one shard, deduplicates by mutation ID, evaluates the pinned schema's deterministic merge rule, preserves ambiguous concurrent values as first-class conflicts, updates a materialized response, and transactionally writes audit and outbox records. Large attachments bypass sync servers through multipart object-storage uploads; validation workers verify hashes and policy before their manifests become available. Finalization is a linearizable compare-and-set that requires the expected generation, no unresolved conflicts, valid schema, and all required verified attachments. A durable change log builds supervisor and device-feed projections. Cursor recovery, snapshots, tenant fairness, shard epochs, device capabilities, immutable archives, and replay-based integrity checks make the system reliable under duplicate delivery, long disconnection, reconnect storms, and regional failure.”

### Requirements check

| Requirement | Design answer |
|---|---|
| Publish assignments and schemas | Immutable schema versions, strongly committed assignments, cursor-based distribution |
| Work for seven days offline | Transactional local DB, signed offline capability, durable operation and attachment logs |
| Sync without duplicate effects | Stable mutation IDs, unique constraint, stored per-mutation outcomes |
| Merge independent edits | Typed field operations, causality frontier, versioned merge rules |
| Preserve conflicting edits | First-class conflict objects and immutable resolution mutations |
| Upload large evidence reliably | Direct multipart upload, part resume, whole-object hash, validation queue |
| Safe final submission | Linearizable generation check, validation, conflict and attachment barriers, content hash |
| 500M mutations/day | Tenant/response sharding, local response transactions, asynchronous projections |
| Reconnect storms | Paged deltas, edge-cached immutable data, fair queues, backoff, byte quotas |
| Durability and audit | Multi-zone quorum, device durability, mutation archive, separate immutable audit trail |

---

## Realistic interviewer follow-up questions with strong sample answers

### 1. Why not just send the whole form with an `updated_at` timestamp?

**Candidate:** “That loses independent changes and trusts unreliable clocks. I send field-level immutable operations with stable IDs and a causality frontier. Independent paths merge; concurrent incompatible edits become explicit conflicts.”

### 2. Are you building a CRDT?

**Candidate:** “Parts of the model use CRDT-like merge properties—for example set union, tombstoned maps, and maximum—but I would not force every field into a generic CRDT. Signatures, approvals, and ambiguous enumerations need explicit conflicts or authoritative transitions. The schema declares the rule.”

### 3. What if the client sends mutation 101 before mutation 100?

**Candidate:** “If 101 depends on 100 in its base frontier, I can buffer it briefly or return `MISSING_DEPENDENCY` so the client resends from 100. If operations are independent and the merge rule is commutative, order does not matter. I never infer that a missing sequence is permanently absent.”

### 4. Why is the device sequence insufficient as a global order?

**Candidate:** “It orders one device only. Two disconnected devices produce independent sequences. The frontier captures which per-device operations an edit observed, allowing me to identify concurrency without inventing a total order.”

### 5. How do you prevent a stolen device from uploading fabricated old work?

**Candidate:** “New sessions fail after device-key revocation. For mutations signed before revocation under an unexpired capability, policy chooses reject or quarantine. Quarantine preserves potentially legitimate evidence for supervisor review without merging it into authoritative state automatically.”

### 6. What if a form version changes while a worker is offline?

**Candidate:** “The response remains pinned to its original immutable schema hash. The server validates its operations against that version. A migration is an explicit, versioned transformation that creates a new response generation; it does not reinterpret historical edits silently.”

### 7. How do you handle two devices adding rows to the same repeatable section?

**Candidate:** “Each new row gets a globally unique stable item ID from its device. The section is a map/set keyed by item ID, so the additions merge by union. Concurrent edits to the same item's same field use that field's merge rule.”

### 8. Why not make the event log the only source of truth?

**Candidate:** “That is possible, but in an interview I prefer a transactional response shard that atomically deduplicates, merges, updates conflicts, finalizes, and writes an outbox. The immutable mutation table preserves event history. The separate log distributes committed changes without forcing every product read to fold a long stream.”

### 9. What if the server committed a mutation but the response was lost?

**Candidate:** “The client retries the same mutation ID. The unique constraint finds the prior application and returns the stored status, response generation, conflicts, and commit cursor. It does not apply the edit again.”

### 10. Can a response finalize while another device has unsynced work?

**Candidate:** “The server cannot know about bytes that have never reached it. Product policy must define the contract. Finalization proves completeness only through the supplied expected frontier and known assignment devices. For strict workflows, require all assigned devices to report a sync barrier or expire/release their edit lease before finalization. For ordinary workflows, finalize known state and treat later work as an amendment or conflict.”

### 11. Would you require an online lock while a worker edits?

**Candidate:** “No, because it contradicts offline availability and a lease cannot prove a disconnected client stopped editing. I may use a soft ownership hint to reduce conflicts, but correctness comes from mutation identity, causality, merge, and finalization rules.”

### 12. How does attachment deduplication interact with tenant deletion?

**Candidate:** “I avoid cross-tenant deduplication by default because equality leaks information and one tenant's delete must not affect another's retention. Within one tenant, a reference-counted content hash is possible, but deletion still waits for all response, submission, legal-hold, and retention references.”

### 13. What happens when a client's cursor is too old?

**Candidate:** “Return an authorized snapshot at cursor S plus deltas after S. Install the snapshot transactionally, but keep unsent local mutations. Rebase and upload those mutations against the new server frontier rather than deleting offline work.”

### 14. How do you make conflict resolution safe from two supervisors racing?

**Candidate:** “The resolution includes the expected conflict generation. One compare-and-set wins and creates a resolution mutation. The loser receives the current state and may retry only after reviewing it.”

### 15. How would you reduce complexity for a mid-level interview?

**Candidate:** “Use one home region, a sharded relational database, local SQLite operation logs, field-level optimistic merge, manual same-field conflicts, multipart object storage, and an outbox-fed supervisor projection. I would describe version vectors, multi-region epochs, and archival compaction only if prompted.”

---

## Common pitfalls

1. Treating the mobile database as a disposable cache even though it accepts offline writes.
2. Sending full documents and using device timestamps for last-write-wins.
3. Trusting tenant, user, or device identity from request-body fields.
4. Generating mutation IDs per HTTP retry instead of per logical edit.
5. Claiming network delivery is exactly once.
6. Advancing a client cursor separately from applying the downloaded page.
7. Deleting local mutations immediately after sending rather than after durable acknowledgment.
8. Clearing local unsent work during a full snapshot repair.
9. Using array indexes instead of stable IDs for repeatable sections.
10. Omitting tombstones and allowing delayed edits to resurrect deleted values.
11. Applying new merge semantics retroactively to old schema versions.
12. Proxying multi-petabyte attachment traffic through application servers.
13. Considering an attachment complete before checking size, hash, and policy.
14. Finalizing while required attachments are merely `UPLOADED`, not `AVAILABLE`.
15. Trying to atomically transact blob bytes and relational state across systems.
16. Letting snapshot recovery or one large tenant starve small interactive syncs.
17. Assuming an online edit lock remains valid through a long disconnection.
18. Silently discarding pre-revocation offline work from a stolen device instead of following explicit quarantine policy.
19. Mutating a finalized submission instead of creating an amendment.
20. Omitting replay tests that compare rebuilt and materialized response hashes.

---

## Suggested 45-minute delivery plan

| Time | Focus |
|---|---|
| 0–5 min | Clarify offline duration, conflict semantics, attachments, scale, and finalization contract |
| 5–7 min | Name schema, assignment, response, mutation, attachment, conflict, cursor, device |
| 7–12 min | Define session, pull, mutation batch, attachment, conflict resolution, and finalization APIs |
| 12–25 min | Draw client DB/log, sync gateway, mutation service, response shards, outbox/log, object store; trace operations |
| 25–32 min | Deep-dive causality and deterministic field merge |
| 32–38 min | Deep-dive idempotent resumable synchronization and reconnect storms |
| 38–43 min | Deep-dive attachment verification and finalization barrier |
| 43–45 min | Requirements check and explicit tradeoffs |

The interview time budget guides delivery; it does not constrain this study document. In the interview, say the concise callouts, draw the compact architecture, and expand only the deep dives that provide the strongest signal or answer the interviewer's probes.

---

## Public references

- [Hello Interview — System Design Delivery Framework](https://www.hellointerview.com/learn/system-design/in-a-hurry/delivery) — used for the interview phase order, approximate timing, simplest-complete-design approach, and focused deep dives.
- [Hello Interview — API Design](https://www.hellointerview.com/learn/system-design/core-concepts/api-design) — used for the concise resource/interface mapping step.
- [RFC 6902 — JSON Patch](https://www.rfc-editor.org/rfc/rfc6902) — a public example of representing document changes as operations rather than full replacements; the design above uses domain-specific typed operations.
- [SQLite — Atomic Commit](https://www.sqlite.org/atomiccommit.html) — useful background for transactional local persistence on intermittently connected devices.
- [Amazon S3 — Multipart Upload Overview](https://docs.aws.amazon.com/AmazonS3/latest/userguide/mpuoverview.html) — public reference for resumable part-based object uploads.

