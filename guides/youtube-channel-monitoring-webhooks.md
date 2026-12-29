# YouTube Channel Monitoring & HMAC-SHA256 Webhooks Guide

Originally published at https://transcriptfeed.com/guides/youtube-channel-monitoring-webhooks · Updated 2026-12-29 · License: CC BY 4.0

## Summary

Tracking YouTube channels for new uploads supports two architectures on TranscriptFeed: direct 0-credit RSS polling and managed Channel Monitors (Beta) with signed HTTPS webhooks. Both emit UTC publication timestamps and Shorts detection so downstream pipelines only fetch transcripts for unseen videos.

Direct polling calls `GET /v1/youtube/channel/latest` to retrieve the latest 15 Atom RSS uploads at 0 credits within tier daily caps (`25/day` and `300` lifetime on Trial; `50` Paid Baseline; `100` Starter; `500` Growth; `1,000` Pro; `2,000` Scale) with a 60-second `fresh=true` cooldown. Teams that already run n8n schedules, cron jobs, or worker pools often start here and trigger `GET /v1/youtube/transcript` only when a new `video_id` appears.

Managed Channel Monitors (Beta, `/v1/monitors` and `/dashboard/monitors`) eliminate scheduler maintenance. Each scheduled poll bills 0.125 credits (including empty polls), subject to 150 polls/min global admission (3/min Trial). Tier limits range from 1 monitor at 180-minute intervals on Trial up to 25 monitors at 5-minute intervals on Scale. Optional `auto_transcript` (paid packs, `stt_fallback=false`) attaches extracted transcripts billed at 1 cr live / 0.5 cr cached. Webhooks post strictly to HTTPS port-443 public IPv4 URLs, sign `${timestamp}.${deliveryId}.${rawBody}` with HMAC-SHA256 in `X-TranscriptFeed-Signature`, retry up to 6 times, auto-pause on `410 Gone`, and trip a circuit breaker after 5 consecutive failures.

## Key points and data

- Endpoints: `GET /v1/youtube/channel/latest` (`0 cr` direct RSS); `GET/POST /v1/monitors`, `GET/PATCH/DELETE /v1/monitors/{monitorId}`, `POST .../test`, `GET .../deliveries`, `POST .../rotate-secret`.
- Signing secret: `whsec_tf_` prefix returned once on creation and rotation; store securely and verify raw request bytes with constant-time comparison.
- Test delivery limits: `POST /v1/monitors/{monitorId}/test` allows `5` calls per `10` minutes and `20` per `24` hours per account.
- Webhook size cap: `auto_transcript` payloads exceeding `256 KiB` omit inline transcript text (fetch via `GET /v1/youtube/transcript` on receipt; successful extraction still bills).
- Security posture: monitors stay on REST and Console routes, keeping MCP tool loops strictly read-only.

## Read the full article

[YouTube Transcript API Channel Webhooks Guide on TranscriptFeed →](https://transcriptfeed.com/guides/youtube-channel-monitoring-webhooks)
