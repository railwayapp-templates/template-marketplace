# Deploy gitlaunch on Railway

Promote and roll back deployments in one click, on top of your CI

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/gitlaunch)

## About

GitLaunch is deployment control your whole team can drive. It shows what is deployed in every environment and lets anyone promote or roll back a build in one click, on top of the CI you already run. It supports GitHub Actions and Jenkins, and includes feature flags and experiments.

This template deploys two services: the GitLaunch app, from its published Docker image, and a MongoDB database. Railway wires the database connection, public URL and cookie secret for you. You supply one value, `ENCRYPTION_KEY`, which encrypts stored secrets such as Jenkins tokens; generate it with `openssl rand -base64 32`. The app refuses to start without a valid key. The template starts with `USE_FAKE_GITHUB=true`, so you can explore the dashboard right away without creating a GitHub App. To track real deployments, create a GitHub App, add its credentials as variables and turn that setting off. The app exposes a `/health` endpoint for health checks.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| MongoDB | `ghcr.io/railwayapp-templates/mongo-ha/mongo:8.0` | Database |
| gitlaunch | `ghcr.io/donedgardo/gitlaunch:latest` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `MONGOHOST` | MongoDB | - | Private hostname of the database. Set automatically. |
| `MONGOPORT` | MongoDB | - | Database port. Leave as 27017. |
| `MONGOUSER` | MongoDB | - | Database username. Set automatically. |
| `MONGO_URL` | MongoDB | - | Full connection string the app uses. Set automatically. |
| `MONGOPASSWORD` | MongoDB | (secret) | Database password. Generated automatically. |
| `MONGO_INITDB_ROOT_PASSWORD` | MongoDB | (secret) | Root username created on first start. Leave as the default. |
| `MONGO_INITDB_ROOT_USERNAME` | MongoDB | (secret) | Root password created on first start. Generated automatically. |
| `PORT` | gitlaunch | 3050 | Port the app listens on. Leave as 3050. |
| `PUBLIC_URL` | gitlaunch | - | Public URL of this instance, used for links and login redirects. Set automatically from the Railway domain. |
| `MONGODB_URI` | gitlaunch | - | MongoDB connection string. Set automatically from the MongoDB service. |
| `ENCRYPTION_KEY` | gitlaunch | - | Encrypts stored secrets such as Jenkins tokens. Generate with: openssl rand -base64 32 |
| `USE_FAKE_GITHUB` | gitlaunch | Set to true to try the app without a GitHub App. Set to false once you add GitHub App credentials. | If you want to quickly try the application out without auth set this to false. |
| `COOKIE_SECRET_SIGNATURE` | gitlaunch | (secret) | Secret that signs session cookies. Generated automatically. |

## Configuration

- **Start command:** `docker-entrypoint.sh mongod --ipv6 --bind_ip ::,0.0.0.0 --setParameter diagnosticDataCollectionEnabled=false`
- **Volume:** `/data/db`
- **Networking:** Public domain with automatic HTTPS

**Category:** Automation

[View on Railway →](https://railway.com/deploy/gitlaunch)
