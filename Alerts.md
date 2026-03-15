# Alert Management

This page documents the system alert workflow for administrators: viewing alerts, acknowledging events, and configuring alert triggers. Alerts are created by both the API and the Worker.

For per-user notification preferences (timezone, language, theme, and whether a user wants email notifications), see [User Settings](User-Settings).

## Key files and endpoints

- `worker/src/worker.py`, `worker/src/clamav_scanner.py` - worker-side alert creation
- `api/src/routes/alerts.py` - alerts list, acknowledge, and unacknowledged count endpoints
- `api/src/routes/alert_management.py` - trigger/severity management endpoints
- `db/schema.sql` - `alerts` and `alert_triggers` tables

## Behavior

- Alerts are stored in the `alerts` table and can be filtered by type and time range.
- `alert_triggers` map internal trigger keys to severity and enabled/disabled status.
- Administrators can acknowledge alerts and tune trigger behavior.
- SMTP delivery is configured in Global Settings; critical alerts can be emailed to administrators when configured.

## UI pages

- **Alerts** (`/alerts`) - alert list with acknowledge actions
- **Alert Management** (`/alert-management`) - trigger and severity configuration
