# Deploy Actual Budget on Railway

Local-first personal finance and envelope budgeting app

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/actual-budget-2)

## About

[Actual Budget](https://github.com/actualbudget/actual) is a local-first personal finance app based on envelope budgeting, with sync across devices, reports, rules and optional bank sync.

This template runs the official `actualbudget/actual-server:latest` image with a persistent volume at `/data` that holds the server account and synced budget files. On first visit set a server password (this protects your instance; do it right away), then create or import a budget. Your budget data syncs between browsers and devices through this server.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Actual Budget | `actualbudget/actual-server:latest` | Web service |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/actual-budget-2)
