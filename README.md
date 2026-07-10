# Tunova — ready-to-use automation templates

Drop-in workflows that generate **Suno AI music (v5.5)** with the [Tunova API](https://tunova.ai) — async, billed only on successful renders.

> **Get a free API key** (50 tokens ≈ 5 songs, no card) at **[tunova.ai](https://tunova.ai)**.

## n8n

Four importable workflows in [`/n8n`](./n8n) — they use the core **HTTP Request** node, so they run on **any n8n** (Cloud or self-hosted), no community node required.

| Template | What it does |
|---|---|
| [`01-form-to-song.json`](./n8n/01-form-to-song.json) | A hosted form → generates a song from the prompt → returns the audio URL. Great for a personalized-song page. |
| [`02-webhook-to-song.json`](./n8n/02-webhook-to-song.json) | `POST /generate-song` webhook with `{ "prompt": "..." }` → responds with the finished `audio_url`. A drop-in music-generation endpoint for your app. |
| [`03-playlist-to-telegram.json`](./n8n/03-playlist-to-telegram.json) | Batch-generates a whole playlist (theme → N varied tracks) and sends each finished track to a Telegram chat. One failed render never breaks the batch — it auto-refunds while the rest arrive. |
| [`04-ambient-mix-factory.json`](./n8n/04-ambient-mix-factory.json) | Scheduled ambient long-mix factory: every morning renders a set of seamless instrumental tracks and assembles an M3U playlist + JSON manifest (URLs + runtime) ready for ffmpeg/Creatomate — the music step for hours-long ambience videos. |

### Setup (once)

1. **Import** the workflow: n8n → *Workflows* → *Import from File* → pick the `.json`.
2. **Create the credential:** n8n → *Credentials* → *New* → **Header Auth**
   - **Name:** `X-API-Key`
   - **Value:** your Tunova key (`sk_live_…`)
3. On both **Tunova** HTTP nodes, select that credential.
4. Activate the workflow. (`03` also needs a **Telegram** credential — a bot token from @BotFather — and your chat id in *Playlist config*.)

### How it works

`POST https://api.tunova.ai/api/generate` with `{ "prompt": "…" }` returns a `job_id` (generation is async, ~1–3 min). The workflow waits, then reads `GET https://api.tunova.ai/api/jobs/{job_id}` — when `status` is `complete`, `clips[0].audio_url` is a stable MP3 link.

For very long renders, replace the single `Wait` with a poll loop (Wait → GET → `IF status != complete` → back to Wait).

## Other platforms

Zapier and Make require a published integration app (separate projects) — not yet available. For now, any tool that can make an HTTP request works with the two calls above.

---

Docs & keys: **[tunova.ai](https://tunova.ai)** · MCP server: `POST https://api.tunova.ai/mcp` · MIT licensed.
