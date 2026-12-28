# Design a Key-Value Service with Reliable TTL Expiration

## Interviewer prompt

> Design a multi-tenant key-value service for temporary application records, such as short-lived checkout drafts and upload progress. Clients can set and extend a time to live (TTL). Expired records must stop appearing in reads on time, even if a large batch expires simultaneously or cleanup workers are down. A cleanup retry must never delete a replacement record.

## Targeted clarifying questions

**Candidate:** “Does expiry mean users can no longer read the record, or that every copy of its bytes is gone?”  
**Interviewer:** “Separate those. Stop serving expired records at their deadline, and remove them from the active table asynchronously. Disk compaction and backup retention are separate. This is not a secure-erasure service.”

**Candidate:** “Who sets the expiration time? Can clients extend a record that already expired?”  
**Interviewer:** “The service calculates it from a requested duration. Extend only a live version and require a version precondition. A new PUT can create a replacement, but it must have a new version.”

**Candidate:** “Can reads return an older value from a cache or follower?”  
**Interviewer:** “Not after a successful update. Strong per-key reads are required. A short unavailability during failover is acceptable if we can't guarantee that.”

**Candidate:** “What load and failure scope should I assume?”  
**Interviewer:** “One region across three availability zones. Peak 150,000 reads/s and 30,000 client mutations/s. Normal expiry is about 10,000 records/s, but one batch of 12 million records can expire at the same second.”

**Candidate:** “How exact is the deadline under clock uncertainty?”  
**Interviewer:** “Never serve the old value past its deadline at the server. Up to two seconds of early expiry is acceptable; if the server can't establish that bound, return a retryable error.”

