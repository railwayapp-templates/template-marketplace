# Deploy Credential Protocol on Railway

Membership cards, tickets and collectibles you control yourself.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/credential-protocol)

## About

Credential Protocol is a self-hosted app for issuing membership cards, event tickets, collectibles, vouchers and certificates. Each card is signed with your own key and checked by your own server, so you can end any card at any time. You run it, you keep the member list, and you decide the rules.

Deploy it, log in, answer a few plain questions, and you have a working card system with your name on it.

Deploying gives you a private copy that belongs only to you: your own admin dashboard, your own signing key, your own member list and your own storage. Nothing is shared with other creators.

After you log in, you set your brand name, colors and what you offer, then paste a short piece of HTML into your website. Visitors get a sign-up box. Members get a card and a members page. You get a dashboard that shows who joined.

Instead of a long settings form, you pick a Recipe and answer a few everyday questions:

- A membership: one week, a month, three months, a year, forever, or a length you choose. A free trial is optional.
- Event tickets, with check-in at the door (a door link for your team, or scanning with a phone camera).
- A collectible: numbered editions ("No. 7 of 100") or unnumbered ones. Numbered editions can be locked so nobody can add more later.
- A release in parts, such as an EP, a photo set or a comic. A new piece opens each week, and people who collect them all unlock a bonus edition.
- A collection with a reward: collect three cards, get a fourth.
- Vouchers and discount or gift codes.
- Certificates for courses, workshops and achievements.

Cards can unlock things only your members see: downloads, links, files, a members-only page and a bulletin board. Members can renew, and reminders go out before a card expires.

Handing out cards in person? Create claim codes and print a sheet of QR codes. You can also show upcoming dates on a "What's on" calendar page.

Emails (welcome, receipt, reminder) can be edited in the dashboard and styled to match your brand. You connect the email service there too, so there are no settings files to edit and no server variables to set.

Safety: the dashboard has login lock-outs after repeated wrong passwords, request limits on public forms, and protection against forged requests. You can turn on an optional second login step using an authenticator app. Cards are signed with ECDSA (SHA-256), so a card that has been edited or copied from somewhere else will not verify. You can download a full backup at any time and restore it on another server.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| cred | [shiver444/cred](https://github.com/shiver444/cred) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `DATA_DIR` | /data | Where the app stores your members and keys on the attached storage Volume. Leave it as /data. |
| `ADMIN_SECRET` | (secret) | Your admin password for the dashboard. Choose a long one. |
| `SESSION_SECRET_KEY` | (secret) | Secret used to keep you signed in to the dashboard. Generated automatically, leave it as it is. |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Authentication · **Languages:** Python, JavaScript, Procfile

[View on Railway →](https://railway.com/deploy/credential-protocol)
