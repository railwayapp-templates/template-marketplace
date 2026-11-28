# Deploy FastSD CPU | (Just Updated) Text-to-Image API, OpenAI-Style, No GPU, API Key Pre-Set on Railway

FastSD CPU text-to-image API: SDXS Stable Diffusion on OpenVINO, no GPU

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/fastsd-cpu-or-just-updated-text-to-image)

## About

A text-to-image API turns a written prompt into a picture over plain HTTP. This template serves SDXS-512, a one-step Stable Diffusion model, on CPU with OpenVINO, the way the FastSD CPU project runs it, behind one authenticated, OpenAI-style HTTP API. The weights are inside the image, an API key is generated at deploy, and no GPU is needed.

FastSD CPU (the `rupeshs/fastsdcpu` project, MIT) is a Stable Diffusion runner built for machines with no GPU. Its fastest path is SDXS-512: a model distilled so that one denoising step is enough, converted to OpenVINO, with a tiny autoencoder to turn the result into pixels. This template runs that same path (optimum-intel's `OVStableDiffusionPipeline`, one step, guidance 1.0, the `rupeshs/taesd-ov` decoder that SDXS-512-0.9 was trained with) behind a small FastAPI server. FastSD CPU's own desktop and web interfaces are not installed; the API is the whole product.

`POST /v1/images/generations` takes JSON in the shape of the OpenAI images endpoint: `prompt`, `n` (1 to 4), `size` (`512x512`, the only size the model makes), `response_format` (`b64_json` by default, as OpenAI returns; `png` returns the image itself for one image), `seed` for repeatable output, and `steps` (1 to 4, default 1). `GET /v1/models` lists the model and the limits in force. Reply headers `X-Processing-Seconds`, `X-Seconds-Per-Image`, `X-Model` and `X-Steps` report what was done.

The weights are in the image, so nothing downloads at boot. `/health` answers 503 while the model loads and warms up, then 200 (the model itself loaded in 6 seconds on Railway). One generation runs at a time and up to 3 requests may wait; a fourth answers `429` with `Retry-After: 30`. A request that cannot finish within 240 seconds answers `504` before Railway's edge cuts the connection at about five minutes. A prompt over 1,000 characters answers `413`. Prompts and images are held in memory for one request and never logged or written to disk.

**Measured on Railway, 8 vCPU**, read from `X-Processing-Seconds` over the public URL with the model loaded (2026-11-24):

| Request | Seconds |
|---|---|
| one 512x512 image, 6 requests in a row | 0.28 to 0.34 |
| `n=4` (four images in one request) | 1.10 (0.27 each) |

For comparison, the same image on a 5 vCPU machine took 2.5 to 3.6 seconds per image, so the vCPU count matters: give the service all 8. Memory after boot and warm-up was 4.96 GB and stayed at 4.98 GB after the requests above, so give the service at least 6 GB of RAM. The decoder is the speed lever: in a local test on 5 vCPU the full Stable Diffusion decoder (`TINY_VAE=0`) took 9 to 10 of an 11-second request, and held about 0.8 GB more memory; that option is kept for anyone who wants it, but it is not measured on Railway.

**Limits.** 512x512 only, no GPU, no image-to-image, no negative prompt, no streaming. One step makes a quick, slightly soft picture, good for drafts, thumbnails, placeholders and agent loops rather than print. Output differs run to run unless you pass a `seed`. The model has no safety checker: it draws what it is asked, so keep the API key private and run your own moderation if the service is exposed to other people.

**Licence.** The wrapper and FastSD CPU's approach are MIT ("Copyright (c) 2023 Rupesh Sreeraman") and Apache-2.0. The model `rupeshs/sdxs-512-0.9-openvino` is an OpenVINO conversion of `IDKiro/sdxs-512-0.9`; both declare `license: openrail++` and are not gated (read 2026-11-24), and `rupeshs/taesd-ov` declares `license: mit`. The CreativeML Open RAIL++-M licence grants "a perpetual, worldwide, non-exclusive, no-charge, royalty-free, irrevocable copyright license to reproduce, prepare, publicly display, publicly perform, sublicense, and distribute the Complementary Material, the Model, and Derivatives of the Model", so commercial use is allowed, but it also says "You agree not to use the Model or Derivatives of the Model" for a list that includes "To generate or disseminate verifiably false information and/or content with the purpose of harming others", "To provide medical advice and medical results interpretation" and "To defame, disparage or otherwise harass others", and that restriction passes to everyone you let use the model. The licence text ships in the image at `/licenses/CreativeML-OpenRAIL++-M-LICENSE`. Commercial note: the SDXS model card says it was distilled from SD Turbo, and SD Turbo's own card calls it "a research artifact" and declares no licence; the SDXS authors call 0.9 an old version and say they withdrew 1.0 "to avoid some possible commercial and copyright risks". Read both cards and take advice before selling the output.

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `fastsd-cpu` service)
- Private URL: `http://fastsd-cpu.railway.internal:8080`
- Credentials: the `API_KEY` variable of the `fastsd-cpu` service
- Auth: `Authorization: Bearer $API_KEY` on every route except `GET /health`; no key or a wrong key answers `401`
- Health: `GET /health` returns 200 once the model is loaded (503 while loading, 10 to 40 seconds)

```bash

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| fastsd-cpu | `ghcr.io/bon5co/fastsd-cpu-railway:1.0.0@sha256:d15605d3399229e41005f7e697af62b86e0fb2fa1f84f8c37071e0b4151de3e4` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `API_KEY` | (secret) |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/fastsd-cpu-or-just-updated-text-to-image)
