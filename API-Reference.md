# API Reference

This page summarizes notable web and API endpoints implemented under `api/src/routes`.

## Dashboard
- `GET /dashboard` — web dashboard page
- `GET /api/dashboard/stats` — JSON: overall dashboard statistics
- `GET /api/dashboard/preferences` — JSON: dashboard preference payload
- `POST /api/dashboard/preferences` — save dashboard preferences
- `GET /api/dashboard/emails-last-7d` — JSON: emails per day (7 days)
- `GET /api/dashboard/emails-last-30d` — JSON: emails per day (30 days)
- `GET /api/dashboard/storage-used` — JSON: storage usage
- `GET /api/dashboard/system-status` — JSON: system status and health
- `GET /api/dashboard/system-uptime` — JSON: worker and service uptime
- `GET /api/dashboard/clamav-stats` — JSON: antivirus dashboard statistics
- `GET /api/dashboard/widget-settings` — JSON: per-widget settings
- `POST /api/dashboard/widget-settings` — save per-widget settings
- `GET /api/dashboard/check-updates` — JSON: check for available updates
- `GET /system-updates` — updates page

## Authentication & Setup
- `GET /setup` — setup wizard page
- `POST /setup` — submit initial setup
- `GET /login` — login page
- `POST /login` — perform login
- `GET /logout` — logout
- `GET /forgot-password` / `POST /forgot-password` — request password reset
- `GET /reset-password` / `POST /reset-password` — complete password reset

## Users & Roles
- `GET /users` — users management page
- `POST /users/create` — create user (form)
- `GET /api/users/{user_id}` — API: get user details (used by UI)
- `POST /users/{user_id}/update` — update user
- `POST /users/{user_id}/delete` — delete user
- `POST /users/{user_id}/toggle` — enable/disable user

- `GET /roles` — roles management page
- `POST /roles/create` — create role
- `GET /roles/{role_id}/edit` — edit role form
- `POST /roles/{role_id}/update` — update role
- `POST /roles/{role_id}/delete` — delete role

## Fetch Accounts (IMAP / Gmail / O365)
- `GET /fetch-accounts` — fetch accounts list page
- `GET /fetch-accounts/new` / `POST /fetch-accounts/new` — create account (GET may redirect to list depending on setup state)
- `GET /fetch-accounts/{id}/edit` / `POST /fetch-accounts/{id}/edit` — edit account
- `POST /fetch-accounts/{id}/delete` — delete account
- `GET /fetch-accounts/{id}/test` — test connection (web)
- `POST /fetch-accounts/test` — test connection (API)

## OAuth
- `GET /oauth/gmail/start/{account_id}` — begin Gmail OAuth flow
- `GET /oauth/gmail/callback/{account_id}` — Gmail OAuth callback
- `GET /oauth/o365/start/{account_id}` — begin O365 OAuth flow
- `GET /oauth/o365/callback/{account_id}` — O365 OAuth callback

## Emails & Quarantine
- `GET /emails` — emails list page (web)
- `GET /emails/import-export` — import/export page
- `POST /emails/import-export` — import emails from uploaded files
- `GET /emails/{email_id}` — view email (web)
- `GET /emails/{email_id}/download` — download raw email
- `GET /emails/{email_id}/attachments/{index}` — download an attachment from archived message
- `GET /emails/{email_id}/verify` — verify archived email integrity/signature
- `POST /emails/export` — export selected emails
- `POST /emails/{email_id}/quarantine` — quarantine a single email
- `POST /emails/quarantine` — bulk quarantine selected emails
- `POST /emails/delete` — bulk delete selected emails

### Quarantine web/API
- `GET /quarantine` — quarantine list page
- `GET /quarantine/{qid}` — view quarantined item
- `GET /quarantine/_session` — debug/session helper endpoint
- `POST /quarantine/{qid}/restore` — restore a quarantined item
- `POST /quarantine/{qid}/delete` — delete a quarantined item
- `POST /quarantine/restore` — bulk restore
- `POST /quarantine/delete` — bulk delete

## Reports
- `GET /reports` — reports page (web)
- `GET /api/reports/email-volume` — JSON: email volume
- `GET /api/reports/account-activity` — JSON: account activity
- `GET /api/reports/system-health` — JSON: system health metrics
- `GET /api/reports/av-stats` — JSON: antivirus statistics
- `GET /api/reports/storage-utilization` — JSON: storage metrics
- `GET /api/reports/retention-policy` — JSON: retention metrics
- `GET /api/reports/system-performance` — JSON: performance metrics
- `GET /api/reports/security-access` — JSON: security/access metrics
- `GET /api/reports/data-quality` — JSON: data quality metrics

## Alerts
- `GET /alerts` — alerts page
- `POST /api/alerts` — create alert (internal/API)
- `POST /api/alerts/{alert_id}/acknowledge` — acknowledge an alert
- `GET /api/alerts/unacknowledged-count` — JSON: unacknowledged count

### Alert Management
- `GET /alert-management` — trigger management page
- `POST /alert-management/triggers/update` — enable/disable trigger
- `POST /alert-management/triggers/update-severity` — update trigger severity

## Global Settings & System
- `GET /global-settings` — global settings page
- `POST /global-settings` — save global settings
- `POST /api/test-smtp` — test SMTP settings

## Logs & Worker
- `GET /logs` — logs page
- `GET /worker-status` — worker status page

## Profile & Help
- `GET /api/user/profile` — JSON profile payload for the current user
- `GET /profile` — profile page
- `GET /change-password` — change-password page
- `POST /profile/change-password` — change password
- `POST /profile/update-info` — update profile info
- `GET /user-settings` — user settings page
- `POST /user-settings/update` — save user settings
- `POST /api/user/theme` — update active theme preference
- `GET /help` — help page

## Other
- `GET /about` — about page
- `GET /donate` — donate page

## Notes
- This reference is synchronized with current route decorators in `api/src/routes`.
- When routes change, update this page in the same change set to keep documentation accurate.
