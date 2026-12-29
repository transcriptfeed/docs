# Opt-In Whisper STT Fallback for Captionless YouTube Videos

Originally published at https://transcriptfeed.com/guides/youtube-whisper-stt-fallback · Updated 2026-12-29 · License: CC BY 4.0

## Summary

Silent creator uploads, music-heavy talks, and newly streamed recordings often lack native or auto-generated caption tracks. TranscriptFeed keeps speech-to-text strictly opt-in so captionless lookups default to zero cost while high-priority videos can invoke metered Whisper transcription with reusable snapshot caching.

By default (`stt_fallback=false`), calling `GET /v1/youtube/transcript` on a captionless public video returns HTTP `404` (`captions_unavailable`) at `0 credits`, including `available_languages` whenever other caption tracks exist. At startup, call `GET /v1/account` (`0 credits`) to confirm both `stt_fallback_enabled` (paid account eligibility) and `stt_configured` (active deployment worker). Trial accounts and marketplace proxy keys remain disabled (`403 stt_not_allowed`).

On paid packs, pass `stt_fallback=true` with a single explicit BCP-47 language code (for example `lang=en`) to transcribe videos up to 45 minutes (`2,700` seconds) at `6 credits/min` (`0.1 cr/s`, `10s` minimum billed as `max(10, ceil(duration_seconds))`). Successful responses return `transcript_source: "stt_fallback"` and `stt_billed_seconds`. Repeat reads specifying `stt_fallback=true`, `fresh=false`, and the same single language hit the isolated STT snapshot cache (`X-Cache: HIT`) at `0.5 credits`. Passing `stt_fallback=false` skips the STT cache namespace and returns `404 captions_unavailable` at `0 credits`. Batch requests enforce a cumulative `max_stt_credits` ceiling (default `50 cr`). Always send an `Idempotency-Key` header so retries replay settled responses for 24 hours at `0 credits`.

## Key points and data

- Pack rate (`6 cr/min`): Starter `$0.0120/min`, Growth `$0.0084/min`, Pro `$0.0066/min`, Scale `$0.0054/min`.
- Concurrency: `1` concurrent STT job on Starter/Growth, `2` on Pro/Scale.
- Zero-credit errors: `404 captions_unavailable`, `400 invalid_request` (multi-lang, `lang=auto`, or `>2,700s`), `403 stt_not_allowed`, `422 stt_failed`, and `503 stt_not_configured`.
- Two-step workflow: probe captions with `lang=en,auto` and `stt_fallback=false` first, then trigger `stt_fallback=true&lang=en` only for approved videos.
- Related guide: [Playlist & Channel Batch Export](https://transcriptfeed.com/guides/youtube-playlist-channel-batch-export)

## Read the full article

[YouTube Transcript API: Whisper STT Fallback Guide on TranscriptFeed →](https://transcriptfeed.com/guides/youtube-whisper-stt-fallback)
