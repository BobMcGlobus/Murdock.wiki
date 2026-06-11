# Murdock Wiki

**Murdock** is a self-hosted speaker-recognition Wyoming proxy for Home
Assistant. It sits between your voice satellites and your STT engine,
decides **who** is speaking, blocks unknown voices (including the TV),
and publishes the speaker to Home Assistant so your conversation agent
can personalise its answers.

## Pages

| Page | What's in it |
|---|---|
| [Installation](Installation) | HA add-on and docker-compose setup |
| [MQTT Integration](MQTT-Integration) | Auto-discovery, context push, satellite identification, all topics |
| [Training](Training) | Enrolling speakers — browser, upload, and over the voice satellite |
| [Tuning](Tuning) | Thresholds, extraction, calibration, media-restriction matrix, threshold recommendation |
| [Backup and Restore](Backup-and-Restore) | What the ZIP contains, restore modes, secrets note |
| [Architecture](Architecture) | Pipeline, gates, and module layout |

## Quick links

- Repository: https://github.com/BobMcGlobus/Murdock
- Container image: `ghcr.io/bobmcglobus/murdock` (amd64 + arm64)
- Issues: https://github.com/BobMcGlobus/Murdock/issues

## At a glance

```
Voice Satellite → Wake Word → [Murdock Proxy] → STT Engine → HA Assist Pipeline
                                    │
                                    ├─ CAM++ embedding (CPU, onnxruntime)
                                    ├─ Adaptive speaker extraction
                                    ├─ sqlite-vec KNN (cosine distance)
                                    ├─ Confidence calibration (Platt scaling)
                                    ├─ Liveness heuristics (TV rejection)
                                    ├─ Per-satellite thresholds + media-aware gating
                                    └─ MQTT (discovery out, context in) · HA REST (legacy)
```

A known speaker's command is forwarded to the STT engine; the speaker
name, role and a **calibrated confidence** appear as auto-discovered
`sensor.murdock_*` entities. An unknown voice gets an empty transcript
(blocked) and its audio lands in the *Unknown voices* postbox for review
and one-click training.
