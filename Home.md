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
| [Transcript Correction](Transcript-Correction) | Getting names right — bias prompt, correction dictionary, automatic name correction |
| [HA Integration](HA-Integration) | The custom component: per-turn speaker via LLM API, vocabulary mirroring, sensors |
| [MQTT Integration](MQTT-Integration) | Auto-discovery, context push, satellite identification, all topics, event payload |
| [Speaker Context](Speaker-Context) | Getting the recognised speaker to your LLM — delivery modes and the local-intent trade-off |
| [Experimental](Experimental) | Whisper detection, emotion detection, multiple speakers per utterance |
| [Training](Training) | Enrolling speakers — browser, upload, and over the voice satellite |
| [Tuning](Tuning) | Thresholds, extraction, calibration, media-restriction matrix, threshold recommendation |
| [Backup and Restore](Backup-and-Restore) | What the ZIP contains, restore modes, secrets note |
| [Architecture](Architecture) | Pipeline, gates, and module layout |

## Quick links

- Repository: https://github.com/BobMcGlobus/Murdock
- Container image: `ghcr.io/bobmcglobus/murdock` (amd64 + arm64)
- Issues: https://github.com/BobMcGlobus/Murdock/issues

## At a glance

![How Murdock works](https://raw.githubusercontent.com/BobMcGlobus/Murdock/main/docs/how-murdock-works.svg)

A known speaker's command is forwarded to the STT engine; the speaker
name, role and a **calibrated confidence** appear as auto-discovered
`sensor.murdock_*` entities. An unknown voice gets an empty transcript
(blocked), and the **recognition log** keeps its recording so it can be
listened to and assigned to a speaker in one click.
