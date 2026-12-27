# Design an Anonymous Peer Review System for Large Courses

## Interviewer prompt

> Design a platform where students submit short essays, anonymously review three classmates' essays, and receive feedback after the review deadline. A large course may have 100,000 submissions. Students should never see an incomplete assignment round, review their own essay, or receive another student's private feedback.

## Targeted clarifying questions

**Candidate:** “Can students revise an essay after reviews are assigned?”  
**Interviewer:** “No. They may replace it before the submission deadline. The last accepted revision is frozen for the round.”

**Candidate:** “Who can review, and who must receive reviews?”  
**Interviewer:** “Use the same eligible pool for both. An enrolled student with a valid frozen submission gets three distinct review tasks and has three tasks assigned to their essay. With fewer than four eligible students, flag the round for instructor handling. Don't promise all three reviewers will actually submit.”

**Candidate:** “What does anonymous mean here?”  
**Interviewer:** “Students must not see platform account identities on either side. Instructors with the right course role can audit them. Essays are plain text; warn students not to include their names. We aren't solving anonymity against collusion or self-identifying text.”

**Candidate:** “Can feedback be released piecemeal?”  
**Interviewer:** “No. Release submitted feedback together after the review deadline. An essay can receive zero to three completed reviews. Draft feedback isn't released.”

**Candidate:** “What outage and deadline behavior matter?”  
**Interviewer:** “One region across three availability zones. No loss of acknowledged work during a single-zone failure. After a timeout, students must be able to find out whether their request was accepted. Don't use the browser's clock to decide deadlines.”

