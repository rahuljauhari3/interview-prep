# Design a Release Artifact Registry

## Interviewer prompt

**Interviewer:** Design an internal registry for release bundles. CI publishes an immutable bundle, release operators promote a version to a channel such as `stable`, and deployment agents resolve the channel and download the bundle. A popular release can trigger thousands of simultaneous downloads. Rollback must be fast, and no agent should receive a mixture of two versions.

### Targeted clarifying questions

| Candidate | Assumed interviewer answer |
|---|---|
| Can a released version be overwritten? | No. A new build gets a new version. A channel can move forward or back to a sealed version. |
| Is a release one file or a set of files? | One bundle for this exercise. The metadata includes its size and an expected content digest. |
| Does a channel change have to be visible everywhere immediately? | No. Ordinary resolution can lag briefly. An operator needs an authoritative read and protection against overwriting another operator's change. |
| Are bundles public? | No. Agents are authenticated and can read only their authorized projects. Internal caches may share bytes within the same authorized project. |
| What does rollback mean for an agent that already started? | New resolutions should see the rollback within the freshness target. An agent already pinned to a version can finish. Canceling an in-progress deployment is outside this service. |
| How large is the launch burst? | 20,000 channel resolutions/s and 2,000 bundle download starts/s for 30 seconds. Assume 25 MB bundles at that peak. |

