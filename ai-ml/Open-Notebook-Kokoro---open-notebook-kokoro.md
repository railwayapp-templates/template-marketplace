# Deploy Open Notebook + Kokoro on Railway

Self-hosted NotebookLM: Open Notebook with free Kokoro podcast TTS

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/open-notebook-kokoro)

## About

Open Notebook is an open-source, self-hosted alternative to Google NotebookLM. You collect sources (PDFs, web pages, YouTube videos, audio, text) into notebooks, chat with them with citations, write notes, run transformations such as summaries, and turn a notebook into a podcast with up to four speakers. It works with OpenAI, Anthropic, Gemini, Ollama, OpenRouter and many other AI providers.

Open Notebook runs a Next.js web app, a FastAPI backend and a background worker in one container, and stores everything in SurrealDB. Uploaded files are kept on disk. Podcasts need a text-to-speech provider, which usually means a paid API billed per minute of audio. Without a password, anyone who finds the URL can use the app and the AI provider keys stored in it.

This template runs Open Notebook with SurrealDB and a private Kokoro text-to-speech service on Railway's private network. A password is generated, and Kokoro is set up as the default podcast voice model on first start, so podcast audio costs nothing per minute.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| SurrealDB | `surrealdb/surrealdb:v2.7.0` | Database |
| Open Notebook | `lfnovo/open_notebook:1.16.0` | Web service |
| Kokoro | `ghcr.io/remsky/kokoro-fastapi-cpu:v0.10.0` | Worker |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | SurrealDB | 8000 | SurrealDB port |
| `SURREAL_LOG` | SurrealDB | info | Log level |
| `SURREAL_BIND` | SurrealDB | [::]:8000 | Address SurrealDB listens on, IPv4 and IPv6 |
| `SURREAL_PASS` | SurrealDB | - | SurrealDB root password (generated) |
| `SURREAL_PATH` | SurrealDB | rocksdb:/data/open-notebook.db | RocksDB storage on the volume |
| `SURREAL_USER` | SurrealDB | (secret) | SurrealDB root user (generated) |
| `PORT` | Open Notebook | 8502 | Port of the web app (the API is reached through it) |
| `API_URL` | Open Notebook | - | Public URL the browser uses for the API (auto-configured) |
| `ON_SETUP_PY` | Open Notebook | import os, sys, time, json, urllib.request, urllib.error
B = "http://127.0.0.1:5055/api"
K = os.environ.get("KOKORO_BASE_URL", "").rstrip("/")
H = {"Authorization": "Bearer " + os.environ.get("OPEN_NOTEBOOK_PASSWORD", ""), "Content-Type": "application/json"}
NAME = "Kokoro (built-in)"
VOICES = {"alloy": "af_alloy", "ash": "am_adam", "echo": "am_echo", "nova": "af_nova", "shimmer": "af_bella", "onyx": "am_onyx", "fable": "bm_fable", "coral": "af_heart", "sage": "af_sarah"}
def log(*a): print("kokoro-setup:", *a, flush=True)
def call(m, p, body=None, base=B, h=H):
    r = urllib.request.Request(base + p, data=None if body is None else json.dumps(body).encode(), headers=h, method=m)
    try:
        with urllib.request.urlopen(r, timeout=60) as x: return x.status, json.loads(x.read() or b"null")
    except urllib.error.HTTPError as e: return e.code, e.read()[:300].decode("utf-8", "replace")
    except Exception as e: return 0, str(e)[:200]
if not K: log("KOKORO_BASE_URL is empty, skipped"); sys.exit(0)
for i in range(120):
    s, _ = call("GET", "/models/defaults")
    if s == 200: break
    time.sleep(5)
