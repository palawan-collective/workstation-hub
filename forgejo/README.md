# Forgejo — code.merqato.digital

Self-hosted Forgejo (the code home): private repositories, history, issues and
releases, replacing GitHub gradually. The Workstation Hub stays the HQ
dashboard; Forgejo holds the actual code. The public site's backoffice stays
a separate, content-only editor.

**Status: pilot proven locally, production staged — not yet deployed.**

**Owner directive (12 Dec 2026): do not use the VPS directly until the owner
says so. Production deployment is through Coolify + Cloudflare DNS only** —
no SSH, no hand-run Docker on the server.

## What the local pilot proved (12 Dec 2026)

- Forgejo `15.0.13` (official Docker image `codeberg.org/forgejo/forgejo:15`)
  runs loopback-only on this workstation (`127.0.0.1:3055`).
- Registration disabled, repositories private-by-force, sign-in required to view.
- Organisation `palawan-collective`; owner account `david` (admin).
- Dedicated agent account `merqato-agent` (not admin) in team **Agents** with
  write on repo code/issues/pulls/releases/wiki/projects only — it cannot
  manage users or backups. Agent token is repository-scoped.
- Pilot repo `palawan-collective/kapwa-hospitality-os` pushed as the agent and
  cloned back clean: HEAD `02de8650f7056f6d6c6a85e48e77b4263888482b`, 437 files.
- Lesson learned: clone must be full history (`git fetch --unshallow`) —
  Forgejo rejects pushes from shallow clones.
- Lesson learned: on Windows a bind-mounted SQLite data folder crashed
  Forgejo (SIGBUS); the pilot uses a Docker volume locally. In Coolify,
  attach persistent storage at `/data`.

## Deploy checklist (via Coolify + Cloudflare only, when the owner re-enables the server)

1. **Coolify:** create a new app from this folder's `docker-compose.yml`
   (Docker Compose deployment type), attach persistent storage at `/data`,
   set the domain to `code.merqato.digital`, deploy.
2. **Cloudflare:** `A` record `code` → Coolify server IP, proxied (orange cloud),
   matching how the other Coolify hostnames are wired.
3. **First-run setup** (scripted, same flow as the pilot): generate the owner
   password (store it in Coolify env / the vault, never in git), submit the
   install form (SQLite, registration off, sign-in required), create org
   `palawan-collective`, agent user `merqato-agent`, team `Agents` with
   `units_map` write for code/issues/pulls/releases/wiki/projects, and a
   repository-scoped agent token stored server-side only.
4. **Pilot migration:** from a full clone of
   `palawan-collective/kapwa-hospitality-os`, push `main` to Forgejo as the
   agent; verify `git ls-remote` and a clean clone-back. Keep GitHub as the
   mirror during transition — do not delete or repoint anything yet.
   (`new-website-` still auto-deploys from GitHub to Vercel; moving it waits
   until a replacement trigger — deploy hook or Coolify — is chosen.)
5. **Owner hardening via browser:** enable passkey/WebAuthn or 2FA on the
   owner account; confirm a logged-out visit shows only the sign-in page.
6. **Backup:** confirm the Forgejo `/data` storage is included in backups and
   test-restore it once before batch-migrating repositories.

## Verification

```bash
curl -s -o /dev/null -w '%{http_code}\n' https://code.merqato.digital/user/login   # 200 sign-in page
curl -s https://code.merqato.digital/api/v1/version                               # requires sign-in (403 logged out)
```

Plus: clone + push the pilot repo as `merqato-agent`, confirm the agent is
not an admin, and confirm registration is closed. Only after all of that,
batch-migrate the remaining repositories the same way.

## Not in v1

- SSH git access (HTTPS git only through Coolify/Cloudflare).
- Forgejo Actions runner (executes code; enable only for trusted repos).
- Deleting GitHub repos (transition mirror stays until Forgejo backup/restore
  has been tested).
- Any direct VPS/SSH use (owner directive until he says otherwise).

## Current live setup (12 Dec 2026) — Cloudflare Tunnel from the owner PC

`code.merqato.digital`, `work.merqato.digital` and `social.merqato.digital`
are **live now**, served from this workstation through Cloudflare Tunnel
(owner model: apps live on the owner's machine, Cloudflare in front).
Verified 12 Dec 2026: all three return 200 (Forgejo registration off,
sign-in required).

- Tunnel: `merqato-local-pc` (id `38730146-0013-4d62-99fc-1f7aac1d1ae8`),
  remotely managed. Routes:
  `code.merqato.digital` → `http://127.0.0.1:3055` (Forgejo pilot),
  `work.merqato.digital` → `http://127.0.0.1:3005` (Workstation Hub),
  `social.merqato.digital` → `http://127.0.0.1:8000` (BrightBean Studio).
- DNS: CNAMEs `code`, `work`, `social` → `<tunnel-id>.cfargotunnel.com`,
  proxied. (The earlier `A` records to the old server IP were removed.)
- Local services (loopback/hidden processes, auto-start at logon via Startup
  `.bat` files; launchers in `%USERPROFILE%\.merqato\`, logs in `...\logs\`):
  - Workstation: `start-workstation.ps1` — `python app\server.py` with
    `WS_PORT=3005`, `WS_DATA_DIR=<repo>\data`, `WS_STATIC_DIR=<repo>\app\static`.
    This is a fresh local instance (own session secret + data); server-side
    data was unreachable — merge back if that machine returns.
  - Social (BrightBean Studio, `merqato-social` clone — replaces the old
    Social Content Factory tool, removed 12 Dec 2026): Docker Compose in
    that folder (`app` + `worker` + `postgres` + one-shot `migrate`), base
    compose file only (the repo's dev override stays out), loopback ports
    via `%LOCALAPPDATA%\Temp\opencode\brightbean-loopback.yml`. Local `.env`
    there is gitignored: generated `SECRET_KEY`/`ENCRYPTION_KEY_SALT`,
    `ALLOWED_HOSTS` incl. `social.merqato.digital`,
    `APP_URL=https://social.merqato.digital`, `SIGNUP_MODE=closed`.
    Owner admin: `david` (superuser); password only in
    `%USERPROFILE%\.merqato\brightbean-admin.txt`. Containers restart
    `unless-stopped` (incl. postgres, set via `docker update`).
  - Restart any of them: run its launcher, or reboot and log on — Startup
    runs `MerQatoTunnel.bat` and `MerQatoWorkstation.bat`; Docker Desktop
    autostart brings back Forgejo and BrightBean. Manual BrightBean restart:
    `docker compose -f docker-compose.yml -f %LOCALAPPDATA%\Temp\opencode\brightbean-loopback.yml up -d`
    from the `merqato-social` folder.
- Connector: `cloudflared` runs on the owner PC from
  `%USERPROFILE%\.merqato\cloudflared\` (binary + `token-command.txt` — the
  token lives only there and in Cloudflare, **never in git**). It auto-starts
  at logon via `MerQatoTunnel.bat` in the Windows Startup folder; launcher:
  `start-tunnel.ps1` in the same folder. Logs: `cloudflared.log(.err)` there.
- Manual restart if ever needed:
  `powershell -ExecutionPolicy Bypass -File %USERPROFILE%\.merqato\cloudflared\start-tunnel.ps1`
- Limits: the public address works only while the PC is on and the connector
  is running. The Coolify production deploy above remains the end state once
  a reachable Coolify home exists; GitHub stays as the transition mirror
  until Forgejo backup/restore is tested.
