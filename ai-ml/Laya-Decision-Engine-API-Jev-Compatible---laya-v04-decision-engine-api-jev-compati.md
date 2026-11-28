# Deploy Laya Decision Engine API (Jev-Compatible) on Railway

Self-hosted Laya API: typed choice, score and yes/no decisions on CPU.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/laya-v04-decision-engine-api-jev-compati)

## About

Laya answers typed questions about a piece of text (which option fits, where it sits on a scale, yes or no) with calibrated probabilities from a single forward pass instead of generated text. Code and weights are Apache-2.0. This template runs Laya 0.4.28's own HTTP server on CPU behind a generated API key.

Laya ships `laya-serve`, an HTTP server that speaks the request and answer format of TypeSafe's Jev decision API, so a Jev client can point its base URL at your deployment. Self-hosting it means a Python and PyTorch stack, model weights to download and keep, CPU thread tuning and an API key, since the server is open by default. This community template builds Laya 0.4.28 with every Python package pinned by SHA-256 and CPU-only PyTorch, refuses to start without a key, keeps the checkpoints on a volume, pins them to the revision Laya itself reviewed and verifies their SHA-256 digests before loading.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Laya | [baranberkay96/laya-railway](https://github.com/baranberkay96/laya-railway) (branch: main) (root: /services/laya) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8080 | Port laya-serve listens on (all IPv4 and IPv6 addresses). The healthcheck and the public domain use it; leave as is. |
| `HF_TOKEN` | (secret) | Optional Hugging Face token. The checkpoints are public; a token only helps against Hub download rate limits. |
| `LAYA_MODELS` | english,multilingual | Checkpoints loaded at startup: english, multilingual, typed-decisions. Default: the two automatic routing picks between (about 3.7 GB RAM). |
| `LAYA_API_KEY` | (secret) | Bearer key for every API call (Authorization: Bearer {key}). Generated at deploy; the server will not start without one of 24+ characters. |
| `LAYA_THREADS` | - | Torch CPU threads. Empty = the service's CPU quota, at most 8 (more threads than CPU time stalls inference). |
| `LAYA_REVISION` | reviewed | Hugging Face revision for checkpoint downloads. 'reviewed' = the commit laya 0.4.28 pins. Clear it to follow the Hub's latest. |
| `LAYA_LOG_LEVEL` | info | Server log level: critical, error, warning, info, debug or trace. |
| `LAYA_JEV_STRICT` | 0 | 1 = strict Jev wire format (no routing, action or extra confidence fields) for clients that reject unknown fields. |
| `LAYA_MAX_LOADED` | - | Checkpoints kept in memory at once (empty = upstream default 2). 1 caps RAM but reloads a checkpoint on every switch. |
| `LAYA_DEFAULT_MODEL` | - | Checkpoint for text whose language can't be detected. Empty = multilingual (upstream default); set english for mostly-English traffic. |
| `TEMPLATE_VEGA_LANE` | off | off: states past ~8k tokens stay on the encoders and are truncated. auto: laya's vega lane reads them with a 0.8B reader (+2-4 GB RAM, slow on CPU). |
| `TEMPLATE_VERIFY_DIGESTS` | true | Check each checkpoint's files against SHA-256 digests recorded for the reviewed revision before loading (only with LAYA_REVISION=reviewed). |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML · **Tags:** laya, decision-engine, classification, routing, guardrails · **Languages:** Python, Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/laya-v04-decision-engine-api-jev-compati)
