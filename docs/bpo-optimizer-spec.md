# BPO Optimizer — Product Spec
**Status:** Draft v1  
**Author:** Research-driven, compiled from Mixpanel + email intelligence  
**Last updated:** 2026-05-24

---

## 1. Problem Statement

Dono's BPO operations are run by ~21 active verifiers from Swajay Solutions performing title examination work. Today, performance visibility is entirely manual:

- **Madhu (Sr. Team Lead)** sends a hand-crafted Excel KPI report every 3–4 days to Paul and Dave
- Errors surface only after client complaints, triggering reactive RCA submissions
- PIPs are decided weeks after the performance decline began
- Volume swings 4–5× week over week with no capacity forecast
- Work assignment is informal — no dynamic routing based on queue depth or verifier availability

**Goal:** Replace the manual KPI loop with a live operations tool that (a) tracks individual verifier performance with fidelity, (b) powers dynamic work assignment, and (c) optimizes shift coverage against actual demand.

---

## 2. Who Are the Verifiers

### Full Roster (30 days active, from Mixpanel)

| Verifier | Primary Phase | Name Searches | Records Added | Records Updated | Multi-Update |
|---|---|---|---|---|---|
| umesh.t | 1+2 | 457 | 7,147 | 1 | 44 |
| madhusudhan.n *(TL)* | All | 502 | 2,495 | 154 | 157 |
| shivur | 2 | 114 | 2,828 | 27 | 342 |
| darshan.g | 2 | 0 | 1,530 | 67 | 73 |
| prasanakumar.s | 1+2+3 | 192 | 406 | 261 | 296 |
| naveenkumar.b | 2 | 0 | 908 | 62 | 64 |
| sidram.t | 2+3 | 19 | 477 | 208 | 433 |
| pooja.r | 3 | 0 | 0 | 504 | 509 |
| raminar | 3 | 0 | 0 | 0 | 657 |
| kaviyarasan.s | 3 | 0 | 0 | 400 | 405 |
| priya.k | 3 | 0 | 0 | 424 | 430 |
| harishp | 3 | 0 | 0 | 417 | 427 |
| vidyashree | 3 | 0 | 0 | 0 | 441 |
| guruputra | 3 | 0 | 0 | 290 | 308 |
| nagabhushanas | 3 | 2 | 16 | 0 | 415 |
| sudarshank | 2+3 | 32 | 73 | 258 | 541 |
| devendra.s | 3 | 0 | 0 | 281 | 376 |
| jayashri.h | 3 | 0 | 0 | 280 | 293 |
| basavaprasad | 2+3 | 43 | 185 | 152 | 337 |
| channamma.b | 3 | 0 | 0 | 0 | 211 |
| hasiyak | 1+3 | 12 | 66 | 0 | 382 |

> **Note:** Two verifiers (Chittibabu, Usha) were placed on PIP in February but do not appear in Mixpanel. Likely offboarded or using a different login — needs reconciliation.  
> **Note:** `sidram.T` vs `sidram.t` is a duplicate identity in Mixpanel. Needs deduplication.

---

## 3. The Work Model

Title examination on an order follows **3 sequential phases**, often done by different verifiers:

```
Order enters VERIFY status
        │
        ▼
  ┌─────────────┐
  │  PHASE 1    │  Name Search Added
  │  (junior)   │  → Add name variations to search
  └──────┬──────┘  Triggers platform investigation
         │
   [Platform runs automated investigation → Order Investigation Completed]
         │
         ▼
  ┌─────────────┐
  │  PHASE 2    │  Record Added
  │  (senior)   │  → Add title records found in investigation
  └──────┬──────┘  (deeds, mortgages, judgments, liens, etc.)
         │
         ▼
  ┌─────────────┐
  │  PHASE 3    │  Record Updated / Multiple Records Updated
  │  (reviewer) │  → Classify each record: relevant / not_relevant
  └──────┬──────┘       / related / supporting
         │
         ▼
  Order exits VERIFY status
  → done (completed) OR → process (needs re-investigation)
```

