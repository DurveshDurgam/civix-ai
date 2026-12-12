# civix-ai
hackathon unoff//
# CIVIX AI

**Intelligent Civic Infrastructure & Resolution System** — *Report it. Verify it. Fix it.*

Built for **CODECRATZ '27** (Agnel Polytechnic, Vashi) · **Problem Statement 2:** Smart Civic Issue Reporting & Resolution Platform · **Pilot ward:** **Vashi Ward** (Navi Mumbai).

> Other portals register complaints. CIVIX AI makes sure they are real, ranked fairly, and genuinely fixed.

## What it does

- **Multi-channel intake:** Report via the web portal (live camera + GPS), **Telegram** (always-on), or **WhatsApp via Twilio Sandbox** (demo channel) in English, Hindi, or Marathi.
- **Authenticity & privacy:** Checks GPS, timestamp, and perceptual hash (`pHash`) reuse as confidence signals; strips EXIF metadata and blurs faces on public images.
- **Smart triage:** Classifies 5 categories (`pothole`, `drainage`, `garbage`, `streetlight`, `hazard`), merges duplicates within `50 m`, and ranks urgency with an explainable `0–10` score.
- **50 m geofenced field check-in:** Field staff tap **Start work** and **Work done** on mobile web; both require being within `50 m` of the pin (with logged supervisor override for GPS drift).
- **3-layer Proof-of-Fix:**
  1. Geotagged after-photo within `50 m`, taken after submission, unlocked only after **Work done**.
  2. AI re-check of the after-photo (flags doubts for human review; never closes or rejects alone).
  3. `72 h` citizen confirmation (**Fixed** / **Not fixed**). Reopens if `not_fixed >= fixed`; silence logs `Closed, unconfirmed`.
- **Accountability after closure:** Public **Fix Receipt** with QR code, **Vashi Ward** location history timeline and transparency view, SHA-256 hash-chained `audit_log`, `60`-day repair-failure warranty check (`<= 50 m`, same category), and one-click overdue grievance / RTI Act, 2005 PDF drafts.

## Priority scoring

Each factor is scored `0–10` (admin-configurable weights):

```text
Priority = 0.25 * Severity
         + 0.25 * PublicSafetyRisk
         + 0.15 * CivicImpact
         + 0.15 * SupportingReports
         + 0.10 * ComplaintAge
         + 0.10 * PhotoVerification
```

| Score | Band | SLA deadline |
| --- | --- | --- |
| `8.0 – 10.0` | Critical | `24 hours` |
| `6.0 – 7.9` | High | `3 days` |
| `4.0 – 5.9` | Medium | `7 days` |
| `< 4.0` | Low | `15 days` |

## Architecture

```text
Web / Telegram / WhatsApp (Twilio Sandbox)
        │
        ▼
PHP Web App & REST API  ──►  MySQL (source of truth + SHA-256 audit_log)
        │
        ▼ (5s timeout; queued if unavailable)
Python / Flask AI Service (CLIP zero-shot, embeddings, pHash, OpenCV/Pillow)
```

PHP always writes the complaint to MySQL first. AI suggests; authorised officials decide, and every override is logged.

## Twilio WhatsApp Sandbox notes (demo)

- Testers must send the sandbox `join <word>` phrase before messaging.
- Proactive status updates and `"Fixed?"` prompts require an active `24 h` session window.
- PHP downloads Twilio media server-side with Twilio credentials before passing files to Flask.
- **Telegram** remains the always-on channel alongside the sandbox demo.

## Tech stack

- **Backend:** PHP, REST APIs, MySQL
- **AI service:** Python, Flask, pretrained CLIP (zero-shot), Sentence-Transformers, perceptual hashing, OpenCV, Pillow
- **Frontend:** HTML, CSS, JavaScript, Bootstrap 5, Leaflet + OpenStreetMap, Chart.js
- **Integrations:** Telegram Bot API, Twilio WhatsApp Sandbox (demo), Overpass API (Vashi Ward context), browser Camera & Geolocation APIs, PDF generator
- **Hardware / IoT:** None (software only)

## Planned repo layout

```text
civix-ai/
├── web/          # PHP views, REST API, webhooks, SLA & audit logic
├── ai/           # Flask service (classification, dedup, re-check, privacy)
├── sql/          # MySQL schema & Vashi Ward demo seed data
├── .env.example  # Copy to .env (never commit tokens or DB credentials)
└── README.md
```

## Status

Active hackathon build for **Vashi Ward**. Model accuracy and duplicate/reuse metrics will be measured on a labeled test set and reported at the finale. Generated grievance and RTI letters are drafts for citizen review, not legal advice.

## Team

- **Team Leader: Durvesh Durgam
- **Member 1: Nirmayi Dhumal 
- **Member 2: Aarya Patil
- **Member 3: Shrutika Patil
- **Institute Mentor: we got none lol
