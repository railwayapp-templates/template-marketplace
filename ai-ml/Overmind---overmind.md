# Deploy Overmind on Railway

Agent tracing, LLM evals and prompt tuning for AI agents, with MCP server

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/overmind)

## About

Overmind is an open-source platform for continuously improving AI agents. Your agent sends traces through the `overmind` Python SDK or any OpenTelemetry exporter, and Overmind scores them with LLM judges, builds datasets from real runs, runs evaluations against the metrics you define, and helps you swap prompts and models for cheaper or better ones. It also ships an MCP server so Cursor, Claude Code, Codex or OpenCode can drive it from your editor.

This template runs the full Overmind platform in one Railway project: the API, the Console web app, the Celery workers and scheduler, an isolated sandbox for document parsing and Data Workshop code, Postgres with pgvector, and Redis. The Console and the API share one public URL, so the SDK, the MCP server and the browser all point at the same address.

You only need one key to deploy: an OpenRouter API key, which Overmind uses for every judge, eval and scoring call. Traces, datasets and evaluation results stay in your own Postgres database and volume.

The image is built from Overmind v0.1.32 and pinned, so a redeploy never pulls a surprise upgrade.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Overmind | `ghcr.io/hmseeb/overmind-railway:v0.1.32-r2` | Web service |
| Sandbox | `ghcr.io/hmseeb/overmind-railway:v0.1.32-r2` | Worker |
| Redis | `redis:7.4.12` | Database |
| Postgres | `pgvector/pgvector:0.8.7-pg16-bookworm` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `HOME` | Overmind | /data/tmp | Matches upstream compose. |
| `PORT` | Overmind | 8080 | Caddy listens here and serves the Console plus the API on one domain. |
| `TMPDIR` | Overmind | /data/tmp | Scratch space, on the volume (large uploads spill here). |
| `HF_TOKEN` | Overmind | (secret) | Fine-tuning only. Hugging Face token for gated base models. |
| `DATA_ROOT` | Overmind | /data | On the volume. |
| `MEDIA_ROOT` | Overmind | /data/media | Uploads and dataset files, on the volume. |
| `POSTGRES_DB` | Overmind | - | Database name. |
| `SANDBOX_URL` | Overmind | - | Isolated runner for document parsing and Data Workshop code. |
| `DJANGO_DEBUG` | Overmind | False | Production mode. |
| `FRONTEND_URL` | Overmind | - | Used in links the API generates. |
| `POSTGRES_HOST` | Overmind | - | Database host. |
| `POSTGRES_PORT` | Overmind | 5432 | Database port. |
| `POSTGRES_USER` | Overmind | (secret) | Database user. |
| `SANDBOX_TOKEN` | Overmind | (secret) | Shared with the Sandbox service. |
| `MCP_SERVER_URL` | Overmind | - | Canonical MCP resource URL for OAuth discovery by coding agents. |
| `MODAL_TOKEN_ID` | Overmind | (secret) | Fine-tuning only. Modal token id from https://modal.com/settings/tokens |
| `OPENAI_API_KEY` | Overmind | (secret) | Optional. Only the embedding_cosine evaluator uses it. |
| `AWS_BUCKET_NAME` | Overmind | not-configured | Fine-tuning only. S3 checkpoint archive bucket. |
| `AWS_ACCESS_KEY_ID` | Overmind | not-configured | Fine-tuning only. S3 checkpoint archive. |
| `CELERY_BROKER_URL` | Overmind | - | Task queue. |
| `DJANGO_ADMIN_PATH` | Overmind | - | Unguessable path of the Django admin, as upstream recommends for public deployments. |
| `DJANGO_SECRET_KEY` | Overmind | (secret) | Signs sessions and JWTs. |
| `INFERENCE_API_KEY` | Overmind | (secret) | Fine-tuning only. Shared secret also set in the Modal secret overmind-inference. |
| `INFERENCE_API_URL` | Overmind | not-configured | Fine-tuning only. The endpoint printed by modal deploy. |
| `MODAL_ENVIRONMENT` | Overmind | overmind | Modal environment for training and serving. |
| `POSTGRES_PASSWORD` | Overmind | (secret) | Database password. |
| `FINETUNING_BACKEND` | Overmind | modal | Upstream accepts only modal. |
| `MODAL_TOKEN_SECRET` | Overmind | (secret) | Fine-tuning only. Modal token secret. |
| `OPENROUTER_API_KEY` | Overmind | (secret) | Required. Every judge, eval, trace score and optimiser call goes through OpenRouter. Get one at https://openrouter.ai/keys |
| `OVERMIND_PUBLIC_URL` | Overmind | - | Public URL of this deployment. Change it if you add a custom domain. |
| `DJANGO_ALLOWED_HOSTS` | Overmind | - | Hostnames Django answers. Add a custom domain here. |
| `FIELD_ENCRYPTION_KEY` | Overmind | - | Encrypts stored provider credentials. Never change it after first boot. |
| `OVERMIND_OPEN_SIGNUP` | Overmind | false | The first account to sign in becomes the only one. Invite teammates from a project, or set true to let anyone with the URL create an account. |
| `AWS_SECRET_ACCESS_KEY` | Overmind | (secret) | Fine-tuning only. S3 checkpoint archive. |
| `CELERY_RESULT_BACKEND` | Overmind | - | Task results. |
| `DJANGO_CORS_ALLOWED_ORIGINS` | Overmind | - | The Console is same-origin; kept explicit for clarity. |
| `SANDBOX_TOKEN` | Sandbox | (secret) | Bearer token Overmind uses to call the sandbox. |
| `SANDBOX_OCR_WORKERS` | Sandbox | 2 | Parallel OCR workers for scanned documents. |
| `SANDBOX_MEMORY_BYTES` | Sandbox | 0 | Per-run memory cap in bytes; 0 means none (upstream default). |
| `SANDBOX_ALLOW_SHARED_UID` | Sandbox | 1 | Runs share one unprivileged uid; Railway cannot grant the ptrace capability per-run uids need. |
| `REDIS_PASSWORD` | Redis | (secret) | Redis password. |
| `POSTGRES_DB` | Postgres | overmind | Database name. |
| `POSTGRES_USER` | Postgres | (secret) | Database user. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Database password. |

## Configuration

- **Start command:** `/usr/local/bin/overmind-start`
- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`
- **Start command:** `/bin/sh -c "cd /code && exec setpriv --reuid=65534 --regid=65534 --clear-groups python -m sandbox --host ::"`
- **Start command:** `/bin/sh -c "exec docker-entrypoint.sh redis-server --requirepass \"$REDIS_PASSWORD\""`
- **Start command:** `/bin/sh -c "C=/var/lib/postgresql/data/certs; mkdir -p $C && [ -s $C/server.key ] || openssl req -new -x509 -days 3650 -nodes -subj /CN=overmind-postgres -keyout $C/server.key -out $C/server.crt 2>/dev/null; chown -R postgres:postgres $C && chmod 600 $C/server.key && exec docker-entrypoint.sh postgres -c ssl=on -c ssl_cert_file=$C/server.crt -c ssl_key_file=$C/server.key"`
- **Volume:** `/var/lib/postgresql/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/overmind)
