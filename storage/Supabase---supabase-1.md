# Deploy Supabase on Railway

Self-hosted Supabase: Postgres, Auth, REST, Realtime, Storage, Studio

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/supabase-1)

## About

Supabase is an open-source Firebase alternative built on Postgres. It gives you a Postgres database with an auto-generated REST and GraphQL API, user sign-up and login, file storage, realtime subscriptions and a web dashboard (Studio) to manage it all. Apps talk to it with the `supabase-js` client or any HTTP client, and Row Level Security in Postgres decides what each user can read and write.

Self-hosted Supabase is a set of services around one Postgres database: Auth (GoTrue), REST (PostgREST), Realtime, Storage, Postgres Meta and Studio, behind an API gateway that checks API keys. Supabase's docker-compose setup expects you to generate a JWT secret, sign the anon and service_role keys with it, and paste them into every service. It also mounts several SQL files into Postgres on first start and shares volumes between containers, which Railway doesn't allow.

This template does all of that for you. Every secret is generated at deploy time, the API keys are derived from the JWT secret when each service starts, and the database is set up on first start with Supabase's own SQL. You get one public URL, a publishable key and a secret key, ready for `supabase-js`.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Supabase | `caddy:2.10.2-alpine` | Web service |
| Postgres | `supabase/postgres:17.12.0.005` | Database |
| Auth | `supabase/gotrue:v2.199.0` | Database |
| REST | `postgrest/postgrest:v14.18` | Database |
| Realtime | `supabase/realtime:v2.180.3` | Database |
| Storage | `supabase/storage-api:v1.101.1` | Database |
| Meta | `supabase/postgres-meta:v0.100.0` | Database |
| Studio | `supabase/studio:2026.11.02-sha-a05e7ec` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Supabase | 8000 | Port the gateway listens on |
| `CADDYFILE` | Supabase | {
	admin off
	auto_https off
	servers {
		trusted_proxies static private_ranges
	}
}

