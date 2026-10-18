# Configuration File

`config/config.php` is written by the installer. It returns a PHP array. Most behaviour is configured in the browser under **Admin → Settings** ([[Admin Settings Reference]]); this file only holds what must be known before the database is reached, or what admins shouldn't be able to change from the browser.

> Back this file up. If `app_key` is lost or changed, every stored secret (mailbox passwords, OAuth client secrets, 2FA secrets, webhook and CAPTCHA secrets) becomes unreadable.

## Example

```php
<?php
return [
    'installed' => true,

    'db' => [
        'driver' => 'mysql',
        'host' => 'localhost',
        'port' => 3306,
        'name' => 'helpcentre',
        'user' => 'helpcentre',
        'pass' => 'change-me',
    ],

    'app_key' => 'base64:…',
    'cron_key' => '…',
    'base_url' => 'https://help.example.com',
    'pretty_urls' => true,
    'debug' => false,
    'trusted_proxies' => [],
];
```

## Options

| Key | Default | Meaning |
|---|---|---|
| `installed` | – | `true` once installed. Without it, every request redirects to `/setup`. |
| `db.driver` | `mysql` | `mysql` (MySQL 5.7+ / MariaDB 10.3+) or `sqlite`. |
| `db.host`, `db.port`, `db.name`, `db.user`, `db.pass` | – | MySQL connection. |
| `db.socket` | – | Optional Unix socket instead of host/port. |
| `db.path` | – | SQLite database file, e.g. `__DIR__ . '/../storage/helpcentre.sqlite'`. |
| `app_key` | – | `base64:` + 32 random bytes. Encrypts secrets at rest (AES-256-GCM) and signs links. Generate with `php -r "echo 'base64:'.base64_encode(random_bytes(32)), PHP_EOL;"`. |
| `cron_key` | – | Secret for the web cron URL `/api/cron?key=…`. |
| `base_url` | auto-detected | Full public URL, no trailing slash. Used in emails, signed links and webhooks, so set it explicitly. |
| `pretty_urls` | `true` | `false` gives `/index.php/panel/...` URLs for servers without rewriting. |
| `debug` | `false` | Show errors and stack traces on screen. **Never on a live site.** |
| `trusted_proxies` | `[]` | Proxy IPs whose `X-Forwarded-For` / `X-Forwarded-Proto` headers are trusted. See [[Web Server Configuration]]. |
| `storage_path` | `storage/` | Move attachments, cache, sessions and logs elsewhere, e.g. `/var/lib/helpcentre`. |
| `webhooks_allow_private` | `false` | Allow webhooks to private and LAN addresses (blocked by default to prevent SSRF). |
| `mail_insecure_tls` | `false` | Skip TLS certificate checks for IMAP/POP3. Not recommended. |
| `safe_mode` | `false` | Load no add-ons. Use if an add-on stops the site loading. |
| `addon_uploads` | `false` | Show an upload box for add-on `.zip` files on **Admin → Add-ons**. Off by default because an add-on can run any code. |

## Keys the installer manages

During a copy or import the installer temporarily adds keys such as `cloning` or `importing` so an interrupted run can resume. Don't add or remove these by hand; re-run the installer (or `php bin/install.php`) to continue.
