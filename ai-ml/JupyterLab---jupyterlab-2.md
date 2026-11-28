# Deploy JupyterLab on Railway

JupyterLab notebooks in the browser, protected by a generated token

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/jupyterlab-2)

## About

[JupyterLab](https://github.com/jupyterlab/jupyterlab) is the web-based interactive environment for notebooks, code and data.

This template runs `quay.io/jupyter/minimal-notebook:latest` with a volume at `/home/jovyan/work`. Access is protected by the generated `JUPYTER_TOKEN` variable: copy it from the service variables and enter it on the login page. Keep notebooks in the `work` folder so they persist. JupyterLab includes a terminal, so keep the token secret.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| JupyterLab | `quay.io/jupyter/minimal-notebook:latest` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `JUPYTER_TOKEN` | (secret) |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/home/jovyan/work`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/jupyterlab-2)
