# Email Setup

Each support address is a **mailbox** under **Admin → Mailboxes**. A mailbox has an incoming side (how mail is fetched) and an outgoing side (how replies are sent). Each department can send from its own mailbox.

## Adding a mailbox

1. **Admin → Mailboxes → Add**.
2. Enter the address and choose the **fetch method** and **send method**.
3. Save, then use the buttons on the mailbox:
   - **Test incoming connection** – signs in and lists the folder.
   - **Send test email** – sends a message through the outgoing settings.
   - **Fetch now** – runs a fetch immediately instead of waiting for cron.

Passwords and OAuth client secrets are encrypted at rest with `app_key`.

## Incoming methods

| Method | Notes |
|---|---|
| **IMAP** | SSL (993) or STARTTLS (143). Built-in client; the PHP `imap` extension isn't needed. |
| **POP3** | SSL (995) or STARTTLS. |
| **Microsoft 365 (Graph API)** | Recommended for Microsoft 365 / Exchange Online. See [[Microsoft 365]]. |
| **IMAP with Microsoft 365 OAuth 2.0** | XOAUTH2 instead of a password. See [[Microsoft 365]]. |
| **Pipe** | The mail server delivers each message to `bin/pipe.php`, or POSTs it to `/api/tickets.email`. Instant, no polling. See [[Email Piping]]. |

**After fetching**, a message can be marked as read, moved to an archive folder (IMAP and Graph) or deleted. For POP3, "mark as read" means the help desk remembers each message's ID so it's never fetched twice.

## Outgoing methods

| Method | Notes |
|---|---|
| **SMTP** | Password, or Microsoft 365 XOAUTH2. 587 STARTTLS or 465 SSL. |
| **Microsoft 365 (Graph API)** | `sendMail` through Graph. |
| **PHP `mail()`** | Uses the server's local mailer. |

Set the **default outgoing mailbox** and the **mailbox for agent alerts** under **Admin → Settings → Email**. A department's outgoing mailbox overrides the default for tickets in that department.

## Provider quick reference

| Provider | Incoming | Outgoing |
|---|---|---|
| Generic host | IMAP, port 993 SSL | SMTP, 587 STARTTLS or 465 SSL |
| Google Workspace / Gmail | IMAP `imap.gmail.com:993` SSL with an **app password** | SMTP `smtp.gmail.com:587` STARTTLS with the app password |
| Microsoft 365 (recommended) | Microsoft Graph | Microsoft Graph |
| Microsoft 365 (alternative) | IMAP `outlook.office365.com:993` with Microsoft 365 OAuth | SMTP `smtp.office365.com:587` with Microsoft 365 OAuth |
| cPanel / Exim / Postfix | Pipe to `bin/pipe.php` | SMTP or PHP `mail()` |

## How incoming mail becomes tickets

1. **Ignored outright:** duplicates (a `Message-ID` already processed), delivery reports and bounces (logged to the system log), and mail sent from one of your own mailboxes (loop prevention).
2. **Threading.** The message is matched to an existing ticket using signed `Message-ID`s, `In-Reply-To` and `References`, falling back to `[#number]` in the subject. A reply to a merged ticket goes to its parent.
3. **Reply to an existing ticket.** If the sender is the owner or a collaborator, the message is added to the ticket. A stranger replying with a strong (header) match is added as a collaborator; a stranger with only a subject match gets a new ticket instead.
4. **New ticket.** Created if the sender is a known user, or if **Accept new tickets by email from unregistered addresses** is on. The ban list and [[Ticket Filters]] are checked here and can reject it.
5. **Quote stripping.** Anything below the reply separator is removed, and Gmail, Outlook and Apple Mail quote headers are cleaned up.
6. **Attachments and inline (`cid:`) images** are stored and displayed in the thread.
7. **CC'd addresses** become collaborators, if **Add CC'd addresses as collaborators** is on.

Auto-replies, bulk mail and mailing-list mail are accepted but never trigger auto-responses.

### Agent replies by email

With **Agents can reply to tickets by email** on, a reply sent from an agent's own address is posted as an agent reply. If that agent can't access the ticket, it's posted as an internal note instead.

### Reply separator

Outgoing user emails start with:

```
##- Please type your reply above this line -##
```

(or its translation). Anything below that line in a reply is treated as quoted history and removed. Change the text under **Admin → Settings → Email**. The English line is always recognised too, so replies to emails sent before a language change are still trimmed.

## Outgoing queue

All outgoing mail goes through a persistent queue. Failed sends are retried automatically after 5 min, 15 min, 1 h, 4 h and 12 h. **Admin → Mail queue** shows queued and failed messages and has a **Retry** button.

Emails use the editable HTML templates under **Admin → Email templates** – see [[Email Templates and Merge Tags]].

## Signatures

- Each agent sets an HTML signature on their profile.
- Each department can have its own HTML signature.
- Agents choose per reply between their own, the department's or none. The default is under **Admin → Settings → Tickets → Default signature when replying**.

## Troubleshooting

See [Troubleshooting](Troubleshooting#email).
