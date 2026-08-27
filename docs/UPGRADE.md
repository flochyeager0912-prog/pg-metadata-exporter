# Upgrade guide

The app is stateless except for its control store (the `pgme_data` volume). Upgrades are safe and additive;
the control-store schema migrates automatically on start.

## Upgrading from 1.0.0 to 2.x — read this first

**A 2.x image will not run under 1.0.0 deployment files.** The 2.x frontend's nginx listens on 5174
instead of 80 and proxies to `127.0.0.1:8100`, which only resolves under `network_mode: host`. Setting
`PGME_VERSION=2.1.0` in a 1.0.0 checkout produces a UI that never loads and a confusing set of symptoms.

Take the files and the tag together:

```bash
# 1. Back up the control store — this is a major version change.
docker run --rm -v pgme_data:/data -v "$PWD":/backup alpine \
  tar czf /backup/pgme_data-backup.tar.gz -C /data .

# 2. Confirm 5174 and 8100 are free. They are fixed in 2.x and a conflict is a
#    startup failure, not something you can remap.
ss -ltnp '( sport = :5174 or sport = :8100 )'

# 3. Take the new deployment files, then merge your local .env edits into the
#    new .env.example.
git pull

# 4. Recreate.
docker compose down
docker compose pull
docker compose up -d
curl -fsS http://localhost:8100/health
```

Then check the rest of the 2.x behaviour changes:

| Change | What to do |
|---|---|
| Host networking replaces published ports | Nothing, unless you firewalled by container. Both services now bind on the host on every interface — firewall the machine or front it with a reverse proxy |
| Ports fixed at 5174 / 8100 | `PGME_FRONTEND_PORT` and `PGME_BACKEND_PORT` no longer relocate them. Use a reverse proxy if you need different ports |
| Database host strings | Drop `host.docker.internal`; use the host string any other client on this machine would use |
| Prometheus scrape target | Change `backend:8100` to `host.docker.internal:8100` — the Compose service name no longer resolves |
| macOS / Windows | `network_mode: host` needs Docker Desktop 4.34+ with host networking enabled |

Full detail is in the [CHANGELOG](../CHANGELOG.md#210--2026-08-27).

## Upgrade (within a major version)

1. Update `PGME_VERSION` in your `.env` to the new release version. Available versions are on the
   [Releases page](https://github.com/flochyeager0912-prog/pg-metadata-exporter/releases) and in the
   [CHANGELOG](../CHANGELOG.md).
2. Pull and recreate:

```bash
docker compose pull
docker compose up -d
curl -fsS http://localhost:8100/health
```

The `pgme_data` volume is preserved, so your license, settings, and install id survive the upgrade.

> **Sessions do not survive a restart.** Connection pools are in memory by design, so users will need to
> reconnect. On a shared instance, check `pgme_active_sessions` before restarting.

## Check your version

**⚙ Settings → Updates** shows the installed version and — if an update endpoint is configured
(`PGME_UPDATE_ENDPOINT`) — whether a newer release or a security update exists.

## Rollback

Because the control store is forward-compatible within a major version, you can roll back by setting
`PGME_VERSION` to the previous version and re-running `docker compose pull && docker compose up -d` on the
same `pgme_data` volume.

**Rolling back across the 1.x/2.x boundary means reverting the deployment files too**, not just the
version pin — check out the 1.0.0 tag of this repository and restore your control-store backup onto the
`pgme_data` volume. This is why the upgrade checklist backs the volume up first; see
[BACKUP_RESTORE.md](BACKUP_RESTORE.md).
