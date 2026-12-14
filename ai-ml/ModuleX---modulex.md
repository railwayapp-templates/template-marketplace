# Deploy ModuleX on Railway

Self-host a visual AI workflow builder with your own models and tools.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/modulex)

## About

[ModuleX](https://github.com/ModuleXAI/modulex) is a free, open-source workspace for building visual AI workflows. Connect models and tools with your own credentials, search documents, and work together on the same canvas. Your installation runs in your Railway account. You can try a workflow without a model key.

Railway builds ModuleX from source and gives it an HTTPS address. The web app, API, workers, collaboration service, PostgreSQL with pgvector and Valkey run together in one container. A 5 GiB volume at `/data` keeps your workspace and installation keys across redeployments. Keep one replica and leave the service running for scheduled workflows. ModuleX has no license fee. Review [Railway pricing](https://docs.railway.com/pricing/plans) and any charges from the providers you connect.

### Set up your workspace

1. Choose a Railway workspace with capacity for a 5 GiB volume. Review the service and confirm deployment. Leave the generated variables in place.
2. Wait for the deployment to pass its health check. In **modulex → Variables**, reveal only `MODULEX_INITIAL_SETUP_CODE`. Railway generates a unique code for this installation.
3. Open the service's HTTPS address. Enter the code, your email and a strong password to create the first account. The code cannot reset an existing account. Keep it out of URLs, logs and support requests.
4. Try a workflow with sample data. Enable daily volume backups and verify that you can restore your installation before adding real credentials. Only invite trusted administrators.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| modulex | [ModuleXAI/modulex](https://github.com/ModuleXAI/modulex) | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `PORT` | 8080 |
| `MODULEX_HOSTING` | railway |

## Configuration

- **Healthcheck:** `/readyz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML · **Languages:** Python, TypeScript, CSS, JavaScript, Dockerfile, Bicep, Shell, Ruby

[View on Railway →](https://railway.com/deploy/modulex)
