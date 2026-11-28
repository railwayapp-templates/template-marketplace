# Deploy colab-gpu-platform on Railway

Headless GPU jobs on your Colab account - survive disconnects

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/colab-gpu-platform)

## About

One Railway service (Python 3.12 / FastAPI) with a persistent `/data` volume:

- **colab-gpu-platform** — the API + dashboard + worker. Healthcheck at `/health`
  (restart ON_FAILURE, max 10 retries). SQLite (jobs, runs, artifacts, checkpoints)
  and the Google credential JSON live on the volume, so a redeploy keeps all state.
- Public domain on the service; TCP is plain HTTPS (the platform talks to Colab
  server-side — nothing inbound except this dashboard/API).

Deploy-form variables:

- `GOOGLE_CREDENTIALS_JSON` (required) — refresh-token credential JSON for your
  Google account (gcloud ADC file contents + `quota_project_id` key, or paste the
  authorization code + quota project ID at `/connect` post-deploy).
- `APP_ACCESS_PASSWORD` — auto-generated per deploy (`${{secret(24)}}`), shown in
  the Variables tab; gates all mutations.
- `QUOTA_PROJECT_ID` (optional) — your Google Cloud project ID used as the Colab
  API quota project (`x-goog-user-project`); settable per-deploy or at `/connect`.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| colab-gpu-platform | [lNamelessl/colab-gpu-platform](https://github.com/lNamelessl/colab-gpu-platform) | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `APP_ACCESS_PASSWORD` | (secret) |
| `GOOGLE_CREDENTIALS_JSON` | (secret) |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML · **Languages:** Python, HTML, Dockerfile

[View on Railway →](https://railway.com/deploy/colab-gpu-platform)
