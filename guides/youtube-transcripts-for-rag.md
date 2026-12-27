# YouTube Transcript API Guide: Transcripts & Timestamps for RAG

Originally published at https://transcriptfeed.com/guides/youtube-transcripts-for-rag · Updated 2026-12-28 · License: CC BY 4.0

## Summary

Raw YouTube auto-captions are poorly suited for retrieval-augmented generation. They fragment sentences every two to four seconds, repeat rolling prefixes, and embed bracketed non-speech cues such as `[Music]` and `[Applause]`. Teams normally have to download subtitle XML, collapse overlapping lines, strip stage directions, parse chapter markers from video descriptions, and slice text into token-bounded windows in application code.

TranscriptFeed performs those normalization steps inside a single API call. Calling `GET /v1/youtube/transcript` or synchronous `POST /v1/youtube/transcripts/batch` with `lang=en,auto`, `strip_noise=true`, `chunk_tokens=512`, `overlap_tokens=64`, and `include_segments=false` returns compact, chapter-aware RAG chunks ready for embedding. Noise stripping removes standalone non-speech markers while preserving technical brackets like `[0]`, `[string]`, and `[GET]`. Token budgets use deterministic Unicode and CJK-aware counting (`ceil(utf8Bytes / 4)` for ASCII runs, `1` unit per CJK character, `ceil(utf8Bytes / 3)` for other multibyte scripts) with valid ranges `64 <= chunk_tokens <= 4096` and `0 <= overlap_tokens <= 512` (`2 * overlap_tokens < chunk_tokens`).

Overlap repeats trailing cues across consecutive passages within the same chapter and resets to zero at every YouTube chapter boundary so unrelated topics stay separate. Applications embed `chunk.text` and persist `video_id`, `chapter_title`, `start`, `end`, and `timestamp_url` (`youtu.be/<id>?t=<sec>`) as vector metadata for verifiable citations. After an initial playlist or channel backfill, polling `GET /v1/youtube/channel/latest` at 0 credits keeps vector indexes current, while optional paid `stt_fallback=true` handles high-priority captionless videos on demand.

## Key points and data

- Factoid Q&A and developer tutorials: `chunk_tokens` `256–384`, `overlap_tokens` `32–48`, `format=json` with `include_segments=false`.
- Podcasts, interviews, and lectures: `chunk_tokens` `450–512`, `overlap_tokens` `48–64`, `format=json` with `strip_noise=true`.
- Long-form synthesis: `chunk_tokens` `1,024–2,048`, `overlap_tokens` `64–128`, `format=json` or `format=markdown`.
- Live coding agents (`/mcp`): `youtube_get_transcript` and `youtube_batch_transcripts` with `256–512` token chunks or Markdown deep links.
- Metering: `1 cr` live, `0.5 cr` cached (`X-Cache: HIT`), `0 cr` when captions are missing with `stt_fallback=false` (HTTP 404).
- Interactive local test tool: https://transcriptfeed.com/tools/quota-calculator

## Read the full article

[YouTube Transcript API Guide: Transcripts & Timestamps for RAG on TranscriptFeed →](https://transcriptfeed.com/guides/youtube-transcripts-for-rag)
