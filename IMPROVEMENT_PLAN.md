# CaseFlow — Detailed Improvement & Feature Plan

This document is the working plan for extending the current CaseFlow prototype from a
"case taking only" demo into a fuller clinical workspace. It records **what exists**,
**what is being added**, **why**, and **how it is implemented**, so the project can be
presented and further developed without losing the design decisions.

---

## 1. Current state (baseline)

The app currently ships:

- Role-based sign-in (doctor / staff / admin / auditor) with demo accounts.
- Dashboard with encounter trend and status charts.
- Patient registry, registration with validation and duplicate detection, longitudinal
  profile (overview, encounters, history, medications, allergies).
- Encounter creation and a 5-step case workspace (complaint, history, observations,
  completeness + AI draft, doctor review / finalisation / addenda).
- Consultation summary (print + controlled text export).
- Append-style audit trail with search, filters and CSV export.
- Administration (users, config, access matrix, demo reset).

**Design principles already established and to be preserved:**

1. Blank is never "no" — explicit `DataState` values.
2. Unknown allergy is never "no known allergy".
3. AI is draft-only, deterministic, human-reviewed; source note is never replaced.
4. Finalised records are immutable; corrections are dated addenda.
5. Permissions are enforced in actions, not only in the UI.
6. Sensitive actions are audited.

---

## 2. Problem statement

The prototype covers documentation well but the surrounding clinical workflow is thin:

- No scheduling / appointments — encounters appear from nowhere.
- No investigations or results — "investigations" is only free text.
- No prescribing — care plans are prose only, with no safety checking.
- No proactive safety view — warnings are scattered across screens.
- Follow-up dates are recorded but never surfaced or tracked.
- Dashboard shows only two charts; no operational or AI-quality metrics.
- Audit is good, but there is no backup / restore of the demo dataset.

---

## 3. Goals of this improvement cycle

| Goal | Outcome |
|---|---|
| G1 | Add **appointments & scheduling** linked to encounters |
| G2 | Add **investigations & results** with reference ranges and trends |
| G3 | Add **e-prescribing** with allergy / duplicate-therapy safety checks |
| G4 | Add a central **clinical alerts** engine and notification centre |
| G5 | Add **follow-up tracking** (overdue / due soon) |
| G6 | Enrich the **dashboard** with operational and AI-quality analytics |
| G7 | Add **backup / restore** and expose new permissions cleanly |
| G8 | Keep all existing safety principles and RBAC intact |

---

## 4. New domain model

| Entity | Key fields | Purpose |
|---|---|---|
| `Appointment` | patientId, providerId, dateTime, reason, visitType, status, location, encounterId | Scheduling; check-in and conversion to an encounter |
| `Investigation` | encounterId, patientId, testName, category, status, resultValue, unit, referenceRange, flag, orderedBy | Orders and results with interpretation flags |
| `Prescription` | encounterId, patientId, drugName, dose, frequency, route, durationDays, instructions, status | Structured medicines with safety checks |
| `ClinicalAlert` | severity, category, title, detail, links | Derived (not stored) from current data |
| New permissions | `schedule_appointments`, `view_orders`, `manage_orders`, `record_results`, `view_alerts`, `backup_data` | Extend RBAC matrix |

---

## 5. Feature specifications

### 5.1 Appointments & scheduling (G1)
- New page `/appointments` with week strip, agenda grouped by day, search and status filters.
- Create appointment modal; statuses: `scheduled → checked_in → completed`, plus `cancelled` / `no_show`.
- Check-in action; "Start encounter" pre-fills the case workspace and links back the encounter id.
- Dashboard counts today's appointments.

### 5.2 Investigations & results (G2)
- New per-encounter page `/encounters/:id/orders`, tab "Investigations".
- Order a test (name, category, priority), then record result (value, unit, reference range, flag).
- Flags: `normal | low | high | critical | pending`. Repeated tests show a trend chart.
- Results appear in the consultation summary.

### 5.3 Prescriptions & safety (G3)
- Same page, tab "Prescriptions". Add structured drug rows.
- Live safety checks before adding: allergy name/cross-reactivity conflict (critical),
  duplicate active therapy (warning), unresolved allergy status (info).
- Final summary lists prescriptions with a safety reminder.

### 5.4 Clinical alerts & notification centre (G4 `/alerts`)
- `lib/clinicalAlerts.ts` derives alerts from: allergy conflicts, unresolved allergy status,
  critical vitals, critical/abnormal results, duplicate therapy, overdue follow-ups,
  stale awaiting-review cases, incomplete finalised records, past-due appointments.
- Dedicated triage page with severity/category filters.
- Topbar bell becomes a dropdown showing the top alerts with direct links.

### 5.5 Follow-up tracking (G5 `/follow-ups`)
- Reads `CarePlan.followUpDate`; groups Overdue / Due within 7 days / Later.
- Quick actions: open the encounter or book a new one for that patient.

### 5.6 Dashboard analytics (G6)
- Extra KPI cards: appointments today, active alerts, overdue follow-ups, active prescriptions.
- New panels: AI documentation quality (accepted/edited/rejected/discarded),
  upcoming follow-ups, today's appointment list.

### 5.7 Backup, restore and RBAC cleanup (G7)
- Admin tab "Backup & restore": export all state as JSON, import with shape validation.
- Access matrix lists the new permissions.
- Every new action writes an audit event.

---

## 6. Implementation order

1. `types/index.ts` — new entities, alert type, permission union, AppState fields.
2. `lib/permissions.ts` — extend matrix and labels.
3. `lib/safety.ts` — prescription conflict rules.
4. `lib/clinicalAlerts.ts` — derived alert engine.
5. `store/useAppStore.ts` — new actions, persistence, audit logging.
6. `data/seed.ts` — synthetic appointments, investigations, prescriptions.
7. New pages: Appointments, Orders, FollowUps, Alerts.
8. `App.tsx` routes; `AppLayout.tsx` navigation and notification centre.
9. Enhance Dashboard, Summary, PatientProfile, NewEncounter, Admin.
10. Verify: `npm run typecheck`, `npm run build`, `npm run test:smoke`.

---

## 7. Safety & non-goals

- Still a client-side prototype: no real server, no real authentication, no real PHI.
- New prescribing and decision support remain **advisory** — no autonomous actions.
- Alerts never silently change clinical data; they only inform and link.
- All original safety principles (explicit data states, unknown ≠ no, human-in-the-loop AI,
  immutable finalised records, audited actions) remain enforced.

---

## 8. Status

| Item | Status |
|---|---|
| Plan | Complete |
| Types, permissions, safety & alert engine | Implemented |
| Store actions + seed data | Implemented |
| Appointments, Orders, Follow-ups, Alerts pages | Implemented |
| Navigation, notifications, dashboard, summary, profile, admin | Implemented |
| Typecheck / build verification | Passed — `npm run typecheck` and `npm run build` |
| Smoke test verification | Passed — 12/12 steps, 0 console/page errors |

Implementation is tracked in the source files themselves; this document is the reference
for future work (backend, real auth, FHIR, real LLM) described in the previous roadmap.
