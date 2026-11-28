# Deploy Translation API | (Just Updated) LibreTranslate-Compatible, 400+ Languages, API Key Pre-Set on Railway

MADLAD-400 translation API on CTranslate2, LibreTranslate-compatible

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/translation-api-or-just-updated-libretra)

## About

A self-hosted machine translation API translates text between hundreds of languages without sending it to a hosted service. This template serves Google's MADLAD-400-3B translation model on CTranslate2, on CPU, behind one authenticated JSON API that follows LibreTranslate's `/translate` request and response shape. The model is already inside the image, an API key is generated for you at deploy, and no GPU is needed.

This template runs CTranslate2 4.9.0 with the int8 conversion of `google/madlad400-3b-mt` behind a small FastAPI server. `POST /translate` takes `{"q": "text", "source": "en", "target": "de"}` (or `q` as a list of texts) and returns `{"translatedText": ...}`; a list in gives a list out. 454 target languages are accepted, listed by `GET /languages` (add `?targets=true` for the target codes). The model needs no source language, so `source` is ignored and `"auto"` works. There is no `/detect` route, because this model cannot detect a language. Lines stay lines, and a line over 400 characters is split at sentence ends and translated piece by piece.

The weights are baked into the image, so nothing downloads at boot and the model is ready about 4 seconds after the container starts. The service sizes its thread pools from the container's own CPU quota instead of the host's core count, handles one request at a time so memory stays bounded, and refuses a text over 20,000 characters or a list over 50 texts. The text you send is held for the length of one request and is never logged or written to disk.

**Measured on Railway, 8 vCPU (two separate deploys, so a range):** a single sentence of about 75 characters translates in **1.2 to 1.4 s**; a 233-character paragraph takes **2.4 to 3.4 s**; a 2,300-character text takes **7 to 16 s**; an 11,650-character English text into Japanese took **31 to 159 s**, and a 13,980-character text into German took **123 s**. A list of 50 short sentences took **10 s** (about 5 sentences per second). Resident memory is **5.3 GB** right after boot and peaked at **6.0 GB** after those requests. Speed varies with the target language (Japanese and Thai produce many more tokens than German), so split documents into pieces of about 5,000 characters or fewer: the edge proxy cuts a request off after roughly 5 minutes, and the 20,000-character limit is a safety cap, not a promise that a worst-case text finishes in time.

Translation quality was not scored here. On spot checks the output is fluent for common languages, but this model sometimes repeats or adds a clause on a very short input, so check output that matters, and treat low-resource languages as a rough draft.

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `translate` service)
- Private URL: `http://translate.railway.internal:8080`
- Credentials: the `API_KEY` variable of the `translate` service
- Auth: send `Authorization: Bearer $API_KEY` on every route except `GET /health` (LibreTranslate's JSON `api_key` field is also accepted); a call without the key or with a wrong one answers `401`
- Health: `GET /health` returns 200 once the model is loaded (503 while it loads)

```bash

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| translate | `ghcr.io/bon5co/ctranslate-madlad-railway:1.0.0@sha256:f17d6ec5629ddc37a75499fb492e99b98c09b3999b74b10e4834129b37eab3d4` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `API_KEY` | (secret) |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/translation-api-or-just-updated-libretra)
