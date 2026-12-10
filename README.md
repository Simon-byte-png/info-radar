# Silicon Valley Info Radar

English | [简体中文](./README_CN.md)

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE)
[![Node.js](https://img.shields.io/badge/Node.js-Express-green.svg)](https://nodejs.org/)

MVP that pulls curated Silicon Valley interview/podcast RSS feeds, optionally transcribes audio, writes Chinese digests that keep source flavor, and serves a local reading UI from a JSON store.

## Quickstart

```bash
npm install
cp .env.example .env
# set OPENAI_API_KEY for Whisper + OpenAI summaries (optional; text-only path works without it)
npm run check        # RSS connectivity
npm run ingest:dry   # fetch RSS metadata only (no download/transcribe)
npm run ingest       # process latest high-score audio: download → transcribe → Chinese digest
npm run dev          # reading UI (node src/server.js)
```

## Core flow

```text
sources.json
  → src/ingest.js   RSS → score → (optional) Whisper → LLM digest
  → data/store.json
  → src/server.js + public/   web reader
```

## Notable files

| Path | Role |
| --- | --- |
| `sources.json` | Feed list — edit to add/remove sources |
| `src/scoring.js` | Quality score that decides what is worth transcribing |
| `src/ai.js` | Transcription + digest prompts |
| `src/ingest.js` | Pipeline; flags `--limit=N --min-score=N --dry-run` |
| `Dockerfile` | `node:20-slim`, `CMD node src/server.js` |

## Environment

From `.env.example`:

- `OPENAI_API_KEY` — required for Whisper audio; leave empty to skip audio sources and process text sources only
- `LOOKBACK_DAYS` — default `14`
- `SUMMARY_MODEL` — optional; must match backend prefix (`gpt-…` or `claude…`)
- Summary backend preference: OpenAI when `OPENAI_API_KEY` is set; otherwise platform `ANTHROPIC_BASE_URL` / `ANTHROPIC_AUTH_TOKEN` if injected

Daily ingest while the web server stays up:

```bash
DAILY_INGEST=on
DAILY_INGEST_HOUR=9
DAILY_LIMIT=5
```

On ephemeral preview hosts, prefer system cron + `npm run ingest` instead of in-process scheduling.

## Design notes

- Store digests, quote snippets, and person/company/topic tags — not full transcripts as the primary artifact
- Web-first reader; API-driven so a mini-program shell can reuse later
- Agent/deploy notes: [`AGENTS.md`](./AGENTS.md), [`DEPLOY.md`](./DEPLOY.md) (unchanged)

## License

MIT. See [LICENSE](./LICENSE).
