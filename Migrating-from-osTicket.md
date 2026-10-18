# Migrating from osTicket

Import a whole osTicket **1.10+** help desk in one go. osTicket itself is never changed – a read-only MySQL user is enough.

## Two ways to import

| When | How |
|---|---|
| **During setup** | Choose **Moving from osTicket**. osTicket's departments, topics, statuses and so on are used instead of the starter ones, and the help desk name, company and time zone come from osTicket. You still create one administrator account – use your osTicket admin's email to merge with it. |
| **Later** | **Admin → Import → From osTicket**. Run it again any time before you switch over to bring across new tickets and replies. |

## Connecting

- **Same server:** enter osTicket's folder; the database details are read from `include/ost-config.php`.
- **Otherwise:** enter the database host, name, user, password and table prefix (usually `ost_`).

## What's imported

**Tickets**
- Every message, reply and internal note
- Attachments (database or disk storage) and inline images
- Collaborators and custom field values
- Activity history: assignments, transfers, status changes, closes, reopens, overdue flags, edits and collaborator changes

**People and structure**
- Users and organisations, including phone, website, address and notes from osTicket's contact forms
- Agents, teams, departments, help topics, SLA plans, statuses, priorities
- Tasks, canned replies and the knowledge base

**Settings**
- Custom ticket fields, including topic-specific forms and drop-down lists
- Filters – imported **switched off** for review; anything that couldn't be copied is listed in each filter's notes
- The ban list and API keys
- Mailbox addresses and server settings – imported **switched off and without passwords**
- The ticket number format
- Optionally, email templates, with osTicket's variables translated; any without an equivalent are listed

## What carries on working

- **Email threads:** ticket numbers and original Message-IDs are kept, so customers' replies to old osTicket emails land on the right ticket.
- **Website forms:** osTicket's API keys and its `/api/http.php/tickets.json` address both work, so forms only need the domain changed.
- **Sign-in:** agents and users can sign in with their existing osTicket passwords (bcrypt hashes are carried over and upgraded on first sign-in), or with an emailed code.

## Matching and re-running

Existing agents and users are matched by email; departments, topics, fields, filters and so on by name. Nothing is duplicated. Running the import again adds only what's new and fills in details an earlier run didn't copy.

Times are converted from the time zone osTicket stored them in.

## How it runs

In small steps while the page is open, so shared-hosting time limits don't matter. If interrupted, it continues where it left off. No emails are sent and no webhooks fire during an import.

For very large help desks, use the command line:

```bash
php bin/import-osticket.php --ost-path=/var/www/osticket [--templates]
php bin/import-osticket.php --db-host=localhost --db-name=osticket --db-user=ost --db-pass=secret --db-prefix=ost_
```

| Option | Meaning |
|---|---|
| `--templates` | Also replace the email templates with osTicket's |
| `--files=/path` | Only for osTicket's filesystem attachment plugin |
| `--resume` | Continue an import started in the browser, or one that stopped |

To install straight from osTicket on the command line, see [[Command-Line Tools]].

## Not copied

- Saved searches and custom queues
- Mailbox passwords
- File-upload custom fields
- Filter rules or actions with no equivalent (such as "send a canned reply")

## Switch-over checklist

- [ ] Final import run
- [ ] Enter mailbox passwords (or OAuth details) and switch mailboxes on
- [ ] Review and switch on filters
- [ ] Point website forms and pipes at the new domain
- [ ] Set up cron
- [ ] Turn off fetching in osTicket so both don't process the same mailbox

---

osTicket is a registered trademark of Enhancesoft LLC. BAKKBONE Help Centre is not affiliated with or endorsed by osTicket or Enhancesoft, and contains no osTicket code. The importer reads osTicket's database; it doesn't use or include osTicket's source.
