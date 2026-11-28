# Deploy ComfyUI on Railway

Self-hosted node-based UI for Stable Diffusion image generation.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/comfy-ui)

## About

ComfyUI is a node-based interface for Stable Diffusion and other diffusion models. Instead of a single prompt box, you wire up a graph — loaders, samplers, conditioning, upscalers, ControlNet — and every step is inspectable and reusable. It's the tool people move to when a simple text-to-image UI stops being enough, and this template runs it with a persistent volume for your models.

The hard part of hosting ComfyUI is not the app, it's the weights. Checkpoints run from two to seven gigabytes each, LoRAs and VAEs add more, and none of it belongs in a container image — baking models into the image means a multi-gigabyte rebuild every time you add one.

This template mounts a volume at `/root/ComfyUI/models`, so checkpoints, LoRAs, VAEs, embeddings and ControlNet weights persist across redeploys. Download a model once and it stays. `HF_TOKEN` is passed through for gated Hugging Face repositories, such as the licence-gated Stable Diffusion releases, and `CLI_ARGS` lets you pass ComfyUI's own flags — `--cpu` and memory-management options are the useful ones here.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| comfyui-railway | [Amritasha/comfyui-railway](https://github.com/Amritasha/comfyui-railway) | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `CLI_ARGS` | --listen 0.0.0.0 --cpu |
| `HF_TOKEN` | (secret) |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/root/ComfyUI/models`

**Category:** AI/ML · **Languages:** Dockerfile

[View on Railway →](https://railway.com/deploy/comfy-ui)
