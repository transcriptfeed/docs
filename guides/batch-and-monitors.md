# Synchronous Batch Transcripts & Channel Monitors (Beta)

Originally published at https://transcriptfeed.com/docs · Updated 2026-12-28 · License: CC BY 4.0

## Summary

Ingesting a YouTube library at scale usually splits into two workflows: backfilling an existing catalog of videos and catching new uploads as channels publish them. TranscriptFeed supports both workflows through synchronous REST endpoints without polling queues for backfills or self-hosted cron infrastructure for push alerts.

For backfills, `POST /v1/youtube/transcripts/batch` accepts one mutually exclusive source—`video_ids` (1 to 100 IDs or URLs), `playlist`, or `channel` (with `tab=videos|shorts|streams`, `sort=latest|popular|oldest`, and `limit` 1 to 100)—inside a 64 KiB JSON body. Discovery costs 0 credits and unavailable or captionless items settle at 0 credits. Each unique video settles atomically at 1 credit live or 0.5 credits on a cache hit, and callers can attach `Idempotency-Key` (replayed for 24 hours with `Idempotent-Replayed: true` and `X-Credits-Used: 0`). When `stt_fallback=true` is enabled on a paid pack, `max_stt_credits` defaults to 50 credits (approximately 8 minutes 20 seconds) as a hard cumulative spending ceiling unless raised.

For ongoing tracking, teams can either poll `GET /v1/youtube/channel/latest` directly at 0 credits (15 latest uploads with Shorts detection, within daily tier caps and a 60-second `fresh=true` cooldown) or register managed Channel Monitors (Beta) via `/v1/monitors`. Monitors deliver HMAC-SHA256 signed `video.published` HTTPS webhooks, support optional paid `auto_transcript` attachment (`stt_fallback=false`), retry failed deliveries up to 6 times, auto-pause on `410 Gone`, and open a circuit breaker after 5 consecutive failures.

## Key points and data

- Batch limits: up to `100` unique videos per call on paid packs (`10` max on Trial, `1` worker); `64 KiB` request body cap.
- Direct RSS (`GET /v1/youtube/channel/latest`): `0 cr`, caps `25/day` (`300` lifetime) Trial · `50` Paid Baseline · `100` Starter · `500` Growth · `1,000` Pro · `2,000` Scale.
- Channel Monitors (Beta) routes: `GET/POST /v1/monitors`, `GET/PATCH/DELETE /v1/monitors/{monitorId}`, `POST .../test`, `GET .../deliveries`, `POST .../rotate-secret`.
- Monitor pricing & caps: `0.125 cr/poll` (including empty polls), `150 polls/min` global admission (`3/min` trial); limits `1 @ 180m` Trial · `2 @ 60m` Paid Baseline · `5 @ 30m` Starter · `10 @ 15m` Growth · `20 @ 10m` Pro · `25 @ 5m` Scale.
- Webhook security: HTTPS port-443 public IPv4 destinations only; `whsec_tf_` signing secret revealed once; `X-TranscriptFeed-Signature` HMAC-SHA256 over `${timestamp}.${deliveryId}.${rawBody}`; `monitor.test` limited to `5/10m` and `20/24h`.
- Safe retries: `Idempotency-Key` handles ambiguous billing `503` responses (which omit `credits_charged` and include `operation_id`).

## Read the full article

[TranscriptFeed REST API & Channel Monitors Documentation →](https://transcriptfeed.com/docs)
