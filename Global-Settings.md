```markdown
# Global Settings

This page documents global system settings available in Daygle Mail Archiver and how to configure them via the web UI and the configuration file.

## Accessing Global Settings

Navigate to **Administration → Global Settings** in the web UI to change site-wide options such as page size, date/time formats, retention, SMTP, and ClamAV settings.

## Common Settings

- **Items Per Page (page_size)**: Number of emails shown per page (10–500)
- **Date Format / Time Format / Timezone**: Display preferences used across the UI
- **Theme / Default Theme**: Default visual theme for the system

## Retention Policies

- **enable_purge**: Enable automatic email purging
- **retention_value & retention_unit**: Define retention duration (e.g., 7 years)
- **retention_delete_from_mail_server**: Whether to delete messages from IMAP servers during retention cleanup

## SMTP (Email Alerts)

SMTP settings are used for system email notifications (alert emails, password reset links). Configure SMTP in Global Settings or via environment variables/config file:

- `smtp_enabled` (true/false)
- `smtp_host` (hostname)
- `smtp_port` (587 typical)
- `smtp_username` / `smtp_password`
- `smtp_use_tls` (true/false)
- `smtp_from_email` / `smtp_from_name`

To test SMTP, use the SMTP test button on the Global Settings page (or send a test alert from Alert Management). If password reset emails are not received, check these settings and mail server logs.

## ClamAV Settings

- `clamav_enabled` (true/false)
- `clamav_host` / `clamav_port`
- `clamav_action` (`quarantine` / `reject` / `log_only`)
- `clamav_quarantine_in_db` (store quarantined raw bytes in DB)
- `clamav_quarantine_retention_days` (how long to keep quarantined items)

## Misc Settings (configuration file keys)

Some useful keys from `db/schema.sql` / initial settings:

- `page_size`
- `date_format`, `time_format`, `timezone`
- `default_theme`
- `enable_purge`, `retention_value`, `retention_unit`, `retention_delete_from_mail_server`
- `clamav_enabled`, `clamav_host`, `clamav_port`, `clamav_action`
- `smtp_enabled`, `smtp_host`, `smtp_port`, `smtp_username`, `smtp_password`, `smtp_use_tls`, `smtp_from_email`, `smtp_from_name`

## Editing via config file

You may set these options in `daygle_mail_archiver.conf` or environment variables used by Docker Compose. Web UI changes persist to the database `settings` table and override defaults.

## Best Practices

- Keep SMTP credentials restricted and rotate periodically.
- Ensure `clamav_quarantine_retention_days` is balanced against storage needs.
- Test email alerts and password reset flows after changing SMTP settings.

---

See also: [Updating](Updating), [Quarantine](Quarantine), [Fetch Accounts](Fetch-Accounts-Setup)
```