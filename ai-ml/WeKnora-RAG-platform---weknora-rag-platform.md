# Deploy WeKnora RAG platform on Railway

WeKnora document RAG with DocReader parsing, ParadeDB search, and Redis

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/weknora-rag-platform)

## About

WeKnora is Tencent's open-source platform for document understanding and retrieval-augmented generation. Upload PDFs, Office files, web pages and more into knowledge bases, then ask questions and get answers that cite the retrieved passages.

This template runs WeKnora v0.9.0 as five services: the public web UI, the private Go API with its background workers, the private DocReader parsing service, ParadeDB (PostgreSQL with pgvector and BM25 search), and password-protected Redis for the document-processing queue. Uploaded files, the database and the queue each have their own volume. Public sign-up is closed, and the first boot creates one administrator account with a generated password, found in the `WeKnora App` service variables as `WEKNORA_ADMIN_PASSWORD` (sign in as `admin@example.com` unless you change `WEKNORA_ADMIN_EMAIL` before deploying). After signing in, add your own chat and embedding models from any OpenAI-compatible endpoint or supported provider.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Redis | `redis:8.4.0-alpine@sha256:4eec4565e45aa0b3966554c866bc73211e281b0b3d89fe9a33c982e6faca809d` | Database |
| WeKnora | `wechatopenai/weknora-ui:v0.9.0@sha256:df26705d866997db07f3da78dabedc4f594b383566a3996810c166a5c6bee393` | Web service |
| PostgreSQL | `paradedb/paradedb:v0.25.11-pg17@sha256:78d65750f0f88a56548526201bcab9910f83b90fe929cdbf979890f3f80b0f95` | Database |
| WeKnora DocReader | `wechatopenai/weknora-docreader:v0.9.0@sha256:8c71ec3cc2e291829c3938d2c7dc5f921c1d10551c8774bf844c83bc4aa3cb84` | Worker |
| WeKnora App | `wechatopenai/weknora-app:v0.9.0@sha256:25b20959b7456f7842ef55ed4feff3694dbd0c6f8af4117c1fb3c5dec6bdf14d` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `REDIS_PASSWORD` | Redis | (secret) | Generated Redis password for the document-processing queue. |
| `PORT` | WeKnora | 80 | Public nginx port. |
| `APP_HOST` | WeKnora | - | Private WeKnora App host. |
| `APP_PORT` | WeKnora | 8080 | Private WeKnora App port. |
| `DEFAULT_LOCALE` | WeKnora | en-US | Interface language for new browsers. |
| `MAX_FILE_SIZE_MB` | WeKnora | 50 | Largest upload nginx forwards, in MB. |
| `POSTGRES_DB` | PostgreSQL | weknora | WeKnora database name. |
| `POSTGRES_USER` | PostgreSQL | (secret) | WeKnora database user. |
| `POSTGRES_PASSWORD` | PostgreSQL | (secret) | Generated database password. |
| `TZ` | WeKnora DocReader | UTC | Container time zone. |
| `LOG_LEVEL` | WeKnora DocReader | INFO | DocReader log level. |
| `GRPC_AUTH_TOKEN` | WeKnora DocReader | (secret) | Generated token the app must present to DocReader. |
| `MAX_FILE_SIZE_MB` | WeKnora DocReader | 50 | Largest document DocReader accepts, in MB. |
| `DOCREADER_GRPC_PORT` | WeKnora DocReader | 50051 | Private gRPC port the app connects to. |
| `DOCREADER_GRPC_MAX_WORKERS` | WeKnora DocReader | 2 | Concurrent parse requests; raise with memory. |
| `DOCREADER_GRPC_MAX_FILE_SIZE_MB` | WeKnora DocReader | 50 | Largest gRPC upload, in MB. |
| `TZ` | WeKnora App | UTC | Container time zone. |
| `PORT` | WeKnora App | 8080 | Private API port used by Railway health checks. |
| `DB_HOST` | WeKnora App | - | Private ParadeDB host. |
| `DB_NAME` | WeKnora App | weknora | Database name. |
| `DB_PORT` | WeKnora App | 5432 | ParadeDB port. |
| `DB_USER` | WeKnora App | (secret) | Database user. |
| `GIN_MODE` | WeKnora App | release | Release mode disables debug routes. |
| `DB_DRIVER` | WeKnora App | postgres | Use PostgreSQL for metadata. |
| `LOG_LEVEL` | WeKnora App | info | Application log level. |
| `JWT_SECRET` | WeKnora App | (secret) | Generated key that signs login sessions. |
| `REDIS_ADDR` | WeKnora App | - | Private Redis address for the task queue. |
| `DB_PASSWORD` | WeKnora App | (secret) | Referenced database password. |
| `AUTO_MIGRATE` | WeKnora App | true | Apply database migrations at startup. |
| `STORAGE_TYPE` | WeKnora App | local | Store uploaded files on the app volume. |
| `DOCREADER_ADDR` | WeKnora App | - | Private DocReader gRPC address. |
| `REDIS_PASSWORD` | WeKnora App | (secret) | Referenced Redis password. |
| `SYSTEM_AES_KEY` | WeKnora App | - | Generated 32-character key that encrypts stored model API keys. Keep it stable. |
| `GRPC_AUTH_TOKEN` | WeKnora App | (secret) | Referenced DocReader token. |
| `OLLAMA_OPTIONAL` | WeKnora App | true | Start without a local Ollama runtime. |
| `RETRIEVE_DRIVER` | WeKnora App | postgres | Use ParadeDB vectors and BM25 for retrieval. |
| `MAX_FILE_SIZE_MB` | WeKnora App | 50 | Largest upload the app accepts, in MB. |
| `FRONTEND_BASE_URL` | WeKnora App | - | Public origin used in invitation links. |
| `SYSTEM_SIGNING_KEY` | WeKnora App | - | Generated key that signs file and embed links. |
| `DOCREADER_TRANSPORT` | WeKnora App | grpc | Connect to DocReader over gRPC. |
| `WEKNORA_ADMIN_EMAIL` | WeKnora App | admin@example.com | Email of the administrator created on first boot. |
| `DISABLE_REGISTRATION` | WeKnora App | true | Keep public sign-up closed; invite users from the admin account. |
| `LOCAL_STORAGE_BASE_DIR` | WeKnora App | /data/files | Mounted directory for uploaded files. |
| `WEKNORA_ADMIN_PASSWORD` | WeKnora App | (secret) | Generated first-boot administrator password (32 characters; the fixed prefix guarantees the letter and digit WeKnora requires). Change it after signing in. |
| `WEKNORA_SANDBOX_DOCKER_ENABLED` | WeKnora App | false | Railway has no Docker socket; keep the Docker sandbox off. |