### Order Lifecycle (from status transitions, last 30 days)
| Transition | Count | Meaning |
|---|---|---|
| process → verify | 3,089 | Orders entering verification queue |
| verify → done | 2,697 | Successful completions |
| verify → process | 2,020 | Sent back (re-investigation needed) — **quality signal** |
| verify → pending | 629 | Placed on hold |

> The **verify → process rate (42% of completions)** is a critical quality/efficiency metric currently unmeasured.

### Relevancy Classification (from Record Updated events)
Verifiers classify each record as one of:
- `relevant` — directly relevant to this title
- `not_relevant` — dismissed
- `related` — related but not a direct hit
- `supporting` — supporting document

---

## 4. Performance Metrics — What We Can Measure

### ✅ Available Today (via Mixpanel events)

| Metric | How to Compute | Events Used |
|---|---|---|
| **Volume per verifier per phase** | Count events by user_email | Name Search Added, Record Added, Record Updated, Multiple Records Updated |
| **Records added per order** | Count Record Added per order_id per verifier | Record Added |
| **Relevancy decision distribution** | `new_relevancy` breakdown by verifier | Record Updated |
| **Order send-back rate** | (verify → process) / (verify → done) by order | Order Status Updated |
| **Active days / sessions** | Days with ≥1 work action | All work events |
| **Weekly volume trend** | Time series on work events | All work events |

### ⚠️ Partially Available (needs computation)

| Metric | What's Missing | How to Get It |
|---|---|---|
| **TAT (active work time)** | No pre-computed field. Must derive: `first work action timestamp → order exits verify`. `order_id` is on all work events AND `Order Status Updated`. | Build order-level event stream per `order_id` |
| **Phase handoff time** | Gap between Phase 1 completion and Phase 2 first touch on same order | Order-level event join |
| **Orders worked vs orders completed** | Need to join work events to order lifecycle | Join Record Added + Order Status Updated on `order_id` |

### ❌ Not Available (instrumentation gaps)

| Metric | Field | Current State | Needed Fix |
|---|---|---|---|
| **Accuracy score** | `investigation_accuracy_score` | Never written to Mixpanel | Backend must write score on order completion |
| **Investigation duration** | `investigation_duration` | Field exists as string, always empty | Backend must write duration in seconds |
| **Commitment verifier identity** | `user_email` on `Commitment Verified` | Not captured | Add actor to event |

> **The accuracy gap is the most critical gap.** Until `investigation_accuracy_score` is written, the tool can only measure productivity (volume, TAT) — not quality (error rate, miss rate). Prioritize this instrumentation fix above all else.

---

## 5. Turnaround Time (TAT) — Computation Model

**Definition:** Active work time per order, per phase — the time a verifier's hands are actually on the file.

**Formula:**
```
TAT_per_order = timestamp(order exits verify status) 
              - timestamp(first work action on order while in verify status)
```

Where "first work action" = earliest of:
- `Name Search Added` (if no prior name searches exist on order)
- `Record Added` (if order already has name searches)
- `Record Updated` / `Multiple Records Updated`

**Per-phase TAT:**
```
Phase 1 TAT = timestamp(Order Investigation Started after name search)
            - timestamp(first Name Search Added on order)

Phase 2 TAT = timestamp(last Record Added on order, verify window)
            - timestamp(first Record Added on order, verify window)

Phase 3 TAT = timestamp(order exits verify)
            - timestamp(first Record Updated on order, verify window)
```

**Implementation approach:** This requires order-level event aggregation. Mixpanel alone cannot compute this — we need a backend that subscribes to Dono's event stream (or polls via Mixpanel's raw export API) and materializes per-order, per-verifier timing data into our own database.

---

## 6. Work Assignment Model

### Current State
- Work is assigned manually/informally
- Live presence visible in platform (existing feature)
- No queue depth signal
- No phase-based routing (Phase 2 verifiers assigned same queue as Phase 3)

### Proposed Model

**Queue-based assignment** with verifier phase profiles:

