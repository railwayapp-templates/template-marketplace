# Deploy cron-worker-primitives on Railway

Deploy and Host simple Python cron jobs and background workers with Railway

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/cron-worker-primitives)

## About

Deploy two small Python scripts: a daily URL check and a persistent polling worker. Both use Python's standard library and log their results.

The cron-check service runs `python check_once.py` daily at 09:00 UTC, then exits. The worker-check service runs `python worker.py`, checking immediately and waiting 60 seconds after each attempt. Neither needs a public domain, database, or queue.

Each service has TARGET_URL, defaulting to https://example.com. Set it to a public HTTP(S) endpoint without credentials. A final HTTP 2xx response counts as success. Requests use a ten-second blocking-operation timeout. The worker records failed checks and continues; it stops cleanly on SIGTERM/SIGINT.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| worker-check | [WillRaphaelson/railway-cron-worker-examples](https://github.com/WillRaphaelson/railway-cron-worker-examples) | Worker |
| cron-check | [WillRaphaelson/railway-cron-worker-examples](https://github.com/WillRaphaelson/railway-cron-worker-examples) | Worker |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `TARGET_URL` | worker-check | https://example.com | Public HTTP(S) URL to check; defaults to example.com. |
| `TARGET_URL` | cron-check | https://example.com | Public HTTP(S) URL to check; defaults to example.com. |

## Configuration

- **Start command:** `python worker.py`
- **Start command:** `python check_once.py`

**Category:** Automation · **Languages:** Python, TypeScript, Dockerfile

[View on Railway →](https://railway.com/deploy/cron-worker-primitives)
