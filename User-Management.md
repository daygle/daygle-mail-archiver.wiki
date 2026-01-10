# User Management

Learn how to manage users and configure role-based access control.

## User Roles and Permissions

Daygle Mail Archiver supports a flexible role-based access control system with granular permissions. The system ships with several default roles and allows administrators to create custom roles with selected permissions.

### Default roles (installed by default)
- **Administrator**: Full system access including user management, settings, role management, and email deletion.
- **Read Only**: View and search emails, view reports and quarantine; cannot modify settings or delete emails.
- **Email Manager**: Manage email archives, quarantine, and perform export/delete operations.
- **Auditor**: View logs, reports, and system status without the ability to modify system configuration.
- **User Manager**: Create and manage user accounts and assign roles.

The exact set of permissions for each default role can be reviewed and changed by administrators via the Roles management UI.

## Creating Users

### Initial Administrator

The first administrator account is created during initial setup through the setup wizard.

### Creating Additional Users

1. Log in as an administrator
2. Navigate to **User Management**
3. Click **Create New User**
4. Fill in the form:
   - **Username**: Unique username (required)
   - **First Name**: User's first name (optional)
   - **Last Name**: User's last name (optional)
   - **Email**: Email address for notifications (optional)
   - **Password**: Strong password (required)
   - **Role**: Select one or more roles to assign to the user (Administrator, Read Only, Email Manager, Auditor, User Manager, or any custom role)
   - **Account Status**: Enabled or Disabled
5. Click **Create User**

### Password Requirements

Passwords must meet the following requirements:

## Forgot Password & Reset

Users who forget their password can use the **Forgot Password** link on the login page to request a password reset. The system will send a time-limited reset token to the user's registered email address (if configured). Administrators can also reset a user's password via the User Management UI.

Notes:
- Reset tokens expire after a short time window. If you do not receive a reset email, check SMTP configuration in Global Settings.
- Administrators cannot change their own enabled/disabled state to prevent accidental lockout.


## Managing Existing Users

### Editing Users

1. Navigate to **User Management**
2. Click the **Edit** button next to a user
3. Update user information
4. Leave password blank to keep current password
5. Assign one or more roles to the user using the role selector (roles determine the user's permissions)
6. Click **Save Changes**

### Disabling Users

Temporarily disable a user account without deleting:

1. Navigate to **User Management**
2. Click the **Disable** button next to a user
3. The user will no longer be able to log in

Re-enable by clicking the **Enable** button.

### Deleting Users

⚠️ **Warning**: Deleting a user is permanent and cannot be undone.

1. Navigate to **User Management**
2. Click the **Delete** button next to a user
3. Confirm deletion

**Note**: You cannot delete your own account.

## User Profile Management

Users can manage their own profiles:

1. Click on your username in the top navigation
2. Select **Profile**
3. Update personal information:
   - First Name, Last Name
   - Email address
   - Date/time formats
   - Timezone preferences
4. Change password if needed
5. Click **Save Changes**

### Changing Password

Users can change their own password:

1. Navigate to **Profile**
2. Enter current password
3. Enter new password
4. Confirm new password
5. Click **Change Password**

## Best Practices

### Security
- Use strong, unique passwords for each user
- Regularly review user accounts and disable unused ones
- Use the Read Only role for users who only need to view emails
- Enable two-factor authentication if available in future versions

### Organisation
- Use meaningful usernames (e.g., `john.doe` instead of `user1`)
- Fill in first name, last name, and email for easy identification
- Disable accounts instead of deleting when users leave temporarily

### Access Control
- Grant Administrator role only to trusted users
- Regularly audit user permissions
- Remove accounts for departed users promptly

## Audit Logging

All user actions are logged in the audit log:
- User logins
- User creation, modification, deletion
- Email deletions
- Configuration changes

View audit logs by navigating to **Logs** in the sidebar.

## Next Steps

- [Customise your dashboard](Dashboard)
- [Configure global settings](Global-Settings)
- [View audit logs](Troubleshooting)
