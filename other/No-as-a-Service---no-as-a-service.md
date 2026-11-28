# Deploy No-as-a-Service on Railway

A simple API that returns a random rejection reason.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/no-as-a-service)

## About

# Deploy No-as-a-Service on Railway

A small public API that returns a rejection reason as JSON. This template runs the upstream application in a purpose-specific wrapper with Node.js **22.23.5 LTS** pinned by image digest and npm dependencies pinned by lockfile.

## Use it

Send `GET /no` to your deployment's HTTPS domain. A successful response has the form `{"reason":"…"}`. Other paths and `POST /no` return 404. The service is anonymous; do not use its humorous responses as authorization or security decisions.

## Runtime and storage

One service, no database, no volume, and no application secrets. Railway supplies the public HTTPS endpoint and runtime port. The service is stateless; redeploying does not preserve request history. The wrapper changes the runtime packaging, not the upstream routes or reasons.

The release checks exercised the JSON schema, nonempty reasons, negative routes and methods, and stability through upgrade and redeployment. They do not claim statistical randomness or exhaustive rate-limit behavior.

## Source and license

[Railway wrapper](https://github.com/monotykamary/railway-template-no-as-a-service) · [Upstream](https://github.com/hotheadhacker/no-as-a-service) · MIT license. The template icon is a repository-owned typographic “NO” mark, not the upstream mascot.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| No-as-a-Service | [monotykamary/railway-template-no-as-a-service](https://github.com/monotykamary/railway-template-no-as-a-service) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 3000 | Application port. |

## Configuration

- **Healthcheck:** `/no`
- **Networking:** Public domain with automatic HTTPS

**Category:** Other · **Languages:** JavaScript, Dockerfile

[View on Railway →](https://railway.com/deploy/no-as-a-service)
