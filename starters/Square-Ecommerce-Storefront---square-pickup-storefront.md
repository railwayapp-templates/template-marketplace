# Deploy Square Ecommerce Storefront on Railway

Square ecommerce starter (RC); developer-led sandbox setup.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/square-pickup-storefront)

## About

An independent, MIT-licensed Square ecommerce storefront and Square API starter by SparkPress Studios for a single merchant, one pickup location and USD orders. React and Express provide the storefront and protected administrator tools; PostgreSQL preserves order identities and recovery state. This release candidate requires developer-operated, sandbox-first setup. This is not one-click merchant activation or production certification.

Import supported Square catalog items, allocate website-owned stock, and review Square-calculated taxes and discounts. Protected tools support pickup orders and refunds. Website stock does not automatically synchronize with Square POS. Optional Resend confirmations remain disabled until separate migration, sender setup and delivery verification.

The template starts in a bounded, non-serving setup hold with no public proxy. An authorized operator must initialize the schema, provision the first administrator through private non-echoing stdin, then explicitly switch to the documented merchant runtime. A fresh UTC setup deadline is required; the hold is not a spending cap, and database/storage charges continue.

Local checks pass, and earlier isolated runtime/login evidence exists. The complete saved-template deployment and published first-admin stdin path still require hosted acceptance. Real mobile-device and actual sender-delivery acceptance remain outstanding. Do not open live checkout based on this listing alone.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| square-pickup-storefront | [sparkpressstudios/square-pickup-storefront](https://github.com/sparkpressstudios/square-pickup-storefront) | Worker |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | merchant | Initial database name for this dedicated merchant installation. |
| `DATABASE_URL` | Postgres | - | Private PostgreSQL connection URL assembled from this service's defaults. The app references Postgres.DATABASE_URL. |
| `POSTGRES_USER` | Postgres | (secret) | Database login initialized by the PostgreSQL image; kept consistent through references. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Random per-deployment database password expression, evaluated by Railway only during deployment. Keep private. |
| `MERCHANT_NAME` | square-pickup-storefront | - | Your reviewed storefront business name, nonempty, maximum 100 characters. |
| `PUBLIC_ORIGIN` | square-pickup-storefront | - | Approved planned HTTPS origin only, no path/query/fragment. No public domain during setup hold; verify exact domain and webhook URL before cutover. |
| `STARTER_DATASET` | square-pickup-storefront | merchant-catalog-v1 | Selects the merchant catalog runtime, not synthetic demo data. Keep merchant-catalog-v1 for this installation. |
| `STARTER_STORAGE` | square-pickup-storefront | postgres | Uses dedicated PostgreSQL for durable merchant orders and recovery state. |
| `SQUARE_ENVIRONMENT` | square-pickup-storefront | sandbox | Sandbox only for initial installation and acceptance; do not change to production without merchant-specific readiness. |
| `SQUARE_LOCATION_ID` | square-pickup-storefront | - | The approved Square Sandbox location belonging to your sandbox seller. |
| `BUYER_BOOTSTRAP_MODE` | square-pickup-storefront | manual-ssh-only-v1 | Bounded, non-serving operator setup hold. Remove all BUYER_BOOTSTRAP_* variables during documented normal-runtime cutover. |
| `MERCHANT_DATABASE_URL` | square-pickup-storefront | - | Private reference to Postgres.DATABASE_URL. Do not replace with a public database URL or expose it to client code. |
| `MERCHANT_PICKUP_LABEL` | square-pickup-storefront | - | Reviewed pickup location label, nonempty, maximum 100 characters. |
| `SQUARE_APPLICATION_ID` | square-pickup-storefront | - | Your approved Square Sandbox application ID beginning sandbox-sq0idb-. Never a production application. |
| `BUYER_BOOTSTRAP_EXPIRES_AT` | square-pickup-storefront | - | Owner-approved UTC ISO deadline, future and no more than one hour after startup. Manual setup only; do not extend silently. PostgreSQL/storage charges continue. |
| `BUYER_BOOTSTRAP_PROJECT_ID` | square-pickup-storefront | - | Runtime project identity reference used by the setup hold; no hard-coded pilot project ID. |
| `BUYER_BOOTSTRAP_SERVICE_ID` | square-pickup-storefront | - | Runtime service identity reference used by the setup hold; no hard-coded pilot service ID. |
| `MERCHANT_ADMIN_SESSION_KEY` | square-pickup-storefront | - | Per-deployment canonical 32-byte base64url session key expression. Railway evaluates it on deployment; never publish the resulting key. |
| `SQUARE_SANDBOX_MERCHANT_ID` | square-pickup-storefront | - | The approved sandbox seller matching the application, location and token. |
| `SQUARE_SANDBOX_ACCESS_TOKEN` | square-pickup-storefront | (secret) | Your dedicated Square Sandbox access token. Enter privately in Railway; never copy into source, chat, logs or browser variables. |
| `MERCHANT_PICKUP_INSTRUCTIONS` | square-pickup-storefront | - | Reviewed customer pickup instructions, nonempty, maximum 500 characters. |
| `SQUARE_MERCHANT_WEBHOOK_PATH` | square-pickup-storefront | /api/commerce/webhooks | Signed merchant webhook path. Align the exact HTTPS origin plus this path with your Square Sandbox subscription. |
| `BUYER_BOOTSTRAP_ENVIRONMENT_ID` | square-pickup-storefront | - | Runtime environment identity reference used by the setup hold; no hard-coded pilot environment ID. |
| `SQUARE_SANDBOX_REQUESTS_ENABLED` | square-pickup-storefront | true | Permits Sandbox provider calls only in the configured merchant runtime; the initial setup hold itself makes no provider calls. |
| `SQUARE_MERCHANT_COMMERCE_ENABLED` | square-pickup-storefront | true | Selects merchant commerce behavior after manual schema/admin setup and explicit runtime cutover. |
| `SQUARE_PRODUCTION_PAYMENTS_ENABLED` | square-pickup-storefront | false | Keep false throughout Sandbox installation and acceptance. Real payments require separate merchant-specific readiness and activation. |
| `SQUARE_SANDBOX_WEBHOOK_SIGNATURE_KEY` | square-pickup-storefront | - | Private sandbox webhook signing key for the exact approved HTTPS origin plus /api/commerce/webhooks. |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `node scripts/merchant-bootstrap-hold.mjs`

**Category:** Starters · **Languages:** TypeScript, JavaScript, CSS, HTML

[View on Railway →](https://railway.com/deploy/square-pickup-storefront)
