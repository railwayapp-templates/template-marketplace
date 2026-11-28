# Deploy TensorFlow Serving | (Just Updated) ML Model Inference API, Bearer Key From Boot on Railway

TensorFlow Serving model inference REST API with generated bearer key

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/tensorflow-serving-or-just-updated-ml-mo)

## About

**Built for an LLM agent to deploy and use.** There is nothing to fill in: the API key is generated at deploy time, every request except the health probe needs it, a sample model answers from the first minute, and the contract below lists every URL and variable name with one script that checks health, auth and a prediction.

TensorFlow Serving is Google's production model server: it loads TensorFlow SavedModels from disk and answers prediction requests over REST and gRPC, with model versioning and hot reload. This template runs TensorFlow Serving 2.21 behind a small wrapper that puts a bearer key in front of the REST API, serves every model found on the volume, and caps the thread pools to the container's CPU quota.

This template runs one service, built from the official **tensorflow/serving** `2.21.0` image (pinned by digest) in the public wrapper [bon5co/tf-serving-railway](https://github.com/bon5co/tf-serving-railway), with the volume at `/models`. The stock image has no authentication at all, so a public URL would let anyone run inference on your CPU. In this template a Caddy proxy listens on the Railway port and forwards to TensorFlow Serving only when the request carries `Authorization: Bearer` plus the value of `API_KEY`; anything else gets 401. Only `/healthz` is open, and it reports the state of the first model.

Models live on the volume as `/models/NAME/VERSION/saved_model.pb` with `VERSION` a number. On a first boot with an empty volume the wrapper seeds the sample model `half_plus_two` (it returns x/2 + 2) so the API answers straight away. Set `MODEL_URL` to a `.tar.gz` of numeric version folders to fetch your own model once into `/models/MODEL_NAME`, or copy a model folder onto the volume: the model list is rescanned every 10 seconds and new folders are loaded without a restart. Thread pools are sized from the container's CPU quota, not the host's core count.

The gRPC port 8500 is open on the private network only: other services in the project reach it at `tensorflow-serving.railway.internal:8500`, and it has no authentication, so it is not exposed publicly.

### Agent contract

- Public URL: `https://`, on the `tensorflow-serving` service (set `TFS_URL` to it, no trailing slash)
- Private URL: REST `http://tensorflow-serving.railway.internal:8080` (key required), gRPC `tensorflow-serving.railway.internal:8500` (no key, private network only)
- Credentials: the key is in `API_KEY` (on the `tensorflow-serving` service)
- Auth: send `Authorization: Bearer API_KEY` on every REST request except `/healthz`; a missing or wrong key gets 401
- Health: `GET /healthz` returns 200 with no credentials once the first model is loaded

```bash

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| tensorflow-serving | `ghcr.io/bon5co/tf-serving-railway:2.21.0@sha256:811b5000d9f1be70080f3782d64c12ca0bb67c40b394fed4633f76389434991a` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `API_KEY` | (secret) |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/models`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/tensorflow-serving-or-just-updated-ml-mo)
