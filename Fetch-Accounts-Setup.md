```markdown
# Fetch Accounts Setup

Learn how to configure fetch accounts (IMAP, Gmail API, Office 365) used by Daygle Mail Archiver to fetch and archive email.

## Overview

The Fetch Accounts page lets you configure sources the worker will poll for messages. Supported account types:

1. IMAP/IMAPS
2. Gmail API (OAuth)
3. Office 365 / Microsoft Graph API (OAuth)

## Creating a Fetch Account

1. Go to **Fetch Accounts** in the web UI
2. Click **Create New Account** (form is integrated on the page)
3. Fill in the form:
   - **Account Type**: `imap`, `gmail`, or `o365`
   - **Name**: Unique name used as the `source` value
   - **Host / Port**: IMAP server details (IMAP only)
   - **Username**: Login username
   - **Password**: Plain password or app-specific password (IMAP only)
   - **Use SSL / Require STARTTLS**: Connection security options
   - **Poll Interval (seconds)**: How often the worker polls this account
   - **Delete After Processing**: Remove messages from mail server after archival
   - **Expunge Deleted**: Permanently expunge IMAP-deleted messages (IMAP only)
   - **Enabled**: Enable/disable without deleting the account

4. Click **Test Connection** to verify settings
5. Save the account

## OAuth Accounts (Gmail / O365)

- For `gmail` and `o365` accounts you must provide OAuth Client ID and Client Secret in the account form. After saving, complete the per-account authorisation by clicking **Authorise** on the Fetch Accounts list.
- Redirect/callback paths used by the app (register in provider consoles):
  - Gmail: `http://<your-host>/oauth/gmail/callback/{account_id}`
  - Office 365: `http://<your-host>/oauth/o365/callback/{account_id}`

## Test Connection

- Use **Test Connection** to validate IMAP connectivity or API access. Gmail/O365 tests use the helper `get_valid_token` to ensure tokens are present or refreshed.

## Deleting Fetch Accounts

- Delete mode options:
  - **retain**: Delete the account but keep archived emails
  - **delete_messages**: Delete the account and all archived emails with that source

## Security Notes

- Treat OAuth client secrets and refresh tokens as sensitive. See [OAuth Integration](OAuth-Integration) and [Security Notes](Security-Notes) for recommendations about encrypting secrets and limiting access.

# Best Practices

- Prefer OAuth-based access (`gmail` / `o365`) for reliability and delta sync where available.
- Limit poll frequency for large accounts to avoid API rate limits.
- Use `Test Connection` after saving credentials and after re-authorising OAuth access.

---

See also: [Emails](Emails), [Quarantine](Quarantine), and [Global Settings](Global-Settings).
```