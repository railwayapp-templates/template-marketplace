# Deploy TorchCode on Railway

LeetCode-style PyTorch practice in JupyterLab with instant auto-grading

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/torchcode-1)

## About

[TorchCode](https://github.com/duoan/TorchCode) is a self-hosted practice platform for PyTorch: implement softmax, attention, GPT-2 blocks and more from scratch in Jupyter notebooks and get instant auto-grading. No GPU is needed.

This template runs the official `ghcr.io/duoan/torchcode:latest` image (JupyterLab with the problem notebooks and the grader) with a persistent volume at `/app/data`. JupyterLab can run code on the server, so it is protected with a generated access token: open the service Variables tab, copy `JUPYTER_TOKEN`, then open `https:///?token=`. The blank notebooks are reset to their templates on every restart, so keep a copy of work you want to keep.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| TorchCode | `ghcr.io/duoan/torchcode:latest` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `JUPYTER_TOKEN` | (secret) |

## Configuration

- **Start command:** `sh -c 'sed "s/--NotebookApp\.token=..//" /app/entrypoint.sh > /tmp/entrypoint.sh && exec bash /tmp/entrypoint.sh'`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/torchcode-1)
