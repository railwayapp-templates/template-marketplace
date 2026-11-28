# Deploy Docling Serve on Railway

Convert PDFs, Word files and scans into Markdown and JSON for RAG.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/docling-pdf-to-markdown)

## About

![Docling logo](https://cdn.jsdelivr.net/gh/homarr-labs/dashboard-icons/svg/docling.svg)

Docling Serve is the HTTP API for **Docling**, IBM Research's open source document converter that turns PDFs, Word files, PowerPoint decks, spreadsheets, HTML and scanned images into clean Markdown and structured JSON. Docling understands page layout, reading order, tables, headings, lists, figures and formulas, and runs OCR on scans, so the output is ready for retrieval-augmented generation, search indexes and LLM pipelines. Docling is MIT-licensed and has about 70,600 GitHub stars. This template runs Docling Serve on Railway in a production shape: an API service with an optional web playground, a separate worker that does the heavy conversion, Redis as the job queue, and a Railway object storage bucket for exported files. Every route is protected by a generated API key. It is a self-hosted alternative to paid document parsing APIs such as LlamaParse, so your documents never leave your infrastructure. Expect roughly $20–50/month on Railway, depending on how many pages you process.

---

Getting good text out of documents is the unglamorous first step of most AI projects. Plain PDF text extraction scrambles columns, loses tables and drops anything scanned. Docling uses layout and table-structure models to rebuild the document the way a person reads it, then exports it as Markdown for LLMs or as a lossless JSON document with every element and its position.

**Why a separate worker.** Conversions are CPU-heavy and can take seconds to minutes for long documents. The API service accepts requests and returns quickly, while the worker processes jobs from the Redis queue. Add more worker replicas when you need more throughput, without touching the API.

**Many input formats.** Besides PDF, Docling reads Word, PowerPoint and Excel files, HTML, Markdown, AsciiDoc, CSV and images such as PNG and JPEG.

**Rich output.** Export Markdown for LLMs, HTML for display, plain text, or Docling's JSON document, which keeps every element's type, page and position for citations.

**Sync or async.** Small files can use the synchronous convert endpoints and get Markdown back in the response. For large batches, use the async endpoints: you get a task ID, poll its status, then fetch the result or download the exported file from the bucket.

**CPU image.** This template uses the CPU build, which runs anywhere Railway does. It's slower than a GPU but fine for steady document ingestion. The models download on first use and stay cached while the container runs.

**Private by default.** All API routes require the generated key, and documents are processed inside your Railway project rather than a third-party service, which matters for contracts, medical records and internal reports.

Typical cost: **~$20–50/month** on Railway for the API, worker, Redis and bucket at moderate volume. Conversion speed depends mainly on the worker's CPU and memory, so scale that service first.

---

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| docling-worker | `ghcr.io/docling-project/docling-serve-cpu:v1.30.0` | Worker |
| docling-serve | `ghcr.io/docling-project/docling-serve-cpu:v1.30.0` | Web service |
| Redis | `redis:8.2` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `DOCLING_SERVE_ENG_KIND` | docling-worker | rq | Use Redis queue engine |
| `DOCLING_SERVE_LOG_LEVEL` | docling-worker | INFO | Show conversion progress logs |
| `DOCLING_SERVE_ENG_RQ_REDIS_URL` | docling-worker | - | Queue and result store |
| `DOCLING_SERVE_ENG_RQ_QUEUE_NAME` | docling-worker | convert | Queue this worker consumes |
| `DOCLING_SERVE_ARTIFACT_STORAGE_BUCKET` | docling-worker | - | Export bucket name |
| `DOCLING_SERVE_ARTIFACT_STORAGE_ENABLED` | docling-worker | true | Worker uploads exported files |
| `DOCLING_SERVE_ARTIFACT_STORAGE_ENDPOINT` | docling-worker | t3.storageapi.dev | Bare host, no scheme |
| `DOCLING_SERVE_ARTIFACT_STORAGE_ACCESS_KEY` | docling-worker | - | Bucket access key |
| `DOCLING_SERVE_ARTIFACT_STORAGE_SECRET_KEY` | docling-worker | (secret) | Bucket secret key |
| `PORT` | docling-serve | 5001 | HTTP port for health probe |
| `UVICORN_PORT` | docling-serve | - | Port the API actually binds |
| `DOCLING_SERVE_API_KEY` | docling-serve | (secret) | X-Api-Key value for all routes |
| `DOCLING_SERVE_ENG_KIND` | docling-serve | rq | Use Redis queue engine |
| `DOCLING_SERVE_ENABLE_UI` | docling-serve | true | Mount Gradio playground at /ui |
| `DOCLING_SERVE_LOG_LEVEL` | docling-serve | INFO | Show conversion progress logs |
| `DOCLING_SERVE_ENG_RQ_REDIS_URL` | docling-serve | - | Queue and result store |
| `DOCLING_SERVE_ENG_RQ_QUEUE_NAME` | docling-serve | convert | Queue name workers listen on |
| `DOCLING_SERVE_ARTIFACT_STORAGE_BUCKET` | docling-serve | - | Export bucket name |
| `DOCLING_SERVE_ARTIFACT_STORAGE_ENABLED` | docling-serve | true | Enable presigned URL target |
| `DOCLING_SERVE_ARTIFACT_STORAGE_ENDPOINT` | docling-serve | t3.storageapi.dev | Bare host, no scheme |
| `DOCLING_SERVE_ARTIFACT_STORAGE_ACCESS_KEY` | docling-serve | - | Bucket access key |
| `DOCLING_SERVE_ARTIFACT_STORAGE_SECRET_KEY` | docling-serve | (secret) | Bucket secret key |
| `REDISHOST` | Redis | - | Private hostname, reachable only inside the project |
| `REDISPORT` | Redis | 6379 | Standard Redis port |
| `REDISUSER` | Redis | default | Default ACL user created on first boot |
| `REDIS_URL` | Redis | - | Private connection string, use this from other services |
| `REDISPASSWORD` | Redis | (secret) | Convenience alias of the generated password |
| `REDIS_PASSWORD` | Redis | (secret) | Generated password for the default user |
| `REDIS_PUBLIC_URL` | Redis | - | Public connection string over the TCP proxy, for external tools |

## Configuration

- **Start command:** `container-entrypoint docling-serve rq-worker`
- **Healthcheck:** `/ready`
- **Networking:** Public domain with automatic HTTPS
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/docling-pdf-to-markdown)
