# API Reference

This page summarizes notable web and API endpoints implemented under `api/src/routes`.

# API Reference

This page summarizes notable web and API endpoints implemented under `api/src/routes`.

## Dashboard
- `GET /dashboard` — web dashboard page
- `GET /api/dashboard/stats` — JSON: overall dashboard statistics
- `GET /api/dashboard/emails-last-7d` — JSON: emails per day (7 days)
- `GET /api/dashboard/emails-last-30d` — JSON: emails per day (30 days)
- `GET /api/dashboard/storage-used` — JSON: storage usage
- `GET /api/dashboard/system-status` — JSON: system status and health
- `GET /api/dashboard/check-updates` — JSON: check for available updates

## Authentication & Setup
- `GET /setup` — setup wizard page
- `POST /setup` — submit initial setup
- `GET /login` — login page
- `POST /login` — perform login
- `GET /logout` — logout
- `GET /forgot-password` / `POST /forgot-password` — request password reset
- `GET /reset-password` / `POST /reset-password` — complete password reset
- `GET /set-password` / `POST /set-password` — initial/set password flow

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
- `GET /fetch-accounts/new` / `POST /fetch-accounts/new` — create account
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
- `GET /emails/{email_id}` — view email (web)
- `GET /emails/{email_id}/download` — download raw email
- `POST /emails/{email_id}/quarantine` — quarantine a single email
- `POST /emails/quarantine` — bulk quarantine selected emails
- `POST /emails/delete` — bulk delete selected emails

### Quarantine web/API
- `GET /quarantine` — quarantine list page
- `GET /quarantine/{qid}` — view quarantined item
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

## Global Settings & System
- `GET /global-settings` — global settings page
- `POST /global-settings` — save global settings
- `POST /api/test-smtp` — test SMTP settings
- `GET /system-updates` — updates page

## Logs & Worker
- `GET /logs` — logs page
- `GET /worker-status` — worker status page
- `GET /api/dashboard/worker-status` (and related `/api/dashboard/*` endpoints) — various worker/dashboard API endpoints

## Profile & Help
- `GET /profile` — profile page
- `POST /profile/change-password` — change password
- `POST /profile/update-info` — update profile info
- `GET /user-settings` — user settings page
- `POST /user-settings/update` — save user settings
- `GET /help` — help page

## Other
- `GET /donate` — donate page

## Notes
- This reference is not exhaustive but covers the primary UI and API endpoints used by the application and the worker. For the complete and authoritative list, review the route files in `api/src/routes`.
