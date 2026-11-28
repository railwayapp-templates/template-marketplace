# Deploy Python Autoscaling Cost Guide on Railway

Deploy and Host a Python API and bounded horizontal autoscaler on Railway

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/python-autoscaling-cost-guide)

## About

Deploy a stateless Python application and a separate controller that can scale the application's replicas through Railway's Public API.

The template creates two services from the same public repository. The API has a public demonstration page and health endpoint. The autoscaler has a private status endpoint and starts in observe/dry-run mode. Shared measurement authentication and service references are configured by the template.

After deployment, create an environment-scoped Railway project token and add it to the autoscaler as `RAILWAY_API_TOKEN`. Enable scaling only after checking the target and policy. No account token, database, or volume is required.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| autoscaler | [WillRaphaelson/railway-python-autoscaler](https://github.com/WillRaphaelson/railway-python-autoscaler) | Worker |
| api | [WillRaphaelson/railway-python-autoscaler](https://github.com/WillRaphaelson/railway-python-autoscaler) | Web service |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `PORT` | autoscaler | 8080 |
| `DRY_RUN` | autoscaler | true |
| `MAX_REPLICAS` | autoscaler | 3 |
| `MIN_REPLICAS` | autoscaler | 1 |
| `POLL_SECONDS` | autoscaler | 5 |
| `METRICS_TOKEN` | autoscaler | (secret) |
| `SCALING_ENABLED` | autoscaler | false |
| `TARGET_INFLIGHT` | autoscaler | 4 |
| `COOLDOWN_SECONDS` | autoscaler | 30 |
| `SCALE_UP_WINDOW_SECONDS` | autoscaler | 10 |
| `SCALE_DOWN_WINDOW_SECONDS` | autoscaler | 60 |
| `PORT` | api | 8080 |
| `METRICS_TOKEN` | api | (secret) |

## Configuration

- **Start command:** `python autoscaler.py`
- **Healthcheck:** `/health`
- **Start command:** `python api.py`
- **Networking:** Public domain with automatic HTTPS

**Category:** Automation · **Languages:** Python, HTML, TypeScript, Dockerfile

[View on Railway →](https://railway.com/deploy/python-autoscaling-cost-guide)
