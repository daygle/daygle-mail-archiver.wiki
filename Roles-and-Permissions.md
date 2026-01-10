```markdown
# Roles & Permissions

This document explains the built-in permissions model, the default roles shipped with Daygle Mail Archiver, and how to manage custom roles.

## Overview

The application uses a role-based access control system with granular permissions. Permissions are stored in the `permissions` table and roles are defined in `roles` and linked to permissions via `role_permissions`. Users may be assigned multiple roles via `user_roles`.

## Key Permissions

Permissions available by default include (grouped by area):

- Dashboard & System: `view_dashboard`, `view_worker_status`, `view_logs`, `view_global_settings`, `manage_global_settings`
- Emails & Quarantine: `view_emails`, `delete_emails`, `export_emails`, `view_quarantine`, `manage_quarantine`
- Reports & Exports: `view_reports`, `export_reports`
- Accounts & System: `view_fetch_accounts`, `manage_fetch_accounts`, `view_worker_status`
- Alerts: `view_alerts`, `manage_alerts`
- Users & Roles: `view_users`, `manage_users`, `manage_roles`
- Personal: `manage_own_profile`

Refer to the schema (`db/schema.sql`) for the full authoritative list and any future additions.

## Default Roles (installed at setup)

- Administrator — Full access to all permissions.
- Read Only — View-only access: `view_dashboard`, `view_emails`, `view_quarantine`, `view_reports`, `view_alerts`, `manage_own_profile`.
- Email Manager — Manage email archival operations: viewing, deleting, exporting, quarantine management, and related report access.
- Auditor — Focused on read-only operational visibility: logs, reports, and worker status access.
- User Manager — Can create and manage users and assign roles.

These default roles are created and populated with permissions during database initialisation. Administrators may modify permissions assigned to any role or create new custom roles.

## Managing Roles (UI)

1. Go to **Administration → Roles**.
2. Click **Create Role** to add a custom role. Provide a name, description, and select permissions to assign.
3. Edit a role to change its display name, description, or permissions.
4. System roles (created at install) are flagged and cannot be deleted from the UI.

Notes from the implementation:
- Role slugs are stored in `roles.name` (machine-friendly, lowercase with underscores). Human-friendly labels are in `roles.display_name`.
- The UI allows selecting multiple permissions for a role. The backend stores assignments in `role_permissions`.

## Assigning Roles to Users

When creating or editing a user you can assign one or more roles. The application keeps a legacy `users.role` column in sync with the first assigned role for backward compatibility, but `user_roles` is the authoritative mapping.

## Best Practices

- Grant the `Administrator` role sparingly.
- Create narrowly-scoped roles for regular operational tasks (e.g., `email_retention_admin`, `quarantine_manager`) rather than granting broad permissions.
- Audit role membership regularly and use read-only roles for auditors and external reviewers.

## Suggested Documentation Improvements

- Add a UI help tooltip listing what each permission controls.
- Provide an export of current role-permission assignments for audits.

If you want, I can add a short page that programmatically lists current permissions and roles from the database for inclusion in the wiki.
```