# CaseFlow — Patient Case Taking Software

A complete React + Vite prototype of the patient case-taking workflow described in the project report. It uses **synthetic data only** and is intended as a functional, demonstrable implementation — not for clinical use.

## Run it

```bash
npm install
npm run dev
```

Open <http://localhost:5173>. Production build: `npm run build` then `npm run preview`.

## Demo sign-in

All accounts use the password `demo1234`.

| Login ID | Role | What it can do |
|---|---|---|
| `dr.anjuli` | Doctor / clinician | Everything, including assessment, finalisation, addenda, summaries |
| `reception` | Reception / staff | Register patients, create encounters, capture case data and vitals |
| `admin` | Administrator | Manage users, roles, configuration, audit; no clinical sign-off |
| `auditor` | Auditor | Read-only audit trail and consultation summaries |

You can switch identities with the user menu → Sign out, or use the quick role cards on the login screen.

## Implemented features

- **Patient registry** — registration with required-field validation, live duplicate detection with override, unique internal identifiers (`PCT-YYYY-NNNN`), searchable list, longitudinal profile with tabs.
- **Encounters** — dated visits linked to a patient and provider; workflow states *draft → in progress → awaiting review → finalised / cancelled*; consent and privacy notice recorded at creation.
- **Guided case taking** — multi-step workspace for chief complaint, symptom chronology, associated symptoms, review of systems, narrative, and examination. Structured fields use explicit data states: **positive, negative, unknown, not assessed, not applicable** (plus unanswered). Blank is never treated as "no".
- **Observations** — vitals with value, unit, timestamp and source (clinician / patient / device); plausible-range and typical-range warnings that never overwrite the entered value.
- **Completeness assistant** — shows what is addressed or missing, counts explicit unknown/not-assessed states as addressed, and lists consistency prompts without forcing answers.
- **AI-assisted documentation** — optional, local, deterministic draft generator that only reorganises clinician-entered text. Source note stays unchanged, draft is clearly labelled, and it must be accepted/edited/rejected. An "Simulate outage" switch demonstrates the manual fallback.
- **Doctor review** — clinician-only assessment, care plan, investigations and follow-up, explicit acknowledgement checkbox, finalisation with author/time, and dated addenda for corrections to finalised records.
- **Consultation summaries** — structured, printable document generated from the selected encounter, with controlled text export and audit logging.
- **RBAC & audit** — permissions enforced on actions (not just hidden buttons), append-only audit trail with search, severity filters, detail view and CSV export; permission denials are logged.
- **Administration** — user/role management, configuration toggles (AI service, consent requirement, duplicate checks), access matrix, and synthetic-data reset.
- **Appointments & scheduling** — dated agenda with check-in, no-show/cancel, and one-click conversion of a checked-in appointment into a linked encounter.
- **Investigations & results** — order tests, record value/unit/reference range/interpretation flag, trend charts for repeated tests, and abnormal-result alerts.
- **Prescriptions** — structured medicines with advisory allergy cross-reactivity and duplicate-therapy checks; never autonomous.
- **Clinical alerts** — derived safety triage page plus topbar notification centre covering allergy conflicts, critical vitals, abnormal results, duplicate therapy, overdue follow-ups, stale reviews and appointment check-ins.
- **Follow-up register** — overdue / due-soon / later tracking from care-plan follow-up dates with quick links to cases or new visits.
- **Longitudinal timeline** — unified patient timeline across appointments, encounters, investigations, prescriptions, vitals and history.
- **Backup & restore** — admin JSON export/import with shape validation and audited events.
- **UI/UX** — responsive clinical dashboard with charts, quick search, toasts, modals, keyboard-friendly controls, focus-visible styles and print stylesheet.

## Architecture

```
src/
  types/          domain model (Patient, Encounter, CaseNote, Observation, …)
  data/seed.ts    deterministic synthetic dataset
  store/          Zustand store with localStorage persistence + all actions
  lib/            permissions, validation, completeness, AI draft service, clinical alerts,
                  medicine safety rules, formatting
  components/     layout and reusable UI primitives
  pages/          login, dashboard, patients, encounters, workspace, orders, appointments,
                  follow-ups, alerts, summary, audit, admin
  styles/         design system
```

State is persisted in `localStorage` under `caseflow-demo-v1`. Administration → Demo data → **Reset demo data** restores the original synthetic dataset.

## Verification

```bash
npm run typecheck
npm run build
npm run test:smoke      # requires npm run dev running in another terminal
```

The smoke test launches the locally installed Microsoft Edge through `playwright-core` and walks through login, dashboard, patients, encounters, the case workspace and audit views, reporting any browser console errors.

## Safety notes

- All records are artificially created. No real patient data is used or required.
- The AI feature is a documentation aid. It never diagnoses, prescribes or generates treatment orders, and requires clinician review.
- Role enforcement is in the application layer; a production deployment also requires server-side enforcement, authentication hardening, encryption and independent security assessment.