```
Incoming orders (enter verify status)
        │
        ▼
  ┌─────────────────────────┐
  │  Assignment Engine       │
  │  - Who is online now     │
  │  - What phase are they   │
  │    qualified for?        │
  │  - What's their current  │
  │    load (open orders)?   │
  │  - What's their avg TAT  │
  │    for this order type?  │
  └────────────┬────────────┘
               │
       ┌───────┴────────┐
       ▼                ▼
  Phase 1 queue    Phase 2/3 queue
  (name search)    (records + review)
       │                │
  Junior verifiers  Senior verifiers
  assigned          assigned
```

**Load balancing signals:**
1. `online_now` (from existing platform presence)
2. `open_orders` = orders in verify status assigned to this verifier with no completion event yet
3. `avg_TAT_last_7d` = rolling average TAT per verifier
4. `phase_profile` = which phases has this verifier done historically (derived from event history)

---

## 7. Shift Optimization Model

### The Demand Signal
Weekly volume varies 4–5× (5–22 swajay-completed investigations/week observed). The actual demand is order inflow into the verify queue.

**Demand forecast input:**
- `process → verify` transitions per day of week (last 8 weeks)
- Order type mix (AR Full Search vs COS vs CATIC vs Report Typing)
- Client-driven seasonality (Monday rush, Friday slow, etc.)

### Shift Recommendation Output
```
For next week:
  Mon: 8 verifiers needed (Phase 2: 5, Phase 3: 3)
  Tue: 10 verifiers needed (Phase 2: 6, Phase 3: 4)
  ...

Current schedule has 7 verifiers Mon → gap of 1
Recommend: pull raminar from Tue overflow to Mon
```

This is a **v2 feature** — requires 4+ weeks of demand + completion data to build the model. MVP should surface the raw demand-vs-coverage signal without auto-recommendations.

---

## 8. Screens — Redesigned

### Screen 1 — Live Queue Board *(ops dispatch, replaces Slack/informal assignment)*

**Purpose:** Who's working on what right now. Where are the bottlenecks.

**Layout:**
```
┌──────────────────────────────────────────────────────┐
│  LIVE QUEUE — Tue May 24  │  9:42 AM IST             │
├───────────────────────────────────────────────────────┤
│  IN VERIFY: 47 orders     PHASE 1: 12  PHASE 2: 22  PHASE 3: 13
├──────────────┬────────────────────────────────────────┤
│  ONLINE (14) │  VERIFIER          PHASE  LOAD  LAST ACT │
│              │  umesh.t           P2     3     2m ago   │
│              │  pooja.r           P3     5     8m ago   │
│              │  raminar           P3     7     1m ago   │
│              │  ...                                      │
├──────────────┴────────────────────────────────────────┤
│  OFFLINE (7) │  vidyashree  jayashri.h  channamma.b ... │
├──────────────────────────────────────────────────────┤
│  BOTTLENECK ALERTS                                    │
│  ⚠ 8 orders waiting >2h for Phase 2 first touch      │
│  ⚠ 3 orders in verify >24h — possible stalls         │
└──────────────────────────────────────────────────────┘
```

**Key interactions:**
- Click an order → see its full event trail (who touched it, when, what phase)
- Click a verifier → assign pending order to them
- Bottleneck badge drills down to the stuck orders

---

### Screen 2 — Verifier Scorecards *(replaces KPI Excel, replaces Madhu's report)*

**Purpose:** Per-verifier performance over time. Madhu uses this instead of building Excel.

**Per-verifier card:**
```
┌─────────────────────────────────────────────────────┐
│  umesh.t@swajaysolutions.com          ● Active       │
│  Phase Profile: P1 + P2                             │
├────────────┬──────────────┬────────────┬────────────┤
│  This week │  Last week   │  30d avg   │  Trend     │
├────────────┼──────────────┼────────────┼────────────┤
│ 312 records│  287 records │  294/week  │  ↑ +8%     │
│  added     │  added       │            │            │
├────────────┴──────────────┴────────────┴────────────┤
│  TAT (avg): 2h 14m  │  Records/order: 23.2          │
│  Send-back rate: 4% │  Accuracy score: — (pending)  │
├─────────────────────────────────────────────────────┤
│  Relevancy decisions (last 30d):                    │
│  relevant 61%  ■■■■■■                               │
│  not_relevant 18% ■■                                │
│  related 12% ■                                      │
│  supporting 9% ■                                    │
└─────────────────────────────────────────────────────┘
```

