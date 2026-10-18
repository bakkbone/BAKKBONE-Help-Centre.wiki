# Portals and Sign-In

There are two separate areas, each with its own sign-in and session timeout:

| Area | URL | For |
|---|---|---|
| End-user portal | `/` | Customers |
| Agent panel | `/panel` | Agents and administrators |

Both are fully responsive and switch to dark mode automatically when the device uses it.

## The end-user portal

| Page | URL |
|---|---|
| Home (intro text and knowledge base search) | `/` |
| Knowledge base | `/kb` |
| Open a ticket | `/open` |
| My tickets | `/tickets` |
| A ticket | `/tickets/{number}` |
| Check ticket status | `/status` |
| Sign in | `/login` |
| Register | `/register` |
| Reset password | `/reset` |
| Profile | `/profile` |

**Opening a ticket** offers help topics, custom fields, attachments and CAPTCHA (if configured). Sign-in can be required under **Admin → Settings → Portals & sign-in → Require sign-in to open tickets**.

**Check ticket status** lets someone without an account enter their email and ticket number; they're emailed a one-time code that opens the ticket.

**Signed email links.** Every notification email to a user contains a personal link (`/view/{number}/{token}`) that opens that one ticket without a password.

The home page text and the "ticket submitted" message are edited under **Admin → Settings → Portal pages**, where the portal knowledge base can also be hidden.

## Organisations

Users can belong to an **organisation** (agent panel → Organisations):

- Users are added automatically when their email domain matches the organisation.
- **Ticket sharing** optionally lets members see each other's tickets in the portal.

## End-user sign-in

Configured under **Admin → Settings → Portals & sign-in**:

| Setting | |
|---|---|
| End-user registration | *Anyone can register* (with email verification) or *Disabled* (users are only created by email or by agents). |
| Allow password sign-in | |
| Allow passwordless sign-in | An emailed 6-digit code. |
| Also require CAPTCHA on sign-in | |
| End-user idle session timeout | Minutes. |

At least one method must stay enabled; if you switch both off, passwordless is kept on.

## Agent sign-in

| Setting | |
|---|---|
| Allow password sign-in | |
| Allow passwordless sign-in | Emailed 6-digit code. The email includes the requesting IP address. |
| Require two-factor authentication | Every agent must set up a TOTP app. |
| Agent idle session timeout | Minutes. |

The same rule applies: at least one agent sign-in method always stays on.

### Two-factor authentication (TOTP)

Agents enable 2FA under **Profile**: scan the QR code with an authenticator app and enter a code to confirm. After that, sign-in asks for a code after the password or emailed code. Codes can't be replayed.

If an agent loses their device, an admin uses **Reset 2FA** on the agent's page under **Admin → Agents**.

## Codes and lockouts

- Emailed codes are 6 digits, single-use, expire after **Emailed code lifetime** minutes (default 10) and allow at most 5 guesses.
- **Failed attempts before lockout** and **Lockout duration** apply per account and per IP.
- Sign-in, code and password-reset responses never reveal whether an account exists.

See [[Security]].

## CAPTCHA

Public forms can use **Cloudflare Turnstile**, **hCaptcha** or **Google reCAPTCHA v2**. Enter the site key and secret under **Portals & sign-in**. A honeypot field and timing check are always on, even with no CAPTCHA.
