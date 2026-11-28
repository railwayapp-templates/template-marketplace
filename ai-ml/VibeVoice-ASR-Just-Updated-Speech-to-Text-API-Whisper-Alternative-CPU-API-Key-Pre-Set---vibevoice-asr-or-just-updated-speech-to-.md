# Deploy VibeVoice-ASR | (Just Updated) Speech-to-Text API, Whisper Alternative, CPU, API Key Pre-Set on Railway

VibeVoice-ASR speech-to-text API, Whisper alternative, OpenAI-style, CPU

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/vibevoice-asr-or-just-updated-speech-to-)

## About

A speech-to-text API turns an audio file into text: send a recording, get back the words that were said. This template serves Microsoft's VibeVoice-ASR-BitNet, a speech recognition model with 1.58-bit weights, on CPU behind an OpenAI-style `POST /v1/audio/transcriptions` route, so it is a drop-in self-hosted alternative to a hosted Whisper endpoint. The weights are already inside the image, an API key is generated for you at deploy, and no GPU is needed.

The service runs Microsoft's VibeASR.cpp, a ggml runtime for the BitNet checkpoint, behind a small FastAPI server. `POST /v1/audio/transcriptions` takes a multipart `file` (anything ffmpeg can read: wav, mp3, m4a, ogg, flac, mp4, webm), an optional `response_format` (`json`, `text` or `verbose_json`, default `json`) and an optional one-line `prompt` that is passed to the model as hotwords (names and terms to spell correctly). It answers `{"text": "..."}`; the headers `X-Audio-Seconds` and `X-Processing-Seconds` report the audio length and the model time. `GET /v1/models` lists the model and the limits in force. The model card lists English, Chinese, French, Italian, Korean, Portuguese and Vietnamese.

Audio is decoded to mono 24 kHz and cut into windows of about 15 seconds, each ending at the quietest point near its boundary, then transcribed one after the other and joined. That cutting is what keeps memory flat: the runtime's memory grows linearly with the audio it is given at once (measured in a local 5-core container at about 190 MB per second on top of 1.3 GB), so a 66-second clip handed over whole reached 11 GB and the process was killed, and the same clip in 15-second windows peaked at 5.5 GB. The service handles one request at a time (a second one gets `429` with `Retry-After`), refuses an upload over 100 MiB or audio over 600 seconds (`413`), and stops a request that runs past 270 seconds (`504`). Audio is held in a temporary directory for one request and deleted afterwards; nothing is logged or kept.

**Measured on Railway, 8 vCPU:** a 11-second clip took **2.30 s** (real-time factor **0.21**); 198 seconds of audio (the same clip joined 18 times) took **35.2 s**, a real-time factor of **0.18**, so the 600-second limit is about 110 seconds of work. Peak memory over that request, from Railway's own metrics, was **4.8 GB**, and CPU peaked at 5.2 cores. The runtime is ready about 0.6 seconds after the container starts, and the image is 2.8 GB.

**What it does not do.** There are no timestamps, no speaker labels and no word-level output: the checkpoint produces plain text only, so `verbose_json` returns the text and the duration with an empty `segments` list. Accuracy was not benchmarked here: the check was that a 11-second English clip (a John F. Kennedy speech excerpt) came back word for word apart from punctuation and capitalisation, repeated 18 times with one small slip in the 198-second run ("america" for "american"), and that bad input and bad keys are refused. Only English was run; the other six languages are the model card's claim, not a result from this deploy. The hotwords `prompt` was accepted but its effect on accuracy was not measured. Windows are cut at fixed lengths, so a word spoken across a boundary can be mis-transcribed. Silence returns an empty string.

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `vibeasr` service)
- Private URL: `http://vibeasr.railway.internal:8080`
- Credentials: the `API_KEY` variable of the `vibeasr` service
- Auth: send `Authorization: Bearer $API_KEY` on every route except `GET /health`; a call without the key or with a wrong one answers `401`
- Health: `GET /health` returns 200 once the models are loaded (503 while they load)

```bash

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| vibeasr | `ghcr.io/bon5co/vibeasr-railway:1.0.0@sha256:ef0606105b461046cdf046fa88781bc3733390b23b0f07509d3f7e75d0053697` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `API_KEY` | (secret) |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/vibevoice-asr-or-just-updated-speech-to-)
