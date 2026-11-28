# Deploy Kokoro TTS OpenAI-Compatible Speech API (API Key + Web UI) on Railway

Natural text-to-speech on CPU: OpenAI /v1/audio/speech, 70+ voices.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/kokoro-tts-openai-compatible-speech-api-)

## About

Kokoro TTS turns text into natural-sounding speech with the open Kokoro-82M model. This community template runs Kokoro-FastAPI on CPU behind a small gateway: an OpenAI-compatible `/v1/audio/speech` API protected by an API key, and a password-protected web player for trying voices in the browser.

Kokoro-82M is a compact text-to-speech model (82 million parameters, Apache-2.0) with more than 70 voices across English, Spanish, French, Italian, Portuguese, Hindi, Japanese and Chinese. Kokoro-FastAPI wraps it in an API that speaks the OpenAI speech format, plus ElevenLabs- and Cartesia-style routes, streaming and a web player.

On Railway the model runs on CPU in a private service with the weights baked into the image, so nothing is downloaded at boot. A Caddy gateway is the only public entry: API clients send the key in a header, browsers sign in with a user name and password. Thread pools are sized from the service's CPU quota, not the host's core count, so synthesis stays fast on shared hosts.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| kokoro | [baranberkay96/kokoro-tts-railway](https://github.com/baranberkay96/kokoro-tts-railway) (branch: main) (root: /services/kokoro) | Worker |
| Kokoro TTS | [baranberkay96/kokoro-tts-railway](https://github.com/baranberkay96/kokoro-tts-railway) (branch: main) (root: /services/gateway) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | kokoro | 8880 | Kokoro-FastAPI port, private only. |
| `USE_GPU` | kokoro | false | CPU inference (Railway has no GPUs). |
| `DEFAULT_VOICE` | kokoro | af_heart | Voice used when a request names none (see GET /v1/audio/voices). |
| `KOKORO_API_KEY` | kokoro | (secret) | The gateway's API key; Kokoro answers 401 to requests without it (/health stays open). |
| `KOKORO_THREADS` | kokoro | auto | Inference threads. auto = the service's CPU quota, capped at 8 (the host's core count would oversubscribe). |
| `ALLOW_DEV_UNLOAD` | kokoro | false | Keep the model unload/reload routes off. |
| `MAX_INPUT_LENGTH` | kokoro | 200000 | Characters one request may submit (upstream default 1,000,000). |
| `ENABLE_WEB_PLAYER` | kokoro | true | Serve the web player at /web/ (behind the gateway sign-in). |
| `ENABLE_DEBUG_ENDPOINTS` | kokoro | false | Keep host and process introspection routes off. |
| `ALLOW_LOCAL_VOICE_SAVING` | kokoro | false | Do not let callers write combined voices to disk (no volume). |
| `PORT` | Kokoro TTS | 8080 | Gateway port (healthcheck and public domain target). |
| `KOKORO_API_KEY` | Kokoro TTS | (secret) | API key for clients: send it as 'Authorization: Bearer {key}' (or xi-api-key / X-API-Key). 16-256 characters of A-Z a-z 0-9 . _ ~ -. |
| `KOKORO_PASSWORD` | Kokoro TTS | (secret) | Web player sign-in password, generated at deploy. 12-72 characters; anything else locks the web player until you fix it. |
| `KOKORO_UPSTREAM` | Kokoro TTS | - | Kokoro-FastAPI on the private network. |
| `KOKORO_USERNAME` | Kokoro TTS | (secret) | Web player sign-in user name (letters, digits, . _ @ -). |

## Configuration

- **Healthcheck:** `/health`
- **Healthcheck:** `/_gateway/health`
- **Networking:** Public domain with automatic HTTPS

**Category:** AI/ML · **Tags:** kokoro, tts, text-to-speech, openai-compatible, speech · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/kokoro-tts-openai-compatible-speech-api-)
