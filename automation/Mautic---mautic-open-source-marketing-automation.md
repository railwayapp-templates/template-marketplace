# Deploy Mautic on Railway

Quick deployment of Mautic on Railway. Open Source marketing automation

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/mautic-open-source-marketing-automation)

## About

Mautic is an open-source marketing automation platform that helps businesses manage contacts, create personalized email campaigns, and nurture leads. With audience segmentation, visual campaign workflows, landing pages, forms, and engagement tracking, Mautic enables teams to build customer relationships while maintaining control over their marketing data and integrations.

Hosting Mautic on Railway involves deploying the application, connecting a compatible MySQL database, and configuring persistent storage for application settings and uploaded assets. An external SMTP server or supported email delivery provider handles outgoing messages. Scheduled tasks update contact segments and execute campaign actions, while dedicated workers handle queued messages when asynchronous processing is enabled. Railway provides environment variable management, container hosting, and HTTPS for public domains. This setup gives marketing teams, agencies, and developers a flexible foundation for running campaigns and integrating Mautic with existing websites, eCommerce platforms, CRMs, and custom applications.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| MySQL | `mysql:8` | Database |
| mautic-railway | [Pluma-Negra/mautic-railway](https://github.com/Pluma-Negra/mautic-railway) | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `MYSQLHOST` | MySQL | - | Railway Private Domain Name. |
| `MYSQLPORT` | MySQL | 3306 | MySQL port. |
| `MYSQLUSER` | MySQL | root | MySQL user, used for the Data panel. |
| `MYSQL_URL` | MySQL | - | URL to connect to MySQL. |
| `MYSQLDATABASE` | MySQL | - | Default database, used for Data panel. |
| `MYSQLPASSWORD` | MySQL | (secret) | Root password, used for Data panel. |
| `MYSQL_DATABASE` | MySQL | railway | Database to be created on image startup. |
| `MYSQL_ROOT_PASSWORD` | MySQL | (secret) | Root password for MySQL DB. |
| `PORT` | mautic-railway | 80 | Mautic PORT |
| `MAUTIC_URL` | mautic-railway | - | Mautic public URL |
| `MAUTIC_DB_HOST` | mautic-railway | - | Mautic database host |
| `MAUTIC_DB_NAME` | mautic-railway | - | Mautic database name |
| `MAUTIC_DB_PORT` | mautic-railway | - | Mautic database port |
| `MAUTIC_DB_USER` | mautic-railway | (secret) | Mautic database user name |
| `MAUTIC_ADMIN_EMAIL` | mautic-railway | - | Enter your email |
| `MAUTIC_DB_PASSWORD` | mautic-railway | (secret) | Mautic database password |
| `MAUTIC_ADMIN_PASSWORD` | mautic-railway | (secret) | Password mautic login |
| `PHP_INI_DATE_TIMEZONE` | mautic-railway | UTC | PHP Time Zone Config |
| `MAUTIC_TRUSTED_PROXIES` | mautic-railway | ["0.0.0.0/0"] | Nautic trusted proxies conf |

## Configuration

- **Start command:** `docker-entrypoint.sh mysqld --innodb-use-native-aio=0 --disable-log-bin --performance_schema=0 --innodb-buffer-pool-size=1G`
- **Volume:** `/var/lib/mysql`
- **Volume:** `/data`

**Category:** Automation · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/mautic-open-source-marketing-automation)
