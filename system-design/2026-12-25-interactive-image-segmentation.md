# Design Interactive Image Segmentation for a Photo Editor

## Interviewer prompt

> Design the backend for a photo editor where a user clicks an object to select it. The system returns a pixel mask, which the user can refine with more positive or negative clicks. Preview should feel interactive, and users must be able to save a selection without silently overwriting another device's edit. Focus on inference serving and the boundary between temporary previews and saved state.

## Targeted clarifying questions

**Candidate:** “Are we uploading images as part of the click request?”  
**Interviewer:** “No. The editor already has an immutable image revision in object storage. It provides a reference, and your service checks access. Use an aspect-preserving working image of at most 1,024 pixels on its long side.”

**Candidate:** “Does every click have to run?”  
**Interviewer:** “No. The editor sends the full current click list, and a newer request can supersede an older one from the same editor tab. Preview results don't have to survive a restart.”

**Candidate:** “What must survive a restart?”  
**Interviewer:** “Explicitly saved masks. We support one saved mask per selection layer. If two devices edit that layer concurrently, report a conflict rather than silently accepting the last writer.”

**Candidate:** “Do we need video tracking or full-resolution matte extraction?”  
**Interviewer:** “Neither. One still image and one working-resolution binary mask. Users can also refine a preview manually before saving, so a saved mask need not be identical to the model output.”

**Candidate:** “What load and failure scope should I plan for?”  
**Interviewer:** “One region across three availability zones, 2,000 preview requests per second at peak before coalescing, and 100 saves per second. Keep saved selections available through a GPU outage. Full regional disaster recovery is out of scope.”

