# Installation

There are three ways to install. All of them end at the same place: a `config/config.php` file and a database with the tables created.

- [Drag-and-drop](#drag-and-drop-install) – upload the folder, open it in a browser. No Composer, no shell.
- [With Composer and the command line](#with-composer-and-the-command-line)
- [Writing the config by hand](#writing-the-config-by-hand)

Check the [[Requirements]] first.

## Drag-and-drop install

1. **Create a database.** In your hosting control panel, create an empty MySQL/MariaDB database and a user with full rights on it. Skip this if you'll use SQLite.
2. **Upload the files.** Upload the whole `BAKKBONE-Help-Centre` folder by FTP or the file manager. Either:
   - upload it anywhere and point the (sub)domain's **document root at its `public/` folder** (best), or
   - upload its *contents* straight into the web root (for example `public_html`). The included `.htaccess` files route requests into `public/` and lock away the private folders (`config`, `storage`, `src`, `templates`…). This only works on Apache – see [[Web Server Configuration]].
3. **Check permissions.** `storage/` (and, during installation, `config/`) must be writable by PHP. On most shared hosts this is already the case.
4. **Open the site in your browser.** On the first visit it:
   - downloads **PHPMailer** and **HTML Purifier** from GitHub into `storage/lib/`;
   - checks each against a SHA-256 checksum built into `src/Core/Dependencies.php` – anything that doesn't match exactly is rejected and never loaded;
   - continues to the **web installer** at `/setup`.

   If the server can't reach GitHub, the page shows both download links and an upload form. Download the two zips on your own computer and upload them; they're checked the same way.
5. **Run the installer.** Choose the language, enter the database details and create your administrator account. The installer:
   - detects whether URL rewriting works and turns pretty URLs on or off to match;
   - **warns you if any private folder is readable from the web** (this happens on nginx/IIS when the document root isn't `public/`). Fix it before continuing.
6. **Sign in** at `/panel`, add a mailbox under **Admin → Mailboxes** ([[Email Setup]]), then [[set up cron|Cron and Scheduled Tasks]].

> **Back up `config/config.php`.** It holds your database password and the `app_key`, which encrypts stored mailbox passwords, OAuth secrets and 2FA secrets. Losing the key makes those secrets unreadable.

### Installer choices

The first setup screen offers three starting points:

| Choice | What happens |
|---|---|
| **A new help desk** | Starter departments, statuses, priorities, help topics and email templates are created in the chosen language. |
| **Moving from osTicket** | osTicket's departments, topics, statuses and so on are imported instead of the starter ones. See [[Migrating from osTicket]]. |
| **A copy of another BAKKBONE Help Centre** | Everything is copied from another install using a migration key or export file. See [[Copying a Help Desk]]. |

### Pre-bundled release zip

For servers with no internet access, put the libraries inside the folder before zipping:

```
lib/phpmailer/src/…
lib/htmlpurifier/library/…
```

They're picked up automatically and nothing is downloaded.

## With Composer and the command line

```bash
cd /var/www
git clone <your repo> BAKKBONE-Help-Centre
cd BAKKBONE-Help-Centre
composer install --no-dev --optimize-autoloader
```

If `vendor/` exists it's used instead of the built-in loader. Make `storage/` and `config/` writable, then either open the site and use the web installer, or run the command-line installer:

```bash
php bin/install.php --url=https://help.example.com \
  --db-host=localhost --db-name=helpcentre --db-user=helpcentre --db-pass='a-strong-password' \
  --admin-email=you@example.com --admin-user=admin --admin-pass='a long admin password' \
  --admin-first=Your --admin-last=Name
```

Other useful options:

| Option | Meaning |
|---|---|
| `--driver=sqlite` | Use SQLite (optionally `--sqlite-path=…`) |
| `--name=…`, `--company=…` | Help desk and company name |
| `--timezone=…` | Default `Australia/Sydney` |
| `--lang=fr` | Install in another language (a pack in `lang/` or `custom/lang/`) |
| `--no-pretty-urls` | Use `/index.php/...` links |

`php bin/install.php --help` lists everything, including the copy and osTicket options. See [[Command-Line Tools]].

## Quick local trial

```bash
php -S 127.0.0.1:8080 -t public public/index.php
```

Open `http://127.0.0.1:8080` and choose SQLite in the installer.

## Writing the config by hand

1. Copy `config/config.sample.php` to `config/config.php`.
2. Fill in the database details and `base_url` (no trailing slash).
3. Generate `app_key`:
   ```bash
   php -r "echo 'base64:'.base64_encode(random_bytes(32)), PHP_EOL;"
   ```
4. Set `cron_key` to any long random string.
5. Run `php bin/upgrade.php` to create the tables.

Every option is described on [[Configuration File]].

## After installing

- [ ] Add a mailbox and send a test email – [[Email Setup]]
- [ ] Set up cron – [[Cron and Scheduled Tasks]]
- [ ] Review **Admin → Settings** – [[Admin Settings Reference]]
- [ ] Create departments, help topics and agents – [[Tickets]], [[Agents, Roles and Permissions]]
- [ ] Consider enforcing 2FA for agents and adding CAPTCHA – [[Security]]
- [ ] Back up `config/config.php`
