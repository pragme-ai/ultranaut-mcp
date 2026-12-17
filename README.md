# UltraNaut MCP Server (`ai.ultranaut/ultranaut`)

Remote **OAuth 2.1 Streamable HTTP** Model Context Protocol (MCP) server for [UltraNaut](https://ultranaut.ai) — a pre-read work memory that OCRs image-only scanned PDFs, visually indexes photos, extracts read-only DuckDB SQL invoice/thread tables, and unifies Gmail, Outlook/Microsoft 365, iCloud, IMAP, Italian PEC, cloud drives (OneDrive, Google Drive, SharePoint), and meeting transcripts.

- **Endpoint:** `https://app.ultranaut.ai/api/mcp`
- **Transport:** Streamable HTTP (`MCP 2025-11-25`)
- **Auth:** OAuth 2.1 + PKCE (`S256`), RFC 9728 Protected Resource Metadata, RFC 8414 Authorization Server Metadata, RFC 7591 Dynamic Client Registration (DCR), and CIMD — no static API keys or per-user secret URLs
- **Documentation:** [https://ultranaut.ai/docs](https://ultranaut.ai/docs)
- **Public Benchmark:** [https://ultranaut.ai/benchmark](https://ultranaut.ai/benchmark)
- **AI Discovery:** [`llms.txt`](https://ultranaut.ai/llms.txt) · [`pricing.md`](https://ultranaut.ai/pricing.md) · [`ai-catalog.json`](https://ultranaut.ai/.well-known/ai-catalog.json)

---

## Why Pre-Read Work Memory vs. Live Email Connectors

Live email connectors search message headers at query time and struggle when the answer sits inside an unnamed scanned PDF (`SCAN_0482.pdf`), an attached photo (`IMG_3307.jpg`), or 15 invoices across different threads.

UltraNaut runs ingestion on arrival (page-level OCR, multimodal photo embeddings, structured document cards, and Parquet tables queried with read-only DuckDB SQL) so any connected MCP client starts from pre-indexed material with source citations.

### Live Parity Benchmark (50 zero-hints pairs / 100 live runs)

Same real multi-year business mailbox, same **ChatGPT Medium** model, natural user questions without filenames, dates, or sender hints ([full methodology & failure disclosures](https://ultranaut.ai/benchmark)):

| Category (10 pairs each) | ChatGPT + Built-In Outlook | ChatGPT + UltraNaut MCP |
|---|---:|---:|
| Overall accuracy (50 pairs) | **60.0%** (30/50) | **96.0%** (48/50) |
| Visual & Photo Retrieval | 10.0% (1/10) | **100.0%** (10/10) |
| Blind Scanned PDFs (OCR-only) | 40.0% (4/10) | **100.0%** (10/10) |
| Structured Aggregation & Tabular SQL | 60.0% (6/10) | **80.0%** (8/10) |
| Deep Semantic & Entity Recall | 90.0% (9/10) | **100.0%** (10/10) |
| Actionable, Obligations & Deadlines | 100.0% (10/10) | **100.0%** (10/10) |
| Median response latency | 34.3s | **25.6s** |
| Missing or wrong facts | 55 | **6** |

---

## Quick Connect

Every user connects to the same stateless URL and completes standard OAuth 2.1 browser sign-in:

```text
https://app.ultranaut.ai/api/mcp
```

### Claude / ChatGPT / Grok / Gemini
1. Select **UltraNaut** from the official connector directory where available, or add `https://app.ultranaut.ai/api/mcp` as a custom remote MCP server.
2. Complete OAuth sign-in against your UltraNaut account (Free plan includes 1 mailbox, 2 years of history, 100 monthly AI credits, no card required).

### Claude Code / Cursor / Codex / Generic Streamable HTTP MCP Clients

```json
{
  "mcpServers": {
    "ultranaut": {
      "type": "http",
      "url": "https://app.ultranaut.ai/api/mcp"
    }
  }
}
```

### OAuth Discovery Endpoints
- Protected Resource Metadata (RFC 9728): `https://app.ultranaut.ai/.well-known/oauth-protected-resource/api/mcp`
- Authorization Server Metadata (RFC 8414): `https://app.ultranaut.ai/.well-known/oauth-authorization-server/api/auth`

---

## Exposed MCP Tools (21 Annotated Tools)

All tools declare explicit MCP safety annotations (`readOnlyHint`, `destructiveHint`, `openWorldHint`):

### Read-Only (12)
| Tool | Purpose |
|---|---|
| `search` | Hybrid keyword + semantic + exact code + visual photo retrieval across emails, scans, PDFs, cloud files, and calls (with zero-AI fallback at 0 credits) |
| `list_items` | Filter and paginate emails, attachments, cloud files, and meeting recordings by date, sender, folder, or type |
| `fetch` | Retrieve full email thread, OCRed PDF pages, or document body with verifiable source metadata |
| `totals` | Currency-separated numeric rollups across extracted invoices and receipts |
| `query_tables` | Read-only DuckDB SQL over extracted invoice, document, spreadsheet, and thread Parquet tables |
| `inbox_actions` | Open follow-ups, pending replies, obligations, and deadlines across connected mailboxes |
| `topic` | Cross-archive project or entity brief synthesized across emails, files, and meetings |
| `memory_view` | Inspect persistent user-approved memory facts |
| `todos_list` | List tracked tasks and reminders |
| `calendar_list` | List upcoming calendar events |
| `download_file` | Retrieve a short-lived signed download link for an indexed file or attachment |
| `file_status` | Check ingestion/OCR status of uploaded or synced documents |

### Create & Draft (4)
| Tool | Purpose |
|---|---|
| `draft_email` | Prepare an email draft with recipient validation (never sends automatically) |
| `calendar_draft` | Prepare a calendar event draft |
| `space_save` | Save a note or document into an UltraNaut workspace |
| `save_from_url` | Fetch and index a public web document into the user archive |

### Guarded Write Tools (5)
| Tool | Safeguards |
|---|---|
| `send_draft` | Two-turn explicit user confirmation, known-correspondent/own-mailbox recipient guard, hourly rate limit, and 10-second undo link |
| `memory` | Add or remove user-controlled persistent memory facts |
| `signature` | Manage email signature preferences |
| `todos_write` | Create, complete, or update tasks |
| `delete_file` | Soft-delete to 30-day Trash (never permanently wipes on first call) |

---

## Privacy, Security & Plans

- **EU Hosting:** Data encrypted at rest and in transit in Frankfurt (EU).
- **Zero Model Training:** Customer emails, PDFs, and files are never used to train AI models.
- **Instant Revocation & Deletion:** Revoke any AI client token immediately from **Connections → Agents → Disconnect**; disconnecting a mailbox deletes its archive, search index, extracted tables, and tokens without modifying the original mailbox.
- **Pricing:** Free plan (€0/month, 1 mailbox, 2 years history, 100 AI credits/month, first full mailbox read free); paid plans from €9.99/month VAT included ([full pricing](https://ultranaut.ai/pricing.md)).

## Support & Legal

- Operated by **Pragme AI S.r.l.s.** (Rome, Italy)
- Privacy & support: [privacy@ultranaut.ai](mailto:privacy@ultranaut.ai) · [Privacy Policy](https://ultranaut.ai/privacy) · [Terms](https://ultranaut.ai/terms)
