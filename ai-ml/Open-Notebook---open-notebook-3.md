# Deploy Open Notebook on Railway

Self-hosted NotebookLM alternative. Your own password, AI keys encrypted.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/open-notebook-3)

## About

Open Notebook is a self-hosted NotebookLM alternative: collect sources, chat with them, take notes, make podcasts. This template adds a password and an encryption key, so strangers cannot use your instance and your AI provider keys actually save.

![Open Notebook on Railway](https://cdn.jsdelivr.net/gh/mikedepo/railway-template-assets@8f66071/open-notebook/banner.png)

Two services: Open Notebook and a private SurrealDB, both pinned to an exact version and health-checked. Sign in with the password you chose on deploy.

### Connect a model

Sources and chat fail with "No model configured" until you do this once.

1. In the sidebar, under **Manage**, click **Models**. Find your provider, click **Add Configuration**, paste your API key and save.
2. On that configuration, click **Models**. Set **Model Type** to **Language**, tick a model and click **Add**. Repeat with **Embedding**.
3. Under **Default Model Assignments**, click **Auto-assign Defaults**.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Open Notebook | `lfnovo/open_notebook:1.15.1` | Web service |
| SurrealDB | `surrealdb/surrealdb:v2.7.0` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Open Notebook | 8502 | - |
| `API_URL` | Open Notebook | - | The address the browser calls the API on. Already set to this deploy's own domain. |
| `SURREAL_URL` | Open Notebook | - | The SurrealDB service, over the private network. |
| `CORS_ORIGINS` | Open Notebook | - | Browser origins allowed to call the API. Already locked to this deploy's own domain. |
| `SURREAL_USER` | Open Notebook | (secret) | - |
| `SURREAL_DATABASE` | Open Notebook | open_notebook | - |
| `SURREAL_PASSWORD` | Open Notebook | (secret) | - |
| `SURREAL_NAMESPACE` | Open Notebook | open_notebook | - |
| `OPEN_NOTEBOOK_PASSWORD` | Open Notebook | (secret) | The password you will sign in with. It is the only login Open Notebook has, and it also protects the AI provider keys you store in the app, so pick a strong one. You can change it later in this service's Variables. |
| `OPEN_NOTEBOOK_ENCRYPTION_KEY` | Open Notebook | - | Encrypts the AI provider keys you save in Manage, Models. Generated for this deploy. Do not change it once you have saved a key: the saved keys could not be decrypted again. |
| `PORT` | SurrealDB | 8000 | - |
| `SURREAL_BIND` | SurrealDB | [::]:8000 | - |
| `SURREAL_PASS` | SurrealDB | - | The database password, generated for this deploy. |
| `SURREAL_USER` | SurrealDB | (secret) | The database user, generated for this deploy. |
| `SURREAL_EXPERIMENTAL_GRAPHQL` | SurrealDB | true | - |

## Configuration

- **Healthcheck:** `/api/auth/status`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/data`
- **Start command:** `/surreal start`
- **Healthcheck:** `/health`
- **Volume:** `/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/open-notebook-3)
