# Admin Settings Reference

Everything under **Admin → Settings** (`/panel/admin/settings/{tab}`). Settings are stored in the database; server-level options live in [[Configuration File]].

## General

| Setting | Notes |
|---|---|
| Language | The language of both portals and emails. Add more with a pack in `custom/lang/` – see [[Translations]]. |
| Help desk name, Company name | Used in emails and page titles. |
| Administrator email | Receives alerts when chosen as a recipient. |
| Time zone | |
| Date format, Time format | PHP `date()` formats, e.g. `j M Y`, `g:i a`. |
| Brand colour | Buttons, links and email layout. |
| Logo URL, Dark mode logo URL | `https://` image URLs. |
| Footer text | |

## Tickets

| Setting | Notes |
|---|---|
| Ticket number format | `#` = random digit, e.g. `BB-######`. |
| Default department, priority, SLA plan | Used when nothing else sets them. |
| Status for new / reopened tickets | |
| Default signature when replying | Agent's own, department, or none. Agents can override. |
| "Resolved" status | Used when users resolve their own tickets and by auto-resolve. |
| "Close" button and merge/ban status | |
| Reopen closed tickets when the user replies | |
| Auto-resolve answered tickets after N days | 0 = off. Needs cron. |
| Allow users to resolve their own tickets | |
| Maximum open tickets per user | 0 = unlimited. |
| Assign unassigned tickets to the agent who replies | |
| Ticket lock duration | Minutes; 0 turns off collision locking. |
| Collaborators can see the ticket in the portal | |

## Email

| Setting | Notes |
|---|---|
| Default outgoing mailbox | None = PHP `mail()`. |
| Mailbox for agent alerts | |
| Accept new tickets by email from unregistered addresses | |
| Agents can reply to tickets by email | |
| Add CC'd addresses as collaborators | |
| Reply separator line | |
| Auto-respond to new tickets / new messages | |
| Default: notify user when an agent opens a ticket for them | |
| New ticket / new message / internal note / transfer / overdue alert recipients | Any of: assigned agent/team, department members, department manager, admin email. |
| Alert agents when tickets are assigned to them | |
| Max emails fetched per mailbox per cron run | |

## Portals & sign-in

| Setting | Notes |
|---|---|
| End-user registration | Public or disabled. |
| Require sign-in to open tickets in the portal | |
| End users: password / passwordless sign-in | At least one stays on. |
| Agents: password / passwordless sign-in | At least one stays on. |
| Agents: require two-factor authentication | |
| Emailed code lifetime | Minutes. |
| Agent / end-user idle session timeout | Minutes. |
| Failed attempts before lockout, Lockout duration | |
| CAPTCHA provider, site key, secret | Turnstile, hCaptcha or reCAPTCHA v2. Secret stored encrypted. |
| Also require CAPTCHA on end-user sign-in | |

## Attachments

| Setting | Notes |
|---|---|
| Enable attachments | |
| End users can upload attachments in the portal | |
| Maximum file size (MB) | Also raise PHP `upload_max_filesize` and `post_max_size`. |
| Maximum files per post | |
| Allowed file extensions | Comma separated, or `*`. PHP files are always blocked. |

## Portal pages

| Setting | Notes |
|---|---|
| Home page introduction | HTML. |
| "Ticket submitted" message | HTML. |
| Show the knowledge base in the portal | |

## Other admin pages

| Page | Covers |
|---|---|
| Mailboxes | [[Email Setup]] |
| Email templates | [[Email Templates and Merge Tags]] |
| Departments, Help topics, SLA plans, Statuses, Priorities | [[Tickets]] |
| Custom fields | [[Custom Fields]] |
| Filters | [[Ticket Filters]] |
| Ban list | Email addresses and `@domains` |
| Agents, Teams, Roles | [[Agents, Roles and Permissions]] |
| Webhooks | [[Webhooks]] |
| API keys | [[REST API]] |
| Add-ons | [[Add-on Development]] |
| Import | [[Migrating from osTicket]], [[Copying a Help Desk]] |
| Mail queue | Queued and failed outgoing email |
| System | Version, cron status, run cron, database upgrades, migration keys |
| System log, Audit log | Errors and warnings; agent actions |
