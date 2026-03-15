# Updating Daygle Mail Archiver

This page documents the recommended update workflow and the current behavior of `update.sh`.

## Supported options

```bash
./update.sh --check
./update.sh --force
./update.sh --skip-start
./update.sh --apply-db
./update.sh --help
```

## What `update.sh` does

- Fetches and merges latest code from your current git branch.
- Attempts to preserve local changes by committing current tracked changes before merge.
- Pulls Docker images.
- Rebuilds and restarts containers (`docker compose up -d --build --remove-orphans`) unless `--skip-start` is used.
- Falls back to no-cache rebuild if a normal build fails.
- Applies database schema updates (or only schema updates with `--apply-db`).

## What `update.sh` does NOT do

- It does not create a full database backup automatically.
- It does not write `./update_diffs/` snapshots.

## Recommended update workflow

1. Check update availability:

```bash
./update.sh --check
```

2. Create a full backup before applying updates:

```bash
./backup_restore.sh backup
```

3. Apply update:

```bash
# Interactive
./update.sh

# Non-interactive
./update.sh --force
```

4. If you used `--skip-start`, start services manually:

```bash
docker compose up -d --build --remove-orphans
```

## Rollback guidance

- Restore from backup if needed:

```bash
./backup_restore.sh restore <backup-file.tar.gz>
```

- For code-only rollback, use normal git recovery methods for your branch.

## Troubleshooting

- Merge conflicts: resolve conflicts and rerun `./update.sh`.
- Build failures:

```bash
docker builder prune -f
docker compose build --no-cache
docker compose up -d --remove-orphans
```

- Container start issues:

```bash
docker compose logs api --tail=200
docker compose logs worker --tail=200
```