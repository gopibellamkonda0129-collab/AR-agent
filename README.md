# AR Agent

**Gopi Bellamkonda** · AI-powered receivables assistant for B2B finance teams

AR Agent analyzes messy accounts-receivable ledgers and inbox threads to explain why invoices are overdue, who owns the next step, and what action should be taken. It is designed around evidence-based triage: no promise dates, disputes, or approval blockers are invented.

## Overview

The project includes two implementations:

- `ar_agent/` — a Flask prototype for file-upload triage and draft email generation.
- `v1/` — a FastAPI backend, Next.js dashboard, demo workspace, and pilot-readiness QA report.

The current demo mode runs end-to-end with synthetic data and requires no external credentials.

## Capabilities

- Normalizes CSV, Excel, PDF, Word, and text ledgers into one AR schema.
- Classifies process status such as `po_pending`, `approval_pending`, `disputed`, `payment_promised`, and `payment_overdue`.
- Matches inbox messages to customers and invoices and extracts verified promises, disputes, wrong-PO replies, approval blockers, and bounces.
- Builds a prioritized action queue with owner, risk score, and source-email evidence.
- Drafts reminder, dispute, PO, and missed-promise emails using verified facts only.
- Keeps sending human-gated; outbound email requires explicit configuration and approval.
- Forecasts expected cash from confirmed promises and ledger buckets.

## Repository layout

- `README.md` — project overview and quickstart
- `.gitignore` — excludes local environments and generated artifacts
- `ar_agent/` — Flask prototype, loaders, templates, tests, and sample files
- `v1/` — FastAPI backend, Next.js dashboard, demo seed, and `QA_REPORT.md`

## Quickstart: demo mode

### Backend

```bash
cd v1/backend
python -m venv .venv
.venv\Scripts\activate        # macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
set AR_DEMO=1                 # macOS/Linux: export AR_DEMO=1
python -m uvicorn app:app --reload --port 8000
```

Open `http://localhost:8000` for the API and static dashboard.

### Dashboard dev server, optional

```bash
cd v1/frontend/dashboard
npm install
npm run dev
```

### Flask prototype, optional

```bash
cd ar_agent
pip install -r requirements.txt
python app.py
```

## Configuration

| Variable | Default | Purpose |
|---|---|---|
| `AR_DEMO` | `1` | Uses bundled synthetic data when enabled |
| `SUPABASE_URL` / `SUPABASE_KEY` | — | Live persistence credentials |
| `OPENAI_API_KEY` | — | Optional LLM-assisted email analysis |
| `GMAIL_CLIENT_SECRET` / `OUTLOOK_CLIENT_SECRET` | — | OAuth inbox connection |
| `AR_SYNC_INTERVAL` | `300` | Background inbox poll interval in seconds |
| `AR_ALLOW_SEND` | `0` | Enables approved outbound sending when set to `1` with SMTP credentials |
| `AR_SMTP_HOST/PORT/USER/PASSWORD` | — | Outgoing mail configuration |
| `AR_SENDER_NAME` / `AR_SENDER_EMAIL` | — | Draft signature |

## Tests

```bash
cd v1/backend && python test_backend.py
cd ../../ar_agent && python test_formats.py && python test_pipeline.py && python test_pack.py
```

See `v1/QA_REPORT.md` for the latest pilot-readiness assessment.

## Deployment notes

Before any public pilot:

- Put the dashboard and API behind authentication; the current API is single-tenant.
- Restrict CORS to the dashboard origin.
- Use managed secrets and real credentials instead of demo/in-memory state.

## Author

**Gopi Bellamkonda**
