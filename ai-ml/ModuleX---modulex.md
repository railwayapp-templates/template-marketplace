# Deploy ModuleX on Railway

Self-host a visual AI workflow builder with your own models and tools.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/modulex)

## About

[ModuleX](https://github.com/ModuleXAI/modulex) is a free, open-source workspace for building visual AI workflows. Connect models and tools with your own credentials, search documents, and work together on the same canvas. Your installation runs in your Railway account. You can try a workflow without a model key.

Railway builds ModuleX from source and gives it an HTTPS address. The web app, API, workers, collaboration service, PostgreSQL with pgvector and Valkey run together in one container. A 5 GiB volume at `/data` keeps your workspace and installation keys across redeployments. Keep one replica and leave the service running for scheduled workflows. ModuleX has no license fee. Review [Railway pricing](https://docs.railway.com/pricing/plans) and any charges from the providers you connect.

### Set up your workspace

1. Choose a Railway workspace with capacity for a 5 GiB volume. Review your plan and confirm deployment. Wait for the service to pass its health check.
2. On an empty installation the public page says **Setup pending**. In the private container shell, run `/opt/modulex/py/.venv/bin/python -B /opt/modulex/deploy/admin.py`. Enter your email and a unique password of 12 to 512 characters at the hidden prompts.
3. Prefer the dashboard? In **modulex → Variables**, set `MODULEX_ADMIN_EMAIL` and `MODULEX_ADMIN_PASSWORD` together and deploy. After signing in at the HTTPS address, remove both temporary variables and redeploy with the same volume. Only an empty installation uses these values to create an account.
4. In **Settings → Users**, invite trusted teammates and select their workspaces. Send each link privately. It works once and expires in 24 hours. Only the installation administrator can create workspaces or grant access.
5. Enable daily volume backups and test a restore before adding real provider credentials. For an upgrade with multiple existing owners, follow the [administrator selection guide](https://github.com/ModuleXAI/modulex/blob/main/docs/install.md#upgrading-older-accounts).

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