**Team summary row** (top of page):
- Sortable table: all verifiers, all KPIs, flag anyone below threshold
- PIP auto-flag: 2 consecutive weeks below X% of team average
- Download as CSV (for Madhu to share with Swajay leadership if needed)

---

### Screen 3 — Capacity Planner *(net new — no Excel equivalent)*

**Purpose:** Plan next week's shifts against forecasted demand.

**Layout:**
```
┌─────────────────────────────────────────────────────┐
│  CAPACITY PLANNER — Week of Jun 1                   │
├─────────────────────────────────────────────────────┤
│  FORECASTED DEMAND (based on 8-week average)        │
│  Mon  ████████████  62 orders                       │
│  Tue  ██████████    51 orders                       │
│  Wed  ████████████  59 orders                       │
│  Thu  █████████     46 orders                       │
│  Fri  ██████        31 orders                       │
├─────────────────────────────────────────────────────┤
│  CURRENT SCHEDULE                                   │
│  Mon: 8 verifiers → capacity ~56 orders  ⚠ gap      │
│  Tue: 9 verifiers → capacity ~63 orders  ✓           │
│  ...                                                │
├─────────────────────────────────────────────────────┤
│  SHIFT EDITOR                                       │
│  [Drag verifiers to days to adjust schedule]        │
└─────────────────────────────────────────────────────┘
```

**v1:** Display demand vs current coverage gap per day  
**v2:** Auto-suggest optimal shift coverage  
**v3:** Export schedule to Swajay team via email

---

### Screen 4 — RCA & Error Feed *(replaces reactive RCA emails)*

**Purpose:** Surface error patterns before they become RCA events. Post-RCA tracking.

```
┌─────────────────────────────────────────────────────┐
│  QUALITY FEED                                       │
├─────────────────────────────────────────────────────┤
│  ⚠ OPEN RCA (May 22)                                │
│  Missed Mortgage · Missed Outsale · Missed Judgment │
│  Filed by: madhusudhan.n  Status: Under review      │
│  → View details                                     │
├─────────────────────────────────────────────────────┤
│  SEND-BACK TREND (verify → process rate)            │
│  This week: 38%  ↑ from 32% last week  ⚠            │
│  Top contributors: harishp (6), channamma.b (4)     │
├─────────────────────────────────────────────────────┤
│  [accuracy score chart — pending instrumentation]   │
└─────────────────────────────────────────────────────┘
```

> This screen becomes much more powerful once `investigation_accuracy_score` is instrumented. Until then, the send-back rate and order-level review are the best quality proxies.

---

## 9. Instrumentation Fixes Required (Priority Order)

These are backend engineering tasks that must land before the tool reaches its full potential.

### P0 — Block accuracy metrics
| Fix | Event | Property | What to write |
|---|---|---|---|
| Write accuracy score | `Order Investigation Completed` | `investigation_accuracy_score` | 0–100 score at order completion |
| Write investigation duration | `Order Investigation Completed` | `investigation_duration` | Number (seconds), not string |
| Add actor email to commitment verification | `Commitment Verified` | `user_email` | Email of the verifier completing the commitment |

### P1 — Improve attribution quality
| Fix | Event | What to write |
|---|---|---|
| Deduplicate `sidram.t` vs `sidram.T` | All events | Normalize email casing server-side |
| Write `order_category` on all work events | Record Added, Record Updated | e.g. AR_FULL_SEARCH, COS, CATIC, REPORT_TYPING |
| Reconcile Chittibabu/Usha Mixpanel logins | All events | Match to known verifier list |

