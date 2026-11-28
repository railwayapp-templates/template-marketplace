# Deploy Supertonic 2 TTS | (Just Updated) OpenAI-Compatible Text-to-Speech API, No GPU, API Key Pre-Set on Railway

Supertonic 2 TTS API: OpenAI-compatible text-to-speech on CPU, no GPU

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/supertonic-2-tts-or-just-updated-openai-)

## About

A text-to-speech API turns written text into spoken audio over plain HTTP. This template serves Supertonic 2, a 66-million-parameter speech model from Supertone, on CPU with ONNX Runtime, behind one authenticated, OpenAI-compatible HTTP API. The weights are inside the image, an API key is generated at deploy, and no GPU is needed.

Supertonic 2 is Supertone's on-device speech model: four small ONNX networks (a duration predictor, a text encoder, a flow-matching vector estimator and a vocoder) that together turn text into 44.1 kHz audio in a handful of denoising steps. It speaks English, Korean, Spanish, Portuguese and French in ten built-in voices, five female (F1 to F5) and five male (M1 to M5). This template runs Supertone's own inference code, copied unchanged from its repository, behind a small FastAPI server.

`POST /v1/audio/speech` takes JSON in the shape of the OpenAI speech endpoint: `input` (the text), `voice` (`F1` to `F5`, `M1` to `M5`, or an OpenAI voice name such as `alloy` or `nova`, mapped to a fixed Supertonic voice), `model` (`supertonic-2`; `tts-1` and `tts-1-hd` are accepted as aliases), `response_format` (`wav` by default, or `mp3`, `flac`, `pcm`), `speed` (0.5 to 2.0, default 1.05) and `language` (`en`, `ko`, `es`, `pt`, `fr`; default `en`). Two extras: `steps` (1 to 20, default 8) trades speed for smoothness, and `seed` makes a request repeatable. `GET /v1/models` lists the model and the limits in force, and `GET /v1/audio/voices` lists the voices. Reply headers `X-Processing-Seconds`, `X-Audio-Seconds`, `X-Realtime-Factor`, `X-Voice`, `X-Language` and `X-Steps` report what was done.

The weights are in the image, so nothing downloads at boot. `/health` answers 503 while the model loads, then 200 (the model loaded in under one second on Railway). One synthesis runs at a time and up to 3 requests may wait; a fourth answers `429` with `Retry-After: 30`. Long input is split at sentence boundaries and joined with a short pause, and a request that cannot finish within 240 seconds answers `504` before Railway's edge cuts the connection at about five minutes. Input over 5,000 characters answers `413`. Text and audio are never logged or written to disk.

**Measured on Railway, 8 vCPU**, read from the reply headers over the public URL with the default 8 steps (2026-11-24):

| Request | Seconds of compute | Audio produced |
|---|---|---|
| one 114-character sentence, 5 requests in a row | 0.31 to 0.40 | 8.4 seconds |
| the same sentence with `steps` set to 2 | 0.20 | 8.4 seconds |
| 2,879 characters (10 pieces) in one request | 6.5 | 190 seconds |

That is about 25 seconds of speech for every second of compute on a single sentence, and 29 on a long text. Memory was 453 MB after boot and warm-up and peaked at 610 MB after the requests above, so a small plan is enough; the speed figures need the 8 vCPU the service gets by default, because the entrypoint sizes the ONNX thread pool from the container's CPU quota. English, French and Korean requests returned valid audio of the expected length; how natural each voice sounds is for you to judge.

**Limits.** No voice cloning, no streaming, no SSML, no word timestamps, and no languages other than the five above. Text outside the symbols the model knows (emoji and most other scripts) is dropped silently rather than rejected.

**Licence and permitted use.** The wrapper is Apache-2.0 and Supertone's inference code is MIT. The weights `Supertone/supertonic-2` declare `license: openrail` and are not gated (read 2026-11-24); the licence is the BigScience Open RAIL-M License, whose text ships in the image at `/licenses/BigScience-OpenRAIL-M-LICENSE`. It grants "a perpetual, worldwide, non-exclusive, no-charge, royalty-free, irrevocable copyright license", so commercial use is allowed, but paragraph 5 says that "You shall require all of Your users who use the Model or a Derivative of the Model to comply with the terms of this paragraph", so anyone you let call this API is bound too. Attachment A says "You agree not to use the Model or Derivatives of the Model": (a) in any way that violates any applicable law or regulation; (b) for the purpose of exploiting, harming or attempting to exploit or harm minors in any way; (c) to generate or disseminate verifiably false information and/or content with the purpose of harming others; (d) to generate or disseminate personal identifiable information that can be used to harm an individual; (e) to generate or disseminate information and/or content (e.g. images, code, posts, articles), and place the information and/or content in any context (e.g. bot generating tweets) "without expressly and intelligibly disclaiming that the information and/or content is machine generated"; (f) to defame, disparage or otherwise harass others; (g) to impersonate or attempt to impersonate (e.g. deepfakes) others without their consent; (h) for fully automated decision making that adversely impacts an individual's legal rights or otherwise creates or modifies a binding, enforceable obligation; (i) for any use intended to or which has the effect of discriminating against or harming individuals or groups based on online or offline social behavior or known or predicted personal or personality characteristics; (j) to exploit any of the vulnerabilities of a specific group of persons based on their age, social, physical or mental characteristics, in order to materially distort the behavior of a person pertaining to that group in a manner that causes or is likely to cause that person or another person physical or psychological harm; (k) for any use intended to or which has the effect of discriminating against individuals or groups based on legally protected characteristics or categories; (l) to provide medical advice and medical results interpretation; (m) to generate or disseminate information for the purpose to be used for administration of justice, law enforcement, immigration or asylum processes, such as predicting an individual will commit fraud/crime commitment (e.g. by text profiling, drawing causal relationships between assertions made in documents, indiscriminate and arbitrarily-targeted use). Item (e) matters most for a voice API: say so wherever listeners hear the audio. The model has no content filter and no watermark, so keep the API key private and moderate what you let others send it.

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `supertonic` service)
- Private URL: `http://supertonic.railway.internal:8080`
- Credentials: the `API_KEY` variable of the `supertonic` service
- Auth: `Authorization: Bearer $API_KEY` on every route except `GET /health`; no key or a wrong key answers `401`
- Health: `GET /health` returns 200 once the model is loaded (503 while loading, a few seconds)

```bash

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| supertonic | `ghcr.io/bon5co/supertonic-railway:1.0.0@sha256:662d692fb76ff23337e01502c0bc9740e528969eed0c40eb693b5e5309d0877d` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `API_KEY` | (secret) |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/supertonic-2-tts-or-just-updated-openai-)
