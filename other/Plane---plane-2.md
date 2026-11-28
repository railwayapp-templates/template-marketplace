# Deploy Plane on Railway

Plane project management, admin set at deploy, Postgres, Redis, Bucket

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/plane-2)

## About

Plane is open-source project management, an alternative to Jira and Linear. Teams plan work in projects with work items, cycles (sprints), modules, and Kanban, list, calendar and Gantt views. Plane also has wiki-style pages with real-time editing, intake for requests, and a REST API.

Plane consists of a web app, an admin panel, public spaces, a Django API, background workers, a scheduler and a real-time server. It stores data in PostgreSQL, uses Redis for cache and RabbitMQ for background jobs, and keeps attachments in S3-compatible storage. On a fresh install, whoever opens the admin panel first becomes the instance admin.

This template runs Plane's official all-in-one image with PostgreSQL, Redis, RabbitMQ and a Railway Bucket on Railway's private network. It creates your instance admin at deploy and turns off public sign-up.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| Plane | `makeplane/plane-aio-community:v1.5.0` | Web service |
| Redis | `redis:8.12` | Database |
| RabbitMQ | `rabbitmq:3.13.7-alpine` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | railway | Database name |
| `DATABASE_URL` | Postgres | - | Private connection URL |
| `POSTGRES_USER` | Postgres | (secret) | Database user |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Postgres password (generated) |
| `PORT` | Plane | 80 | Port of Plane's built-in proxy |
| `TERM` | Plane | xterm | Terminal type for the start script |
| `AMQP_URL` | Plane | - | RabbitMQ over the private network (auto-configured) |
| `REDIS_URL` | Plane | - | Redis over the private network (auto-configured) |
| `AWS_REGION` | Plane | - | Railway Bucket region (auto-configured) |
| `SECRET_KEY` | Plane | (secret) | Signs sessions (generated) |
| `ADMIN_EMAIL` | Plane | - | Email for the instance admin account, created on first start. You log in with it |
| `DOMAIN_NAME` | Plane | - | Public domain of this service (auto-configured) |
| `APP_PROTOCOL` | Plane | https | Railway serves the domain over HTTPS |
| `DATABASE_URL` | Plane | - | Postgres over the private network (auto-configured) |
| `SITE_ADDRESS` | Plane | :80 | Address the built-in proxy listens on |
| `ENABLE_SIGNUP` | Plane | 0 | Public sign-up. Off: only people the admin invites can join. Used on the first start only; later, change it in the admin panel (/god-mode) |
| `INSTANCE_NAME` | Plane | Plane | Name of this Plane instance, shown in the admin panel |
| `ADMIN_PASSWORD` | Plane | (secret) | Admin password (generated). Read it here after deploy |
| `PLANE_SETUP_PY` | Plane | import os, time, json, urllib.request, urllib.parse, urllib.error
B = "http://127.0.0.1:3004"
def get(path):
    with urllib.request.urlopen(B + path, timeout=10) as r:
        return r.status, r.headers, r.read()
for _ in range(400):
    try:
        s, h, b = get("/api/instances/")
        if s == 200 and "instance" in json.loads(b):
            break
    except Exception:
        pass
    time.sleep(3)
else:
    print("admin-setup: API did not start", flush=True); raise SystemExit
inst = json.loads(b).get("instance", {})
if inst.get("is_setup_done"):
    print("admin-setup: skipped, instance admin already exists", flush=True); raise SystemExit
s, h, b = get("/auth/get-csrf-token/")
token = json.loads(b)["csrf_token"]
cookie = "; ".join(c.split(";")[0] for c in h.get_all("Set-Cookie") or [])
data = urllib.parse.urlencode({"email": os.environ["ADMIN_EMAIL"], "password": os.environ["ADMIN_PASSWORD"],
    "first_name": "Admin", "last_name": "", "company_name": os.environ.get("INSTANCE_NAME", "Plane"),
    "is_telemetry_enabled": "False"}).encode()
class NoRedirect(urllib.request.HTTPRedirectHandler):
    def redirect_request(self, *a, **k): return None
req = urllib.request.Request(B + "/api/instances/admins/sign-up/", data, {"X-CSRFToken": token, "Cookie": cookie,
    "Content-Type": "application/x-www-form-urlencoded", "Referer": "https://" + os.environ.get("DOMAIN_NAME", "")})
try:
    r = urllib.request.build_opener(NoRedirect).open(req, timeout=30); loc = r.headers.get("Location"); code = r.status
except urllib.error.HTTPError as e:
    code, loc = e.code, e.headers.get("Location")
ok = loc and "error_code" not in loc
print(f"admin-setup: HTTP {code} {'instance admin created' if ok else 'FAILED ' + str(loc)}", flush=True)
 | Creates the instance admin on first start; skipped once an admin exists |
| `FILE_SIZE_LIMIT` | Plane | 5242880 | Largest upload in bytes (5 MB) |
| `AWS_ACCESS_KEY_ID` | Plane | - | Railway Bucket access key (auto-configured) |
| `AWS_S3_BUCKET_NAME` | Plane | - | Railway Bucket for attachments and images (auto-configured) |
| `AWS_S3_ENDPOINT_URL` | Plane | - | Railway Bucket endpoint (auto-configured) |
| `AWS_SECRET_ACCESS_KEY` | Plane | (secret) | Railway Bucket secret key (auto-configured) |
| `LIVE_SERVER_SECRET_KEY` | Plane | (secret) | Secret for the real-time editing server (generated) |
| `REDISHOST` | Redis | - | Private host name (auto-configured) |
| `REDISPORT` | Redis | 6379 | Redis port |
| `REDISUSER` | Redis | default | Redis user |
| `REDIS_URL` | Redis | - | Private connection URL |
| `REDISPASSWORD` | Redis | (secret) | Same as REDIS_PASSWORD |
| `REDIS_PASSWORD` | Redis | (secret) | Redis password (generated) |
| `RABBITMQ_DEFAULT_PASS` | RabbitMQ | - | RabbitMQ password (generated) |
| `RABBITMQ_DEFAULT_USER` | RabbitMQ | (secret) | RabbitMQ user |
| `RABBITMQ_DEFAULT_VHOST` | RabbitMQ | plane | RabbitMQ virtual host |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `/bin/bash -c "printenv PLANE_SETUP_PY > /tmp/admin-setup.py; python3 /tmp/admin-setup.py & mkdir -p /app/logs/access /app/logs/error; touch /app/logs/error/{migrator,api,worker,beat,live,space,proxy}.err.log /app/logs/access/{migrator,worker,beat}.log; tail -qF -n0 /app/logs/error/{migrator,api,worker,beat,live,space,proxy}.err.log /app/logs/access/{migrator,worker,beat}.log & exec /app/start.sh"`
- **Healthcheck:** `/api/instances/`
- **Networking:** Public domain with automatic HTTPS
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --appendonly yes --maxmemory-policy noeviction --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/plane-2)
