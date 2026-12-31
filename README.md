# Postlane MCP Server

[![Postlane MCP connector](https://glama.ai/mcp/connectors/com.usepostlane/postlane/badges/score.svg)](https://glama.ai/mcp/connectors/com.usepostlane/postlane)
[![Add to Claude](https://img.shields.io/badge/Add_to-Claude-D97757?logo=claude&logoColor=white)](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Postlane&connectorUrl=https%3A%2F%2Fusepostlane.com%2Fmcp)

[Postlane](https://usepostlane.com) prints a PDF or typed letter and mails it on paper by **USPS First-Class Mail** or **USPS Certified Mail** (with optional electronic return receipt) to any US address in the 50 states and Washington, DC.

Paper mail, not email. No account, no signup, and no API key.

## Remote Endpoints

| Interface | URL | Notes |
| --- | --- | --- |
| Remote MCP (Streamable HTTP) | `https://usepostlane.com/mcp` | No connection auth. Person approves and pays each order on Stripe Checkout. |
| Remote MCP for Agent Payments | `https://usepostlane.com/mcp/agents` | Same tools plus Stripe MPP / x402 machine payments and standing permissions with spending limits. |
| REST API (OpenAPI 3.1) | `https://usepostlane.com/openapi.json` | Direct HTTP endpoints under `/v1/`. |
| Personal Agent Protocol (Poppy 1.0) | `https://usepostlane.com/.well-known/poppy.json` | Discovery manifest for personal agents. |
| LLM Reference | `https://usepostlane.com/llms.txt` | Compact workflow and tool reference. |
| Agent Documentation | `https://usepostlane.com/docs` | Full tool list, flow, and practical details. |

Browser agents can also call Postlane tools directly through **WebMCP** (`document.modelContext`) on `usepostlane.com`.

## Quick Setup

### Claude.ai and Claude Desktop

Use the [Add to Claude](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Postlane&connectorUrl=https%3A%2F%2Fusepostlane.com%2Fmcp) link, or go to **Settings -> Connectors -> Add custom connector** and enter:

- **Name:** `Postlane`
- **URL:** `https://usepostlane.com/mcp`

### Claude Code

```bash
claude mcp add --transport http postlane https://usepostlane.com/mcp
```

### Cursor, VS Code, Windsurf, and other `mcp.json` clients

```json
{
  "mcpServers": {
    "postlane": {
      "url": "https://usepostlane.com/mcp"
    }
  }
}
```

### Install as an Agent Skill

This repository includes an installable `SKILL.md` for Claude Code, Codex, Cursor, Gemini CLI, and other skill-compatible agents:

```bash
npx skills add tameravci/postlane-mcp
```

## Tools

### Core tools (`/mcp` and `/mcp/agents`)

| Tool | What it does |
| --- | --- |
| `get_capabilities` | Returns supported formats, US coverage, exact prices, payment methods, and live/test/demo mode. |
| `find_recipient` | Searches a checked directory of mailing addresses for credit bureau disputes, freezes, fraud alerts, card disputes, debt collectors, CFPB, and HHS, with source URLs and check dates. |
| `verify_address` | Verifies and standardizes a US street address and catches missing or wrong apartment numbers. |
| `upload_document` | Uploads a base64 PDF (1 to 20 pages, up to 5 MB; Letter, A4, or Legal fitted onto US Letter), with optional placed signature. |
| `compose_letter` | Lays out plain text as a US Letter business letter, with an optional electronic, drawn, or photo signature. |
| `quote_document` | Checks the destination and returns a fixed price in cents, standardized address, expiry, and PDF print preview. Supports `certified: "certified"` and `"certified_return_receipt"`. |
| `create_order` | Creates an idempotent order from a quote with a spending cap and US return address. Never charges on creation. |
| `send_letter` | One-call shortcut: uploads or composes, verifies the address, quotes, and creates the order. |
| `get_order` | Returns payment, print, delivery, USPS Certified Mail tracking number, and proof-of-mailing PDF. Supports `wait_seconds` up to 20. |

### Standing permission tools (`/mcp/agents` only)

| Tool | What it does |
| --- | --- |
| `create_mandate` | Proposes a standing permission with per-letter, monthly, and daily spending limits. Returns an `approval_url` where the person reviews limits and saves a card on Stripe. |
| `get_mandate` | Checks mandate state, limits, usage, and remaining monthly budget. |
| `revoke_mandate` | Stops a standing permission immediately. |

## Pricing and Mail Specs

- **USPS First-Class Mail:** $2.99 base + $0.20 per black-and-white page ($0.50 color). A 1-page B&W letter is **$3.19**.
- **USPS Certified Mail:** +$8.50 ($11.69 for 1 B&W page), or **+$11.50 with Electronic Return Receipt** ($14.69 for 1 B&W page), up to 5 sheets including the address cover sheet. Includes USPS tracking number and proof-of-mailing PDF.
- **Optional signature:** +$1.00 for an electronic or drawn signature printed with a public SHA-256 verification code (`/verify/CODE`).
- **Large envelopes:** +$2.99 flat-envelope surcharge above 6 sheets (including the cover sheet).
- **Documents:** 1 to 20 pages, up to 5 MB, Letter / A4 / Legal fitted onto US Letter, color or B&W, single- or double-sided.
- **Coverage:** 50 US states and Washington, DC. No international mail, stapling, or binding yet.

Always read live pricing and mode from `get_capabilities` (`GET https://usepostlane.com/v1/capabilities`).

## REST Example

Check capabilities and create an order with `POST /v1/send`:

```bash
curl -s https://usepostlane.com/v1/capabilities | jq .
```

```bash
curl -s -X POST https://usepostlane.com/v1/send \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: unique-order-key-001" \
  -d '{
    "letter": {
      "subject": "Request to verify account records",
      "body": "Please review and correct the billing entry on my account."
    },
    "recipient_id": "experian-dispute",
    "certified": "certified_return_receipt",
    "max_amount_cents": 2000,
    "sender": {
      "name": "Jordan Lee",
      "address_line1": "185 Berry St",
      "address_line2": "Ste 6100",
      "address_city": "San Francisco",
      "address_state": "CA",
      "address_zip": "94107",
      "address_country": "US"
    }
  }'
```

The response includes `preview_url`, `checkout_url`, `receipt_url`, `order_id`, and `order_token`. Nothing prints or mails until the checkout link is paid.

## Safety, Privacy, and Links

- **Human approval first:** Creating an order never charges a card on `/mcp`. The person reviews the standardized address, PDF print preview, and exact total before paying on Stripe Checkout.
- **Print partner:** Lob prints and mails live orders and receives the print PDF and both addresses.
- **Retention:** Uploads without an order are deleted after 24 hours. Finished-order documents are deleted after 30 days (no later than 90 days).
- **Guides and references:**
  - [Send Certified Mail Online](https://usepostlane.com/send-certified-mail-online)
  - [Compare Certified Mail Online Services](https://usepostlane.com/compare-certified-mail-online)
  - [Send Certified Mail with an API or MCP Server](https://usepostlane.com/send-certified-mail-api-mcp)
  - [Checked Mailing Address Directory](https://usepostlane.com/addresses)
  - [Privacy Policy](https://usepostlane.com/privacy) | [Terms](https://usepostlane.com/terms) | [Support](https://usepostlane.com/support)

Maintained by [Hunter Technologies](https://huntertechhq.com) (`info@huntertechhq.com`).

## License

MIT
