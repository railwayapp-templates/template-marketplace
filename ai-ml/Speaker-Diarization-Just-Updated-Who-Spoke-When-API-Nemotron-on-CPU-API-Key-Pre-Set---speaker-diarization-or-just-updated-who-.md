# Deploy Speaker Diarization | (Just Updated) Who Spoke When API, Nemotron on CPU, API Key Pre-Set on Railway

Nemotron speaker diarization API: who spoke when, up to 8 speakers

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/speaker-diarization-or-just-updated-who-)

## About

Speaker diarization answers "who spoke when": give it a recording and it returns time-stamped segments labelled speaker_0, speaker_1 and so on, for up to eight voices. This template serves NVIDIA Nemotron-3-Diarization, a 100M-parameter open model, behind one authenticated JSON API on CPU. The weights are already inside the image, an API key is generated for you at deploy, and no GPU is needed.

This template runs `nvidia/Nemotron-3-Diarization` with `transformers` 5.24.0 and PyTorch on CPU behind a small FastAPI server. The native `transformers` classes are used, so no remote model code and no NeMo toolkit. `POST /v1/diarize` takes audio as a multipart `file` or as a base64 `audio` field in a JSON body, in any format ffmpeg reads (wav, mp3, m4a, ogg, flac, opus, mp4), and returns `segments` with `speaker`, `speaker_id`, `start` and `end` in seconds, plus `num_speakers` and `duration_seconds`. Speakers are numbered by first appearance. Segments of different speakers may overlap, because the model detects overlapped speech. Add `rttm=true` to also get an RTTM string for scoring tools, and `merge_gap` (seconds) to join one speaker's neighbouring segments. `mode` defaults to `offline`, which gives the whole recording to the model; `low_latency`, `very_low_latency` and `ultra_low_latency` run the step-by-step streaming path of the same model, which is far slower on CPU. `GET /v1/models` describes the model.

The weights are baked into the image, so the first request is answered from disk and no model download hides inside a request that Railway's edge would abandon after five minutes. The service sizes its PyTorch thread pool from the container's own CPU quota instead of the host's core count, handles one request at a time so memory stays bounded, and refuses a recording longer than 1800 seconds or a file above 100 MB.

**Measured on Railway, 8 vCPU:** a 97.6 s conversation was diarized in **1.2 s** (81x real time); a 586 s recording in **10.2 s** (58x); a 1758 s recording in **28.5 s** (62x), the whole request answered in 28.9 s. The default `offline` mode is the one to use. The streaming `low_latency` mode took 25.4 s on the 97.6 s clip, 3.9x real time, about 20 times slower for the same audio. The model loads in about 5 s after the container starts, and the process peak resident memory read **0.8 GB** after boot, **1.3 GB** after the 586 s file and **2.3 GB** after the 1758 s file (`peak_rss_mb` on `/health`), so memory grows with recording length. Accuracy was not benchmarked here: the clip gave six speakers where the number actually present was not checked, so treat `num_speakers` as the model's estimate. Short back-channel utterances and heavy overlap are the usual weak spots of any diarizer.

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `diarization` service)
- Private URL: `http://diarization.railway.internal:8080`
- Credentials: the `API_KEY` variable of the `diarization` service
- Auth: send `Authorization: Bearer $API_KEY` on every route except `GET /health`; a call without the key or with a wrong one answers `401`
- Health: `GET /health` returns 200 once the model is loaded (503 while it loads)

```bash

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| diarization | `ghcr.io/bon5co/diarization-railway:1.0.0@sha256:ef621f73f71a011e5ab83ed089ab88be7b49726a2edc1cb6be7e892671267468` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `API_KEY` | (secret) |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/speaker-diarization-or-just-updated-who-)
