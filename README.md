# VeriFlow Verified FinDoc MCP Server (`com.veriflowstudio/verified-findoc-mcp`)

[![VeriFlow FinDoc MCP connector](https://glama.ai/mcp/connectors/com.veriflowstudio/verified-findoc-mcp/badges/score.svg)](https://glama.ai/mcp/connectors/com.veriflowstudio/verified-findoc-mcp)
[![MCP Registry](https://img.shields.io/badge/MCP_Registry-com.veriflowstudio%2Fverified--findoc--mcp-0f766e)](https://registry.modelcontextprotocol.io/v0/servers?search=com.veriflowstudio/verified-findoc-mcp)
[![MCPTRY Score](https://img.shields.io/badge/MCPTRY-97%2F100_%C2%B7_Security_A-2563eb)](https://mcptry.com/servers/com.veriflowstudio/verified-findoc-mcp)
[![Apify Store](https://img.shields.io/badge/Apify_Store-Verified_FinDoc_MCP-ea580c)](https://apify.com/veriflow/verified-findoc-api-mcp)
[![License: MIT](https://img.shields.io/badge/Docs_%26_Schemas-MIT-64748b.svg)](./LICENSE)

**Remote Streamable-HTTP Model Context Protocol (MCP) server & REST API** for deterministic bank statement, credit card bill, and B2B invoice parsing with **cent-level mathematical balance verification** (`Opening + Credits - Debits == Closing`), ready-to-import **QuickBooks Web Connect (`.QBO`)** & **Xero (`.OFX`)** exports, and deterministic **Schema.org Product JSON-LD / AI-Shopping SEO auditing**.

- **Remote MCP Endpoint (Streamable HTTP)**: `https://api.veriflowstudio.com/mcp` *(4 deterministic tools · 3 workflow prompts · 2 reference resources)*
- **OpenAPI 3.0 Specification**: [`openapi.json`](./openapi.json) (`https://api.veriflowstudio.com/openapi.json`)
- **AI / LLM Discovery Index**: [`llms.txt`](https://veriflowstudio.com/llms.txt) · [`llms-full.txt`](https://veriflowstudio.com/llms-full.txt)
- **Official MCP Server Manifest**: [`server.json`](./server.json)
- **Data Retention**: **Zero-retention** stateless edge execution — financial text is processed ephemerally in RAM and never stored or used for model training.

---

## Free Preview vs. Full Ledger Unlock (`VFAPI` / `$19` 30-Day Pass)

You can connect to `https://api.veriflowstudio.com/mcp` **immediately with zero signup or API key**. When you need unlimited rows per statement, `.QBO` / `.OFX` exports, or 12-month batch reconciliation, pass an `Authorization: Bearer <KEY>` header:

| Tier | Auth Header | Row & Format Access | Price & Instant Key Delivery |
| :--- | :--- | :--- | :--- |
| **Free Deterministic Preview** | *None required* | Up to **15 rows/doc**, `standard_csv` & `sheets_tsv`, full `$0.01` balance math proof, `verify_statement_balance_math`, and `audit_ecommerce_product_seo` (**0 LLM tokens**) | **$0** — live right now |
| **Tax-Season 30-Day Pass (`VFPASS`)** | `Bearer VFPASS-...` | **Unlimited rows**, `.QBO`, `.OFX`, QuickBooks/Xero CSV, zero-retention scanned PDF OCR + unlocks the [24-PDF Browser Annual Batch Merger](https://veriflowstudio.com/) & Chrome/Edge Clippers | **$19 one-time** *(non-recurring, expires in 30 days)* → **[Get 30-Day Pass](https://veriflowstudio.com/pricing)** |
| **FinDoc API Starter / Pro (`VFAPI`)** | `Bearer VFAPI-...` | **500 docs/mo** (`$15/mo`) or **2,500 docs/mo** (`$39/mo`), unlimited rows, all `.QBO`/`.OFX`/CSV formats & zero-retention Vision OCR fallback | **$15 / mo** or **$39 / mo** → **[Get `VFAPI` Key](https://veriflowstudio.com/pricing#api)** |
| **Apify Pay-Per-Event** | Apify Token | Serverless pay-per-document Actor & hosted MCP (`$0.02 / doc`, no monthly commitment) | **$0.02 / doc** → **[Run on Apify Store](https://apify.com/veriflow/verified-findoc-api-mcp)** |

> **30-Day Self-Serve Refund Guarantee & Lost Key Recovery**: Instant 24/7 self-serve magic-link refunds at [veriflowstudio.com/refund](https://veriflowstudio.com/refund) and 1-click key resend via **"Lost Key?"** on [veriflowstudio.com](https://veriflowstudio.com/).

---

## Why Deterministic Cent-Math Beats Raw LLM Prompting

Prompting a general-purpose LLM to convert a multi-page PDF bank or credit card statement directly into CSV or `.QBO` routinely introduces silent accounting corruption:
1. **Floating-point & token arithmetic drift** (`0.1 + 0.2 !== 0.3` or transposed digits on dense tables).
2. **Sign-flip ambiguity** between depository checking statements (`debit = negative`) and credit card statements (`charge = outflow`, `payment/credit = inflow`).
3. **Dropped rows across page breaks** where headers/footers interrupt transaction tables.

VeriFlow enforces **64-bit integer-cent arithmetic** across every extracted line item before allowing an accounting export downstream:

```text
OpeningBalanceCents + Σ(CreditCents) - Σ(DebitCents) == ClosingBalanceCents
```

- Every monetary value is normalized strictly into integer cents (e.g., `$1,250.45` → `125045`).
- Both **period summary reconciliation** (`Opening + Credits - Debits == Closing`) and **row-by-row running-balance chain checks** (`Row[i-1].runningBalanceCents + creditCents - debitCents == Row[i].runningBalanceCents`) are evaluated deterministically down to `$0.01` (`1 cent`).
- If `discrepancyCents !== 0`, `mathCheck.verified` returns `false` with the exact cent delta and formula breakdown so your agent, n8n workflow, or bookkeeper holds the batch instead of importing corrupted numbers into QuickBooks or Xero.

---

## Quickstart: Connect to `https://api.veriflowstudio.com/mcp`

No local server installation, Docker container, or Python/Node runtime is required for native Streamable-HTTP clients.

### 1. Cursor (`.cursor/mcp.json`)

Add to `.cursor/mcp.json` in your workspace (or global Cursor MCP settings):

```json
{
  "mcpServers": {
    "veriflow-findoc": {
      "url": "https://api.veriflowstudio.com/mcp"
    }
  }
}
```

To unlock Pro formats (`.qbo`, `.ofx`, `quickbooks_csv`, `xero_csv`) and unlimited rows, pass your `VFAPI-...`, `VFPASS-...`, or `VFPRO-...` Bearer key:

```json
{
  "mcpServers": {
    "veriflow-findoc": {
      "url": "https://api.veriflowstudio.com/mcp",
      "headers": {
        "Authorization": "Bearer VFAPI-YOUR-KEY"
      }
    }
  }
}
```

### 2. Claude Desktop (`claude_desktop_config.json`)

In Claude Desktop **Settings → Connectors → Add Custom Connector**, enter:
- **Remote MCP Server URL**: `https://api.veriflowstudio.com/mcp`

Or via `claude_desktop_config.json` using `mcp-remote`:

```json
{
  "mcpServers": {
    "veriflow-findoc": {
      "command": "npx",
      "args": [
        "-y",
        "mcp-remote",
        "https://api.veriflowstudio.com/mcp"
      ]
    }
  }
}
```

*(With an optional Bearer token: add `"--header", "Authorization: Bearer VFAPI-YOUR-KEY"` to `args`.)*

### 3. Windsurf (`~/.codeium/windsurf/mcp_config.json`)

```json
{
  "mcpServers": {
    "veriflow-findoc": {
      "serverUrl": "https://api.veriflowstudio.com/mcp",
      "headers": {
        "Authorization": "Bearer VFAPI-YOUR-KEY"
      }
    }
  }
}
```

*(Omit `headers` to use the free zero-auth deterministic preview tier.)*

### 4. n8n (AI Agent `MCP Client Tool` + Ready-to-Import Workflow)

- **Native n8n MCP Client Tool Node**:
  - **Transport**: `HTTP Streamable`
  - **MCP Endpoint URL**: `https://api.veriflowstudio.com/mcp`
  - **Authentication**: Header Auth (`Authorization: Bearer VFAPI-YOUR-KEY`) or `None` for free preview.
- **Deterministic Webhook → Audit Gate → QuickBooks (`.QBO`) Workflow**:
  - Import [`examples/n8n-veriflow-findoc-to-qbo.json`](./examples/n8n-veriflow-findoc-to-qbo.json) directly into n8n (`Workflows → Import from File`). It routes `mathCheck.verified === true` batches to QuickBooks ledger output and quarantines any `$0.01+` discrepancy for human review.

### 5. Make.com (MCP Client / HTTP Module)

- **Make MCP Integration**: Connect directly to `https://api.veriflowstudio.com/mcp` over Streamable HTTP.
- **Make HTTP Module (`Make a request`)**:
  - **URL**: `https://api.veriflowstudio.com/v1/fin/parse`
  - **Method**: `POST`
  - **Headers**: `Content-Type: application/json` (and optional `Authorization: Bearer VFAPI-YOUR-KEY`)
  - **Body**:
    ```json
    {
      "statementText": "Opening Balance 1,000.00\n2026-12-01 STRIPE PAYOUT +250.00 1,250.00\n2026-12-02 AWS CLOUD -49.99 1,200.01\nEnding Balance 1,200.01",
      "defaultCurrency": "USD",
      "exportFormats": ["standard_csv", "qbo", "ofx"]
    }
    ```

---

## MCP Tools, Prompts & Resources

Querying `tools/list` on `https://api.veriflowstudio.com/mcp` exposes **four** read-only, idempotent verification tools (plus **3 workflow `prompts`** and **2 reference `resources`**):

### 1. `parse_and_verify_financial_document` *(Financial Statement & Invoice Parser / `parse_financial_statement`)*

Deterministically parses extracted PDF bank statement, credit card bill, or invoice text into integer-cent transactions, runs `Opening + Credits - Debits == Closing` + running-balance verification, and optionally emits accounting exports.

```json
{
  "name": "parse_and_verify_financial_document",
  "inputSchema": {
    "type": "object",
    "additionalProperties": false,
    "required": ["statementText"],
    "properties": {
      "statementText": {
        "type": "string",
        "description": "Extracted plain text from a digital PDF bank statement, credit card bill, or B2B invoice (including line items and optional opening/closing balance lines)."
      },
      "defaultCurrency": {
        "type": "string",
        "description": "Optional 3-letter ISO 4217 currency code fallback (e.g., \"USD\", \"EUR\", \"GBP\", \"TWD\"). Defaults to \"USD\"."
      },
      "exportFormats": {
        "type": "array",
        "items": {
          "type": "string",
          "enum": [
            "standard_csv",
            "sheets_tsv",
            "qbo",
            "ofx",
            "quickbooks_csv",
            "xero_csv",
            "json"
          ]
        }
      }
    }
  }
}
```

### 2. `verify_statement_balance_math` *(Zero-Hallucination Balance Audit / `verify_statement_math`)*

Audits an array of AI- or OCR-extracted transactions against declared opening/closing balances and printed running balances down to `$0.01` (`1 cent`) to catch hallucinated amounts, flipped signs, or dropped rows before ledger import.

```json
{
  "name": "verify_statement_balance_math",
  "inputSchema": {
    "type": "object",
    "required": ["transactions"],
    "properties": {
      "currency": {
        "type": "string",
        "description": "3-letter ISO currency code (default USD)."
      },
      "startingBalanceCents": {
        "type": "integer",
        "description": "Optional declared opening balance in integer cents (e.g., 125000 for $1,250.00)."
      },
      "endingBalanceCents": {
        "type": "integer",
        "description": "Optional declared closing balance in integer cents."
      },
      "transactions": {
        "type": "array",
        "items": {
          "type": "object",
          "required": ["date", "description"],
          "properties": {
            "date": { "type": "string", "description": "Transaction date (YYYY-MM-DD)." },
            "description": { "type": "string", "description": "Payee or line item description." },
            "debitCents": { "type": "integer", "description": "Outflow/charge in positive integer cents." },
            "creditCents": { "type": "integer", "description": "Inflow/deposit in positive integer cents." },
            "amountCents": { "type": "integer", "description": "Signed integer cents (credit - debit)." },
            "runningBalanceCents": { "type": "integer", "description": "Optional printed row running balance in cents." }
          }
        }
      }
    }
  }
}
```

### 3. `export_accounting_ledger` *(Direct `.QBO` / `.OFX` / CSV Exporter)*

Converts statement text directly into a ready-to-import QuickBooks Web Connect (`.QBO` with deterministic `FITID` deduplication), Xero (`.OFX`), QuickBooks Online 4-column CSV, Xero Bank Feed CSV, Standard UTF-8 CSV, or Google Sheets TSV payload paired with its cent-level reconciliation proof.

```json
{
  "name": "export_accounting_ledger",
  "inputSchema": {
    "type": "object",
    "additionalProperties": false,
    "required": ["statementText", "format"],
    "properties": {
      "statementText": { "type": "string" },
      "format": {
        "type": "string",
        "enum": ["standard_csv", "sheets_tsv", "qbo", "ofx", "quickbooks_csv", "xero_csv"]
      },
      "dateFormat": { "type": "string", "enum": ["ISO", "US", "SLASH"] },
      "acctId": { "type": "string" },
      "acctType": { "type": "string", "enum": ["CHECKING", "CREDITLINE"] }
    }
  }
}
```

### 4. `audit_ecommerce_product_seo` *(Deterministic Shopify & E-Com Product JSON-LD + Alt-Text Auditor)*

Audits raw product HTML (or fetches a live `https://` product URL) with **0 LLM tokens** to detect:
- Missing or malformed Schema.org `Product` JSON-LD blocks
- **Conflicting duplicate `Product` JSON-LD nodes without a shared `@id`** (common when themes and legacy SEO apps both inject snippets)
- Bare-string `Offer.availability` errors (e.g. `"in stock"` instead of `"https://schema.org/InStock"`)
- Missing/filename-only image `alt` attributes & suboptimal meta title/description lengths, returning ready-to-paste repaired JSON-LD and Alt-Text fixes.

```json
{
  "name": "audit_ecommerce_product_seo",
  "inputSchema": {
    "type": "object",
    "additionalProperties": false,
    "properties": {
      "url": {
        "type": "string",
        "description": "Public https:// e-commerce or Shopify product page URL to fetch and audit."
      },
      "html": {
        "type": "string",
        "description": "Optional raw HTML source of the product page (for offline / zero-fetch auditing)."
      },
      "locale": {
        "type": "string",
        "enum": ["en", "zh-TW"]
      }
    }
  }
}
```

### Built-in MCP `prompts` & `resources`

- **`prompts/list`**:
  1. `reconcile_bank_statement_to_qbo` — Step-by-step zero-drift QuickBooks `.QBO` / Xero `.OFX` reconciliation prompt.
  2. `audit_ocr_ledger_math` — Pre-import balance integrity audit gate for OCR/LLM-extracted transaction JSON.
  3. `audit_shopify_product_chatgpt_shopping` — ChatGPT Shopping & Google Merchant JSON-LD + Alt-Text audit prompt.
- **`resources/list`**:
  1. `veriflow://docs/ledger-formats-and-math-gate` — Supported export formats, `FITID` deduplication rules, and integer-cent invariant specification.
  2. `veriflow://docs/api-pricing-and-auth` — Free tier limits, Bearer authentication (`VFAPI` / `VFPASS` / `VFPRO`), and zero-retention guarantees.

---

## Live `curl` Verification (Zero Auth Required)

Test the MCP Streamable-HTTP handshake or call `verify_statement_balance_math` directly from any terminal:

```bash
curl -sS -X POST https://api.veriflowstudio.com/mcp \
  -H "Content-Type: application/json" \
  -d '{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "tools/call",
    "params": {
      "name": "verify_statement_balance_math",
      "arguments": {
        "currency": "USD",
        "startingBalanceCents": 100000,
        "endingBalanceCents": 120001,
        "transactions": [
          { "date": "2026-12-01", "description": "STRIPE PAYOUT", "creditCents": 25000, "debitCents": 0, "runningBalanceCents": 125000 },
          { "date": "2026-12-02", "description": "AWS CLOUD", "creditCents": 0, "debitCents": 4999, "runningBalanceCents": 120001 }
        ]
      }
    }
  }'
```

---

## Official VeriFlow Ecosystem & Verified Directory Listings

- **Web 24-PDF Annual Batch Workbench (100% Client-Side RAM)**: [veriflowstudio.com](https://veriflowstudio.com/)
- **Free E-Com Product URL AI-SEO Checker**: [veriflowstudio.com/ecom-audit](https://veriflowstudio.com/ecom-audit)
- **Glama MCP Connector Listing (`Grade A`)**: [glama.ai/mcp/connectors/com.veriflowstudio/verified-findoc-mcp](https://glama.ai/mcp/connectors/com.veriflowstudio/verified-findoc-mcp)
- **Official Model Context Protocol Registry**: [`com.veriflowstudio/verified-findoc-mcp`](https://registry.modelcontextprotocol.io/v0/servers?search=com.veriflowstudio/verified-findoc-mcp)
- **MCPTRY Security & Quality Audit (`97/100 · Grade A`)**: [mcptry.com/servers/com.veriflowstudio/verified-findoc-mcp](https://mcptry.com/servers/com.veriflowstudio/verified-findoc-mcp)
- **Apify Store (`$0.02/doc` Actor & Hosted MCP)**: [apify.com/veriflow/verified-findoc-api-mcp](https://apify.com/veriflow/verified-findoc-api-mcp)
- **Google Workspace Marketplace Sheets Add-on (`5.0★`)**: [VeriFlow Doc2Sheet Accounting](https://workspace.google.com/marketplace/app/veriflow_doc2sheet_accounting/897435039562)
- **Shopify App Store (20 Free Product Fixes)**: [VeriFlow AI SEO & Alt Guard](https://apps.shopify.com/veriflow-ai-seo-alt-guard)
- **Browser Side-Panel Extensions**:
  - Statement & Table Clipper: [Chrome Web Store](https://chromewebstore.google.com/detail/veriflow-statement-table/cdmhcpjhobjcchindagnbdecmgoedmid) · [Microsoft Edge Add-ons](https://microsoftedge.microsoft.com/addons/detail/acemdkgecgajafkgjpojmkokhklpijgd)
  - E-Com AI-SEO & Schema Auditor: [Chrome Web Store](https://chromewebstore.google.com/detail/veriflow-e-com-ai-seo-sch/kchhgjcegkabpafjcmmkgocjhcmmphkh) · [Microsoft Edge Add-ons](https://microsoftedge.microsoft.com/addons/detail/jgjejcgepijikdgeeokkkabojkhbnlid)

---

## Repository Contents

| Path | Description |
| :--- | :--- |
| [`server.json`](./server.json) | Official MCP Registry `2025-12-11` server manifest (`com.veriflowstudio/verified-findoc-mcp`). |
| [`openapi.json`](./openapi.json) | OpenAPI `3.0.3` specification for `/v1/fin/parse`, `/v1/fin/verify-math`, and `/mcp` (compatible with Custom GPT Actions, Make.com, and OpenAPI SDK generators). |
| [`examples/n8n-veriflow-findoc-to-qbo.json`](./examples/n8n-veriflow-findoc-to-qbo.json) | Importable n8n workflow implementing an automated `mathCheck.verified` reconciliation gate prior to QuickBooks `.QBO` ledger emission. |
| [`LICENSE`](./LICENSE) | MIT License covering the documentation, schemas, and integration templates in this repository. |
