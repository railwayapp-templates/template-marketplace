# Deploy CPA Manager Plus + CLIProxyAPI on Railway

CLIProxyAPI with CPA Manager Plus panel: usage, cost, quota, accounts

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-cpa-manager-plus-with-cliproxyapi)

## About

This template deploys CLIProxyAPI together with the CPA Manager Plus panel, pre-wired so you can sign in and see usage, cost, quota, failures and account health right away.

CPA Manager Plus is an MIT-licensed, self-hosted management panel for CLIProxyAPI, and this template runs it on your own Railway project so the request history, usage data and account state live in volumes you control.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| CLIProxyAPI | `ghcr.io/onepush-dev/cpa-cliproxyapi:8.0.51` | Web service |
| CPA Manager Plus | `ghcr.io/onepush-dev/cpa-manager-plus:1.14.10` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `CPA_API_KEY` | CLIProxyAPI | (secret) | Generated client API key for the proxy endpoints; seeds config.yaml on first boot |
| `MANAGEMENT_PASSWORD` | CLIProxyAPI | (secret) | Generated CPA management key; unlocks the management API and is shared with CPA Manager Plus |
| `CPA_UPSTREAM_URL` | CPA Manager Plus | - | Private URL of the CLIProxyAPI service that the panel manages and monitors |
| `CPA_MANAGEMENT_KEY` | CPA Manager Plus | - | CLIProxyAPI management key, referenced so the panel connects on first start |
| `CPA_MANAGER_ADMIN_KEY` | CPA Manager Plus | - | Generated admin key to sign in to the CPA Manager Plus panel |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/data`
- **Healthcheck:** `/health`
- **Volume:** `/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/deploy-cpa-manager-plus-with-cliproxyapi)
