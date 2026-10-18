# osTicket Feature Comparison

| osTicket feature | BAKKBONE Help Centre |
|---|---|
| Email fetching (IMAP/POP), piping, remote piping | ✅ Plus Microsoft Graph and M365 OAuth, with no php-imap needed |
| Outgoing SMTP / mail() | ✅ Plus Microsoft Graph and SMTP XOAUTH2, with a retry queue |
| Attachments, inline images | ✅ |
| Agent HTML signatures, department signatures | ✅ |
| Client portal, registration, guest ticket access | ✅ Plus passwordless sign-in and signed email links |
| Agent panel, departments, teams, roles and permissions | ✅ One role per agent (see gaps below) |
| Help topics, custom forms and fields | ✅ Fields can be limited to specific help topics |
| Ticket filters | ✅ |
| SLA plans and overdue alerts | ✅ |
| Auto-responders, alerts and notices, editable templates | ✅ |
| Canned responses | ✅ |
| Knowledge base (FAQ) | ✅ |
| Collaborators / CC | ✅ |
| Ticket merge, locks, transfer, assignment, claim | ✅ |
| Tasks | ✅ |
| Organisations, ticket sharing | ✅ |
| Ban list | ✅ |
| Custom statuses | ✅ |
| API (create ticket) | ✅ Compatible payload and URLs |
| System logs | ✅ Plus an audit log |
| CAPTCHA | ✅ Turnstile, hCaptcha and reCAPTCHA |
| Two-factor authentication | ✅ TOTP, built in |
| Mobile-responsive portals | ✅ Both portals |
| Multi-language | ✅ Language packs, including right-to-left |
| Plugins | ✅ [[Add-ons|Add-on Development]] with hooks, pages, settings and tables |
| Webhooks | ✅ Not available in osTicket core |
| Dashboard and statistics | ✅ Overview dashboard plus CSV export |

## Not included yet

- Business-hours and holiday calendars for SLAs (SLA time runs around the clock)
- A different role for each department per agent
- LDAP, SAML and OAuth single sign-on for agents
- Draft autosave
- Configurable queue columns
- PDF export (use the print view and the browser's *Save as PDF*)

See [[Migrating from osTicket]] to move across.

---

osTicket is a registered trademark of Enhancesoft LLC. BAKKBONE Help Centre is not affiliated with or endorsed by osTicket or Enhancesoft, and contains no osTicket code.