### P2 — Enable TAT computation
| Fix | Approach |
|---|---|
| Order-level event stream | Subscribe to Mixpanel raw export for work events; materialize per-`order_id` event log into BPO Optimizer DB |
| TAT materialization | For each order in `verify` status: find first/last work event per verifier, compute phase-level TAT |

---

## 10. Data Architecture

```
┌────────────────────┐     ┌──────────────────────┐
│   Mixpanel         │────▶│  BPO Optimizer        │
│   (event source)   │     │  Backend              │
│                    │     │  - Order event stream │
│ Events:            │     │  - TAT computation    │
│ · Name Search Added│     │  - Shift schedule DB  │
│ · Record Added     │     │  - Alert rules        │
│ · Record Updated   │     │  - Verifier profiles  │
│ · Multiple Records │     └──────────┬───────────┘
│ · Order Status     │                │
│   Updated          │                ▼
│ · Order Invest.    │     ┌──────────────────────┐
│   Completed        │     │  BPO Optimizer        │
└────────────────────┘     │  Frontend (React)     │
                           │  - Live Queue Board   │
                           │  - Scorecards         │
                           │  - Capacity Planner   │
                           │  - RCA Feed           │
                           └──────────────────────┘
```

**Data ingestion options:**
1. **Mixpanel → Webhook** — fire events to BPO backend in real-time (preferred)
2. **Mixpanel raw export API** — batch pull every N minutes (simpler to build, slightly lagging)
3. **Direct Dono DB read** — if BPO Optimizer is internal and shares infra (most accurate, avoids Mixpanel as intermediary)

> Option 3 is strongly preferred if feasible. Going through Mixpanel for operational data introduces latency and instrumentation dependency. The source of truth for order events is Dono's own database.

---

## 11. Phasing

### Phase 0 — Instrumentation (2–3 weeks, eng-side)
- [ ] Write `investigation_accuracy_score` on order completion
- [ ] Write `investigation_duration` as number
- [ ] Add `user_email` to `Commitment Verified`
- [ ] Write `order_category` on work events
- [ ] Normalize email casing (dedup sidram.T)

### Phase 1 — MVP: Live Volume Dashboard (2–3 weeks)
- [ ] Per-verifier event stream ingestion
- [ ] Scorecards screen (volume only — TAT and accuracy to come)
- [ ] Live Queue Board (online/offline, load, last action)
- [ ] Basic order assignment (click to assign)
- [ ] Weekly email digest replaces Madhu's Excel (auto-generated, same distribution list)

### Phase 2 — Quality + TAT (3–4 weeks)
- [ ] TAT computation per order per phase
- [ ] Accuracy score display (once P0 instrumentation is live)
- [ ] Send-back rate tracking
- [ ] RCA feed + PIP auto-flag
- [ ] Relevancy decision distribution per verifier

### Phase 3 — Capacity Planning (4–6 weeks)
- [ ] Demand forecasting (order inflow → verify)
- [ ] Shift gap alerts
- [ ] Shift editor with drag-and-drop
- [ ] Auto-assignment engine (queue depth × phase profile × verifier load)

---

## 12. Success Metrics

| Metric | Baseline (today) | Target (90d) |
|---|---|---|
| KPI report lag | 3–4 days | Real-time |
| Time-to-detect performance issue | Weeks | < 3 days (alert on 3-day rolling below threshold) |
| RCA turnaround | Reactive (post-complaint) | Proactive (send-back rate spike alert) |
| Shift coverage accuracy | Unknown | Within 15% of actual demand |
| Madhu's reporting time | ~2h/week building Excel | 0 (auto-generated) |

---

## Appendix: Key Mixpanel Queries for Reference

### Verifier Work Volume (30d)
```
Event: Record Added
Breakdown: user_email (event)
Filter: user_email contains "swajay"
```

### Order Lifecycle Transitions
```
Event: Order Status Updated
Breakdown: previous_status × status
```

### Relevancy Distribution by Verifier
```
Event: Record Updated
Breakdown: user_email × new_relevancy
Filter: user_email contains "swajay"
```
