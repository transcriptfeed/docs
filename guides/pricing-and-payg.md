# Pricing, Non-Expiring PAYG Credit Packs & Tier Retention

Originally published at https://transcriptfeed.com/pricing · Updated 2026-12-28 · License: CC BY 4.0

## Summary

TranscriptFeed uses prepaid, non-expiring pay-as-you-go (PAYG) credit packs designed for both bursty backfills and steady RAG pipelines. New eligible accounts receive a 100-credit free trial valid for 90 days with no credit card required, running at 1 QPS, 2 concurrent requests, up to 10 videos per batch, 1 monitor at 180-minute intervals, and 25 direct RSS lookups per day (300 lifetime), with speech-to-text disabled.

Paid packs never expire and scale across four tiers: Starter ($10 for 5,000 credits, $2.00/1K live), Growth ($35 for 25,000 credits, $1.40/1K), Pro ($110 for 100,000 credits, $1.10/1K), and Scale ($450 for 500,000 credits, $0.90/1K). Credits are stored as integer micro-credits (`1 credit = 1,000 micro-credits`), enabling exact 50% cache discounts (`0.5 credit` on `X-Cache: HIT`, reserving `0.5 credit` upfront on confirmed fresh cache hits) and exact per-second billing for opt-in Whisper STT fallback.

Elevated rate limits and monitor quotas stay active as long as an account meets either rolling 180-day net qualifying spend ($10 / $35 / $110 / $450) or holds the tier's remaining paid credit balance (`5K / 25K / 100K / 250K` credits). Prior paid accounts below both thresholds keep spending remaining credits under Paid Baseline limits (2 QPS, 3 concurrent, 2 monitors at 60 minutes, 50 RSS/day). Confirmed 4xx and 5xx errors, missing captions with `stt_fallback=false`, disabled comments, batch discovery, account reads, and direct RSS calls within daily caps all bill 0 credits.

## Key points and data

- Starter Pack: `$10` · `5,000 cr` · `$2.00/1K` live · `5 QPS` · `6 conc` · `5` monitors (`30m`) · `100` RSS/d.
- Growth Pack: `$35` · `25,000 cr` · `$1.40/1K` live · `15 QPS` · `15 conc` · `10` monitors (`15m`) · `500` RSS/d.
- Pro Pack: `$110` · `100,000 cr` · `$1.10/1K` live · `25 QPS` · `25 conc` · `20` monitors (`10m`) · `1,000` RSS/d.
- Scale Pack: `$450` · `500,000 cr` · `$0.90/1K` live · `40 QPS` · `40 conc` · `25` monitors (`5m`) · `2,000` RSS/d.
- Standard rates: `1 cr` live · `0.5 cr` cached (`$0.45–$1.00/1K`) · `0 cr` confirmed 4xx/5xx errors, direct RSS, and disabled comments.
- Opt-in Whisper STT (`stt_fallback=true`, paid packs, single explicit language): `6 cr/min` (`0.1 cr/s`, `10s` minimum, max `2,700s` / `45m`).
- Channel Monitors (Beta): `0.125 cr/poll` including empty polls.
- Exhausted or unsettled-debt accounts drop to `1 QPS`, `2 conc`, `0` upstream/batch/STT workers, `0` direct RSS/d, and paused monitors until topped up or cleared.

## Read the full article

[TranscriptFeed Pricing & Non-Expiring PAYG Packs →](https://transcriptfeed.com/pricing)