else: log("API not ready after 10 minutes, skipped"); sys.exit(0)
s, creds = call("GET", "/credentials")
if s == 200 and any(c.get("name") == NAME for c in creds): log("already set up, skipped"); sys.exit(0)
s, cred = call("POST", "/credentials", {"name": NAME, "provider": "openai_compatible", "modalities": ["text_to_speech"], "base_url": K})
if s != 201: log("create credential failed:", s, cred); sys.exit(0)
s, r = call("POST", "/credentials/%s/register-models" % cred["id"], {"models": [{"name": "kokoro", "provider": "openai_compatible", "model_type": "text_to_speech"}]})
log("register model:", s, r)
s, models = call("GET", "/models")
mid = next((m["id"] for m in (models if s == 200 else []) if m.get("name") == "kokoro" and m.get("type") == "text_to_speech"), None)
if not mid: log("kokoro model not found"); sys.exit(0)
s, d = call("GET", "/models/defaults")
if s == 200 and not d.get("default_text_to_speech_model"):
    log("default TTS model:", call("PUT", "/models/defaults", {"default_text_to_speech_model": mid})[0])
s, v = call("GET", "/audio/voices", base=K, h={})
have = set(x if isinstance(x, str) else x.get("id") for x in (v.get("voices", []) if s == 200 and isinstance(v, dict) else []))
log("kokoro voices:", len(have))
s, profiles = call("GET", "/speaker-profiles")
for p in (profiles if s == 200 else []):
    if p.get("voice_model"): continue
    sp = []
    for n, x in enumerate(p["speakers"]):
        x = dict(x); want = VOICES.get(x.get("voice_id"), ("af_heart", "am_michael")[n % 2])
        x["voice_id"] = want if (not have or want in have) else ("af_heart", "am_michael")[n % 2]
        sp.append(x)
    s2, _ = call("PUT", "/speaker-profiles/%s" % p["id"], {"name": p["name"], "description": p.get("description", ""), "voice_model": mid, "speakers": sp})
    log("speaker profile", p["name"], s2)
log("done")
 | Connects the built-in Kokoro service on first start; skipped once it is set up |
| `SURREAL_URL` | Open Notebook | - | SurrealDB over the private network (auto-configured) |
| `CORS_ORIGINS` | Open Notebook | - | Origins allowed to call the API (auto-configured) |
| `LOGURU_LEVEL` | Open Notebook | INFO | Log level of the API and worker |
| `SURREAL_USER` | Open Notebook | (secret) | SurrealDB user (auto-configured) |
| `TTS_BATCH_SIZE` | Open Notebook | 2 | Text-to-speech requests sent at once per podcast. Kept low for the CPU Kokoro service |
| `KOKORO_BASE_URL` | Open Notebook | - | Kokoro text-to-speech over the private network (auto-configured). Registered as the default podcast voice model on first start |
| `SURREAL_DATABASE` | Open Notebook | open_notebook | SurrealDB database |
| `SURREAL_PASSWORD` | Open Notebook | (secret) | SurrealDB password (auto-configured) |
| `SURREAL_NAMESPACE` | Open Notebook | open_notebook | SurrealDB namespace |
| `ESPERANTO_TTS_TIMEOUT` | Open Notebook | 600 | Seconds per text-to-speech request |
| `OPEN_NOTEBOOK_PASSWORD` | Open Notebook | (secret) | Password for the web app and the REST API (generated). Read it here after deploy |
| `OPEN_NOTEBOOK_ENCRYPTION_KEY` | Open Notebook | - | Encrypts AI provider keys stored in the database (generated). Don't change it after you save keys |
| `PORT` | Kokoro | 8880 | Port of the Kokoro speech API |

## Configuration

- **Start command:** `/surreal start --no-banner`
- **Healthcheck:** `/health`
- **Volume:** `/data`
- **Start command:** `/bin/bash -c "printenv ON_SETUP_PY > /tmp/kokoro-setup.py; /app/.venv/bin/python /tmp/kokoro-setup.py & exec /app/scripts/docker-entrypoint.sh /usr/bin/supervisord -c /etc/supervisor/conf.d/supervisord.conf"`
- **Healthcheck:** `/api/auth/status`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/open-notebook-kokoro)
