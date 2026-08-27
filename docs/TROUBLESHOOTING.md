# Troubleshooting

## First step: the diagnostic bundle

**⚙ Settings → Diagnostics → Download diagnostic bundle** produces a ZIP with system info, redacted logs,
and telemetry status — and **no** credentials, connection strings, or data values. It is generated on
demand and never transmitted anywhere; you choose the recipient. Send it to support instead of piecing
information together. (If `PGME_ADMIN_TOKEN` is set, downloading it requires the `X-PGME-Admin-Token`
header.)

> Review the bundle before sending it outside your organisation. It can contain hostnames, database names,
> and schema/table names, because it embeds the application log. It contains no credentials and no data
> values.

## Health & readiness

- `GET /health` — process is up.
- `GET /ready` — control store is reachable (503 until initialised).
- `GET /metrics` — Prometheus metrics (no customer identifiers).

```bash
curl http://localhost:8100/health
curl http://localhost:8100/ready
docker compose ps
docker compose logs -f backend
```

## Common issues

**UI won't load**
- `docker compose ps` — the frontend is health-gated on the backend, so it won't serve until the backend
  is healthy. Check `docker compose logs backend`.
- If you upgraded from 1.0.0 by changing `PGME_VERSION` alone, this is the expected symptom: the 2.x
  images require the 2.x compose file. `git pull` and recreate — see [UPGRADE.md](UPGRADE.md).

**A container exits at startup with "address already in use"**
- Under host networking the services bind 5174 and 8100 on the host itself, and those ports are fixed in
  2.x. `ss -ltnp '( sport = :5174 or sport = :8100 )'` to find the holder. Free the port, or put a
  reverse proxy in front — `PGME_FRONTEND_PORT` / `PGME_BACKEND_PORT` do not relocate anything.

**`network_mode: host` is rejected, or the UI is unreachable on macOS / Windows**
- Host networking is a Linux feature. Docker Desktop supports it opt-in from 4.34 — enable it, or run on
  a Linux host or VM.

**Cannot connect to a database**
- Use the host string any other client on this machine would use: `localhost` for a local server, the LAN
  or VPN address for a remote one. `host.docker.internal` is no longer needed — the backend shares the
  host's network stack, including VPN routes.
- Confirm PostgreSQL listens on that interface and `pg_hba.conf` admits the connection.
- If `PGME_CONNECT_ALLOWLIST` is set, the target host must match it (you'll get `HOST_NOT_ALLOWED` / 403
  otherwise). There is no wildcard matching.

**429 Too many requests**
- The per-IP connection rate limit (`PGME_RATE_LIMIT_PER_MIN`) tripped. Raise it or set `0` to disable.

**"Session expired" after inactivity**
- Idle sessions are reaped after `PGME_SESSION_IDLE_TIMEOUT` seconds, and pools do not survive a restart.
  Reconnect.

**Everything returns 403 `LICENSE_REQUIRED`**
- The trial elapsed or the license expired — there is no grace period. Go to ⚙ Settings → License.

**License shows "invalid"**
- The key doesn't verify against the configured public key (`PGME_LICENSE_PUBLIC_KEY`). Confirm the public
  key your vendor provided is set.

**Updates say "not configured"**
- Set `PGME_UPDATE_ENDPOINT`. Update checks also require the `update_checks` privacy toggle to be on.

**Queries time out on large catalogs**
- Raise `PGME_STATEMENT_TIMEOUT_MS` and/or `PGME_POOL_COMMAND_TIMEOUT`.

**An export times out, or returns 502 / 503 / 504**
- The bundled proxy caps a request at 1800 s (raised from 300 s in 1.0.0). The UI now renders these as a
  readable message rather than hanging on the nginx HTML error page.
- Export a narrower scope. In the Export Workstation, switching off the Statistics / Indexes /
  Constraints / Partitioning / Dependencies sections skips their catalog queries entirely — a
  columns-only export costs two queries in total.

**An Index Intelligence capability shows as unavailable**
- `hypopg`, `pgstattuple` and `amcheck` each require that extension on the *target* database. The
  workspace reports the capability unavailable and carries on without it; everything else works.
- If the extension is installed, check that `PGME_INDEX_ALLOW_HYPOPG` / `_PGSTATTUPLE` / `_AMCHECK` are
  not set to `false`. A capability disabled by configuration returns `403 CAPABILITY_DISABLED`.

**"Unused index" findings show low confidence**
- The observation window from `pg_stat_database.stats_reset` is shorter than
  `PGME_INDEX_MIN_OBSERVATION_DAYS` (default 7). Statistics were reset recently, or the server has not
  been up long. Note also that index usage is counted per node — a replica may be using an index this
  node reports as unused.

**Row counts look wrong**
- They are planner estimates, never a `COUNT(*)`. Run `ANALYZE` on the target database.

## Logs

Structured logs go to container stdout (`docker compose logs -f backend`) and to a rotating, **redacted**
file inside the `pgme_data` volume. Set `PGME_LOG_FORMAT=json` for machine parsing.