**Difficulty:** Senior. The timings below are speaking budgets; the worked examples and failure cases are for study. The delivery sequence follows [Hello Interview’s public Delivery Framework](https://www.hellointerview.com/learn/system-design/in-a-hurry/delivery): establish requirements and the interface, build an end-to-end baseline, then harden its bottlenecks.

## 1. Requirements (~5 minutes)

### Functional requirements

1. **Write and replace records.** Put a value with a TTL and receive its version and absolute expiration time. Support safe retries and conditional replacement.
2. **Read and extend.** Return a record only if it is live; extend a live record only if the caller provides the current version.
3. **Clean up expired records.** Remove expired records from the active table without deleting a newer version of the same key.

### Quantified non-functional requirements

| Target | Design implication |
|---|---|
| 150,000 reads/s, 30,000 client mutations/s, values up to 4 KiB | Partition across shards and reserve capacity for foreground operations. |
| In-region p95 ≤25 ms for reads and ≤50 ms for writes | Route each operation to one shard; no synchronous cleanup on the read path. |
| No successful read serves an old version past its deadline at the final server-side expiry check; at most 2 s early expiry | Enforce expiry using bounded clock uncertainty independently of cleanup. |
| p99 expired-row removal ≤30 min, including a 12M-record expiry wave on top of 10,000 expirations/s | Use indexed, rate-limited background cleanup and size catch-up capacity explicitly. |
| 99.95% monthly API availability; no loss of acknowledged writes in a single-zone failure | Replicate across zones and fail explicitly if strong reads or writes are unsafe. |

**Consistency and availability contract.** Operations are linearizable per key: a read starting after an acknowledged update sees that version or a later state. A GET that overlaps a PUT may see the previous version, but only if it passes the expiry check. A response already sent or a copy the caller already holds cannot be revoked. Logical expiry governs visibility; physical removal here means deleting the active table row, not guaranteeing that a backup or storage segment no longer contains its bytes.

**Out of scope:** cross-key transactions, scans by client, cross-region failover, expiry notifications, and secure erasure.

> **Say aloud:** “I’ll enforce two separate guarantees: when data becomes invisible and when it gets cleaned up. A late worker can increase storage use, but it cannot extend a record’s lifetime.”

## 2. Core entities (~2 minutes)

- **Record:** A tenant-scoped key, value, unique version, and absolute expiry.
- **Expiry entry:** A way for a worker to find a due record without scanning all values.
- **Mutation receipt:** The committed result of a request keyed by authenticated principal and idempotency key.

A version identifies one incarnation of a record. An extension produces a new version even when the bytes are unchanged. A deleted and recreated key never reuses a version.

## 3. API or system interface (~5 minutes)

The gateway derives tenant and principal from a verified workload token. A caller supplies a key, not a trusted tenant ID. Authorize the key namespace and operation before reading the record or its receipts.

### Put or replace (FR1)

```http
PUT /v1/records/draft-42
Authorization: Bearer <service-token>
Idempotency-Key: save-draft-42-a
Content-Type: application/json

{"value":{"step":2},"ttl_seconds":900}

200 OK
ETag: "v81"

{"key":"draft-42","version":"v81","expires_at":"2026-12-28T15:15:00Z"}
```

An unconditional PUT replaces any previous incarnation. To create only if logically absent, use `If-None-Match: *`; to replace a specific live version, use `If-Match`. A retry with the same key returns the original outcome within the documented receipt retention window, even if that version later expires. Reusing the same key with different input fails.

### Read and extend (FR2)

```http
GET /v1/records/draft-42
Authorization: Bearer <service-token>

200 OK
Cache-Control: no-store
ETag: "v81"

{"value":{"step":2},"version":"v81","expires_at":"2026-12-28T15:15:00Z"}

PATCH /v1/records/draft-42/ttl
Authorization: Bearer <service-token>
If-Match: "v81"
Idempotency-Key: extend-draft-42-a
Content-Type: application/json

{"ttl_seconds":1800}

200 OK
ETag: "v82"

{"key":"draft-42","version":"v82","expires_at":"2026-12-28T15:35:00Z"}
```

In this example the extension occurs at 15:05 UTC; it sets the deadline to service time plus 30 minutes, not 30 minutes after the previous deadline. Return `404` for absent or expired records, `412` for a conflicting live version, and `503` if the shard or safe time source is unavailable. Cleanup has no public endpoint; workers use their own restricted identity.

## 4. Data flow

Writes set an absolute deadline. Reads and conditional mutations evaluate it at request time. A separate worker finds due versions and attempts conditional deletion. Deleting a row is a storage operation, not the event that makes it expire.

## 5. High-level design (~10–15 minutes)

Start with a stateless gateway, a key-value API, and a transactional store. The same database supports the primary-key lookup and an ordered expiry index. A small worker polls the index.

```mermaid
flowchart TD
    C[Client] --> G[Authenticated gateway]
    G --> A[Key-value API]
    A --> D[(Records and receipts)]
    W[Cleanup worker] --> D
    D --- I[Expiry index]
```

### Operation 1: Put a value

Store `Record(tenant_id, key, value, version, expires_at)` keyed by `(tenant_id, key)`. Validate payload and TTL bounds. In one transaction, check preconditions against the live state, generate a never-reused version, compute the deadline from the service's authoritative clock, and store the new row and mutation receipt. The transaction updates the expiry index automatically. Return success only after durable commit. The receipt fingerprint includes the operation, body, and version precondition so a lost response doesn't turn a retry into a new TTL.

### Operation 2: Read or extend a live record

Read the current version from the shard's strong read path. Immediately before sending the value, compare its deadline against a conservative upper bound on current time. If that bound reaches the deadline, suppress the value. No read performs a cleanup write: adding a delete to every expired-key read would let heavy read traffic turn into write pressure.

An extension is a single conditional transaction. After acquiring the key's write lock, check the old version and its deadline against trusted time, then write a fresh version and deadline. This check is the admission point for the extension; an extension admitted on time can finish committing afterward, but a request admitted after logical expiry cannot revive the old version.

### Operation 3: Clean up a due version

The worker reads bounded batches from an index ordered by `(expires_at, tenant_id, key)`. For each candidate it issues a conditional deletion equivalent to:

```sql
DELETE FROM records
WHERE tenant_id = :tenant AND key = :key
  AND version = :observed_version
  AND expires_at <= :safe_lower_bound_now;
```

The lower time bound prevents physical cleanup before the true deadline. If the worker scans version 81 and an extension commits version 82 first, the delete affects zero rows. If the delete commits first, an extension of 81 finds no live record. Multiple workers can attempt the same deletion; only the matching version can disappear.

**Interviewer:** “Why match the version if you also check the expiry?”  
**Candidate:** “An old job describes one incarnation. Comparing the version makes that explicit. The key may already contain a replacement, and I want cleanup to act only on the row it actually observed.”

## 6. Deep dives (~10–15 minutes)

### A. Maintain expiry and strong reads through failover

**Where the baseline breaks.** A cache may remember version 81 after version 82 commits. A newly elected server whose clock is behind may serve a record the old server already considered expired. Leader election alone addresses neither stale cached data nor clock uncertainty.

| Approach | Tradeoff |
|---|---|
| Serve from followers or a TTL-limited cache | Fast and available, but can return a replaced version even before the TTL runs out. |
| Depend on a scheduled delete | Simple read, but a delayed worker extends visibility. |
| Strong per-key read plus a bounded-time check | Enforces both contracts; uncertain leadership or clocks can temporarily make the API unavailable. |

**Choice.** Hash `(tenant_id, key)` to a logical shard. Replicate each shard's ordered writes across three zones and require majority commit before acknowledgment. Use a quorum-confirmed leader read or an equivalently strong database read; a former leader that cannot confirm authority stops serving. Don't add an authoritative shared value cache for this contract. Gateways may cache routing hints because a stale route is redirected or rejected, not allowed to return unverified data.

Represent trusted current time as an interval `[earliest, latest]` containing real UTC. Require interval width ≤2 s. Treat records as live only if `latest < expires_at`, and allow the background delete only if `earliest >= expires_at`. For example, at `[15:14:58.5, 15:15:00.2]`, a record expiring at 15:15 is hidden but not yet deletable. With a valid interval it can't be served late, and it can't be hidden more than two seconds early. Define the TTL from the service clock at admission and publish the resulting absolute deadline; the enforcement guarantee is relative to that timestamp. If the interval is untrustworthy, refuse time-sensitive operations and stop cleanup rather than guessing.

Check time again before sending a GET value. Keep successful expiry observations monotonic for a version across leadership changes: use a nondecreasing conservative read-time bound per shard across terms, transferred through durable metadata or fenced leadership handoff. If the new leader cannot establish a fresh bound at least as high as the previous leader could have used, pause serving until it can. Otherwise a record hidden early could briefly reappear. Never trade a smaller interval for a fabricated precision guarantee.

**Failure tests and metrics.** Force failover around a deadline while shifting server clocks inside and outside the accepted bound. Check for stale reads after acknowledged updates, early absence followed by reappearance, and any success past the deadline. Monitor time uncertainty, safe-time refusals, shard leadership churn, and GET latency. Measure degraded availability honestly rather than counting `503` as an expired record.

> **Say aloud:** “A quorum tells me which version is current. A bounded clock tells me whether that version is still live. I need both.”

### B. Drain an expiry wave without hurting user traffic

**Where the baseline breaks.** A full-table scan is proportional to all records, not due records. A single global deadline index also concentrates writes and scans around popular deadlines. When 12 million records expire together, even a correctly ordered worker can consume the database's entire write budget.

| Approach | Tradeoff |
|---|---|
| Periodic full scans | No expiry index to maintain; expensive and unpredictable at scale. |
| One delayed queue message per version | Separates scheduling, but needs durable enqueue, handles obsolete messages after renewal, and adds a second state consistency problem. |
| Shard-local transactional expiry indexes | Due work is cheap to find and replacement updates the index atomically; cleanup capacity remains tied to storage performance. |

**Choice.** Use a deadline-ordered index per shard, small deletion batches, bounded concurrency, and separate foreground and cleanup budgets. Jitter worker polls and retries, not the promised record deadline. Start with rotating tenant quotas inside each shard so one tenant's expiry wave cannot consume every cleanup slot. Workers re-query due ranges; they do not advance a durable cursor past failed older work without separately tracking it. Include headroom for skew and count batch retries against the budget.

**Size the catch-up path.** To clear the full 12M wave within 30 minutes while 10,000 newly expired records/s continue to arrive, target at least `12,000,000 / 1,800 + 10,000 ≈ 16,667 deletions/s`. If a shard is measured to sustain 1,500 cleanup deletes/s while meeting its foreground latency target, 12 evenly loaded shards provide 18,000/s, leaving little headroom. An initial test at 16 shards would provide 24,000/s under those assumptions. Validate the hottest shard and single-zone failover; shards that share infrastructure may not scale independently. If due work exceeds sustainable capacity for long enough, the cleanup SLO can slip while the read-time expiry guarantee remains intact.

**Recovery and observability.** A worker crash before delete leaves the row indexed. A crash after commit is harmless on retry. After worker downtime, resume due-index polling at a rate the storage fleet can sustain; alert on oldest due age and fraction of rows removed late. Track per-shard due backlog, delete throughput, version mismatches, compaction pressure, and foreground p95. A scheduled scan can reconcile index invariants, but it isn't the normal deletion path.

**Interviewer:** “What if the expiry queue is behind by an hour?”  
**Candidate:** “There is no queue in the primary cleanup design, but a worker backlog has the same effect: more dead rows and a missed removal objective. GET still checks the stored deadline, so no extra hour of validity is granted.”

## 7. Final design, requirements check, and follow-ups

**Closing answer:** “The service shards by key and commits each mutation with its receipt and deadline. Strong reads check that deadline against bounded time. Cleanup uses a shard-local index and deletes only the version it observed, with capacity reserved for foreground traffic. If time or leadership can't be trusted, the service fails explicitly instead of returning stale or expired data.”

| Requirement | How to verify it |
|---|---|
| 150,000 reads/s, 30,000 mutations/s and latency targets | Benchmark foreground load and an expiry wave together, including hot tenants. |
| No late successful reads and no more than 2 s early expiry | Test deadline boundaries, clock uncertainty, and leader changes, including non-reappearance. |
| Version-safe cleanup | Race a scan and conditional delete against both extension and same-key recreation. |
| p99 removal ≤30 min | Inject a 12M-record wave plus steady expiry load; measure removal lag, not just worker throughput. |
| 99.95% availability and single-zone durability | Fail a zone after acknowledgments and check strong reads, retries, and recovery time. |

### Interviewer follow-ups

**“Would a read-through cache help if one key gets 50,000 reads per second?”**  
“An ordinary cache breaks the strong read contract after replacement. I’d first coalesce concurrent reads at the shard leader while keeping their ordering guarantees. For immutable objects I could add an explicit version-addressed read API, but it would still need to enforce expiry.”

**“Can we promise to release disk space within 30 minutes too?”**  
“Not with this contract. Deleting a row may leave an older copy in a storage segment until compaction, and backups have independent retention. I’d add a separate reclamation objective and measure compaction and backup lifecycle if that becomes a requirement.”

**“Why not evenly spread the 12 million deadlines out over 30 minutes?”**  
“I can spread cleanup, not change when records stop being readable. Altering the advertised deadline to flatten infrastructure load changes client-visible behavior.”

### Common pitfalls

- Using cleanup completion as the definition of expiry.
- Renewing a record by reading it and writing it back in separate operations.
- Dropping the version check from an asynchronous deletion.
- Trusting a cache, replica, or newly elected leader without proving its read and time guarantees.
- Measuring aggregate cleanup throughput while overlooking the busiest shard or compaction pressure.
