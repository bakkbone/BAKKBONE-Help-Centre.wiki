# Add-on Development

Add-ons add features without editing the help desk's own files, so updating BAKKBONE Help Centre never overwrites your work. An add-on can:

- react when something happens (a ticket is created, closed, transferred…)
- change things as they pass through (outgoing emails, merge tags, new tickets)
- add HTML to pages (the ticket sidebar, the dashboard, every page's `<head>`)
- add its own pages to the agent panel and the portal, with menu links
- add API endpoints, scheduled jobs, permissions, settings and database tables

For small visual changes you don't need an add-on – see [[Customising]].

Add-ons must be GPL-licensed – see [Licensing](#licensing).

**Quickest start:** copy `addons/hello-world/`, rename the folder and change `name` in `addon.json`. Don't edit the example in place; updates ship a fresh copy of it. The full developer guide is also in `ADDONS.md` in the repository.

## 1. Layout

```
addons/
  my-addon/              ← folder name = the add-on's "slug"
    addon.json           ← required: name, version, settings…
    addon.php            ← required: runs on every request while switched on
    schema.php           ← optional: database tables
    templates/           ← optional: page templates (*.php)
    assets/              ← optional: CSS, JS, images → /addons/my-addon/assets/…
    lang/                ← optional: translations
    src/                 ← optional: classes (see "autoload")
```

The slug is lower-case letters, numbers and dashes, at most 40 characters. Folders starting with `_` or `.` are ignored.

Switch add-ons on and off under **Admin → Add-ons**. Switching off keeps the add-on's settings and tables.

## 2. addon.json

```json
{
    "name": "My Add-on",
    "version": "1.0.0",
    "description": "One line shown on the Add-ons page.",
    "author": "You",
    "url": "https://example.com",
    "requires": { "helpcentre": ">=1.0.0", "php": ">=8.1", "extensions": ["curl"] },
    "autoload": { "Acme\\MyAddon\\": "src/" },
    "settings": {
        "api_token": { "label": "API token", "type": "password", "required": true },
        "mode": { "label": "Mode", "type": "select", "options": { "live": "Live", "test": "Test" }, "default": "test" }
    }
}
```

| Key | Notes |
|---|---|
| `version` | Bump it when you change `schema.php`; new tables/columns are added on the next page load. |
| `requires` | If unmet, the add-on shows "Can't load" with the reason. |
| `autoload` | PSR-4. The `Bakkbone\` namespace is reserved. |
| `main` | Optional: a different file name instead of `addon.php`. |
| `settings` | Shown as a form under **Admin → Add-ons → Settings**. |

**Setting types:** `text`, `textarea`, `number`, `email`, `url`, `color`, `checkbox`, `select` (with `options`), and `password` (stored encrypted, never shown again). Each can have `label`, `hint`, `default` and `required`.

## 3. addon.php

The file runs with `$addon` in scope. Register what you need and return – it runs on every request, so don't do slow work here.

```php
<?php
/** @var \Bakkbone\HelpCentre\Core\Addon $addon */

$addon->on('ticket.closed', function (array $ticket, array $extra) use ($addon) {
    $addon->log('Closed #' . $ticket['number']);
});
```

### The `$addon` API

| Method | What it does |
|---|---|
| `on($event, $fn, $priority = 10)` | Run `$fn` when an event happens. Lower priority runs first. |
| `filter($name, $fn, $priority = 10)` | Change a value; `$fn` **must return it**. |
| `slot($name, $fn, $priority = 10)` | Add HTML to a page; `$fn(array $context)` returns or echoes HTML. |
| `panelRoute($method, $path, $fn, $permission = null)` | Agent page at `/panel/addons/{slug}{path}`. |
| `portalRoute($method, $path, $fn)` | Public page at `/addons/{slug}{path}`. |
| `apiRoute($method, $path, $fn, $requireKey = true)` | Endpoint at `/api/addons/{slug}{path}`. The API key row is passed as the last argument. |
| `navItem($label, $path = '', $icon = 'extension', $permission = null)` | Agent menu link. `$icon` is a name from `public/assets/icons.svg` or an image URL. |
| `portalNavItem($label, $path = '', $signedInOnly = false)` | Portal menu link. |
| `view($template, $data = [], $area = 'panel')` | Render `templates/{template}.php` inside the panel or `'portal'` layout. Set `title` in `$data`. |
| `render($template, $data = [])` | Render a template to a string. |
| `url($path)`, `portalUrl($path)`, `asset($file)` | URLs for your pages and assets. |
| `setting($key, $default)` / `setSetting($key, $value)` | Read and write settings and your own state. |
| `permission($key, $label)` / `can($key)` | Register a permission for roles, and check it. |
| `db()` / `table($name)` | The database, and the full name of your table (`notes` → `addon_my_addon_notes`). |
| `cron($name, $fn)` | Run on every cron run. Return a short status string. |
| `onEnable($fn)` / `onDisable($fn)` | Run once when switched on or off. |
| `log($message, $details = '', $level = 'info')` | Write to **Admin → System log**. |

Route paths use the core patterns: `'/item/{id:\d+}'` passes `id` as a string. `$method` is `GET`, `POST` or `ANY`. **Panel and portal POSTs are CSRF-checked automatically** – include `<?= csrf_field() ?>` in forms. API routes use keys instead.

Templates get the core helpers – `e()` (escape: always use it), `url()`, `icon()`, `csrf_field()`, `fmt_dt()`, `time_ago()`, `setting()`, `__()`, `t()` – plus `$addon` and your `$data`.

Useful core classes (namespace `Bakkbone\HelpCentre\`): `Services\Tickets` (`find`, `context`, `postNote`, `setStatus`, `assign`, `transfer`…), `Services\Users`, `Services\Staff` (`can`, `canAccessTicket`), `Services\Auth` (`staff()`, `user()`), `Core\Request`, `Core\Session` (`flash`), `Core\View` (`json`, `redirect`), `Mail\Mailer::send`.

## 4. Events

Every ticket listener gets the **ticket row** and an **`$extra`** array with the acting agent (`staff.name`, `staff.email`) where there is one.

| Event | When | `$extra` also has |
|---|---|---|
| `ticket.created` | A ticket is opened | `message`, `poster.name` |
| `ticket.message` | The user adds a message | `message`, `poster.name` |
| `ticket.reply` | An agent replies | `message`, `poster.name` |
| `ticket.note` | An internal note is added | `message`, `poster.name` |
| `ticket.assigned` | Assigned or unassigned | |
| `ticket.status` | Status changes | |
| `ticket.closed` | Changes to a closed status | |
| `ticket.transferred` | Moved to another department | `from_dept`, `from_dept_id`, `comments` |
| `ticket.priority` | Priority changes | `from_priority` |
| `ticket.merged` | Others merged into this one | `merged_ids` |
| `ticket.deleted` | About to be deleted | |
| `ticket.overdue` | Became overdue | |
| `ticket.any` | Any of the above – listener gets `($event, $ticket, $extra)` | |

| Other event | Listener gets |
|---|---|
| `ticket.updated` | `($ticket, $changes, $agent)` after subject/priority/topic/SLA/due/user edits; `$changes` is `['field' => ['from' => …, 'to' => …]]` |
| `user.created` | `($user)` |
| `cron` | `()` once per cron run |

## 5. Filters

**Always return the value.**

| Filter | Value | Also gets | Notes |
|---|---|---|---|
| `ticket.context` | Merge-tag data | `$ticket` | `$ctx['crm']['tier'] = 'Gold'` creates `%{crm.tier}`. |
| `ticket.before_create` | New-ticket data | | Change `subject`, `message`, `email`, `name`, `source`, `topic_id`, `dept_id`, `priority_id`, `sla_id`, `staff_id`, `team_id`, `status_id` – or return `['reject' => 'Reason']`. Overrides help topics and filters. |
| `mail.outgoing` | Email (`to`, `cc`, `subject`, `html`, `headers`…) | mailbox row | Return `false` to stop the email. |

## 6. Page slots

Return or echo HTML. **Escape user content with `e()`.**

| Slot | Where | `$context` |
|---|---|---|
| `panel.head` / `portal.head` | Inside `<head>` | |
| `panel.body_end` / `portal.body_end` | Before `</body>` | |
| `panel.dashboard` | Top of the agent dashboard | `staff` |
| `panel.ticket.sidebar` | End of the ticket sidebar | `ticket`, `user`, `staff` |
| `panel.ticket.main` | Below the reply box | `ticket`, `user`, `staff` |
| `panel.user.sidebar` | End of a user's sidebar | `user` |
| `portal.ticket.sidebar` | Portal ticket sidebar | `ticket` |

Use the core CSS classes (`card`, `card-head`, `card-body`, `btn`, `btn-sm`, `field`, `badge`, `alert alert-warning`…) and CSS variables (`var(--md-primary)`, `var(--md-surface-container)`…) so your HTML matches in light and dark mode.

**Scripts:** inline `<script>` is blocked by the Content-Security-Policy. Put JavaScript in `assets/`:

```php
$addon->slot('panel.body_end', fn() => '<script src="' . e($addon->asset('app.js')) . '" defer></script>');
```

To POST to your own routes from JavaScript, send the token from `<meta name="csrf-token">` as an `X-CSRF-Token` header.

## 7. Database tables

`schema.php`, in the same format as `database/schema.php`:

```php
<?php
return [
    'notes' => [
        'columns' => ['id' => 'pk', 'ticket_id' => 'int|0', 'body' => 'text', 'created_at' => 'datetime'],
        'index' => [['ticket_id']],
    ],
];
```

Column types: `pk`, `int`, `bigint`, `bool`, `string:<length>`, `text`, `longtext`, `datetime`; add `|default`. Tables and columns are added when switched on and whenever `version` changes; nothing is ever dropped. Store times with `\Bakkbone\HelpCentre\Core\DB::now()` (UTC).

`$addon->db()`: `all($sql, $params)`, `row()`, `val()`, `col()`, `insert($table, $data)`, `update($table, $data, $where, $params)`, `delete($table, $where, $params)`, `tx(fn)`. Always use `?` parameters. Stick to standard SQL to work on both MySQL and SQLite.

Add-on tables aren't copied by [[Copying a Help Desk]].

## 8. Translations

Pass text through the core helpers so it follows the help desk's language:

```php
$addon->navItem(__('Hello stats'), '', 'extension', 'view_stats');
```

```php
<h1><?= t('{name} settings', ['name' => $title]) ?></h1>
<p><?= tn('{n} note', '{n} notes', $count) ?></p>
```

`__()` / `_n()` return plain text; `t()` / `tn()` return HTML-safe text. `addon.json` labels are translated too. Build your string list with:

```
php bin/i18n.php extract --addon=my-addon
```

Use CSS logical properties (`margin-inline-start`…) so pages mirror in right-to-left languages. See [[Translations]].

## 9. When something goes wrong

- A listener, filter or slot that **throws** is skipped and logged; the page carries on.
- An add-on that causes a **fatal error** is **switched off automatically**, with the reason on the Add-ons page.
- If the site still won't load, add `'safe_mode' => true,` to `config/config.php`, or rename the add-on's folder.
- `'debug' => true` shows errors on screen while developing (never on a live site).

## 10. Installing and updating

- **FTP / file manager:** copy the folder into `addons/`, then switch it on. To update, replace the folder.
- **Upload:** with `'addon_uploads' => true` in `config/config.php`, the Add-ons page accepts a `.zip` with `addon.json` at the top (or inside one folder). Off by default, because an add-on can run any code on the server.

Add-ons have full access to the help desk and database. Only install ones you wrote or trust.

## Licensing

Add-ons must be licensed under the GNU General Public License, version 3 or later (`GPL-3.0-or-later`), the same licence as BAKKBONE Help Centre. Add-ons run inside the help desk and use its classes, hooks and templates, so they're treated as part of it.

When you distribute an add-on:

- include the GPL licence text (a `LICENSE` file in the add-on's folder);
- make the source available to everyone you give the add-on to – for a PHP add-on, shipping the folder as-is does this;
- check that any libraries you bundle are GPL-compatible.

See [[License]].
