# Production B2B & Service-Business n8n Workflows (Zero-Proxy & Secret-Free)

Production-ready, secret-free **n8n v2 workflow templates** built for **US/UK/AU service businesses** and **B2B deal-flow automation** — featuring deterministic SHA-256 idempotency, strict `HTTP 400` validation gates, LLM heuristic fallback, `_ErrorLog` failure alerting, and zero-proxy Apify Store integrations.

> **Quick Links:** [Workflow #4: Missed-Call AI Qualification + Booking](./workflows/04-missed-call-lead-qualification-booking.json) · [Workflow #1: SEC Form D Funding Alerts](./workflows/01-sec-form-d-funding-alerts.json) · [Full 3-Workflow Pro Bundle ($19 on Whop)](https://whop.com/vibepreflight-c5i-pages-dev/b2b-intelligence-n8n-automation-bundle-3-workflows) · [Custom n8n + FastAPI Sprint (Contra, 0% Fee)](https://contra.com/s/Blcg2mF2-production-n8n-and-python-fast-api-webhook-automation?r=neyugn_phaux5iu)

---

## Featured Workflow #4 — Missed-Call & Form Lead Qualification + Calendar Booking

**File:** [`workflows/04-missed-call-lead-qualification-booking.json`](./workflows/04-missed-call-lead-qualification-booking.json)

Built for **US, UK, and AU service businesses** (HVAC, plumbing, electrical, dental, clinics, local trades, and agencies) that lose high-intent revenue whenever a phone call goes unanswered or a website form waits hours for a callback.

### Architecture — Idempotent AI Qualification, Booking & Error Recovery

```mermaid
flowchart LR
    W["1. Webhook Trigger (Missed Call / Web Form)"] --> N["2. Normalize E.164 + Timezone + SHA-256 Dedupe Key"]
    N --> V{"3. Valid Phone or Email?"}
    V -->|No| R400["Respond HTTP 400 ($0 LLM Spend)"]
    V -->|Yes| LLM["4. OpenAI JSON Schema Qualification ($env)"]
    LLM --> P["5. Parse AI JSON + Deterministic Fallback Heuristic"]
    P --> Q{"6. Qualified Lead?"}
    Q -->|Yes| CAL["7a. Cal.com / Calendar Booking Link"]
    CAL --> MSG["7b. Inject Booking URL + SMS / WhatsApp / Email"]
    MSG --> CRM1["7c. Upsert ServiceLeads CRM (Google Sheets)"]
    CRM1 --> R200Q["Respond HTTP 200 (Booked)"]
    Q -->|No| NUR["8a. Polite Nurture SMS / Email"]
    NUR --> CRM2["8b. Upsert ServiceLeads CRM (Nurture)"]
    CRM2 --> R200N["Respond HTTP 200 (Nurture)"]
    CAL -. Error .-> ERR["9. Error Handler (Slack/Telegram Alert + _ErrorLog Sheet -> HTTP 502)"]
    MSG -. Error .-> ERR
    NUR -. Error .-> ERR
```

### Key Production Guarantees
- **Strict `HTTP 400` Validation Gate:** Rejects payloads missing a valid phone number or email immediately — zero wasted OpenAI or SMS credits.
- **US / UK / AU Normalization + Pure-JS SHA-256 Idempotency:** Normalizes `(415) 555-0192` -> `+14155550192`, `07700 900123` -> `+447700900123`, `0412 345 678` -> `+61412345678`, infers market/timezone, and computes a deterministic pure-JS SHA-256 `idempotencyKey` (zero external `crypto` module imports required). Passed as `Idempotency-Key` header to Calendar & SMS APIs and used as the upsert key in Google Sheets so webhook retries never double-text or double-book a lead.
- **Zero-Drop AI Fallback Heuristic:** Calls OpenAI (`$env.OPENAI_API_KEY`, strict JSON schema returning `{qualified, score, recommended_slot_type, reply_sms}`). If the LLM API fails, times out, or returns invalid JSON, the workflow seamlessly falls back to a deterministic urgency/trade classifier (`qualificationSource: deterministic_fallback`) so emergency/high-intent callers still receive an instant booking link.
- **Observable Error Branch:** Any downstream Calendar, SMS, or Google Sheets failure (plus unhandled crashes via `Workflow Error Trigger`) posts to `$env.MANAGER_ALERT_WEBHOOK_URL` (Slack/Telegram), appends an audit row to `_ErrorLog`, and returns clean `HTTP 502` JSON.

### Workflow #4 Environment Variables & Sheet Schema

| Variable | Required | Default / Example | Purpose |
|---|---|---|---|
| `OPENAI_API_KEY` | Yes (fallback runs if unset) | OpenAI / OpenRouter API key | Structured JSON lead qualification (`{qualified, score, recommended_slot_type, reply_sms}`) |
| `OPENAI_MODEL` | Optional | `gpt-4o-mini` | Chat completion model ID |
| `OPENAI_BASE_URL` | Optional | `https://api.openai.com/v1` | Override for OpenRouter, Groq, or Azure OpenAI |
| `CAL_BOOKING_API_URL` | Yes | `https://api.cal.com/v2/booking-links` | Cal.com or Google Calendar booking endpoint |
| `CAL_API_KEY` | Yes | Cal.com / Calendar API key | Bearer token for booking link generation |
| `CAL_PUBLIC_BOOKING_URL` | Optional | `https://cal.com/your-service-team` | Fallback booking link base URL with pre-filled attendee params |
| `MESSAGING_WEBHOOK_URL` | Yes | Twilio / WhatsApp / Email relay URL | Sends instant qualified or nurture follow-up (`Idempotency-Key` header attached) |
| `MESSAGING_API_KEY` | Yes | Provider Bearer token | Auth header for outbound SMS/WhatsApp/Email |
| `MANAGER_ALERT_WEBHOOK_URL` | Yes | Slack Incoming Webhook / Telegram relay | Receives instant failure alerts |
| `BUSINESS_NAME` | Optional | `our team` | Brand name inserted into fallback & AI SMS copy |

**Google Sheets Tabs (`REPLACE_WITH_GOOGLE_SHEET_ID`):**
- **`ServiceLeads`** (matching column: `idempotencyKey`): `idempotencyKey`, `receivedAtUtc`, `sourceChannel`, `market`, `timezone`, `leadName`, `phoneE164`, `email`, `serviceType`, `urgencyLevel`, `qualified`, `score`, `recommendedSlotType`, `qualificationSource`, `bookingUrl`, `followUpStatus`, `replySms`, `rawMessage`
- **`_ErrorLog`** (append-only): `timestampUtc`, `errorId`, `failedNode`, `idempotencyKey`, `leadContact`, `sourceChannel`, `errorMessage`

---

## Included Free Workflow #1 — Daily SEC EDGAR Form D Startup Funding Alerts

**File:** [`workflows/01-sec-form-d-funding-alerts.json`](./workflows/01-sec-form-d-funding-alerts.json)

```mermaid
flowchart LR
    A["1. Schedule Trigger (Daily 08:00 UTC, 7-Day Window)"] --> B["2. Apify SEC Form D Actor (Zero-Proxy XML)"]
    B --> C["3. Filter Operating Startups & Dedupe"]
    C --> D{"Qualifying Rounds?"}
    D -->|Yes| E["Google Sheets Upsert (FundingFeed)"]
    E --> F["Slack Deal-Flow Alert"]
    E --> G["Telegram Deal-Flow Alert"]
    D -->|No| H["No-Op"]
```

Automatically track newly funded US operating startups directly from official **SEC EDGAR Form D & Form D/A** XML filings — runs cleanly inside Apify's **`$5/month` free credit tier** with zero proxies:
- **Daily Schedule (`08:00 UTC`):** Computes a rolling 7-day UTC filing window automatically.
- **Operating Startups Only:** Passes `excludePooledFunds: true` and applies configurable `MIN_FUNDING_USD` thresholds so VC/PE/hedge funds never spam your feed.
- **Deterministic Deduplication:** Deduplicates by SEC `accessionNumber` and upserts clean rows into **Google Sheets**.
- **Real-Time Deal-Flow Alerts:** Posts formatted alerts (company, industry, amount raised, investor count, location, executives, direct `sec.gov` XML link) to **Slack** and/or **Telegram**.

### 2-Minute n8n Import Guide (Workflow #1)

1. Open your n8n instance (`n8nio/n8n:latest` v1.60+/v2 or n8n Cloud) -> **Workflows -> Add Workflow -> Menu (`...`) -> Import from File** -> select `workflows/01-sec-form-d-funding-alerts.json` (or `workflows/04-missed-call-lead-qualification-booking.json`).
2. Set your environment variables (zero hardcoded secrets; on self-hosted n8n ensure `N8N_BLOCK_ENV_ACCESS_IN_NODE=false` or switch headers to native n8n **HTTP Header Auth** credentials):

| Variable | Required | Default / Example | Purpose |
|---|---|---|---|
| `APIFY_TOKEN` | Yes (Workflow #1) | Personal API Token from [Apify Console](https://console.apify.com/settings/integrations) | Bearer token for Apify Actor run (`$5/mo` free credits included) |
| `MIN_FUNDING_USD` | Optional | `500000` | Minimum `totalAmountSoldUsd` threshold |
| `MAX_FORM_D_FILINGS` | Optional | `25` | Max SEC XML filings parsed per daily run (`1–50`) |
| `TELEGRAM_ALERT_CHAT_ID` | Optional | `-1001234567890` | Target Telegram chat/channel ID |

3. Create a Google Sheet with a tab named **`FundingFeed`** and paste these exact **Row 1 column headers** (matching column: `accessionNumber`):

| `accessionNumber` | `fileDate` | `entityName` | `industryGroup` | `totalAmountSoldUsd` | `totalOfferingAmountUsd` | `totalInvestors` | `location` | `leadExecutives` | `xmlUrl` |
|---|---|---|---|---|---|---|---|---|---|
| `0001999999-26-000001` | `2026-12-16` | `Veloce AI Labs Inc.` | `Other Technology` | `2500000` | `3000000` | `14` | `SAN FRANCISCO, CA` | `Linh Tran` | `https://www.sec.gov/Archives/edgar/data/1999999/000199999926000001/primary_doc.xml` |

Replace `REPLACE_WITH_GOOGLE_SHEET_ID` in **Upsert Startup Funding Sheet**, connect your **Slack** (`REPLACE_WITH_SLACK_CHANNEL_ID`) and/or **Telegram** credentials, and click **Execute Workflow**.

---

## Live Zero-Proxy Apify Store Actors (Pay-Per-Event)

Every Apify-backed workflow in this stack runs on our live, least-privilege (**Limited permissions**) Apify Store Actors — no proxy subscriptions required:

| Apify Store Actor | Live Link | Pricing (Pay-Per-Event) | Best For |
|---|---|---|---|
| **SEC EDGAR Form D MCP & Batch** | [apify.com/neyugn/sec-edgar-form-d-mcp](https://apify.com/neyugn/sec-edgar-form-d-mcp) | `$0.001`/start + `$0.005`/filing · `$0.002`/MCP call | VC deal-flow, B2B sales triggers, AI agent MCP tool |
| **Structured PDF & HTML Invoice Extractor** | [apify.com/neyugn/structured-pdf-invoice-extractor](https://apify.com/neyugn/structured-pdf-invoice-extractor) | `$0.001`/start + `$0.010`/invoice (`$0` on blank scans) | US/EU line-item parsing + `subtotal + tax == total` reconciliation |
| **Domain Intelligence & AI-GEO Auditor** | [apify.com/neyugn/domain-intel-geo-auditor](https://apify.com/neyugn/domain-intel-geo-auditor) | `$0.001`/start + `$0.008`/domain | Cloudflare DoH SPF/DMARC, TLS expiry, security headers, tech stack, `robots.txt` AI bots & `llms.txt` |

---

## Upgrade to the Full Pro Bundle (`$19`) or Custom n8n Build

### Full 3-Workflow B2B Intelligence n8n Automation Bundle (`$19` One-Time — Instant `.zip` Download)
Get all **3 production B2B Intelligence n8n v2 `.json` workflows** plus the complete **Setup & `curl` Smoke-Test SOP** on Whop:
- **Workflow #1 — SEC EDGAR Form D Startup Funding Alerts** *(included free in this repo)*
- **Workflow #2 — Automated PDF & HTML Invoice Reconciliation *(Pro Exclusive)*:** Accepts PDF URLs, inline HTML receipts, or Base64 PDFs via webhook, verifies `subtotal + tax == total` accounting math, routes discrepancies & scanned PDFs (`needsOcr`) to Finance alerts, and logs clean rows to Google Sheets.
- **Workflow #3 — B2B Lead Domain Security, Tech Stack & AI-GEO Enrichment *(Pro Exclusive)*:** Automatically rejects free webmail (`gmail.com`, `outlook.com`, etc.), enriches corporate domains with SPF/DMARC, TLS expiry, tech stack, HTTP security headers, and AI-GEO scores, upserts CRM/Sheets, and alerts sales on low-scoring accounts.
- **Instant Checkout (`$19` one-time):** [B2B Intelligence n8n Automation Bundle (3 Workflows)](https://whop.com/vibepreflight-c5i-pages-dev/b2b-intelligence-n8n-automation-bundle-3-workflows)

### Need a Custom n8n + Python FastAPI Webhook Pipeline or White-Label Client Build?
- **Book on Contra (0% freelancer commission / milestone escrow):** [Production n8n & Python FastAPI Webhook Automation](https://contra.com/s/Blcg2mF2-production-n8n-and-python-fast-api-webhook-automation?r=neyugn_phaux5iu)
- **Instant Checkout on Whop:** [n8n & FastAPI Webhook Automation ($85)](https://whop.com/vibepreflight-c5i-pages-dev/n8n-fastapi-webhook-automation)

---

## License

MIT License — see [LICENSE](./LICENSE).
