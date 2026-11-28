# Deploy GPT Academic on Railway

LLM workbench for reading, translating and polishing academic papers

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/gpt-academic)

## About

[GPT Academic](https://github.com/binary-husky/gpt_academic) is a Gradio web workbench for large language models aimed at research work: paper translation and summarisation (PDF and LaTeX), polishing, code explanation and a set of function plugins.

This template runs the project's `ghcr.io/binary-husky/gpt_academic_nolocal:master` image (no local models). When you deploy, enter `API_KEY` (an OpenAI key; several keys can be comma-separated). The UI is protected by a login: the user is `admin` and the password is the generated `ADMIN_PASSWORD` variable on the service. The default model is `LLM_MODEL` (gpt-4o-mini); change it or other options with environment variables named like the settings in config.py, e.g. `API_URL_REDIRECT` for an OpenAI-compatible endpoint.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| GPT Academic | `ghcr.io/binary-husky/gpt_academic_nolocal:master` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `API_KEY` | (secret) |
| `ADMIN_PASSWORD` | (secret) |

## Configuration

- **Networking:** Public domain with automatic HTTPS

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/gpt-academic)
