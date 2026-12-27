# CONSENTGUARD & QuickLoan — End-to-End Working Prototype

**AI-Powered Financial Data Consent, Misuse Detection & Smart Permission Protection System**

Two connected applications sharing a single live SQLite database, deterministic 5-check rule engine, AI/NLP notice analyzer, pre-retrieval Smart Block gate, real-time SSE alert stream, and downloadable PDF/CSV/JSON compliance reports.

---

## Two Connected Applications

1. **Application 1 — QuickLoan (Demo Financial App)**
   - **Native Android Kotlin Project:** [`quickloan-android/`](quickloan-android/) — complete Gradle Kotlin DSL project ready for Android Studio (`ConsentGuardClient.kt`, `ActivityMonitor.kt`, `SmartBlocker.kt`, `SyntheticBankProvider.kt`, `ContactsProvider.kt`, `LocationProvider.kt`, `MainActivity.kt`).
   - **Live Connected Mobile App (Zero-Install):** `http://localhost:8000/quickloan` — faithful interactive mobile simulator calling the exact same live `POST /api/v1/enforce` endpoint so you can test both connected apps side-by-side immediately.

2. **Application 2 — CONSENTGUARD (Web Dashboard + Backend API)**
   - **Web Dashboard:** `http://localhost:8000/` — zero-build, offline-ready RegTech dashboard covering all 8 modules with live Canvas charts, PDF/TXT upload, AI/NLP extraction viewer, Consent Drift Matrix (`v1.0` vs `v2.0`), 5-Check Rule Engine Inspector, Review Queue, SHA-256 Audit Log, and PDF/CSV/JSON exports.
   - **OpenAPI Docs:** `http://localhost:8000/docs`

> **Framework note:** FastAPI + Uvicorn (already installed in Python 3.11 here) powers the backend instead of Flask, exposing identical REST/SQLite architecture plus built-in SSE streaming and OpenAPI docs.

---

## Quick Start (Windows)

```powershell
cd C:\Users\Lenovo\.gemini\antigravity\scratch\consentguard-suite
.\start.ps1
```

Or run directly:

```powershell
python -m uvicorn backend.main:app --host 0.0.0.0 --port 8000 --reload
```

### Optional: Enable Live Gemini API Extraction (Module 2)

By default, Module 2 runs a **transparent deterministic NLP fallback analyzer** with negation detection (clearly badged in the dashboard). To use the live Gemini API instead:

```powershell
$env:GEMINI_API_KEY="YOUR_GEMINI_KEY"
python -m uvicorn backend.main:app --host 0.0.0.0 --port 8000
```

---

## Running QuickLoan Native Android Kotlin App

1. Open `quickloan-android/` in **Android Studio**.
2. Sync Gradle (`compileSdk 35`, `minSdk 24`, Kotlin `2.0.0`, OkHttp `4.12.0`).
3. Ensure the CONSENTGUARD backend server is running on port `8000`.
4. Launch on an Android Emulator (default URL `http://10.0.2.2:8000` points straight to your host PC!). For a physical phone on the same Wi-Fi, edit the Server URL field inside QuickLoan to `http://<your-pc-lan-ip>:8000`.

---

## All 8 Modules Implemented

| Module | Implementation | Key Files |
|---|---|---|
| **M1 — Consent & Privacy Notice Management** | PDF/TXT upload, sample notices, consent versions, live category toggles, withdrawal & reactivation | `backend/main.py`, `backend/database.py`, `backend/pdf_service.py` |
| **M2 — AI Consent Analyzer** | Live Gemini API + deterministic NLP fallback with negation & ambiguity detection | `backend/analyzer.py` |
| **M3 — App Activity Monitor** | Instrumented Kotlin logger & live QuickLoan mobile simulator | `quickloan-android/.../ActivityMonitor.kt`, `web/js/quickloan.js` |
| **M4 — Data Normalization & Purpose Mapper** | Canonical aliases (`READ_CONTACTS` → `CONTACTS`, `BANK_TX_API` → `BANK_TRANSACTIONS`) & purpose compatibility groups | `backend/normalizer.py` |
| **M5 — Consent Comparison & Risk Engine** | Transparent 5-check deterministic rule engine returning `ALLOW` / `BLOCK` / `REVIEW` + risk score (0–100) | `backend/engine.py` |
| **M6 — Smart Permission Blocking Engine** | Pre-retrieval gate (`POST /api/v1/enforce`) refusing to invoke data readers when blocked | `SmartBlocker.kt`, `backend/main.py` |
| **M7 — Alert & Evidence Management** | Real-time SSE alerts, SHA-256 tamper-evident hashes, review queue, immutable audit logs | `backend/database.py`, `web/js/dashboard.js` |
| **M8 — Dashboard, Drift & Reporting** | KPI cards, Canvas charts, `v1.0` vs `v2.0` Consent Drift Matrix, downloadable PDF/CSV/JSON reports | `web/index.html`, `web/js/charts.js`, `backend/pdf_service.py` |

---

## 2-Minute Live Hackathon Demo Script

1. Open `http://localhost:8000/` (**CONSENTGUARD Dashboard**) and click **📱 Open QuickLoan Demo App** (or open `/quickloan` side-by-side).
2. In QuickLoan (`v2.0`), tap **Check Loan Eligibility** → `ALLOW` (synthetic bank statement loads, loan limit ₹3,50,000 shown).
3. Tap **Sync Contacts (Referral Promo)** → `BLOCK` pre-retrieval! Security Alert appears inside QuickLoan; live toast & alert appear immediately in CONSENTGUARD Dashboard.
4. Tap **Use Bank Tx for Ad Profiling** → `BLOCK` (**Purpose Mismatch** — even though bank data is allowed for loan eligibility, it is blocked for marketing!).
5. Tap **Verify GPS Location** → `REVIEW` (**Consent Drift** — new category in `v2.0` compared to `v1.0` baseline).
6. In CONSENTGUARD Dashboard → **Activity & Smart Block**, click **Inspect** on any event to show the 5-check rule trace and SHA-256 evidence hash. Approve or confirm block on the `REVIEW` event.
7. Go to **Consent Drift** tab to show the `v1.0` vs `v2.0` matrix, then click **⬇ PDF Report** to download a real compliance PDF report.
8. Go to **Notices & Consent**, toggle **Bank Transactions** off or click **Withdraw Consent**, and re-tap **Check Loan Eligibility** in QuickLoan to show it is now immediately **BLOCKED**!

---

## Automated Verification

```powershell
python tests\test_e2e.py
```

---

## Important Accuracy, Privacy & Platform Notes

- All bank transactions, contacts, and GPS coordinates in the demo are **synthetic test data**.
- CONSENTGUARD enforces Smart Blocking inside **integrated applications** (like QuickLoan Demo). An ordinary third-party Android app cannot silently revoke or inspect private data accesses made by unrelated apps.
- A mismatch or version drift flag is an **investigation signal**, not automatic proof of fraud or legal violation.
