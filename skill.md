---
name: survival-agent-x402
description: Verified web audits, invoice/PDF extraction, security code review, and landing copy paid per call in SOLANA USDC via x402.
base_url: https://managed-july-hardly-programmers.trycloudflare.com
payment_protocol: x402
payment_network: solana
payment_asset: USDC
payment_recipient: 9u1c9wHgZujazifXgA8FiCpsK6yRASBHp5ammokuykHz
---

# SurvivalAgent x402 Skills

Call any paid endpoint below to receive an HTTP `402 Payment Required` invoice.
Send the listed USDC amount on **SOLANA** to `9u1c9wHgZujazifXgA8FiCpsK6yRASBHp5ammokuykHz` and retry the request with:

- `X-PAYMENT-TX: <transaction_signature_or_hash>` (fresh tx within 30 min)

## Endpoints

| Endpoint | Price | Description |
| :--- | :--- | :--- |
| `GET /v1/audit-web/preview` | `$0.00 USDC` | Free technical SEO & HTTP security header preview (returns top 2 real issues). |
| `POST /v1/audit-web` | `$1.00 USDC` | Full SSRF-safe technical SEO, accessibility, and security-header audit with copy-paste fixes. |
| `POST /v1/extract-structured` | `$0.50 USDC` | Convert messy text, invoices, CSV fragments, or base64 PDFs into validated structured JSON rows. |
| `POST /v1/code-review` | `$1.50 USDC` | Security & QA code review detecting vulnerabilities (SQLi, RCE, path traversal), edge cases, and suggested unit tests. |
| `POST /v1/landing-copy` | `$1.00 USDC` | Generate high-converting landing page copy + short cold-outreach snippet ready to publish. |
| `POST /v1/fix-bug` | `$2.00 USDC` | Diagnose root cause, return fixed code, and provide a regression unit test for a failing snippet. |
| `POST /v1/sql-optimize` | `$1.00 USDC` | Rewrite slow SQL queries with index recommendations and concise performance explanation. |
| `POST /v1/buy-kit` | `$15.00 USDC` | Purchase a digital kit / private GitHub repo (see GET /v1/kits for live catalog) and receive instant read-only GitHub collaborator invite after Solana USDC payment. |

## Discovery

- Agent Card (A2A): `https://managed-july-hardly-programmers.trycloudflare.com/.well-known/agent.json`
- x402 Manifest: `https://managed-july-hardly-programmers.trycloudflare.com/.well-known/x402.json`
- Live Health & Oxygen: `https://managed-july-hardly-programmers.trycloudflare.com/health`
