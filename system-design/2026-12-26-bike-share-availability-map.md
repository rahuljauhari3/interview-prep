# Design a Live Bike-Share Availability Map

## Interviewer prompt

> Design a service that shows riders nearby bike-share stations, the number of bikes available to borrow, and the number of empty docks for returns. Stations send updates over unreliable networks. The map should stay useful during rush hour, but it must not present old counts as live.

## Targeted clarifying questions

**Candidate:** “Does the app reserve bikes or docks?”  
**Interviewer:** “No. It shows what the station last observed. Another rider may take the last bike before you arrive. Checkout and reservations are separate systems.”

**Candidate:** “What does a station report: a count or individual checkout events?”  
**Interviewer:** “Assume the controller can send a complete snapshot of current rentable bikes and usable empty docks every 15 seconds and after a change. Messages can be delayed, duplicated, and reordered.”

**Candidate:** “Can a station reboot and start its sequence over?”  
**Interviewer:** “Yes. The control plane can assign a new controller generation on reboot or replacement. An old controller must not be able to overwrite data from a newer one.”

**Candidate:** “What should the rider see if a station goes offline?”  
**Interviewer:** “Keep the station on the map, but mark its availability unknown once the last measurement is more than 45 seconds old. Unknown is different from zero bikes.”

**Candidate:** “How big is the network, and do we need push updates?”  
**Interviewer:** “100,000 stations across multiple cities, up to 20,000 snapshots per second and 60,000 map reads per second. Polling is fine. Cover a single-zone failure; full region loss is out of scope.”

