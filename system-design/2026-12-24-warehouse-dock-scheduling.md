# Design a Warehouse Dock Appointment and Check-In System

## Interviewer prompt

> A logistics network operates 2,000 warehouses. Design a system that lets carriers reserve a dock appointment, check in when their truck arrives, and let warehouse staff assign an available door. A regional network outage must not bring a connected warehouse yard to a halt. Two trucks must never receive overlapping active assignments to the same door.

**Difficulty:** Mid-level, with senior follow-ups. The interview timings are speaking budgets. The worked examples, tradeoffs, and failure cases are study notes, not a script to recite.

## Targeted clarifying questions

**Candidate:** “Does an appointment reserve a particular door?”  
**Interviewer:** “No. It reserves capacity for one door type and one 30-minute window. Staff assign a specific door after arrival. An earlier truck can occupy a door past its scheduled window.”

**Candidate:** “Are appointment, check-in, and door assignment separate actions?”  
**Interviewer:** “Yes. Carriers book or cancel. Gate staff check trucks in; dispatchers assign and release doors. One site has one authoritative yard system.”

**Candidate:** “How should early and late arrivals work?”  
**Interviewer:** “Accept arrivals from 30 minutes before to 30 minutes after their window starts. Early trucks wait until the window starts. For a later arrival, staff can create a walk-in if the yard has room. Walk-ins don't receive guaranteed service by a particular time.”

**Candidate:** “Which outage do we need to survive?”  
**Interviewer:** “Loss of the site's wide-area network connection. Assume the site LAN, local database quorum, and staff terminals are still working. Carrier booking for that site can pause. Don't claim door assignments work if the local database also loses quorum.”

**Candidate:** “What does the scheduling traffic look like?”  
**Interviewer:** “Up to 40,000 availability reads and 2,000 booking or cancellation requests per second across the network. A popular site might see 5,000 reads per second when next week's slots open.”

