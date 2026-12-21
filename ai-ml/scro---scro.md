# Deploy scro on Railway

Self-hosted credential broker for AI coding agents

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/scro)

## About

scro is a self-hosted credential broker for AI coding agents: they use your
keys without holding them. The proxy keeps each credential as ciphertext and
attaches one only to a request the gate allows. Safe actions just work, risky
ones wait for a passkey tap on your phone, and every change that widens access
needs your passkey.

This template deploys three services, each with its state on a volume at
`/data`:

- **proxy**: the proxy process, with the vault. Machines reach it
  through Railway's TCP proxy.
- **gate**: the gate process, which decides each request and asks you.
- **caddy**: TLS for the gate app and the vault page, through Railway's TCP
  proxy. Caddy gets its certificates by DNS-01, with your Cloudflare token.

After the deploy, point both names at the caddy service's TCP proxy domain
with a CNAME each, and keep both records DNS only at Cloudflare. Then set up
the vault with the setup code from the proxy service's deploy logs. The guide
covers each step:
https://github.com/dsfaccini/scro/blob/main/gate/docs/deploy/railway.md

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| gate | [dsfaccini/scro](https://github.com/dsfaccini/scro) (branch: release) (root: gate) | Database |
| caddy | [dsfaccini/scro](https://github.com/dsfaccini/scro) (branch: release) (root: gate/deploy) | Database |
| proxy | [dsfaccini/scro](https://github.com/dsfaccini/scro) (branch: release) (root: proxy) | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | gate | 3000 | The port where the proxy process and Caddy reach the gate process. |
| `SCRO_GATE_ORIGIN` | gate | - | The gate app's origin. |
| `SCRO_GATE_VAULT_URL` | gate | - | The vault page's origin. |
| `SCRO_GATE_SEAM_SECRET` | gate | (secret) | The seam secret, from the proxy service. |
| `SCRO_GATE_PROXY_FETCH_URL` | gate | - | The read-through fetch, over Railway's private network. |
| `CF_API_TOKEN` | caddy | (secret) | A Cloudflare API token with Zone · DNS · Edit and Zone · Zone · Read on that zone only, for Caddy's certificates. |
| `SCRO_GATE_HOST` | caddy | - | The gate app's name, such as scro.example.com, in a zone on Cloudflare. |
| `SCRO_VAULT_HOST` | caddy | - | The vault page's name, such as vault.example.com, in the same zone. |
| `SCRO_GATE_UPSTREAM` | caddy | - | The gate process, over Railway's private network. |
| `SCRO_VAULT_UPSTREAM` | caddy | - | The vault listener, over Railway's private network. |
| `SCRO_PROXY_GATE_URL` | proxy | - | The gate process, over Railway's private network. |
| `SCRO_PROXY_UI_ORIGIN` | proxy | - | The gate app's origin. |
| `SCRO_PROXY_AGENT_HOST` | proxy | scro.agent | The agent host. |
| `SCRO_PROXY_FETCH_ADDR` | proxy | :8082 | The listener of the read-through fetch. |
| `SCRO_PROXY_PROXY_PORT` | proxy | - | The port the setup lines name: this service's TCP proxy port. |
| `SCRO_PROXY_PROXY_HOSTS` | proxy | - | The name machines reach the proxy at: this service's TCP proxy domain. |
| `SCRO_PROXY_SEAM_SECRET` | proxy | (secret) | The seam secret, generated at deploy. |
| `SCRO_PROXY_VAULT_ORIGIN` | proxy | - | The vault page's origin. |
| `SCRO_PROXY_VAULT_PLAINTEXT` | proxy | private-network | A plain-HTTP vault listener that answers only private peers, such as Caddy. |
| `SCRO_PROXY_GATE_AWS_FETCH_PATHS` | proxy | bedrock:/logging/modelinvocations | What the gate may read through the proxy process, from `gate/deploy/proxy-gate.env.example`. Set it again on each upgrade. |
| `SCRO_PROXY_GATE_FLY_FETCH_PATHS` | proxy | /v1/apps/*,/v1/apps/*/volumes/* | What the gate may read through the proxy process, from `gate/deploy/proxy-gate.env.example`. Set it again on each upgrade. |
| `SCRO_PROXY_GATE_GITHUB_FETCH_PATHS` | proxy | /repos/*/*,/repos/*/*/pulls/*,/repos/*/*/releases/*,/repos/*/*/compare/*,/repos/*/*/actions/workflows/*,/repos/*/*/pulls/*/reviews/*,/repos/*/*/contents/.github/workflows,/repos/*/*/contents/.github/workflows/*,/repos/*/*/actions/variables/*,/repos/*/*/agents/variables/*,/repos/*/*/environments/*/variables/*,/orgs/*/actions/variables/*,/orgs/*/agents/variables/* | What the gate may read through the proxy process, from `gate/deploy/proxy-gate.env.example`. Set it again on each upgrade. |
| `SCRO_PROXY_GATE_AWS_FETCH_OPERATIONS` | proxy | iam:GetGroupPolicy,iam:GetPolicy,iam:GetPolicyVersion,iam:GetRole,iam:GetRolePolicy,iam:GetUserPolicy,iam:ListAttachedRolePolicies,iam:ListRolePolicies,secretsmanager:GetResourcePolicy,sts:GetCallerIdentity | What the gate may read through the proxy process, from `gate/deploy/proxy-gate.env.example`. Set it again on each upgrade. |
| `SCRO_PROXY_GATE_GITHUB_FETCH_QUERIES` | proxy | 95ced8c26d18f509f89a2ca2ed26bb2d7046102c40e934f24da74be444757dcf,894a689b57f501dcbb40b99dae12be2debd78dbef0d0f60da2c4b958e6e57569,c254e05a6847622afe293e804539ee0ef1887fc2e112cb02ee7c1efd72d7ab97,116e647f75d89c3b9e7c6d049bdad66c5b574027140fa9660390bdb243e5d123,7a789377f4c407e7695912b40dc35d119bd711231c5a6d0571638e6a8317961d,70c8f36ca9aaba8ea5310cd74d3494f2a315a5b80cd54566b736530059aa35d2,70ed43f0c4305311c39d3372af98671df4071638337549a9d570e45ce49da996,6da98525ba2bf96dab4995775eab1c78afa3dafa8af75b66a286e7b744913719,2932840b4a2d0e115501aa1e1fa8e84159b6ff37acc5d2f917e133a7013c40c1,4d72752dfaa0b8b1d2fcd6880de2197ae5d4cb9950d2d75fee604f35cfd87fda,e1637f85a0bd8f4fd97933c0afd4a7f048750241db409019a97c60ba940bdd58,824af1f0d2e5674179dab51c264cee7a2de535920ad03cf0539dfb602654295c,9afeae7f62bc5258e347415459e41dff440ff2189b2a0d0606a457f03e168675,d5091891cca74873195dd681a7091c6815dd64ffc2d2a837d2821cc30a2e8399,21f09e07b905b904c8e2b19e86002509a3feb2cff62e3296e79e6c9aad35a275,aba2c2da7b68130715767a2876ea575d9df224cb19ee5090aebd733b49cdf94c | What the gate may read through the proxy process, from `gate/deploy/proxy-gate.env.example`. Set it again on each upgrade. |
| `SCRO_PROXY_GATE_RAILWAY_FETCH_QUERIES` | proxy | 54b52afd721a03aed62f4a6aafab495fd31e74ac1353908ad9865d251b0b9b56,222df4ad737f84141e8b020aec87b4fb51398bcfde380e81745756534f069fc5,571bea17d96b280a4131835742e7c3c249b0c0d07d7c95171b4afd198d58ae23,16f91ad5e40718cf169d4ba47bbdfe62b0fa2668ba43bc2a2982697c5546afce,8bd1878d6b836b162f0c1a80700a2edd1984930519233b2d97df24c8b6704ccd,d5a2d8a0c7527daae3b42f71eb72e86a0e3267413415e5feeab209d22ff4f1a0,ba7f02c944ed50f057bcf72e812c17538c1063914500b8363ab0dcbe9cd9a4b1,388444970a18580e5d0834d22942ae5c2bc73fc07281d6be5c61e8ccf0770ed5 | What the gate may read through the proxy process, from `gate/deploy/proxy-gate.env.example`. Set it again on each upgrade. |
| `SCRO_PROXY_GATE_AWS_FETCH_SUBRESOURCES` | proxy | acl,ownershipControls,policy,publicAccessBlock | What the gate may read through the proxy process, from `gate/deploy/proxy-gate.env.example`. Set it again on each upgrade. |
| `SCRO_PROXY_GATE_CLOUDFLARE_FETCH_PATHS` | proxy | /client/v4/zones/*,/client/v4/zones/*/dns_records/*,/client/v4/accounts/*/workers/workers/*,/client/v4/accounts/*/workers/scripts/*/settings,/client/v4/accounts/*/workers/dispatch/namespaces/*/scripts/*/settings,/client/v4/accounts/*/workers/services/*/environments/*/settings,/client/v4/accounts | What the gate may read through the proxy process, from `gate/deploy/proxy-gate.env.example`. Set it again on each upgrade. |

## Configuration

- **Volume:** `/data`
- **TCP Proxies:** 443
- **TCP Proxies:** 8080

**Category:** AI/ML · **Languages:** TypeScript, Go, JavaScript, Shell, CSS, Python, HTML, Astro, TLA, Lean, Dockerfile, Makefile

[View on Railway →](https://railway.com/deploy/scro)
