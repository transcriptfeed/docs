# Exporting YouTube Playlists & Channels in Batches to JSONL

Originally published at https://transcriptfeed.com/guides/youtube-playlist-channel-batch-export · Updated 2026-12-29 · License: CC BY 4.0

## Summary

Archiving YouTube playlists, creator back catalogs, Shorts tabs, and livestream replays does not require polling asynchronous job queues or running custom proxy loops. TranscriptFeed handles batch extraction synchronously through `POST /v1/youtube/transcripts/batch` (64 KiB JSON body limit) using three mutually exclusive selectors: `video_ids` (`1–100` IDs or URLs, rejecting `limit`), `playlist` (ID or URL), or `channel` (`UC...`, `@handle`, or URL with `tab=videos|shorts|streams` and `sort=latest|popular|oldest`).

Discovery costs `0 credits` across every selector. Trial accounts accept up to `10` unique videos per call; paid packs accept up to `100`. For `video_ids` batches, TranscriptFeed checks snapshot freshness before execution, reserving `0.5 credits` per confirmed cache hit (adding `0.5 credits` only when a live read is required). Final settlement bills `1 credit` live, `0.5 credits` cached, and `0 credits` for confirmed unavailable videos, captionless defaults, or upstream errors. Item-level failures remain isolated inside `results[]` so remaining transcripts complete cleanly.

For catalogs exceeding `100` videos, enumerate IDs first with opaque `cursor` pagination against `GET /v1/youtube/channel/videos` (`limit=1..50`) or `GET /v1/youtube/playlist` (`limit=1..100`), deduplicate IDs client-side, and slice them into `100`-video batch calls. Assign one deterministic `Idempotency-Key` (`1–128` printable ASCII characters) per slice for 24-hour replay protection (up to 5 MiB) and stream successful records straight to JSONL for DuckDB, BigQuery, or vector database bulk ingestion.

## Key points and data

- Selector rule: send exactly one of `video_ids`, `playlist`, or `channel`; mixing selectors returns HTTP `400` (`0 cr`).
- Pagination caching: page 1 caches for `15 min` on `/channel/videos` and `30 min` on `/playlist` (`0.5 cr` on repeat).
- Idempotency states: `409 idempotency_in_progress` includes `Retry-After: 5`; `409 idempotency_conflict` signals a modified payload (`0 cr`); `409 idempotency_settlement_pending` flags an unconfirmed prior `503`.
- Related guide: [Whisper STT Fallback](https://transcriptfeed.com/guides/youtube-whisper-stt-fallback)

## Read the full article

[YouTube Transcript API: Batch Export Guide on TranscriptFeed →](https://transcriptfeed.com/guides/youtube-playlist-channel-batch-export)
