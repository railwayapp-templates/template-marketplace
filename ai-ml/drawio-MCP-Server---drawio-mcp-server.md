# Deploy draw.io MCP Server on Railway

Stateless draw.io MCP server that lets AI assistants create diagrams

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/drawio-mcp-server)

## About

[drawio-mcp](https://github.com/jgraph/drawio-mcp) is the MCP App server for draw.io: AI assistants call it to create flowcharts, sequence diagrams and other diagrams from XML or Mermaid.

This template runs the official `jgraph/drawio-mcp:latest` image on port 8080. The MCP endpoint is `https:///mcp` (add it as a remote MCP server in your assistant) and `/health` answers 200. The server is stateless and has no volume. It has no authentication of its own, so only share the URL with people you trust.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| draw.io MCP | `jgraph/drawio-mcp:latest` | Web service |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/drawio-mcp-server)
