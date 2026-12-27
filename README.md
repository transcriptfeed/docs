# TranscriptFeed — YouTube Transcript API Public Specs (v1.0.0)

Public machine-readable contract and discovery artifacts synced from live [TranscriptFeed v1.0.0](https://transcriptfeed.com). Product implementation source code remains private.

## Included Files

- [`openapi.json`](./openapi.json) — OpenAPI 3.1.0 specification (`v1.0.0`) covering all 14 live `/v1/*` REST routes (account, transcript, 100-video sync batch, video metadata, channel RSS & uploads, playlist, search, comments, and Channel Monitors Beta).
- [`llms.txt`](./llms.txt) — Concise curated documentation, endpoint, MCP tool, and pricing index for AI agents and developers.
- [`mcp/server-card.json`](./mcp/server-card.json) — Active Streamable HTTP MCP server discovery card (`status: "active"`, 9 read-only tools at `https://transcriptfeed.com/mcp`).

## Pricing Summary (Non-Expiring PAYG)

- **Free Trial:** `100 cr` for 90 days (no credit card required).
- **Credit Packs:** Starter `$10 / 5K cr` (`$2.00/1K`), Growth `$35 / 25K cr` (`$1.40/1K`), Pro `$110 / 100K cr` (`$1.10/1K`), Scale `$450 / 500K cr` (`$0.90/1K`).
- **Metering:** `1 cr` live · `0.5 cr` cached (`X-Cache: HIT`) · `0 cr` confirmed 4xx/5xx errors, direct RSS (`/v1/youtube/channel/latest` within daily caps), disabled comments, and missing captions (`stt_fallback=false`) · `6 cr/min` (`0.1 cr/s`) opt-in Whisper STT fallback · `0.125 cr/poll` Channel Monitors (Beta).

## Links

- Site & Interactive Workbench: [https://transcriptfeed.com](https://transcriptfeed.com)
- REST API Docs: [https://transcriptfeed.com/docs](https://transcriptfeed.com/docs)
- Pricing: [https://transcriptfeed.com/pricing](https://transcriptfeed.com/pricing)
- MCP Setup Guide: [https://transcriptfeed.com/mcp-guide](https://transcriptfeed.com/mcp-guide)
- System Status: [https://transcriptfeed.com/status](https://transcriptfeed.com/status)
- Free Quota Calculator & Browser RAG Chunker: [https://transcriptfeed.com/tools/quota-calculator](https://transcriptfeed.com/tools/quota-calculator)
- RAG Chunking Guide: [https://transcriptfeed.com/guides/youtube-transcripts-for-rag](https://transcriptfeed.com/guides/youtube-transcripts-for-rag)
- Live OpenAPI 3.1 Spec: [https://transcriptfeed.com/openapi.json](https://transcriptfeed.com/openapi.json)
- Live `llms.txt`: [https://transcriptfeed.com/llms.txt](https://transcriptfeed.com/llms.txt)
- Extended Agent Reference (`llms-full.txt`): [https://transcriptfeed.com/llms-full.txt](https://transcriptfeed.com/llms-full.txt)
- MCP Server Card: [https://transcriptfeed.com/.well-known/mcp/server-card.json](https://transcriptfeed.com/.well-known/mcp/server-card.json)
- RFC 9727 API Catalog: [https://transcriptfeed.com/.well-known/api-catalog](https://transcriptfeed.com/.well-known/api-catalog)

## Independence & Contact

TranscriptFeed is an independent API project unaffiliated with Google LLC or YouTube.

Support: `support@transcriptfeed.com` · Security: `security@transcriptfeed.com`
