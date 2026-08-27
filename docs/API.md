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
`EXPORT_ERROR`, `EXPORT_UNAVAILABLE`, `DICTIONARY_ERROR`, `ER_ERROR`, `NOT_READY`, `INDEX_ERROR`,
`CAPABILITY_DISABLED`, `UNSUPPORTED_INDEX`, `UNSAFE_STATEMENT`, `WHAT_IF_FAILED`.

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
| `GET` | `/dictionary/schemas/{schema}/selectable` | Every exportable object in the schema with its column count — what the Export Workstation's picker lists |
| `GET` | `/dictionary/schemas/{schema}/tables/{table}` | Full table detail — columns, summary, indexes, constraints, partitions, dependencies |
| `GET` | `/dictionary/export/fields` | The column / format / section catalog. **Needs no database session** |
| `POST` | `/dictionary/export/preview` | JSON preview of the document a given request would produce (`limit_tables` 1–10, `limit_rows` 1–200) |
| `POST` | `/dictionary/export` | Generate a dictionary. Returns binary; filename in `Content-Disposition` |

`POST /dictionary/export` takes `format` (`xlsx`·`csv`·`markdown`·`pdf`·`docx`·`html`·`json`), `scope`
(`table`·`schema`·`tables`·`base_tables`), `schema_name`, `tables[]`, `exclude[]`, and an optional
`options` object. The `tables` scope (an explicit multi-table list) is available via the API only.

- **`exclude[]`** expresses "the whole schema except these" without listing hundreds of names.
- **`options`** is the Export Workstation's layout — selected columns and their order, renamed headers,
  extra sections, row filters, sort order, document title. It is **entirely optional**: a request without
  it produces the exact document 1.0.0 produced, which golden regression tests lock in place.
- `html` is a self-contained printable page with no network requests; `json` is a stable-keyed payload
  for pipelines and snapshot diffing.
- Duplicate names in `tables[]` are de-duplicated, and filenames are sanitised before reaching
  `Content-Disposition`.

## ER Explorer — session + license required

| Method | Path | Description |
|---|---|---|
| `GET` | `/er/schemas` | Schema list |
| `GET` | `/er/graph/schema/{schema}` | Logical overview. Filters: `include_views`, `include_matviews`, `include_sequences`, `include_partition_children` (all default `false`) |
| `GET` | `/er/graph/focus/{schema}/{table}` | Focused subgraph — `mode` = `neighborhood`·`dependencies`·`reverse`·`partitions`, `depth` 1–3 |
| `GET` | `/er/graph/partitions/{schema}/{table}` | Partition parent + direct children |
| `GET` | `/er/search?q=…` | Search names, comments and column names (`limit` ≤ 100) |
| `GET` | `/er/table/{schema}/{table}` | Table detail — identical payload to the Data Dictionary equivalent |

## Index Intelligence — session + license required

Every route reads `pg_catalog` and the `pg_stat_*` views. Nothing here writes, and nothing here executes
a statement you supply.

| Method | Path | Description |
|---|---|---|
| `GET` | `/indexes/capabilities` | Server version, statistics observation window, which extension tiers are available and enabled |
| `GET` | `/indexes/schemas` | Schemas owning indexes, with counts and sizes |
| `GET` | `/indexes/overview` | Scorecard — totals, statistics window, access methods, top findings. Optional `schema` |
| `GET` | `/indexes/inventory` | Every index with full structure: columns, opclasses, flags, usage. Optional `schema` |
| `GET` | `/indexes/tables` | Per-table scan and write activity — the cost side of indexing. Optional `schema` |
| `GET` | `/indexes/findings` | All twelve rules' output, severity-ranked, each with evidence and remediation. Optional `schema` |
| `POST` | `/indexes/script` | A reviewed remediation script as `text/plain`. Body: `schema_name`, optional `codes[]`. **This product never runs it** |
| `POST` | `/indexes/bloat` | Exact bloat for one index via `pgstattuple`. Body: `schema_name`, `index_name` |
| `POST` | `/indexes/verify` | Structural verification of one index via `amcheck`'s `bt_index_check` |
| `POST` | `/indexes/what-if` | Plan a statement with hypothetical indexes added and/or real ones hidden |
| `POST` | `/indexes/refresh` | Drop this session's cached snapshot so the next read re-queries. Optional `schema` |

> **`/indexes/bloat` and `/indexes/verify` read every page of the index they are given.** They are
> per-index, on-demand operations — the findings sweep never triggers them, using the labelled bloat
> estimate instead. Each returns `403 CAPABILITY_DISABLED` when its `PGME_INDEX_ALLOW_*` variable is
> `false`, `404 NOT_FOUND` for an unknown index, and `400 UNSUPPORTED_INDEX` for an index kind the
> extension cannot handle.

> **`/indexes/what-if` is the only endpoint that accepts SQL.** It plans the statement with `EXPLAIN` and
> never executes it; HypoPG state is reset before the response returns, so no index is created or
> dropped. Only a single `SELECT` / `WITH` / `VALUES` / `TABLE` statement is accepted — multi-statement
> input, anything that modifies data or schema, and anything containing the `ANALYZE` keyword are refused
> with `400 UNSAFE_STATEMENT` before reaching the server, because `EXPLAIN ANALYZE` would run the query.
> Body: `statement`, optional `create_indexes[]` and `hide_index_oids[]`.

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
