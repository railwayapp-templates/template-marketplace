# Deploy MariaDB Community Server on Railway

MariaDB 11.8 LTS with native vector search, by the MariaDB Foundation.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/mariadb-community-server)

## About

MariaDB Community Server is a widely used open-source relational database combining MySQL compatibility with native vector search, system-versioned tables, JSON functionality and an extensible storage engine architecture.

This template is maintained by the MariaDB Foundation.

Deploy MariaDB 11.8 LTS using the official MariaDB Docker image, with persistent storage, automatically generated credentials and private networking.

MariaDB allows developers to combine transactional data, application metadata and AI embeddings within a single database.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| MariaDB | `mariadb:11.8` | Database |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `MYSQLHOST` | - | MySQL-compatible alias for the MariaDB private network hostname. |
| `MYSQLPORT` | - | MySQL-compatible alias for the MariaDB connection port. |
| `MYSQLUSER` | - | MySQL-compatible alias for the application database username. |
| `MYSQL_URL` | - | MySQL-compatible connection URL for applications on the private network. |
| `MARIADB_URL` | - | Preconfigured database connection URL for applications on the private network. |
| `MARIADB_HOST` | - | MariaDB private network hostname, automatically provided by Railway. |
| `MARIADB_PORT` | 3306 | MariaDB connection port. Defaults to 3306. |
| `MARIADB_USER` | (secret) | Dedicated application database user with access to the configured database. |
| `MYSQLDATABASE` | - | MySQL-compatible alias for the application database name. |
| `MYSQLPASSWORD` | (secret) | MySQL-compatible alias for the generated application database password. |
| `MARIADB_DATABASE` | railway | Application database created automatically during initial deployment. |
| `MARIADB_PASSWORD` | (secret) | Secure application database password generated automatically for each new installation. |
| `MARIADB_ROOT_HOST` | localhost | Restricts administrative root access to localhost. Keep this default for security. |
| `MARIADB_ROOT_PASSWORD` | (secret) | Secure administrative password generated automatically for each new installation. |

## Configuration

- **Start command:** `docker-entrypoint.sh mariadbd --datadir=/var/lib/mysql/data --bind-address=:: --skip-name-resolve`
- **Volume:** `/var/lib/mysql`

**Category:** Storage · **Verified:** Yes

[View on Railway →](https://railway.com/deploy/mariadb-community-server)
