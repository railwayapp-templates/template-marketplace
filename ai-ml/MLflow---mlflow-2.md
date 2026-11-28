# Deploy MLflow on Railway

Track ML experiments, models and runs with a web UI

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/mlflow-2)

## About

[MLflow](https://github.com/mlflow/mlflow) is an open-source platform for tracking machine-learning experiments, packaging models and managing their lifecycle.

This template runs the official `ghcr.io/mlflow/mlflow` image as a tracking server with basic authentication enabled. Metadata is kept in SQLite and artifacts in a persistent volume at `/data`. The admin user is `admin`; its password is the generated `MLFLOW_ADMIN_PASSWORD` variable on the service.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| MLflow | `ghcr.io/mlflow/mlflow:latest` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `MLFLOW_ADMIN_PASSWORD` | (secret) |
| `MLFLOW_FLASK_SERVER_SECRET_KEY` | (secret) |

## Configuration

- **Start command:** `sh -c 'printf "[mlflow]\ndefault_permission = READ\ndatabase_uri = sqlite:////data/auth.db\nadmin_username = admin\nadmin_password = %s\nauthorization_function = mlflow.server.auth:authenticate_request_basic_auth\n" "$MLFLOW_ADMIN_PASSWORD" > /data/auth.ini; pip install -q Flask-WTF; export MLFLOW_AUTH_CONFIG_PATH=/data/auth.ini; exec mlflow server --app-name basic-auth --host 0.0.0.0 --port 8080 --backend-store-uri sqlite:////data/mlflow.db --default-artifact-root /data/artifacts --allowed-hosts "*"'`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/mlflow-2)
