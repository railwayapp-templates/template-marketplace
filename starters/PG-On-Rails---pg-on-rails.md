# Deploy PG On Rails on Railway

"PG On Rails" | Self-hosted Supabase. Amazing developer experience.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/pg-on-rails)

## About

PG On Rails is a passion project that combines two of my favourite things: Supabase and Railway! It is **local-first** and is a joy to build Supabase applications with. It is a monorepo with one directory per service, and is designed for the modern deployment pattern of **watch paths.**

My longterm vision is to make PG On Rails *the best strategy for bootstrapping, building and self-hosting Supabase.*

Please visit the official [GitHub repo](https://github.com/BenIsenstein/pgonrails) to view GIFs of the deployment process.

You can now deploy and setup PG On Rails completely **hands-free**! With a single shell command, accomplish every step from the manual setup in minutes without lifting a finger. Simply run the following command on a Linux, MacOS or WSL terminal:

bash &lt;(curl -fsSL https://raw.githubusercontent.com/BenIsenstein/pgonrails-cli/main/start.sh)

For the manual tutorial, continue reading!

To deploy this template, only 3 environment variables need to be configured. Please visit the Supabase self-hosting tool to generate a JWT secret and keys, and input them when prompted into the `Postgres` service.

You can use your deployment as a remote backend only, or you can practice truly local-first development by running your project on your machine. To do this, you'll need to eject the project and clone your newly forked GitHub repo.

Whether remote or local, you'll be able to use the Supabase Studio dashboard right away, by copying the `DASHBOARD_PASSWORD` variable from the Envoy service. Visit the public url for Envoy, and log in with user `pgonrails` and the password.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Envoy | [BenIsenstein/pgonrails](https://github.com/BenIsenstein/pgonrails) (root: /envoy) | Web service |
| Supabase Realtime | [BenIsenstein/pgonrails](https://github.com/BenIsenstein/pgonrails) (root: /realtime) | Worker |
| PgBouncer | [BenIsenstein/pgonrails](https://github.com/BenIsenstein/pgonrails) (root: /pgbouncer) | TCP service |
| Supabase Auth | [BenIsenstein/pgonrails](https://github.com/BenIsenstein/pgonrails) (root: /auth) | Worker |
| imgproxy | [BenIsenstein/pgonrails](https://github.com/BenIsenstein/pgonrails) (root: /imgproxy) | Worker |
| RustFS Bucket Init | `rustfs/rc:v0.1.38` | Worker |
| Supabase Studio | [BenIsenstein/pgonrails](https://github.com/BenIsenstein/pgonrails) (root: /studio) | Worker |
| Site | [BenIsenstein/pgonrails](https://github.com/BenIsenstein/pgonrails) (root: /site) | Web service |
| Postgres Meta | [BenIsenstein/pgonrails](https://github.com/BenIsenstein/pgonrails) (root: /meta) | Worker |
| Postgres | [BenIsenstein/pgonrails](https://github.com/BenIsenstein/pgonrails) (root: /db) | Database |
| PostgREST | [BenIsenstein/pgonrails](https://github.com/BenIsenstein/pgonrails) (root: /rest) | Worker |
| Supabase Storage | [BenIsenstein/pgonrails](https://github.com/BenIsenstein/pgonrails) (root: /storage) | Worker |
| Edge Functions | [BenIsenstein/pgonrails](https://github.com/BenIsenstein/pgonrails) (root: /functions) | Worker |
| RustFS | [BenIsenstein/pgonrails](https://github.com/BenIsenstein/pgonrails) (root: /rustfs) | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Envoy | 8000 | All PG On Rails services declare PORT to standardize building urls within the Railway private network. |
| `ANON_KEY` | Envoy | - | Anon JWT, validated at the gateway. |
| `AUTH_HOST` | Envoy | - | Auth host for routing. |
| `AUTH_PORT` | Envoy | - | Auth port for routing. |
| `META_HOST` | Envoy | - | PG Meta host for routing. |
| `META_PORT` | Envoy | - | PG Meta port for routing. |
| `REST_HOST` | Envoy | - | REST host for routing. |
| `REST_PORT` | Envoy | - | REST port for routing. |
| `STUDIO_HOST` | Envoy | - | Studio host for routing. |
| `STUDIO_PORT` | Envoy | - | Studio port for routing. |
| `STORAGE_HOST` | Envoy | - | Storage host for routing. |
| `STORAGE_PORT` | Envoy | - | Storage port for routing. |
| `REALTIME_HOST` | Envoy | - | Realtime host for routing. |
| `REALTIME_PORT` | Envoy | - | Realtime port for routing. |
| `FUNCTIONS_HOST` | Envoy | - | Functions host for routing. |
| `FUNCTIONS_PORT` | Envoy | - | Functions port for routing. |
| `SERVICE_ROLE_KEY` | Envoy | - | Service-role JWT, validated at the gateway. |
| `DASHBOARD_PASSWORD` | Envoy | (secret) | Password to access Supabase Studio (basic auth at the gateway). |
| `DASHBOARD_USERNAME` | Envoy | (secret) | Username to access Supabase Studio (basic auth at the gateway). |
| `ANON_KEY_ASYMMETRIC` | Envoy | - | ES256 anon JWT, owned by Postgres. |
| `SUPABASE_PUBLIC_URL` | Envoy | - | Public URL of the API gateway, referenced by every service that needs it. |
| `SUPABASE_SECRET_KEY` | Envoy | (secret) | Opaque secret key, owned by Postgres. |
| `SUPABASE_PRIVATE_URL` | Envoy | - | Private-network URL of the API gateway, referenced by services that call Supabase internally. |
| `SUPABASE_PUBLISHABLE_KEY` | Envoy | - | Opaque publishable key, owned by Postgres. |
| `SERVICE_ROLE_KEY_ASYMMETRIC` | Envoy | - | ES256 service-role JWT, owned by Postgres. |
| `PORT` | Supabase Realtime | 4000 | All PG On Rails services declare PORT to standardize building urls within the Railway private network. |
| `DB_HOST` | Supabase Realtime | - | Private network host for Postgres. |
| `DB_NAME` | Supabase Realtime | - | Database name within the Postgres server. |
| `DB_PORT` | Supabase Realtime | - | Port that Postgres can be accessed at. |
| `DB_USER` | Supabase Realtime | (secret) | Postgres role to access the DB as. |
| `APP_NAME` | Supabase Realtime | realtime | Realtime server name. |
| `WAIT_HOST` | Supabase Realtime | - | Host the pre-deploy command waits for before this service starts. |
| `WAIT_PORT` | Supabase Realtime | - | Port the pre-deploy command waits for before this service starts. |
| `DB_ENC_KEY` | Supabase Realtime | - | Key used to encrypt sensitive fields in _realtime.tenants and _realtime.extensions tables. |
| `ERL_AFLAGS` | Supabase Realtime | -proto_dist inet6_tcp | Set to either "-proto_dist inet_tcp" or "-proto_dist inet6_tcp" depending on whether or not your network uses IPv4 or IPv6, respectively. |
| `DB_PASSWORD` | Supabase Realtime | (secret) | Postgres password for DB user. |
| `RUN_JANITOR` | Supabase Realtime | true | Do you want to janitor tasks to run |
| `API_JWT_JWKS` | Supabase Realtime | - | JWKS for token verification, owned by Postgres. |
| `RLIMIT_NOFILE` | Supabase Realtime | 10000 | Maximum number of concurrent open network connections or open files. |
| `API_JWT_SECRET` | Supabase Realtime | (secret) | Project JWT secret. |
| `RELEASE_COOKIE` | Supabase Realtime | - | Erlang cookie. Leave empty for a single node: the entrypoint generates one on start. Set the same value on every node only when clustering. |
| `SEED_SELF_HOST` | Supabase Realtime | true | Create a tenant for self-hosting on startup. |
| `SECRET_KEY_BASE` | Supabase Realtime | (secret) | Secret used by the server to sign cookies. |
| `GEN_RPC_SOCKET_IP` | Supabase Realtime | 127.0.0.1 | Binds the internal gen_rpc listener to loopback: a single node has no cluster peers. |
| `CLUSTER_STRATEGIES` | Supabase Realtime | - | Cluster peer discovery, disabled (empty) for a single node. |
| `METRICS_JWT_SECRET` | Supabase Realtime | (secret) | JWT secret used to authenticate requests to the metrics endpoint. |
| `SELF_HOST_TENANT_NAME` | Supabase Realtime | supabase-realtime | Realtime tenant name for self-hosting. MUST MATCH THE SUBDOMAIN OF THIS SERVICE AS IT APPEARS IN THE RAILWAY PRIVATE NETWORK. This service was named "Supabase Realtime" in the project so that it will automatically deploy with the url of "supabase-realtime.railway.internal" in the private network. |
| `DB_AFTER_CONNECT_QUERY` | Supabase Realtime | SET search_path TO _realtime | DB query to run on connect. |
| `DISABLE_HEALTHCHECK_LOGGING` | Supabase Realtime | true | Silence healthcheck request logs. |
| `PORT` | PgBouncer | 5432 | All PG On Rails services declare PORT to standardize building urls within the Railway private network. |
| `DB_HOST` | PgBouncer | - | Private network host for Postgres. |
| `DB_NAME` | PgBouncer | - | Database PgBouncer pools, owned by Postgres. |
| `DB_PORT` | PgBouncer | - | Port that Postgres listens at. |
| `DB_USER` | PgBouncer | (secret) | The Postgres role that PgBouncer connects to Postgres as before executing client transactions. |
| `AUTH_TYPE` | PgBouncer | scram-sha-256 | The Postgres password encryption type that PgBouncer should use to authenticate connecting clients. This must be "scram-sha-256" because that's how Supabase Postgres encrypts passwords. |
| `POOL_MODE` | PgBouncer | transaction | Postgres connection pool mode. Options are "session", "transaction" and "statement" |
| `AUTH_QUERY` | PgBouncer | SELECT * FROM pgbouncer.get_auth($1) | The query that PgBouncer uses to authenticate connecting clients within Postgres. The pgbouncer.get_auth() function is created within the Postgres DB automatically. |
| `ADMIN_USERS` | PgBouncer | pgbouncer | Only the pgbouncer role may use the admin console. |
| `DB_PASSWORD` | PgBouncer | (secret) | Postgres password for DB user. |
| `LISTEN_ADDR` | PgBouncer | * | Defines the network interface that the server binds to when it starts. |
| `LISTEN_PORT` | PgBouncer | - | The port that PgBouncer listens at. |
| `STATS_USERS` | PgBouncer | pgbouncer | Only the pgbouncer role may read pool stats. |
| `MAX_CLIENT_CONN` | PgBouncer | 100 | The maximum number of client connections that PgBouncer will accept simultaneously. |
| `DEFAULT_POOL_SIZE` | PgBouncer | 20 | The number of server connections that PgBouncer maintains per database in its pool. |
| `IGNORE_STARTUP_PARAMETERS` | PgBouncer | extra_float_digits,search_path | In transaction mode PgBouncer 1.26 can leak search_path between clients (pgbouncer#1635); ignore it instead. |
| `PGBOUNCER_PUBLIC_CONNECTION_STRING` | PgBouncer | - | Public connection string to access the connection pooler. |
| `PORT` | Supabase Auth | 9999 | All PG On Rails services declare PORT to standardize building urls within the Railway private network. |
| `WAIT_HOST` | Supabase Auth | - | Host the pre-deploy command waits for before this service starts. |
| `WAIT_PORT` | Supabase Auth | - | Port the pre-deploy command waits for before this service starts. |
| `GOTRUE_JWT_AUD` | Supabase Auth | authenticated | the "aud" key on every JWT payload. |
| `GOTRUE_JWT_EXP` | Supabase Auth | - | Time before refreshing sessions. Default one hour. |
| `GOTRUE_API_HOST` | Supabase Auth | :: | Defines the network interface that the server binds to when it starts. |
| `GOTRUE_API_PORT` | Supabase Auth | - | The port that Auth listens at. |
| `GOTRUE_JWT_KEYS` | Supabase Auth | - | Signing keys, owned by Postgres. |
| `GOTRUE_SITE_URL` | Supabase Auth | - | Public url for site for Auth redirects. |
| `API_EXTERNAL_URL` | Supabase Auth | - | Public url of the Auth API (via Envoy), used for redirects. |
| `GOTRUE_DB_DRIVER` | Supabase Auth | postgres | Must be "postgres". |
| `GOTRUE_SMTP_HOST` | Supabase Auth | - | SMTP server for transactional emails, e.g. smtp.gmail.com. Leave empty to disable email. |
| `GOTRUE_SMTP_PASS` | Supabase Auth | - | SMTP password for authentication with the server. |
| `GOTRUE_SMTP_PORT` | Supabase Auth | 587 | The port your SMTP provider listens at. |
| `GOTRUE_SMTP_USER` | Supabase Auth | (secret) | SMTP user for authentication with the server. |
| `GOTRUE_JWT_ISSUER` | Supabase Auth | - | Issuer claim on JWTs minted by Auth. |
| `GOTRUE_JWT_SECRET` | Supabase Auth | (secret) | Project JWT secret. |
| `GOTRUE_DISABLE_SIGNUP` | Supabase Auth | false | Set to "true" to disable new user sign-ups. |
| `GOTRUE_URI_ALLOW_LIST` | Supabase Auth | - | Extra redirect URLs allowed after sign-in, comma-separated. |
| `GOTRUE_DB_DATABASE_URL` | Supabase Auth | - | Postgres connection string. |
| `GOTRUE_JWT_ADMIN_ROLES` | Supabase Auth | service_role | Admin role to include in service_role JWTs. |
| `GOTRUE_SMS_AUTOCONFIRM` | Supabase Auth | false | Confirm phone sign-ups without an SMS OTP. |
| `GOTRUE_DB_MAX_POOL_SIZE` | Supabase Auth | 10 | Maximum database connections. With GOTRUE_DB_MAX_IDLE_POOL_SIZE, keeps Auth from opening a new connection for every query. |
| `GOTRUE_SMTP_ADMIN_EMAIL` | Supabase Auth | - | Email address to receive troubleshooting emails. |
| `GOTRUE_SMTP_SENDER_NAME` | Supabase Auth | PG On Rails | Sender name on transactional emails. |
| `GOTRUE_MAILER_AUTOCONFIRM` | Supabase Auth | true | Set to "true" to disable emails, which can be useful in development. Set to "false" to require email confirmations. NOTE - SMTP traffic on Railway is only allowed for the Pro Plan and above. |
| `GOTRUE_DB_CONN_MAX_IDLE_TIME` | Supabase Auth | 1s | Maximum time a database connection may sit idle before being closed (Go duration). Closes connections Postgres dropped so Auth doesn't fail requests after a database restart. |
| `GOTRUE_DB_MAX_IDLE_POOL_SIZE` | Supabase Auth | 10 | Idle database connections kept open for reuse. |
| `GOTRUE_MAILER_EXTERNAL_HOSTS` | Supabase Auth | - | Auth should expect requests from these hosts. |
| `GOTRUE_EXTERNAL_EMAIL_ENABLED` | Supabase Auth | true | Allow email sign-up and sign-in. |
| `GOTRUE_EXTERNAL_PHONE_ENABLED` | Supabase Auth | false | Allow phone sign-up and sign-in (requires an SMS provider). |
| `GOTRUE_JWT_DEFAULT_GROUP_NAME` | Supabase Auth | authenticated | The default role that is given to users in their access token after authentication. Used by Postgres for row-level-security (RLS). |
| `GOTRUE_MAILER_URLPATHS_INVITE` | Supabase Auth | /auth/v1/verify | Where to redirect users from emails. Relative path within the Envoy API gateway. |
| `GOTRUE_MAILER_TEMPLATES_INVITE` | Supabase Auth | - | Invite email template. |
| `AUTH_LOCAL_MAILER_TEMPLATES_URL` | Supabase Auth | http://localhost:8080 | Local path within the Auth docker container to fetch email templates. |
| `GOTRUE_MAILER_URLPATHS_RECOVERY` | Supabase Auth | /auth/v1/verify | Where to redirect users from emails. Relative path within the Envoy API gateway. |
| `GOTRUE_MAILER_TEMPLATES_RECOVERY` | Supabase Auth | - | Forgot password email template. |
| `GOTRUE_MAILER_TEMPLATES_MAGIC_LINK` | Supabase Auth | - | Magic link signin email template. |
| `GOTRUE_MAILER_URLPATHS_CONFIRMATION` | Supabase Auth | /auth/v1/verify | Where to redirect users from emails. Relative path within the Envoy API gateway. |
| `GOTRUE_MAILER_URLPATHS_EMAIL_CHANGE` | Supabase Auth | /auth/v1/verify | Where to redirect users from emails. Relative path within the Envoy API gateway. |
| `GOTRUE_MAILER_TEMPLATES_CONFIRMATION` | Supabase Auth | - | Confirm signup email template. |
| `GOTRUE_MAILER_TEMPLATES_EMAIL_CHANGE` | Supabase Auth | - | Email change email template. |
| `GOTRUE_EXTERNAL_ANONYMOUS_USERS_ENABLED` | Supabase Auth | false | Allow anonymous sign-ins. |
| `GOTRUE_MAILER_SUBJECTS_REAUTHENTICATION` | Supabase Auth | Your One-Time Passcode | The default subject for the OTP email is cringe and needs to be overridden. |
| `GOTRUE_MAILER_TEMPLATES_REAUTHENTICATION` | Supabase Auth | - | Password change OTP template. |
| `GOTRUE_MAILER_TEMPLATES_EMAIL_CHANGED_NOTIFICATION` | Supabase Auth | - | Email changed notification email template. |
| `GOTRUE_MAILER_TEMPLATES_PHONE_CHANGED_NOTIFICATION` | Supabase Auth | - | Phone changed notification email template. |
| `GOTRUE_MAILER_TEMPLATES_IDENTITY_LINKED_NOTIFICATION` | Supabase Auth | - | Identity linked notification email template. |
| `GOTRUE_MAILER_TEMPLATES_PASSWORD_CHANGED_NOTIFICATION` | Supabase Auth | (secret) | Password changed notification email template. |
| `GOTRUE_MAILER_TEMPLATES_IDENTITY_UNLINKED_NOTIFICATION` | Supabase Auth | - | Identity unlinked notification email template. |
| `GOTRUE_MAILER_TEMPLATES_MFA_FACTOR_ENROLLED_NOTIFICATION` | Supabase Auth | - | MFA factor enrolled notification email template. |
| `GOTRUE_SECURITY_UPDATE_PASSWORD_REQUIRE_REAUTHENTICATION` | Supabase Auth | (secret) | When set to "true", when a user hasn't manually signed in for 24 hours, in order to change their password, they must provide a OTP from their email or phone. |
| `GOTRUE_MAILER_TEMPLATES_MFA_FACTOR_UNENROLLED_NOTIFICATION` | Supabase Auth | - | MFA factor unenrolled notification email template. |
| `PORT` | imgproxy | 5001 | All PG On Rails services declare PORT to standardize building urls within the Railway private network. |
| `IMGPROXY_BIND` | imgproxy | - | Defines the network interface and port that the server bind to when it starts. |
| `IMGPROXY_USE_S3` | imgproxy | true | Use S3-compatible storage to read images before transforming them. |
| `AWS_ACCESS_KEY_ID` | imgproxy | - | S3 id. |
| `IMGPROXY_USE_ETAG` | imgproxy | false | Enable or disable the use of ETag HTTP headers when serving images through the proxy. |
| `IMGPROXY_AUTO_WEBP` | imgproxy | true | Enable WebP support detection. When the file extension is omitted in the imgproxy URL and browser supports WebP, imgproxy will use it as the resulting format. |
| `IMGPROXY_S3_ENDPOINT` | imgproxy | - | URL for S3-compatible storage. |
| `AWS_SECRET_ACCESS_KEY` | imgproxy | (secret) | S3 secret. |
| `IMGPROXY_FORMAT_QUALITY` | imgproxy | jpeg=80,avif=62,webp=80 | Output quality per format, matching the Supabase CLI. |
| `IMGPROXY_JPEG_PROGRESSIVE` | imgproxy | true | Enables progressive JPEG compression. |
| `IMGPROXY_MAX_SRC_FILE_SIZE` | imgproxy | 52428800 | Maximum source file size in bytes. |
| `IMGPROXY_MAX_SRC_RESOLUTION` | imgproxy | 16.8 | Maximum source resolution in megapixels; all frames of an animation count. |
| `IMGPROXY_MAX_ANIMATION_FRAMES` | imgproxy | 150 | Maximum frames kept from an animation. |
| `IMGPROXY_IGNORE_SSL_VERIFICATION` | imgproxy | true | Disable SSL verification, so imgproxy can be used in an environment with self-signed SSL certificates. |
| `S3_ID` | RustFS Bucket Init | - | S3 access key id. |
| `S3_SECRET` | RustFS Bucket Init | (secret) | S3 secret access key. |
| `RUSTFS_HOST` | RustFS Bucket Init | - | RustFS private host. |
| `RUSTFS_PORT` | RustFS Bucket Init | - | RustFS S3 port. |
| `STORAGE_S3_BUCKET` | RustFS Bucket Init | - | Bucket to create if missing. |
| `PORT` | Supabase Studio | 3000 | All PG On Rails services declare PORT to standardize building urls within the Railway private network. |
| `HOSTNAME` | Supabase Studio | :: | Defines the network interface that the server binds to when it starts. |
| `POSTGRES_DB` | Supabase Studio | - | DB name within Postgres. |
| `SUPABASE_URL` | Supabase Studio | - | Private url of the Envoy API gateway. |
| `IS_DEPLOYMENT` | Supabase Studio | true | Build arg: bake a read-only copy of functions/functions into the image so the Edge Functions page works without the local bind mount. Fetched from GIT_SOURCE_REPO@GIT_SOURCE_REF, defaulting to the repo and commit Railway is building. |
| `POSTGRES_HOST` | Supabase Studio | - | DB private network host. |
| `POSTGRES_PORT` | Supabase Studio | - | DB port. |
| `GIT_SOURCE_REF` | Supabase Studio | - | Build arg: commit, branch or tag to fetch edge functions from. Leave empty to use the commit Railway is building. |
| `OPENAI_API_KEY` | Supabase Studio | (secret) | API key to use the AI assistant in Supabase Studio, billed to your OpenAI account. |
| `AUTH_JWT_SECRET` | Supabase Studio | (secret) | Project JWT secret. |
| `GIT_SOURCE_REPO` | Supabase Studio | - | Build arg: git URL to fetch edge functions from. Leave empty to use the repo Railway builds from. For a private repo, use a URL with a read-only token. |
| `PGRST_DB_SCHEMAS` | Supabase Studio | - | Schemas exposed by the REST API, owned by PostgREST. |
| `PGRST_DB_MAX_ROWS` | Supabase Studio | - | Shown in the Data API settings, owned by PostgREST. |
| `POSTGRES_PASSWORD` | Supabase Studio | (secret) | Postgres password for DB superuser. |
| `SUPABASE_ANON_KEY` | Supabase Studio | - | Project anon key. |
| `PG_META_CRYPTO_KEY` | Supabase Studio | - | Encryption key for securing connection strings between Studio and Postgres Meta. |
| `STUDIO_PG_META_URL` | Supabase Studio | - | Private url for Postgres Meta. |
| `SUPABASE_PUBLIC_URL` | Supabase Studio | - | Public url of the Envoy API gateway. |
| `SUPABASE_SECRET_KEY` | Supabase Studio | (secret) | Opaque secret key, owned by Postgres. |
| `DEFAULT_PROJECT_NAME` | Supabase Studio | PG On Rails | Project name which appears in the browser tab for Supabase Studio. |
| `SUPABASE_SERVICE_KEY` | Supabase Studio | - | Project service role key. |
| `POSTGRES_USER_READ_WRITE` | Supabase Studio | postgres | Role Studio uses for read-write SQL. |
| `SUPABASE_PUBLISHABLE_KEY` | Supabase Studio | - | Opaque publishable key, owned by Postgres. |
| `DEFAULT_ORGANIZATION_NAME` | Supabase Studio | My Org | Organization name which appears in the browser tab for Supabase Studio |
| `ENABLED_FEATURES_LOGS_ALL` | Supabase Studio | false | Not using Logflare analytics on Railway |
| `PGRST_DB_EXTRA_SEARCH_PATH` | Supabase Studio | - | Shown in the Data API settings, owned by PostgREST. |
| `SNIPPETS_MANAGEMENT_FOLDER` | Supabase Studio | /app/snippets | Local filepath in the container for SQL snippets |
| `EDGE_FUNCTIONS_MANAGEMENT_FOLDER` | Supabase Studio | /app/edge-functions | Local filepath in the container for edge functions |
| `HOST` | Site | :: | Address the Nitro server binds to. |
| `PORT` | Site | 5173 | All PG On Rails services declare PORT to standardize building urls within the Railway private network. |
| `SITE_URL` | Site | - | Public url for the site, usable server-side only for some AI skills that use this in development. |
| `WAIT_HOST` | Site | - | Host the pre-deploy command waits for before this service starts. |
| `WAIT_PORT` | Site | - | Port the pre-deploy command waits for before this service starts. |
| `SUPABASE_URL` | Site | - | Private url of the Envoy API gateway. |
| `SUPABASE_ANON_KEY` | Site | - | Anon JWT for server-side Supabase calls. |
| `VITE_SUPABASE_URL` | Site | - | Public API gateway URL for browser-side Supabase calls (inlined at build time). |
| `VITE_SUPABASE_ANON_KEY` | Site | - | Anon JWT for browser-side Supabase calls (inlined at build time). |
| `SUPABASE_SERVICE_ROLE_KEY` | Site | - | Project service role key FOR USE ON THE SERVER ONLY. |
| `DB_PRIVATE_CONNECTION_STRING` | Site | - | Private network connection string to run DB migrations on startup. |
| `VITE_UPDATE_PASSWORD_REQUIRE_REAUTHENTICATION` | Site | (secret) | Mirrors the Auth setting so the UI knows whether to ask for an OTP. |
| `PORT` | Postgres Meta | 8080 | All PG On Rails services declare PORT to standardize building urls within the Railway private network. |
| `CRYPTO_KEY` | Postgres Meta | - | Encryption key for securing connection strings between Studio and Postgres Meta. |
| `PG_META_HOST` | Postgres Meta | :: | Defines the network interface that the server binds to when it starts. |
| `PG_META_PORT` | Postgres Meta | - | The port that PG Meta listens on. |
| `PG_META_DB_HOST` | Postgres Meta | - | DB networking host. |
| `PG_META_DB_NAME` | Postgres Meta | - | Database name within Postgres. |
| `PG_META_DB_PORT` | Postgres Meta | - | DB port. |
| `PG_META_DB_USER` | Postgres Meta | (secret) | The Postgres role that PG Meta will make queries as. |
| `PG_META_DB_PASSWORD` | Postgres Meta | (secret) | The Postgres password for DB user. |
| `PORT` | Postgres | 5432 | All PG On Rails services declare PORT to standardize building urls within the Railway private network. |
| `DB_NAME` | Postgres | postgres | Database name within the Postgres server. |
| `JWT_EXP` | Postgres | - | The Postgres JWT extension config uses "JWT_EXP". |
| `JWT_JWKS` | Postgres | {"keys":[]} | Opt-in asymmetric signing: JWKS for token verification (EC public + legacy symmetric). The empty set keeps HS256-only verification. Generate with utils/add-new-auth-keys.sh. See https://supabase.com/docs/guides/self-hosting/self-hosted-auth-keys |
| `JWT_KEYS` | Postgres | [] | Opt-in asymmetric signing: JSON array of signing JWKs (EC private + legacy symmetric). "[]" keeps HS256-only signing. Generate with utils/add-new-auth-keys.sh. See https://supabase.com/docs/guides/self-hosting/self-hosted-auth-keys |
| `JWT_EXPIRY` | Postgres | 3600 | Lifetime of access tokens, in seconds. |
| `JWT_SECRET` | Postgres | (secret) | HS256 secret (min 32 chars) used to sign and verify every Supabase JWT. Generate with `npx create-pgonrails` (does this for you), or the Supabase key generator: https://supabase.com/docs/guides/self-hosting/docker#generate-and-configure-api-keys |
| `POSTGRES_DB` | Postgres | - | Database name within the Postgres server. |
| `POSTGRES_HOST` | Postgres | /var/run/postgresql | Local socket address to run at when performing internal migrations on start. |
| `POSTGRES_PORT` | Postgres | - | Port that Postgres listens at. |
| `DB_AUTH_PASSWORD` | Postgres | (secret) | Postgres password for the auth_admin role. |
| `LISTEN_ADDRESSES` | Postgres | * | Defines the network interface that the server binds to when it starts. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Main DB password. |
| `SUPABASE_ANON_KEY` | Postgres | - | Anon JWT signed with JWT_SECRET. Generate with `npx create-pgonrails` (does this for you), or the Supabase key generator: https://supabase.com/docs/guides/self-hosting/docker#generate-and-configure-api-keys |
| `ANON_KEY_ASYMMETRIC` | Postgres | - | Opt-in ES256 anon JWT that Envoy swaps in for the publishable key. Generate with utils/add-new-auth-keys.sh. See https://supabase.com/docs/guides/self-hosting/self-hosted-auth-keys |
| `DB_STORAGE_PASSWORD` | Postgres | (secret) | Postgres password for the storage_admin role. |
| `SUPABASE_SECRET_KEY` | Postgres | (secret) | Opt-in opaque secret API key (sb_secret_...). Requires the asymmetric keys as well. Generate with utils/add-new-auth-keys.sh. See https://supabase.com/docs/guides/self-hosting/self-hosted-auth-keys |
| `DB_WEBHOOKS_PASSWORD` | Postgres | (secret) | Postgres password for the functions_admin role (this name might be confusing, the functions_admin role is for webhooks, not edge functions). |
| `SUPABASE_SERVICE_KEY` | Postgres | - | Service-role JWT signed with JWT_SECRET. Generate with `npx create-pgonrails` (does this for you), or the Supabase key generator: https://supabase.com/docs/guides/self-hosting/docker#generate-and-configure-api-keys |
| `DB_PGBOUNCER_PASSWORD` | Postgres | (secret) | Postgres password for the pgbouncer role. |
| `DB_SUPERUSER_PASSWORD` | Postgres | (secret) | Postgres password for the postgres and supabase_admin roles. |
| `SUPABASE_PUBLISHABLE_KEY` | Postgres | - | Opt-in opaque publishable API key (sb_publishable_...). Requires the asymmetric keys as well. Generate with utils/add-new-auth-keys.sh. See https://supabase.com/docs/guides/self-hosting/self-hosted-auth-keys |
| `DB_AUTHENTICATOR_PASSWORD` | Postgres | (secret) | Postgres password for the authenticator role. |
| `DB_PUBLIC_CONNECTION_STRING` | Postgres | - | Public connection string to access the DB. |
| `SERVICE_ROLE_KEY_ASYMMETRIC` | Postgres | - | Opt-in ES256 service-role JWT that Envoy swaps in for the secret key. Generate with utils/add-new-auth-keys.sh. See https://supabase.com/docs/guides/self-hosting/self-hosted-auth-keys |
| `DB_PRIVATE_CONNECTION_STRING` | Postgres | - | Private network connection string to access the DB. |
| `PORT` | PostgREST | 3000 | All PG On Rails services declare PORT to standardize building urls within the Railway private network. |
| `PGRST_DB_URI` | PostgREST | - | Private connection string for Postgres. |
| `PGRST_DB_SCHEMAS` | PostgREST | public,graphql_public | Schemas within Postgres that PostgREST is permitted to expose via RESTful API. |
| `PGRST_JWT_SECRET` | PostgREST | (secret) | PostgREST accepts a symmetric secret or a JWKS. When enabling asymmetric keys, change this to ${{Postgres.JWT_JWKS}} (it includes the legacy symmetric key). |
| `PGRST_DB_MAX_ROWS` | PostgREST | 1000 | Maximum rows returned by a single request. |
| `PGRST_SERVER_HOST` | PostgREST | :: | Defines the network interface that the server binds to when it starts. |
| `PGRST_SERVER_PORT` | PostgREST | - | The port that PostgREST listens at. |
| `PGRST_DB_ANON_ROLE` | PostgREST | anon | Anon role used in JWTs. |
| `PGRST_APP_SETTINGS_JWT_EXP` | PostgREST | - | Time before refreshing sessions. Defaults to an hour. |
| `PGRST_DB_EXTRA_SEARCH_PATH` | PostgREST | public | Extra schemas added to the search path of every request. |
| `PGRST_APP_SETTINGS_JWT_SECRET` | PostgREST | (secret) | Project JWT secret. |
| `PORT` | Supabase Storage | 5000 | All PG On Rails services declare PORT to standardize building urls within the Railway private network. |
| `ANON_KEY` | Supabase Storage | - | Project anon key. |
| `JWT_JWKS` | Supabase Storage | - | JWKS for token verification, owned by Postgres. |
| `TENANT_ID` | Supabase Storage | default-tenant | Self-hosted storage tenant. |
| `WAIT_HOST` | Supabase Storage | - | Host the pre-deploy command waits for before this service starts. |
| `WAIT_PORT` | Supabase Storage | - | Port the pre-deploy command waits for before this service starts. |
| `SERVER_HOST` | Supabase Storage | :: | Defines the network interface that the server binds to when it starts. |
| `SERVER_PORT` | Supabase Storage | - | The port Supabase Storage listens at. |
| `SERVICE_KEY` | Supabase Storage | - | Project service key. |
| `DATABASE_URL` | Supabase Storage | - | Postgres connection string. |
| `DB_ANON_ROLE` | Supabase Storage | anon | DB anon role used in JWTs |
| `IMGPROXY_URL` | Supabase Storage | - | Private url for imgproxy. |
| `TUS_URL_PATH` | Supabase Storage | /upload/resumable | Resumable uploads url path. |
| `DB_SUPER_USER` | Supabase Storage | (secret) | DB superuser role (also "supabase_admin") |
| `TUS_PART_SIZE` | Supabase Storage | 50 | Resumable uploads part size bytes. |
| `AUTH_JWT_SECRET` | Supabase Storage | (secret) | Project JWT secret. |
| `DB_SERVICE_ROLE` | Supabase Storage | service_role | DB service role used in JWTs |
| `FILE_SIZE_LIMIT` | Supabase Storage | 52428800 | File size |
| `STORAGE_BACKEND` | Supabase Storage | s3 | Storage backend. Can also be "file" but must be "s3" on Railway. |
| `DB_INSTALL_ROLES` | Supabase Storage | false | Whether to install storage DB roles. |
| `PGRST_JWT_SECRET` | Supabase Storage | (secret) | JWT secret used to verify tokens forwarded to PostgREST. When enabling asymmetric keys, change this to ${{Postgres.JWT_JWKS}} (it includes the legacy symmetric key). |
| `AWS_ACCESS_KEY_ID` | Supabase Storage | - | S3 id. |
| `DATABASE_POOL_URL` | Supabase Storage | - | PgBouncer connection string. |
| `SERVER_ADMIN_PORT` | Supabase Storage | 5001 | The port to access Storage admin functions. |
| `STORAGE_S3_BUCKET` | Supabase Storage | - | name of top-level bucket. objects are stored in a structure of <top-level-bucket>/<tenant>/<supabase-bucket>/<object> |
| `STORAGE_S3_REGION` | Supabase Storage | default-region | S3 region doesn't matter for our self-hosted S3-compatible storage. |
| `TUS_URL_EXPIRY_MS` | Supabase Storage | 3600000 | Resumable uploads url expiry milliseconds. |
| `AUTH_JWT_ALGORITHM` | Supabase Storage | HS256 | The algorithm used to sign JWTs. |
| `STORAGE_PUBLIC_URL` | Supabase Storage | - | Public API URL. Storage verifies S3 SigV4 signatures against this host instead of proxy headers (Envoy forwards its own port, 8000, which the client never signed). |
| `STORAGE_S3_ENDPOINT` | Supabase Storage | - | URL for S3-compatible storage. |
| `AWS_SECRET_ACCESS_KEY` | Supabase Storage | (secret) | S3 secret. |
| `DB_AUTHENTICATED_ROLE` | Supabase Storage | authenticated | DB role for logged-in users, used in JWTs |
| `STORAGE_S3_MAX_SOCKETS` | Supabase Storage | 200 | Max socket connections with S3-compatible storage. |
| `UPLOAD_FILE_SIZE_LIMIT` | Supabase Storage | 524288000 | File size |
| `IMGPROXY_REQUEST_TIMEOUT` | Supabase Storage | 15 | imgproxy request timeout. |
| `IMGPROXY_HTTP_MAX_SOCKETS` | Supabase Storage | 500 | Max socket connections to imgproxy. |
| `S3_PROTOCOL_ACCESS_KEY_ID` | Supabase Storage | - | S3 id for storage's managing access to consumers |
| `DB_ALLOW_MIGRATION_REFRESH` | Supabase Storage | true | Refresh migration hashes on mismatch |
| `DATABASE_CONNECTION_TIMEOUT` | Supabase Storage | 3000 | Timeout seconds for Postgres connections. |
| `STORAGE_S3_FORCE_PATH_STYLE` | Supabase Storage | true | Use the path style to reference storage objects. |
| `IMAGE_TRANSFORMATION_ENABLED` | Supabase Storage | true | Enable use of imgproxy. |
| `S3_PROTOCOL_ACCESS_KEY_SECRET` | Supabase Storage | (secret) | S3 secret for storage's managing access to consumers |
| `REQUEST_ALLOW_X_FORWARDED_PATH` | Supabase Storage | true | Honor X-Forwarded-Prefix (/storage/v1, stripped by Envoy) when verifying S3 signatures and building TUS upload URLs. |
| `UPLOAD_FILE_SIZE_LIMIT_STANDARD` | Supabase Storage | 52428800 | File size |
| `UPLOAD_SIGNED_URL_EXPIRATION_TIME` | Supabase Storage | 7200 | The time window in seconds a consumer has to download a storage object via signed url. |
| `IMAGE_TRANSFORMATION_LIMIT_MAX_SIZE` | Supabase Storage | 2000 | imgproxy max dimensions |
| `IMAGE_TRANSFORMATION_LIMIT_MIN_SIZE` | Supabase Storage | 0 | imgproxy min dimensions |
| `PORT` | Edge Functions | 9000 | All PG On Rails services declare PORT to standardize building urls within the Railway private network. |
| `JWT_SECRET` | Edge Functions | (secret) | Project JWT secret. |
| `VERIFY_JWT` | Edge Functions | false | Whether to verify if a JWT is legit on every request. |
| `SUPABASE_URL` | Edge Functions | - | Private url of the Envoy API gateway. |
| `SUPABASE_JWKS` | Edge Functions | - | JWKS for token verification, owned by Postgres. |
| `SUPABASE_DB_URL` | Edge Functions | - | Private url for directly querying Postgres. |
| `EDGE_RUNTIME_PORT` | Edge Functions | - | The port that Edge Functions will listen at. |
| `SUPABASE_ANON_KEY` | Edge Functions | - | Project anon key. |
| `EDGE_RUNTIME_LISTEN` | Edge Functions | :: | Defines the network interface that the server binds to when it starts. |
| `SUPABASE_PUBLIC_URL` | Edge Functions | - | Public API URL, exposed to functions. |
| `SUPABASE_SECRET_KEYS` | Edge Functions | (secret) | Opaque secret keys exposed to functions, as JSON. |
| `SUPABASE_PUBLISHABLE_KEYS` | Edge Functions | - | Opaque publishable keys exposed to functions, as JSON. |
| `SUPABASE_SERVICE_ROLE_KEY` | Edge Functions | - | Project service role key. |
| `PORT` | RustFS | 9000 | All PG On Rails services declare PORT to standardize building urls within the Railway private network. |
| `S3_ID` | RustFS | - | S3 access key id, owned here and referenced by Storage, imgproxy and the bucket init job. |
| `S3_SECRET` | RustFS | (secret) | S3 secret access key, owned here and referenced by Storage, imgproxy and the bucket init job. |
| `S3_ENDPOINT` | RustFS | - | Private-network S3 endpoint, referenced by Storage and imgproxy. |
| `CONSOLE_PORT` | RustFS | 9001 | Port for the RustFS web console (private network only). |
| `RUSTFS_ACCESS_KEY` | RustFS | - | RustFS root access key. |
| `RUSTFS_SECRET_KEY` | RustFS | (secret) | RustFS root secret key. |
| `STORAGE_S3_BUCKET` | RustFS | default-bucket | Bucket Supabase Storage writes to; created by RustFS Bucket Init. |
| `RUSTFS_CONSOLE_ADDRESS` | RustFS | - | Bind address for the RustFS web console. |
| `RUSTFS_CORS_ALLOWED_ORIGINS` | RustFS | * | CORS origins allowed by the S3 API. |
| `RUSTFS_CONSOLE_CORS_ALLOWED_ORIGINS` | RustFS | * | CORS origins allowed by the console. |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **TCP Proxies:** 5432
- **Start command:** `/bin/sh -ec "rc alias set supa-rustfs http://$RUSTFS_HOST:$RUSTFS_PORT $S3_ID $S3_SECRET && rc mb --ignore-existing supa-rustfs/$STORAGE_S3_BUCKET"`
- **Volume:** `/var/lib/postgresql/data`
- **Volume:** `/data`

**Category:** Starters · **Languages:** Shell, TypeScript, JavaScript, Python, PLpgSQL, Dockerfile, CSS, HTML

[View on Railway →](https://railway.com/deploy/pg-on-rails)
