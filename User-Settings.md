# User Settings

This page covers per-user preferences and profile settings available in the UI.

## Access

- Open **Profile** (`/profile`) to change your account details and password.
- Open **User Settings** (`/user-settings`) for personal UI and notification preferences.

Required permission:

- `manage_own_profile`

## User Preferences

The User Settings page stores preferences per account:

- **Language**: Choose your preferred UI language.
- **Timezone**: Controls how timestamps are displayed.
- **Date Format**: Select display format for dates.
- **Time Format**: Select 12-hour or 24-hour display.
- **Theme**: Light, dark, or configured theme options.
- **Avatar Color**: Personal color preference for profile visuals.

These preferences do not change global defaults for other users.

## Email Notification Preference

Users can enable or disable personal email notifications for alerts in User Settings.

Notes:

- This is a per-user preference.
- SMTP server configuration is managed by administrators in Global Settings.
- System-wide alert trigger and severity management is documented in [Alerts](Alerts).

## Profile Updates

From the Profile page (`/profile`) users can:

- Change display name / account information.
- Change password.

## Troubleshooting

- If settings are not saved, verify your session is active and retry.
- If alert emails are enabled but not received, ask an administrator to verify SMTP settings in [Global Settings](Global-Settings).
- If User Settings is inaccessible, verify your role has `manage_own_profile`.
