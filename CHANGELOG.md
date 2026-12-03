# Changelog

All notable changes to this project are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html)
while in the `0.x` series. See [VERSIONING.md](VERSIONING.md).

## [Unreleased]

### Added

- `docker-compose.vps.yaml`, `deploy/Caddyfile` and `deploy/README.md`: VPS
  deployment with automatic HTTPS, private Postgres/Redis/GOWA and a migration
  path for existing data.

### Changed

- GOWA debug logging disabled and timezone set to `Asia/Kolkata` via compose
  (works without touching the git-ignored `gowa/src/.env`).
- Redis pinned to `redis:7-alpine` instead of the floating `redis:alpine`.

### Removed

- Obsolete `version:` key from `docker-compose.yaml`.

## [0.1.0] - 2026-12-03

### Added

- Single-repository layout: Chatwoot 4.20.2 plus GOWA (go-whatsapp-web-multidevice)
  vendored under `gowa/`, built from source through Docker Compose.
- Docker Compose stack: `rails`, `sidekiq`, `vite`, `gowa`, `postgres`
  (`pgvector/pgvector:pg16`), `redis`, `mailhog`.
- Three WhatsApp devices, each mapped to its own inbox, with per-device
  Chatwoot configs and automation rules for automatic assignment.
- Outbound email through Resend SMTP (`sales@tathagatatechnology.in`).
- Owner-only custom views (all open + one per employee) and shortened inbox names.
- Durable GOWA retry queue for Chatwoot forwards (`chatwoot_forward_queue` in
  SQLite): retries every 30 s, backoff from 1 minute up to 1 hour.

### Changed

- GOWA no longer depends on Rails at startup, so it keeps running (and keeps
  receiving WhatsApp messages) while Chatwoot is down.
- `restart: unless-stopped` added to `rails`, `sidekiq`, `vite` and `mailhog`
  so Chatwoot recovers on its own.
- Account renamed to "Tathagata Technology"; user emails moved from `@acme.inc`
  to `@tathagatatechnology.in`.
- `gowa/src/.env` cleaned: debug logging, timezone and a stale import DB URI.

### Removed

- "Acme Org" account, the temporary Website inbox and test conversations.