*Delivery reference:* [Hello Interview’s public Delivery Framework](https://www.hellointerview.com/learn/system-design/in-a-hurry/delivery) recommends establishing the requirements and interface, tracing a working design one operation at a time, and then revisiting the important bottlenecks. The scenario and design below are original.

## 1. Requirements (~5 minutes)

### Functional requirements

1. **Reserve capacity.** An authenticated carrier can list eligible windows, book one for an authorized shipment, and cancel before check-in. Retrying a booking must not consume another slot.
2. **Check in and queue.** Gate staff record the arriving truck and link its visit to an appointment or authorized walk-in. Dispatchers can see who is waiting and who is eligible.
3. **Assign and release a door.** A dispatcher selects an eligible visit and a compatible free door. An assignment stays active until staff confirm the door is physically clear.

### Non-functional requirements

| Target | What it means |
|---|---|
| 2,000 sites; 40,000 availability reads/s and 2,000 booking/cancel requests/s peak | Partition by site and size for uneven release traffic. |
| p95 availability read < 200 ms; booking/cancel < 500 ms for reachable sites | Keep reads off the booking transaction path; one round trip to the authoritative site for mutations. |
| p95 gate and door commands < 150 ms from site terminals | Keep the control path on the site LAN. |
| Continue gate and door processing during a 60-minute WAN outage | Keep authoritative appointments, visits, door state, and site-scoped staff authorization available locally. |
| Zero overlapping active assignments per door and zero confirmed bookings beyond a window's published capacity | Enforce both invariants in the authoritative database, not with a cache or queue. |

**Consistency and availability contract.** Browse results are advisory and include their age. Booking and cancellation are serialized at the site; successful responses follow a durable commit. Check-in, assignment, and release are also serialized where they share state. During a WAN outage, the portal can show marked last-known availability for up to 15 minutes, but it cannot confirm a reservation or cancellation. Staff operations continue over the LAN if the site has quorum and valid local authorization. The system guarantees exclusive assignment records, not physical compliance by a driver; staff verify the door is clear before releasing it.

**Out of scope:** route optimization, warehouse staffing, RFID and camera integration, and automatic door-opening controls.

> **Say aloud:** “I have two kinds of scarcity: appointment capacity on a calendar and physical occupancy right now. I’ll protect them with separate invariants.”

## 2. Core entities (~2 minutes)

- **Site:** authorization and ownership boundary for booking and yard state.
- **Slot:** capacity for a door type during one appointment window.
- **Appointment:** a carrier shipment's reservation; it does not identify a door.
- **Visit:** one truck’s arrival and progression through the yard.
- **Door and Assignment:** the physical resource and the record of which visit occupies it.

A canceled appointment is not a released door. Once a visit has checked in, it follows a staff-managed yard workflow rather than the carrier cancellation endpoint.

## 3. API or system interface (~5 minutes)

Carrier identity and tenant come from the authenticated principal; the service verifies that the shipment belongs to that carrier. Staff identity and permitted site come from verified staff credentials and site roles. A site ID in a URL locates the resource; it grants no access by itself. The example uses REST; every mutation accepts an idempotency key.

```http
GET /v1/sites/bos-17/slots?date=2026-12-28&door_type=reefer
Authorization: Bearer <carrier-token>

200 OK
{"as_of":"2026-12-24T15:00:00Z","booking_available":true,
 "slots":[{"id":"s891","start":"2026-12-28T14:00:00Z","remaining":2}]}

POST /v1/sites/bos-17/appointments
Authorization: Bearer <carrier-token>
Idempotency-Key: book-shipment-482
Content-Type: application/json

{"slot_id":"s891","shipment_id":"sh482"}

201 Created
{"appointment_id":"a108","slot_id":"s891","status":"CONFIRMED"}

POST /v1/sites/bos-17/appointments/a108/cancel
Idempotency-Key: cancel-a108

200 OK
{"appointment_id":"a108","status":"CANCELED"}
```

Use `409 SLOT_FULL` for a stale availability result, `409 ALREADY_CHECKED_IN` for a cancellation that loses the race to check-in, and `503 SITE_UNREACHABLE` for an unavailable authority. A timeout after sending a mutation means the outcome is unknown; retry with the same key at the same site.

```http
POST /v1/sites/bos-17/visits
Authorization: Bearer <site-staff-token>
Idempotency-Key: gate-event-291
Content-Type: application/json

{"appointment_id":"a108","truck_ref":"truck-51"}

201 Created
{"visit_id":"v92","status":"WAITING","eligible_at":"2026-12-28T14:00:00Z"}

GET /v1/sites/bos-17/visits?status=WAITING

200 OK
{"visits":[{"id":"v92","door_type":"reefer","eligible_at":"2026-12-28T14:00:00Z"}]}

POST /v1/sites/bos-17/assignments
Idempotency-Key: dispatch-v92-door-4

{"visit_id":"v92","door_id":"d4"}

201 Created
{"assignment_id":"as7","door_id":"d4","status":"ACTIVE"}

POST /v1/sites/bos-17/assignments/as7/release
Idempotency-Key: release-as7

{"door_confirmed_clear":true}

200 OK
{"assignment_id":"as7","status":"RELEASED"}
```

A walk-in uses the same visit endpoint with a shipment reference and a staff-authorized walk-in flag. The server derives eligibility, door type, and priority from appointment or shipment metadata. A stale or busy door returns `409`; the dispatcher refreshes rather than treating that as a successful assignment.

## 4. Data flow

There's no separate processing pipeline in the baseline. The useful distinction is that browsing only reads state, while booking, check-in, assignment, and release each commit a state change. The queue shown to dispatchers is a view of waiting visits, not a separate message broker.

## 5. High-level design (~10–15 minutes)

Start with a single pilot site, a site service, and a transactional database. The carrier portal forwards commands to that site. Gate and dispatch terminals connect directly over the site LAN, including when the portal is unreachable.

```mermaid
flowchart TD
    C[Carrier] --> P[Carrier portal]
    P --> S[Site service]
    G[Gate terminal] --> S
    D[Dispatcher terminal] --> S
    S --> B[(Site database)]
```

### Operation 1: Browse, reserve, and cancel

Store `Slot(site_id, slot_id, starts_at, door_type, capacity, booked)` and `Appointment(id, slot_id, carrier_id, shipment_id, state)`. Browse reads the site's published slots. To book, verify the caller and shipment and open one transaction. Claim the idempotency key within the transaction, conditionally increment the slot's count, insert the appointment, and record the result. A uniqueness rule prevents two active appointments for the same shipment at the site, even if the carrier retries using a different key.

```sql
UPDATE slots
SET booked = booked + 1
WHERE site_id = :site AND slot_id = :slot
  AND booked < capacity AND booking_open = TRUE
RETURNING booked;
```

If no row is updated, don't confirm. If the appointment insert fails, roll back the increment. Cancellation locks the appointment, verifies it is still confirmed and not checked in, changes its state, and decrements the slot count in the same transaction. Check-in uses the same appointment lock, so cancellation cannot slip past it. Define a consistent lock ordering for any operation that takes multiple locks and retry database-detected deadlocks. A slot counts accepted appointments; door delays do not restore bookable capacity. A capacity edit cannot set capacity below the current booked count.

### Operation 2: Check in and read the waiting queue

Add `Visit(id, appointment_id, shipment_id, checked_in_at, eligible_at, door_type, state)`. Staff verify the arriving truck against the site's appointment record. In one transaction, change the appointment to `CHECKED_IN` and create a visit; a unique appointment reference prevents duplicate visits. If the site limits walk-ins to fit the yard, enforce the limit at admission in the same transaction rather than counting from a dashboard. Index waiting visits by eligibility time and check-in time. List eligible appointments in scheduled-window order, then check-in order; allow a staff override for walk-ins or blocked loads with an audit reason.

### Operation 3: Assign and release a door

Add `Door(id, door_type, operational_state)` and `Assignment(id, visit_id, door_id, assigned_at, released_at)`. In one transaction, lock the selected visit and door; verify compatibility, current eligibility, door readiness, and the absence of active assignments. Insert the assignment and move the visit from `WAITING` to `ASSIGNED`. Add unique indexes on door and visit for assignment rows with `released_at IS NULL`. Those indexes are the final guard against duplicate assignments even if two dispatchers saw the same available door.

Release names the **assignment ID**, not just the door. After staff confirm clearance, finish that assignment and mark the visit complete in one transaction. Retrying a release for an old assignment cannot clear a newer assignment. An out-of-service door is excluded even if it has no active assignment.

**Interviewer:** “The driver is still unloading at 9:00, and their appointment was 8:00. Can the next truck take the door?”

**Candidate:** “No. The next appointment means the truck can enter the eligible queue. Only confirmed physical clearance ends the active assignment. I’d surface an overdue-door alert, not auto-release the door.”

## 6. Deep dives (~10–15 minutes)

### A. Slot drops: fast browsing without overselling

**Where the baseline breaks.** A slot release can put 5,000 availability reads/s on one site database at the exact moment carriers are trying to book. Local staff still need the database for door operations. Adding replicas helps broad load, but remote requests would still depend on the site's WAN, and replica lag would still make displayed counts stale.

| Approach | Tradeoff |
|---|---|
| Read the site primary on every browse | Fresh at read time, but couples browsing to yard health; the count can still change before booking. |
| Cloud read replica of the site database | Offloads queries, but replicates more data than the portal needs and still exposes lag. |
| Publish a narrow, versioned availability view | Cheap reads and explicit lag; needs a replay and repair path. |

**Choice.** In the booking transaction, write a small outbox record: an event stored alongside the database change, so a committed update always has something to publish. A relay sends absolute availability counts with a per-slot version through a durable stream. The cloud applies only newer versions and caches site/date/type views. It calculates freshness from the latest fully applied site checkpoint, not the time of a cache hit; heartbeats distinguish a quiet site from a disconnected one. After a gap or rebuild, bootstrap from a consistent site snapshot and replay beyond its checkpoint. No event can create a confirmed appointment by itself.

**Scale estimate.** At 5,000 reads/s for one hot site, a 99% cache hit rate leaves about 50 view-store reads/s rather than 5,000 site RPCs/s. Treat 99% as a load-test assumption, not a guarantee. Coalesce simultaneous cache fills for the same key and use a brief, jittered TTL. For booking, if a hot slot holds its row lock roughly 5 ms per transaction, one row can serialize at most about 200 competing attempts/s under that assumption. A site-wide queue wouldn't fix one hot row. Bound concurrent attempts per slot and per carrier, quickly reject excess traffic with `429`, and reserve database connections for gate and dispatch traffic. Don't split one slot across independently writable counters.

**Watch:** per-slot lock waits, booking rejection reasons, cache hit rate, projection freshness, and p95 gate latency during release tests.

> **Say aloud:** “The cache answers ‘is it worth trying?’ The site transaction answers ‘did I get it?’”

### B. WAN loss: keep the yard working without two authorities

**Where the baseline breaks.** A single site server is a local failure point. Moving all writes to a cloud primary fixes that machine dependency but makes a WAN outage a yard outage. Allowing the cloud and site to write separately can confirm a canceled visit in one place and check it in at the other.

**Choice.** Give each site one authoritative database backed by three voting members on the site LAN, on separate power and network failure domains where practical. A quorum is a majority: two members must agree for a write to commit, so a single disconnected member cannot keep issuing conflicting assignments. Keep staff service instances, role data, and managed-terminal credentials local. Set and test an offline credential policy that covers the 60-minute window and explicitly accepts delayed central revocations within that window. Do not quietly extend expired credentials.

- **WAN cut:** Local users continue to check in, assign, and release; the cloud shows last-known state and refuses booking mutations. Local outbox records accumulate on disk and replay on reconnect.
- **Response lost after a booking commit:** Store the result with the idempotency key and request fingerprint. A retry returns the same result after reconnect; reusing the key with different input is rejected.
- **Local quorum lost:** Stop electronic confirmations and assignments. Escalate to the site's manual safety procedure; do not open a second writable database. Reconcile actual occupancy before restoring electronic dispatch if staff moved trucks manually.
- **Whole site lost:** Restore from backups for disaster recovery, but don't treat an asynchronous copy as a ready-to-write failover. Verify the former authority cannot write and reconcile durable records and physical occupancy before resuming.

**Tradeoff and validation.** The site hardware and operational burden are real. This design chooses live yard continuity over online booking availability during disconnection. Test a 60-minute WAN cut at peak, then reconnect and compare outbox replay against site state. Also test loss of one and two voters separately. Track local quorum health, command latency, free disk, unpublished event age, and divergence in the cloud view.

**Interviewer:** “Could we still accept appointments in the cloud and fix conflicts later?”

**Candidate:** “We could accept an explicitly unconfirmed request for later processing, but not a confirmed booking. In this design I’d return a retryable status. That keeps the word ‘confirmed’ meaningful.”

## 7. Final design, requirements check, and follow-ups

**Closing answer:** “Each site is the only writer for its capacity and door occupancy. The carrier portal reads a cached availability view and sends bookings to the site for transactional confirmation. Staff work against the same authority over the LAN. The appointment reserves a window, a visit records who is waiting, and the door stays assigned until staff confirm it is clear. A WAN cut pauses remote booking, not local yard work.”

| Requirement | Mechanism or verification |
|---|---|
| No overbooking | Atomic capacity update and appointment insert; race-test two carriers for the last slot. |
| One active assignment per door | Transaction plus unique active indexes; test simultaneous assignments and a retry of an old release. |
| 40,000 reads/s and latency goals | Cached projections and site-partitioned commands; load-test hot and cold caches, and measure reachable-site write p95. |
| Yard continuity and latency | Local service, credentials, and database quorum; verify gate and dispatch p95 while WAN is cut and one voter is down. |

### Interviewer follow-ups

**“What if the confirmation response times out, then the carrier calls another site?”**  
“An idempotency key is scoped to the original site and caller. Retrying elsewhere is a new action. If the product requires globally unique reservations per shipment, add a shipment-level authority or a cancel-then-rebook transfer workflow. Don't claim our site-local constraint gives that guarantee.”

**“How would you offer a reschedule button?”**  
“For a same-site move, lock the appointment and both slots in a stable order, reserve the destination and return the old capacity in one transaction. If the target is full, keep the original booking. Cross-site moves require a separate contract because the two sites don't share a transaction.”

**“Why not auto-assign the next truck whenever a door is released?”**  
“We can suggest the next eligible truck based on the queue. For automatic assignment, use the same transaction and database constraints. I’d keep physical clearance a staff action and avoid assuming every truck can use every door with the same nominal type.”

### Common pitfalls

- Reserving a physical door at booking time when the product reserves only capacity.
- Using a cache or a read-then-write sequence to protect the last slot.
- Expiring a door assignment because a scheduled window elapsed.
- Treating the cloud projection as a second writer during a network partition.
- Claiming the latency targets are met without testing a hot release, site failover, and reconnect together.
