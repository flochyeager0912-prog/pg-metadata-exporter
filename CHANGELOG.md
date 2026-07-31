# Changelog

All notable changes to the PG Metadata Exporter distribution are documented here.
This project adheres to [Semantic Versioning](https://semver.org/).

Each entry corresponds to a published set of container images. To deploy a
specific release, set `PGME_VERSION` in your `.env` to the matching version and
run `docker compose pull && docker compose up -d`.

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
