# Deploy Alexandrie on Railway

Self-hosted Markdown notes with persistent database and file storage.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/alexandrie)

## About

Alexandrie is a self-hosted Markdown note-taking and knowledge-base application for personal notes, research, and shared documentation. This template deploys Alexandrie with durable database and file storage, generated credentials, private service networking, and a Railway HTTPS domain.

The template creates five services: Alexandrie's frontend and backend, MySQL, RustFS, and a Caddy gateway. Only Caddy is public. MySQL stores users, notes, and application state; RustFS stores uploads and backup archives. Both storage services use persistent Railway volumes.

Registration and native login are enabled initially so you can create the first account. The first account is not automatically an administrator. SMTP and single sign-on are optional and are not configured by default.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| MySQL | `mysql:8.0.46` | Database |
| gateway | `caddy:2.11.9-alpine` | Web service |
| rustfs | `rustfs/rustfs:1.0.7` | Database |
| backend | `ghcr.io/smaug6739/alexandrie-backend:v8.14.4` | Worker |
| frontend | `ghcr.io/smaug6739/alexandrie-frontend:v8.14.4` | Worker |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | MySQL | - | Internal service port. |
| `MYSQLHOST` | MySQL | - | Private hostname for the Railway Data panel. |
| `MYSQLPORT` | MySQL | 3306 | Internal MySQL port; no public TCP proxy is created. |
| `MYSQLUSER` | MySQL | root | Administrative user for the Railway Data panel only. |
| `MYSQL_URL` | MySQL | - | Private administrative connection URL for Railway database integration. |
| `MYSQL_USER` | MySQL | (secret) | Non-root application user, created on first initialization. |
| `MYSQLDATABASE` | MySQL | - | Railway Data panel database. |
| `MYSQLPASSWORD` | MySQL | (secret) | Root credential reference for the Railway Data panel. |
| `MYSQL_DATABASE` | MySQL | alexandrie | Database created on first initialization. Changing this does not rename an existing database. |
| `MYSQL_PASSWORD` | MySQL | (secret) | Generated application-user password. Changing only this variable does not rotate an initialized MySQL user. |
| `MYSQL_ROOT_PASSWORD` | MySQL | (secret) | Independent generated root password, used by the Railway Data panel, not Alexandrie. |
| `PORT` | gateway | 8080 | HTTP port behind Railway TLS termination. |
| `CADDY_CONFIG` | gateway | {
	admin off
	auto_https off
	servers {
		trusted_proxies static private_ranges
		trusted_proxies_strict
	}
}

(forwarded_https) {
	header_up X-Forwarded-Proto {http.request.header.X-Forwarded-Proto}
	header_up X-Forwarded-Port 443
}

