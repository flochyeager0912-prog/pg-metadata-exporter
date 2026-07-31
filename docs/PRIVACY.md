# Privacy

PG Metadata Exporter is privacy-first. It connects to your database using catalog-only queries and **never
reads table rows**. The guarantees below are properties of how the product behaves, not just documentation.

## What is NEVER collected or transmitted

Enforced by a deny-by-default scrubber that every outbound event passes through:

- Database passwords, connection strings
- SQL queries or query plans
- Table names, column names, schema names, database names
- Data values / rows / any business data
- Hostnames / IP addresses
- Usernames
- Object comments / content
- Exported documents

The scrubber keeps only an explicit allowlist of low-cardinality, non-identifying fields, drops everything
else, rejects nested values, and redacts secrets.

## Anonymous identity

Each install has a random UUID (`install_id`) generated once and stored locally. It is not derived from any
machine, user, or database attribute and cannot be linked back to you.

## Your controls (⚙ Settings → Privacy & Telemetry)

- Toggle anonymous telemetry, crash reporting, feature analytics, and update checks.
- Advanced Diagnostics is **off by default** (opt-in).
- Review the exact machine-readable manifest of what each level collects.
- Delete all locally-buffered diagnostics at any time.

## Where data goes

Nothing leaves the machine unless you configure an endpoint (`PGME_TELEMETRY_ENDPOINT`, `PGME_SENTRY_DSN`,
`PGME_UPDATE_ENDPOINT`). With none set, the app is fully offline. Local observability (metrics/logs) always
stays on your machine.
