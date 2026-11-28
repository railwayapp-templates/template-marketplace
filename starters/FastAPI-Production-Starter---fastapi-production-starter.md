# Deploy FastAPI Production Starter on Railway

Lean FastAPI backend with JWT, PostgreSQL, migrations, and tests.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/fastapi-production-starter)

## About

FastAPI Production Starter is a backend starter template built with FastAPI and PostgreSQL. It includes JWT authentication, user registration and login, task management CRUD endpoints, SQLAlchemy, Alembic database migrations, Docker support, health checks, and automated tests. It provides a foundation for building your own Python APIs.

Deploy a Python API with a PostgreSQL database using Railway. The template includes an API service and a PostgreSQL service, with private networking between services and persistent database storage.

The application uses SQLAlchemy for database access and Alembic to manage schema migrations. Database migrations run during deployment, while the health check endpoint helps Railway verify application availability.

Authentication is implemented using JWT tokens, with protected endpoints for retrieving and managing user-owned tasks. Each user can access only their own tasks.

Configure the required environment variables during deployment, including the database connection, application environment, JWT secret, and token algorithm. Once deployed, use the generated Railway domain to access the API and its interactive Swagger documentation.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| fastapi-production-starter | [TECH-NIN9/fastapi-production-starter](https://github.com/TECH-NIN9/fastapi-production-starter) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | - | Database name initialized by the PostgreSQL container. |
| `DATABASE_URL` | Postgres | - | PostgreSQL connection URL used by applications and database tools. Keep credentials secret. |
| `POSTGRES_USER` | Postgres | (secret) | Initial PostgreSQL user created by the container. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password for the initial PostgreSQL user. Keep this value secret. |
| `DEBUG` | fastapi-production-starter | - | Enables or disables debug mode. Use false in production. |
| `JWT_SECRET` | fastapi-production-starter | (secret) | Secret key used to sign and verify JWT authentication tokens. Generate a unique secret for each deployment and keep it confidential. |
| `ENVIRONMENT` | fastapi-production-starter | - | Application environment, such as production or development. |
| `DATABASE_URL` | fastapi-production-starter | - | Connection URL for the PostgreSQL database provisioned with this template. |
| `JWT_ALGORITHM` | fastapi-production-starter | - | Algorithm used to sign and verify JWT tokens, configured as HS256. |
| `DATABASE_SSL_MODE` | fastapi-production-starter | - | PostgreSQL connection SSL mode used by the application. |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS

**Category:** Starters · **Languages:** Python, Dockerfile, Mako

[View on Railway →](https://railway.com/deploy/fastapi-production-starter)
