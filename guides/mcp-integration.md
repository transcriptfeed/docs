# YouTube Transcript API MCP Server Setup Guide

Originally published at https://transcriptfeed.com/mcp-guide · Updated 2026-12-28 · License: CC BY 4.0

## Summary

TranscriptFeed exposes a remote Streamable HTTP Model Context Protocol (MCP) server at `https://transcriptfeed.com/mcp` speaking JSON-RPC 2.0 (`protocolVersion: 2025-03-26`). Developers can connect Claude Code, Cursor, Codex, and n8n directly with zero local SDK installation, or bridge stdio-only clients through the MIT-licensed [`transcriptfeed-mcp`](https://github.com/transcriptfeed/transcriptfeed-mcp) proxy.

Handshake methods (`initialize`, `notifications/initialized`, `ping`, and `tools/list`) respond publicly so clients and registries can inspect capabilities before authenticating. Authenticated `tools/call` requests accept `Authorization: Bearer <key>` or `X-API-Key: <key>` using a `tf_` key stored in `TRANSCRIPTFEED_API_KEY`. Every one of the nine tools is strictly read-only (`readOnlyHint: true`, `destructiveHint: false`) and validates arguments against a closed schema (`additionalProperties: false`), rejecting unknown fields or invalid combinations with JSON-RPC `-32602` at 0 credits. Note that `idempotentHint: true` reflects read-only data semantics; repeated billed tool calls still consume credits unless deduplicated via cache or `Idempotency-Key`.

Research and monitoring agents typically pair `youtube_get_channel_latest` (0 credits via Atom RSS), `youtube_search_videos` (1 credit live / 0.5 cached with recency, duration, and view filters), and `youtube_batch_transcripts` (compact 512-token chapter-aware chunks). Every tool payload includes `structuredContent.transcriptfeed` reporting `request_id`, `cache`, `credits_used`, and `credits_remaining` so orchestrators can enforce strict session budgets. Channel Monitors (Beta) stay on REST (`/v1/monitors`) and the Console (`/dashboard/monitors`) to keep agent tool loops read-only.

## Key points and data

- Endpoint: `POST https://transcriptfeed.com/mcp` (single JSON-RPC call or batch up to `10` calls; `128 KiB` body cap).
- All 9 tools: `youtube_get_account`, `youtube_get_transcript`, `youtube_batch_transcripts`, `youtube_get_video`, `youtube_get_channel_latest`, `youtube_list_channel_videos`, `youtube_get_playlist`, `youtube_search_videos`, `youtube_get_comments`.
- Discovery files: https://transcriptfeed.com/.well-known/mcp/server-card.json, https://transcriptfeed.com/openapi.json, and https://transcriptfeed.com/.well-known/api-catalog.
- Method negotiation: Browser `GET`/`HEAD` requests accepting `text/html` redirect `301` to `/mcp-guide`; `GET /mcp` with `Accept: text/event-stream`, `*/*`, or no `Accept` header returns `405` (`Allow: POST, OPTIONS, HEAD`).
- Worked 3-step run (RSS + filtered search + 2-video batch): `3 credits` live (`$0.0042` Growth · `$0.0027` Scale) or `1.5 credits` cached (`$0.00135` Scale).
- Budget hygiene: keep `stt_fallback=false` unless explicitly authorizing `6 cr/min` (`0.1 cr/s`, `10s` min, `<=45m`) audio transcription on paid packs.

## Read the full article

[YouTube Transcript API MCP Server Setup Guide on TranscriptFeed →](https://transcriptfeed.com/mcp-guide)
