# Email Templates and Merge Tags

## Email templates

Every notification is an editable HTML template under **Admin → Email templates**. Emails are wrapped in a branded layout that uses your **brand colour** (Admin → Settings → General).

| Group | Template | Sent when |
|---|---|---|
| End user | New ticket auto-response | A user opens a ticket |
| End user | New message auto-response | A user adds a message |
| End user | Ticket opened by agent | An agent opens a ticket for a user (if *notify* is ticked) |
| End user | Agent reply | An agent replies |
| End user | Ticket resolved/closed notice | A ticket is closed |
| Authentication | Sign-in code (end user) | Passwordless sign-in, status check |
| Authentication | Account verification code | Registration |
| Authentication | Password reset code | Password reset |
| Authentication | Sign-in code (agent) | Agent passwordless sign-in |
| Agent | New ticket alert and the other agent alerts | See the alert settings below |

**Restore default** on a template brings back the built-in version, in the help desk's current language. Use it on each template after changing language.

### Who gets alerts

Under **Admin → Settings → Email**, each alert type (new ticket, new message, internal note, transfer, overdue) can go to any of: the **assigned agent / team**, **department members**, the **department manager**, and the **admin email address**. Assignment alerts are a single on/off switch. Auto-responses can be turned off globally, per department and per help topic, and by [[Ticket Filters]].

## Merge tags

Merge tags are written `%{name}` and work in email templates, canned responses and [[Webhooks]].

### Ticket

| Tag | Value |
|---|---|
| `%{ticket.id}` | Internal ID |
| `%{ticket.number}` | Ticket number |
| `%{ticket.subject}` | Subject |
| `%{ticket.status}` | Status |
| `%{ticket.priority}` | Priority |
| `%{ticket.dept}` | Department |
| `%{ticket.topic}` | Help topic |
| `%{ticket.source}` | email, web, api, phone… |
| `%{ticket.created}` | Created date and time |
| `%{ticket.due}` | Due date |
| `%{ticket.assigned}` | Assigned agent |
| `%{ticket.team}` | Assigned team |
| `%{ticket.sla}` | SLA plan |
| `%{ticket.staff_url}` | Link to the ticket in the agent panel |
| `%{ticket.client_url}` | Link to the ticket in the portal |
| `%{ticket.field.NAME}` | A [[custom field|Custom Fields]] value |

### People

| Tag | Value |
|---|---|
| `%{user.name}`, `%{user.first_name}` | Ticket owner |
| `%{user.email}`, `%{user.phone}` | |
| `%{user.organization}` | Organisation |
| `%{staff.name}` | The acting agent |
| `%{poster.name}` | Who wrote the message |
| `%{recipient.first_name}` | The person this email is going to |
| `%{recipient.ticket_link}` | That recipient's personal signed link to the ticket |

### Content and help desk

| Tag | Value |
|---|---|
| `%{message}` | The message that triggered the email |
| `%{response}` | The agent's reply (reply template) |
| `%{signature}` | The chosen signature |
| `%{helpdesk.name}`, `%{helpdesk.url}`, `%{helpdesk.brand_color}` | |
| `%{company.name}` | |
| `%{event}` | The event name (webhooks) |
| `%{otp.code}`, `%{otp.minutes}`, `%{otp.ip}` | Sign-in code templates only |

Add-ons can add their own tags through the `ticket.context` filter – see [[Add-on Development]].

### Escaping

Values are HTML-escaped in email templates, except for content that is already sanitised HTML (`message`, `response`, `note`, `signature`, `comments`, `thread`). In webhooks they're escaped for the chosen body format (JSON, form or text).
