# Deploy GitHub MCP Server on Railway

Official GitHub MCP server over HTTP; clients bring their own token

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/github-mcp-server)

## About

[GitHub MCP Server](https://github.com/github/github-mcp-server) is GitHub's official Model Context Protocol server. It lets AI assistants and agents read repositories, issues and pull requests, search code and manage workflows through GitHub's API.

This template runs the official `ghcr.io/github/github-mcp-server` image in its streamable HTTP mode (`github-mcp-server http`) on port 8082. The server stores nothing and holds no GitHub credentials: every client sends its own GitHub token in the `Authorization: Bearer ` header, so it is never an open door to your account. Point an MCP client at `https:///` (also `/readonly` for read-only tools and `/x/` to expose a single toolset). The root URL has no web page; `/.well-known/oauth-protected-resource` returns metadata and is used as the health check.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| GitHub MCP Server | `ghcr.io/github/github-mcp-server:latest` | Web service |

## Configuration

- **Start command:** `/server/github-mcp-server http --port 8082`
- **Networking:** Public domain with automatic HTTPS

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/github-mcp-server)
