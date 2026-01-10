```markdown
# Reports

This page documents the reporting and analytics features available in Daygle Mail Archiver: built-in reports, data sources, export options, permissions, and tips for custom reporting.

## Overview

Reports aggregate operational and archival data to help administrators monitor processing volumes, detect failures, and measure retention compliance. Reports are accessible via the **Reports** menu in the UI and can be exported where available.

## Built-in Reports

- **Email Volume**: Ingested message counts over time (daily/weekly/monthly), grouped by account/source, showing trends and spikes.
- **Account Activity**: Synchronization success/failure rates per fetch account, last heartbeat, last success, and error details.
- **Retention Policy**: Counts of emails older than retention thresholds and purged items over time.
- **Deletion Statistics**: Manual and automated deletions tracked by date and type (`deletion_stats` table).
- **Antivirus / AV Stats**: Number of scanned emails, detections, and quarantined items (ClamAV integration).
- **System Health & Performance**: Worker processing rates, queue backlogs, and resource usage indicators.
- **Security & Access**: Login attempts, failed logins, and audit events derived from the `logs` table.

## Data Sources

Primary SQL tables and sources used by reports:

- `emails` — archived messages and metadata
- `deletion_stats` — deletion counts and types
- `fetch_accounts` — account metadata and status
- `quarantined_emails` — quarantined message counts and reasons
- `logs` — audit and system logs
- `dashboard_preferences` / `user_widget_settings` — user dashboard configurations (for widget state)

## Exporting Reports

- Reports in the UI may offer CSV/JSON export depending on the report screen. Use the export button on the report page where present.
- For automated exports, use direct database queries or build simple scripts that query the relevant tables and output CSV. Example (psql):

```bash
docker compose exec db psql -U daygle_mail_archiver -d daygle_mail_archiver -c "COPY (SELECT date_trunc('day', created_at) as day, count(*) FROM emails GROUP BY day ORDER BY day) TO STDOUT WITH CSV HEADER" > email_volume.csv
```

## Scheduling Reports

- The application does not include a built-in scheduled report delivery system. For scheduled exports consider:
  - A cron job on the host/container that runs the SQL export and emails results (requires SMTP configured in Global Settings)
  - A small script that queries the API or DB and pushes results to your reporting system

## Permissions

- `view_reports` — Required to view reports
- `export_reports` — Required to download or export reports

Ensure roles that need reporting access have the appropriate permissions assigned via the Roles UI.

## Dashboard Widgets

- The Dashboard uses widgets for quick visualizations. Users can customise widget visibility and layout; preferences are stored in `dashboard_preferences` and `user_widget_settings`.
- Report pages often align with dashboard widgets (e.g., Email Volume widget linking to the Email Volume report).

## Troubleshooting & Accuracy

- If report numbers appear off, verify the underlying data:
  - Check `emails` for quarantined rows (quarantined items are excluded from the main emails listing)
  - Confirm worker status and `fetch_accounts.last_success` for account-specific lags
  - Check `deletion_stats` for expected deletion counts
- Reconcile archived counts with source mailboxes carefully; delta sync may not capture deleted source messages unless configured to do so.

## Extending Reporting

- You can add custom SQL views or materialized views to accelerate complex reports and then expose them through the UI or external scripts.
- Consider adding a scheduled job or worker task to pre-compute heavy reports into summary tables for faster UI rendering.

---

Would you like me to add example SQL queries for the most common reports (email volume, account activity, deletions) into this wiki page? I can add export-ready queries if helpful.
```