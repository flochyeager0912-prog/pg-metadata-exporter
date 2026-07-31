# Backup & restore

The only state the app owns is its **control store** — a SQLite database at `/data/control.db` inside the
`pgme_data` Docker volume. It holds the install id, admin settings, consent, the active license, and the
(already-scrubbed) telemetry buffer. **It never contains customer database data or credentials.**

## Back up

```bash
docker run --rm -v pgme_data:/data -v "$PWD":/backup alpine \
  tar czf /backup/pgme_data-backup.tar.gz -C /data .
```

## Restore

```bash
docker run --rm -v pgme_data:/data -v "$PWD":/backup alpine \
  sh -c "cd /data && tar xzf /backup/pgme_data-backup.tar.gz"
docker compose up -d
```

## What you do NOT need to back up

Target database credentials are never persisted — they live only in memory for the duration of a session.
There is nothing customer-specific to restore.

If the control store is lost, the consequence is bounded: a new install id is generated and the license
must be re-activated from the key you were issued.