:{$PORT:8080} {
	@health {
		method GET
		path /_health
	}
	handle @health {
		respond "ok" 200
	}

	@api path /api /api/*
	handle @api {
		reverse_proxy {$BACKEND_UPSTREAM} {
			import forwarded_https
		}
	}

	# Backup objects stay private in S3; only valid signed requests can read them.
	# Do not use handle_path: S3 signatures require the original bucket/object path.
	@objects path /alexandrie/* /alexandrie-backups/*
	handle @objects {
		header X-Content-Type-Options nosniff
		header {
			match header Content-Type image/svg+xml*
			Content-Security-Policy "sandbox; default-src 'none'; img-src data:; style-src 'unsafe-inline'"
		}
		reverse_proxy {$RUSTFS_UPSTREAM} {
			import forwarded_https
		}
	}

	handle {
		reverse_proxy {$FRONTEND_UPSTREAM} {
			import forwarded_https
		}
	}
}
 | Path-preserving routing, including private signed backup downloads. |
| `RUSTFS_UPSTREAM` | gateway | - | Private S3 upstream; never the console. |
| `BACKEND_UPSTREAM` | gateway | - | Private API upstream. |
| `FRONTEND_UPSTREAM` | gateway | - | Private frontend upstream. |
| `PORT` | rustfs | 9000 | Private S3 API port. |
| `RUSTFS_ADDRESS` | rustfs | [::]:9000 | Dual-stack listener for Railway private networking. |
| `RUSTFS_VOLUMES` | rustfs | /data | Persistent object-storage directory. |
| `RUSTFS_ACCESS_KEY` | rustfs | - | Generated S3 access key, unique per installation. |
| `RUSTFS_SECRET_KEY` | rustfs | (secret) | Generated S3 secret key, unique per installation. |
| `RUSTFS_CONSOLE_ENABLE` | rustfs | false | Console disabled; no console port or public domain is created. |
| `RUSTFS_OBS_LOGGER_LEVEL` | rustfs | info | RustFS log level. |
| `RUSTFS_OBS_LOG_DIRECTORY` | rustfs | /tmp/rustfs-logs | Ephemeral logs; object data remains on the persistent volume. |
| `PORT` | backend | 8201 | Private backend API port. |
| `GIN_MODE` | backend | release | Production Gin mode. |
| `JWT_SECRET` | backend | (secret) | Generated JWT signing secret. Do not share this between installations. |
| `BACKEND_PORT` | backend | - | Alexandrie listener port. |
| `FRONTEND_URL` | backend | - | Generated HTTPS origin used by browsers and emails. |
| `MINIO_BUCKET` | backend | alexandrie | Main bucket; gateway routes are tied to this name. Backup bucket is alexandrie-backups. |
| `MINIO_SECURE` | backend | false | Internal S3 uses HTTP over Railway private networking; public URLs remain HTTPS. |
| `COOKIE_DOMAIN` | backend | - | Gateway hostname only, without a scheme. |
| `DATABASE_HOST` | backend | - | MySQL private hostname. |
| `DATABASE_NAME` | backend | - | Application database. |
| `DATABASE_PORT` | backend | - | MySQL private port. |
| `DATABASE_USER` | backend | (secret) | Dedicated non-root application user. |
| `ADMIN_ACCOUNTS` | backend | - | After signing up, enter your user ID here and redeploy to obtain admin rights. Comma-separated for multiple admins. |
| `ALLOW_UNSECURE` | backend | false | Keep Secure and HTTP-only authentication cookies enabled. |
| `MINIO_ENDPOINT` | backend | - | Private S3 API endpoint. |
| `MINIO_ACCESSKEY` | backend | - | S3 access-key reference. |
| `MINIO_SECRETKEY` | backend | (secret) | S3 secret-key reference. |
| `MINIO_PUBLIC_URL` | backend | - | HTTPS origin for image and signed backup URLs. |
| `DATABASE_PASSWORD` | backend | (secret) | Reference to the application credential, not the root credential. |
| `CONFIG_DISABLE_SIGNUP` | backend | false | Keep false for initial account creation; change to true after bootstrap if desired. |
| `CONFIG_DISABLE_NATIVE_LOGIN` | backend | (secret) | Do not disable native login before configuring and testing OIDC. |
| `HOST` | frontend | :: | Dual-stack listener. |
| `PORT` | frontend | 8200 | Private frontend port. |
| `NODE_ENV` | frontend | production | Production mode. |
| `NITRO_HOST` | frontend | :: | Nuxt/Nitro dual-stack listener. |
| `NUXT_PUBLIC_BASE_API` | frontend | - | Same-origin public API base URL. |
| `NUXT_PUBLIC_BASE_CDN` | frontend | - | Same-origin public file URL. |
| `NUXT_PUBLIC_BASE_URL` | frontend | - | Generated public application URL. |
| `NUXT_PUBLIC_CDN_ENDPOINT` | frontend | /alexandrie/ | Public object path; must match the bucket and Caddy route. |
| `NUXT_PUBLIC_CONFIG_HIDE_NATIVE_LOGIN` | frontend | (secret) | Keep native login visible for first-time setup. |
| `NUXT_PUBLIC_CONFIG_DISABLE_SIGNUP_PAGE` | frontend | - | Mirrors backend signup policy. |
| `NUXT_PUBLIC_CONFIG_DISABLE_LANDING_PAGE` | frontend | false | Optional: set true to skip the landing page. |
| `NUXT_PUBLIC_CONFIG_DISABLE_NATIVE_LOGIN` | frontend | (secret) | Mirrors backend native-login policy. |

## Configuration

- **Start command:** `docker-entrypoint.sh mysqld --innodb-use-native-aio=0 --disable-log-bin --performance_schema=0 --innodb-buffer-pool-size=256M`
- **Volume:** `/var/lib/mysql`
- **Start command:** `/bin/sh -c 'printf "%s\n" "$CADDY_CONFIG" > /etc/caddy/Caddyfile && exec caddy run --config /etc/caddy/Caddyfile --adapter caddyfile'`
- **Healthcheck:** `/_health`
- **Networking:** Public domain with automatic HTTPS
- **Healthcheck:** `/health`
- **Volume:** `/data`
- **Healthcheck:** `/login`

**Category:** Other · **Tags:** markdown, notes, wiki, self-hosted

[View on Railway →](https://railway.com/deploy/alexandrie)
