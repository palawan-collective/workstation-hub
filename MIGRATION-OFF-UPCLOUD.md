# Migration off UpCloud — Cloudflare + Coolify only

Owner decision (12 Dec 2026): UpCloud VPS is temporary only. Get it up,
back everything up, move everything off, then cancel it. Going forward the
stack is **Cloudflare (DNS/edge) + Coolify (apps)** — no UpCloud dependency.

## Status

- UpCloud server (95.111.196.120) not yet answering (HTTP/SSH timeouts).
- Nothing migrated yet. No spending approved.

## Sequence (run as soon as the server answers)

1. **Inventory** — record what exists before touching anything:
   `docker ps`, Coolify apps/servers list, `/opt` directories, volumes,
   cron jobs, Caddyfile, DNS records pointing at the old IP.
2. **Back up everything** (trial servers can vanish):
   - `/opt/homepage` (Workstation app, data, hub, `.env` — secrets stay server-side/vault)
   - `/opt/social` (Caddyfile + Social Studio)
   - `/opt/susibooks`, `/opt/backups`, Coolify's own data volume
   - Export each Docker volume that holds data; copy backups off-server.
3. **Stand up the new Coolify home** — receiving server to be chosen by owner
   (suggestion: Hetzner CX-series, cheapest reliable option; confirm current
   price at purchase time). Install Coolify, restore/create apps there.
   No purchase without owner approval.
4. **Move apps + data**: redeploy each Coolify app on the new home, restore
   volumes/backups, re-point env secrets (never via git).
5. **Cloudflare cutover**: update the A records that pointed at
   95.111.196.120 (work, coolify, social, susi, code, …) to the new server IP.
   Verify each hostname end-to-end (login pages, apps, health endpoints).
6. **Forgejo** (code.merqato.digital): deploy via new Coolify home using
   `forgejo/docker-compose.yml`, then migrate KAPWA pilot repo.
7. **Decommission**: after verification, cancel the UpCloud trial server.

## Verification

- Every hostname resolves and serves its real app (not a login/error page).
- Workstation login + Quick Links work; Coolify shows all apps healthy.
- Backups restored once on the new home (test, not just taken).
- Only then: UpCloud cancelled.
