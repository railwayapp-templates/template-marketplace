# Deploy Apache APISIX on Railway

One-service Apache APISIX: API and AI gateway, config as code, no etcd.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/apache-apisix-on-railway)

## About

Apache APISIX is a cloud-native, open-source API and AI gateway built on NGINX and OpenResty. It routes, secures, and observes HTTP traffic with 100+ plugins, including AI proxy and prompt-guard plugins for LLM workloads. This template runs APISIX as one declarative service: no etcd, no database, routes as code in Git.

Hosting APISIX in standalone mode turns the gateway into a single stateless service. Routes, upstreams, and plugins are declared in one YAML file that lives in the repository, so every change is version-controlled in Git and a deploy is a rebuild. There is no etcd, no Admin API, and no persistent volume; the container is disposable and identical on every start. Railway terminates TLS at the edge and forwards plain HTTP to port `9080`. Backends can be public HTTPS endpoints, or services in the same Railway project reached over the private network at `.railway.internal`.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| apache-apisix | [codestorm-official/apache-apisix](https://github.com/codestorm-official/apache-apisix) | Web service |

## Configuration

- **Networking:** Public domain with automatic HTTPS

**Category:** AI/ML · **Languages:** Dockerfile

[View on Railway →](https://railway.com/deploy/apache-apisix-on-railway)
