# VeriFlow Verified FinDoc MCP Server (`com.veriflowstudio/verified-findoc-mcp`)

[![VeriFlow FinDoc MCP connector](https://glama.ai/mcp/connectors/com.veriflowstudio/verified-findoc-mcp/badges/score.svg)](https://glama.ai/mcp/connectors/com.veriflowstudio/verified-findoc-mcp)
[![MCP Registry](https://img.shields.io/badge/MCP_Registry-com.veriflowstudio%2Fverified--findoc--mcp-0f766e)](https://registry.modelcontextprotocol.io/v0/servers?search=com.veriflowstudio/verified-findoc-mcp)
[![MCPTRY Score](https://img.shields.io/badge/MCPTRY-97%2F100_%C2%B7_Security_A-2563eb)](https://mcptry.com/servers/com.veriflowstudio/verified-findoc-mcp)
[![Apify Store](https://img.shields.io/badge/Apify_Store-Verified_FinDoc_MCP-ea580c)](https://apify.com/veriflow/verified-findoc-api-mcp)
[![License: MIT](https://img.shields.io/badge/Docs_%26_Schemas-MIT-64748b.svg)](./LICENSE)

**Remote Streamable-HTTP Model Context Protocol (MCP) server & REST API** for deterministic bank statement, credit card bill, and B2B invoice parsing with **cent-level mathematical balance verification** (`Opening + Credits - Debits == Closing`) and ready-to-import **QuickBooks Web Connect (`.QBO`)**, **Xero / Money (`.OFX`)**, and **CSV/TSV** ledger exports.

- **Remote MCP Endpoint (Streamable HTTP)**: `https://api.veriflowstudio.com/mcp`
- **OpenAPI 3.0 Specification**: [`openapi.json`](./openapi.json) (`https://api.veriflowstudio.com/openapi.json`)
- **Official MCP Server Manifest**: [`server.json`](./server.json)
- **Data Retention**: **Zero-retention** stateless edge execution — financial text is processed ephemerally in RAM and never stored or used for model training.
- **Free Tier**: Instant unauthenticated deterministic preview (`standard_csv` / `sheets_tsv` + full cent-math verification proof, **0 LLM tokens**). Unlock unlimited rows and `.QBO` / `.OFX` / QuickBooks & Xero CSV exports via an HTTP `Authorization: Bearer VFAPI-...` key ([API Pricing & Keys](https://veriflowstudio.com/pricing#api)).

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

To unlock Pro formats (`.qbo`, `.ofx`, `quickbooks_csv`, `xero_csv`) and unlimited rows, pass your Bearer key:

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

## MCP Tools & Schemas

Querying `tools/list` on `https://api.veriflowstudio.com/mcp` exposes three read-only, idempotent financial verification tools:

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

## Glama MCP Connector & Verified Directory Listings

You can inspect tool schemas, review independent security scores, and test `com.veriflowstudio/verified-findoc-mcp` live in your browser before connecting it to your agent stack:

- **Glama MCP Connector Listing**: [glama.ai/mcp/connectors/com.veriflowstudio/verified-findoc-mcp](https://glama.ai/mcp/connectors/com.veriflowstudio/verified-findoc-mcp)
  - Browse every tool's input schema, annotations, and connector quality score
  - Test live JSON-RPC tool calls online using the [Glama MCP Inspector](https://glama.ai/mcp/inspector)
- **Official Model Context Protocol Registry**: [`com.veriflowstudio/verified-findoc-mcp`](https://registry.modelcontextprotocol.io/v0/servers?search=com.veriflowstudio/verified-findoc-mcp)
- **MCPTRY Independent Security & Quality Audit (`97/100 · Grade A`)**: [mcptry.com/servers/com.veriflowstudio/verified-findoc-mcp](https://mcptry.com/servers/com.veriflowstudio/verified-findoc-mcp)
- **Apify Store (Pay-Per-Event `$0.02/doc` Actor & Hosted MCP)**: [apify.com/veriflow/verified-findoc-api-mcp](https://apify.com/veriflow/verified-findoc-api-mcp)
- **Direct API Plans & Bearer Keys (`$15/mo` Starter · `$39/mo` Pro)**: [veriflowstudio.com/pricing#api](https://veriflowstudio.com/pricing#api)

---

## Repository Contents

| Path | Description |
| :--- | :--- |
| [`server.json`](./server.json) | Official MCP Registry `2025-12-11` server manifest (`com.veriflowstudio/verified-findoc-mcp`). |
| [`openapi.json`](./openapi.json) | OpenAPI `3.0.3` specification for `/v1/fin/parse`, `/v1/fin/verify-math`, and `/mcp` (compatible with Custom GPT Actions, Make.com, and OpenAPI SDK generators). |
| [`examples/n8n-veriflow-findoc-to-qbo.json`](./examples/n8n-veriflow-findoc-to-qbo.json) | Importable n8n workflow implementing an automated `mathCheck.verified` reconciliation gate prior to QuickBooks `.QBO` ledger emission. |
| [`LICENSE`](./LICENSE) | MIT License covering the documentation, schemas, and integration templates in this repository. |
