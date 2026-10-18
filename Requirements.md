# Requirements

## PHP

**PHP 8.1 or newer.** The help desk refuses to start on older versions and tells you which version the server is running.

| Extension | Needed for |
|---|---|
| `pdo` | **Required.** Database access |
| `pdo_mysql` or `pdo_sqlite` | **Required** (one of them). MySQL/MariaDB or SQLite |
| `openssl` | **Required.** Encryption of stored secrets, TLS mail connections |
| `mbstring` | **Required.** Text handling |
| `json` | **Required** |
| `curl` | **Required.** Microsoft Graph, OAuth, webhooks, CAPTCHA, first-run library download |
| `zip` (or `phar`) | First-run library download (unpacking the zips) |
| `iconv` | Recommended. Decoding emails in legacy character sets |
| `fileinfo` | Recommended. MIME-type detection for uploaded attachments |
| `intl` | Recommended. Internationalised email addresses |

The deprecated PHP `imap` extension is **not** needed – the IMAP and POP3 clients are built in.

## Database

- **MySQL 5.7+ or MariaDB 10.3+** for production.
- **SQLite** for small installs, testing and local trials.

Create the database with `utf8mb4`:

```sql
CREATE DATABASE helpcentre CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'helpcentre'@'localhost' IDENTIFIED BY 'a-strong-password';
GRANT ALL PRIVILEGES ON helpcentre.* TO 'helpcentre'@'localhost';
```

## Web server

Any server that can run PHP:

- **Apache** with `mod_rewrite` (`.htaccess` files are included)
- **nginx** with PHP-FPM
- **IIS**
- PHP's built-in server for local testing

See [[Web Server Configuration]].

## Scheduled tasks

One of: cron, Windows Task Scheduler, or a web-cron service that can call a URL. See [[Cron and Scheduled Tasks]].

## Third-party libraries

Only two, both fetched and checksum-verified automatically on first load:

| Library | Version | Licence | Used for |
|---|---|---|---|
| [PHPMailer](https://github.com/PHPMailer/PHPMailer) | 7.1.1 | LGPL-2.1 | Building outgoing mail |
| [HTML Purifier](http://htmlpurifier.org/) | 4.19.1 | LGPL-2.1 | Sanitising HTML from emails and replies |

The download needs outbound HTTPS access to GitHub once. Without it you upload two zip files in the browser instead – see [[Installation]]. Composer is supported but optional.

## File permissions

PHP must be able to write to:

- `storage/` – always (attachments, cache, sessions, logs, downloaded libraries)
- `config/` – during installation only (the installer writes `config/config.php`)
