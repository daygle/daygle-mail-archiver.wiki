# Backup and Restore

This page describes recommended backup and restore procedures for Daygle Mail Archiver.

If possible, prefer the included script at `./scripts/backup_restore.sh` — it performs a consistent backup of the PostgreSQL database and the `daygle_mail_archiver.conf` file, packages them into a single archive, and provides convenient `list`, `restore`, and `delete` operations.

## Quick Start (recommended)

Create a backup:

```bash
./scripts/backup_restore.sh backup
```

List available backups:

```bash
./scripts/backup_restore.sh list
```

Restore from a backup archive:

```bash
./scripts/backup_restore.sh restore daygle_mail_archiver_backup_20240105_120000.tar.gz
```

Delete a backup:

```bash
./scripts/backup_restore.sh delete daygle_mail_archiver_backup_20240105_120000.tar.gz
```

Notes:
- The script stores backups under `./backups/` by default (it will prompt for a location).
- Backups include the full database dump and `daygle_mail_archiver.conf` (which contains encryption keys). Keep them secure.

## Manual / Advanced Backups

For advanced users or automated tooling you can create backups manually. The `db` service name in `docker-compose.yml` is `db`, so these examples use `docker compose` to run commands against the database container.

Create a manual database dump and compress it:

```bash
cd /opt/daygle-mail-archiver
docker compose exec -T db pg_dump -U ${POSTGRES_USER:-daygle_mail_archiver} ${POSTGRES_DB:-daygle_mail_archiver} | gzip > backup_$(date +%Y%m%d_%H%M%S).sql.gz

# Backup configuration file
cp daygle_mail_archiver.conf backup_daygle_mail_archiver.conf
```

Windows notes:
- On Windows with Docker Desktop, run the script from WSL2 or a Linux-compatible shell. Running `docker compose` from PowerShell may work, but path handling differs — using WSL2 avoids many issues.
- You can copy backup files off the host using `docker cp` or by mapping a host directory into the container.

If your environment only has the legacy `docker-compose` binary, the `./scripts/backup_restore.sh` script detects and uses it automatically.

## Restoring Backups

Preferred: use the included script:

```bash
./scripts/backup_restore.sh restore <backup-file.tar.gz>
```

The script will instruct and confirm before overwriting data and will restore both the configuration file and the database.

Advanced / manual restore (dangerous — use with care):

```bash
# Stop API and worker to avoid writes during restore
docker compose stop api worker

# Restore database (example)
gunzip < backup_20240115_020000.sql.gz | docker compose exec -T db psql -U ${POSTGRES_USER:-daygle_mail_archiver} ${POSTGRES_DB:-daygle_mail_archiver}

# Restore configuration file (if you backed it up separately)
cp backup_daygle_mail_archiver.conf daygle_mail_archiver.conf

# Start services
docker compose start api worker
```

Warning: restoring will replace your current database and configuration file. Always verify the backup before restoring on production systems.

## Verification After Restore

After restoration completes, verify the system:

- Log in to the web UI and confirm authentication works
- Confirm fetch accounts are present in the UI and settings match expected values
- Check the email list and sample messages are visible
- Run a few search queries to ensure FTS indices are operational
- Check application logs for errors (API and worker)

## Quarantined Items and Backups

 Purge behaviour: when the worker purges expired quarantined entries it may also attempt to delete the original message from the source mail server if the global `retention_delete_from_mail_server` setting is enabled and the fetch account's provider supports deletion.
	- The backup archive produced by `./scripts/backup_restore.sh backup` contains the full database dump, including any quarantined raw email payloads stored in `quarantined_emails` (encrypted if `clamav_quarantine_encrypt` is enabled and a `CLAMAV_QUARANTINE_KEY` is configured).
	- Because quarantined raw data can contain sensitive or infected content, ensure backups that include quarantine data are stored securely and encrypted if retained off-site.
	- If you rely on quarantine retention to remove infected payloads from the system, remember that backups taken before the purge will still contain those items; plan backup retention and purge schedules accordingly.

## Automation and Scheduling

Example cron job (runs at 02:00 daily):

```cron
0 2 * * * /opt/daygle-mail-archiver/scripts/backup_restore.sh backup >> /var/log/daygle-backup.log 2>&1
```

Windows Task Scheduler: create a scheduled task that runs the above command in WSL2 or a Linux-compatible shell.

Retention policy example (rotate backups locally):
- Keep daily backups for 30 days
- Rotate to off-site/cloud storage for long-term retention

## Cloud Storage Examples

You can upload the archive created by the script to S3, GCS, Azure Blob, or Backblaze B2. The script produces a single `.tar.gz` file which is suitable for uploads with `aws s3 cp`, `gsutil cp`, or `az storage blob upload`.

## Best Practices

- Always run a backup before applying updates or making configuration changes
- Test your restore procedure on a staging system regularly
- Store backups off-site and encrypt them if they contain sensitive keys
- Limit access to the `./backups/` directory and any cloud storage buckets
- Use the included `./scripts/backup_restore.sh` script where possible — it handles consistency and includes metadata

## Troubleshooting

- If the script reports Docker Compose is unavailable, ensure `docker compose` or `docker-compose` is installed and accessible in your PATH
- If the script cannot find `daygle_mail_archiver.conf`, ensure it exists in the installation root or create it from `daygle_mail_archiver.conf.example`
- For very large databases, ensure the host has enough disk space and increase timeouts as needed

## Next Steps

- Schedule regular backups using your platform's scheduler
- Configure off-site storage for long-term retention
- Document your restore runbook for on-call responders

