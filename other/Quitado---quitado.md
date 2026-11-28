# Deploy Quitado on Railway

Non-custodial USDC/USDT invoicing on Solana, straight to your wallet.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/quitado)

## About

Quitado is open-source, non-custodial invoicing in USDC and USDT on Solana, for people who work for
themselves. You create an invoice and send your client a link. The client pays from their own Solana
wallet, and the invoice marks itself paid as soon as the payment is confirmed on-chain. The money goes
straight to your wallet: Quitado never holds funds or keys, and it charges no fee.

&gt; **Early-stage software.** It works on Solana mainnet, but it is not yet recommended for production
&gt; use. Start with small amounts.

This template deploys your own Quitado instance: one container built from the project's Dockerfile, with
its SQLite database on a volume mounted at `/data`. One instance has one owner and one wallet. There is no
shared service and no account: you run it, and you sign in with an access secret that is generated for you
(read it in the service's **Variables** tab after the deploy).

What you fill in when you deploy:

| Variable             | What to put                                                                              |
| -------------------- | ---------------------------------------------------------------------------------------- |
| `QUITADO_RECIPIENT`  | The **public address** of your Solana wallet. Never your recovery phrase or private key. |
| `QUITADO_RPC_URL`    | A Solana mainnet RPC URL from a provider (the free public one is too limited). It contains a key: keep it private. |
| `QUITADO_OWNER_NAME` | Optional. Your name or business name, shown as "From" on invoices.                       |

`QUITADO_UTC_OFFSET_MINUTES` is set to `-180` (Brasília time); change it if you are elsewhere.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| quitado | [quitado-app/quitado](https://github.com/quitado-app/quitado) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `QUITADO_RPC_URL` | - | URL de RPC da Solana (mainnet), de um provedor como a Helius. Contém uma chave: não compartilhe. |
| `QUITADO_RECIPIENT` | - | Endereço público da sua carteira Solana, para onde o dinheiro vai. Nunca coloque a frase de recuperação. |
| `QUITADO_OWNER_NAME` | - | Opcional: seu nome ou o nome do seu negócio, que aparece como "De" nas faturas. |
| `QUITADO_ACCESS_SECRET` | (secret) | Senha para entrar no painel (/admin). É gerada automaticamente: depois do deploy, veja o valor na aba Variables do serviço. |
| `QUITADO_UTC_OFFSET_MINUTES` | -180 | - |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Other · **Languages:** TypeScript, Dockerfile, JavaScript

[View on Railway →](https://railway.com/deploy/quitado)
