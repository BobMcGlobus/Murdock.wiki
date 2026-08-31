# Installation

Murdock ships as a Home Assistant add-on and as a standalone container —
same image, same Web UI, same database layout.

## Option A — Home Assistant add-on (recommended for HAOS)

1. **Settings → Add-ons → Add-on Store → ⋮ → Repositories** and add
   `https://github.com/BobMcGlobus/Murdock`.
2. Refresh the store, open **Murdock**, click **Install** (the image is
   built locally on first install — give it a few minutes).
3. **Configuration** tab:
   - `stt_backend`: `upstream` (local Wyoming STT) or `voxtral`
     (Mistral Cloud, needs `mistral_api_key`)
   - `upstream_uri`: your STT server, e.g. `tcp://core-whisper:10300`
   - `mqtt_enabled`: leave `true` — with the Mosquitto add-on installed
     the broker is **auto-wired** (host, port, credentials), nothing to
     enter.
4. **Start** the add-on, then **Open Web UI** (served through ingress —
   no extra port needed).

Updates appear in HA's normal update flow whenever a new version is
released; the add-on's `/data` volume (speakers, settings, models)
survives updates and reinstalls.

> **Microphone note:** HA ingress serves the UI over plain HTTP, so the
> browser microphone (`getUserMedia`) is unavailable inside the add-on
> panel. Use file upload or [train over your voice satellite](Training)
> instead — the UI detects this and guides you.

## Option B — docker-compose (Unraid, NAS, any Docker host)

Using the prebuilt multi-arch image:

```yaml
services:
  murdock:
    image: ghcr.io/bobmcglobus/murdock:latest
    container_name: murdock
    ports:
      - "10350:10350"   # Wyoming — HA connects here
      - "8099:8099"     # Web UI
    volumes:
      - murdock_data:/app/data
      - murdock_models:/app/models
    environment:
      - UPSTREAM_URI=tcp://<your-stt-host>:10300
      # Optional MQTT bootstrap (also configurable in the Web UI):
      # - MQTT_ENABLED=true
      # - MQTT_HOST=192.168.1.100
      # - MQTT_USERNAME=...
      # - MQTT_PASSWORD=...
    restart: unless-stopped

volumes:
  murdock_data:
  murdock_models:
```

Or build from source: clone the repo and `docker compose up -d` (uses
`Dockerfile.standalone`). The CAM++ and Silero VAD models (~30 MB) are
baked into the image at build time and re-downloaded at startup if
missing.

## Wire it into Home Assistant

1. HA usually auto-discovers Murdock as a Wyoming service; otherwise add
   **Settings → Devices & Services → Add Integration → Wyoming Protocol**
   with host + port `10350`.
2. In your **Assist pipeline**, select `murdock-proxy` as the
   speech-to-text engine.
3. Set up the [MQTT integration](MQTT-Integration) for the speaker
   sensors and context push.

## STT backends

Murdock obtains its transcripts from one of three backends
(**Settings → STT backend** in the Web UI):

