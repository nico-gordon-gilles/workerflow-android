# WorkerFlow

> Android app for digital time tracking and automated PDF generation — built for field workers who hate paperwork.

WorkerFlow solves a real problem for an electrical contractor: field workers used to fill out the same data twice — once for the customer document, once for payroll. WorkerFlow eliminates that with a **single data entry → two PDFs** approach.

---

## The Problem

An electrical contractor had his field workers filling out two separate paper forms after every job:

1. **Arbeitsnachweis** (customer document) — work performed, materials used, hours, customer signature
2. **Stundenauswertung** (payroll) — hours per day, overtime, sick days, allowances

Same data. Entered twice. By hand. Every day.

WorkerFlow fixes this.

---

## How It Works

```
Field worker opens app
         ↓
Tab 1: Start job timer → select customer → add materials
         ↓
Customer signs on screen (touch signature)
         ↓
"Complete" → system auto-generates both PDFs
         ↓
Hours automatically flow into Tab 2 (payroll view)
         ↓
Share PDFs via Android share sheet or print directly
```

One input. Two documents. No double entry.

---

## Architecture

```
┌─────────────────────────────────────────────┐
│              Jetpack Compose UI             │
│   Tab 1: Job Entry  │  Tab 2: Hours         │
│   Tab 3: Settings   │                       │
└──────────────────┬──────────────────────────┘
                   │ ViewModel
                   ▼
┌─────────────────────────────────────────────┐
│           Repository Layer (SSOT)           │
│        Flow<List<Zeiteintrag>>              │
└──────────────────┬──────────────────────────┘
                   │
       ┌───────────┴───────────┐
       ▼                       ▼
┌─────────────┐     ┌──────────────────────┐
│  Room DB    │     │  PDF Generator       │
│  (SQLite)   │     │  (Apache PDFBox)     │
│  TRUNCATE   │     │  2 templates         │
└─────────────┘     └──────────────────────┘
```

---

## Tech Stack

| Layer | Technology |
|---|---|
| Language | Kotlin |
| UI | Jetpack Compose |
| Architecture | MVVM + Repository Pattern |
| Database | Room (SQLite, TRUNCATE journal) |
| Dependency Injection | Hilt |
| PDF Generation | Apache PDFBox for Android |
| Navigation | Compose Navigation (Bottom Tabs) |
| Async | Kotlin Coroutines + Flow |
| Persistence | DataStore (profile + timer state) |
| Media | filesDir (signatures, logos as files — no Base64 in DB) |

---

## Data Model

```
Zeiteintrag (time entry) — central entity
  ├── brutto_start / brutto_ende
  ├── pause_minuten_auto (calculated)
  ├── pause_minuten_manuell (user override)
  ├── netto_minuten
  ├── kategorie (PROJEKTARBEIT / FAHRWEG / KRANKHEIT / URLAUB / ...)
  ├── isLocked (after customer signature)
  └── zulagen flags (schmutz, nacht, ...)

Kunde (customer)
  └── Firma, Adresse, Tel

Kollege (colleague on the job)
  └── many-to-many via ZeiteintragKollege

MaterialStammdaten (material catalog)
  └── Artikelnummer, Bezeichnung, Einheit

Materialverbrauch (material usage)
  └── zeiteintrag_id → material_id → Menge

ArbeitsnachweisDokument (completed job)
  └── PDF path, UUID, signature status

KorrekturEintrag (audit trail)
  └── delta_minuten, grund, timestamp
```

---

## Key Features

**Automatic pause calculation**
The app calculates legally required breaks automatically (e.g. 30 min after 6 hours). Shown transparently as "Auto-Pause (gesetzlich): -30 Min" — not just a silent deduction. Worker can override with one tap.

**Live timer with persistent state**
Timer survives app restarts via DataStore. Worker can close the app mid-job and come back — timer keeps running. State: start_timestamp, is_running, is_paused, accumulated_time_millis.

**Digital signature on screen**
Customer signs directly on the phone screen. Signature saved as bitmap to filesDir (not Base64 in DB — avoids OOM on older devices).

**Lock after signature**
Once a job is signed off, the core time entries are locked (read-only). Metadata like travel time can still be added, but the agreed hours cannot be changed.

**Hours overflow to payroll automatically**
When Tab 1 entry is saved, hours are instantly written to Tab 2 (payroll view) with category "Projektarbeit". No manual transfer needed.

**Audit trail**
Every manual correction is logged in KorrekturEintrag with timestamp, delta and reason. Nothing is silently overwritten.

---

## PDF Output

Two templates, generated from the same data:

**Arbeitsnachweis** (customer document)
- Customer header, job description
- Hours table with all workers
- Material list with article numbers
- Customer + worker signature
- "Completed" / "Not completed" status

**Stundenauswertung** (payroll)  
- Monthly hours per day
- Categories: Projektarbeit, Fahrweg, Werkstatt, Rüstzeit, Krankheit, Urlaub
- Allowances: Schmutz, Nacht
- Overtime marking
- Export via Android share sheet or PrintManager

---

## Design Decisions

**No WorkManager** — hour sync happens synchronously on app start and save. Simpler, more predictable.

**TRUNCATE instead of WAL** — no WAL sidecar files on shared storage. Cleaner backup as .db + filesDir ZIP after DB-close.

**filesDir for media** — signatures and logos stored as physical files. DataStore and Room only store paths. Prevents OOM crashes on low-end devices.

**No cloud sync** — data stays on the worker's phone. PDFs are shared manually. No server infrastructure required.

---

## Status

✅ Build complete (all 8 phases) · Currently in fix phase
📱 Target: Android 14+ (API 34)

