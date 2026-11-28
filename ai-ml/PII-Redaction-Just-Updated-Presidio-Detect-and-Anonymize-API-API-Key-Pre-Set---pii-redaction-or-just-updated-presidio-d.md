# Deploy PII Redaction | (Just Updated) Presidio Detect and Anonymize API, API Key Pre-Set on Railway

Presidio PII detection and redaction API: names, emails, phones, IPs

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/pii-redaction-or-just-updated-presidio-d)

## About

PII redaction finds personal data in text, such as names, email addresses, phone numbers, IP addresses, URLs, bank and card numbers, and rewrites it before the text is stored, logged or sent to a language model. This template serves Microsoft Presidio and the spaCy `en_core_web_lg` model behind one authenticated JSON API on CPU. The model is already inside the image, an API key is generated for you at deploy, and no GPU is needed.

This template runs `presidio-analyzer` and `presidio-anonymizer` 2.2.366 with spaCy 3.8.18 behind a small FastAPI server. Presidio's own example images are two separate Flask services with no authentication; here analysis and redaction are one service. `POST /v1/redact` takes `{"text": "..."}` (or `{"texts": [...]}` for a batch) and returns the redacted text, every finding with its character offsets and score, and the list of replacements. `POST /v1/analyze` returns the findings only. Per-entity `operators` choose what happens to each kind of data: `replace` (default: the entity name in angle brackets, such as PERSON, or your own `new_value`), `redact`, `mask` or `hash`. `entities`, `score_threshold` and `allow_list` narrow what is reported, and `GET /v1/entities` lists the 24 entity types this build detects.

The spaCy model is baked into the image, so nothing downloads at boot and the first request is answered from memory. The service sizes its thread pools from the container's own CPU quota instead of the host's core count, handles one request at a time so memory stays bounded, and refuses a text over 200,000 characters or a batch over 100 texts. The text you send is held for the length of one request and is never logged or written to disk.

**Measured on Railway, 8 vCPU:** a 150-character text is redacted in about **0.14 s**, a 10,000-character document in **0.47 s** (21,000 characters per second), a 100,000-character document in **9.4 s** and the 200,000-character maximum in **28.4 s**. A batch of 100 short texts takes **1.2 s** (86 texts per second), and 30 sequential short requests averaged 117 ms each including the network. The model loads in 2.8 s after the container starts. Resident memory was 0.8 GB at boot and peaked at **1.5 GB** after the 200,000-character request. Speed falls off on very long texts that contain thousands of findings, so split large documents into pieces of 10,000 to 50,000 characters.

Accuracy is Presidio's, not ours: pattern recognizers (email, IP, phone, IBAN, card, US SSN) are precise, while names and places come from a statistical English model and are not complete, so treat this as a strong first pass and not as a guarantee that nothing personal is left. English only.

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `pii` service)
- Private URL: `http://pii.railway.internal:8080`
- Credentials: the `API_KEY` variable of the `pii` service
- Auth: send `Authorization: Bearer $API_KEY` on every route except `GET /health`; a call without the key or with a wrong one answers `401`
- Health: `GET /health` returns 200 once the model is loaded (503 while it loads)

```bash

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| pii | `ghcr.io/bon5co/presidio-railway:1.0.0@sha256:578a3ec09829fd772b7cdc50f56951e6ac6aca0d82980966df533100d083da6f` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `API_KEY` | (secret) |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/pii-redaction-or-just-updated-presidio-d)