**Difficulty:** Mid-level, with senior follow-ups. Section timings are speaking budgets, not reading limits. The structure follows [Hello Interview’s public Delivery Framework](https://www.hellointerview.com/learn/system-design/in-a-hurry/delivery): agree on the core requirements, trace a complete design operation by operation, then address bottlenecks. The scenario and estimates are original interview assumptions.

## 1. Requirements (~5 minutes)

### Functional requirements

1. **Submit and revise.** An enrolled student submits an essay and can replace it until the submission deadline. A retry must not create a second accepted revision.
2. **Assign and collect reviews.** Freeze eligible submissions, publish three distinct anonymous tasks per eligible student, and accept final feedback until the review deadline.
3. **Release feedback.** After the review deadline, authors can read only the finalized feedback on their own submissions. Instructors can audit and see incompleteness.

### Quantified non-functional requirements

| Requirement | Interview target |
|---|---|
| Scope and peak | Up to 100,000 eligible students per round; 4,000 submission/review writes per second across courses, with up to 800/s on one round. |
| User latency | p95 ≤300 ms for saves and task/feedback reads at the stated peak, with essays ≤32 KiB and reviews ≤8 KiB. |
| Assignment readiness | p99 ≤5 minutes from submission deadline to an atomically visible round. |
| Feedback release | p99 ≤60 seconds from review deadline to readable feedback; zero author visibility before release. |
| Durability and availability | 99.9% monthly API availability and no loss of acknowledged saves in a single-zone failure. |

**Consistency and availability contract.** The authoritative database decides whether a write is on time after acquiring its phase guard and before committing. Closing the phase waits for already-admitted transactions to commit or abort; a timely but uncommitted write is not promised success. Reads requiring immediate knowledge of a save or phase change use the authoritative path. No write quorum means a retryable failure, not an acceptance receipt. A lagging matcher leaves the round visibly unready; it never exposes partial tasks.

**Out of scope:** grading, attachments, rich-text rendering, appeals, peer selection preferences, and reassignment after publication.

> **Say aloud:** “The deadline is a write boundary; the publish operation is a visibility boundary. I’ll design and test both separately.”

## 2. Core entities (~2 minutes)

- **Round:** A course activity with submission and review deadlines, lifecycle state, and the active assignment version.
- **Submission revision:** An immutable version of one student's essay and its acceptance receipt.
- **Frozen roster:** The mapping from eligible students to the submission revisions they will review.
- **Review task:** One reviewer-to-essay assignment, identified by an opaque ID.
- **Final review:** The submitted feedback for one task.

Course membership comes from the learning platform. The internal records retain IDs for authorization and instructor audit; student-facing representations don't include them.

## 3. API or system interface (~5 minutes)

The gateway validates a bearer token and derives actor and course enrollment or instructor role from trusted identity and membership records. Route IDs are resource selectors, not permissions. Mutations use a key scoped to actor, round, and operation. Bind the key to the request payload and precondition, persist the outcome with the mutation, and reject reuse with different input.

### Submit or revise (FR1)

```http
PUT /v1/rounds/r17/submissions/me
Authorization: Bearer <student-token>
If-Match: "rev-2"
Idempotency-Key: submission-save-03
Content-Type: application/json

{"essay":"Here is the revised argument..."}

200 OK
ETag: "rev-3"
{"revision":3,"state":"ACCEPTED"}
```

Use `If-None-Match: *` for the first revision. A stale precondition gets `412`; a closed deadline gets `409 DEADLINE_PASSED`. A retry with the original key returns its committed receipt even after closure, subject to current authorization. `GET /v1/rounds/r17/submissions/me` returns the student's current revision, ETag, and phase.

### Fetch tasks and submit feedback (FR2)

```http
GET /v1/rounds/r17/review-tasks/me
Authorization: Bearer <student-token>

200 OK
{"state":"REVIEW_OPEN","tasks":[
  {"id":"t81","essay_alias":"Essay A","essay_url":"/v1/review-tasks/t81/essay"},
  {"id":"t82","essay_alias":"Essay B","essay_url":"/v1/review-tasks/t82/essay"},
  {"id":"t83","essay_alias":"Essay C","essay_url":"/v1/review-tasks/t83/essay"}]}

PUT /v1/review-tasks/t81/final-review
Authorization: Bearer <student-token>
Idempotency-Key: review-t81-first
Content-Type: application/json

{"feedback":"The evidence is clear, but the conclusion needs a counterexample."}

201 Created
{"task_id":"t81","state":"SUBMITTED"}
```

Before publication the task list returns `ASSIGNING` with no tasks. The essay endpoint checks task ownership and the active assignment version; knowing the task ID isn't enough. Final reviews are submitted once per task; drafts, if any, are local to the student app. A repeat with a different key cannot create a second final review.

### Read released feedback (FR3)

```http
GET /v1/rounds/r17/feedback/me
Authorization: Bearer <student-token>

200 OK
{"state":"RELEASED","completed_reviews":2,"assigned_reviews":3,
 "feedback":[{"text":"Explain the comparison group."},
             {"text":"The last paragraph is persuasive."}]}
```

Before release, return `NOT_RELEASED` without texts or a running count. After release, an empty list means nobody submitted feedback; it isn't an error.

## 4. Data flow

Students submit revisions. A deadline job closes submissions and freezes the eligible student-to-revision mapping. A matcher builds review tasks against that mapping, validates all pairings, and publishes one assignment version. Students finalize their reviews. A second deadline job closes reviews and opens the author's feedback view.

## 5. High-level design (~10–15 minutes)

Start with one API, a worker, and a transactional database. Use a database job table for the initial design; a separate broker isn't required to explain correctness.

```mermaid
flowchart TD
    S[Student app] --> A[Course API]
    I[Instructor app] --> A
    A --> D[(Transactional database)]
    W[Deadline and matching worker] --> D
```

### Operation 1: Write an essay revision

Store `Round(id, submission_deadline, review_deadline, phase, active_plan_id)`, `SubmissionHead(round_id, student_id, revision_id)`, and `SubmissionRevision(id, essay_text, accepted_at)`. Keep plain text in the database initially: the payload is bounded and committing it with its receipt avoids a second durability dependency.

The API verifies enrollment, checks for a completed idempotency record, and opens a short transaction. It acquires a shared phase guard (a lock compatible with other saves but not with closing the phase), checks the deadline against the database's current wall clock after waiting for relevant locks, and compares the expected revision. It inserts the revision and advances the head with the receipt in the same commit. A timeout after commit is distinguishable from failure by retrying the same key or fetching the latest state.

The deadline worker takes the corresponding exclusive guard after the cutoff. That waits for accepted in-flight transactions and blocks publication of the cutoff while they are still unresolved. A queued save cannot use the transaction's start time to sneak through after the deadline. Keep these transactions short and bound how long an abandoned writer can hold a lock.

### Operation 2: Freeze, match, and collect

The worker closes submissions, then records one immutable roster of eligible student IDs and current revision IDs. For the baseline assume enrollment eligibility is fixed for the assignment before the submission phase opens. Store `Plan(id, round_id, roster_id, seed, status)` and `Task(plan_id, reviewer_id, author_id, revision_id, task_id)`.

Shuffle one list of eligible students. Student at position `i` reviews the essays at positions `(i+1) mod N`, `(i+2) mod N`, and `(i+3) mod N`. For `N ≥ 4`, those positions are distinct and never `i`; each essay also has exactly three incoming reviewers. For example, in the shuffled order A, B, C, D, E, A reviews B/C/D and E reviews A/B/C. This balances assignments without solving an all-pairs matching problem.

Write tasks to a draft plan. Only after validation does a short transaction set `active_plan_id` and open reviews. Task list and essay lookups always require that pointer and the reviewer identity. When a student finalizes feedback, use the same phase-guard pattern against the review deadline. Insert `FinalReview(task_id, text, accepted_at)` and the receipt in one transaction, with a unique row per task.

### Operation 3: Release feedback

After the review deadline, the worker takes the exclusive review guard and advances the round to `RELEASED`. All admitted final reviews have now committed or aborted. An author read verifies the phase, uses the authenticated student's own author ID, and joins the active plan's tasks to their finalized reviews. A task without a final review contributes no text. The student response omits reviewer IDs, internal timestamps, and task IDs. Release is a small phase update; it doesn't require rewriting every essay or review.

**Interviewer:** “Why not schedule one release job per student?”  
**Candidate:** “Release is one rule for the round. The data is already durable; changing the phase opens it to authorized readers at once. If we add notifications, those can fan out separately and don't control visibility.”

## 6. Deep dives (~10–15 minutes)

### A. Build a complete round despite worker failures

**Where the baseline breaks.** At 100,000 students, there are `100,000 × 3 = 300,000` tasks. One transaction for the full assignment would make recovery expensive and cause unnecessary lock and replication pressure. Independent random draws can avoid self-reviews but leave some essays with many tasks and others with few.

| Approach | Tradeoff |
|---|---|
| Independently choose three peers per reviewer | Simple, but incoming review counts are not balanced. |
| Full constrained graph matching | Supports complex exclusions, but unnecessary work for the current rule set. |
| Seeded shuffle, modular assignment, staged writes | Linear work after building the roster and balanced by construction; does not enforce arbitrary exclusion constraints. |

**Choice.** Persist the roster, algorithm version, and seed so a retry regenerates the same plan. Write chunks using stable plan-scoped keys. A durable job record tracks stage completion; workers use expiring claims and conditional completion to prevent a stale claimant from announcing success. A crashed existing chunk can be retried safely because the same keys and inputs generate the same rows. Only the job's current plan can move the round's active pointer from unset to published.

For sizing, assume a measured effective write rate of 500 task rows/s per independent worker, including indexing and replication, with no shared bottleneck before 2,000 rows/s. One worker takes about `300,000 / 500 = 600 s` just to write tasks; four take about 150 s. Start with four bounded writers in the largest round, leaving roughly 150 seconds for roster building, validation, and retry within the five-minute objective. Benchmark on the actual shared database; worker count doesn't imply linear speedup.

Validate expected total, three distinct outgoing and three incoming tasks per member, no self-edge, and that task revisions belong to the frozen roster. Make drafts readable only to workers and authorized operators. If a worker dies after validation but before publishing, another rechecks and retries the same conditional publish. If it dies after publish, a retry sees the active pointer and stops.

**Watch:** time from deadline to frozen roster and publication, rows written per second, expired claims, and plans failing invariants. Inject a crash during the last chunk and immediately after the publish commit.

> **Say aloud:** “Workers can commit partial writes. Students can only read a complete plan. The active pointer is the difference.”

### B. Handle deadline bursts without weakening privacy or the cutoff

**Where the baseline breaks.** All active students can send work just before a deadline, then refresh simultaneously. A single connection pool or phase-lock row may become hot. A cache of feedback pages can accidentally return another student's text or expose a response through an inconsistent release view.

**Compare.** Accepting submissions directly into an asynchronous queue decouples load, but then we need a new contract for pre-deadline durable receipt, draining, ordering, and conflicts. A timestamp-only check scales but doesn't make the freeze wait for in-flight writes. Keep synchronous durable acceptance and tune the short transactional path first.

**Choice.** Partition by round across multi-zone database shards. Use separate pools for writes, reads, and background matching so 300,000 task inserts cannot starve deadline saves. Set per-round concurrency and cap payloads; reject excess load quickly with a retryable response instead of silently accepting late work. If benchmarks show sustained contention on the single phase guard, use a fixed set of guard rows on the same shard. Each writer takes the guard for its student's bucket; the phase closer takes all guards in a fixed order in one transaction, after the deadline. Index hot paths by `(round, plan, reviewer)` and `(round, plan, author)`. Read task and feedback visibility from committed phase and plan state.

Cache only non-sensitive metadata, such as immutable rubric text, unless a measured read bottleneck justifies more. Serve private essays and released reviews with private no-store responses and recheck authorization on every request. Use opaque task IDs to avoid revealing the underlying student ID, but don't confuse opacity with access control. An authorized audit view is a separate endpoint and should log access without logging essay bodies.

**Failure and recovery.** A stale worker can't release the wrong round because phase transitions are conditional on the expected state and database time. During failover, clients retry using the same key; the new primary uses the committed receipt or reruns validation if none exists. Without a write quorum, stop accepting writes. If an outage requires a deadline extension, make it an explicit audited instructor action rather than retroactively treating failures as successes.

**Watch:** save p95 and rejection rates just before cutoff, phase lock waits, database replication lag, review-release lag, and unauthorized access denials. Load-test saves, task generation for another course, and a feedback release together; also test that an author cannot access pre-release feedback even by guessing a resource ID.

## 7. Final design, requirements check, and follow-ups

**Closing answer:** “I freeze accepted essay revisions at the database-enforced cutoff. A retryable matcher generates balanced assignments from that frozen roster and publishes them with one atomic pointer. Final reviews commit separately under a second deadline guard. At release, authors read only feedback for their own essay; instructor audit remains a separate permission.”

| Requirement | How to verify it |
|---|---|
| 4,000 writes/s overall, 800/s on one round, p95 ≤300 ms | Load-test simultaneous deadline bursts and task reads; check successful latency and shed load separately. |
| Three balanced tasks and ≤5-minute publication | Generate 300,000 tasks, kill workers mid-round, and verify counts and publication time via the student API. |
| No pre-release feedback and ≤60-second release | Race final review writes against closure and verify before/after responses for the correct and wrong author. |
| Durable receipts and 99.9% availability | Fail one zone after acknowledgments; replay keys and verify every acknowledged revision or final review remains readable. |

### Interviewer follow-ups

**“Can two students review each other?”**  
“The base contract permits it; for a small roster it can be unavoidable. If you prohibit reciprocal pairs, tell me the minimum pool and other constraints first. A cyclic assignment with forward offsets 1–3 avoids reciprocity for seven or more students, but team or conflict exclusions would require different matching rules and a defined infeasibility response.”

**“One reviewer never submits. Does the author wait indefinitely?”**  
“No. The deadline releases whatever was actually submitted. Display two of three, for example, and give instructors a coverage report. Reassignment is a distinct policy with fairness and timing implications.”

**“The student clicked Submit before the deadline, but the server received it after. Is it accepted?”**  
“No. We don't trust browser time. An on-time acceptance is a database-side decision. The UI should show a server-based countdown and a durable receipt; if a receipt is missing, retry the same request key to resolve the outcome.”

**“What if the matcher finishes so late that students lose review time?”**  
“Show `ASSIGNING` and alert instructors. Don't silently change published dates. If the product guarantees a minimum review window, make that explicit and set the review deadline from actual publication under a configured policy.”

### Common pitfalls

- Confusing three assigned reviews with three completed reviews.
- Recomputing a roster from mutable submissions during retry.
- Exposing staged tasks before validating the whole plan.
- Checking deadlines using client timestamps or an old transaction start time.
- Relying on random IDs alone for access control.
- Using a shared response cache for private feedback.
