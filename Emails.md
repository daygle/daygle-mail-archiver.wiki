# Emails (Archive) Page

This page documents the Emails UI and how email records are stored, searched, exported, quarantined, and deleted.

## Overview

The Emails page is the primary interface for browsing archived messages. It supports full-text search, filtering by fetch account and folder, pagination, and per-email actions such as view, download, quarantine, and delete.

Key implementation references:

- Listing, viewing, downloading, quarantine, and delete logic: `api/src/routes/emails.py`
- Database schema for emails and indexes: `db/schema.sql`

## Searching & Filtering

- Free-text search uses PostgreSQL full-text search on `subject`, `sender`, and `recipients` (see `to_tsvector` usage in `emails` queries).
- Filter by fetch account (`source`) and folder.
- Pagination follows user `page_size` preference with global fallback (10–500 items per page).

## Viewing an Email

- Click a row to open the email viewer which displays parsed headers and body rendered safely.
- Raw RFC822 bytes are stored in the `raw_email` column (may be compressed); the UI renders the parsed message via `utils.email_parser`.

## Downloading (.eml)

- Users with the `export_emails` permission can download the original message as an RFC822 `.eml` file via the download endpoint (`/emails/{id}/download`).

## Bulk Import / Export

- Users with the `import_emails` permission can open **Emails -> Import/Export** (`/emails/import-export`).
- Supported upload formats are `.eml`, `.mbox`/`.mbx`, and `.zip` archives containing those formats.
- Imported messages are assigned to the selected fetch account source and folder.
- Imported emails are scanned with ClamAV when scanning is enabled; infected imports are rejected and logged.

Typical workflow:

1. Open **Emails -> Import/Export**.
2. Select one or more files (`.eml`, `.mbox`, `.mbx`, `.zip`).
3. Choose source account and folder.
4. Start import and review success/error feedback.

## Quarantine

- Administrators (or users with `manage_quarantine`/delete permission) can quarantine single or multiple emails from the Emails page. Quarantined items are moved to the `quarantined_emails` table and removed from the main `emails` table.
- Quarantine actions create alerts for monitoring and are logged for audit purposes.

## Deleting Emails

Two deletion modes are available from the UI:

- **Database Only (`db`)**: Deletes the archived record from the database only. Deletions are recorded in `deletion_stats` for dashboard analytics.
- **Mail Server + DB (`imap`)**: Attempts to connect to the original mail server (using the `fetch_accounts` configuration), mark the message as `\Deleted` by UID, expunge it, and only then delete the DB record. This requires that the fetch account still has valid credentials and appropriate permissions.

Important behaviours and constraints:

- Deleting from the mail server requires the original fetch account to exist and have usable credentials in `fetch_accounts`.
- The worker and UI use the same IMAP logic as the connection test routines; ensure `use_ssl` and `require_starttls` settings are correct.
- Deletions are audited and tracked; errors during server deletion are reported to the user and logged.

## Permissions

- `view_emails`: Required to access the Emails page.
- `delete_emails`: Required to perform quarantine or delete operations.
- `export_emails`: Required to download `.eml` files.

Roles and permissions are configurable via the Roles UI (see `Roles-and-Permissions.md`).

## Retention Interaction

- Retention cleanup may delete old emails as configured in the global settings. If `retention_delete_from_mail_server` is enabled and supported for an account, the worker can also delete messages from the mail server during retention purges.

## Audit & Alerts

- Viewing, downloading, quarantining, and deleting emails are logged with username and action in the application logs (`logs` table).
- Quarantine and deletion actions trigger alerts (see `alert_triggers`) where configured.

## Troubleshooting

- If a download fails, confirm the user has `export_emails` permission and that the DB record contains raw bytes (check the `raw_email` and `compressed` fields).
- If server deletion fails, verify the fetch account credentials and run the connection test from the Fetch Accounts UI.

## Best Practices

- Use quarantine for suspected malicious emails rather than immediate deletion.
- Regularly review deletion statistics on the Dashboard before changing retention settings.
- Limit `delete_emails` and server-delete permissions to trusted operator roles.
