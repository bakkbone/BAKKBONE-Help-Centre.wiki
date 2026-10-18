# Webhooks

Webhooks send ticket events to other systems – Slack, Teams, Zapier, a CRM, your own app – without writing an add-on. Set them up under **Admin → Webhooks**.

## Events

| Event | When |
|---|---|
| `ticket.created` | A ticket is opened (any source) |
| `ticket.message` | The end user adds a message |
| `ticket.reply` | An agent replies |
| `ticket.note` | An internal note is added |
| `ticket.assigned` | Assigned or unassigned |
| `ticket.status` | Status changes |
| `ticket.closed` | Status changes to a closed state |
| `ticket.overdue` | Became overdue (from cron) |

A webhook can be limited to certain departments.

## Request

| Setting | Options |
|---|---|
| URL | Any `https://` (or `http://`) address. Private and LAN addresses are blocked unless `'webhooks_allow_private' => true` is set in [[Configuration File]]. |
| Method | POST, PUT, PATCH or GET |
| Format | JSON, form-encoded or plain text |
| Headers | Extra headers such as `Authorization: Bearer …`. Headers can contain merge tags. |
| Body template | Blank = the full default payload. Otherwise your own template with merge tags. |
| Secret | Signs every request (below). Stored encrypted. |

### Default payload

With the body template left blank, the request carries the event plus the full `ticket`, `user`, `message`, `helpdesk` and `staff` objects.

### Custom body template

Write the body you want, using [[merge tags|Email Templates and Merge Tags]]. Values are escaped automatically for the chosen format, so quotes in a subject can't break your JSON:

```json
{
  "text": "New ticket #%{ticket.number} from %{user.name}: %{ticket.subject}",
  "url": "%{ticket.staff_url}",
  "priority": "%{ticket.priority}",
  "website": "%{ticket.field.florist_website}"
}
```

#### Slack incoming webhook

```json
{ "text": ":ticket: <%{ticket.staff_url}|#%{ticket.number}> %{ticket.subject} — %{user.name} (%{ticket.dept})" }
```

#### Microsoft Teams (workflow webhook)

```json
{ "text": "**New ticket #%{ticket.number}**: %{ticket.subject}\n\nFrom %{user.name} · [Open](%{ticket.staff_url})" }
```

## Signing

If a secret is set, every request carries:

```
X-HelpCentre-Timestamp: 1760745600
X-HelpCentre-Signature: sha256=<hex>
```

The signature is `HMAC_SHA256(timestamp + "." + body, secret)`.

**PHP**

```php
$expected = 'sha256=' . hash_hmac('sha256',
    $_SERVER['HTTP_X_HELPCENTRE_TIMESTAMP'] . '.' . file_get_contents('php://input'), $secret);
$valid = hash_equals($expected, $_SERVER['HTTP_X_HELPCENTRE_SIGNATURE']);
```

**Node.js**

```js
const crypto = require('crypto');
const expected = 'sha256=' + crypto.createHmac('sha256', secret)
  .update(req.headers['x-helpcentre-timestamp'] + '.' + rawBody).digest('hex');
const valid = crypto.timingSafeEqual(Buffer.from(expected), Buffer.from(req.headers['x-helpcentre-signature']));
```

Reject requests whose timestamp is more than a few minutes old to prevent replays.

## Delivery and retries

- Webhooks are sent **after** the response has gone to the browser, so they never slow down ticket submission.
- Failed deliveries are retried after 1 min, 5 min, 30 min, 2 h and 6 h (by cron).
- The **delivery log** shows each request and response and has a **Retry** button.
- **Send test** sends a sample event.
- No webhooks fire during an osTicket import, and copied help desks have webhooks paused until you switch them on.

## Need more events?

Add-ons can listen to every event, including `ticket.transferred`, `ticket.priority`, `ticket.merged` and `ticket.deleted`. See [[Add-on Development]].
