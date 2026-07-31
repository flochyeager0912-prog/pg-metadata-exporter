# Upgrade guide

The app is stateless except for its control store (the `pgme_data` volume). Upgrades are safe and additive;
the control-store schema migrates automatically on start.

## Upgrade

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
same `pgme_data` volume. **For a major version change, back up the volume first** — see
[BACKUP_RESTORE.md](BACKUP_RESTORE.md).
