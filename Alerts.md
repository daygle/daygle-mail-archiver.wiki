# Alert Management

The system supports alerts for errors, warnings, and informational events. Alerts are created by both the API and the Worker.

Key files/endpoints:
- `worker/src/worker.py`, `worker/src/clamav_scanner.py` — worker-side alert creation
- `api/src/routes/alert_management.py` — admin endpoints to list, acknowledge, and configure alerts
- `db/schema.sql` — `alerts` and `alert_triggers` tables

Behaviour:
- Alerts are stored in the `alerts` table and can be filtered by type and time range
- `alert_triggers` allow mapping internal trigger keys to alert severity and enable/disable specific triggers
- Administrators can configure email notifications for critical alerts

See the Alert Management page in the UI for configuration details.
