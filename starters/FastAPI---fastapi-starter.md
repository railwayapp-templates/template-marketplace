# Deploy FastAPI on Railway

FastAPI starter in Python: Uvicorn, /docs, health check, tests, JSON logs

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/fastapi-starter)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/new/template/fastapi-starter?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=fastapi-starter)

A current [FastAPI](https://fastapi.tiangolo.com) starter for Python APIs, live on its own Railway domain a minute after you click deploy. It runs on Uvicorn and comes with interactive docs at `/docs`, a `/health` route Railway checks before every switch-over, an example CRUD router with Pydantic models, settings from variables, JSON logs and a pytest suite. Eject it and the repo is yours.

FastAPI is a Python web framework for building APIs with type hints: request bodies, query parameters and responses are validated by Pydantic, and the OpenAPI schema and docs pages are generated from your code.

- One small service, no database, no required variables: it boots on the 0.5 GB plan with room to spare.
- Railway builds it from the `Dockerfile` (Python 3.13 slim), runs it as a non-root user, and only routes traffic to a new deploy once `/health` answers.
- A typo in a variable (`LOG_LEVEL=loud`, `WEB_CONCURRENCY=two`) logs a warning and falls back to the default instead of crashing the deploy.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| fastapi | [two-workspaces/fastapi](https://github.com/two-workspaces/fastapi) (root: /) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8000 | Port the app listens on. The public domain points here. |
| `APP_NAME` | FastAPI | Title shown in /docs and in the / response. |
| `LOG_LEVEL` | INFO | DEBUG, INFO, WARNING, ERROR or CRITICAL. Logs are JSON, so Railway can filter on their fields. |
| `CORS_ORIGINS` | - | Optional. Comma-separated origins allowed to call the API from a browser (e.g. https://app.example.com), or * for any. Empty = no CORS headers. |
| `DOCS_ENABLED` | true | Serve the interactive docs at /docs and /redoc. Set to false to hide them in production. |
| `WEB_CONCURRENCY` | 1 | Uvicorn worker processes. 1 fits the 0.5 GB plan; raise it on bigger plans. |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS

**Category:** Starters · **Languages:** Python, Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/fastapi-starter)
