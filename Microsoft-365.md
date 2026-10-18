# Microsoft 365 / Exchange Online

Microsoft has turned off basic (password) authentication for Exchange Online, so a Microsoft 365 mailbox must use either the **Microsoft Graph API** (recommended) or **IMAP/SMTP with OAuth 2.0**.

The mailbox form under **Admin → Mailboxes** has this guide built in, with buttons that fill in the Microsoft server settings and PowerShell commands pre-filled with your mailbox and app ID.

## Option 1: Microsoft Graph (recommended)

### 1. Register an app

1. In the **Microsoft Entra admin centre**, go to **App registrations → New registration**.
2. Any name; **single tenant** is fine; no redirect URI is needed.
3. Note the **Application (client) ID** and **Directory (tenant) ID**.

### 2. Create a client secret

**Certificates & secrets → New client secret.** Copy the secret's **value** (not its ID) – it's only shown once. Note the expiry date; you'll need to replace the secret before then.

### 3. Grant permissions

**API permissions → Add a permission → Microsoft Graph → Application permissions**, then add:

- `Mail.ReadWrite`
- `Mail.Send`

Click **Grant admin consent**.

### 4. Add the mailbox

In **Admin → Mailboxes**:

| Field | Value |
|---|---|
| Fetch method | Microsoft 365 (Graph API) |
| Send using | Microsoft 365 (Graph API) |
| Tenant ID | Directory (tenant) ID |
| Client ID | Application (client) ID |
| Client secret | The secret's value |
| Username / mailbox | The mailbox address (shared mailboxes work) |

Use **Test incoming connection** and **Send test email**.

### 5. Restrict the app (recommended)

Application permissions let the app read **every** mailbox in the tenant. Limit it to the help desk mailbox with an Exchange [application access policy](https://learn.microsoft.com/graph/auth-limit-mailbox-access) or RBAC for Applications:

```powershell
Connect-ExchangeOnline
New-DistributionGroup -Name "HelpCentre Mailboxes" -Type Security -Members support@example.com
New-ApplicationAccessPolicy -AppId <client-id> -PolicyScopeGroupId "HelpCentre Mailboxes" `
  -AccessRight RestrictAccess -Description "Limit help desk app to its mailbox"
Test-ApplicationAccessPolicy -AppId <client-id> -Identity support@example.com
```

## Option 2: IMAP and SMTP with OAuth 2.0

Use this if you prefer IMAP/SMTP.

1. Register an app and create a client secret as above.
2. Under **API permissions → APIs my organization uses → Office 365 Exchange Online → Application permissions**, add `IMAP.AccessAsApp` and `SMTP.SendAsApp`, then grant admin consent.
3. Register the app's service principal in Exchange and give it access to the mailbox:

   ```powershell
   Connect-ExchangeOnline
   New-ServicePrincipal -AppId <client-id> -ObjectId <enterprise-app-object-id>
   Add-MailboxPermission -Identity support@example.com -User <enterprise-app-object-id> -AccessRights FullAccess
   ```

   Use the **Object ID from Enterprise applications**, not from App registrations.
4. In the mailbox form, set IMAP to `outlook.office365.com:993` (SSL) and SMTP to `smtp.office365.com:587` (STARTTLS), and choose **Authentication: Microsoft 365 OAuth 2.0** with the tenant ID, client ID and secret.

## Common errors

| Error | Likely cause |
|---|---|
| `AADSTS7000215` invalid client secret | You copied the secret's ID instead of its value, or it has expired. |
| `ErrorAccessDenied` / 403 from Graph | Admin consent not granted, or an application access policy excludes this mailbox. |
| `AUTHENTICATE failed` (IMAP) | Service principal not registered, or `FullAccess` not granted on the mailbox. |
| SMTP `535 5.7.139` | SMTP AUTH disabled for the mailbox or tenant – enable it, or use Graph to send. |
