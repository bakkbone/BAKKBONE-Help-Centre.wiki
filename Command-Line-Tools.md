# Command-Line Tools

All scripts live in `bin/` and are run with PHP from the help desk's folder. Each explains its options with `--help`. None of them are needed for a drag-and-drop install – they're for servers with shell access.

| Script | Purpose |
|---|---|
| `cron.php` | Run scheduled tasks |
| `pipe.php` | Receive one email on standard input |
| `install.php` | Install, copy another help desk, or install from osTicket |
| `upgrade.php` | Apply database upgrades |
| `export.php` | Export to an encrypted file for copying |
| `import-osticket.php` | Import from osTicket into an installed help desk |
| `i18n.php` | Translation tools |

## cron.php

```bash
php bin/cron.php       # run all jobs
php bin/cron.php -v    # and print each job's result
```

See [[Cron and Scheduled Tasks]].

## pipe.php

```bash
php bin/pipe.php < message.eml
```

Exits `75` on temporary failures so the MTA retries. See [[Email Piping]].

## install.php

**Fresh install (MySQL)**

```bash
php bin/install.php --url=https://help.example.com --db-host=localhost --db-name=helpcentre \
  --db-user=helpcentre --db-pass=secret --admin-email=you@example.com --admin-user=admin \
  --admin-pass='a long password' --admin-first=Sam --admin-last=Smith
```

**Fresh install (SQLite)**

```bash
php bin/install.php --driver=sqlite --url=http://localhost:8080 --admin-email=... --admin-pass=...
```

**Copy of another help desk** (instead of the `--admin-*` options)

```bash
php bin/install.php --url=https://help.example.com --db-name=... --from=https://staging.example.com --key=bkhc_...
php bin/install.php --url=https://help.example.com --db-name=... --file=/path/helpcentre.bhcx --key=bkhc_...
```

**From osTicket** (with the `--admin-*` options)

```bash
php bin/install.php --url=... --db-name=... --admin-email=... --admin-pass=... \
  --osticket-path=/var/www/osticket [--osticket-templates]
```

or `--osticket-db-host= --osticket-db-name= --osticket-db-user= --osticket-db-pass= [--osticket-db-prefix=ost_]`.

| Option | Meaning |
|---|---|
| `--url` | Public URL (required) |
| `--driver` | `mysql` (default) or `sqlite` |
| `--db-host`, `--db-port`, `--db-name`, `--db-user`, `--db-pass` | MySQL connection |
| `--sqlite-path` | SQLite file (default `storage/helpcentre.sqlite`) |
| `--admin-email`, `--admin-pass` | Administrator (required for fresh installs) |
| `--admin-user`, `--admin-first`, `--admin-last` | Optional administrator details |
| `--name`, `--company`, `--timezone` | Help desk name, company, time zone |
| `--lang` | Install in another language |
| `--no-pretty-urls` | Use `/index.php/...` links |
| `--keep-active` | When copying, leave mailboxes and webhooks switched on |

If a copy or import is interrupted, run `php bin/install.php` again to continue it. If `config/config.php` can't be written, the script prints its contents for you to create by hand.

## upgrade.php

```bash
php bin/upgrade.php
```

Prints what changed, or "Database is up to date." Also creates the tables after [writing the config by hand](Installation#writing-the-config-by-hand).

## export.php

```bash
php bin/export.php --out=/path/to/helpcentre.bhcx
```

Prints a migration key valid for 24 hours. See [[Copying a Help Desk]].

## import-osticket.php

```bash
php bin/import-osticket.php --ost-path=/var/www/osticket
php bin/import-osticket.php --db-host=localhost --db-name=osticket --db-user=ost --db-pass=secret [--db-prefix=ost_]
php bin/import-osticket.php --resume
```

Also `--templates` and `--files=`. See [[Migrating from osTicket]].

## i18n.php

```bash
php bin/i18n.php extract [--addon=slug]
php bin/i18n.php update custom/lang/fr.json
php bin/i18n.php check custom/lang/fr.json
php bin/i18n.php pseudo xx [--rtl]
```

See [[Translations]].
