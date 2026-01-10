```markdown
# Updating Daygle Mail Archiver

This page documents the recommended process for updating Daygle Mail Archiver, what the included `update.sh` script does, and safety precautions (backups, rollback tips).

## What `update.sh` does

- Fetches and merges the latest code from the currently checked-out git branch (uses `git fetch` + `git merge` and attempts to preserve local changes by saving diffs and committing current state)
- Saves local diffs to `./update_diffs/` when uncommitted changes exist
- Pulls new Docker images via Docker Compose (`docker compose pull`)
- Builds and starts containers (`docker compose up -d --build --remove-orphans`) with fallback to rebuilding without cache if required
- Cleans up dangling images and optionally prunes build cache

## What `update.sh` does NOT do

- It does NOT automatically create a full PostgreSQL database backup. It saves repository diffs and commits local changes, but database state is not backed up by the script.

## Recommended update workflow

1. Review the current running state and any pending changes:

```bash
# Show running containers and logs
docker compose ps
docker compose logs --tail=200 api
```

2. Create a full backup (database + configuration) before updating (required for safe rollback):

```bash
# Run the included backup script which contains DB dump and config
./scripts/backup_restore.sh backup
```

3. (Optional) Pull latest repo changes and inspect differences first:

```bash
# Check remote changes without applying
./update.sh --check
```

4. Apply the update (interactive):

```bash
./update.sh
```

Or run non-interactive update (careful):

```bash
./update.sh --force
```

5. If you used `--skip-start`, start containers after manual inspection:

```bash
docker compose up -d --build --remove-orphans
```

## Rollback strategy

- If the update introduces regressions, restore from the backup created in step 2 using the `backup_restore.sh restore` command.
- If only code changes need to be reverted and you haven't removed backup diffs, you may be able to use the saved diff in `./update_diffs/` to reapply custom changes.

## Troubleshooting

- Merge conflicts: `update.sh` will attempt to merge and may abort on conflicts — resolve conflicts manually and re-run the update.
- Build failures: Retry with cache pruning or inspect build logs. Example commands:

```bash
docker builder prune -f
docker compose build --no-cache
docker compose up -d --remove-orphans
```

- If containers fail to start, check logs:

```bash
docker compose logs api --tail=200
docker compose logs worker --tail=200
```

## Tips

- Run `./update.sh --check` regularly to monitor upstream changes
- Keep sensitive configuration and encryption keys secure; `update.sh` does not alter `daygle_mail_archiver.conf` but you should verify configuration after updates
- Consider performing updates during maintenance windows and notifying administrators

If you want, I can add an automated backup step to `update.sh` (invoking `./scripts/backup_restore.sh backup`) — would you like that behaviour added by default or controlled via a flag like `--backup`?
```