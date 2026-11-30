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

_The key elements of your simplified PRD._

_____

## Wireframes / prototype

_A visual or interactive model of your proposed solution._

_[screenshot or link to your prototype]_
