> **This is the official TranscriptFeed docs and public resources repository.** The TranscriptFeed product source is closed and is not published here.

# TranscriptFeed — YouTube Transcript API Public Specs & Guides (v1.0.0)

Public machine-readable contracts, discovery artifacts, and concise guide summaries synced from live [TranscriptFeed v1.0.0](https://transcriptfeed.com).

## Included Specs

- [`openapi.json`](./openapi.json) — OpenAPI 3.1.0 specification (`v1.0.0`) covering all 14 live `/v1/*` REST routes (account, transcript, 100-video sync batch, video metadata, channel RSS & uploads, playlist, search, comments, and Channel Monitors Beta).
- [`llms.txt`](./llms.txt) — Concise curated documentation, endpoint, MCP tool, and pricing index for AI agents and developers.
- [`mcp/server-card.json`](./mcp/server-card.json) — Active Streamable HTTP MCP server discovery card (`status: "active"`, 9 read-only tools at `https://transcriptfeed.com/mcp`).

## Guides

Concise CC-BY-4.0 summaries linking back to canonical TranscriptFeed pages:

- [YouTube Transcripts & Timestamps for RAG](guides/youtube-transcripts-for-rag.md) — chapter-aware chunking, `overlap_tokens`, `strip_noise`, and vector metadata ([full guide](https://transcriptfeed.com/guides/youtube-transcripts-for-rag))
- [MCP Server Integration](guides/mcp-integration.md) — Streamable HTTP `/mcp`, 9 read-only tools, client configs, and budget hygiene ([full guide](https://transcriptfeed.com/mcp-guide))
- [Batch Transcripts & Channel Monitors (Beta)](guides/batch-and-monitors.md) — 100-video sync batches, `Idempotency-Key`, 0-credit direct RSS, and HMAC-SHA256 webhooks ([REST docs](https://transcriptfeed.com/docs))
- [YouTube Channel Monitoring & HMAC-SHA256 Webhooks](guides/youtube-channel-monitoring-webhooks.md) — direct 0-credit RSS polling, managed `0.125 cr/poll` monitors, `auto_transcript`, and signature verification ([full guide](https://transcriptfeed.com/guides/youtube-channel-monitoring-webhooks))
- [YouTube Transcripts in n8n, Dify, and MCP Workflows](guides/youtube-transcripts-n8n-dify.md) — live Dify Marketplace plugin, n8n community node templates, and Streamable HTTP `/mcp` ([full guide](https://transcriptfeed.com/guides/youtube-transcripts-n8n-dify))
- [Fixing YouTube Data API v3 `captions.download` HTTP 403](guides/youtube-captions-download-403-fix.md) — owner-only OAuth scope, 200-unit quota cost, and public-caption REST replacements ([full guide](https://transcriptfeed.com/guides/youtube-captions-download-403-fix))
- [Migrating from Python `youtube-transcript-api`](guides/youtube-transcript-api-python-migration.md) — cloud IP blocks, `transcriptfeed-python` SDK, batching, caching, and opt-in STT ([comparison](https://transcriptfeed.com/vs/youtube-transcript-api-python))
- [Opt-In Whisper STT Fallback for Captionless YouTube Videos](guides/youtube-whisper-stt-fallback.md) — `6 cr/min` (`0.1 cr/s`, `10s` min, `<=45m`), `0 cr` captionless defaults, `0.5 cr` STT cache reuse, and `max_stt_credits` ([full guide](https://transcriptfeed.com/guides/youtube-whisper-stt-fallback))
- [Exporting YouTube Playlists & Channels in Batches to JSONL](guides/youtube-playlist-channel-batch-export.md) — `video_ids`/`playlist`/`channel` batch selectors, cursor pagination, and `Idempotency-Key` retries ([full guide](https://transcriptfeed.com/guides/youtube-playlist-channel-batch-export))
- [YouTube Transcript Loaders for LangChain & LlamaIndex](guides/youtube-transcript-langchain-llamaindex.md) — `BaseLoader`/`BaseReader` wrappers over `transcriptfeed-python` with chapter metadata and citation URLs ([full guide](https://transcriptfeed.com/guides/youtube-transcript-langchain-llamaindex))
- [TranscriptFeed vs Self-Hosted `yt-dlp` in Production](guides/youtube-vs-yt-dlp.md) — container/PO-token maintenance, proxy costs, WebVTT cleanup, caching, batching, and MCP comparison ([comparison](https://transcriptfeed.com/vs/yt-dlp))
- [Pricing & Non-Expiring PAYG Packs](guides/pricing-and-payg.md) — trial limits, pack ladder, 180-day/balance tier retention, STT, and monitor billing ([pricing](https://transcriptfeed.com/pricing))
- [YouTube Transcript API Alternatives Compared](guides/alternatives-comparison.md) — December 2026 comparisons vs [Supadata](https://transcriptfeed.com/vs/supadata), [TranscriptAPI.com](https://transcriptfeed.com/vs/transcriptapi), [TranscriptFetch](https://transcriptfeed.com/vs/transcriptfetch), [ScrapeCreators](https://transcriptfeed.com/vs/scrapecreators), [Apify](https://transcriptfeed.com/vs/apify), and [YouTube Data API v3](https://transcriptfeed.com/vs/youtube-data-api)

## Pricing Summary (Non-Expiring PAYG)

- **Free Trial:** `100 cr` for 90 days (no credit card required).
- **Credit Packs:** Starter `$10 / 5K cr` (`$2.00/1K`), Growth `$35 / 25K cr` (`$1.40/1K`), Pro `$110 / 100K cr` (`$1.10/1K`), Scale `$450 / 500K cr` (`$0.90/1K`).
- **Metering:** `1 cr` live · `0.5 cr` cached (`X-Cache: HIT`) · `0 cr` confirmed 4xx/5xx errors, direct RSS (`/v1/youtube/channel/latest` within daily caps), disabled comments, and missing captions (`stt_fallback=false`) · `6 cr/min` (`0.1 cr/s`, 10s min, <=45m) opt-in Whisper STT fallback · `0.125 cr/poll` Channel Monitors (Beta, 150 polls/min cap).

## Links

- Site & Interactive Workbench: https://transcriptfeed.com
- REST API Docs: https://transcriptfeed.com/docs
- Pricing: https://transcriptfeed.com/pricing
- MCP Setup Guide: https://transcriptfeed.com/mcp-guide
- System Status: https://transcriptfeed.com/status
- Free Quota Calculator & Browser RAG Chunker: https://transcriptfeed.com/tools/quota-calculator
- RAG Chunking Guide: https://transcriptfeed.com/guides/youtube-transcripts-for-rag
- Live OpenAPI 3.1 Spec: https://transcriptfeed.com/openapi.json
- Live `llms.txt`: https://transcriptfeed.com/llms.txt
- Extended Agent Reference (`llms-full.txt`): https://transcriptfeed.com/llms-full.txt
- MCP Server Card: https://transcriptfeed.com/.well-known/mcp/server-card.json
- RFC 9727 API Catalog: https://transcriptfeed.com/.well-known/api-catalog

## Companion Packages

- [`transcriptfeed/transcriptfeed-mcp`](https://github.com/transcriptfeed/transcriptfeed-mcp) — MIT stdio MCP proxy, CLI, and Agent Skills
- [`transcriptfeed/n8n-nodes-transcriptfeed`](https://github.com/transcriptfeed/n8n-nodes-transcriptfeed) — MIT n8n community node and workflow templates

## Independence & Contact

TranscriptFeed is an independent API project unaffiliated with Google LLC or YouTube.

Support: `support@transcriptfeed.com` · Security: `security@transcriptfeed.com`

## License

Documentation and guide summaries in this repository are licensed under [CC BY 4.0](LICENSE); please link back to the canonical page. The TranscriptFeed product and its source code are not covered by this license.