**Difficulty:** Senior. The timings are for the spoken interview; the deeper explanations are for study. The delivery sequence follows [Hello Interview’s public Delivery Framework](https://www.hellointerview.com/learn/system-design/in-a-hurry/delivery): build a working path for the core operations before optimizing its bottlenecks. The scenario and estimates are original interview assumptions.

## 1. Requirements (~5 minutes)

### Functional requirements

1. **Preview:** Given an authorized image revision and a set of foreground/background clicks, return a mask in the editor's working-image coordinate system.
2. **Refine:** Generate a new preview from the full updated click list. Replies must identify the input revision and click sequence, so a late response cannot replace a newer edit.
3. **Save and reopen:** Persist an explicit mask for a selection layer and reload it later. Prevent lost updates and make saves safe to retry.

### Quantified non-functional requirements

| Requirement | Interview target |
|---|---|
| Traffic | 2,000 preview requests/s and 100 saves/s peak in one region. |
| Interactive latency | p95 ≤120 ms with a cached image embedding; p95 ≤450 ms on a cold encode, for supported images. |
| Save/read latency | p95 ≤300 ms for supported mask sizes, independent of GPU health. |
| Availability | 99.9% monthly saved-selection read/write availability, with no loss of acknowledged saves in a single-zone failure. |
| Overload | Bound interactive queue wait to 50 ms per request across scheduling stages; return an explicit retryable error if the request can't start in time. |

Measure latency from service ingress to response, including queueing. Report timeout and rejection rates separately, so rejecting expensive requests cannot make the latency chart look healthy. A deliberately superseded preview is tracked separately from capacity rejection.

**Consistency and availability contract.** The saved layer has one authoritative version and strong reads: a GET that starts after an acknowledged save sees that version or a later committed one. Without the database write quorum, return an error instead of accepting conflicting saves. Previews are disposable and may be dropped, arrive out of order, or fail independently. An unavailable GPU must not block loading or saving a valid mask already in the editor.

> **Say aloud:** “Every click can be lost and retried. An explicit save cannot be lost or silently overwritten. Those are two different paths.”

## 2. Core entities (~2 minutes)

- **Image revision:** Immutable working image plus dimensions and a coordinate transform from the source image.
- **Preview request:** Full click list, image revision, model version, and a sequence number scoped to one editor session.
- **Image embedding:** Features computed from the whole image once and reused by the lighter click-conditioned decoder.
- **Selection layer and saved mask:** The editable layer and the versioned bytes it currently points to.

The clicks and resulting mask are different objects. If a user makes a manual correction, persist the mask they approved, not just the clicks that produced the original preview.

## 3. API or system interface (~5 minutes)

The gateway derives tenant and actor from a verified bearer token and checks permission on the exact image revision and layer. An editor-session ID scopes sequencing; it is bound to the authenticated actor and never grants access. Points use normalized working-image coordinates after orientation correction. Download links, if used, are issued only after authorization.

### Preview and refine: same operation

```http
POST /v1/image-revisions/img47-r3/mask-previews
Authorization: Bearer <editor-token>
Content-Type: application/json

{"editor_session":"ed9","seq":8,"model_version":"seg-v4",
 "points":[{"x":0.42,"y":0.61,"label":"foreground"},
           {"x":0.58,"y":0.66,"label":"background"}]}

200 OK
{"image_revision":"img47-r3","editor_session":"ed9","seq":8,
 "model_version":"seg-v4","width":1024,"height":768,
 "mask_encoding":"rle-base64","mask":"<encoded-mask>"}
```

A refinement sends sequence 9 with the *entire* desired set of points. The client displays a response only if its session, image revision, and sequence still match the tab's current state. The server may abandon superseded work. An overloaded tenant receives `429` with a retry hint; an unavailable inference pool returns `503`. Neither response clears the last good preview.

### Save and reopen

```http
PUT /v1/image-revisions/img47-r3/selection-layers/subject
Authorization: Bearer <editor-token>
If-Match: "layer-12"
Idempotency-Key: save-ed9-23
Content-Type: application/json

{"width":1024,"height":768,"mask_encoding":"rle-base64",
 "mask":"<approved-mask>"}

200 OK
ETag: "layer-13"

{"layer":"subject","version":13,"image_revision":"img47-r3"}

GET /v1/image-revisions/img47-r3/selection-layers/subject
Authorization: Bearer <editor-token>

200 OK
ETag: "layer-13"

{"version":13,"image_revision":"img47-r3","width":1024,"height":768,
 "mask_encoding":"rle-base64","mask":"<approved-mask>"}
```

The ETag identifies a saved version; `If-Match` says “apply this only if version 12 is still current.” A stale version returns `412 Precondition Failed`. Retrying the same key and body after a lost reply returns the original outcome, even if the layer has since advanced. A reused key with different input fails. Create a new layer with `If-None-Match: *`.

## 4. Data flow

On a cold preview: authorize the image revision, read and preprocess the working image, run the image encoder, run the click-conditioned decoder, and return the encoded mask. On a warm preview, reuse the encoder output. On save, validate and persist the client-approved mask without calling either model.

## 5. High-level design (~10–15 minutes)

Start with one inference worker pool and straightforward database writes. The baseline repeats the full forward pass on every click. It works end to end but won't meet the intended warm latency or GPU budget yet.

```mermaid
flowchart TD
    E[Photo editor] --> A[Authenticated API]
    A --> I[Inference workers]
    A --> S[Selection service]
    I --> O[(Working image storage)]
    S --> B[(Mask object storage)]
    S --> D[(Layer metadata DB)]
```

### Operation 1: Get the first preview

1. The API validates the token, access to `img47-r3`, model availability, and a bounded number of click points. It reads metadata such as `ImageRevision(tenant, id, object_key, width, height, transform_version)`. The client does not supply an arbitrary storage URL.
2. The worker loads the immutable working image and applies deterministic preprocessing. The encoder converts pixels to a reusable feature tensor. The decoder combines those features with the clicks, which are converted to the same coordinate space, and predicts a binary mask.
3. The service returns the mask with the request's sequence and exact dimensions. For the wire format, run-length encoding (RLE) stores lengths of consecutive runs rather than one value per pixel. If RLE would be larger, allow a packed-bit encoding with a bounded payload. A 1,024 × 1,024 binary mask needs at most 128 KiB as packed bits before transport encoding.

### Operation 2: Refine without rolling back the UI

Refinement takes the same path, but the request includes all current clicks. Suppose request 8 contains one foreground click and request 9 adds a background click. If 9 finishes first, the editor displays 9 and drops 8 when it arrives. This still works if requests land on different servers or a worker restarts. Do not persist click-by-click mutations for this contract: a worker can retry a full request independently, and dropping request 8 doesn't remove its click from request 9.

### Operation 3: Save and read without inference

The selection service validates the image revision, dimensions, decoded length, and total payload size. It writes the approved bytes to a new immutable object key, then updates `SelectionLayer(tenant, image_revision, layer_id, version, mask_object_key)` and records the idempotency outcome in one database transaction. The update succeeds only if the expected version matches. Return success after both the object is durable and the transaction commits. Use multi-zone durability for both stores. Reads go to the authoritative metadata path and fetch exactly the object named by that version.

An object left behind by a failed transaction isn't visible. A cleanup job reclaims unreferenced staging objects after a safety window longer than the maximum write attempt and excludes live upload attempts. Keep replaced objects long enough for in-flight reads; deletion isn't in the critical path.

**Interviewer:** “Why not save every preview so users can resume anywhere?”  
**Candidate:** “A preview is transient and may be superseded milliseconds later. Saving every click adds write amplification and turns implied intent into durable state. I’d keep autosave or draft history as a separate product decision.”

## 6. Deep dives (~10–15 minutes)

### A. Reuse image features without letting cache misses dominate

**Where the baseline breaks.** Assume the encoder consumes 35 ms of accelerator time per image and a decode consumes 4 ms, measured on the target hardware at a representative load. Budget at 2,000 previews/s before cancellation. Repeating both stages costs `2,000 × 0.039 = 78` accelerator-seconds per second. If 80% of previews reuse a warm embedding, the estimate drops to `400 × 0.035 + 2,000 × 0.004 = 22`. At 60% planned utilization, that is about 130 versus 37 accelerator equivalents before failover headroom. These are sizing estimates, not latency predictions; batching, transfers, eviction, and fleet imbalance need measurement.

| Option | Tradeoff |
|---|---|
| Recompute every click | Simplest to route; wastes encoder capacity on nearly identical requests. |
| Query a shared remote tensor cache every click | Flexible routing, but adds transfer time and a new hot dependency. |
| Route for locality and cache on the worker | Avoids most remote tensor transfers; creates skew and cold misses on failover. |

**Choice.** Use soft affinity to a healthy worker group by `(tenant, image_revision, model_version, preprocess_version)`. Check a small GPU-memory cache first and a bounded host-memory cache second. Cache entries are immutable; a new image or incompatible model revision gets a different key. Use one in-flight encode per key per worker group to collapse concurrent cold requests, and evict by byte footprint. Authorize before consulting the cache. Never share private tensors across tenants.

If an embedding is 2 MiB, a remote fetch on all 1,600 warm requests/s would move about 3.1 GiB/s before overhead; this is why worker-local memory is the default. Override affinity when estimated queue delay outweighs expected reuse, and cap how many fallbacks can encode the same hot image. A worker crash makes its cache cold; it does not lose the user's save.

**Watch:** cache hits by tier, bytes transferred, encode calls per unique image-version key, cold/warm p95, and GPU memory pressure. Run a cold-cache benchmark and a worker-drain test; a good average hit rate can hide a broken rollout.

> **Say aloud:** “I cache the image computation, not the user’s clicks. The cache key changes when the inputs that determine the tensor change.”

### B. Keep the latest click responsive under contention

**Where the baseline breaks.** A FIFO queue treats a click the user has already superseded as equally valuable as the newest click. Long image encodes can delay short decodes, even when average utilization looks safe. A durable queue with retries can make this worse by replaying expired clicks.

**Compare.** Pure FIFO has low overhead but poor tail latency on mixed workloads. A separate accelerator fleet for each stage isolates them but introduces tensor transfers and independent scaling problems. Start with a shared worker group, separate bounded encode and decode queues, and an execution policy that limits how many encode batches may be in flight. Give decode a reserved share while guaranteeing some encode progress so cold editors are not starved.

**Evolve the scheduler.**

1. Within a worker group, keep only the highest pending sequence for a given editor session. If an old request already dispatched, discard its result when it is no longer useful. A GPU kernel may already be running; cancellation is not assumed to interrupt it. Keep a shared encode running if a newer request still needs its output.
2. Schedule tenants fairly using estimated work, not just request count: a cold request uses substantially more compute. Use a small batching window only if measured efficiency improves and the oldest eligible request can still meet its deadline.
3. Carry an absolute deadline and a remaining 50 ms total queue-wait budget through the encode and decode stages. Stop work that cannot start or finish usefully. Apply backpressure with `429` for tenant limits and `503` for unavailable capacity. The client backs off and retries only its current sequence.
4. Keep the selection service on separate request and connection pools. Overloaded inference cannot consume all database connections or prevent a user from saving the mask already on screen.

Per-group supersession is an optimization; it may miss a request after failover or rerouting. The client-side sequence check is the correctness mechanism. If a zone fails, route to surviving groups, shed load when the budget is gone, and report the degraded experience. Size spare capacity using peak tests with one zone unavailable rather than assuming normal utilization scales through a failure.

**Watch:** per-stage queue age, superseded-before-start ratio, wasted compute after dispatch, capacity rejection by tenant, and time from the latest click to a displayed mask. A growing backlog with flat GPU utilization can mean a routing hotspot rather than insufficient fleet capacity.

**Interviewer:** “Would you put preview jobs on the same durable queue as exports?”  
**Candidate:** “No. Exports are obligations that should survive a restart. Preview is useful only before a short deadline. I’d rather drop obsolete work than recover it perfectly.”

## 7. Final design, requirements check, and follow-ups

**Closing answer:** “I separated fast, disposable previews from durable edits. The preview path reuses versioned image features and schedules the latest click within a short deadline. The client ignores out-of-order replies. The save path writes an immutable mask and atomically swaps a versioned layer pointer. That keeps saved selections independent of GPU availability and prevents two editors from silently overwriting one another.”

| Target | Mechanism and test |
|---|---|
| 2,000 previews/s; warm p95 ≤120 ms and cold p95 ≤450 ms | Measure separately with realistic click bursts, image skew, cache churn, and representative mask sizes. |
| Queue wait ≤50 ms | Verify aggregate wait across both stages under overload; count errors and superseded work separately. |
| 100 saves/s; save/read p95 ≤300 ms | Benchmark the object-plus-metadata path while inference is disabled. |
| 99.9% saved-selection availability and no single-zone loss of acknowledged saves | Run a zone failure drill and verify every acknowledged pointer resolves to the expected durable object. |
| No stale UI update or lost saved edit | Deliver replies in reverse order; race two saves with the same ETag; retry a committed save after dropping its response. |

### Interviewer follow-ups

**“Two editors start at version 12. Can both get a successful save?”**  
“Only one update can move 12 to 13. The other receives a conflict. It can reload, compare masks, and explicitly save against 13. I wouldn't silently union two masks because foreground and background changes may conflict.”

**“How do you roll out a new encoder?”**  
“Pin compatible encoder, decoder, and preprocessing versions for the editing session. Shift a small share of new sessions, measure quality and latency, and prewarm common images where authorized. Don't let a new decoder consume an old incompatible tensor. Saved masks store bytes, so reopening doesn't require the old model.”

**“If workers are mostly idle and p95 is bad, what do you look at first?”**  
“Compare queue age by worker group and split the latency into image fetch, encoding, decoding, and response serialization. A hot affinity group, slow object reads, or large masks can all raise p95 without raising average GPU utilization.”

### Common pitfalls

- Keeping mutable click state on one inference host and assuming clients will always reach it.
- Treating accelerator utilization as a substitute for end-to-end interaction latency.
- Sharing cached tensors across incompatible model versions or authorization boundaries.
- Using retries for obsolete previews or assuming cancellation stops work already running.
- Acknowledging a save before the mask is durable, or checking its version outside the atomic update.