| Backend | What it is | Notes |
|---|---|---|
| **Upstream (Wyoming)** | any Wyoming STT server (faster-whisper, wyoming-whisper, …) | streams live while you speak — lowest latency, fully local |
| **Voxtral** | Mistral Cloud API | model selectable: `voxtral-mini-latest` (fast) / `voxtral-small-latest` (more accurate) |
| **OpenAI-compatible** | any `/v1/audio/transcriptions` endpoint | OpenAI (`https://api.openai.com` + `gpt-4o-transcribe`), Groq (`https://api.groq.com/openai` + `whisper-large-v3-turbo`), OpenRouter (`https://openrouter.ai` + `openai/whisper-large-v3-turbo` — deviating request format is auto-detected, and OpenRouter routes to Groq's fast inference without a Groq account), or a local server such as speaches (`http://host:8000`, key may stay empty) |

### Home Assistant Cloud (and any other STT entity)

Cloud transcription is not a Wyoming service and has no API of its own,
so it cannot be reached the way the other backends are. It is, however,
an ordinary `stt.*` entity, and Home Assistant exposes every such entity
over `POST /api/stt/{entity_id}` — the endpoint its own frontend uses.

Pick the **Home Assistant STT entity** backend and enter the entity, e.g.
`stt.home_assistant_cloud`. It uses the URL and token already configured
under *Home Assistant*, so nothing else is needed.

The same route reaches every other STT entity in the instance — a
Whisper add-on, anything an integration provides. One thing it will not
do is point at Murdock's own entity: the request would come straight
back here, and that is refused rather than allowed to recurse.

### Local Parakeet

A transducer (RNN-T/TDT) has no re-decode cascade and no way to
hallucinate in silence, so its latency is bounded in a way an
encoder-decoder's is not — for an assistant the ceiling matters more
than the average. [`ghcr.io/achetronic/parakeet`](https://github.com/achetronic/parakeet)
serves `parakeet-tdt-0.6b-v3` as int8 ONNX behind
`/v1/audio/transcriptions`:

```bash
docker run -d --name parakeet -p 5092:5092 ghcr.io/achetronic/parakeet:latest
```

**Do not mount `/models`** — the models are baked into the image, and a
bind mount hides them (`config.json: no such file or directory`). Then
point the OpenAI-compatible backend at `http://host:5092`, model
`parakeet-tdt-0.6b-v3`, key empty unless you set `PARAKEET_API_KEY`.

Measured on CPU with 3.4 s of audio: ~260–290 ms, spread 1.12× between
best and worst run.

### Language

Home Assistant forwards whatever the pipeline is configured with, often
a full tag like `de-DE`, while these endpoints document ISO-639-1. Tags
are reduced to their primary subtag automatically, and the **STT
language** setting fills in when Home Assistant sends nothing at all.

This matters more than it sounds: an endpoint that cannot place the
language does not fail, it guesses — and nearly all of them guess
English. A German sentence then comes back as fluent English nonsense.

Two companions for the cloud backends:

- **Local fallback** — when the cloud call fails (internet down,
  provider outage), the buffered audio is transcribed one-shot over the
  Wyoming upstream instead of returning an empty transcript. Opt-in;
  needs a reachable `upstream_uri`.
- **A/B shadow engine** — transcribe every utterance with a *second*
  engine in the background (another Wyoming server, another Voxtral
  model, or another OpenAI-compatible endpoint). The shadow result is
  never returned to Home Assistant — it appears next to the primary
  transcript in the recognition log, with differing results highlighted,
  so you can compare two engines on your real commands before switching.

### Transcript quality tiers (all opt-in)

> Full detail, including the automatic name correction added in
> 0.8.3: [Transcript Correction](Transcript-Correction).

Three independently toggleable weapons against systematic
misrecognitions (custom names like "Fehenlichter"):

1. **Custom vocabulary** — your terms are sent to whisper-family cloud
   backends as the OpenAI `prompt` field, fixing them at the source.
   Not supported by Voxtral/OpenRouter (silently skipped there); for a
   local wyoming-faster-whisper set `initial_prompt` on that container.
2. **Correction dictionary** — one entry per line:
   `fehlende Lichter -> Fehenlichter` replaces deterministically (keeps
   HA's local intent matching working), `Bad-Lightstrip ~> Bed-Lightstrip`
   annotates the transcript with `[oder: …]` for an LLM agent.
   Case-insensitive, word-boundary matching; `#` comments.
3. **Dual transcript** — requires a configured shadow engine: the shadow
   runs *blocking* in parallel and both readings are merged, marking
   disagreements inline as `primary [oder: shadow]`. Engines fail on
   different words, so the union beats either alone. Costs the slower
   engine's latency (shadow capped at 6 s) and breaks rigid intent
   matching — for LLM setups. The dictionary is applied to both sides
   *before* the merge, so corrected terms produce no false disagreement.

## Env vars (bootstrap only)

Everything except these is configured in the Web UI and persisted in the
database:

| Variable | Default | Description |
|---|---|---|
| `LISTEN_URI` | `tcp://0.0.0.0:10350` | Wyoming bind address |
| `UPSTREAM_URI` | `tcp://localhost:10300` | Upstream STT engine |
| `WEB_PORT` | `8099` | Web UI port |
| `STT_BACKEND` | `upstream` | `upstream` or `voxtral` |
| `MQTT_*` | — | broker bootstrap (host, port, username, password) |
| `ADVERTISED_LANGUAGES` | — | e.g. `de,en`; empty = auto-detect |
| `LOG_LEVEL` | `info` | `debug` / `info` / `warning` / `error` |
