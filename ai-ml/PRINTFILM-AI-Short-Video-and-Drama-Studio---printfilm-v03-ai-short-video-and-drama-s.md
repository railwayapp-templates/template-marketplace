# Deploy PRINTFILM AI Short Video and Drama Studio on Railway

AI short video and short drama studio: script to storyboard to final cut.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/printfilm-v03-ai-short-video-and-drama-s)

## About

PRINTFILM is an open-source (MIT) studio for AI short videos and AI short dramas: it turns a topic or a script into a storyboard, generates the shot images and video clips, and composes the final cut with FFmpeg. This community template runs PRINTFILM v0.3.0 with its API, user web app, admin console, PostgreSQL and Redis.

PRINTFILM is a FastAPI backend with an in-process task runtime (scheduler, executor and poller, no separate worker), a React user app and a React admin console. Text, image, video and voice generation go through one provider, TokenFree: upstream's open-source build is wired to its gateway. Upstream publishes only `latest`-style images, so this template builds the v0.3.0 release from source, verified by checksum. Media is stored on a Railway volume, and the admin login is created for you with a generated password. Sign-up is closed by default.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Web | [baranberkay96/printfilm-railway](https://github.com/baranberkay96/printfilm-railway) (branch: main) (root: /services/web) | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| Admin | [baranberkay96/printfilm-railway](https://github.com/baranberkay96/printfilm-railway) (branch: main) (root: /services/admin) | Web service |
| API | [baranberkay96/printfilm-railway](https://github.com/baranberkay96/printfilm-railway) (branch: main) (root: /services/api) | Database |
| Redis | `redis:8.2` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Web | 8080 | Port Caddy listens on; the public domain and Railway's healthcheck (/healthz) use it. |
| `PRINTFILM_API` | Web | - | Private host:port of the API service; /api/*, /static/* and /epay/notify are forwarded there. |
| `POSTGRES_DB` | Postgres | railway | Database created on first boot; PRINTFILM creates its tables here (pre-deploy and at API start). |
| `DATABASE_URL` | Postgres | - | Private connection string; the API references it. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Superuser password, generated at deploy (letters only, so it is safe inside DATABASE_URL). |
| `PORT` | Admin | 8080 | Port Caddy listens on; the public domain and Railway's healthcheck (/healthz) use it. |
| `PRINTFILM_API` | Admin | - | Private host:port of the API service; /api/* and /static/* are forwarded there. |
| `PORT` | API | 8000 | API port (one dual-stack socket on ::). Railway's healthcheck calls /api/health here. |
| `MODEL_LLM` | API | kimi-k2.6 | Default text model on the first start (upstream's Docker default); afterwards chosen in Admin -> System settings -> Models. |
| `REDIS_URL` | API | - | Redis over the private network: live progress events and password-reset tokens. |
| `SECRET_KEY` | API | (secret) | Signs logins and encrypts the saved TokenFree key; generated. Changing it signs everyone out and makes saved keys unreadable. |
| `ADMIN_EMAIL` | API | admin@example.com | Login of the admin account the pre-deploy step creates (also signs in to the studio). An invalid address falls back to admin@example.com. |
| `MODEL_IMAGE` | API | seedream-5-0-pro | Default image model on the first start (upstream's Docker default); afterwards chosen in the admin console. |
| `MODEL_VIDEO` | API | seedance-2-5 | Default video model on the first start (upstream's Docker default); afterwards chosen in the admin console. |
| `CORS_ORIGINS` | API | - | Origins allowed to call the API from a browser (both fronts are same-origin proxies; add a custom domain here if you call the API directly). |
| `DATABASE_URL` | API | - | PostgreSQL over the private network; start.sh turns it into upstream's postgresql+asyncpg / psycopg2 URLs. |
| `ADMIN_PASSWORD` | API | (secret) | Admin password, generated (12+ characters). Applied on every deploy, so a password changed in the app is reset to this value. |
| `PUBLIC_BASE_URL` | API | - | Public address of the studio (reset links, media URLs). Read on the first start only; afterwards change it in Admin -> System settings -> Site. |
| `TOKENFREE_API_KEY` | API | (secret) | Optional at deploy, needed to generate: TokenFree API key (sk-...) for scripts, images, video and voice. Can be added later in Admin -> System settings -> Models. |
| `PRINTFILM_FFMPEG_THREADS` | API | auto | FFmpeg threads per process: auto = the service's CPU limit (max 8), a number to set it, 0 = FFmpeg's own choice (host CPU count). |
| `PRINTFILM_SIGNUP_ENABLED` | API | false | true lets anyone who opens the site register. Off by default: every account generates on your TokenFree key unless billing is on. |
| `PRINTFILM_PUBLIC_MEDIA_URLS` | API | true | Hand Seedance local media as https://{web-domain}/static/... URLs while Aliyun OSS is off (needed for video from uploaded or older images). false = upstream behaviour. |
| `REDISHOST` | Redis | - | Private network hostname of the Redis service, only resolvable from services in the same environment |
| `REDISPORT` | Redis | 6379 | Port that Redis listens on |
| `REDISUSER` | Redis | default | Username for authenticating with Redis |
| `REDIS_URL` | Redis | - | Connection string for connecting to Redis using the private network |
| `REDISPASSWORD` | Redis | (secret) | Alias of REDIS_PASSWORD for clients that expect the unseparated name |
| `REDIS_PASSWORD` | Redis | (secret) | Randomly generated password for authenticating with Redis |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/api/health`
- **Volume:** `/app/static/generated`
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH --maxmemory 512mb --maxmemory-policy allkeys-lru"`
- **Volume:** `/data`

**Category:** AI/ML · **Tags:** printfilm, ai-video, short-video, short-drama, storyboard · **Languages:** Python, Dockerfile, Shell

[View on Railway →](https://railway.com/deploy/printfilm-v03-ai-short-video-and-drama-s)
