# Fixing YouTube Data API v3 `captions.download` HTTP 403 Errors

Originally published at https://transcriptfeed.com/guides/youtube-captions-download-403-fix · Updated 2026-12-29 · License: CC BY 4.0

## Summary

Applications calling Google's official YouTube Data API v3 frequently hit HTTP 403 (`forbidden`) on `captions.download` when fetching transcripts for third-party public videos. That behavior is enforced by API design: `captions.download` costs 200 daily quota units per call and requires OAuth authorization scoped to the owner of the target channel. Public API keys cannot download caption tracks belonging to other creators, and unauthorized 403 or invalid 400 responses still deduct at least 1 unit from the project's daily quota pool.

Google's official API remains the right choice for OAuth uploads (`videos.insert`), metadata edits, moderation, and private channel analytics. For read-only access to public third-party captions, teams route transcript calls through TranscriptFeed's REST API (`GET /v1/youtube/transcript`) or synchronous batch endpoint (`POST /v1/youtube/transcripts/batch`). Authentication uses a `tf_` API key passed via `Authorization: Bearer <key>` or `X-API-Key: <key>` with zero OAuth consent flows.

Each successful live transcript fetch costs 1 credit, cached responses (`X-Cache: HIT`) cost 0.5 credits, and confirmed 4xx/5xx failures or missing captions (`stt_fallback=false`) cost 0 credits. Returned payloads include structured JSON segments, Markdown, SRT, plain text, or chapter-aware RAG chunks, eliminating separate subtitle XML parsing. For channel upload discovery without consuming YouTube's 100-call/day `search.list` bucket, `GET /v1/youtube/channel/latest` polls the latest 15 Atom RSS entries at 0 credits within tier daily caps.

## Key points and data

- YouTube Data API v3 limits: `captions.list` = `50` units; `captions.download` = `200` units (channel-owner OAuth only); daily buckets split across `10,000` general units, `100` `search.list` calls, and `100` `videos.insert` calls.
- TranscriptFeed replacement: `GET https://transcriptfeed.com/v1/youtube/transcript?video=<id>&lang=en,auto&format=json&strip_noise=true`.
- Batch replacement: `POST https://transcriptfeed.com/v1/youtube/transcripts/batch` (up to `100` unique videos on paid packs, `10` on Trial).
- Safe error handling: confirmed `4xx/5xx` errors bill `0 cr`; ambiguous billing `503` responses omit `credits_charged` and support safe `Idempotency-Key` retries.
- Further comparison: [TranscriptFeed vs YouTube Data API v3](https://transcriptfeed.com/vs/youtube-data-api)

## Read the full article

[YouTube Transcript API: captions.download 403 Guide on TranscriptFeed →](https://transcriptfeed.com/guides/youtube-captions-download-403-fix)
