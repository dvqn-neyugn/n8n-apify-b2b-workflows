# Zero-Proxy B2B Intelligence n8n Workflows (Powered by Apify)

Production-ready, secret-free **n8n v2 workflow templates** wired to deterministic, zero-proxy **Apify Store Actors** — no `$8/GB` residential proxies, no brittle HTML selectors, and runs cleanly inside Apify's **`$5/month` free credit tier**.

> **Quick Links:** [Free Workflow JSON](./workflows/01-sec-form-d-funding-alerts.json) · [Full 3-Workflow Pro Bundle ($19 on Whop)](https://whop.com/vibepreflight-c5i-pages-dev/b2b-intelligence-n8n-automation-bundle-3-workflows) · [Custom n8n + FastAPI Build ($85 on Contra)](https://contra.com/s/Blcg2mF2-production-n8n-and-python-fast-api-webhook-automation?r=neyugn_phaux5iu)

---

## Architecture — 3-Step Zero-Proxy Pipeline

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

---

## Included Free Workflow (`workflows/`)

### `01-sec-form-d-funding-alerts.json` — Daily SEC EDGAR Form D Startup Funding Alerts
Automatically track newly funded US operating startups directly from official **SEC EDGAR Form D & Form D/A** XML filings:
- **Daily Schedule (`08:00 UTC`):** Computes a rolling 7-day UTC filing window automatically.
- **Operating Startups Only:** Passes `excludePooledFunds: true` and applies configurable `MIN_FUNDING_USD` thresholds so VC/PE/hedge funds never spam your feed.
- **Deterministic Deduplication:** Deduplicates by SEC `accessionNumber` and upserts clean rows into **Google Sheets**.
- **Real-Time Deal-Flow Alerts:** Posts formatted alerts (company, industry, amount raised, investor count, location, executives, direct `sec.gov` XML link) to **Slack** and/or **Telegram**.

---

## 2-Minute n8n Import Guide

### 1. Import the Workflow JSON (30 seconds)
1. Open your n8n instance (self-hosted Docker `n8nio/n8n:latest` v1.60+/v2 or n8n Cloud).
2. Click **Workflows -> Add Workflow -> Menu (`...`) -> Import from File**.
3. Select `workflows/01-sec-form-d-funding-alerts.json`.

### 2. Add Your Apify Token & Optional Thresholds (45 seconds)
Set these in your n8n `.env` / n8n Cloud Variables (zero hardcoded secrets; or switch the HTTP Request node to n8n native **HTTP Header Auth** credentials):

| Variable | Required | Default / Example | Purpose |
|---|---|---|---|
| `APIFY_TOKEN` | Yes | Personal API Token from [Apify Console](https://console.apify.com/settings/integrations) | Bearer token for Apify Actor run (`$5/mo` free credits included) |
| `MIN_FUNDING_USD` | Optional | `500000` | Minimum `totalAmountSoldUsd` threshold |
| `MAX_FORM_D_FILINGS` | Optional | `25` | Max SEC XML filings parsed per daily run (`1–50`) |
| `TELEGRAM_ALERT_CHAT_ID` | Optional | `-1001234567890` | Target Telegram chat/channel ID |

*(Self-hosted tip: if you see `401 Unauthorized`, ensure `N8N_BLOCK_ENV_ACCESS_IN_NODE=false` or replace the Bearer header with n8n's native Header Auth credential.)*

### 3. Connect Google Sheets & Alert Channels (45 seconds)
Create a Google Sheet with a tab named **`FundingFeed`** and paste these exact **Row 1 column headers** (matching column: `accessionNumber`):

| `accessionNumber` | `fileDate` | `entityName` | `industryGroup` | `totalAmountSoldUsd` | `totalOfferingAmountUsd` | `totalInvestors` | `location` | `leadExecutives` | `xmlUrl` |
|---|---|---|---|---|---|---|---|---|---|
| `0001999999-26-000001` | `2026-12-16` | `Veloce AI Labs Inc.` | `Other Technology` | `2500000` | `3000000` | `14` | `SAN FRANCISCO, CA` | `Linh Tran` | `https://www.sec.gov/Archives/edgar/data/1999999/000199999926000001/primary_doc.xml` |

Replace `REPLACE_WITH_GOOGLE_SHEET_ID` in **Upsert Startup Funding Sheet**, connect your **Slack** (`REPLACE_WITH_SLACK_CHANNEL_ID`) and/or **Telegram** credentials (disable whichever alert channel you don't use), and click **Execute Workflow** to test immediately.

---

## Live Zero-Proxy Apify Store Actors (Pay-Per-Event)

Every workflow in this stack runs on our live, least-privilege (**Limited permissions**) Apify Store Actors — no proxy subscriptions required:

| Apify Store Actor | Live Link | Pricing (Pay-Per-Event) | Best For |
|---|---|---|---|
| **SEC EDGAR Form D MCP & Batch** | [apify.com/neyugn/sec-edgar-form-d-mcp](https://apify.com/neyugn/sec-edgar-form-d-mcp) | `$0.001`/start + `$0.005`/filing · `$0.002`/MCP call | VC deal-flow, B2B sales triggers, AI agent MCP tool |
| **Structured PDF & HTML Invoice Extractor** | [apify.com/neyugn/structured-pdf-invoice-extractor](https://apify.com/neyugn/structured-pdf-invoice-extractor) | `$0.001`/start + `$0.010`/invoice (`$0` on blank scans) | US/EU line-item parsing + `subtotal + tax == total` reconciliation |
| **Domain Intelligence & AI-GEO Auditor** | [apify.com/neyugn/domain-intel-geo-auditor](https://apify.com/neyugn/domain-intel-geo-auditor) | `$0.001`/start + `$0.008`/domain | Cloudflare DoH SPF/DMARC, TLS expiry, security headers, tech stack, `robots.txt` AI bots & `llms.txt` |

---

## Upgrade to the Full 3-Workflow Pro Bundle (`$19`) or Custom Build (`$85`)

### Full 3-Workflow B2B Intelligence n8n Automation Bundle (`$19` One-Time — Instant `.zip` Download)
Get all **3 production n8n v2 `.json` workflows** plus the complete **Setup & `curl` Smoke-Test SOP** on Whop:
- **Workflow #1 — SEC EDGAR Form D Startup Funding Alerts** *(included free in this repo)*
- **Workflow #2 — Automated PDF & HTML Invoice Reconciliation *(Pro Exclusive)*:** Accepts PDF URLs, inline HTML receipts, or Base64 PDFs via webhook, verifies `subtotal + tax == total` accounting math, routes discrepancies & scanned PDFs (`needsOcr`) to Finance alerts, and logs clean rows to Google Sheets.
- **Workflow #3 — B2B Lead Domain Security, Tech Stack & AI-GEO Enrichment *(Pro Exclusive)*:** Automatically rejects free webmail (`gmail.com`, `outlook.com`, etc.), enriches corporate domains with SPF/DMARC, TLS expiry, tech stack, HTTP security headers, and AI-GEO scores, upserts CRM/Sheets, and alerts sales on low-scoring accounts.
- **Instant Checkout (`$19` one-time):** [B2B Intelligence n8n Automation Bundle (3 Workflows)](https://whop.com/vibepreflight-c5i-pages-dev/b2b-intelligence-n8n-automation-bundle-3-workflows)

### Need a Custom n8n + Python FastAPI Webhook Pipeline (`$85` Fixed-Scope Starter)?
- **Book on Contra (0% freelancer commission):** [Production n8n & Python FastAPI Webhook Automation ($85)](https://contra.com/s/Blcg2mF2-production-n8n-and-python-fast-api-webhook-automation?r=neyugn_phaux5iu)
- **Instant Checkout on Whop:** [n8n & FastAPI Webhook Automation ($85)](https://whop.com/vibepreflight-c5i-pages-dev/n8n-fastapi-webhook-automation)

---

## License

MIT License — see [LICENSE](./LICENSE).
