# Deploy Market Screener MCP Server on Railway

Remote MCP server for market screeners and technical analysis

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-market-screener-mcp-server)

## About

This template deploys an independent community packaging of the MIT-licensed tradingview-mcp v0.8.0 server as a private remote MCP endpoint on Railway.

When you deploy this template, the MCP server runs as a single service in your own Railway project, and the data it handles stays with you.

This is independent community packaging of atilaahmettaner/tradingview-mcp v0.8.0. It is not affiliated with or endorsed by TradingView Inc. TradingView is a trademark of its owner and is used here only to describe the public screener endpoints the tools read.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| tradingview-mcp | `ghcr.io/onepush-dev/tradingview-mcp:0.8.0` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `MCP_AUTH_TOKEN` | (secret) | Bearer token MCP clients must send; empty makes the endpoint public |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/deploy-market-screener-mcp-server)
