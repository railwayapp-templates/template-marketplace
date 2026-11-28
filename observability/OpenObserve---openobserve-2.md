# Deploy OpenObserve on Railway

Logs, metrics and traces platform, a lightweight Elasticsearch alternative

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/openobserve-2)

## About

[OpenObserve](https://github.com/openobserve/openobserve) is an observability platform for logs, metrics and traces with SQL search, dashboards and alerts, built to cut storage cost versus Elasticsearch.

This template runs the official `public.ecr.aws/zinclabs/openobserve:latest` image on port 5080 with a volume at `/data` for local storage. The root user is `root@example.com`; its password is the generated (24 characters) `ZO_ROOT_USER_PASSWORD` variable (see the service Variables tab). Open the URL and sign in with those credentials, then change the account or add users in the UI. Send data to `/api//...` endpoints with basic auth using the same credentials.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| OpenObserve | `public.ecr.aws/zinclabs/openobserve:latest` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `ZO_ROOT_USER_PASSWORD` | (secret) |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Observability

[View on Railway →](https://railway.com/deploy/openobserve-2)
