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

**Cannot connect to a database**
- Verify host/port reachability from the container. For a DB on the host machine, use `localhost` or
  `host.docker.internal`.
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

**An export times out**
- Proxied requests are capped at 300 s. Export a narrower scope (prefer *Base tables only*).

**Row counts look wrong**
- They are planner estimates, never a `COUNT(*)`. Run `ANALYZE` on the target database.

## Logs

Structured logs go to container stdout (`docker compose logs -f backend`) and to a rotating, **redacted**
file inside the `pgme_data` volume. Set `PGME_LOG_FORMAT=json` for machine parsing.
