# Dashboard

The Dashboard provides a customisable, interactive overview of system health, archive activity, and security metrics.

## Overview

- Real-time and historical analytics for archived emails (daily/weekly/monthly)
- System health: worker processes, fetch account status, system uptime
- Security metrics: ClamAV scan results and quarantine statistics
- Storage metrics: database size and storage growth trends
- Deletion tracking: manual and automated deletions (used for retention analytics)

## Widgets & Data Sources

- **Overview**: key counts and quick links
- **Emails Per Day**: 7/30-day trend charts (from `/api/dashboard/emails-last-7d` and `/api/dashboard/emails-last-30d`)
- **Deletion Stats**: manual vs retention deletions (tracked in `deletion_stats`)
- **Top Senders / Top Receivers**: most active senders and recipients
- **Storage Usage**: database/storage usage (`/api/dashboard/storage-used`)
- **ClamAV / AV Stats**: scan results and quarantined counts (`/api/dashboard/clamav-stats`)
- **Account Health**: status for each fetch account and last error (from `/api/dashboard/system-status`)
- **Recent Activity**: latest archived messages and worker events

## Customising the Dashboard

- Enter **Customise** mode from the Dashboard toolbar to add, remove, resize, and rearrange widgets.
- Drag widgets by their header; resize using the widget handle.
- Use **Add Widget** to insert available widgets; **Save Layout** to persist your personal layout to `dashboard_preferences` and `user_widget_settings`.
- Use **Reset Layout** to revert to the system default.

## Access & Permissions

- Viewing the dashboard requires the `view_dashboard` permission. Some reports (security, export) may be restricted to administrators.
- Widget availability may vary by role. See `Roles-and-Permissions` for permission details.

## Data Refresh & Exports

- Dashboard widgets poll the API for updated data; charts refresh automatically.
- Export options: many reports and charts support CSV export via the Reports page.

## Troubleshooting

- If widgets do not load, check browser console and network access to external libraries (GridStack, charting libs).
- If data appears stale, verify the worker is running and review worker logs.

## See Also

- Fetch Accounts Setup: [Fetch-Accounts-Setup](Fetch-Accounts-Setup.md)
- Reports & Analytics: [Reports](Reports.md)
- ClamAV Virus Scanning: [ClamAV-Virus-Scanning](ClamAV-Virus-Scanning.md)
- User Management: [User-Management](User-Management.md)
