# Deploy Sirene Inference on Railway

Run a CPU text-to-speech worker for your Sirene server.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/sirene-inference)

## About

Run a text-to-speech worker for an existing [Sirene](https://github.com/KevinBonnoron/sirene) server. This template deploys the inference engine, not the Sirene web app.

The worker runs CPU models such as Piper and Kokoro. You choose voices, manage models and generate audio in Sirene. Railway runs the worker and keeps its data on a persistent volume mounted at `/app/data`.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| kevinbonnoron/sirene-inference | `ghcr.io/kevinbonnoron/sirene-inference:latest` | Database |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `SIRENE_URL` | - | Public HTTPS URL of your Sirene instance, e.g. https://sirene.example.com |
| `INFERENCE_NAME` | - | Optional display name for this worker in Sirene. |
| `INFERENCE_DEVICE` | cpu | Compute device used for inference. Keep cpu on Railway. |
| `SIRENE_REGISTRATION_TOKEN` | (secret) | One-time registration token generated in Sirene under Administration → Inference servers → Add server. Valid for one hour. |

## Configuration

- **Volume:** `/app/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/sirene-inference)
