```markdown
# Quarantine Management

This page describes how the application's quarantine system works, administrator actions, retention, and security considerations.

## Overview

Incoming emails flagged by antivirus (ClamAV) or manually quarantined by users are stored in the `quarantined_emails` table. Quarantine preserves the original raw message (RFC822), metadata, and a reason for quarantine.

Key fields in the quarantine table:

- `original_source`, `original_folder`, `original_uid` — origin information
- `subject`, `sender`, `recipients`, `date` — email metadata
- `raw_email` (BYTEA) — stored raw RFC822 bytes (may be compressed)
- `virus_name`, `reason` — detection details
- `quarantined_at`, `expires_at` — timestamps
- `quarantined_by` — system or user identifier

## UI: Quarantine Page

Administrators and users with appropriate permissions can access the **Quarantine** page from the sidebar. On the Quarantine list you can:

- View summary rows (subject, sender, date, reason)
- Open a quarantined email to view full metadata and the raw message
- Filter and search quarantined emails by date, sender, virus name, or reason

Actions (Administrators):

- **Release**: Move the email back into the main archive (clears quarantine flags and associates the record back to `emails` or creates a new archive record)
- **Delete**: Permanently remove the quarantine record and raw bytes from the database
- **Delete from Mail Server**: Attempt to remove the original message from the mail server (IMAP/Gmail/O365) when supported and permitted

Actions (Read-only / limited users):

- View details and request release (subject to administrator approval depending on policy)

## Retention & Automatic Cleanup

- Default retention is controlled via `settings` keys: `clamav_quarantine_retention_days` (default 90). The background worker enforces expiration and will remove expired quarantine records automatically.
- `expires_at` is set at the time of quarantine using the configured retention period.

## Encryption

- Quarantine raw data can be encrypted at rest by enabling `clamav_quarantine_encrypt` and providing a dedicated Fernet key (`CLAMAV_QUARANTINE_KEY`).
- Do NOT reuse IMAP password encryption keys for quarantine encryption.
- Rotating the quarantine key will render previously encrypted items unreadable unless you re-encrypt them with the new key or keep the previous key for migration.

## Backup & Restore

- Quarantined emails are included in full database backups created by `./scripts/backup_restore.sh backup` (unless your backup process excludes large binary fields). Encrypt and store backups securely as they contain potentially sensitive content.
- To restore quarantined items, use the backup restore process documented in the Backup and Restore wiki page.

## Security & Operational Notes

- Treat quarantined data as potentially malicious — do not download or forward without proper precautions.
- Limit which users can perform release or delete operations via roles and permissions (`manage_quarantine`).
- Log and audit all quarantine actions for accountability.

## Troubleshooting

- If a quarantined item cannot be released due to corrupted raw bytes, check the `compressed` flag and attempt decompression routines, or restore from backup.
- If automatic cleanup does not run, verify the worker is running and check the worker logs for errors related to quarantine cleanup.

---

Would you like me to add a small Quarantine management help card to the in-app `help.html` linking to this page? If so I can patch `api/templates/help.html` to add the link.
```