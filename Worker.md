# Worker

The Worker process performs background email fetching, processing, virus scanning, quarantine handling, retention, and deletion operations.

Key files:
- `worker/src/worker.py` — main loop and orchestration
- `worker/src/imap_client.py` — IMAP handling
- `worker/src/gmail_client.py` — Gmail API client
- `worker/src/o365_client.py` — Office 365 client
- `worker/src/clamav_scanner.py` — ClamAV integration and quarantine logic

Responsibilities:
- Poll configured fetch accounts and fetch new messages
- Store emails in the database and record processing metadata
- Run ClamAV scans and move infected messages to `quarantined_emails`
- Create alerts and log entries for failures and notable events (`alerts`, `logs` tables)
- Enforce retention policies and optionally delete messages from mail servers

Troubleshooting:
- Check worker logs (see `logs` table and container logs)
- Ensure ClamAV is reachable and configured when antivirus scanning is enabled
- Verify OAuth tokens for Gmail/O365 are valid (see `worker/src/worker.py` token refresh logic)
