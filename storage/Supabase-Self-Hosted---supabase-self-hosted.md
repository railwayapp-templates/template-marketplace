# Deploy Supabase Self-Hosted on Railway

Full Supabase stack in one click: database, auth, storage, Studio

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/supabase-self-hosted)

## About

Supabase Self-Hosted v0.8.4 gives you a complete, open-source backend in one click on Railway: Postgres for your database, Auth for sign-in, Storage for files, Studio for managing it all, plus Realtime, REST, Edge Functions, and a connection pooler. You get the building blocks of a modern app without running servers yourself, and all services talk to each other over Railway's private network, with only the Gateway exposed to the internet.

Hosting Supabase yourself means running several services together: a Postgres database, an authentication service, a REST API, a realtime service, file storage, an image proxy, and a management UI. This template deploys them all as one stack, connects them through one Gateway, and gives you a clear starting point, without having to assemble or configure the pieces yourself. It is designed to get you running quickly, with working defaults that you can change later, and a layout that is easy to understand, to secure, and to extend.

Verified on a fresh zero-input deploy on 26 November 2026: Auth, REST, Realtime websocket, Functions CORS (preflight 204, and error responses carry CORS headers), Studio, Storage round trip, first imgproxy v4 transform, Supavisor pooled connections in both modes, and a PostgreSQL 17.6 wire check.

An upgrade-path test passed on 26 November 2026: Realtime was bumped in place from 2.143.3 to 2.148.3 and Imgproxy from 3.31.4 to 4.0.21 over seeded data, and the seeded rows, user, bucket and file all survived.

Still untested: first-day cost.

Troubleshooting: if a fresh deploy returns 401 with the Gateway's log-printed key, or the Gateway goes silent while showing Online, restart the Gateway service. The key regenerates at container start and the new key works immediately.

