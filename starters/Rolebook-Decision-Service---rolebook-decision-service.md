# Deploy Rolebook Decision Service on Railway

Test authorization decisions with a private Rolebook service on Railway.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/rolebook-decision-service)

## About

Can Alice read Project Atlas? Can she edit it? Deploy this example to see an application receive two different authorization decisions for the same person and project. Rolebook allows the read and denies the update.

Railway builds one Node.js service from the [Rolebook example](https://github.com/rolebook-authz/rolebook/tree/main/examples/railway-decision-service). The service listens on port 8080 over private networking. Each installation generates its own caller token. You can try it without a database, persistent volume or identity provider.

### Verify your deployment

Once Railway marks the service ready, open an SSH session to `rolebook-decisions` and run:

```sh
node /app/smoke.mjs
```

Expected output:

```text
Read allowed, update denied. Health and caller checks passed.
```

The test also checks that the service rejects missing or invalid caller credentials. Railway checks `/readyz` during deployment. You can optionally set the health check timeout to 60 seconds in the deployed service settings.

### Call it from another service

Use the private hostname on port 8080 from a service in the same Railway environment. Reference `ROLEBOOK_DEMO_TOKEN` through a Railway variable reference. Keep it on the server. The [sample client](https://github.com/rolebook-authz/rolebook/blob/main/examples/railway-decision-service/smoke.mjs) shows the request headers and body.

A completed decision can return HTTP 200 even when access is denied. Proceed only when the response is a valid decision with `allowed: true`.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| rolebook-decisions | [rolebook-authz/rolebook](https://github.com/rolebook-authz/rolebook) (branch: main) (root: /examples/railway-decision-service) | Worker |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `PORT` | 8080 |
| `ROLEBOOK_DEMO_TOKEN` | (secret) |

## Configuration

- **Healthcheck:** `/readyz`

**Category:** Starters · **Languages:** TypeScript, Rust, Python, Go, JavaScript, Dockerfile, Shell

[View on Railway →](https://railway.com/deploy/rolebook-decision-service)
