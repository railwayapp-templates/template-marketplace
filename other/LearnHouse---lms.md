# Deploy LearnHouse on Railway

Open-source LMS for online courses, assignments, certificates and community

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/lms)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/new/template/lms?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=learnhouse)

[LearnHouse](https://github.com/learnhouse/learnhouse) is an open-source learning platform (LMS) for publishing online courses. Courses are built from chapters and activities: rich pages written in a collaborative block editor, videos, documents, and assignments with grading. Learners sign up, follow their progress and earn certificates. Around the courses come communities with discussions, podcasts, learning paths, user groups and roles, and a branded home page for your school. This template runs LearnHouse 1.4.5 on Railway with Postgres (with pgvector), Redis, course files on a persistent volume, and your organization and first admin set up on boot.

Deploy, wait for the green check (the first boot creates the database, which takes about a minute), and open the Railway domain. Sign in with `LEARNHOUSE_INITIAL_ADMIN_EMAIL` (set it to your email before deploying) and the generated `LEARNHOUSE_INITIAL_ADMIN_PASSWORD`, both on the LearnHouse service's Variables tab. Change the password in your account settings afterwards; the variables are only used on the first boot. Then open the dashboard to rename your organization, add a logo and create your first course.

**Who can sign up:** anyone can create a learner account from the sign-up page, which is what a public course site wants. For a private academy, switch the organization to invite-only in the dashboard's member settings and send invite links.

**Your data:** courses, users and progress are in the Postgres service. Uploaded videos, images, documents and other course files are on the LearnHouse volume at `/data/content`. Redeploys, restarts and upgrades keep both. Grow the volume in the service's settings if you host many videos.

**Custom domain:** add it under the LearnHouse service's Settings > Networking (port 80), set `LEARNHOUSE_DOMAIN=learn.example.com`, and redeploy. Every URL the app uses (links, sign-in, live editing, CORS) follows that one variable.

**Email:** sign-up confirmations and password resets need an email provider. Set `LEARNHOUSE_EMAIL_PROVIDER=smtp` with `LEARNHOUSE_SMTP_HOST`, `LEARNHOUSE_SMTP_PORT`, `LEARNHOUSE_SMTP_USERNAME`, `LEARNHOUSE_SMTP_PASSWORD` and `LEARNHOUSE_SYSTEM_EMAIL_ADDRESS`, or `LEARNHOUSE_RESEND_API_KEY` for Resend.

**AI features:** course and quiz generation and the learning assistant need `LEARNHOUSE_IS_AI_ENABLED=true` and an API key (`LEARNHOUSE_GEMINI_API_KEY`, or `LEARNHOUSE_AI_PROVIDER` with `LEARNHOUSE_AI_API_KEY`). They are off by default.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| LearnHouse | [two-workspaces/learnhouse](https://github.com/two-workspaces/learnhouse) | Web service |
| Redis | `redis:8.10.3-alpine` | Database |
| Postgres | `pgvector/pgvector:0.8.7-pg16` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | LearnHouse | 80 | Port LearnHouse serves on; the Railway domain points here. Leave it at 80. |
| `NEXTAUTH_SECRET` | LearnHouse | (secret) | Encrypts web sessions. Generated; keep it secret. |
| `LEARNHOUSE_DOMAIN` | LearnHouse | - | Host name people open LearnHouse at. Set it to your custom domain (learn.example.com) when you add one; every URL follows it. |
| `COLLAB_INTERNAL_KEY` | LearnHouse | - | Shared key between the API and the live collaboration server. Generated; keep it secret. |
| `LEARNHOUSE_REDIS_URL` | LearnHouse | - | Redis for the collaboration server, over the private network; leave as is. |
| `LEARNHOUSE_INITIAL_ORG_NAME` | LearnHouse | My Academy | Name of your school or organization, set on the first boot; rename it later in the dashboard. |
| `LEARNHOUSE_INITIAL_ORG_SLUG` | LearnHouse | default | Short id of the organization used in its URLs, set on the first boot. Leave it as is unless you know you need another. |
| `LEARNHOUSE_AUTH_JWT_SECRET_KEY` | LearnHouse | (secret) | Signs sign-in tokens. Generated; keep it secret. |
| `LEARNHOUSE_INITIAL_ADMIN_EMAIL` | LearnHouse | admin@example.com | Email of the first admin, created on the first boot. Change it to yours before deploying. |
| `LEARNHOUSE_SQL_CONNECTION_STRING` | LearnHouse | - | Postgres over the private network; leave as is. |
| `LEARNHOUSE_INITIAL_ADMIN_PASSWORD` | LearnHouse | (secret) | Generated password for the first admin; copy it from here to sign in, then change it in LearnHouse. |
| `LEARNHOUSE_REDIS_CONNECTION_STRING` | LearnHouse | - | Redis for the API, over the private network; leave as is. |
| `REDIS_PASSWORD` | Redis | (secret) | Generated Redis password |
| `POSTGRES_DB` | Postgres | learnhouse | Database name |
| `POSTGRES_USER` | Postgres | (secret) | Database user |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Generated database password |

## Configuration

- **Healthcheck:** `/api/v1/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`
- **Start command:** `/bin/sh -c "chown -R redis:redis /data && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --appendonly yes"`
- **Volume:** `/var/lib/postgresql/data`

**Category:** Other · **Languages:** Shell, Python, Dockerfile

[View on Railway →](https://railway.com/deploy/lms)
