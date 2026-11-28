# Deploy Consul on Railway

Service discovery and key-value store with web UI, ACLs enabled

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/consul-1)

## About

[Consul](https://github.com/hashicorp/consul) is HashiCorp's tool for service discovery, health checking and a distributed key-value store, with a built-in web UI.

This template runs the official `hashicorp/consul` image as a single-node server with the web UI enabled and a persistent volume at `/consul/data`. Access control (ACLs) is enabled with a default deny policy, so nothing can be read or changed without a token. The management token is the generated `CONSUL_MANAGEMENT_TOKEN` variable on the service: open the public URL, click Log in in the UI, and paste that token. The same token works as `X-Consul-Token` for the HTTP API at `/v1/`.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Consul | `hashicorp/consul` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `CONSUL_MANAGEMENT_TOKEN` | (secret) |

## Configuration

- **Start command:** `sh -c "mkdir -p /consul/config && printf '{\"acl\":{\"enabled\":true,\"default_policy\":\"deny\",\"tokens\":{\"initial_management\":\"%s\",\"agent\":\"%s\"}}}' $CONSUL_MANAGEMENT_TOKEN $CONSUL_MANAGEMENT_TOKEN > /consul/config/acl.json && exec consul agent -server -bootstrap-expect=1 -ui -client=0.0.0.0 -bind=127.0.0.1 -data-dir=/consul/data -config-dir=/consul/config"`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/consul/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/consul-1)
