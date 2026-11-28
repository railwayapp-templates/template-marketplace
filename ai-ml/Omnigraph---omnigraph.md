# Deploy Omnigraph on Railway

Graph database for agents: branches, typed schemas, hybrid search

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/omnigraph)

## About

[Omnigraph](https://github.com/ModernRelay/omnigraph) is a graph database for agents: typed schemas, Git-style branches and merges, and graph traversal, vector and full-text search in one query. This template runs `omnigraph-server` with its cluster on a Railway volume, behind HTTPS and a bearer token, ready for `omnigraph cluster apply` from your machine.

This template deploys one service from the published `modernrelay/omnigraph-server` image:
- **Omnigraph**: the HTTP server (also `/mcp` for agents) on a public HTTPS domain, with a volume at `/var/lib/omnigraph` that holds the cluster, its graphs and history
On first start the service creates an empty cluster whose only policy lets the actor `act-admin` manage configuration and list graphs. The server then accepts `OMNIGRAPH_ADMIN_TOKEN` as that actor. You add graphs, schemas, stored queries and policies from your own machine with the `omnigraph` CLI, without a restart.
**After deploy:**
1. [Install the CLI](https://github.com/ModernRelay/omnigraph/blob/main/docs/user/install.md) (same release as the image, `v0.16.0`).
2. Copy `OMNIGRAPH_ADMIN_TOKEN` from the service's **Variables** tab and export it as `OG_TOKEN`.
3. Add a server target to `~/.omnigraph/config.yaml`:
```yaml
version: 1
targets: {railway: {kind: server, endpoint: "https://YOUR-RAILWAY-DOMAIN", auth: {provider: token, source: {env: OG_TOKEN}}}}
defaults: {target: railway}
```
4. Write a [cluster bundle](https://github.com/ModernRelay/omnigraph/blob/main/docs/user/clusters/index.md) and run `omnigraph cluster apply --config ./my-cluster`. Keep a cluster policy (`applies_to: [cluster]`) that grants `act-admin` `config_manage` and `graph_list`, or you lock yourself out of later deployments.
Every request without the token, or with a wrong one, gets 401.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Omnigraph | `modernrelay/omnigraph-server:v0.16.0` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8080 | Port the server listens on; the public domain targets it. |
| `RUST_LOG` | info | Server log level. |
| `OMNIGRAPH_ADMIN_TOKEN` | (secret) | Bearer token of the admin actor act-admin. Use it as OG_TOKEN in your omnigraph CLI target. |

## Configuration

- **Start command:** `/bin/sh -c 'set -e; R=/var/lib/omnigraph/cluster; if [ ! -f /var/lib/omnigraph/.bootstrapped ]; then mkdir -p "$R"; B=$(mktemp -d); echo "{version: 1, metadata: {name: omnigraph}, graphs: {}, policies: {operators: {file: operators.policy.yaml, applies_to: [cluster]}}}" > "$B/cluster.yaml"; echo "{version: 1, groups: {operators: [act-admin]}, rules: [{id: operators-manage-config, allow: {actors: {group: operators}, actions: [config_manage]}}, {id: operators-list-graphs, allow: {actors: {group: operators}, actions: [graph_list]}}]}" > "$B/operators.policy.yaml"; omnigraph cluster apply --target "$R" --config "$B" --as act-admin --json; touch /var/lib/omnigraph/.bootstrapped; fi; export OMNIGRAPH_SERVER_BEARER_TOKENS_JSON="{\"act-admin\":\"$OMNIGRAPH_ADMIN_TOKEN\"}"; exec omnigraph-server --cluster "$R" --bind "[::]:8080"'`
- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/omnigraph`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/omnigraph)
