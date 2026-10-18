# Copying a Help Desk

Use this to move to a new server, or to copy between staging and production.

## Full copy

1. On the help desk you're copying, go to **Admin → System → Copy this help desk** and click **Create migration key**. The key (`bkhc_…`) works for **24 hours** and is shown once. It can be revoked from the same page.
2. Upload BAKKBONE Help Centre to the new server and open it.
3. On the setup page choose **A copy of another BAKKBONE Help Centre**. Enter:
   - the other help desk's address and the key;
   - this server's URL;
   - an empty database.
4. The copy runs with a progress bar and **resumes** if interrupted. When it's done, sign in with your usual agent account.

### What's copied

Everything, **with the same IDs**, so ticket numbers, links and email threading carry over unchanged: tickets, messages, attachments, users, organisations, agents (with passwords and 2FA), settings, templates, filters, mailboxes, webhooks, API keys and the logs.

### What isn't

- Sign-in codes, login throttling, ticket locks and unsent outgoing email
- The cron schedule – set it up on the new server
- Add-on tables

### On arrival

- Secrets (mailbox passwords, 2FA secrets, webhook secrets) travel encrypted and are **re-encrypted with the new server's own key**.
- Links inside tickets are updated to the new address.
- **Mailboxes and webhooks are paused** on the copy until you switch them on, so the two servers don't both fetch the same mailbox. Use `--keep-active` on the command line to leave them on.

The two help desks can use different databases (for example SQLite on staging, MySQL in production). The new server must run the same or a newer version.

## Catching up afterwards

If the original keeps running after the copy – for example staging stays live until DNS moves – bring the new server up to date with **Admin → Import → From another BAKKBONE Help Centre** and a fresh migration key.

It brings across new and changed tickets, messages, attachments, history, users, organisations, tasks and KB articles:

- **Existing rows are matched** by earlier runs, email, name, or ticket number and customer, so nothing is duplicated – even when both servers have created their own tickets since the copy.
- **Changed on both sides:** the newer change wins.
- **After the first run**, only changes since the previous run are fetched.
- **Not touched:** settings, templates, filters, webhooks and API keys.

This also works for **merging two separate help desks**.

## When the servers can't reach each other

For example, a copy on your own computer:

1. After creating the key, click **Download export file**, or run:
   ```bash
   php bin/export.php --out=helpcentre.bhcx
   ```
   (this prints its own migration key).
2. Upload the file into the new server's `storage/import` folder.
3. During setup choose **A copy of another BAKKBONE Help Centre → From an export file**.

The file is encrypted with the migration key.

## From the command line

```bash
# From a live help desk
php bin/install.php --url=https://help.example.com --db-name=helpcentre --db-user=... --db-pass=... \
  --from=https://staging.example.com --key=bkhc_...

# From an export file, into SQLite
php bin/install.php --url=https://help.example.com --driver=sqlite \
  --file=/path/helpcentre.bhcx --key=bkhc_...
```

If a copy is interrupted, run `php bin/install.php` again to continue it.