:{$PORT} {
	log {
		format console
	}

	# API keys: the opaque keys (sb_publishable_..., sb_secret_...) and the legacy
	# JWT keys are all accepted. Opaque keys are swapped for the matching JWT before
	# the request reaches a Supabase service, as the hosted platform does.
	map {http.request.header.apikey} {sb_jwt} {sb_role} {
		{$SUPABASE_PUBLISHABLE_KEY} {$ANON_KEY} anon
		{$SUPABASE_SECRET_KEY} {$SERVICE_ROLE_KEY} service_role
		{$ANON_KEY} {$ANON_KEY} anon
		{$SERVICE_ROLE_KEY} {$SERVICE_ROLE_KEY} service_role
		default none none
	}

	route {
		# Realtime and some clients send the key as ?apikey=
		@querykey {
			not header apikey *
			query apikey=*
		}
		request_header @querykey apikey {query.apikey}

		handle /gateway-health {
			respond "ok" 200
		}

		# Auth endpoints that browsers reach without an API key (email links, OAuth).
		@auth_open path /auth/v1/verify* /auth/v1/callback* /auth/v1/authorize* /auth/v1/.well-known/* /auth/v1/sso/saml/acs* /auth/v1/sso/saml/metadata*
		handle @auth_open {
			uri strip_prefix /auth/v1
			reverse_proxy {$AUTH_UPSTREAM}
		}

		# Everything below needs a valid API key, except Storage (it checks tokens
		# itself) and Studio (behind the dashboard login).
		@nokey {
			path /auth/v1/* /rest/v1/* /graphql/v1* /realtime/v1/* /pg/*
			expression `{sb_role} == "none"`
		}
		respond @nokey `{"message":"Invalid API key"}` 401

		# Admin-only: database metadata API and the REST schema description.
		@adminonly {
			path /pg/* /rest/v1/
			expression `{sb_role} != "service_role"`
		}
		respond @adminonly `{"message":"This endpoint needs the secret key"}` 403

		# Downstream services only understand JWTs.
		@validkey expression `{sb_role} != "none"`
		request_header @validkey apikey {sb_jwt}
		@needbearer {
			expression `{sb_role} != "none"`
			not header_regexp authorization ^[Bb]earer\s+[^s]
		}
		request_header @needbearer Authorization "Bearer {sb_jwt}"

		handle_path /auth/v1/* {
			reverse_proxy {$AUTH_UPSTREAM}
		}
		handle_path /rest/v1/* {
			reverse_proxy {$REST_UPSTREAM}
		}
		handle /graphql/v1* {
			rewrite * /rpc/graphql
			request_header Content-Profile graphql_public
			reverse_proxy {$REST_UPSTREAM}
		}
		handle_path /storage/v1/* {
			reverse_proxy {$STORAGE_UPSTREAM} {
				header_up X-Forwarded-Prefix /storage/v1
			}
		}
		handle_path /realtime/v1/api/* {
			route {
				@blocked path /openapi* /tenants*
				respond @blocked 403
				rewrite * /api{uri}
				reverse_proxy {$REALTIME_UPSTREAM} {
					header_up Host realtime-dev.supabase-realtime
				}
			}
		}
		handle_path /realtime/v1/* {
			uri query apikey {sb_jwt}
			request_header x-api-key {sb_jwt}
			rewrite * /socket{uri}
			reverse_proxy {$REALTIME_UPSTREAM} {
				header_up Host realtime-dev.supabase-realtime
			}
		}
		handle_path /pg/* {
			reverse_proxy {$META_UPSTREAM}
		}
		handle /functions/v1/* {
			respond `{"message":"Edge Functions are not included in this template"}` 404
		}

		# Studio, behind the dashboard login.
		handle {
			basic_auth {
				{$DASHBOARD_USERNAME} {$DASHBOARD_PASSWORD_HASH}
			}
			reverse_proxy {$STUDIO_UPSTREAM}
		}
	}
}
 | Gateway routes: API key checks, key translation, Studio login |
| `JWT_SECRET` | Supabase | (secret) | Signs user sessions and the legacy anon and service_role keys (generated). Changing it logs everyone out and changes the legacy keys |
| `JWT_KEYS_SH` | Supabase | # Derives the legacy ANON_KEY and SERVICE_ROLE_KEY (HS256 JWTs) from JWT_SECRET.
# busybox only: sha256sum, xxd, base64.
b64url() { base64 | tr -d '\n=' | tr '+/' '-_'; }
hmac_hex() { # $1 key, stdin message -> hex HMAC-SHA256
  k=$(printf '%s' "$1" | xxd -p | tr -d '\n')
  [ ${#k} -gt 128 ] && k=$(printf '%s' "$1" | sha256sum | cut -c1-64)
  while [ ${#k} -lt 128 ]; do k="${k}00"; done
  ip=""; op=""; i=0
  while [ $i -lt 128 ]; do
    b=$((0x${k:$i:2})); ip="$ip$(printf '%02x' $((b ^ 0x36)))"; op="$op$(printf '%02x' $((b ^ 0x5c)))"; i=$((i + 2))
  done
  inner=$({ printf '%s' "$ip" | xxd -r -p; cat; } | sha256sum | cut -c1-64)
  printf '%s%s' "$op" "$inner" | xxd -r -p | sha256sum | cut -c1-64
}
jwt() { # $1 role
  h=$(printf '%s' '{"alg":"HS256","typ":"JWT"}' | b64url)
  p=$(printf '{"role":"%s","iss":"supabase","iat":1735689600,"exp":2051222400}' "$1" | b64url)
  s=$(printf '%s.%s' "$h" "$p" | hmac_hex "$JWT_SECRET" | xxd -r -p | b64url)
  printf '%s.%s.%s' "$h" "$p" "$s"
}
export ANON_KEY="$(jwt anon)" SERVICE_ROLE_KEY="$(jwt service_role)"
 | Derives the legacy anon and service_role JWT keys from JWT_SECRET. Shared with Storage |
| `SUPABASE_URL` | Supabase | - | Your Supabase URL. Use it with the keys below in supabase-js and other clients |
| `AUTH_UPSTREAM` | Supabase | - | Auth service (auto-configured) |
| `META_UPSTREAM` | Supabase | - | Postgres Meta service (auto-configured) |
| `REST_UPSTREAM` | Supabase | - | REST service (auto-configured) |
| `GATEWAY_RUN_SH` | Supabase | # Supabase API gateway (Caddy): derives the legacy JWT keys from JWT_SECRET,
# hashes the dashboard password, writes the Caddyfile and starts Caddy.
set -e
printenv JWT_KEYS_SH > /tmp/keys.sh
. /tmp/keys.sh
export DASHBOARD_PASSWORD_HASH="$(caddy hash-password --plaintext "$DASHBOARD_PASSWORD")"
mkdir -p /etc/caddy
printenv CADDYFILE > /etc/caddy/Caddyfile
exec caddy run --config /etc/caddy/Caddyfile --adapter caddyfile
 | Start script |
| `STUDIO_UPSTREAM` | Supabase | - | Studio service (auto-configured) |
| `STORAGE_UPSTREAM` | Supabase | - | Storage service (auto-configured) |
| `REALTIME_UPSTREAM` | Supabase | - | Realtime service (auto-configured) |
| `DASHBOARD_PASSWORD` | Supabase | (secret) | Studio login password (generated) |
| `DASHBOARD_USERNAME` | Supabase | (secret) | Studio login user name |
| `SUPABASE_SECRET_KEY` | Supabase | (secret) | Secret key (generated) for your servers only. It bypasses Row Level Security; never put it in a browser or app |
| `SUPABASE_PUBLISHABLE_KEY` | Supabase | - | Publishable key (generated) for browsers and apps. Row Level Security decides what it can read and write |
| `JWT_EXP` | Postgres | 3600 | Session token lifetime in seconds, stored in the database settings on first start |
| `POSTGRES_DB` | Postgres | postgres | Database name |
| `DATABASE_URL` | Postgres | - | Connection URL inside this Railway project |
| `POSTGRES_PORT` | Postgres | 5432 | Postgres port |
| `POSTGRES_INIT_SH` | Postgres | # Supabase Postgres on Railway. Writes Supabase's first-start SQL (the same files the
# official docker-compose mounts), keeps the pgsodium/Vault root key in a variable,
# then starts Postgres. The volume is mounted at /var/lib/postgresql.
set -e
mkdir -p /var/lib/postgresql/data
chown postgres:postgres /var/lib/postgresql /var/lib/postgresql/data
rm -rf /var/lib/postgresql/lost+found
I=/docker-entrypoint-initdb.d

cat > $I/migrations/99-realtime.sql <<'SQLEOF'
\set pguser `echo "$POSTGRES_USER"`

create schema if not exists _realtime;
alter schema _realtime owner to :pguser;
SQLEOF

cat > $I/init-scripts/98-webhooks.sql <<'SQLEOF'
BEGIN;
  -- Create pg_net extension
  CREATE EXTENSION IF NOT EXISTS pg_net SCHEMA extensions;
  -- Create supabase_functions schema
  CREATE SCHEMA supabase_functions AUTHORIZATION supabase_admin;
  GRANT USAGE ON SCHEMA supabase_functions TO postgres, anon, authenticated, service_role;
  ALTER DEFAULT PRIVILEGES IN SCHEMA supabase_functions GRANT ALL ON TABLES TO postgres, anon, authenticated, service_role;
  ALTER DEFAULT PRIVILEGES IN SCHEMA supabase_functions GRANT ALL ON FUNCTIONS TO postgres, anon, authenticated, service_role;
  ALTER DEFAULT PRIVILEGES IN SCHEMA supabase_functions GRANT ALL ON SEQUENCES TO postgres, anon, authenticated, service_role;
  -- supabase_functions.migrations definition
  CREATE TABLE supabase_functions.migrations (
    version text PRIMARY KEY,
    inserted_at timestamptz NOT NULL DEFAULT NOW()
  );
  -- Initial supabase_functions migration
  INSERT INTO supabase_functions.migrations (version) VALUES ('initial');
  -- supabase_functions.hooks definition
  CREATE TABLE supabase_functions.hooks (
    id bigserial PRIMARY KEY,
    hook_table_id integer NOT NULL,
    hook_name text NOT NULL,
    created_at timestamptz NOT NULL DEFAULT NOW(),
    request_id bigint
  );
  CREATE INDEX supabase_functions_hooks_request_id_idx ON supabase_functions.hooks USING btree (request_id);
  CREATE INDEX supabase_functions_hooks_h_table_id_h_name_idx ON supabase_functions.hooks USING btree (hook_table_id, hook_name);
  COMMENT ON TABLE supabase_functions.hooks IS 'Supabase Functions Hooks: Audit trail for triggered hooks.';
  CREATE FUNCTION supabase_functions.http_request()
    RETURNS trigger
    LANGUAGE plpgsql
    AS $function$
    DECLARE
      request_id bigint;
      payload jsonb;
      url text := TG_ARGV[0]::text;
      method text := TG_ARGV[1]::text;
      headers jsonb DEFAULT '{}'::jsonb;
      params jsonb DEFAULT '{}'::jsonb;
      timeout_ms integer DEFAULT 1000;
    BEGIN
      IF url IS NULL OR url = 'null' THEN
        RAISE EXCEPTION 'url argument is missing';
      END IF;

      IF method IS NULL OR method = 'null' THEN
        RAISE EXCEPTION 'method argument is missing';
      END IF;

      IF TG_ARGV[2] IS NULL OR TG_ARGV[2] = 'null' THEN
        headers = '{"Content-Type": "application/json"}'::jsonb;
      ELSE
        headers = TG_ARGV[2]::jsonb;
      END IF;

      IF TG_ARGV[3] IS NULL OR TG_ARGV[3] = 'null' THEN
        params = '{}'::jsonb;
      ELSE
        params = TG_ARGV[3]::jsonb;
      END IF;

      IF TG_ARGV[4] IS NULL OR TG_ARGV[4] = 'null' THEN
        timeout_ms = 1000;
      ELSE
        timeout_ms = TG_ARGV[4]::integer;
      END IF;

      CASE
        WHEN method = 'GET' THEN
          SELECT http_get INTO request_id FROM net.http_get(
            url,
            params,
            headers,
            timeout_ms
          );
        WHEN method = 'POST' THEN
          payload = jsonb_build_object(
            'old_record', OLD,
            'record', NEW,
            'type', TG_OP,
            'table', TG_TABLE_NAME,
            'schema', TG_TABLE_SCHEMA
          );

          SELECT http_post INTO request_id FROM net.http_post(
            url,
            payload,
            params,
            headers,
            timeout_ms
          );
        ELSE
          RAISE EXCEPTION 'method argument % is invalid', method;
      END CASE;

      INSERT INTO supabase_functions.hooks
        (hook_table_id, hook_name, request_id)
      VALUES
        (TG_RELID, TG_NAME, request_id);

      RETURN NEW;
    END
  $function$;
  -- Supabase super admin
  DO
  $$
  BEGIN
    IF NOT EXISTS (
      SELECT 1
      FROM pg_roles
      WHERE rolname = 'supabase_functions_admin'
    )
    THEN
      CREATE USER supabase_functions_admin NOINHERIT CREATEROLE LOGIN NOREPLICATION;
    END IF;
  END
  $$;
  GRANT ALL PRIVILEGES ON SCHEMA supabase_functions TO supabase_functions_admin;
  GRANT ALL PRIVILEGES ON ALL TABLES IN SCHEMA supabase_functions TO supabase_functions_admin;
  GRANT ALL PRIVILEGES ON ALL SEQUENCES IN SCHEMA supabase_functions TO supabase_functions_admin;
  ALTER USER supabase_functions_admin SET search_path = "supabase_functions";
  ALTER table "supabase_functions".migrations OWNER TO supabase_functions_admin;
  ALTER table "supabase_functions".hooks OWNER TO supabase_functions_admin;
  ALTER function "supabase_functions".http_request() OWNER TO supabase_functions_admin;
  GRANT supabase_functions_admin TO postgres;
  -- http_request() is SECURITY DEFINER and runs as supabase_functions_admin. Serializing
  -- NEW/OLD can touch objects in the extensions schema (PostGIS geometry reads
  -- extensions.spatial_ref_sys), so the role needs USAGE on it.
  GRANT USAGE ON SCHEMA extensions TO supabase_functions_admin;
  -- Remove unused supabase_pg_net_admin role
  DO
  $$
  BEGIN
    IF EXISTS (
      SELECT 1
      FROM pg_roles
      WHERE rolname = 'supabase_pg_net_admin'
    )
    THEN
      REASSIGN OWNED BY supabase_pg_net_admin TO supabase_admin;
      DROP OWNED BY supabase_pg_net_admin;
      DROP ROLE supabase_pg_net_admin;
    END IF;
  END
  $$;
  -- pg_net grants when extension is already enabled
  DO
  $$
  BEGIN
    IF EXISTS (
      SELECT 1
      FROM pg_extension
      WHERE extname = 'pg_net'
    )
    THEN
      GRANT USAGE ON SCHEMA net TO supabase_functions_admin, postgres, anon, authenticated, service_role;
      ALTER function net.http_get(url text, params jsonb, headers jsonb, timeout_milliseconds integer) SECURITY DEFINER;
      ALTER function net.http_post(url text, body jsonb, params jsonb, headers jsonb, timeout_milliseconds integer) SECURITY DEFINER;
      ALTER function net.http_get(url text, params jsonb, headers jsonb, timeout_milliseconds integer) SET search_path = net;
      ALTER function net.http_post(url text, body jsonb, params jsonb, headers jsonb, timeout_milliseconds integer) SET search_path = net;
      REVOKE ALL ON FUNCTION net.http_get(url text, params jsonb, headers jsonb, timeout_milliseconds integer) FROM PUBLIC;
      REVOKE ALL ON FUNCTION net.http_post(url text, body jsonb, params jsonb, headers jsonb, timeout_milliseconds integer) FROM PUBLIC;
      GRANT EXECUTE ON FUNCTION net.http_get(url text, params jsonb, headers jsonb, timeout_milliseconds integer) TO supabase_functions_admin, postgres, anon, authenticated, service_role;
      GRANT EXECUTE ON FUNCTION net.http_post(url text, body jsonb, params jsonb, headers jsonb, timeout_milliseconds integer) TO supabase_functions_admin, postgres, anon, authenticated, service_role;
    END IF;
  END
  $$;
  -- Event trigger for pg_net
  CREATE OR REPLACE FUNCTION extensions.grant_pg_net_access()
  RETURNS event_trigger
  LANGUAGE plpgsql
  AS $$
  BEGIN
    IF EXISTS (
      SELECT 1
      FROM pg_event_trigger_ddl_commands() AS ev
      JOIN pg_extension AS ext
      ON ev.objid = ext.oid
      WHERE ext.extname = 'pg_net'
    )
    THEN
      GRANT USAGE ON SCHEMA net TO supabase_functions_admin, postgres, anon, authenticated, service_role;
      ALTER function net.http_get(url text, params jsonb, headers jsonb, timeout_milliseconds integer) SECURITY DEFINER;
      ALTER function net.http_post(url text, body jsonb, params jsonb, headers jsonb, timeout_milliseconds integer) SECURITY DEFINER;
      ALTER function net.http_get(url text, params jsonb, headers jsonb, timeout_milliseconds integer) SET search_path = net;
      ALTER function net.http_post(url text, body jsonb, params jsonb, headers jsonb, timeout_milliseconds integer) SET search_path = net;
      REVOKE ALL ON FUNCTION net.http_get(url text, params jsonb, headers jsonb, timeout_milliseconds integer) FROM PUBLIC;
      REVOKE ALL ON FUNCTION net.http_post(url text, body jsonb, params jsonb, headers jsonb, timeout_milliseconds integer) FROM PUBLIC;
      GRANT EXECUTE ON FUNCTION net.http_get(url text, params jsonb, headers jsonb, timeout_milliseconds integer) TO supabase_functions_admin, postgres, anon, authenticated, service_role;
      GRANT EXECUTE ON FUNCTION net.http_post(url text, body jsonb, params jsonb, headers jsonb, timeout_milliseconds integer) TO supabase_functions_admin, postgres, anon, authenticated, service_role;
    END IF;
  END;
  $$;
  COMMENT ON FUNCTION extensions.grant_pg_net_access IS 'Grants access to pg_net';
  DO
  $$
  BEGIN
    IF NOT EXISTS (
      SELECT 1
      FROM pg_event_trigger
      WHERE evtname = 'issue_pg_net_access'
    ) THEN
      CREATE EVENT TRIGGER issue_pg_net_access ON ddl_command_end WHEN TAG IN ('CREATE EXTENSION')
      EXECUTE PROCEDURE extensions.grant_pg_net_access();
    END IF;
  END
  $$;
  INSERT INTO supabase_functions.migrations (version) VALUES ('20210809183423_update_grants');
  ALTER function supabase_functions.http_request() SECURITY DEFINER;
  ALTER function supabase_functions.http_request() SET search_path = supabase_functions;
  REVOKE ALL ON FUNCTION supabase_functions.http_request() FROM PUBLIC;
  GRANT EXECUTE ON FUNCTION supabase_functions.http_request() TO postgres, anon, authenticated, service_role;
COMMIT;
SQLEOF

cat > $I/init-scripts/99-roles.sql <<'SQLEOF'
-- NOTE: change to your own passwords for production environments
\set pgpass `echo "$POSTGRES_PASSWORD"`

ALTER USER authenticator WITH PASSWORD :'pgpass';
ALTER USER pgbouncer WITH PASSWORD :'pgpass';
ALTER USER supabase_auth_admin WITH PASSWORD :'pgpass';
ALTER USER supabase_functions_admin WITH PASSWORD :'pgpass';
ALTER USER supabase_storage_admin WITH PASSWORD :'pgpass';
SQLEOF

cat > $I/init-scripts/99-jwt.sql <<'SQLEOF'
\set jwt_exp `echo "$JWT_EXP"`

ALTER DATABASE postgres SET "app.settings.jwt_exp" TO :'jwt_exp';
SQLEOF

cat > $I/migrations/97-_supabase.sql <<'SQLEOF'
\set pguser `echo "$POSTGRES_USER"`

CREATE DATABASE _supabase WITH OWNER :pguser;
SQLEOF

cat > $I/migrations/99-logs.sql <<'SQLEOF'
\set pguser `echo "$POSTGRES_USER"`

\c _supabase
create schema if not exists _analytics;
alter schema _analytics owner to :pguser;
\c postgres
SQLEOF

cat > $I/migrations/99-pooler.sql <<'SQLEOF'
\set pguser `echo "$POSTGRES_USER"`

\c _supabase
create schema if not exists _supavisor;
alter schema _supavisor owner to :pguser;
\c postgres
SQLEOF

cat > /tmp/pgsodium_getkey.sh <<'KEYEOF'
#!/bin/sh
printf '%s' "$PGSODIUM_ROOT_KEY"
KEYEOF
chmod 755 /tmp/pgsodium_getkey.sh
exec docker-entrypoint.sh postgres -c config_file=/etc/postgresql/postgresql.conf -c log_min_messages=fatal -c pgsodium.getkey_script=/tmp/pgsodium_getkey.sh -c vault.getkey_script=/tmp/pgsodium_getkey.sh
 | Start script: writes Supabase's first-start SQL, then starts Postgres |
| `PGSODIUM_ROOT_KEY` | Postgres | - | Root key for Vault and pgsodium encryption (generated). Don't change or lose it, or encrypted secrets can't be read |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password of the postgres and supabase_admin users and of Supabase's internal roles (generated). Don't change it after the first deploy |
| `DATABASE_PUBLIC_URL` | Postgres | - | Connection URL from outside Railway (TCP proxy), for migrations, psql and the Supabase CLI |
| `DB_HOST` | Auth | - | Postgres host (auto-configured) |
| `SITE_URL` | Auth | http://localhost:3000 | URL of your app. Email links and OAuth send users back here |
| `AUTH_RUN_SH` | Auth | # Supabase Auth (GoTrue): waits for Postgres, then starts.
# Wait (about 3 minutes at most) until Postgres accepts TCP connections; it only opens
# the port after its first-start setup has finished.
i=0; while [ $i -lt 45 ] && ! nc -z -w 2 "$DB_HOST" 5432 2>/dev/null; do i=$((i+1)); sleep 2; done
exec auth
 | Start script |
| `GOTRUE_JWT_AUD` | Auth | authenticated | Token audience |
| `GOTRUE_JWT_EXP` | Auth | 3600 | Session token lifetime in seconds |
| `GOTRUE_API_HOST` | Auth | :: | Listen on all interfaces |
| `GOTRUE_API_PORT` | Auth | 9999 | Auth port |
| `GOTRUE_SITE_URL` | Auth | - | Same as SITE_URL |
| `API_EXTERNAL_URL` | Auth | - | Public URL of the Auth API (auto-configured) |
| `GOTRUE_DB_DRIVER` | Auth | postgres | Database driver |
| `GOTRUE_SMTP_HOST` | Auth | - | SMTP server for confirmation, magic link and password reset emails |
| `GOTRUE_SMTP_PASS` | Auth | - | SMTP password |
| `GOTRUE_SMTP_PORT` | Auth | 587 | SMTP port |
| `GOTRUE_SMTP_USER` | Auth | (secret) | SMTP user |
| `GOTRUE_JWT_ISSUER` | Auth | - | Token issuer (auto-configured) |
| `GOTRUE_JWT_SECRET` | Auth | (secret) | From the Supabase service (auto-configured) |
| `GOTRUE_DISABLE_SIGNUP` | Auth | false | true stops new sign-ups. Users can still be invited or created from Studio |
| `GOTRUE_URI_ALLOW_LIST` | Auth | - | Same as ADDITIONAL_REDIRECT_URLS |
| `GOTRUE_DB_DATABASE_URL` | Auth | - | Postgres connection (auto-configured) |
| `GOTRUE_JWT_ADMIN_ROLES` | Auth | service_role | Role allowed to use the admin API |
| `GOTRUE_SMS_AUTOCONFIRM` | Auth | false | Confirm phone users without an SMS |
| `GOTRUE_SMTP_ADMIN_EMAIL` | Auth | admin@example.com | Sender address of auth emails |
| `GOTRUE_SMTP_SENDER_NAME` | Auth | Supabase | Sender name of auth emails |
| `ADDITIONAL_REDIRECT_URLS` | Auth | - | Other allowed redirect URLs, comma separated |
| `GOTRUE_MAILER_AUTOCONFIRM` | Auth | true | Confirm new email users without sending an email. Set to false once SMTP is configured below |
| `GOTRUE_EXTERNAL_EMAIL_ENABLED` | Auth | true | Email and password sign-in |
| `GOTRUE_EXTERNAL_PHONE_ENABLED` | Auth | false | Phone sign-in (needs an SMS provider) |
| `GOTRUE_JWT_DEFAULT_GROUP_NAME` | Auth | authenticated | Default role of signed-in users |
| `GOTRUE_MAILER_URLPATHS_INVITE` | Auth | /auth/v1/verify | Path in invite emails |
| `GOTRUE_MAILER_URLPATHS_RECOVERY` | Auth | /auth/v1/verify | Path in password reset emails |
| `GOTRUE_MAILER_URLPATHS_CONFIRMATION` | Auth | /auth/v1/verify | Path in confirmation emails |
| `GOTRUE_MAILER_URLPATHS_EMAIL_CHANGE` | Auth | /auth/v1/verify | Path in email change emails |
| `GOTRUE_EXTERNAL_ANONYMOUS_USERS_ENABLED` | Auth | false | Anonymous sign-ins |
| `PGRST_DB_URI` | REST | - | Postgres connection (auto-configured) |
| `PGRST_DB_SCHEMAS` | REST | public,storage,graphql_public | Schemas exposed by the REST API |
| `PGRST_JWT_SECRET` | REST | (secret) | From the Supabase service (auto-configured) |
| `PGRST_DB_MAX_ROWS` | REST | 1000 | Most rows returned by one request |
| `PGRST_SERVER_HOST` | REST | * | Listen on all interfaces |
| `PGRST_SERVER_PORT` | REST | 3000 | REST port |
| `PGRST_DB_ANON_ROLE` | REST | anon | Role for requests without a user session |
| `PGRST_ADMIN_SERVER_PORT` | REST | 3001 | Health endpoint port |
| `PGRST_DB_USE_LEGACY_GUCS` | REST | false | Use current request settings |
| `PGRST_APP_SETTINGS_JWT_EXP` | REST | 3600 | Session token lifetime in seconds |
| `PGRST_DB_EXTRA_SEARCH_PATH` | REST | public | Extra search path |
| `PGRST_APP_SETTINGS_JWT_SECRET` | REST | (secret) | From the Supabase service (auto-configured) |
| `PORT` | Realtime | 4000 | Realtime port |
| `DB_HOST` | Realtime | - | Postgres host (auto-configured) |
| `DB_NAME` | Realtime | postgres | Database name |
| `DB_PORT` | Realtime | 5432 | Postgres port |
| `DB_USER` | Realtime | (secret) | Postgres user |
| `APP_NAME` | Realtime | realtime | App name |
| `DNS_NODES` | Realtime | '' | Single node, no clustering |
| `DB_ENC_KEY` | Realtime | - | Encrypts Realtime settings in the database (generated, 16 characters) |
| `ERL_AFLAGS` | Realtime | -proto_dist inet6_tcp | Erlang networking over Railway's private network |
| `DB_PASSWORD` | Realtime | (secret) | From the Postgres service (auto-configured) |
| `RUN_JANITOR` | Realtime | true | Clean up old messages |
| `RLIMIT_NOFILE` | Realtime | 10000 | Open file limit |
| `API_JWT_SECRET` | Realtime | (secret) | From the Supabase service (auto-configured) |
| `SEED_SELF_HOST` | Realtime | true | Create the self-hosted tenant on first start |
| `REALTIME_RUN_SH` | Realtime | # Supabase Realtime: waits for Postgres, then starts.
for i in $(seq 45); do timeout 3 bash -c 'echo > /dev/tcp/$DB_HOST/$DB_PORT' 2>/dev/null && break; sleep 2; done
exec /usr/bin/tini -s -g -- /app/run.sh /app/bin/server
 | Start script |
| `SECRET_KEY_BASE` | Realtime | (secret) | Signs Realtime sessions (generated) |
| `METRICS_JWT_SECRET` | Realtime | (secret) | From the Supabase service (auto-configured) |
| `DB_AFTER_CONNECT_QUERY` | Realtime | SET search_path TO _realtime | Realtime's own schema |
| `DISABLE_HEALTHCHECK_LOGGING` | Realtime | true | Quieter logs |
| `PORT` | Storage | 5000 | Storage port |
| `REGION` | Storage | stub | Not used by the file backend |
| `DB_HOST` | Storage | - | Postgres host (auto-configured) |
| `TENANT_ID` | Storage | stub | Single tenant |
| `JWT_SECRET` | Storage | (secret) | From the Supabase service (auto-configured) |
| `JWT_KEYS_SH` | Storage | - | From the Supabase service (auto-configured) |
| `SERVER_HOST` | Storage | :: | Listen on all interfaces |
| `DATABASE_URL` | Storage | - | Postgres connection (auto-configured) |
| `POSTGREST_URL` | Storage | - | REST service (auto-configured) |
| `STORAGE_RUN_SH` | Storage | # Supabase Storage: derives ANON_KEY and SERVICE_KEY from JWT_SECRET, waits for
# Postgres, then starts the Storage API.
set -e
printenv JWT_KEYS_SH > /tmp/keys.sh
. /tmp/keys.sh
export SERVICE_KEY="$SERVICE_ROLE_KEY"
rm -rf /var/lib/storage/lost+found
# Wait (about 3 minutes at most) until Postgres accepts TCP connections; it only opens
# the port after its first-start setup has finished.
i=0; while [ $i -lt 45 ] && ! nc -z -w 2 "$DB_HOST" 5432 2>/dev/null; do i=$((i+1)); sleep 2; done
exec docker-entrypoint.sh node dist/start/server.js
 | Start script |
| `AUTH_JWT_SECRET` | Storage | (secret) | From the Supabase service (auto-configured) |
| `FILE_SIZE_LIMIT` | Storage | 52428800 | Largest upload in bytes (50 MB) |
| `STORAGE_BACKEND` | Storage | file | Files are kept on this service's volume |
| `GLOBAL_S3_BUCKET` | Storage | stub | Directory name for the file backend |
| `STORAGE_PUBLIC_URL` | Storage | - | Public URL (auto-configured) |
| `FILE_STORAGE_BACKEND_PATH` | Storage | /var/lib/storage | Volume path |
| `S3_PROTOCOL_ACCESS_KEY_ID` | Storage | - | Access key for Storage's S3-compatible endpoint (generated) |
| `ENABLE_IMAGE_TRANSFORMATION` | Storage | false | Image resizing needs imgproxy, which is not included |
| `S3_PROTOCOL_ACCESS_KEY_SECRET` | Storage | (secret) | Secret for Storage's S3-compatible endpoint (generated) |
| `REQUEST_ALLOW_X_FORWARDED_PATH` | Storage | true | Trust the gateway's path header |
| `CRYPTO_KEY` | Meta | - | From the Studio service (auto-configured) |
| `PG_META_HOST` | Meta | :: | Listen on all interfaces |
| `PG_META_PORT` | Meta | 8080 | Meta port |
| `PG_META_DB_HOST` | Meta | - | Postgres host (auto-configured) |
| `PG_META_DB_NAME` | Meta | postgres | Database name |
| `PG_META_DB_PORT` | Meta | 5432 | Postgres port |
| `PG_META_DB_USER` | Meta | (secret) | Postgres user |
| `PG_META_DB_PASSWORD` | Meta | (secret) | From the Postgres service (auto-configured) |
| `PORT` | Studio | 3000 | Studio port |
| `HOSTNAME` | Studio | :: | Listen on all interfaces |
| `JWT_SECRET` | Studio | (secret) | From the Supabase service (auto-configured) |
| `POSTGRES_DB` | Studio | postgres | Database name |
| `SUPABASE_URL` | Studio | - | Gateway over the private network (auto-configured) |
| `POSTGRES_HOST` | Studio | - | Postgres host (auto-configured) |
| `POSTGRES_PORT` | Studio | 5432 | Postgres port |
| `STUDIO_RUN_SH` | Studio | # Supabase Studio: derives the legacy JWT keys from JWT_SECRET (same payloads as
# the gateway), then starts Studio.
set -e
eval "$(node -e '
const c = require("crypto"), s = process.env.JWT_SECRET;
const b = (x) => Buffer.from(x).toString("base64url");
const j = (r) => { const t = b(JSON.stringify({ alg: "HS256", typ: "JWT" })) + "." + b(JSON.stringify({ role: r, iss: "supabase", iat: 1735689600, exp: 2051222400 })); return t + "." + c.createHmac("sha256", s).update(t).digest("base64url"); };
console.log("export SUPABASE_ANON_KEY=" + j("anon") + " SUPABASE_SERVICE_KEY=" + j("service_role"));
')"
rm -rf /app/snippets/lost+found
mkdir -p /app/snippets/functions
exec docker-entrypoint.sh node apps/studio/server.js
 | Start script |
| `OPENAI_API_KEY` | Studio | (secret) | Optional: enables the AI assistant and SQL generation in Studio |
| `AUTH_JWT_SECRET` | Studio | (secret) | From the Supabase service (auto-configured) |
| `PGRST_DB_SCHEMAS` | Studio | - | From the REST service |
| `PGRST_DB_MAX_ROWS` | Studio | - | From the REST service |
| `POSTGRES_PASSWORD` | Studio | (secret) | From the Postgres service (auto-configured) |
| `PG_META_CRYPTO_KEY` | Studio | - | Encrypts connection details between Studio and Meta (generated) |
| `STUDIO_PG_META_URL` | Studio | - | Meta service (auto-configured) |
| `SUPABASE_PUBLIC_URL` | Studio | - | Public URL (auto-configured) |
| `SUPABASE_SECRET_KEY` | Studio | (secret) | From the Supabase service (auto-configured) |
| `DEFAULT_PROJECT_NAME` | Studio | Default Project | Project name shown in Studio |
| `NEXT_PUBLIC_ENABLE_LOGS` | Studio | false | Log explorer needs the analytics stack, which is not included |
| `POSTGRES_USER_READ_WRITE` | Studio | postgres | User Studio uses for the SQL editor |
| `SUPABASE_PUBLISHABLE_KEY` | Studio | - | From the Supabase service (auto-configured) |
| `DEFAULT_ORGANIZATION_NAME` | Studio | Default Organization | Organization name shown in Studio |
| `ENABLED_FEATURES_LOGS_ALL` | Studio | false | Log explorer needs the analytics stack, which is not included |
| `PGRST_DB_EXTRA_SEARCH_PATH` | Studio | - | From the REST service |
| `SNIPPETS_MANAGEMENT_FOLDER` | Studio | /app/snippets | Saved SQL snippets, on the volume |
| `EDGE_FUNCTIONS_MANAGEMENT_FOLDER` | Studio | /app/snippets/functions | Not used: Edge Functions are not included |

## Configuration

- **Start command:** `/bin/sh -c 'printenv GATEWAY_RUN_SH > /tmp/run.sh; exec /bin/sh /tmp/run.sh'`
- **Healthcheck:** `/gateway-health`
- **Networking:** Public domain with automatic HTTPS
- **Start command:** `/bin/sh -c 'printenv POSTGRES_INIT_SH > /tmp/run.sh; exec /bin/sh /tmp/run.sh'`
- **TCP Proxies:** 5432
- **Volume:** `/var/lib/postgresql`
- **Start command:** `/bin/sh -c 'printenv AUTH_RUN_SH > /tmp/run.sh; exec /bin/sh /tmp/run.sh'`
- **Start command:** `/bin/bash -c 'printenv REALTIME_RUN_SH > /tmp/run.sh; exec /bin/bash /tmp/run.sh'`
- **Start command:** `/bin/sh -c 'printenv STORAGE_RUN_SH > /tmp/run.sh; exec /bin/sh /tmp/run.sh'`
- **Healthcheck:** `/status`
- **Volume:** `/var/lib/storage`
- **Start command:** `/bin/sh -c 'printenv STUDIO_RUN_SH > /tmp/run.sh; exec /bin/sh /tmp/run.sh'`
- **Healthcheck:** `/api/platform/profile`
- **Volume:** `/app/snippets`

**Category:** Storage

[View on Railway →](https://railway.com/deploy/supabase-1)