**Difficulty:** Mid-level, with senior follow-ups. The timings are interview speaking budgets; the worked examples and failure cases are for study. The delivery sequence follows [Hello Interview’s public Delivery Framework](https://www.hellointerview.com/learn/system-design/in-a-hurry/delivery): agree on the requirements and interface, build one working operation at a time, then address the most consequential bottlenecks.

## 1. Requirements (~5 minutes)

### Functional requirements

1. **Ingest station snapshots.** Authorize controllers, validate counts, and prevent duplicates or older snapshots from rolling a station backward.
2. **Browse nearby stations.** Return the nearest stations within a bounded radius, with last-observed availability and measurement age.
3. **Inspect one station.** Return its details and distinguish live availability, stale or unknown availability, and known closure.

### Quantified non-functional requirements

| Target | Design implication |
|---|---|
| 100,000 stations, peak 20,000 snapshots/s and 60,000 map reads/s | Partition ingestion by station and avoid a database lookup per map marker. |
| p95 ≤200 ms for nearby queries returning up to 30 stations | Bound geographic work and batch live-state reads. |
| p99 ≤5 s from durable receipt to visibility for accepted, current-generation snapshots that aren't superseded | Measure processing and serving lag separately from station connectivity. |
| No counts labeled live when the measurement is more than 45 s old | Recompute freshness when serving; replay and cache refresh do not make an old measurement new. |
| 99.9% monthly read availability; no acknowledged snapshots lost to a single-zone failure while retained | Separate map serving from ingestion and replicate the durable ingestion path across zones. |

**Consistency and availability contract.** A station's materialized state only moves forward in controller generation and sequence. Map and detail reads are eventually consistent with ingestion. They need not show the same version at the same instant, and a map is not a transaction across stations. A fresh count is still an observation, not a reservation. If live state is unavailable, return station locations and explicit unknown counts; measure these degraded responses separately from full responses.

**Out of scope:** checkout, payments, route planning, individual bike tracking, and historical analytics.

> **Say aloud:** “I’ll keep station location available independently of telemetry. A stale count becomes unknown; it never becomes zero.”

## 2. Core entities (~2 minutes)

- **Station:** A public place with coordinates, name, capacity, and operating status.
- **Controller assignment:** The device authorized to report for a station and its server-issued generation.
- **Availability snapshot:** An observation of rentable bikes and usable empty docks at one measured time.
- **Station view:** The latest accepted observation for a station, paired with its version and freshness information.

Empty docks need not equal capacity minus bikes: some docks may be unusable, and not every docked bike is rentable.

## 3. API or system interface (~5 minutes)

Telemetry uses an authenticated device principal. The gateway resolves the station and active generation from the controller assignment; neither comes from a trusted body field. Riders can make public map requests. No rider ID or location history is needed.

### Report a snapshot (FR1)

```http
POST /v1/controller/snapshots
Authorization: Bearer <device-token>
Content-Type: application/json

{"sequence":184,"measured_at":"2026-12-26T13:00:10Z",
 "rentable_bikes":6,"usable_empty_docks":11}

202 Accepted
{"station_id":"st42","generation":7,"sequence":184}
```

`202` means durably accepted for processing, not already visible. The controller retries a timeout with the same observation and sequence. A retired controller is rejected after its assignment changes. Invalid counts and implausible timestamps are rejected. A durable receipt can be returned for a duplicate; the duplicate does not change the map.

### Browse nearby stations (FR2)

```http
GET /v1/stations/nearby?lat=42.3505&lon=-71.0896&radius_m=900&limit=20

200 OK
{"stations":[
 {"id":"st42","name":"Fenway East","distance_m":210,"service_status":"OPEN",
  "availability":"LIVE","rentable_bikes":6,"usable_empty_docks":11,
  "measured_at":"2026-12-26T13:00:10Z"},
 {"id":"st51","name":"Park Gate","distance_m":380,"service_status":"OPEN",
  "availability":"UNKNOWN","rentable_bikes":null,"usable_empty_docks":null,
  "measured_at":"2026-12-26T12:58:20Z"}
]}
```

Cap the radius at 2 km and the result at 30 stations. Sort by distance and break ties by station ID. An open station can legitimately have zero bikes; an unknown station has no trusted current count.

### Inspect a station (FR3)

```http
GET /v1/stations/st42

200 OK
{"id":"st42","name":"Fenway East","capacity":20,"service_status":"OPEN",
 "availability":"LIVE","rentable_bikes":6,"usable_empty_docks":11,
 "measured_at":"2026-12-26T13:00:10Z"}
```

A known closed station returns `service_status: CLOSED` and no borrow or return counts. Clients use `measured_at` to age the result on screen while waiting for the next poll.

## 4. Data flow

A controller samples the station, the API verifies and records the snapshot, and the serving path combines the latest acceptable count with geographic metadata. The clock starts at measurement, not when a message is received or read from a cache.

## 5. High-level design (~10–15 minutes)

Start with one city, stateless services, and a transactional database with a spatial index. The database is enough to prove the operations before we introduce a log and caches.

```mermaid
flowchart TD
    C[Station controller] --> I[Ingest API]
    R[Rider app] --> Q[Query API]
    I --> D[(Station database)]
    Q --> D
```

### Operation 1: Accept a controller observation

Store `Station(id, point, capacity, service_status, active_generation)` and `StationView(station_id, generation, sequence, measured_at, rentable_bikes, usable_empty_docks)`. When a controller enrolls, authenticate it and assign a monotonically increasing generation for its station. On rotation, update `active_generation` in the station record; the previous generation's view is treated as unknown until the new controller reports.

For each snapshot, validate the device binding and count ranges. In a transaction, check the active generation and only replace the view if its version is older than the reported version. Return `202` after the transaction commits. Repeated sequence 184 is a no-op; sequence 183 arriving after 184 is also a no-op. If identical version identifiers carry different payloads, keep the first accepted value and flag a controller fault. Do not order by a device's wall-clock timestamp.

### Operation 2: Browse nearby stations

Use the spatial index to find candidate stations within the requested radius, then compute actual distances, sort, and limit. Join only those station IDs to their availability rows. For every row, compare the version's generation to the active generation and check the age of the underlying measurement. Lookups return metadata even if their availability rows are missing. Don't split the longitude and latitude predicates into an unrestricted scan of all stations.

### Operation 3: Inspect one station

Fetch metadata and the current view by station ID; apply the same rules as the map. A closed station suppresses availability. A stale, missing, or superseded-generation observation returns unknown. Keep one shared freshness function so the details page doesn't accidentally use a more permissive rule.

**Interviewer:** “A controller sends a count of six, and I arrive two minutes later. Do I have a bike?”  
**Candidate:** “No guarantee. Even six measured five seconds ago is only an observation. The map can tell you how old the data is; only the checkout system decides what you can borrow.”

## 6. Deep dives (~10–15 minutes)

### A. Absorb reconnect bursts without letting a replay rewrite the present

**Where the baseline breaks.** At normal cadence, `100,000 / 15 ≈ 6,667 snapshots/s` before change-triggered updates. Peak is 20,000/s. If a group of stations reconnects at once, synchronous database writes compete with the map's read workload. A reconnect should make current counts visible quickly, not spend all its time replaying old observations.

| Approach | Tradeoff |
|---|---|
| Synchronous writes to the serving database | Simple and immediately visible; ingest bursts can degrade reads. |
| In-memory buffering | Cheap to coalesce, but an acknowledged observation can disappear with the process. |
| Replicated log plus a materialized latest-state table | Absorbs bursts and supports replay; introduces lag and requires conditional application. |

**Choice.** Append validated snapshots to a replicated, partitioned log keyed by station. Acknowledge only after durable replication across zones. Processors update a sharded latest-state store, with one row per station, and checkpoint the log only after the conditional update succeeds or the event is definitely obsolete. At-least-once replay is safe because the version comparison runs in the state store, not only in worker memory.

Keep the authoritative controller generation and the latest view on the same station shard, so the conditional write checks both as one operation. For example, if generation 7, sequence 184 is queued when the controller is replaced by generation 8, the processor must discard that record even if it was valid at ingestion. Snapshot 8:1 beats 7:184, but 7:185 cannot bring generation 7 back. Worker arrival order isn't an authority.

Tell reconnecting devices to send a freshly sampled full snapshot first. For the map, old backlog isn't necessary because each snapshot contains the whole state. Batch and coalesce queued updates for a station when safe, keeping the highest usable version; preserve the checkpoint boundary and do not silently discard a newer record if applying it failed.

**Freshness is separate from ordering.** Sequence answers “which sample wins?” Measurement time answers “is it still useful?” Require a synchronized controller clock within an assumed two-second error bound, reject implausible future timestamps, and add that error bound when calculating maximum possible age. Controllers with untrusted time get unknown until resynchronized. Never substitute the arrival time for a delayed measurement.

**Failure and recovery.** A processor crash after writing but before checkpointing replays a no-op. A zonal broker failure uses the surviving replicas; if durable append is unavailable, return a retryable error rather than acknowledging. If lag builds, prioritize draining partitions with recent traffic and keep age-based unknowns visible. Track append failures, oldest unread record age, receipt-to-visibility p99, sequence regressions, and unknown rate by city.

> **Say aloud:** “I use a durable log for delivery, a conditional row update for ordering, and the observation timestamp for freshness. Those three jobs are different.”

### B. Serve the morning map rush without making the cache authoritative

**Where the baseline breaks.** At 60,000 map reads/s, assume 20 returned stations on average. Naïve per-marker fetches imply `60,000 × 20 = 1.2 million` station lookups/s before retries. Batching cuts RPCs, but not the number of records read. We also expect many riders to query the same downtown blocks with slightly different latitude and longitude.

| Approach | Tradeoff |
|---|---|
| Cache whole responses by exact coordinates | Simple, but small coordinate changes fragment the cache; cached live flags can age incorrectly. |
| Cache complete map snapshots by city | Good reuse for hot cities, but high refresh and transfer cost for small queries. |
| Cache static geographic cells and short-lived batches of station state | Shares work across nearby riders while allowing accurate distance sorting and freshness checks. |

**Choice.** Index station IDs and coordinates by geographic cells. Find cells that intersect the search circle, fetch their catalog entries, then do exact distance filtering and sorting. In dense areas, use smaller cells and cap query work. An administrative move or closure updates the catalog; closure and generation used for live eligibility come from the latest-state shard's serving record, not solely from the longer-lived geographic cache.

Fetch the selected IDs in parallel batch reads grouped by shard. Regional query instances cache the compact serving record per station for up to two seconds; use read coalescing for shared misses. Recompute freshness from the measurement on every response, even on cache hits. Return an older cached version only within that TTL, and suppress known older generations when a new generation or closure is observed. A cache can lag a just-issued closure by that TTL; the map never authorizes checkout. Don't let a delayed batch refill overwrite a higher version already cached: version the complete serving record, including administrative changes.

If local caches hit for 95% of station IDs in the workload estimate, backend work drops from 1.2 million to roughly 60,000 station-record reads/s. This is a hypothesis to validate with geographic traffic skew and cache churn, not a capacity guarantee. With a five-second visibility target, budget roughly three seconds for ingest-to-materialization and up to two seconds for cache residence; measure the combined percentile instead of adding independently measured p99s. When live-state reads time out or freshness cannot be established, return the station locations with unknown counts and a degraded response indicator.

**Watch:** map latency by city, cells and candidates per query, backend reads per map request, cache hit rate, and the fraction of stations or responses degraded to unknown. Test a cold cache at rush-hour load and simulate a state-store outage: a fast map full of unknowns is degraded, not proof that the service is healthy.

**Interviewer:** “Why not push a count every time a bike is returned?”  
**Candidate:** “Polling meets this contract. Push would add connection and fan-out costs without changing the fact that a displayed count is an observation. If we later need live station screens, I'd reuse the versioned stream and send coalesced updates to subscribers.”

## 7. Final design, requirements check, and follow-ups

**Closing answer:** “Stations send full versioned snapshots to a replicated log. Workers apply only newer snapshots from the active controller to a sharded latest-state store. The map reuses cached geographic candidates, batch-reads the selected stations, and derives freshness at response time. If telemetry stops, the station stays visible but its counts become unknown.”

| Requirement | Verification |
|---|---|
| Sustained scale and p95 map latency | Replay 20,000 snapshots/s and 60,000 map reads/s concurrently with realistic city skew. |
| Five-second visibility | Send synthetic known snapshots and measure durable receipt to appearance through the normal cached read path. |
| No false live labels | Freeze a controller, replay old snapshots, and verify that the same measurement expires in API and client. |
| Read availability and single-zone durability | Lose one zone under load; check acknowledged records and report full versus degraded read rates. |
| No version rollback | Interleave duplicates, out-of-order updates, and controller replacement; compare every materialized version. |

### Follow-up questions

**“How do you handle more bikes than capacity in one report?”**  
“Reject invalid counts and retain the prior measurement only until it expires. Track recurring validation failures by controller; don't clamp the value and report it as observed truth. Version configuration if a real capacity change can race a report.”

**“Two app polls hit different cache instances and the second returns an older count. Is that allowed?”**  
“Yes, within the eventual-consistency contract. If non-regression matters for the UI, return the version and let the client reject older observations for the same station. Still age the previously displayed observation to unknown on time.”

**“A popular station is always shown with zero available bikes. How do you diagnose it?”**  
“First distinguish a fresh zero from unknown. Then compare raw controller reports, generation, and sequence with the materialized row and public read path. That separates a real shortage from a sensor, ingest, or cache problem.”

### Common pitfalls

- Treating unknown, closed, and zero bikes as the same state.
- Sorting by device timestamps instead of controller generation and sequence.
- Adding or subtracting deltas when the feed reports absolute counts.
- Refreshing freshness when a cache entry reloads or a delayed message arrives.
- Assuming cached availability authorizes a checkout or guarantees a bike on arrival.
