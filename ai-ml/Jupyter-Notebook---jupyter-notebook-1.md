# Deploy Jupyter Notebook on Railway

Classic Jupyter Notebook in the browser, protected by a generated token

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/jupyter-notebook-1)

## About

[Jupyter Notebook](https://github.com/jupyter/notebook) is the web-based notebook environment for interactive computing: code, text and results in one document.

This template runs `quay.io/jupyter/minimal-notebook:latest`, started in Notebook mode, with a volume at `/home/jovyan/work`. Access is protected by the generated `JUPYTER_TOKEN` variable: copy it from the service variables and enter it on the login page. Keep notebooks in the `work` folder so they persist. Jupyter can run code and open terminals, so keep the token secret.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Jupyter Notebook | `quay.io/jupyter/minimal-notebook:latest` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `JUPYTER_TOKEN` | (secret) |

## Configuration

- **Start command:** `sh -c 'export DOCKER_STACKS_JUPYTER_CMD=notebook; exec tini -g -- start.sh start-notebook.py'`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/home/jovyan/work`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/jupyter-notebook-1)
