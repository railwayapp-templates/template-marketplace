# Deploy Infisical (Official Image) on Railway

Secrets manager, Doppler and Vault alternative, admin claimed at first boot

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/infisical-official-image)

## About

[Infisical](https://github.com/Infisical/infisical) is an open-source platform for secrets, certificates and keys. Your team stores API keys, database passwords and environment variables in one place, and apps, CI pipelines and servers pull them at runtime instead of reading `.env` files passed around in chat.

This template runs the official `infisical/infisical` image (pinned to v0.167.23) with Postgres and Redis on Railway's private network. The web app and API share one public HTTPS address. Database migrations run on every boot, so there is nothing to set up by hand.

It also closes the gap every plain Infisical install has: a fresh instance hands its admin account to whoever opens `/admin/signup` first. Here the admin account is created for your email on first boot, open sign-ups are switched off at the same moment, and a generated setup token (`INSTANCE_SETUP_TOKEN`) means nobody else can claim the instance even in the seconds before that happens.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Redis | `redis:8.2` | Database |
| Infisical | `infisical/infisical:v0.167.23` | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `REDISHOST` | Redis | - | Private network hostname of the Redis service |
| `REDISPORT` | Redis | 6379 | Port that Redis listens on |
| `REDISUSER` | Redis | default | Username for authenticating with Redis |
| `REDIS_URL` | Redis | - | Connection string for connecting to Redis using the private network |
| `REDISPASSWORD` | Redis | (secret) | Alias of REDIS_PASSWORD |
| `REDIS_PASSWORD` | Redis | (secret) | Randomly generated password for authenticating with Redis |
| `HOST` | Infisical | :: | Bind address. :: listens on IPv4 and IPv6. |
| `PORT` | Infisical | 8080 | Port Infisical listens on and the public domain targets. |
| `SITE_URL` | Infisical | - | Public URL used in emails and redirects. Change it if you add a custom domain. |
| `REDIS_URL` | Infisical | - | Redis connection string (private network). |
| `AUTH_SECRET` | Infisical | (secret) | Signs login tokens. Changing it signs everyone out. |
| `ENCRYPTION_KEY` | Infisical | - | Root key that encrypts every stored secret. Back it up; if it is lost or changed, your secrets cannot be decrypted. |
| `DB_CONNECTION_URI` | Infisical | - | Postgres connection string (private network). |
| `INFISICAL_ORG_NAME` | Infisical | Infisical | Name of the organization created for you on first boot. |
| `INSTANCE_SETUP_TOKEN` | Infisical | (secret) | Setup token Infisical requires to create the first admin. The template sends it for you at first boot, so nobody else can claim a fresh instance. |
| `INFISICAL_ADMIN_EMAIL` | Infisical | - | Your email. The admin account is created with it on first boot, before anyone else can reach the sign-up page. |
| `INFISICAL_ADMIN_PASSWORD` | Infisical | (secret) | First-login password for the admin account, generated per deploy. Used once at first boot; change it afterwards in Infisical under Personal Settings. |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |

## Configuration

- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`
- **Start command:** `/bin/sh -c "node -e 'const e=process.env,u=`http://127.0.0.1:`+e.PORT;(async()=>{if(!e.INFISICAL_ADMIN_EMAIL)return;for(let i=0;i<300;i++){try{if((await fetch(u+`/api/status`)).ok)break}catch{}await new Promise(r=>setTimeout(r,2000))}const r=await fetch(u+`/api/v1/admin/bootstrap`,{method:`POST`,headers:{[`content-type`]:`application/json`},body:JSON.stringify({email:e.INFISICAL_ADMIN_EMAIL,password:e.INFISICAL_ADMIN_PASSWORD,organization:e.INFISICAL_ORG_NAME||`Infisical`,setupToken:e.INSTANCE_SETUP_TOKEN})});const t=await r.text();console.log(`[railway-bootstrap] `+(r.ok?`admin account created for `+e.INFISICAL_ADMIN_EMAIL:r.status+` `+t.slice(0,200)))})()' & exec /backend/standalone-entrypoint.sh"`
- **Healthcheck:** `/api/status`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/postgresql/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/infisical-official-image)
