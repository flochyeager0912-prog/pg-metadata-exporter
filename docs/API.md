# HTTP API

The backend exposes an HTTP API for scripted or headless use. In the container deployment the browser
calls `/api/…` and the frontend proxy forwards it to the backend with the prefix stripped — so
`/api/connections/open` reaches the backend as `/connections/open`. When calling the backend **directly**
(for example on `http://localhost:8100`), use the paths below without the `/api` prefix.

## Authentication headers

| Header | When required |
|---|---|
| `X-PGME-DB-Session` | On every `/dictionary/*` and `/er/*` route — the token returned by `POST /connections/open` |
| `X-PGME-Admin-Token` | Only when `PGME_ADMIN_TOKEN` is set — probe with `GET /admin/auth` |

Errors return a stable `code` with a human message: `DB_ERROR`, `VALIDATION`, `NO_SESSION`,
`SESSION_EXPIRED`, `ADMIN_AUTH`, `LICENSE_REQUIRED`, `HOST_NOT_ALLOWED`, `NOT_FOUND`, `RATE_LIMITED`,
`EXPORT_ERROR`, `EXPORT_UNAVAILABLE`, `DICTIONARY_ERROR`, `ER_ERROR`, `NOT_READY`.

## Connections

| Method | Path | Description |
|---|---|---|
| `POST` | `/connections/test` | Dial the target; report server version and latency. Retains nothing |
| `POST` | `/connections/open` | Open a pooled session; returns `session_token` |
| `DELETE` | `/connections/session` | Close the pool. Idempotent; never gated, so cleanup always works |

> `/connections/test` takes `username` / `password`; `/connections/open` takes `db_username` /
> `db_password`. The asymmetry is real — a common integration error.

## Data Dictionary — session + license required

| Method | Path | Description |
|---|---|---|
| `GET` | `/dictionary/schemas` | Schema list with object counts |
| `GET` | `/dictionary/schemas/{schema}/objects` | Paged object list (`kind`, `search`, `offset`, `limit` ≤ 500) |
| `GET` | `/dictionary/schemas/{schema}/tables/{table}` | Full table detail — columns, summary, indexes, constraints, partitions, dependencies |
| `POST` | `/dictionary/export` | Generate a dictionary. Returns binary; filename in `Content-Disposition` |

`POST /dictionary/export` takes `format` (`xlsx`·`csv`·`markdown`·`pdf`·`docx`), `scope`
(`table`·`schema`·`tables`·`base_tables`), `schema_name`, and `tables[]`. The `tables` scope (an explicit
multi-table list) is available via the API only.

## ER Explorer — session + license required

| Method | Path | Description |
|---|---|---|
| `GET` | `/er/schemas` | Schema list |
| `GET` | `/er/graph/schema/{schema}` | Logical overview. Filters: `include_views`, `include_matviews`, `include_sequences`, `include_partition_children` (all default `false`) |
| `GET` | `/er/graph/focus/{schema}/{table}` | Focused subgraph — `mode` = `neighborhood`·`dependencies`·`reverse`·`partitions`, `depth` 1–3 |
| `GET` | `/er/graph/partitions/{schema}/{table}` | Partition parent + direct children |
| `GET` | `/er/search?q=…` | Search names, comments and column names (`limit` ≤ 100) |
| `GET` | `/er/table/{schema}/{table}` | Table detail — identical payload to the Data Dictionary equivalent |

## Service, license, telemetry and admin

| Method | Path | Description |
|---|---|---|
| `GET` | `/health` · `/ready` | Liveness / readiness (`/ready` 503s until the control store is initialised) |
| `GET` | `/metrics` | Prometheus exposition — route templates only, no customer identifiers |
| `GET` | `/license/status` | Current state. Public. **First call on a fresh install starts the trial clock** |
| `POST` | `/license/activate` | Verify and store a license key (body field `license_key`) |
| `DELETE` | `/license/` | Remove the stored license (note the trailing slash) |
| `GET` | `/updates/check` | Version check. Never raises; failures are reported in the body |
| `GET` | `/telemetry/manifest` · `/telemetry/status` · `/telemetry/consent` | Privacy controls (public) |
| `PUT` | `/telemetry/consent` | Partial consent update |
| `POST` | `/telemetry/event` | Feature-analytics ingest — consent-gated and scrubbed |
| `DELETE` | `/telemetry/diagnostics` | Purge the local telemetry buffer |
| `GET` | `/admin/auth` | Whether an admin token is required (public, so the UI knows to prompt) |
| `GET` | `/admin/sysinfo` · `/admin/diagnostics` | System info / redacted diagnostic bundle |

## Example: open a session and list schemas

```bash
BASE=http://localhost:8100

# Open a session
TOKEN=$(curl -s -X POST "$BASE/connections/open" \
  -H "Content-Type: application/json" \
  -d '{"host":"localhost","port":5432,"database":"mydb","db_username":"reader","db_password":"..."}' \
  | python3 -c 'import sys,json; print(json.load(sys.stdin)["session_token"])')

# List schemas
curl -s "$BASE/dictionary/schemas" -H "X-PGME-DB-Session: $TOKEN"

# Close the session
curl -s -X DELETE "$BASE/connections/session" -H "X-PGME-DB-Session: $TOKEN"
```
