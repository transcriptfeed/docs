# YouTube Transcript Loaders for LangChain & LlamaIndex

Originally published at https://transcriptfeed.com/guides/youtube-transcript-langchain-llamaindex · Updated 2026-12-29 · License: CC BY 4.0

## Summary

Built-in LangChain `YoutubeLoader` and LlamaIndex `YoutubeTranscriptReader` helpers wrap local scraping from the caller's worker IP, triggering `IpBlocked` and `RequestBlocked` errors on AWS, GCP, Azure, and Docker. Subclassing LangChain `BaseLoader` or LlamaIndex `BaseReader` around `transcriptfeed-python` routes every request over HTTPS with `TRANSCRIPTFEED_API_KEY` and zero residential proxies.

Call `client.get_transcript()` or `client.batch_transcripts()` with `lang="en,auto"`, `format="json"`, `strip_noise=True`, `chunk_tokens=512`, `overlap_tokens=64`, and `include_segments=False`. TranscriptFeed performs server-side cleanup—removing standalone `[Music]` and `[Applause]` cues while preserving technical tokens like `[0]`—and packs deterministic Unicode/CJK token-bounded chunks (`64–4096` tokens, `0–512` overlap) that reset overlap at YouTube chapter boundaries.

Map each chunk straight into a framework `Document`, storing `video_id`, `title`, `channel`, `language`, `transcript_source`, `chapter_title`, `start_seconds`, `end_seconds`, and clickable `timestamp_url` (`https://youtu.be/<id>?t=<sec>`) as metadata. In LlamaIndex, list offset and URL keys inside `excluded_embed_metadata_keys` so vector embeddings stay focused on spoken text while retrieval prompts retain clickable citations. Captionless videos returning `404 captions_unavailable` bill `0 credits` and skip cleanly; repeat index builds hit snapshot cache (`X-Cache: HIT`) at `0.5 credits`.

## Key points and data

- Install: `pip install langchain-core "git+https://github.com/transcriptfeed/transcriptfeed-python.git@v0.1.0"` (or `llama-index-core`).
- Batch loading: `batch_transcripts()` ingests playlists or channels synchronously up to `100` videos per call (`10` max on Trial) with `0 cr` discovery.
- Cost: `1 cr` live · `0.5 cr` cached · `0 cr` confirmed `404 captions_unavailable` and errors.
- Related guides: [RAG Chunking Guide](https://transcriptfeed.com/guides/youtube-transcripts-for-rag) · [vs Python `youtube-transcript-api`](https://transcriptfeed.com/vs/youtube-transcript-api-python)

## Read the full article

[YouTube Transcript API: LangChain & LlamaIndex Guide on TranscriptFeed →](https://transcriptfeed.com/guides/youtube-transcript-langchain-llamaindex)
