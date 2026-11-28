# Deploy colab-jupyter on Railway

JupyterLab UI backed by a Colab GPU runtime - GPU notebooks, no VPS

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/colab-jupyter)

## About

One Railway service (Python 3.12 + FastAPI + httpx + websockets + google-auth, built from the
repo Dockerfile, runs non-root) plus one private volume at `/data` that holds your Google
credential JSON and the gateway session key. After deploy, the template asks for exactly one
variable: `GOOGLE_CREDENTIALS_JSON` — your Google refresh-token JSON (plus an optional
`QUOTA_PROJECT_ID`, the Google Cloud project ID the Colab API requires as quota project).
If you skip the variable, the gateway serves a built-in connect page where you can complete
the same OAuth loopback copy-paste flow interactively (open the consent page, approve the
`colaboratory` scope, copy the `code=4/0A...` value from the localhost address bar, paste it
back together with a quota project ID). `GATEWAY_PASSWORD` is pre-wired to a per-deploy
generated secret — find it on the service's Variables tab, sign in, click **Provision
runtime** (defaults to the free-tier T4 when eligible), wait 1–3 minutes for Google to
assign the runtime, then click **Open Jupyter**. Everything you do afterwards — notebooks,
files, kernels, sessions — lives on the Colab runtime server-side.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| colab-jupyter | [lNamelessl/colab-jupyter](https://github.com/lNamelessl/colab-jupyter) | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `GATEWAY_PASSWORD` | (secret) |
| `GOOGLE_CREDENTIALS_JSON` | (secret) |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Other · **Languages:** Python, HTML, Dockerfile, Shell

[View on Railway →](https://railway.com/deploy/colab-jupyter)
