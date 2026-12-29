# Design a Live Caption Distribution Service

## Interviewer prompt

**Interviewer:** Design a service that distributes live captions for concerts and other broadcasts. A caption provider publishes finalized cues, viewers see them during playback, and viewers who briefly disconnect can catch up. The biggest broadcast can have one million simultaneous viewers.

### Targeted clarifying questions

| Candidate | Assumed interviewer answer |
|---|---|
| Are we generating captions or transporting them? | Transport only. A trusted provider submits finalized text and timestamps. No speech recognition, translation, or editing. |
| Do viewers need all languages? | No. A viewer subscribes to one language at a time. Each language has its own ordering and resume cursor. |
| Does caption timing use the wall clock? | No. Cues use the same media timeline as the video. The player may be several seconds behind live. |
| What should a reconnect recover? | Replay missed cues within a 10-minute window. A viewer outside that window can reset to live. |
| Can we ever show a gap in the stream? | If a gap can be repaired, repair it before continuing. If recovery is impossible, explicitly tell the player to reset. |
| What failures matter most? | Connection churn and losing a delivery zone during the headline show. Give a clear contract for losing the writer as well. |

*Difficulty: senior. Focus: large-scale streaming fan-out, replay, and reliability. Use the timing headings as a speaking budget; the examples and failure traces are study material. The delivery sequence follows [Hello Interview’s Delivery Framework](https://www.hellointerview.com/learn/system-design/in-a-hurry/delivery): pin down scope, build a working design, then evolve it around the hardest requirements.*

## 1. Requirements (~5 minutes)

**Core functionality, in priority order**

1. A permitted provider can publish a finalized cue to a broadcast’s language track and safely retry an ambiguous request.
2. An authorized viewer can subscribe to a track, receive committed cues in sequence, and render them against the video clock.
3. A reconnecting viewer can resume from its last applied cue, or receive an explicit reset instruction if the cursor is too old.

**Quantified targets**

| Requirement | Target |
|---|---|
| Peak scale | 1 million simultaneous viewers on the hottest track; provision for 4 finalized cues/s on that track. |
| Freshness | p99 under 500 ms from durable commit to receipt by already-connected, healthy clients at peak. This excludes speech-to-text and the player’s intentional video delay. |
| Replay | Retain at least 10 minutes of committed cues; p95 under 2 s from a valid reconnect to receipt of all cues through the reconnect high-water mark, for clients up to 30 s behind, including a test burst of 100,000 such clients over 10 s. |
| Zone failure | No loss of acknowledged cues after a single-zone failure (RPO 0), and p95 affected test clients resume within 10 s after losing one delivery zone, assuming surviving network paths and capacity. |

**Consistency and availability.** Per track, successful publishes form one durable, gap-free order. Delivery is at least once across reconnects; a player applies each sequence once to its cue buffer. No global order across languages. If the writer cannot confirm a quorum, publishing returns a retryable failure rather than accepting a cue without sufficient durability. Delivery may continue through a known committed prefix; it must not invent missing cues. Full regional loss, video distribution, clip exports, and live corrections are out of scope.

> **Say aloud:** “I’ll make publishing strongly ordered per language. The delivery layer can lag or retry, but it can’t skip a sequence and pretend the viewer is caught up.”

## 2. Core entities (~2 minutes)

- **Broadcast:** The live event, with a shared video timeline and a viewer access policy.
- **Caption track:** One language stream within a broadcast; the unit of ordering, authorization, and replay.
- **Cue:** Immutable finalized text, a media-time interval, and a sequence within its track.
- **Resume cursor:** The last sequence the player applied to its buffer. The player holds it; there is no durable per-viewer delivery table.

A producer cue ID answers “is this publish a retry?” A server sequence answers “what should the viewer receive next?” The two IDs solve different problems.

## 3. API or system interface (~5 minutes)

The API derives publisher identity from the authenticated service principal and checks its grant for the track. Viewer access comes from an authenticated session and the broadcast entitlement. Neither API trusts an identity in the request body. Explicit track IDs and language names select resources, not identities.

### Publish a cue

```http
POST /v1/broadcasts/b17/tracks/en/cues
Authorization: Bearer <provider-access-token>
Content-Type: application/json

{"producer_cue_id":"c-883","start_ms":67400,"end_ms":68900,"text":"Welcome back."}
```

```http
HTTP/1.1 201 Created
Content-Type: application/json

{"seq":418,"producer_cue_id":"c-883"}
```

The same authenticated publisher, track, ID, and payload returns `200` with the original sequence. Reusing the ID with a different payload returns `409`. A transient failure may leave the outcome unknown; retry with the same ID. The retry contract lasts 24 hours from the first successful publish; the provider must not retry an older operation.

### Subscribe or resume

```http
GET /v1/broadcasts/b17/tracks/en/stream?after=417
Cookie: viewer_session=<session>
Accept: text/event-stream
```

```text
HTTP/1.1 200 OK
Content-Type: text/event-stream

id: 418
event: cue
data: {"start_ms":67400,"end_ms":68900,"text":"Welcome back."}

```

Server-Sent Events (SSE) keeps one HTTP response open for server-to-client messages. The client reconnects explicitly with its last *applied* sequence, rather than assuming a browser’s last received event was applied. The cursor and buffered cues have the same lifetime: a page reload that loses the buffer joins fresh. Without `after`, the server starts at the player’s reported media position and replays a small preroll, bounded by the replay window. The player schedules cues against its media clock and drops cues whose display interval has ended. A cursor ahead of the server’s known track head is rejected, not silently treated as live.

For an expired cursor, a successful SSE connection sends `event: reset_required` with `data: {"reason":"cursor_expired"}`, then closes. The client clears its old buffer and joins fresh at its current media position, or seeks to live if that position is outside the retained window. A reset is not a successful lossless resume.

## 4. Data flow

Accept and authorize a cue → assign sequence and durably commit → tail the committed track → replay or fan out → apply in sequence → render by media time. The sequence orders delivery; it does not tell the player when to display the text.

## 5. High-level design (~10–15 minutes)

Start with a publish API, a multi-zone transactional database, and one logical delivery process. The process tails committed cues once per active track and multiplexes them to connected viewers. This is complete for a small event; it is deliberately not sized for the headline show.

```mermaid
flowchart LR
    P[Caption provider] --> A[Publish API]
    A --> D[(Track and cue database)]
    D --> S[SSE delivery process]
    S --> V[Video players]
```

**Operation 1: Publish.** The API validates the publisher grant, cue length, and media interval. One transaction locks the track counter, checks the publisher’s idempotency record, inserts the next cue, updates the counter and inserts the retry record. Only after commit does it return `201`. A rollback leaves neither a visible cue nor a hole. There is no separate publish-to-broker call in the baseline.

| Record | Fields that matter now |
|---|---|
| Track | `track_id`, `broadcast_id`, `language`, `last_seq` |
| Cue | `(track_id, seq)` primary key, `start_ms`, `end_ms`, `text`, `committed_at`; index by track and media start for fresh joins |
| Publish retry record | Unique `(track_id, publisher_id, producer_cue_id)`, `payload_digest`, `seq`, `expires_at`; retained independently of the replay log |

**Operation 2: Join live.** The delivery process checks entitlement and captures its track high-water mark `H`, the highest contiguous committed sequence it has observed. It registers the subscriber for future events above `H` in the same local critical section. It then reads retained history at or below `H` for the player’s media position, including any cue already in progress. Find the first relevant sequence and send the contiguous range from that sequence through `H`; the player ignores intervals it no longer needs. If no retained cue is relevant, initialize the cursor at `H`. Send a start event announcing the initial cursor so the player knows what sequence to expect. Finally drain pending live events in order and switch to live delivery.

**Operation 3: Resume.** Suppose the player has applied `417` and `H` is `421`. Attach for `422+` first, then fetch `418–421` from the retained log. Drain the future-event buffer after replay. Bound that buffer and close with a retryable disconnect if it overflows. Never silently drop pending cues. Validate the replay range is complete before claiming catch-up; if retention has overtaken the cursor, send the reset. Heartbeats let the client notice a dead connection even during silence.

> **Interviewer:** Why not fetch history and then subscribe?
>
> **Candidate:** “A cue could commit between those actions and appear in neither path. I register for future events at a known sequence boundary, then fill in the past.”

## 6. Deep dives (~10–15 minutes)

### A. Fan-out: make the source do work per track, not per viewer

**Where the baseline breaks.** At 4 cues/s × 1 million viewers, we need 4 million client deliveries/s. At an assumed 350 bytes per event on the application wire, that is about 1.4 GB/s, or 11.2 Gbit/s, before transport overhead and heartbeats. The bytes to viewers are unavoidable; one process and one uplink should not carry them all.

**Options.** Polling the database per client wastes work even when nothing changes. Serving short cacheable chunks through a CDN distributes reads well but adds polling or chunking delay and complicates the 500 ms target. Hierarchical streaming fan-out keeps push latency and moves socket work near viewers, at the cost of managing long-lived connections.

**Choice.** Run regional relays that tail the committed log per active track, plus edge fleets whose nodes subscribe upstream once per track. Each node distributes to its local sockets using a shared encoded frame and bounded per-connection buffers. Route away from unhealthy or saturated edges; disconnect slow consumers and let them resume. One slow connection is never allowed to stall the whole track.

For a planning benchmark, assume an edge node passes the latency test at 20,000 sockets and 80,000 cue sends/s under a realistic TLS and reconnect mix. That implies 50 live nodes before headroom. Across three equally sized delivery zones, 30 nodes per zone leave 60 after losing one zone: capacity for 1.2 million sockets and 4.8 million sends/s at those assumed limits. This is a starting point, not proof; uneven routing or retransmission can erase the margin. Measure commit-to-edge lag, edge queue age, event receipt sampled at clients, and disconnects by cause. Measure the end-to-end p99 directly; adding component p99s does not prove it.

> **Say aloud:** “The edge scales per socket. Everything before it should scale with the number of active track subscriptions, not with the audience.”

### B. Replay: absorb reconnect storms without overloading the writer

**Where the baseline breaks.** The planned burst of 100,000 reconnects over 10 seconds is 10,000 reconnects/s. At 30 seconds behind and 4 cues/s, replay can add 1.2 million event sends/s sitewide, or about 420 MB/s at the same frame size. Combined with live traffic, 5.2 million sends/s exceeds the 4.8 million single-zone-loss estimate. Even if every request wants the same 120 cues, a naive replay path repeats the work.

**Options.** Reading from the primary for every resume is simple but couples failover to a database read storm. A full independent replay store raises capacity but adds consistency and recovery work. A recent in-memory ring at each edge, backed by shared regional history and the original durable log, keeps common resumes local while allowing a cold node to warm up.

**Choice.** Keep 60 seconds per active hot track at each edge; 60 × 4 × 350 bytes is about 84 KB of encoded cues per track, before object overhead. Fetch older ranges through regional relays that coalesce concurrent fills for the same range. Keep the database log as replay authority; any cache gap is backfilled by sequence. Repopulate it after restart before marking the hot track ready. Allocate distinct live and replay send budgets so replay cannot starve existing viewers. To budget for the combined test after zone loss, increase the starting plan to 40 nodes per zone: 80 survivors × 80,000 = 6.4 million sends/s, leaving nominal margin for the 5.2 million estimate. Confirm it with connection-handshake and burst tests; clients reconnect with jitter, and admission control returns retry hints if the tested envelope is exceeded.

Track replay age, uncovered ranges, cache hit rate, resumed versus reset sessions, and reconnect-to-catch-up latency. Count rejected or interrupted attempts against recovery targets instead of reporting latency for successes alone.

### C. Durable order: survive writer failover without making up a sequence

**Where the baseline breaks.** If a leader returns success after only a local write, a failover can lose that cue after viewers or publishers believed it existed. If two writers can both own a track, they can issue conflicting sequences.

**Options.** Independent regional writers improve local publish availability but require conflict resolution and cannot offer the agreed single order during a partition. An external sequencer with a separate cue store risks allocating a sequence without durably recording the cue. A quorum-backed transactional store keeps the counter, retry record, and cue in one commit boundary.

**Choice.** Use one leader per track shard and durable majority commit across three zones. A quorum is a majority that must agree on the commit; any two majorities overlap. Use a database whose failover protocol rejects writes from a superseded leader using a leadership term, and tail only committed entries. If the process dies after committing `418` but before replying, a retried request returns `418`. If a relay sees `420` while expecting `419`, it pauses, reads the missing range, and only then resumes. A sparse update or temporary writer outage is fine; jumping over a missing committed cue is not. Without a majority, reject new writes and keep serving the committed prefix while available. Full region loss is outside the RPO contract.

Watch quorum commit latency, leadership changes, ambiguous publish outcomes, and how long any stream is stuck waiting on a gap. Exercise failover immediately before commit, after commit but before reply, and while an edge is stitching replay to live.

## 7. Final design, requirements check, and follow-ups

**Final design.** A quorum-backed track log is authoritative for ordered, idempotent publishing. Regional relays tail that log and feed edge SSE fleets. Edges serve recent replay from memory, fall back to shared history by sequence, and boot slow or broken connections so players can resume. Clients schedule captions against video time and do not treat a transport reset as a lossless reconnect.

| Requirement | How the design addresses it |
|---|---|
| Publish, join, resume | Transactional append, authorized SSE, and cursor-based replay with explicit reset. |
| 1M viewers and 4 cues/s | Hierarchical fan-out with provisional socket and send-rate sizing; test hot-track skew. |
| p99 delivery under 500 ms | Push with no client polling; verify sampled commit-to-receipt latency under live and replay load. |
| 10-minute retention and p95 replay under 2 s | Durable history, edge rings, and regional coalescing; test the specified reconnect burst. |
| RPO 0 and p95 delivery-zone recovery under 10 s | Majority commit for durability; warm surviving edges, jittered reconnects, and load-tested reserve for recovery. |

**Interviewer:** If the video is six seconds behind, should the caption service delay delivery by six seconds?

**Candidate:** “No. Players may be at different positions. I deliver promptly, then each player displays the cue when its own video clock reaches the timestamp.”

**Interviewer:** Why not make the cursor a timestamp?

**Candidate:** “Two cues may share a timestamp, and presentation time is not delivery order. A sequence identifies the exact next cue. Media time is for fresh joins and rendering.”

**Interviewer:** Could you guarantee exactly-once delivery?

**Candidate:** “I can guarantee one committed cue per producer ID within the retry window. I can’t know that a viewer applied an event just because a socket write succeeded. I send at least once across reconnects and let the client deduplicate by sequence.”

**Interviewer:** If the cache is empty during failover, what protects the primary?

**Candidate:** “Warm hot tracks on surviving relays, coalesce missing-range reads, and rate-limit fallback. If the durable history is still there, I return a retryable response under load, not a false reset.”

**Common pitfalls**

- Broadcasting an uncommitted cue or incrementing the sequence outside the transaction.
- Treating connection receipt as application, or persisting a cursor without its associated buffer.
- Fetching replay before registering for live updates, leaving a gap at the handoff.
- Counting only sockets and forgetting replay bandwidth, TLS handshakes, and slow consumers.
- Assuming low transport latency guarantees correct caption timing. Measure delivery and playback synchronization separately.
