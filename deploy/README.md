# VPS deployment

Production stack: `docker-compose.vps.yaml` + Caddy (automatic HTTPS).
Only ports **80/443** are public; Postgres, Redis and GOWA stay internal.

## 1. Prerequisites

- VPS with Docker + Compose plugin (4 GB RAM recommended)
- Domain `A` record → VPS IP
- Firewall open: `22`, `80`, `443`

## 2. Environment

Create `.env` in the project root (copy `.env.example` and set at least):

```dotenv
DOMAIN=app.yourdomain.com
FRONTEND_URL=https://app.yourdomain.com
SECRET_KEY_BASE=<bundle exec rails secret>
POSTGRES_HOST=postgres
POSTGRES_USERNAME=postgres
POSTGRES_PASSWORD=<strong password>
POSTGRES_DATABASE=chatwoot
REDIS_URL=redis://:<password>@redis:6379
REDIS_PASSWORD=<strong password>
MAILER_SENDER_EMAIL=Your Company <sales@tathagatatechnology.in>
SMTP_ADDRESS=smtp.resend.com
SMTP_PORT=587
SMTP_USERNAME=resend
SMTP_PASSWORD=<resend api key>
SMTP_AUTHENTICATION=login
SMTP_ENABLE_STARTTLS_AUTO=true
DISABLE_ENTERPRISE=true
DISABLE_TELEMETRY=true
```

Keep `gowa/src/.env` alongside it (device settings + Chatwoot import config).

## 3. Start

```bash
docker compose -f docker-compose.vps.yaml up -d --build
docker compose -f docker-compose.vps.yaml run --rm rails bundle exec rails db:prepare
```

Open `https://app.yourdomain.com`. First user becomes the account owner.

## 4. GOWA setup

GOWA is not public. Tunnel it:

```bash
ssh -L 3001:127.0.0.1:3001 user@your-vps
# then open http://127.0.0.1:3001
```

New device → scan QR → give it a Chatwoot config (inbox + API token), exactly as
on the dev machine.

## 5. Move existing data

On the old machine:

```bash
docker compose exec -T postgres pg_dump -U postgres chatwoot_dev > chatwoot.dump
docker run --rm -v chatwoot_gowa_storages:/data -v "$PWD":/backup alpine \
  tar czf /backup/gowa_storages.tgz -C /data .
docker run --rm -v chatwoot_gowa_statics:/data -v "$PWD":/backup alpine \
  tar czf /backup/gowa_statics.tgz -C /data .
```

On the VPS (after containers exist):

```bash
docker compose -f docker-compose.vps.yaml exec -T postgres \
  psql -U postgres chatwoot < chatwoot.dump
docker run --rm -v chatwoot_gowa_storages:/data -v "$PWD":/backup alpine \
  sh -c 'rm -rf /data/* && tar xzf /backup/gowa_storages.tgz -C /data'
docker run --rm -v chatwoot_gowa_statics:/data -v "$PWD":/backup alpine \
  sh -c 'rm -rf /data/* && tar xzf /backup/gowa_statics.tgz -C /data'
```

Restart the stack. If WhatsApp rejects a copied session, re-scan that device's QR.

## 6. Updates

```bash
git pull
docker compose -f docker-compose.vps.yaml up -d --build
docker compose -f docker-compose.vps.yaml run --rm rails bundle exec rails db:migrate
```

## Notes

- `main` is the deployable branch; deploy only from it.
- Never publish `3001`, `5432` or `6379`.
- Back up the `postgres`, `gowa_storages` and `gowa_statics` volumes regularly.
