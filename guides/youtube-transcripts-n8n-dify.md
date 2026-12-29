# YouTube Transcripts in n8n, Dify, and MCP Workflows

Originally published at https://transcriptfeed.com/guides/youtube-transcripts-n8n-dify · Updated 2026-12-29 · License: CC BY 4.0

## Summary

TranscriptFeed connects directly to visual workflow builders and agent frameworks through three official integrations: the live Dify Marketplace plugin, the MIT n8n community node, and the remote Streamable HTTP MCP server. All three call the same fixed `https://transcriptfeed.com` HTTPS API, validate credentials against 0-credit `GET /v1/account`, and return normalized transcripts, RAG chunks, metadata, search results, comments, and 0-credit Atom RSS feeds.

On Dify, the official [`transcriptfeed/transcriptfeed`](https://marketplace.dify.ai/plugin/transcriptfeed/transcriptfeed) plugin (`v0.1.0`, MIT) installs straight from the Dify Marketplace and exposes 8 read-only tools: `get_transcript`, `batch_transcripts`, `get_video`, `list_channel_videos`, `get_channel_latest`, `get_playlist`, `search_videos`, and `get_comments`. JSON responses return structured Dify JSON messages, while `markdown`, `srt`, and `text` outputs pass through as plain text for LLM prompts and Knowledge Pipelines.

In n8n, [`n8n-nodes-transcriptfeed`](https://github.com/transcriptfeed/n8n-nodes-transcriptfeed) provides those same 8 operations with `usableAsTool: true` for n8n AI Agent workflows, plus two importable templates: `workflows/youtube-rag-ingestion.json` (playlist batch chunking) and `workflows/youtube-channel-digest.json` (0-credit 6-hour RSS polling with deduplication). For native MCP clients inside n8n, Claude Code, or Cursor, connect straight to `POST https://transcriptfeed.com/mcp` (`protocolVersion: 2025-03-26`, 9 read-only closed-schema tools, listed in the Official MCP Registry as `io.github.transcriptfeed/transcriptfeed-mcp`).

## Key points and data

- Dify Marketplace listing: https://marketplace.dify.ai/plugin/transcriptfeed/transcriptfeed (source: https://github.com/transcriptfeed/dify-plugin-transcriptfeed).
- n8n community node source & workflow templates: https://github.com/transcriptfeed/n8n-nodes-transcriptfeed.
- Official MCP endpoint: `POST https://transcriptfeed.com/mcp` (unauthenticated `initialize` and `tools/list`; `Authorization: Bearer <key>` or `X-API-Key: <key>` for `tools/call`).
- Credential check: `GET /v1/account` costs `0 cr` and returns credit balance, rate tier, and STT eligibility.
- Credit model: `100 cr` 90-day trial (no card); `1 cr` live, `0.5 cr` cached, `0 cr` direct RSS and confirmed errors; `6 cr/min` opt-in STT on paid packs.

## Read the full article

[YouTube Transcript API for n8n & Dify on TranscriptFeed →](https://transcriptfeed.com/guides/youtube-transcripts-n8n-dify)
