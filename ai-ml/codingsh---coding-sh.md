# Deploy coding.sh on Railway

Self-hosted observability and evals for Claude Code, Codex and AI agents

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/coding-sh)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/new/template/coding-sh?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=coding-sh)

[coding.sh](https://github.com/jackulau/coding.sh) is open-source observability and evals for AI coding agents: Claude Code, Codex, OpenCode, Cursor, Gemini CLI and others, plus your own apps that call OpenAI, Anthropic or any OpenTelemetry-instrumented model. Every session lands in one viewer with its prompts, tool calls, tokens, cost, duration and test results, and the same server keeps datasets and experiment runs. This template runs `coding.sh serve` 0.1.8 on Railway, the shared team server, with Postgres and keys generated for you.

This is a community template, not made or supported by the coding.sh author.

Deploy and wait for the green check. The **coding.sh** service has two generated keys in its Variables:

- `CODING_SH_READ_KEY` (`csh_rk_…`) opens the viewer. Open the service's Railway domain and paste it into the form, or open `https://‹your-domain›/?t=‹read key›` once; a cookie keeps you signed in until the browser closes.
- `CODING_SH_INGEST_KEY` (`csh_ik_…`) sends sessions. On each developer's machine, install the CLI (`curl -fsSL https://coding.sh/install | sh`) and run `coding.sh init --remote https://‹your-domain› --key ‹ingest key›`. It sets up the agents it finds and sends each new session to the server at the end of every agent turn.

An ingest key can't read and a read key can't send. Without a key the viewer, `/api` and `/metrics` answer with a sign-in form or 401, and ingest answers 401.

**What gets sent:** by default `init --remote` sends metadata only (agent, model, tools, tokens, cost, duration), so sessions show as *Untitled session*. With `--remote-mode full` it also sends prompts, replies, code and tool output, after redacting secrets on the developer's machine. Decide that as a team. `CODING_SH_CAPTURE_MODE=metadata` on the server drops content for everyone.

**Apps in production:** point the Node or Python SDK, or any OpenTelemetry exporter, at the same server: `CODING_SH_URL=https://‹your-domain›` and `CODING_SH_INGEST_KEY=‹ingest key›`, or `OTEL_EXPORTER_OTLP_ENDPOINT=https://‹your-domain›` with the header `Authorization=Bearer ‹ingest key›`.

**More keys:** to give each person or app their own key (and project), set `CODING_SH_INGEST_KEYS` to a list such as `alice:csh_ik_…,bob:csh_ik_…`; it replaces `CODING_SH_INGEST_KEY`. `CODING_SH_READ_KEYS` (`*:csh_rk_…` or `alice:csh_rk_…`) does the same for readers, and `CODING_SH_BASIC_AUTH=user:password` adds one shared browser login. Make keys with `coding.sh serve keygen`. Changing a key signs out whoever holds the old one.

**Your data:** sessions, large payloads and eval data all live in the Postgres service on its volume, so redeploys keep them, and new versions migrate the schema on start. `CODING_SH_RETENTION_DAYS` deletes sessions older than that many days.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `postgres:17.12-alpine` | Database |
| coding.sh | [two-workspaces/coding-sh](https://github.com/two-workspaces/coding-sh) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | coding | Database name |
| `POSTGRES_USER` | Postgres | (secret) | Database user |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Generated database password |
| `PORT` | coding.sh | 4318 | Port serve listens on; the Railway domain points here. Leave it at 4318. |
| `CODING_SH_READ_KEY` | coding.sh | - | Generated read key. Paste it on the viewer's sign-in form (or open https://<domain>/?t=<this key>). It opens the viewer, the API and /metrics. |
| `CODING_SH_STORE_URL` | coding.sh | - | Postgres over the private network. Sessions, blobs and eval data all live there. Leave as is. |
| `CODING_SH_INGEST_KEY` | coding.sh | - | Generated ingest key. Give it to each machine or app that sends sessions: coding.sh init --remote https://<domain> --key <this key>. It can send, not read. |
| `CODING_SH_TRUST_PROXY` | coding.sh | 1 | Railway's edge terminates HTTPS; this makes serve send HSTS and a Secure sign-in cookie. Leave it on. |
| `CODING_SH_RETENTION_DAYS` | coding.sh | - | Optional: delete sessions older than this many days, checked hourly. Empty keeps everything. |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS

**Category:** AI/ML · **Languages:** JavaScript, Dockerfile

[View on Railway →](https://railway.com/deploy/coding-sh)
