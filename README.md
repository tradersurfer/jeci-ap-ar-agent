# AP/AR Management Agent

**Automated accounts payable and receivable agent for small business operators.** Ingests invoices, reconciles payments, generates aging reports, and sends client-facing summaries — zero manual entry.

$299/mo SaaS. Go High Level + Stripe backend. Railway-deployed.

---

## What It Does

```
Invoice arrives (email / upload / API)
          ↓
   Document Parser
   (extract vendor, amount, due date, line items)
          ↓
   Reconciliation Engine
   (match against bank feed / payment records)
          ↓
   Aging Classifier
   (Current / 30 / 60 / 90+ days)
          ↓
   ┌─────────────────────────────┐
   │  AP (Accounts Payable)      │
   │  ─ What you owe + when      │
   │  ─ Priority payment queue   │
   │  ─ Vendor summary           │
   └─────────────────────────────┘
   ┌─────────────────────────────┐
   │  AR (Accounts Receivable)   │
   │  ─ What clients owe you     │
   │  ─ Overdue flagging         │
   │  ─ Follow-up triggers       │
   └─────────────────────────────┘
          ↓
   Client-Facing Report (weekly/monthly)
   + GHL automation (follow-up sequences)
   + Slack/email alert for critical items
```

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Agent | Claude (Anthropic) |
| CRM / Automation | Go High Level (GHL) |
| Payments | Stripe Billing |
| Document Parsing | Claude Vision + custom extractor |
| Database | Supabase |
| Notifications | Slack, email (Resend) |
| Deployment | Railway |

---

## Features

- **Invoice ingestion** — email forward, file upload, or API push
- **Auto-reconciliation** — matches invoices to bank feed records
- **Aging report** — current / 30 / 60 / 90+ day buckets, auto-generated
- **AP priority queue** — surfaces what needs to be paid this week
- **AR follow-up triggers** — GHL sequences fire on overdue thresholds
- **Client summary reports** — clean PDF or email summary for each client
- **Multi-client support** — one deployment, multiple client accounts

---

## Pricing

| Tier | Price | Included |
|------|-------|---------|
| Starter | $299/mo | 1 entity, unlimited invoices |
| Growth | $499/mo | 3 entities, priority support |
| Enterprise | Custom | Unlimited entities, white-label |

---

## API

```
POST /api/invoices          — Ingest invoice (file or JSON)
GET  /api/invoices          — List all invoices
GET  /api/invoices/:id      — Invoice detail + status
POST /api/reconcile         — Trigger reconciliation run
GET  /api/aging             — Current aging report
GET  /api/aging/export      — Download aging report (PDF/CSV)
POST /api/clients           — Add client account
GET  /api/reports/weekly    — Generate weekly summary
POST /api/stripe/webhook    — Handle Stripe billing events
```

---

## Environment Variables

```
ANTHROPIC_API_KEY=
SUPABASE_URL=
SUPABASE_ANON_KEY=
STRIPE_SECRET_KEY=
STRIPE_WEBHOOK_SECRET=
GHL_API_KEY=
RESEND_API_KEY=
SLACK_WEBHOOK_URL=
```

---

## Setup

```bash
git clone https://github.com/tradersurfer/jeci-ap-ar-agent.git
cd jeci-ap-ar-agent
npm install
cp .env.example .env
npm run dev
```

Deploy to Railway:
```bash
railway login
railway init
railway up
```

---

## Status

🔄 **In active development** — invoice ingestion and aging report engine complete. GHL automation sequences and client portal in progress.

---

## Part of the JECI Group Stack

Built and maintained by [Adrian Jordan](https://github.com/tradersurfer) · [JECI Group](https://jecigroup.com)

**Related:** [`revenue-forecaster-agent`](https://github.com/tradersurfer/revenue-forecaster-agent) · [`jeci-dispute-agent`](https://github.com/tradersurfer/jeci-dispute-agent)

> *An accountant that runs 24/7 and never misses a due date.*
