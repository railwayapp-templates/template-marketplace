# Deploy deepseek-parser on Railway

PDF/Word/PPT to markdown API - DeepSeek parsing, zero dependencies

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deepseek-parser)

## About

You are hosting a single small FastAPI service (uvicorn on python:3.12-slim, pinned dependencies — fastapi, uvicorn, httpx, python-multipart — runs as a non-root user) that makes two upstream calls per parse: a multipart upload to api.deepseek.com/files (parsing happens at upload time; the upload returns only after parsing succeeds) and one Chat Completions extraction against the returned file_id. It is stateless: no database, no volume, nothing to back up — restarts and redeploys are always safe. The container idles at well under 100 MB RAM. Configuration: required `DEEPSEEK_API_KEY` (your key from platform.deepseek.com — rich parsing bills $0.225 per 1,000 pages to your account), optional `MAX_UPLOAD_MB` (default 25) and `DEEPSEEK_MODEL` (default deepseek-flash). Extraction is synchronous with a 300-second cap — keep documents reasonably sized for API use.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| deepseek-parser | [lNamelessl/deepseek-parser](https://github.com/lNamelessl/deepseek-parser) | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `DEEPSEEK_API_KEY` | (secret) |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS

**Category:** AI/ML · **Languages:** Python, Dockerfile

[View on Railway →](https://railway.com/deploy/deepseek-parser)
