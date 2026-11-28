# Deploy CTFd (Self-Hosted Capture the Flag Platform) on Railway

Self-hosted CTFd for running capture the flag security competitions.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/ctfd-self-hosted)

## About

![CTFd logo](https://raw.githubusercontent.com/CTFd/CTFd/master/CTFd/themes/core/static/img/logo.png)

CTFd is the most widely used open-source platform for running **Capture the Flag** security competitions, with **6,800+ GitHub stars** and years of use at universities, conferences, companies and training programmes. It handles challenges, flags, scoring, the live scoreboard, teams, hints and file downloads. This template runs CTFd on Railway with MySQL, Redis and object storage for challenge files. The setup wizard is already closed and the admin account created, so nobody can take over your event. CTFd's hosted Basic plan is $50–60/month. Your own instance runs for about $12–20/month, and you can scale it up just for event day.

---

Running a CTF means a public site that has to survive a burst of hundreds of players hammering the scoreboard the moment the event opens. It needs a real database, a cache, file storage for challenge downloads, correct client IPs for logging and anti-cheat, and HTTPS. Upstream's Docker setup covers most of this, but a fresh install has a public setup wizard: whoever opens the site first becomes the administrator.

This template closes that gap. On first boot, it creates the admin account from your variables and completes setup, so the wizard never appears. Challenge files go to object storage, Redis handles sessions and caching, and the reverse-proxy setting passes players' real IP addresses through Railway's edge. On Railway, you can also give CTFd more CPU and RAM just for the event, then scale back down afterwards.

**Set your admin email.** `PRESET_ADMIN_EMAIL` defaults to `admin@example.com`. Change it in the deploy form (or afterwards in the admin panel) to an address you control. The admin password is generated as `PRESET_ADMIN_PASSWORD`.

Typical cost: **~$12–20/month** on Railway between events, plus extra usage while a big event runs. CTFd's hosted plans start at $50/month billed yearly.

---

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| ctfd | [gridalpha/ctfd-railway](https://github.com/gridalpha/ctfd-railway) | Web service |
| MySQL | `mysql:9.4` | Database |
| Redis | `redis:8.2` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | ctfd | 8000 | Port Railway health-checks; gunicorn binds 8000 |
| `WORKERS` | ctfd | 4 | gunicorn worker processes |
| `CTF_NAME` | ctfd | CTFd | Event name, seeded on first boot |
| `ERROR_LOG` | ctfd | - | gunicorn error log to stdout |
| `REDIS_URL` | ctfd | - | Cache and session store connection |
| `ACCESS_LOG` | ctfd | - | gunicorn access log to stdout |
| `LOG_FOLDER` | ctfd | /var/log/CTFd | Submission and login log directory |
| `SECRET_KEY` | ctfd | (secret) | Signs session cookies, must stay stable |
| `UPDATE_CHECK` | ctfd | false | Do not phone home for version checks |
| `WORKER_CLASS` | ctfd | gevent | gunicorn worker class |
| `AWS_S3_BUCKET` | ctfd | - | Attachment bucket name |
| `AWS_S3_REGION` | ctfd | - | Bucket region |
| `CTF_USER_MODE` | ctfd | users | users or teams, first boot only |
| `DATABASE_HOST` | ctfd | - | Private MySQL hostname |
| `DATABASE_NAME` | ctfd | - | MySQL database name |
| `DATABASE_PORT` | ctfd | - | MySQL port |
| `DATABASE_USER` | ctfd | (secret) | MySQL username |
| `REVERSE_PROXY` | ctfd | 2,1,1,1,0 | ProxyFix hops: real client IP behind the edge |
| `CTF_DESCRIPTION` | ctfd | A capture the flag event. | Event description, first boot |
| `UPLOAD_PROVIDER` | ctfd | s3 | Store challenge files in object storage |
| `AWS_ACCESS_KEY_ID` | ctfd | - | Bucket access key |
| `DATABASE_PASSWORD` | ctfd | (secret) | MySQL password |
| `DATABASE_PROTOCOL` | ctfd | mysql+pymysql | SQLAlchemy driver for MySQL |
| `PRESET_ADMIN_NAME` | ctfd | admin | Administrator display name |
| `PRESET_ADMIN_EMAIL` | ctfd | admin@example.com | Administrator email, change this |
| `AWS_S3_ENDPOINT_URL` | ctfd | - | S3-compatible endpoint |
| `AWS_SECRET_ACCESS_KEY` | ctfd | (secret) | Bucket secret key |
| `PRESET_ADMIN_PASSWORD` | ctfd | (secret) | Administrator password |
| `AWS_S3_ADDRESSING_STYLE` | ctfd | path | Path-style addressing, required for browsers |
| `EXTRA_CONFIGS_FORCE_TYPES` | ctfd | PRESET_ADMIN_PASSWORD=str,PRESET_ADMIN_NAME=str | Keep credentials as strings |
| `MYSQLHOST` | MySQL | - | Data panel alias, not read by the server |
| `MYSQLPORT` | MySQL | 3306 | Data panel alias, not read by the server |
| `MYSQLUSER` | MySQL | root | Data panel alias, not read by the server |
| `MYSQL_URL` | MySQL | - | Private connection string |
| `MYSQLDATABASE` | MySQL | - | Data panel alias, not read by the server |
| `MYSQLPASSWORD` | MySQL | (secret) | Data panel alias, not read by the server |
| `MYSQL_DATABASE` | MySQL | railway | Database created on first boot |
| `MYSQL_ROOT_PASSWORD` | MySQL | (secret) | Root password, read by the server |
| `REDISHOST` | Redis | - | Data panel alias, not read by the server |
| `REDISPORT` | Redis | 6379 | Data panel alias, not read by the server |
| `REDISUSER` | Redis | default | Data panel alias, not read by the server |
| `REDIS_URL` | Redis | - | Private connection string |
| `REDISPASSWORD` | Redis | (secret) | Data panel alias, not read by the server |
| `REDIS_PASSWORD` | Redis | (secret) | Auth password, read by the server |

## Configuration

- **Healthcheck:** `/healthcheck`
- **Networking:** Public domain with automatic HTTPS
- **Start command:** `docker-entrypoint.sh mysqld --innodb-use-native-aio=0 --disable-log-bin --performance_schema=0 --innodb-buffer-pool-size=1G`
- **Volume:** `/var/lib/mysql`
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`

**Category:** Other · **Languages:** Python, Dockerfile, Shell

[View on Railway →](https://railway.com/deploy/ctfd-self-hosted)
