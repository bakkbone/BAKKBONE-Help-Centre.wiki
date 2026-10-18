# Security

## Accounts and sign-in

- Passwords are hashed with **Argon2id** (or bcrypt where unavailable). Hashes are upgraded transparently at sign-in. Passwords must be at least 10 characters.
- **Brute-force throttling** applies per account and per IP to sign-ins, codes and resets (**Failed attempts before lockout** / **Lockout duration**).
- Sign-in, code and password-reset responses **don't reveal whether an account exists**.
- **Emailed codes** are 6 digits, stored only as HMAC hashes, single-use, expire after 10 minutes (configurable) and allow at most 5 guesses.
- **TOTP 2FA** for agents works with any authenticator app, rejects replayed codes and can be enforced for all agents. Admins can reset an agent's 2FA.

## Sessions and requests

- **CSRF tokens** on every form and state-changing request.
- Session cookies are `HttpOnly`, `SameSite=Lax` and `Secure` over HTTPS. The session ID is regenerated at sign-in. Agents and end users have separate idle timeouts.
- A strict **Content-Security-Policy** with no inline scripts, plus **HSTS** on HTTPS, `X-Frame-Options` and `X-Content-Type-Options: nosniff`.
- All database queries use prepared statements.

## Content

- All HTML from emails, replies and signatures is sanitised with **HTML Purifier**.
- Attachments are stored **outside the web root** and only served through permission checks. They download rather than display; only safe image types and PDF display inline – never SVG or HTML. PHP files are always rejected.

## Secrets

Mailbox passwords, OAuth client secrets, CAPTCHA and webhook secrets and 2FA secrets are **encrypted at rest** with AES-256-GCM using `app_key`. API keys are stored only as SHA-256 hashes.

## Network

- **Webhooks** to private or LAN addresses are blocked by default (SSRF protection).
- **API keys** can be restricted to IPs or CIDR ranges.
- The first-run library download is verified against **SHA-256 checksums** built into the code; anything that doesn't match is never loaded.

## Public forms

CAPTCHA (Cloudflare Turnstile, hCaptcha or reCAPTCHA v2) is available on public forms. A honeypot and timing check are always on.

## Logs

- **Audit log** – agent actions.
- **System log** – errors, rejected API requests, bounces and other warnings.

## Hardening checklist

- [ ] Web root is `public/` (or Apache `.htaccess` protection confirmed by the installer)
- [ ] HTTPS only
- [ ] `'debug' => false`
- [ ] `config/config.php` backed up and not writable by the web server after install
- [ ] **Require two-factor authentication** for agents
- [ ] CAPTCHA enabled if the portal is public
- [ ] `trusted_proxies` set to real proxy IPs only (not `['*']` unless the origin is unreachable directly)
- [ ] Microsoft 365 app restricted to the help desk mailbox ([[Microsoft 365]])
- [ ] API keys restricted by IP where possible
- [ ] `'addon_uploads'` left off unless needed; only trusted add-ons installed

## Reporting a vulnerability

Please report security issues privately to BAKKBONE Australia rather than opening a public issue.
