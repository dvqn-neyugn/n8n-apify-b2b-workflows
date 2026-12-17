# Zero-Proxy B2B Intelligence n8n Workflows (Powered by Apify)

Production-ready, secret-free **n8n v2 workflow templates** wired to deterministic, zero-proxy **Apify Store Actors** — no `$8/GB` residential proxies, no brittle HTML selectors, and runs cleanly inside Apify's **`$5/month` free credit tier**.

---

## Included Free Workflow (`workflows/`)

### `01-sec-form-d-funding-alerts.json` — Daily SEC EDGAR Form D Startup Funding Alerts
Automatically track newly funded US operating startups directly from official **SEC EDGAR Form D & Form D/A** XML filings:
- **Daily Schedule (`08:00 UTC`):** Computes a rolling 7-day UTC filing window automatically.
- **Operating Startups Only:** Passes `excludePooledFunds: true` and applies configurable `MIN_FUNDING_USD` thresholds so VC/PE/hedge funds never spam your feed.
- **Deterministic Deduplication:** Deduplicates by SEC `accessionNumber` and upserts clean rows into **Google Sheets**.
- **Real-Time Deal-Flow Alerts:** Posts formatted alerts (company, industry, amount raised, investor count, location, executives, direct `sec.gov` XML link) to **Telegram** and/or **Slack**.

---

## Step-by-Step n8n Import & Setup (Under 5 Minutes)

### 1. Import into n8n
1. Open your n8n instance (self-hosted Docker `n8nio/n8n:latest` v1.60+/v2 or n8n Cloud).
2. Click **Workflows → Add Workflow → Menu (`...`) → Import from File**.
3. Select `workflows/01-sec-form-d-funding-alerts.json`.

### 2. Configure Environment Variables (Zero Hardcoded Secrets)
Set these in your n8n `.env` / n8n Cloud Variables (or switch the HTTP Request node to n8n native **HTTP Header Auth** credentials):

| Variable | Required | Default / Example | Purpose |
|---|---|---|---|
| `APIFY_TOKEN` | Yes | Personal API Token from [Apify Console](https://console.apify.com/settings/integrations) | Bearer token for Apify Actor run |
| `MIN_FUNDING_USD` | Optional | `500000` | Minimum `totalAmountSoldUsd` threshold |
| `MAX_FORM_D_FILINGS` | Optional | `25` | Max SEC XML filings parsed per daily run (`1–50`) |
| `TELEGRAM_ALERT_CHAT_ID` | Optional | `-1001234567890` | Target Telegram chat/channel ID |

*(If you use self-hosted n8n and see `401 Unauthorized`, verify `N8N_BLOCK_ENV_ACCESS_IN_NODE=false` or replace the Bearer header with n8n's native Header Auth credential.)*

### 3. Prepare Your Google Sheet (`FundingFeed` Tab)
Create a Google Sheet with a tab named **`FundingFeed`** and paste these exact **Row 1 column headers** (matching column: `accessionNumber`):

| `accessionNumber` | `fileDate` | `entityName` | `industryGroup` | `totalAmountSoldUsd` | `totalOfferingAmountUsd` | `totalInvestors` | `location` | `leadExecutives` | `xmlUrl` |
|---|---|---|---|---|---|---|---|---|---|
| `0001999999-26-000001` | `2026-12-16` | `Veloce AI Labs Inc.` | `Other Technology` | `2500000` | `3000000` | `14` | `SAN FRANCISCO, CA` | `Linh Tran` | `https://www.sec.gov/Archives/edgar/data/1999999/000199999926000001/primary_doc.xml` |

Paste your Google Sheet ID into the **Upsert Startup Funding Sheet** node (`REPLACE_WITH_GOOGLE_SHEET_ID`), connect your Telegram and/or Slack credential (or disable whichever alert channel you don't use), and click **Execute Workflow** to test!

---

## Live Zero-Proxy Apify Store Actors (Pay-Per-Event)

Every workflow in this stack runs on our live, least-privilege (**Limited permissions**) Apify Store Actors — no proxy subscriptions required:

| Apify Store Actor | Live Link | Pricing (Pay-Per-Event) | Best For |
|---|---|---|---|
| **SEC EDGAR Form D MCP & Batch** | [apify.com/neyugn/sec-edgar-form-d-mcp](https://apify.com/neyugn/sec-edgar-form-d-mcp) | `$0.001`/start + `$0.005`/filing · `$0.002`/MCP call | VC deal-flow, B2B sales triggers, AI agent MCP tool |
| **Structured PDF & HTML Invoice Extractor** | [apify.com/neyugn/structured-pdf-invoice-extractor](https://apify.com/neyugn/structured-pdf-invoice-extractor) | `$0.001`/start + `$0.010`/invoice (`$0` on blank scans) | US/EU line-item parsing + `subtotal + tax == total` reconciliation |
| **Domain Intelligence & AI-GEO Auditor** | [apify.com/neyugn/domain-intel-geo-auditor](https://apify.com/neyugn/domain-intel-geo-auditor) | `$0.001`/start + `$0.008`/domain | Cloudflare DoH SPF/DMARC, TLS expiry, security headers, tech stack, `robots.txt` AI bots & `llms.txt` |

---

## Upgrade to the Full 3-Workflow Pro Pack (`$19`) or Custom Automation (`$85`)

- **Full 3-Workflow B2B Intelligence n8n Pro Pack (`$19` one-time on Whop):** Includes Workflow #1 **plus** two exclusive production webhook workflows and the complete Setup & `curl` Smoke-Test SOP:
  - **Workflow #2 — Automated PDF & HTML Invoice Reconciliation:** Accepts PDF URLs, inline HTML receipts, or Base64 PDFs, verifies accounting math, routes discrepancies & scanned PDFs (`needsOcr`) to Finance alerts, and logs clean rows to Google Sheets.
  - **Workflow #3 — B2B Lead Domain Security, Tech Stack & AI-GEO Enrichment:** Automatically filters free webmail (`gmail.com`, `outlook.com`, etc.), enriches corporate domains with SPF/DMARC, TLS, tech stack, and AI-GEO scores, upserts CRM/Sheets, and flags low-scoring leads.
  - **Get the `$19` 3-Workflow Pro Pack:** [whop.com/vibepreflight-c5i-pages-dev](https://whop.com/vibepreflight-c5i-pages-dev/)
- **Need a Custom n8n + Python FastAPI Webhook Pipeline (`$85` fixed-scope starter)?**
  - Book directly on **Contra (0% freelancer commission):** [Production n8n & Python FastAPI Webhook Automation ($85)](https://contra.com/s/Blcg2mF2-production-n8n-and-python-fast-api-webhook-automation?r=neyugn_phaux5iu)
  - Or instant checkout on **Whop:** [n8n & FastAPI Webhook Automation ($85)](https://whop.com/vibepreflight-c5i-pages-dev/n8n-fastapi-webhook-automation)

---

## License

MIT License — see [LICENSE](./LICENSE).
