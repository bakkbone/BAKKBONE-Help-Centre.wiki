# Troubleshooting

Start with **Admin → System log** – most failures are recorded there. For errors that stop pages loading, check `storage/logs/php-error.log` and your web server's error log.

## Installation

**The first page asks me to upload two zip files.**
The server can't reach GitHub to download PHPMailer and HTML Purifier. Download both from the links shown and upload them; they're checksum-verified the same way. Or bundle them in `lib/` before uploading – see [Installation](Installation#pre-bundled-release-zip).

**"Checksum mismatch" when uploading the libraries.**
Use exactly the versions linked on the page. Don't unzip and re-zip them.

**The installer warns that private folders are readable.**
Your document root isn't `public/` and the server ignores `.htaccess` (nginx, IIS). Point the root at `public/` – see [[Web Server Configuration]].

**Links give 404 errors after installing.**
URL rewriting isn't working. Enable `mod_rewrite` and `AllowOverride All` (Apache) or add the `try_files` rule (nginx). Or set `'pretty_urls' => false` in `config/config.php`.

**"requires PHP 8.1 or newer" / "requires the PHP '…' extension".**
Switch PHP version or enable the extension in your hosting control panel. See [[Requirements]].

**`config/config.php` couldn't be written.**
Make `config/` writable during installation, or create the file with the contents the installer shows.

## Email

**No new tickets from email.**
1. Is cron running? **Admin → System** shows the last run. See [[Cron and Scheduled Tasks]].
2. Use **Test incoming connection** and **Fetch now** on the mailbox.
3. Check **Accept new tickets by email from unregistered addresses** (Admin → Settings → Email).
4. Check the ban list and [[Ticket Filters]] for a *Reject* rule.
5. Look in the system log for "Email rejected" or "Bounce".

**Emails come in but aren't sent.**
Check **Admin → Mail queue** for the error on each message, and use **Send test email** on the mailbox. Make sure a default outgoing mailbox is set.

**Microsoft 365 won't connect.**
See [Microsoft 365](Microsoft-365#common-errors).

**Gmail rejects the password.**
Use an **app password** (requires 2-Step Verification on the Google account), not your normal password.

**Replies create new tickets instead of threading.**
The customer's mail client may have stripped the headers and the subject tag. Make sure the subject keeps `[#number]`. A reply from an address that isn't on the ticket and only matches by subject deliberately opens a new ticket.

**Quoted history isn't removed from replies.**
The customer replied below the separator line, or their client rewrote it. The reply separator is configurable under **Admin → Settings → Email**.

**Certificate errors connecting to IMAP/POP3.**
Fix the mail server's certificate or use its proper hostname. As a last resort, `'mail_insecure_tls' => true` skips verification.

## Sign-in

**Locked out after too many attempts.**
Wait for the lockout duration to pass.

**An agent lost their 2FA device.**
An admin uses **Reset 2FA** on the agent's page under **Admin → Agents**.

**The only admin is locked out of 2FA.**
Someone with database access needs to clear that agent's 2FA secret.

## Webhooks

**Webhook never arrives.**
Check the webhook's **delivery log** for the response. Requests to private/LAN addresses are blocked unless `'webhooks_allow_private' => true`. Retries need cron.

**Signature doesn't verify.**
Sign the **raw** request body exactly as received, prefixed with the timestamp and a dot. See [Webhooks](Webhooks#signing).

## Add-ons

**The site broke after enabling an add-on.**
A fatal error switches the add-on off automatically. If the site still won't load, add `'safe_mode' => true` to `config/config.php`, or rename the add-on's folder. See [Add-on Development](Add-on-Development#9-when-something-goes-wrong).

## Attachments

**Uploads fail or are rejected.**
Check the extension is in **Allowed file extensions**, and that the file is under **Maximum file size**, PHP's `upload_max_filesize`/`post_max_size` and nginx's `client_max_body_size`.

## Database upgrades

**A banner says the automatic database upgrade failed.**
The reason is in **Admin → System log**. Fix it (often a database permission) and use **Admin → System → Check / apply database upgrades**, or run `php bin/upgrade.php`.

## Seeing the real error

Temporarily set `'debug' => true` in `config/config.php` to show errors and stack traces on screen. Turn it off again straight away – never leave it on a live site.
