# Deploy Filestash on Railway

Web file manager for S3, FTP, SFTP, WebDAV and more

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/filestash-1)

## About

[Filestash](https://github.com/mickael-kerjean/filestash) is a web file manager that connects to S3, FTP, SFTP, WebDAV, SMB, Google Drive and many other storage backends.

This template runs the official `machines/filestash:latest` image with a persistent volume at `/app/data/state` for its configuration. The admin console lives at `/admin`; its password is the generated `ADMIN_PW` variable on the service (hashed at startup).

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Filestash | `machines/filestash:latest` | Web service |

## Configuration

- **Start command:** `sh -c 'export ADMIN_PASSWORD=$(perl -e '"'"'my @c=(".","/",0..9,"A".."Z","a".."z"); my $s=join("",map{$c[int(rand 64)]}1..22); print crypt($ARGV[0], "\$2b\$10\$".$s)'"'"' "$ADMIN_PW"); export APPLICATION_URL=https://$RAILWAY_PUBLIC_DOMAIN; exec /app/filestash'`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/data/state`

**Category:** Storage

[View on Railway →](https://railway.com/deploy/filestash-1)
