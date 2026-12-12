# Deploy Graphify | Team MCP Server with Auto-Updated Code Knowledge Graph on Railway

Shared code knowledge graph MCP for Claude Code, Cursor and Codex

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/graphify-or-team-mcp-server-with-auto-up)

## About

Graphify turns a codebase into a queryable knowledge graph that AI coding assistants can navigate. This template runs it as one shared MCP server: it maps your Git repository, keeps the map up to date with every new commit, and lets your whole team connect Claude Code, Cursor or Codex to a single URL protected by an API key.

The template deploys one service and a volume. On start it clones your repository (public, or private with a read-only token), builds the graph with Graphify's code-only mode, which parses the code locally with tree-sitter and needs no LLM API key, and serves it over MCP Streamable HTTP on /mcp. Every request must carry the generated API key. Every hour (configurable) it pulls the repository and rebuilds the graph when the commit changed; the server reloads the new graph on the next request, so connected assistants never lose their session. The last good graph stays on the volume, so restarts are instant even if the repository is briefly unreachable.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| graphify-railway | [jean82290/graphify-railway](https://github.com/jean82290/graphify-railway) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8080 | Port the MCP server listens on. Matches the public domain port. |
| `REPO_URL` | - | HTTPS URL of the Git repository to map, e.g. https://github.com/your-org/your-repo |
| `GIT_TOKEN` | (secret) | Private repos only: read-only token (GitHub fine-grained, Contents: Read). Never stored or logged. |
| `REPO_BRANCH` | - | Branch to map. Leave empty for the repository's default branch. |
| `REFRESH_MINUTES` | 60 | How often to pull new commits and rebuild the graph, in minutes. 0 disables. |
| `GRAPHIFY_API_KEY` | (secret) | Key every MCP client must send (Authorization: Bearer). Generated automatically, keep it secret. |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML · **Languages:** Python, Dockerfile

[View on Railway →](https://railway.com/deploy/graphify-or-team-mcp-server-with-auto-up)