*Difficulty: intermediate-to-senior. Focus: immutable storage, cache freshness, and concurrency. The timings are for speaking; the failure traces and calculations are study material. This walkthrough follows [Hello Interview's Delivery Framework](https://www.hellointerview.com/learn/system-design/in-a-hurry/delivery) by building the baseline one operation at a time before tackling scale and failure modes.*

## 1. Requirements (~5 minutes)

**Core functionality**

1. CI can stage a bundle and seal it into an immutable release after the service verifies the stored bytes.
2. An operator can atomically promote or roll back one channel to a sealed release. Concurrent updates must not silently overwrite each other.
3. An authorized agent can resolve a channel once, then download and verify that exact version even if the channel changes mid-download.

**Quantified targets**

| Dimension | Target |
|---|---|
| Metadata latency | p99 under 100 ms for successful ordinary resolves at 20,000 requests/s, measured at the regional API boundary; track errors separately. |
| Download scale | Support 2,000 download starts/s for a 30-second burst of 25 MB bundles. For warm edge hits, target p95 time to first byte under 250 ms at a healthy edge. |
| Channel freshness | In healthy operation, 99% of ordinary resolves started 15 seconds or more after a promotion should see that revision or newer. Never serve an ordinary channel snapshot more than 30 seconds after its last authoritative read began. |
| Durability | Lose zero acknowledged seals or channel changes after one availability-zone failure. |

**Consistency and scope.** Operator reads and conditional writes are strongly consistent per channel. Ordinary resolves can lag within the stated limit and return the channel revision so agents can reject regressions. If the API cannot refresh an expired snapshot, it returns a retryable error rather than an unboundedly stale answer. An agent with a pinned release can still download it if authorization and the data path are available. No cross-channel atomicity, global region failover, deployment orchestration, or sealed-release garbage collection in this interview.

> **Say aloud:** “The mutable part is tiny: a channel points to a release. The expensive part is immutable: the bundle bytes. I’ll keep them on separate paths.”

## 2. Core entities (~2 minutes)

- **Project:** The authorization boundary for CI, operators, and deployment agents.
- **Upload session:** A temporary reservation and object location where CI can upload a bundle.
- **Release:** An immutable reference to verified bundle bytes.
- **Channel:** A mutable pointer to one release, with a monotonically increasing revision.
- **Deployment pin:** The release ID and expected digest saved by the agent for a single deployment attempt. It does not require a server-side session.

> **Interviewer:** Why does the channel revision increase on rollback?
>
> **Candidate:** “The version can go backward; the history of channel decisions cannot. A rollback to version 41 can be revision 88, newer than the promotion to version 42 at revision 87.”

## 3. API or system interface (~5 minutes)

The API derives project access and role from the authenticated principal and authoritative grants. A project in the URL is a resource selector, not a claim of identity. CI can stage and seal; release operators can update channels; agents can resolve and download.

### Stage and seal a release

```http
POST /v1/projects/catalog/uploads
Authorization: Bearer <ci-token>
Idempotency-Key: catalog-build-42
Content-Type: application/json

{"version":"42","bytes":25000000,"digest":"sha256:<expected-digest>"}
```

```json
{"upload_id":"up9","put_url":"https://uploads.example.test/up9","expires_in_s":900}
```

The response is `201`. CI uploads the bytes directly to the scoped, time-limited URL, then calls `POST /v1/projects/catalog/uploads/up9/seal` with its CI token. The first successful seal returns `201` with `{"release_id":"rel42","version":"42","state":"sealed"}`. A retry returns the same release. A conflicting version or idempotency-key reuse with different input is rejected. If storage cannot yet confirm the upload, the caller retries sealing the same upload.

### Promote or roll back a channel

```http
PUT /v1/projects/catalog/channels/stable
Authorization: Bearer <operator-token>
If-Match: "87"
Content-Type: application/json

{"release_id":"rel41"}
```

```http
HTTP/1.1 200 OK
ETag: "88"
Content-Type: application/json

{"channel":"stable","revision":88,"release_id":"rel41"}
```

The operator gets the authoritative revision using `GET /v1/projects/catalog/channels/stable?consistency=strong`. A mismatched `If-Match` returns `412`; the operator rereads and decides whether the change still makes sense. Rollback uses the same endpoint with an older sealed release.

### Resolve and download

```http
GET /v1/projects/catalog/channels/stable
Authorization: Bearer <agent-token>
```

```json
{"channel_revision":88,"release_id":"rel41","bytes":25000000,
 "digest":"sha256:<release-digest>","bundle_path":"/v1/projects/catalog/releases/rel41/bundle"}
```

The agent persists this pin, fetches the bundle path with its authenticated agent credential, and verifies size and digest before installing. The digest is a content fingerprint; verification tells the agent that the bytes match the release metadata. Reconnects and range retries use the same release path, never `stable`. Unauthorized callers do not receive metadata or bytes.

## 4. Data flow

CI uploads bytes directly to object storage, then seals a verified object generation. An operator points a channel at the sealed release. An agent resolves that pointer once and uses the returned immutable bundle path for the entire download.

## 5. High-level design (~10–15 minutes)

Start with one regional metadata API, one transactional database with synchronous multi-zone durability, and one regionally redundant object store. For the baseline, the authenticated bundle endpoint forwards reads to object storage. The API never stores bundle bytes in its database.

```mermaid
flowchart TB
    C[CI publisher] --> M[Registry API]
    C --> B[(Bundle store)]
    O[Release operator] --> M
    A[Deploy agent] --> M
    M --> D[(Metadata database)]
    M --> B
```

**Operation 1: Stage and seal.** Staging writes an upload row containing `project_id`, `upload_id`, `version`, `expected_size`, `expected_digest`, `object_key`, and `expires_at`. Unique constraints reserve `(project_id, version)` and scope idempotency to the caller and project. CI gets permission to upload only to that staging object. At seal time, the API verifies size and checksum against the exact immutable generation returned by storage, not a client-supplied metadata label. Assume storage can validate and expose the agreed checksum; otherwise use a verifier that reads that exact generation. Publish a release row and mark the upload sealed in one transaction. The release stores `release_id`, `project_id`, `version`, `object_key`, `object_generation`, `size`, and `digest`. Readers always request that generation. The storage retention policy protects it from deletion even if the upload URL has not expired. For the baseline, keep sealed objects and defer cross-store cleanup.

**Operation 2: Move a channel.** Store `(project_id, channel_name)`, `release_id`, and `revision`. Authorize the operator, verify that the target is a sealed release in the same project, and conditionally update the channel in a single transaction. Return success only after durable commit. If operators both read revision 87, one can create revision 88; the other's conditional update fails. No bundle is copied when the pointer changes.

**Operation 3: Resolve and download.** Authorize the agent, read the channel and joined immutable release descriptor, and return the pin. The bundle endpoint separately checks project access, looks up the release, and streams the stored generation. A channel can change between download ranges without affecting the pinned bytes. On mismatch or truncation the agent does not install; it retries the pinned version or reports failure.

> **Say aloud:** “My publish boundary is the sealed release record. Uploaded bytes may exist before then, but no channel can reference them until verification and commit are complete.”

## 6. Deep dives (~10–15 minutes)

### A. Keep bundle traffic off the metadata service

**Where the baseline breaks.** At peak, `2,000 × 25 MB = 50 GB/s`, about 400 Gbit/s of offered payload throughput if starts become full downloads and transfer capacity keeps up. Over 30 seconds that's 1.5 TB. Streaming all of it through metadata API processes ties small pointer reads to large socket and bandwidth loads.

**Compare options.** Direct object-store downloads remove the API from the byte path, but every agent still reads from the origin. An authenticated edge cache can reuse common bundles close to agents. Peer distribution lowers shared infrastructure traffic further, but adds peer trust, discovery, and operational complexity.

**Choose authenticated edge delivery.** Route the bundle endpoint to an edge tier. Check project authorization before serving a cache hit, then use `(project_id, release_id)` as the immutable cache key. The edge obtains the release descriptor on a miss and fetches the exact object generation. Coalesce concurrent fills: one upstream fetch populates the cache while other requests wait or stream safely from the same fill. For one hot release across 40 edge locations, one complete origin fill per location is roughly `40 × 25 MB = 1 GB`, versus up to 1.5 TB with no caching for that burst. That's an illustrative cold-fill estimate, not a bound: multiple releases, eviction, and failed fills increase origin work. Prewarm when practical, cap concurrent origin reads, and never admit truncated content as a complete cache entry. Downloads still verify at the agent.

Measure byte hit rate, origin bytes, concurrent fills per key, first-byte latency, and agent verification failures. Load-test both a warm launch and a cold launch with several distinct versions. A high hit rate for metadata doesn't tell you anything about bundle bandwidth.

### B. Cache pointers without making rollback invisible

**Where the baseline breaks.** Most of the 20,000 resolves/s might target one channel. Read replicas distribute work, but replica lag plus a cache timer can serve a stale pointer far longer than intended. Push-only invalidation can also fail if a gateway misses a message.

**Compare options.** A strong database read for every resolve gives straightforward semantics but keeps the hottest key on the database path. Push invalidation is fast but does not provide a freshness bound by itself. Read-through caching with expiry limits staleness and can use push updates only as an optimization.

**Choose an authoritative-refresh cache.** Cache the joined channel and release descriptor as one value. After a soft expiry of 5–10 seconds with jitter, refresh concurrently; after a hard expiry of 30 seconds, block for a fresh read or return a retryable error. Measure age from the start of the last successful authoritative read using a monotonic clock; a slow read must not get a fresh 30-second window at completion. Coalesce refreshes per key per gateway cell. With 100 cells and one refresh per hot key every 5 seconds, the steady-state budget is roughly 20 authoritative reads/s for that key rather than 20,000. Cold starts and expiration synchronization are separate load tests. Do not accept a late refresh if its revision is older than the cached one. Keep operators off this cache. Agents that have seen revision 88 must not start a new deployment from revision 87; retry or wait for the cache to catch up.

Track response age, authoritative-read latency, refresh errors, and synthetic promotion-to-visibility time across cells. Verify freshness under invalidation loss and verify hard expiry under a database partition. The tradeoff is explicit: once the freshness budget runs out, new channel resolutions can fail even though existing pinned downloads still work.

### C. Make ambiguous publishes and promotions safe

**Where the baseline breaks.** Object storage and the database do not share a transaction. A process can die after verification, after seal commit but before replying, or during a concurrent promotion. Treating these as the same case can produce dangling metadata or duplicate decisions.

**Compare options.** A distributed transaction would require both stores to participate and adds coordination across the byte and metadata paths. An asynchronous workflow works for expensive validation but still needs a well-defined publish step. An object-first publish plus an idempotent metadata transaction is enough here.

**Choose an explicit commit boundary.** Before a seal commits, an uploaded object is only staged; retries reverify or reuse the verified generation. After commit, a retry returns the same release row. A timeout on promotion is ambiguous: reread authoritative state rather than blindly writing with the latest revision. If the operator must prove its specific action committed despite later promotions, add a caller-scoped operation ID and immutable audit row in the same transaction. Replicate metadata synchronously across zones and rely on the object store's multi-zone durability before acknowledging the seal. With no write quorum, fail rather than acknowledging a decision that might disappear.

Test a crash after each boundary. Alert on verified objects with no release row, conditional-write conflicts, and sealed descriptors whose objects cannot be fetched. Retention is a correctness dependency: a metadata backup is not useful if restored descriptors point to bytes that were deleted independently.

## 7. Final design, requirements check, and follow-ups

**Final design.** CI uploads directly to object storage and seals an exact object generation in a replicated metadata database. Operators update channel pointers with conditional writes. Agents resolve a bounded-age pointer once, pin the immutable release, and download it through an authenticated edge cache.

| Requirement | How to verify it |
|---|---|
| Immutable, verified releases | Retry ambiguous seals, attempt a conflicting upload, and verify that downloads still read the original generation. |
| Fast ordinary resolves at peak | Run 20,000 resolves/s with a hot channel and measure p99 and error rate; repeat with cold cells. |
| Download burst and first-byte target | Drive 2,000 starts/s for 30 seconds; measure warm-edge first-byte latency and cold-origin load separately. |
| Fresh, safe promotion and rollback | Race operators, measure healthy revision visibility, and partition the API from the database to test expiry. |
| No acknowledged loss after a zone failure | Remove a zone immediately after seal and promotion acknowledgments, then verify both metadata and bundle bytes. |

**Interviewer:** Do you invalidate the bundle cache on rollback?

**Candidate:** “No. The same release path still refers to the same bytes. I refresh the channel pointer, and old in-flight requests continue on their pinned release.”

**Interviewer:** The operator's promotion timed out. Should the UI retry against the newest revision?

**Candidate:** “No. That could overwrite a later operator's intent. First reread authoritative state. For a definitive answer about the original attempt, look up its recorded operation ID.”

**Interviewer:** Can you deduplicate identical bundles across projects?

**Candidate:** “Possibly at the physical storage layer, but I'd keep authorization and cache identity project-scoped. A shared byte fingerprint isn't permission to fetch the other project's bundle.”

**Interviewer:** What if we need to cut off a bad release even for agents already downloading it?

**Candidate:** “That's revocation, not rollback. I'd add an explicit deny state and enforce it at the download and installation boundaries; I'd also define what happens to bytes already delivered. The current contract deliberately lets pinned downloads finish.”

**Common pitfalls**

- Downloading from a mutable channel URL for every chunk.
- Caching a channel pointer and release descriptor separately, then combining values from different revisions.
- Treating the client's declared checksum as proof that the stored bytes match.
- Invalidating immutable bundle caches when only a pointer changes.
- Claiming rollback stops in-flight deployments or that an edge cache protects origin capacity on every cold launch.
