# Cron and Scheduled Tasks

Several things only happen when the scheduled task runs. Without it, email isn't fetched (unless you use [[piping|Email Piping]]), queued email isn't retried and tickets never go overdue.

## What each run does

| Job | Does |
|---|---|
| `mail_fetch` | Fetches new mail from every active mailbox (up to **Max emails fetched per mailbox per cron run**, under Admin → Settings → Email). |
| `mail_queue` | Sends queued outgoing email and retries failures after 5 min, 15 min, 1 h, 4 h and 12 h. |
| `webhooks` | Retries failed webhook deliveries after 1 min, 5 min, 30 min, 2 h and 6 h. |
| `overdue` | Flags open, unanswered tickets past their SLA grace period and sends overdue alerts. |
| `auto_close` | Resolves answered tickets with no user reply after **Auto-resolve after N days** (if set). |
| `cleanup` | Removes expired sign-in codes and ticket locks, system log entries older than 90 days and mail-dedupe records older than 180 days. |
| `addon:*` | Jobs registered by add-ons. |

Runs can't overlap: a lock file in `storage/cache/` makes a second run skip while the first is still working. A failing job is logged and the others still run.

## Setting it up

Run it every 1–5 minutes. Every 2 minutes is a good default.

### Linux / macOS cron

```cron
*/2 * * * * php /var/www/BAKKBONE-Help-Centre/bin/cron.php >/dev/null 2>&1
```

Use the same PHP version as the web server (for example `/usr/bin/php8.3`) if several are installed.

### cPanel

**Cron Jobs** → Common settings *Once every 2 minutes* (or `*/2`), command:

```
/usr/local/bin/php /home/USER/BAKKBONE-Help-Centre/bin/cron.php >/dev/null 2>&1
```

### Windows Task Scheduler

Create a task that runs every 2 minutes:

```
Program:   C:\php\php.exe
Arguments: "D:\path\BAKKBONE-Help-Centre\bin\cron.php"
```

### No shell access – web cron

Call the web cron URL from any web-cron service. The URL, including the secret key, is shown under **Admin → System**:

```
https://help.example.com/api/cron?key=YOUR_CRON_KEY
```

The key is `cron_key` in `config/config.php`. It returns JSON with each job's result.

## Checking it works

- **Admin → System** shows when cron last ran.
- **Admin → System → Run cron now** runs it from the browser and shows the results.
- `php bin/cron.php -v` prints what each job did.
- Failures are written to **Admin → System log**.
