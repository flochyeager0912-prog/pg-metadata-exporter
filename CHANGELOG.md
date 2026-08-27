# Changelog

All notable changes to the PG Metadata Exporter distribution are documented here.
This project adheres to [Semantic Versioning](https://semver.org/).

Each entry corresponds to a published set of container images. To deploy a
specific release, set `PGME_VERSION` in your `.env` to the matching version and
run `docker compose pull && docker compose up -d`.

## [2.1.0] — 2026-08-27

The first 2.x release published from this repository. It adds a third workspace,
rebuilds the export experience, and makes catalog collection roughly three orders
of magnitude cheaper on large schemas.

> **This release changes how the containers attach to the network and is not a
> drop-in replacement for 1.0.0.** Read the upgrade notes at the end of this
> entry before pulling. Deployment files from 1.0.0 will not run the 2.x images.

### Added

- **Index Intelligence workspace** — a third workspace alongside the Data
  Dictionary and ER Explorer, sharing the same connection and license gate.
  - **Inventory** of every index with its real structure: access method,
    uniqueness, partial predicate, expression, `INCLUDE` columns, per-column
    operator class, collation, sort direction and `reloptions`, plus badges for
    invalid, clustered, replica-identity, constraint-backed, partitioned-parent
    and attached-partition indexes.
  - **Findings engine** with twelve rules — invalid indexes, exact duplicates,
    redundant prefixes, unindexed foreign keys, bloat, unused indexes,
    never-analysed expression indexes, write amplification, sequential-scan
    hotspots, BRIN candidates, collation version drift and planner
    misconfiguration. Each finding carries its evidence, a confidence level, the
    risk of acting, and exact remediation SQL.
  - **Statistics honesty** — every "unused" verdict is qualified by the
    observation window derived from `pg_stat_database.stats_reset`, degrades to
    low confidence below `PGME_INDEX_MIN_OBSERVATION_DAYS` (default 7), and
    always warns that index usage is counted per node, so a replica may depend
    on an index this node calls unused.
  - **Usage and write cost** per table: scan ratios, HOT-update ratio and index
    maintenance load.
  - **Remediation scripts** as a downloadable `.sql`, identifier-quoted and
    annotated with risk. **The product never executes DDL** — you run the script.
  - **Three optional capabilities, all read-only and all on by default**:
    what-if analysis via `hypopg`, exact bloat via `pgstattuple`, and structural
    verification via `amcheck`. Each reports itself unavailable when its
    extension is absent, so the workspace works unchanged without any of them.
    `pgstattuple` and `amcheck` read every page of the index they are given, so
    they run per index on request, never across a schema. Configure with
    `PGME_INDEX_ALLOW_HYPOPG` / `_PGSTATTUPLE` / `_AMCHECK`.
  - New read-only endpoints under `/indexes/*`, license-gated like the rest.

- **Export Workstation** — the Export button now opens a full-screen,
  print-preview-style dialog. Choose exactly which tables go into the document,
  choose and reorder its columns from a 24-field registry, rename any header, add
  Statistics / Indexes / Constraints / Partitioning / Dependencies sections,
  filter rows (PII-only, PK-only, NOT NULL-only, date-only, name contains,
  exclude list), set table and column ordering, retitle the document, and watch a
  live preview update as you work. Layouts save as named presets **in the
  browser** — never in the control store.

- **Column-level constraint reporting** — three new dictionary columns:
  **Constraints** (PK · FK · UNIQUE · CHECK · EXCLUDE for that column),
  **Parent Table** and **Parent Column**. Composite keys are position-matched, so
  each column of a multi-column foreign key names its own parent.

- **HTML and JSON export formats.** HTML is a self-contained printable page with
  no network requests — it works from `file://`, and Ctrl+P produces a clean
  paginated PDF with repeating headers. JSON is a stable-keyed payload for
  pipelines and snapshot diffing.

- **New API endpoints** — `GET /dictionary/export/fields`,
  `POST /dictionary/export/preview`,
  `GET /dictionary/schemas/{schema}/selectable`, and the `/indexes/*` family.
  See [docs/API.md](docs/API.md).

### Performance

- **Bulk catalog reads for exports.** The export pipeline previously issued up to
  ten sequential queries *per table*. Each catalog area is now fetched in one
  set-based query for the entire selection, turning 4 000+ round trips into a
  fixed handful regardless of table count. On a 449-table schema over a VPN
  (~200 ms RTT) catalog collection fell from roughly 15 minutes to under a second.
- **Skip-on-disable for optional sections.** Indexes, constraints, partitions and
  dependencies are only queried when the corresponding section is switched on. A
  columns-only export costs two queries in total.
- Export rendering runs off the event loop, so a 300-table document no longer
  stalls every other request while it is generated.

### Changed

- **Host networking.** `backend` and `frontend` both run with
  `network_mode: host`. The backend inherits the host's full network stack — VPN
  routes, LAN addresses, `localhost` — so a database reachable from this machine
  is reachable from the tool using the identical host string. It also bypasses
  Docker's published-port DNAT, which Cloudflare WARP and some corporate VPNs
  reset. `ports:` and `extra_hosts:` are gone from both services, superseded.
- **The UI and API ports are now fixed** at 5174 and 8100. `PGME_FRONTEND_PORT`
  and `PGME_BACKEND_PORT` no longer relocate them; put a reverse proxy in front
  if you need a different port.
- **Proxy timeout raised from 300 s to 1800 s.** The old ceiling produced a 504
  on large-schema exports over high-latency links while the backend was still
  making progress.
- **XLSX exports no longer carry Excel autofilter dropdowns.** Header rows stay
  frozen, but the filter buttons are gone. A dictionary is meant to be read
  whole, and a filter left applied silently hides rows from the next reader.
- **"Base tables" filter in the table picker** now *selects* that set rather than
  merely filtering it, the workstation opens with it selected, and a warning
  appears when a filter hides selected objects that would still export.
- **The table list is windowed rather than capped.** It previously rendered only
  the first 400 matches, leaving the rest unreachable on large schemas. Every
  match is now scrollable, and the footer reports match count, how many are
  selected, and their row total.
- PDF table cells wrap inside their column instead of widening the table off the
  page; DOCX switches to landscape automatically beyond nine columns.

### Fixed

- **504 gateway errors now surface a readable message.** The nginx error page
  previously reached the UI as a non-JSON body and left the export spinner
  hanging indefinitely. 502, 503 and 504 responses now explain what to do.
- A control character in a `COMMENT ON` no longer fails an entire XLSX export.
- Duplicate table names in an export request are de-duplicated, so a table cannot
  appear twice or collide on an XLSX sheet title.
- Popovers dismiss on outside-click and Escape.
- **The version the app reports now matches the image running.** `PGME_APP_VERSION`
  is derived from `PGME_VERSION` in the compose file; previously the backend fell
  back to a compiled-in default, so `/health`, the `pgme_app` metric and
  ⚙ Settings → Updates all advertised the wrong release.

### Security

- **The one endpoint that accepts SQL** (`POST /indexes/what-if`) plans it with
  `EXPLAIN` and never executes it. Only a single `SELECT` / `WITH` / `VALUES` /
  `TABLE` statement is accepted; multi-statement input, anything that modifies
  data or schema, and anything containing the `ANALYZE` keyword are refused
  before reaching the server — `EXPLAIN ANALYZE` would run the statement.
- Generated remediation SQL quotes every identifier, so a table named
  `Order "Details"` cannot break out of the script.
- Export filenames are sanitised before reaching `Content-Disposition`, so a
  schema or table name cannot inject a header directive or imply a second file
  extension.
- Telemetry additions are counts and enums only — `finding_count`,
  `index_count`, `field_count`, `section_count` and a `custom_spec` boolean
  describing the *shape* of an export. No schema, table, index or column name is
  ever emitted; the deny-by-default scrubber is unchanged.
- Export presets live in the browser's `localStorage`, never in the control
  store, keeping the "control store holds no customer catalog data" invariant.
- **Host networking removes container network isolation.** Both services are
  reachable on every interface the host listens on. Firewall the machine or
  front it with a reverse proxy before sharing the URL — see the
  [hardening checklist](docs/ADMINISTRATION_GUIDE.md#7-hardening-for-a-shared-deployment).

### Upgrade notes

**Take the deployment files, not just the image tag.** 2.x images will not run
under a 1.0.0 compose file: the frontend's nginx listens on 5174 instead of 80
and proxies to `127.0.0.1:8100`, which only resolves under host networking. A
1.0.0 `docker-compose.yml` with `PGME_VERSION=2.1.0` produces a UI that never
loads.

```bash
git pull                                   # take the 2.1.0 deployment files
# merge any local edits from your .env into the new .env.example, then:
docker compose down
docker compose pull
docker compose up -d
curl -fsS http://localhost:8100/health
```

- **Back up the `pgme_data` volume first.** This is a major version change. See
  [docs/BACKUP_RESTORE.md](docs/BACKUP_RESTORE.md). Your license, settings and
  install id are preserved by the upgrade; the backup is the safety net for the
  rollback path.
- **Linux, or Docker Desktop 4.34+.** `network_mode: host` is a Linux feature.
  On macOS or Windows it needs the opt-in host-networking support in Docker
  Desktop 4.34 or newer.
- **Check for port conflicts before starting.** Under host networking the
  services bind 5174 and 8100 on the host itself, and a conflict is now a
  startup failure rather than a remappable one:
  `ss -ltnp '( sport = :5174 or sport = :8100 )'`.
- **`PGME_FRONTEND_PORT` / `PGME_BACKEND_PORT` no longer move the ports.** If you
  relied on remapping in 1.0.0, put a reverse proxy in front instead.
- **If you scrape metrics**, update the Prometheus target from `backend:8100` to
  `host.docker.internal:8100` — the Compose service name no longer resolves.
- Sessions do not survive the restart; users reconnect. Nothing else to do.

[2.1.0]: https://github.com/flochyeager0912-prog/pg-metadata-exporter/releases/tag/v2.1.0

---

## [1.0.0] — 2026-07-15

First public distribution release.

### Features
- **Data Dictionary Explorer** — browse schemas and objects; per-table column
  dictionary with type, size, mandatory, primary-key, PII and date flags,
  indexes, constraints, partitions, dependencies and storage statistics. Export
  as XLSX, CSV, Markdown, PDF or DOCX scoped to a table, a full schema, or base
  tables only.
- **Interactive ER Diagram** — schema-overview, neighborhood, depends-on,
  referenced-by and partition-hierarchy graph modes; relationship-depth
  selector; partition-aware nodes; global search; PNG export rendered fully in
  the browser.
- **Read-only by construction** — every query targets PostgreSQL system
  catalogs and statistics views; no user-table rows are ever read.
- **Quiet by default** — telemetry, crash reporting and update checks are inert
  until an endpoint or DSN is configured.
- **Offline-first licensing** — Ed25519-signed keys verified locally, with a
  built-in time-limited trial.
- **Local observability** — Prometheus `/metrics`, structured logging with
  secret redaction, and `/health` / `/ready` probes.
- **Security controls** — SSRF host allowlist, per-IP rate limiting, security
  headers, optional admin token, and non-root backend container.

### Deployment
- Published `pgme-backend` and `pgme-frontend` container images.
- Single `docker compose up -d` deployment with a persistent named volume,
  health checks and automatic restart.

[1.0.0]: https://github.com/flochyeager0912-prog/pg-metadata-exporter/releases/tag/v1.0.0

> **On the `2.0.0` image tag.** Images tagged `2.0.0` exist in the registry. They
> predate the host-networking change and run under the 1.0.0 deployment files,
> but no release of this repository was ever published for them, so they are
> undocumented and unsupported. Use `2.1.0`.

---

## Release template

Copy the block below for each new release. Keep entries user-facing —
operational behaviour and deployment impact, not internal implementation.

```markdown
## [X.Y.Z] — YYYY-MM-DD

### Added
- New user-visible capabilities.

### Changed
- Behaviour changes operators should know about (defaults, endpoints, settings).

### Fixed
- Resolved issues visible to users or operators.

### Security
- Security-relevant fixes or hardening.

### Upgrade notes
- Anything to do before or after `docker compose pull && docker compose up -d`
  (for example a settings change, or "back up the pgme_data volume first").

[X.Y.Z]: https://github.com/flochyeager0912-prog/pg-metadata-exporter/releases/tag/vX.Y.Z
```

### Versioning policy

- **MAJOR** — incompatible operational changes (for example a control-store
  migration that cannot be rolled back, or a removed setting).
- **MINOR** — new functionality in a backward-compatible way.
- **PATCH** — backward-compatible fixes.

Every release publishes container images tagged with the same version. Pin
`PGME_VERSION` to an exact version for reproducible deployments.
