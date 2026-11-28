# Deploy OpenMed | Medical NER and PII De-identification API on Railway

OpenMed REST API: clinical entity extraction and PII de-identification

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/api)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/api?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=api)

[OpenMed](https://github.com/maziyarpanahi/openmed) is an open-source toolkit for clinical text: it finds diseases, drugs, genes and anatomy in medical notes, and it detects and removes personal information (names, dates of birth, record numbers, phones, addresses) in many languages. Its models are small open models that run on CPU. This template runs OpenMed's REST API from a pinned release, protected by an API key from the first boot, with downloaded models kept on a volume.

One service, the official OpenMed image, with a volume for the model cache. Models download from Hugging Face the first time a request uses them (a few seconds), then load from the volume after every redeploy.

OpenMed's own API key auth is turned on: every model route needs the `X-API-Key` header, while `/health`, `/readyz` and the `/docs` page stay open. The key is generated when you deploy. Request logs never contain the text you send.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| OpenMed | `ghcr.io/maziyarpanahi/openmed:v3.3.0` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8080 | Port OpenMed listens on - leave as is |
| `HF_HOME` | /data/huggingface | Hugging Face download cache on the volume, so models download once - leave as is |
| `HF_TOKEN` | (secret) | Optional Hugging Face token for gated models and higher download limits |
| `MKL_NUM_THREADS` | 2 | Same cap for the math library - keep equal to OMP_NUM_THREADS |
| `OMP_NUM_THREADS` | 2 | CPU threads per model call - keeps requests fast and memory low (torch otherwise starts one per host core) |
| `OPENMED_API_KEY` | (secret) | API key - send it as the X-API-Key header; change it and redeploy to rotate |
| `OPENMED_CACHE_DIR` | /data/openmed | Model and vocabulary cache on the volume - leave as is |
| `OPENMED_SERVICE_KEEP_ALIVE` | 10m | Unload a model after this long idle to free memory (30s, 10m, 1h; 0 = after each request) |
| `OPENMED_SERVICE_AUTH_ENABLED` | true | Require the API key on every model route - leave on for a public domain |
| `OPENMED_SERVICE_TRUSTED_HOSTS` | - | Allowed Host headers - add your custom domain here when you add one |
| `OPENMED_SERVICE_PRELOAD_MODELS` | - | Comma-separated models to load at boot (aliases or Hugging Face ids); empty loads on first request |
| `OPENMED_SERVICE_MAX_RESIDENT_MODELS` | 2 | Most models kept in memory at once; the least recently used idle one is unloaded |

## Configuration

- **Start command:** `python -c "import os,json,hashlib,sys;k=os.environ.get('OPENMED_API_KEY','').strip();k or sys.exit('OPENMED_API_KEY is empty');os.environ['OPENMED_SERVICE_AUTH_API_KEYS']=json.dumps([{'id':'railway','key_hash':hashlib.sha256(k.encode()).hexdigest(),'scopes':['*']}]);os.execvp('python',['python','-m','openmed.service.logging','--host','0.0.0.0','--port',os.environ.get('PORT','8080')])"`
- **Healthcheck:** `/readyz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/api)