## Configuration

- **Start command:** `/bin/sh -ec 'exec redis-server --requirepass "$REDIS_PASSWORD" --appendonly yes --dir /data --maxmemory-policy noeviction'`
- **Volume:** `/data`
- **Start command:** `/bin/sh -ec "printf %s 'IyEvYmluL3NoCiMgV2VLbm9yYSBmcm9udGVuZCBzdGFydCB3cmFwcGVyIGZvciBSYWlsd2F5LgojCiMgVXBzdHJlYW0ncyBuZ2lueCB0ZW1wbGF0ZSBwcm94aWVzIHRvICR7QVBQX0hPU1R9OiR7QVBQX1BPUlR9LCB3aGljaCBuZ2lueAojIHJlc29sdmVzIG9uY2UgYXQgc3RhcnR1cC4gUmFpbHdheSBwcml2YXRlIGFkZHJlc3NlcyBjaGFuZ2Ugd2hlbiB0aGUgYXBwIGlzCiMgcmVkZXBsb3llZCwgc28gdGhpcyB3cmFwcGVyIHJvdXRlcyBldmVyeSBwcm94eSB0aHJvdWdoIGFuIHVwc3RyZWFtIGJsb2NrIHRoYXQKIyByZS1yZXNvbHZlcyB0aGUgcHJpdmF0ZSBob3N0bmFtZSB3aXRoIHRoZSBjb250YWluZXIncyBETlMgc2VydmVyLCB0aGVuIGhhbmRzCiMgb3ZlciB0byB0aGUgdW5jaGFuZ2VkIHVwc3RyZWFtIGVudHJ5cG9pbnQuCnNldCAtZXUKCjogIiR7QVBQX0hPU1Q6P1NldCBBUFBfSE9TVH0iCjogIiR7QVBQX1BPUlQ6P1NldCBBUFBfUE9SVH0iCgpyZXNvbHZlcj0iJChhd2sgJy9ebmFtZXNlcnZlci8geyBwcmludCAkMjsgZXhpdCB9JyAvZXRjL3Jlc29sdi5jb25mKSIKWyAtbiAiJHtyZXNvbHZlcn0iIF0gfHwgeyBlY2hvICJmcm9udGVuZC1zdGFydDogbm8gRE5TIHNlcnZlciBpbiAvZXRjL3Jlc29sdi5jb25mIiA+JjI7IGV4aXQgMTsgfQpjYXNlICIke3Jlc29sdmVyfSIgaW4KICAqOiopIHJlc29sdmVyPSJbJHtyZXNvbHZlcn1dIiA7Owplc2FjCgpjYXQgPi9ldGMvbmdpbngvY29uZi5kLzAwLXJhaWx3YXktdXBzdHJlYW0uY29uZiA8PEVPRgpyZXNvbHZlciAke3Jlc29sdmVyfSB2YWxpZD0xMHMgaXB2Nj1vbjsKdXBzdHJlYW0gd2Vrbm9yYV9hcHAgewogICAgem9uZSB3ZWtub3JhX2FwcCA2NGs7CiAgICBzZXJ2ZXIgJHtBUFBfSE9TVH06JHtBUFBfUE9SVH0gcmVzb2x2ZTsKfQpFT0YKCiMgS2VlcCB0aGUgaW1hZ2UncyB0ZW1wbGF0ZSBhcyBhIHByaXN0aW5lIGNvcHkgc28gYSByZXN0YXJ0IG9mIHRoZSBzYW1lCiMgY29udGFpbmVyIHJlZ2VuZXJhdGVzIHRoZSByZXdyaXRlIGluc3RlYWQgb2Ygc2VlaW5nIGFuIGFscmVhZHktZWRpdGVkIGZpbGUuCnRlbXBsYXRlPS9ldGMvbmdpbngvdGVtcGxhdGVzL2RlZmF1bHQuY29uZi50ZW1wbGF0ZQpwcmlzdGluZT0vZXRjL25naW54L3RlbXBsYXRlcy9kZWZhdWx0LmNvbmYudGVtcGxhdGUudXBzdHJlYW0KWyAtZiAiJHtwcmlzdGluZX0iIF0gfHwgY3AgIiR7dGVtcGxhdGV9IiAiJHtwcmlzdGluZX0iCmdyZXAgLXEgJyR7QVBQX1NDSEVNRX06Ly8ke0FQUF9IT1NUfToke0FQUF9QT1JUfScgIiR7cHJpc3RpbmV9IiB8fCB7CiAgZWNobyAiZnJvbnRlbmQtc3RhcnQ6IHVwc3RyZWFtIG5naW54IHRlbXBsYXRlIGNoYW5nZWQ7IHJlZnVzaW5nIHRvIHN0YXJ0IiA+JjIKICBleGl0IDEKfQpzZWQgJ3N8JHtBUFBfU0NIRU1FfTovLyR7QVBQX0hPU1R9OiR7QVBQX1BPUlR9fGh0dHA6Ly93ZWtub3JhX2FwcHxnJyAiJHtwcmlzdGluZX0iID4iJHt0ZW1wbGF0ZX0iCgpleGVjIC9kb2NrZXItZW50cnlwb2ludC5zaAo=' | base64 -d >/tmp/frontend-start.sh; exec /bin/sh /tmp/frontend-start.sh"`
- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `/bin/bash -ec "printf %s 'IyEvYmluL2Jhc2gKIyBXZUtub3JhIGFwcCBzdGFydCB3cmFwcGVyIGZvciBSYWlsd2F5LgojCiMgQSBSYWlsd2F5IHN0YXJ0IGNvbW1hbmQgYnlwYXNzZXMgdGhlIGltYWdlIGVudHJ5cG9pbnQsIHNvIHdoZW4gc3RhcnRlZCBhcwojIHJvb3QgdGhpcyBzY3JpcHQgcmUtZXhlY3V0ZXMgaXRzZWxmIHRocm91Z2ggdXBzdHJlYW0ncyBlbnRyeXBvaW50LCB3aGljaAojIGZpeGVzIG93bmVyc2hpcCBvZiB0aGUgL2RhdGEvZmlsZXMgdm9sdW1lIGFuZCBkcm9wcyB0byBhcHB1c2VyLgojCiMgT24gZmlyc3QgYm9vdCAobm8gbWFya2VyIG9uIHRoZSBmaWxlcyB2b2x1bWUpIGl0IGNyZWF0ZXMgdGhlIGluaXRpYWwgYWNjb3VudAojIGZyb20gV0VLTk9SQV9BRE1JTl9FTUFJTCAvIFdFS05PUkFfQURNSU5fUEFTU1dPUkQgdGhyb3VnaCBhIFdlS25vcmEgaW5zdGFuY2UKIyB0aGF0IGxpc3RlbnMgb25seSBvbiAxMjcuMC4wLjE6MTgwODAsIHNvIHNlbGYtc2VydmljZSByZWdpc3RyYXRpb24gaXMgbmV2ZXIKIyByZWFjaGFibGUgZnJvbSB0aGUgcHJpdmF0ZSBuZXR3b3JrIG9yIHRoZSBwdWJsaWMgZnJvbnRlbmQuIFRoZSByZWFsIHNlcnZlcgojIHRoZW4gc3RhcnRzIHdpdGggcmVnaXN0cmF0aW9uIGNsb3NlZCBhbmQgcHJvbW90ZXMgdGhhdCBhY2NvdW50IHRvIHN5c3RlbQojIGFkbWluaXN0cmF0b3IgdGhyb3VnaCB1cHN0cmVhbSdzIFdFS05PUkFfQk9PVFNUUkFQX1NZU1RFTV9BRE1JTl9FTUFJTCBob29rLgpzZXQgLWV1byBwaXBlZmFpbApjZCAvYXBwCgppZiBbICIkKGlkIC11KSIgPSAwIF07IHRoZW4KICBleGVjIC9hcHAvc2NyaXB0cy9kb2NrZXItZW50cnlwb2ludC5zaCAvYmluL2Jhc2ggIiQwIiAiJEAiCmZpCgo6ICIke1dFS05PUkFfQURNSU5fRU1BSUw6P1NldCBXRUtOT1JBX0FETUlOX0VNQUlMfSIKOiAiJHtXRUtOT1JBX0FETUlOX1BBU1NXT1JEOj9TZXQgV0VLTk9SQV9BRE1JTl9QQVNTV09SRH0iCiMgV2VLbm9yYSBhY2NlcHRzIDgtMzIgVW5pY29kZSBjaGFyYWN0ZXJzIHdpdGggYW4gQVNDSUkgbGV0dGVyIGFuZCBhbiBBU0NJSQojIGRpZ2l0LCBhbmQgYmNyeXB0IHJlamVjdHMgbW9yZSB0aGFuIDcyIGJ5dGVzOyB0aGlzIHRlbXBsYXRlIGFsc28gcmVxdWlyZXMgMTIKIyBjaGFyYWN0ZXJzLiBDaGVja2VkIGluIFB5dGhvbiBvbiB0aGUgcmF3IFVURi04IGJ5dGVzIHNvIHRoZSByZXN1bHQgZG9lcyBub3QKIyBkZXBlbmQgb24gdGhlIGNvbnRhaW5lciBsb2NhbGUgKEJhc2ggY291bnRzIGJ5dGVzIHVuZGVyIHRoZSBpbWFnZSdzIFBPU0lYCiMgbG9jYWxlKS4gQSByZWplY3RlZCBwYXNzd29yZCB3b3VsZCBvdGhlcndpc2UgZmFpbCB0aGUgYm9vdHN0cmFwIGJlbG93LgppZiAhIHB5dGhvbjMgLUkgLWMgJwppbXBvcnQgb3MsIHN5cwpyYXcgPSBvcy5lbnZpcm9uYltiIldFS05PUkFfQURNSU5fUEFTU1dPUkQiXQp0cnk6CiAgICB0ZXh0ID0gcmF3LmRlY29kZSgidXRmLTgiKQpleGNlcHQgVW5pY29kZURlY29kZUVycm9yOgogICAgc3lzLmV4aXQoMSkKb2sgPSAoMTIgPD0gbGVuKHRleHQpIDw9IDMyIGFuZCBsZW4ocmF3KSA8PSA3MgogICAgICBhbmQgYW55KCJhIiA8PSBjIDw9ICJ6IiBvciAiQSIgPD0gYyA8PSAiWiIgZm9yIGMgaW4gdGV4dCkKICAgICAgYW5kIGFueSgiMCIgPD0gYyA8PSAiOSIgZm9yIGMgaW4gdGV4dCkpCnN5cy5leGl0KDAgaWYgb2sgZWxzZSAxKSc7IHRoZW4KICBlY2hvICJyYWlsd2F5LXN0YXJ0OiBXRUtOT1JBX0FETUlOX1BBU1NXT1JEIG11c3QgYmUgdmFsaWQgVVRGLTggd2l0aCAxMi0zMiBjaGFyYWN0ZXJzIChhdCBtb3N0IDcyIGJ5dGVzKSwgaW5jbHVkaW5nIGFuIEFTQ0lJIGxldHRlciBhbmQgYW4gQVNDSUkgZGlnaXQiID4mMgogIGV4aXQgNjQKZmkKCmFkbWluX2VtYWlsPSIke1dFS05PUkFfQURNSU5fRU1BSUx9IgphZG1pbl9wYXNzd29yZD0iJHtXRUtOT1JBX0FETUlOX1BBU1NXT1JEfSIKdW5zZXQgV0VLTk9SQV9BRE1JTl9QQVNTV09SRAptYXJrZXI9IiR7TE9DQUxfU1RPUkFHRV9CQVNFX0RJUjotL2RhdGEvZmlsZXN9Ly5yYWlsd2F5LWFkbWluLWJvb3RzdHJhcHBlZCIKCmF1dGhfYm9keSgpIHsKICBBRE1JTl9FTUFJTD0iJHthZG1pbl9lbWFpbH0iIEFETUlOX1BBU1NXT1JEPSIke2FkbWluX3Bhc3N3b3JkfSIgcHl0aG9uMyAtYyAnCmltcG9ydCBqc29uLCBvcywgc3lzCmJvZHkgPSB7ImVtYWlsIjogb3MuZW52aXJvblsiQURNSU5fRU1BSUwiXSwgInBhc3N3b3JkIjogb3MuZW52aXJvblsiQURNSU5fUEFTU1dPUkQiXX0KaWYgc3lzLmFyZ3ZbMV0gPT0gInJlZ2lzdGVyIjoKICAgIGJvZHlbInVzZXJuYW1lIl0gPSBvcy5lbnZpcm9uLmdldCgiV0VLTk9SQV9BRE1JTl9VU0VSTkFNRSIpIG9yICJhZG1pbiIKcHJpbnQoanNvbi5kdW1wcyhib2R5KSknICIkMSIKfQoKaWYgWyAhIC1mICIke21hcmtlcn0iIF07IHRoZW4KICBlY2hvICJyYWlsd2F5LXN0YXJ0OiBjcmVhdGluZyB0aGUgaW5pdGlhbCBhZG1pbmlzdHJhdG9yIG9uIGEgbG9vcGJhY2stb25seSBsaXN0ZW5lciIKICBTRVJWRVJfSE9TVD0xMjcuMC4wLjEgU0VSVkVSX1BPUlQ9MTgwODAgRElTQUJMRV9SRUdJU1RSQVRJT049ZmFsc2UgLi9XZUtub3JhICYKICBib290c3RyYXBfcGlkPSQhCiAgcmVhZHk9MAogIGZvciBfIGluICQoc2VxIDEgMzAwKTsgZG8KICAgIGlmIGN1cmwgLWZzUyAtbyAvZGV2L251bGwgaHR0cDovLzEyNy4wLjAuMToxODA4MC9oZWFsdGggMj4vZGV2L251bGw7IHRoZW4gcmVhZHk9MTsgYnJlYWs7IGZpCiAgICBpZiAhIGtpbGwgLTAgIiR7Ym9vdHN0cmFwX3BpZH0iIDI+L2Rldi9udWxsOyB0aGVuIGJyZWFrOyBmaQogICAgc2xlZXAgMgogIGRvbmUKICBpZiBbICIke3JlYWR5fSIgIT0gMSBdOyB0aGVuCiAgICBlY2hvICJyYWlsd2F5LXN0YXJ0OiBib290c3RyYXAgbGlzdGVuZXIgZGlkIG5vdCBiZWNvbWUgaGVhbHRoeSIgPiYyCiAgICBraWxsICIke2Jvb3RzdHJhcF9waWR9IiAyPi9kZXYvbnVsbCB8fCB0cnVlCiAgICB3YWl0ICIke2Jvb3RzdHJhcF9waWR9IiAyPi9kZXYvbnVsbCB8fCB0cnVlCiAgICBleGl0IDEKICBmaQoKICBzdGF0dXM9IiQoYXV0aF9ib2R5IGxvZ2luIHwgY3VybCAtcyAtbyAvZGV2L251bGwgLXcgJyV7aHR0cF9jb2RlfScgLUggJ0NvbnRlbnQtVHlwZTogYXBwbGljYXRpb24vanNvbicgLS1kYXRhLWJpbmFyeSBALSBodHRwOi8vMTI3LjAuMC4xOjE4MDgwL2FwaS92MS9hdXRoL2xvZ2luIHx8IHRydWUpIgogIGlmIFsgIiR7c3RhdHVzfSIgPSAyMDAgXTsgdGhlbgogICAgZWNobyAicmFpbHdheS1zdGFydDogdGhlIGFkbWluaXN0cmF0b3IgYWNjb3VudCBhbHJlYWR5IGV4aXN0cyIKICAgIGNyZWF0ZWQ9MQogIGVsc2UKICAgIHN0YXR1cz0iJChhdXRoX2JvZHkgcmVnaXN0ZXIgfCBjdXJsIC1zIC1vIC9kZXYvbnVsbCAtdyAnJXtodHRwX2NvZGV9JyAtSCAnQ29udGVudC1UeXBlOiBhcHBsaWNhdGlvbi9qc29uJyAtLWRhdGEtYmluYXJ5IEAtIGh0dHA6Ly8xMjcuMC4wLjE6MTgwODAvYXBpL3YxL2F1dGgvcmVnaXN0ZXIgfHwgdHJ1ZSkiCiAgICBpZiBbICIke3N0YXR1c30iID0gMjAwIF0gfHwgWyAiJHtzdGF0dXN9IiA9IDIwMSBdOyB0aGVuCiAgICAgIGVjaG8gInJhaWx3YXktc3RhcnQ6IGNyZWF0ZWQgdGhlIGFkbWluaXN0cmF0b3IgYWNjb3VudCIKICAgICAgY3JlYXRlZD0xCiAgICBlbHNlCiAgICAgIGNyZWF0ZWQ9MAogICAgZmkKICBmaQoKICBraWxsICIke2Jvb3RzdHJhcF9waWR9IiAyPi9kZXYvbnVsbCB8fCB0cnVlCiAgd2FpdCAiJHtib290c3RyYXBfcGlkfSIgMj4vZGV2L251bGwgfHwgdHJ1ZQogIGlmIFsgIiR7Y3JlYXRlZH0iICE9IDEgXTsgdGhlbgogICAgIyBGYWlsIHRoZSBkZXBsb3ltZW50IHJhdGhlciB0aGFuIHNlcnZlIGEgY2xvc2VkIGluc3RhbmNlIG5vYm9keSBjYW4gc2lnbiBpbiB0by4KICAgIGVjaG8gInJhaWx3YXktc3RhcnQ6IGNvdWxkIG5vdCBjcmVhdGUgb3Igc2lnbiBpbiB0aGUgYWRtaW5pc3RyYXRvciAke2FkbWluX2VtYWlsfSAoSFRUUCAke3N0YXR1c30pOyBjaGVjayBXRUtOT1JBX0FETUlOX0VNQUlMIGFuZCBXRUtOT1JBX0FETUlOX1BBU1NXT1JEIiA+JjIKICAgIGV4aXQgMQogIGZpCiAgdG91Y2ggIiR7bWFya2VyfSIKZmkKCnVuc2V0IGFkbWluX3Bhc3N3b3JkCmV4cG9ydCBESVNBQkxFX1JFR0lTVFJBVElPTj10cnVlCmV4cG9ydCBXRUtOT1JBX0JPT1RTVFJBUF9TWVNURU1fQURNSU5fRU1BSUw9IiR7YWRtaW5fZW1haWx9IgpleGVjIC4vV2VLbm9yYQo=' | base64 -d >/tmp/weknora-start.sh; exec /bin/bash /tmp/weknora-start.sh"`
- **Healthcheck:** `/health`
- **Volume:** `/data/files`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/weknora-rag-platform)
