# BAKKBONE Help Centre

A self-hosted help desk and ticketing system written in PHP, built as a modern alternative to osTicket.

- **End-user portal** – open tickets, track and reply to them, browse the knowledge base. Mobile-first.
- **Agent panel** (`/panel`) – queues, threaded tickets, assignment, SLA, tasks, users, organisations, canned responses and a knowledge base.
- **Email in and out** – IMAP, POP3, Microsoft 365 (Graph API or OAuth 2.0), MTA piping and remote piping over HTTPS.
- **Sign-in options** – password, passwordless (emailed 6-digit code) and TOTP two-factor authentication for agents.
- **Webhooks, REST API, add-ons and language packs** – extend and integrate without touching core files.
- **Drag-and-drop install** – no Composer or shell access needed.
- **Free and open source** – licensed under GPL-3.0-or-later.

## Getting started

| If you want to… | Read |
|---|---|
| Check your server is suitable | [[Requirements]] |
| Install the help desk | [[Installation]] |
| Set up Apache, nginx, IIS or a proxy | [[Web Server Configuration]] |
| Get email flowing | [[Email Setup]], [[Microsoft 365]], [[Email Piping]] |
| Keep scheduled jobs running | [[Cron and Scheduled Tasks]] |
| Move from osTicket | [[Migrating from osTicket]] |

## Using the help desk

- [[Tickets]] – departments, help topics, statuses, priorities, SLA, assignment, merging and queues
- [[Ticket Filters]] – automatic routing and rejection rules
- [[Custom Fields]] – extra fields on tickets
- [[Agents, Roles and Permissions]]
- [[Portals and Sign-In]] – the end-user portal, organisations and authentication
- [[Knowledge Base and Canned Responses]]
- [[Email Templates and Merge Tags]]
- [[Admin Settings Reference]]

## Integrating and extending

- [[Webhooks]]
- [[REST API]]
- [[Add-on Development]]
- [[Customising]] – your own CSS, JavaScript and template overrides
- [[Translations]]

## Running it

- [[Configuration File]] – every `config/config.php` option
- [[Security]]
- [[Upgrading and Backups]]
- [[Copying a Help Desk]] – staging → production and server moves
- [[Command-Line Tools]]
- [[Troubleshooting]]

## Reference

- [[osTicket Feature Comparison]]
- [[Project Layout]]
- [[License]]

---

Copyright © BAKKBONE Australia. BAKKBONE Help Centre is free software, licensed under the GNU General Public License, version 3 or later. See [[License]].
