# Roadmap, PRD & Prototype

> **Module 4 · ★ Deliverable 4.** Repo file `04-roadmap/roadmap-prd-prototype.md` — part of your submission.
> Do the lab in the **Module 4 · Exercise 1 Guide** (linked from the Module 4 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It becomes the **Roadmap, PRD & Prototype** slide of your Module 6 final deck. (Your Module 4 · Exercise 2 PRD sprint lands in `prd-and-prototype.md`.)

## Roadmap

_Strategic anchors: Frontline Driver · primary metric = average daily time lost to manual workarounds (31 min, target 15 or less) · guardrail = Drivers x Compliance CSAT must not fall below 2.8/5 (if it breaks, kill or pivot even if time lost improves). Team: 2 eng + 1 designer + 1 CS lead, 4-week pilot, 3 accounts._

### Scoring

Value 4-5 = high value; Effort 1-2 = low effort. B1 is split because the full rollout is too big for the 4-week pilot.

| ID | Feature | Value (1-5) | Effort (1-5) | Quadrant | Bucket | Lane | Rationale |
|---|---|---|---|---|---|---|---|
| B1a | One-Click Compliance Checklist (v1: pre-filled, one-tap delivered) | 5 | 3 | Major Project | Core | Now | Attacks the 3-tap, 3-screen moment of misery directly; proof photo stays required so Compliance CSAT (2.8) is protected. |
| B6 | Driver Alert Notifications | 4 | 2 | Quick Win | Adjacent | Now | Push alerts for route changes and compliance flags replace one WhatsApp use, cutting time lost, and nudge drivers toward complete proof. |
| B1 | One-Click Compliance Checklist (full rollout) | 5 | 5 | Major Project | Core | Next | Takes v1 from 3 pilot accounts to all accounts and the full 14.6-min compliance step, once the guardrail has held. |
| B2 | Smart Daily Report Auto-Fill | 4 | 4 | Major Project | Adjacent | Next | File Daily Report takes 9.7 min vs 3.0 benchmark and only 18% reach it; Reporting CSAT is 1.1, but it needs B1 data to pre-fill from. |
| B10 | In-App Coordinator Training | 4 | 2 | Quick Win | Adjacent | Next | Adoption decides whether one-tap sticks: complexity is a churn reason in 4 of 5 accounts, and guided onboarding keeps new users on the new flow, not paper and WhatsApp. |
| B4 | Mobile-First Coordinator Dashboard | 4 | 5 | Major Project | Adjacent | Later | Valuable for Coordinators but a full mobile surface is too big for 2 eng and does not touch driver time lost this quarter. |
| B7 | Contextual AI ETA Display | 3 | 2 | Fill-In | Explore | Later | Only 11% adoption; an unproven bet that does not address delivery confirmation or crashes, so it waits for validation. |
| B5 | Step Progress Indicator | 2 | 1 | Fill-In | Core | Later | Cheap but does not remove a tap or a workaround; a distraction while the 3-tap flow is being rebuilt. |
| B9 | Compliance Audit Trail Export | 3 | 2 | Fill-In | Core | Later | One-click PDF of existing proof records is cheap, but it does not reduce driver time lost; it waits until one-tap proof (B1a) is live and generating records. |
| B3 | Shift Handoff Wizard | 3 | 3 | Time Sinker | Core | Cut | Real 6.8 min/day saving but on the Coordinator side, so it barely moves driver time lost; moderate build for a mid-value gain. |
| B8 | Fleet Analytics Manager View | 2 | 4 | Time Sinker | Adjacent | Cut | Executive reporting is a different persona and a heavy build with no link to driver time lost. |

### Now

- **B1a · One-Click Compliance Checklist (v1: pre-filled, one-tap delivered)** (Major Project, Core)
  - **Ships:** Pre-filled compliance checklist inside the delivery flow: one tap marks a stop delivered, proof photo/signature stays mandatory, and the route is saved locally after each stop so a crash does not lose it. Pilot-only, behind a flag, 3 accounts.
  - **Done when:** Live for all pilot drivers by end of week 3; median taps to mark delivered = 1 (from 3); no proof field removed; week-4 Compliance pulse at or above 2.8.
- **B6 · Driver Alert Notifications** (Quick Win, Adjacent)
  - **Ships:** Push alerts for route changes and compliance flags only (no marketing or ETA alerts), with a per-driver mute and a cap of a few alerts per shift.
  - **Done when:** Live for pilot drivers by end of week 2; at least 80% of route-change alerts delivered and opened; fewer route-change WhatsApp messages in pilot accounts. Assumes push infrastructure already exists (confirm with eng).

### Next

- **B1 · One-Click Compliance Checklist (full rollout)** (Major Project): Smart pre-fill for every compliance field, coordinator-side review, all accounts; gated on pilot showing time lost down 30%+ with guardrail intact.
- **B2 · Smart Daily Report Auto-Fill** (Major Project): AI drafts the daily report from the day's delivery and compliance records; user reviews and submits in one click, with edits tracked.
- **B10 · In-App Coordinator Training** (Quick Win): Guided in-app walkthrough for new Coordinators on the one-tap and pre-filled flows from B1a, starting with the 3 pilot accounts.

### Later

- **B4 · Mobile-First Coordinator Dashboard** (Major Project, Adjacent): Coordinators run dispatch, compliance and handoff in 2 taps on mobile. _Request from: Coordinator workflow data and CSAT heatmap (M2 snapshots); original requester to be confirmed with the CS lead._
- **B7 · Contextual AI ETA Display** (Fill-In, Explore): Predictive ETA is seen inline and used by more than the current 11% of users. _Request from: Product adoption data (11% predictive-ETA adoption); no customer request logged._
- **B5 · Step Progress Indicator** (Fill-In, Core): Users always see where they are in the dispatch workflow. _Request from: Backlog item; no specific customer request logged (confirm with CS lead)._
- **B9 · Compliance Audit Trail Export** (Fill-In, Core): Compliance leads export an audit-ready PDF of delivery and proof events in one click. _Request from: Regulatory audit need from backlog; no customer request logged (confirm with CS lead)._

### Cut List

| ID | Feature | Reason |
|---|---|---|
| B3 | Shift Handoff Wizard | Time Sinker: Value 3 at Effort 3; coordinator-only gain, competes with B1a for the same 2 engineers. Revisit when Coordinators become the target persona. |
| B8 | Fleet Analytics Manager View | Time Sinker: Value 2 at Effort 4; serves managers, not drivers, and needs a data layer we do not have capacity to build. |

### Now lane mix (70 / 20 / 10)

| | Core (70) | Adjacent (20) | Explore (10) |
|---|---|---|---|
| Now lane, by item count (2 items) | 50% | 50% | 0% |
| Now lane, by effort | 60% | 40% | 0% |
| Whole roadmap (Now + Next + Later), by item count | 44% | 44% | 11% |

The Now lane is far from 70 / 20 / 10 on purpose: with two slots and a 4-week pilot, the only Explore candidate (B7, Value 3) does not meet the Value 4-5 bar for the second slot, so it waits in Later. B6 is tagged Adjacent because push is a new channel for the app.

## PRD snippets

**Title:** One-Tap Delivery Confirmation (B1a, One-Click Compliance Checklist v1) · **Author:** Me (Senior PM, RouteLogic Velocity) · **Status:** Draft · **Target:** High-Fidelity Prototype (`04-roadmap/prototype.html`)

### 1. The Big Picture

**Vision:** A Frontline Driver confirms any stop in one tap, with proof, and never loses the route, so the app replaces the paper manifest and WhatsApp.

**Press Release:**
Today, marking a stop delivered takes 3 taps across 3 screens, and on Android 12/13 the app can crash around stop 40 and lose the rest of the route. So 5 of 7 drivers carry a paper manifest as insurance, and the average driver loses 31 minutes a day to manual workarounds, up from about 9 two years ago.

With Velocity, a driver opens a stop, sees the compliance checklist already filled in from the manifest, attaches proof, and taps Delivered once. Every delivered stop is saved on the device before the app says "done", and after a crash the app reopens on the next undelivered stop with nothing lost. Drivers can finally trust the app, so the paper and the WhatsApp thread can go.

**Success Metrics:**
- **Primary:** average daily time lost to manual workarounds, from 31 min to 15 min or less. Decision at 3 months: scale at 30% or more reduction (about 22 min or lower), pivot at 10-30%, kill below 10%. The 15-minute target and the thresholds are placeholders to validate. The 4-week pilot (3 accounts) reads leading indicators: taps per delivery and drivers still carrying paper.
- **Guardrail:** Drivers x Compliance CSAT must not fall below 2.8 / 5.0. One tap could tempt drivers to skip steps or submit weaker proof. If it breaks, kill or pivot even if time lost improves.

### 2. The Details

**User Stories**

1. **One-tap delivery.** As a Frontline Driver on a 40+ stop route, I want to mark a stop delivered in one tap, so that I stop losing minutes to the 3-tap, 3-screen flow and no longer need paper.
   - *Acceptance:* from the stop screen, Delivered needs exactly 1 confirm tap and opens no extra screen; the stop shows as Delivered immediately.
2. **Compliance without extra steps.** As a Frontline Driver, I want the compliance checklist pre-filled and proof captured on the same screen, so that compliance adds no steps and I never feel pushed to skip it.
   - *Acceptance:* all 4 checklist fields load pre-filled from the manifest; Delivered stays disabled until proof is attached; any field I change is flagged "Edited".
3. **Trust the route.** As a Frontline Driver on Android 12/13 with 40+ stops, I want each delivered stop saved the moment I confirm it, so that a crash never costs me the rest of the route and I can drop the paper manifest.
   - *Acceptance:* after a crash and reopen, the app lands on the lowest-numbered undelivered stop with 100% of previously delivered stops and their proof intact, and says so in a "Route restored" banner.

**Screens to Build (exactly 3)**

| # | Screen | UI elements |
|---|---|---|
| 1 | **Entry: Today's route** | Route progress bar and "Delivered N of 42"; next 4-5 stops as cards (stop no., address, package count, Next/Pending/Delivered tag); "Open stop N" primary button; "Route restored" banner after a crash; prototype-only "Simulate app crash" and theme toggle |
| 2 | **Core: Stop + one-tap delivery** | Stop header (no., address, packages); 4 pre-filled checklist rows (address matches, package count matches, left with recipient or safe place, condition OK) each with checkbox and "Edited" badge; proof area with "Take proof photo" then "Proof photo attached"; full-width "Delivered" button (disabled without proof) with helper text; "Back to route" |
| 3 | **Success: Stop delivered** | Check mark and "Stop N delivered"; "Saved on device" status; progress bar, "Delivered N of 42" and "Confirm taps, last stop: 1 (was 3)"; single "Next stop" button |

**Functional Requirements (from Must Have)**

1. Delivered needs exactly 1 confirm tap on 1 screen (baseline: 3 taps across 3 screens).
2. Delivered is disabled until proof is attached; 0 deliveries can be recorded without proof.
3. The checklist loads 100% pre-filled (4 fields) from manifest data, so a standard delivery needs 0 typing and 0 extra taps.
4. A changed pre-filled field shows "Edited" and is flagged in the stop record; it does not block delivery.
5. The delivered state and proof flag are written to the device before the success screen renders; if the write fails, the success screen is not shown.
6. After a crash or relaunch, the app opens on the lowest-numbered undelivered stop with 100% of delivered stops intact, tested at 42 stops.
7. All tap targets are at least 48 px, and Delivered and Next stop sit in the bottom third of the screen for one-handed use.
8. All text meets 4.5:1 contrast in light and dark themes.

**Smart Behaviors**

| Situation | Outcome |
|---|---|
| Driver opens a stop with no proof attached | Delivered is disabled; helper text reads "Add proof to continue" |
| Driver changes a pre-filled checklist field | Field shows "Edited"; delivery is still allowed; the edit is flagged in the record |
| Driver taps Delivered with proof attached | Stop is saved to the device first, then the success screen shows "Saved on device" |
| Driver double-taps Delivered | Second tap is ignored; one record is created |
| App crashes after N stops and is reopened | Opens on the next undelivered stop; banner "Route restored: N delivered stops intact" |
| App crashes after proof is taken but before Delivered | That stop is not saved; the driver re-attaches proof (only delivered stops are guaranteed) |
| Last stop delivered | Route-complete screen: "All 42 stops delivered and saved on device" |

**Technical Constraints (what not to build)**
- No external APIs, backend, maps, GPS or real camera; proof capture is simulated.
- No login or accounts.
- useState-style in-memory state only: no localStorage or database. "Device save" is an in-memory snapshot, so reloading the page resets the demo.
- No coordinator-side screens, push, analytics or settings.

### 3. The Logistics

**Features Out (Won't Have now)**
- B6 push alerts (separate Now slot).
- Any change to proof requirements.
- Batch or multi-stop "mark all delivered".
- Root-cause fix for the Android 12/13 crash (local save is the mitigation).
- Coordinator review, daily report auto-fill and audit export (B1 full, B2, B9).
- Should/Could items not built: sync status and auto-retry, 10-second undo, "couldn't deliver" path, haptics, progress extras.

**Edge Cases**
- Crash between proof capture and Delivered: the stop is not saved and proof must be re-taken.
- Device write fails: show an error and keep the Delivered button live; never show a success screen for an unsaved stop.
- Rapid double-tap on Delivered: ignored after the first.
- Pre-fill source missing: a field with no manifest value stays unchecked and must be ticked, so a wrong default is never silently confirmed.
- **Safety / hallucination guard:** pre-fill uses only values from the stop record and never infers or generates them; every pre-filled value is visible and editable before the tap.

**Decision Log**
1. **Keep proof mandatory, even though dropping it would cut time further.** It protects the Compliance CSAT guardrail (2.8), and a faster flow with weaker proof would break it.
2. **Cut batch "mark all delivered".** It would lower time lost fastest but invites skipped steps. One reliable tap per stop is the bet.

**Evals**
1. **Time-on-task:** median confirm taps per delivery is 1 on 100% of pilot deliveries (baseline 3 taps, 3 screens), and median time from opening a stop to confirmed is under one third of the baseline measured in pilot week 1.
2. **Accuracy / compliance:** 100% of Delivered records have proof attached, at least 90% of pre-filled fields are accepted unedited (below that, pre-fill is wrong), and week-4 Drivers x Compliance CSAT is 2.8 or higher.
3. **Safety trigger:** across 20 simulated crashes on Android 12/13 at 42 stops, 100% of delivered stops are restored and 0 success screens appear for unsaved stops; any miss blocks pilot rollout.

## Wireframes / prototype

_A visual or interactive model of your proposed solution._

**Prototype:** `04-roadmap/prototype.html` (open in a browser). It demonstrates one-tap "Delivered" with mandatory proof and a pre-filled checklist, plus saving each stop and restoring the route after a simulated crash.