Browser-called functions must set their own CORS headers — Functions no longer applies a CORS filter on /functions/v1/.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | [AdeelAhmedKhan/supabase-selfhost-railway](https://github.com/AdeelAhmedKhan/supabase-selfhost-railway) | Database |
| Realtime | `supabase/realtime:v2.148.3` | Database |
| Gateway | [AdeelAhmedKhan/supabase-selfhost-railway](https://github.com/AdeelAhmedKhan/supabase-selfhost-railway) | Web service |
| REST | `postgrest/postgrest:v14.18` | Database |
| Functions | [AdeelAhmedKhan/supabase-selfhost-railway](https://github.com/AdeelAhmedKhan/supabase-selfhost-railway) | Worker |
| Storage | [AdeelAhmedKhan/supabase-selfhost-railway](https://github.com/AdeelAhmedKhan/supabase-selfhost-railway) | Worker |
| Imgproxy | `darthsim/imgproxy:v4.0.21` | Worker |
| Meta | `supabase/postgres-meta:v0.100.0` | Database |
| Supavisor | [AdeelAhmedKhan/supabase-selfhost-railway](https://github.com/AdeelAhmedKhan/supabase-selfhost-railway) | Worker |
| Auth | `supabase/gotrue:v2.197.0` | Database |
| Studio | [AdeelAhmedKhan/supabase-selfhost-railway](https://github.com/AdeelAhmedKhan/supabase-selfhost-railway) | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `JWT_EXP` | Postgres | 3600 | Lifetime in seconds for Postgres-related JWT tokens. |
| `POSTGRES_DB` | Postgres | postgres | Initial database created by Postgres on first start. |
| `POSTGRES_HOST` | Postgres | /var/run/postgresql | Socket directory Postgres listens on inside the container. |
| `POSTGRES_PORT` | Postgres | 5432 | Port Postgres listens on inside its private network. |
| `PGSODIUM_ROOT_KEY` | Postgres | - | Root key for Postgres column encryption, generated at deploy time. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password for the Postgres database, generated at deploy time. |
| `PORT` | Realtime | 4000 | Port Realtime listens on. |
| `DB_HOST` | Realtime | - | Private domain of the Postgres service. |
| `DB_NAME` | Realtime | postgres | Database name Realtime connects to. |
| `DB_PORT` | Realtime | 5432 | Port Realtime uses to connect to Postgres. |
| `DB_USER` | Realtime | (secret) | Database user Realtime connects as. |
| `APP_NAME` | Realtime | realtime | Application name for Realtime. |
| `DNS_NODES` | Realtime | '' | Official default. |
| `DB_ENC_KEY` | Realtime | - | Encryption key for Realtime database, from Realtime. |
| `ERL_AFLAGS` | Realtime | -proto_dist inet_tcp | Erlang runtime flags for Realtime. |
| `DB_PASSWORD` | Realtime | (secret) | Password Realtime uses to connect to Postgres, from Postgres. |
| `RUN_JANITOR` | Realtime | true | Whether Realtime runs the janitor process. |
| `RLIMIT_NOFILE` | Realtime | 10000 | Maximum open files limit for Realtime. |
| `API_JWT_SECRET` | Realtime | (secret) | JWT secret shared from Gateway, used to verify API tokens. |
| `SEED_SELF_HOST` | Realtime | true | Whether Realtime seeds self-host configuration. |
| `SECRET_KEY_BASE` | Realtime | (secret) | Secret key base for Realtime, generated at deploy time. |
| `METRICS_JWT_SECRET` | Realtime | (secret) | JWT secret shared from Gateway, used to verify metrics. |
| `REALTIME_DB_ENC_KEY` | Realtime | - | Encryption key for Realtime database, 16 hex characters, generated at deploy time. |
| `DB_AFTER_CONNECT_QUERY` | Realtime | SET search_path TO _realtime | Query run after Realtime connects to the database. |
| `DISABLE_HEALTHCHECK_LOGGING` | Realtime | true | Whether Realtime disables healthcheck logging. |
| `PORT` | Gateway | 8000 | Port the Gateway listens on for public traffic. |
| `AUTH_HOST` | Gateway | - | Private domain of the Auth service. |
| `META_HOST` | Gateway | - | Private domain of the Meta service. |
| `REST_HOST` | Gateway | - | Private domain of the REST service. |
| `JWT_SECRET` | Gateway | (secret) | JWT secret generated at deploy time, shared across services. |
| `STUDIO_HOST` | Gateway | - | Private domain of the Studio service. |
| `STORAGE_HOST` | Gateway | - | Private domain of the Storage service. |
| `REALTIME_HOST` | Gateway | - | Private domain of the Realtime service. |
| `FUNCTIONS_HOST` | Gateway | - | Private domain of the Functions service. |
| `DASHBOARD_PASSWORD` | Gateway | (secret) | Password for the Gateway dashboard, generated at deploy time. |
| `DASHBOARD_USERNAME` | Gateway | (secret) | Username for the Gateway dashboard. |
| `ANON_KEY_ASYMMETRIC` | Gateway | - | Empty: legacy-only mode. Asymmetric sb_ keys are an optional follow-up per official docs. |
| `SUPABASE_PUBLIC_URL` | Gateway | - | Public URL of the Supabase Gateway. |
| `SUPABASE_SECRET_KEY` | Gateway | (secret) | Empty: legacy-only mode. |
| `SUPABASE_PUBLISHABLE_KEY` | Gateway | - | Empty: legacy-only mode. |
| `SERVICE_ROLE_KEY_ASYMMETRIC` | Gateway | - | Empty: legacy-only mode. |
| `PGRST_DB_URI` | REST | - | Postgres connection string for the REST API. |
| `PGRST_DB_SCHEMAS` | REST | public,graphql_public | Database schemas exposed by the REST API. |
| `PGRST_JWT_SECRET` | REST | (secret) | JWT secret shared from Gateway, used to verify tokens. |
| `PGRST_DB_MAX_ROWS` | REST | 1000 | Maximum rows returned by a single REST query. |
| `PGRST_SERVER_HOST` | REST | :: | - |
| `PGRST_DB_ANON_ROLE` | REST | anon | Postgres role used for anonymous REST requests. |
| `PGRST_ADMIN_SERVER_HOST` | REST | localhost | Host the REST admin server listens on. |
| `PGRST_ADMIN_SERVER_PORT` | REST | 3001 | Port the REST admin server listens on. |
| `PGRST_DB_USE_LEGACY_GUCS` | REST | false | Whether to use legacy Postgres configuration settings. |
| `PGRST_APP_SETTINGS_JWT_EXP` | REST | 3600 | Lifetime in seconds for REST JWT settings. |
| `PGRST_DB_EXTRA_SEARCH_PATH` | REST | public | Extra Postgres search path for REST queries. |
| `JWT_SECRET` | Functions | (secret) | JWT secret shared from Gateway, used to verify tokens. |
| `VERIFY_JWT` | Functions | false | Whether Functions verifies JWTs on incoming requests. |
| `SUPABASE_URL` | Functions | - | Internal URL of the Supabase Gateway. |
| `SUPABASE_DB_URL` | Functions | - | Postgres connection string for Functions. |
| `SUPABASE_PUBLIC_URL` | Functions | - | Public URL of the Supabase Gateway. |
| `SUPABASE_SECRET_KEYS` | Functions | (secret) | Secret keys map for Functions, with a default empty key. |
| `SUPABASE_PUBLISHABLE_KEYS` | Functions | {"default":""} | Publishable keys map for Functions, with a default empty key. |
| `HOST` | Storage | :: | - |
| `PORT` | Storage | 5000 | - |
| `REGION` | Storage | - | Region of the Storage Bucket, from StorageBucket. |
| `TENANT_ID` | Storage | stub | Tenant ID for Storage. |
| `JWT_SECRET` | Storage | (secret) | - |
| `DATABASE_URL` | Storage | - | Postgres connection string for Storage. |
| `IMGPROXY_URL` | Storage | - | Internal URL of Imgproxy for image transformation. |
| `POSTGREST_URL` | Storage | - | Internal URL of the REST service. |
| `AUTH_JWT_SECRET` | Storage | (secret) | JWT secret shared from Gateway, used to verify tokens. |
| `FILE_SIZE_LIMIT` | Storage | 52428800 | Maximum file size in bytes for Storage uploads. |
| `STORAGE_BACKEND` | Storage | s3 | Backend used by Storage. |
| `GLOBAL_S3_BUCKET` | Storage | - | Bucket name from StorageBucket. |
| `AWS_ACCESS_KEY_ID` | Storage | - | Access key ID from StorageBucket. |
| `GLOBAL_S3_ENDPOINT` | Storage | - | S3 endpoint from StorageBucket. |
| `GLOBAL_S3_PROTOCOL` | Storage | https | Protocol for S3 connections. |
| `STORAGE_PUBLIC_URL` | Storage | - | Public URL of the Supabase Gateway for Storage. |
| `AWS_SECRET_ACCESS_KEY` | Storage | (secret) | Secret access key from StorageBucket. |
| `FILE_STORAGE_BACKEND_PATH` | Storage | /var/lib/storage | Path where Storage files are stored. |
| `S3_PROTOCOL_ACCESS_KEY_ID` | Storage | - | Access key ID for S3 protocol, generated at deploy time. |
| `GLOBAL_S3_FORCE_PATH_STYLE` | Storage | false | Whether Storage forces path-style S3 URLs. |
| `ENABLE_IMAGE_TRANSFORMATION` | Storage | true | Whether Storage enables image transformation. |
| `S3_PROTOCOL_ACCESS_KEY_SECRET` | Storage | (secret) | Secret access key for S3 protocol, generated at deploy time. |
| `REQUEST_ALLOW_X_FORWARDED_PATH` | Storage | true | Whether Storage allows X-Forwarded-Path headers. |
| `IMGPROXY_BIND` | Imgproxy | :5001 | Address and port Imgproxy listens on for image requests. |
| `IMGPROXY_USE_ETAG` | Imgproxy | true | Whether Imgproxy sends ETag headers for cached images. |
| `IMGPROXY_AUTO_WEBP` | Imgproxy | true | Whether Imgproxy automatically serves WebP images when supported. |
| `IMGPROXY_MAX_SRC_RESOLUTION` | Imgproxy | 16.8 | Maximum resolution in megapixels for source images. |
| `IMGPROXY_LOCAL_FILESYSTEM_ROOT` | Imgproxy | / | Root directory Imgproxy uses for local files. |
| `PG_META_HOST` | Meta | :: | - |
| `PG_META_PORT` | Meta | 8080 | Port the Postgres Meta API listens on. |
| `PG_META_DB_HOST` | Meta | - | Private domain of the Postgres service. |
| `PG_META_DB_NAME` | Meta | postgres | Database name Meta connects to. |
| `PG_META_DB_PORT` | Meta | 5432 | Port Meta uses to connect to Postgres. |
| `PG_META_DB_USER` | Meta | (secret) | Database user Meta connects as. |
| `PG_META_CRYPTO_KEY` | Meta | - | Encryption key for Postgres Meta, generated at deploy time. |
| `PG_META_DB_PASSWORD` | Meta | (secret) | Password Meta uses to connect to Postgres, from Postgres. |
| `PORT` | Supavisor | 4000 | Port Supavisor listens on. |
| `REGION` | Supavisor | local | Region label for Supavisor. |
| `ERL_AFLAGS` | Supavisor | -proto_dist inet_tcp | Erlang runtime flags for Supavisor. |
| `POSTGRES_DB` | Supavisor | postgres | Database name Supavisor connects to. |
| `DATABASE_URL` | Supavisor | - | Postgres connection string for Supavisor. |
| `DB_POOL_SIZE` | Supavisor | 5 | Database pool size for Supavisor. |
| `POSTGRES_HOST` | Supavisor | - | Private domain of the Postgres service. |
| `POSTGRES_PORT` | Supavisor | 5432 | Port Supavisor uses to connect to Postgres. |
| `VAULT_ENC_KEY` | Supavisor | - | Encryption key for Supavisor vault, 64 characters, generated at deploy time. |
| `API_JWT_SECRET` | Supavisor | (secret) | JWT secret shared from Gateway, used to verify API tokens. |
| `SECRET_KEY_BASE` | Supavisor | (secret) | Secret key base shared from Realtime. |
| `CLUSTER_POSTGRES` | Supavisor | true | Whether Supavisor clusters Postgres. |
| `POOLER_POOL_MODE` | Supavisor | transaction | Pool mode for the Supavisor pooler. |
| `POOLER_TENANT_ID` | Supavisor | supabase | Tenant ID for the Supavisor pooler. |
| `POSTGRES_PASSWORD` | Supavisor | (secret) | Password Supavisor uses to connect to Postgres, from Postgres. |
| `METRICS_JWT_SECRET` | Supavisor | (secret) | JWT secret shared from Gateway, used to verify metrics. |
| `POOLER_MAX_CLIENT_CONN` | Supavisor | 100 | Maximum client connections for the Supavisor pooler. |
| `POOLER_URL_TRANSACTION` | Supavisor | - | Transaction pooler connection string for Supavisor. |
| `POOLER_DEFAULT_POOL_SIZE` | Supavisor | 20 | Default pool size for the Supavisor pooler. |
| `GOTRUE_JWT_AUD` | Auth | authenticated | JWT audience for Auth tokens. |
| `GOTRUE_JWT_EXP` | Auth | 3600 | Lifetime in seconds for Auth JWTs. |
| `GOTRUE_API_HOST` | Auth | 0.0.0.0 | Host the Auth API listens on. |
| `GOTRUE_API_PORT` | Auth | 9999 | Port the Auth API listens on. |
| `GOTRUE_SITE_URL` | Auth | - | Public site URL for Auth. |
| `API_EXTERNAL_URL` | Auth | - | Public external URL for the Auth API. |
| `GOTRUE_DB_DRIVER` | Auth | postgres | Database driver used by Auth. |
| `GOTRUE_SMTP_HOST` | Auth | - | Empty until SMTP is configured. |
| `GOTRUE_SMTP_PORT` | Auth | - | Empty until SMTP is configured. |
| `GOTRUE_SMTP_USER` | Auth | (secret) | - |
| `GOTRUE_JWT_SECRET` | Auth | (secret) | JWT secret shared from Gateway. |
| `GOTRUE_DISABLE_SIGNUP` | Auth | false | - |
| `GOTRUE_URI_ALLOW_LIST` | Auth | - | Empty by default. Add your app URLs here (comma separated) when you connect an app. |
| `GOTRUE_JWT_ADMIN_ROLES` | Auth | service_role | - |
| `GOTRUE_SMS_AUTOCONFIRM` | Auth | false | - |
| `GOTRUE_MAILER_AUTOCONFIRM` | Auth | true | Whether Auth auto-confirms emailed accounts. |
| `GOTRUE_EXTERNAL_EMAIL_ENABLED` | Auth | true | Whether external email sign-in is enabled. |
| `GOTRUE_EXTERNAL_PHONE_ENABLED` | Auth | false | Whether phone sign-in is enabled. |
| `GOTRUE_JWT_DEFAULT_GROUP_NAME` | Auth | authenticated | Default group name for Auth JWTs. |
| `GOTRUE_EXTERNAL_ANONYMOUS_USERS_ENABLED` | Auth | false | - |
| `PORT` | Studio | 3000 | Port Studio listens on. |
| `HOSTNAME` | Studio | :: | Host Studio listens on. |
| `JWT_SECRET` | Studio | (secret) | - |
| `POSTGRES_DB` | Studio | postgres | Database name Studio connects to. |
| `SUPABASE_URL` | Studio | - | Internal URL of the Supabase Gateway. |
| `POSTGRES_HOST` | Studio | - | Private domain of the Postgres service. |
| `POSTGRES_PORT` | Studio | 5432 | Port Studio uses to connect to Postgres. |
| `OPENAI_API_KEY` | Studio | (secret) | Optional. Leave empty unless you want Studio's AI features. |
| `AUTH_JWT_SECRET` | Studio | (secret) | JWT secret shared from Gateway, used to verify tokens. |
| `PGRST_DB_SCHEMAS` | Studio | public,graphql_public | Database schemas exposed in Studio. |
| `PGRST_DB_MAX_ROWS` | Studio | 1000 | Maximum rows returned by a single Studio query. |
| `POSTGRES_PASSWORD` | Studio | (secret) | Password Studio uses to connect to Postgres, from Postgres. |
| `PG_META_CRYPTO_KEY` | Studio | - | Encryption key shared from Meta. |
| `STUDIO_PG_META_URL` | Studio | - | Internal URL of the Meta service for Studio. |
| `SUPABASE_PUBLIC_URL` | Studio | - | Public URL of the Supabase Gateway. |
| `SUPABASE_SECRET_KEY` | Studio | (secret) | Empty: legacy-only mode. |
| `DEFAULT_PROJECT_NAME` | Studio | Default Project | Default project name shown in Studio. |
| `POSTGRES_USER_READ_WRITE` | Studio | postgres | Read-write database user for Studio. |
| `SUPABASE_PUBLISHABLE_KEY` | Studio | - | Empty: legacy-only mode. |
| `DEFAULT_ORGANIZATION_NAME` | Studio | Default Organization | Default organization name shown in Studio. |
| `ENABLED_FEATURES_LOGS_ALL` | Studio | false | Whether Studio enables all log features. |
| `PGRST_DB_EXTRA_SEARCH_PATH` | Studio | public | Extra Postgres search path for Studio. |
| `SNIPPETS_MANAGEMENT_FOLDER` | Studio | /app/snippets | Folder Studio uses to manage snippets. |
| `EDGE_FUNCTIONS_MANAGEMENT_FOLDER` | Studio | /app/edge-functions | Folder Studio uses to manage edge functions. |

## Configuration

- **Volume:** `/var/lib/postgresql`
- **Networking:** Public domain with automatic HTTPS
- **Start command:** `postgrest`
- **Volume:** `/app/snippets`

**Category:** Storage · **Languages:** Shell, TypeScript, PLpgSQL, Dockerfile, Smarty, Elixir

[View on Railway →](https://railway.com/deploy/supabase-self-hosted)
