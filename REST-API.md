# REST API

The API creates tickets and accepts piped email. Its ticket format is compatible with osTicket's `tickets.json`, so existing website forms usually only need the new URL and key.

## API keys

Create keys under **Admin → API keys**. Each key has:

- **Can create tickets** and/or **Can pipe email**
- An optional list of allowed IPs or CIDR ranges (space separated), e.g. `203.0.113.10 10.0.0.0/8`
- Active / inactive toggle

The key (`bkhc_…`) is shown once. Only its SHA-256 hash is stored.

Send it in either header:

```
X-API-Key: bkhc_…
Authorization: Bearer bkhc_…
```

## Endpoints

| Method | Path | Permission | Purpose |
|---|---|---|---|
| POST | `/api/tickets.json` (or `/api/tickets`) | Can create tickets | Create a ticket |
| POST | `/api/tickets.email` | Can pipe email | Submit a raw RFC 822 email ([[Email Piping]]) |
| GET/POST | `/api/cron?key=…` | `cron_key` | Run scheduled tasks ([[Cron and Scheduled Tasks]]) |
| POST | `/api/http.php/tickets.json` | Can create tickets | osTicket-compatible alias |
| POST | `/api/http.php/tickets.email` | Can pipe email | osTicket-compatible alias |

Add-ons can add endpoints under `/api/addons/{slug}/…`.

## Create a ticket

```bash
curl -X POST https://help.example.com/api/tickets.json \
  -H "X-API-Key: bkhc_…" -H "Content-Type: application/json" \
  -d '{
        "name": "Jane Citizen", "email": "jane@example.com", "phone": "0400 000 000",
        "subject": "Website change", "message": "data:text/html,<p>Please update…</p>",
        "topicId": 3, "priority": "High", "florist_website": "https://jane.example",
        "attachments": [ {"logo.png": "data:image/png;base64,iVBORw0KGgo…"} ],
        "autorespond": true, "alert": true
      }'
```

Form-encoded bodies (`application/x-www-form-urlencoded` or `multipart/form-data`) are accepted too.

### Fields

| Field | Required | Notes |
|---|---|---|
| `email` | ✔ | Valid email address. The user is created if new. |
| `subject` | ✔ | |
| `message` | ✔ | Plain text, HTML, or a data URI: `data:text/html,…`, `data:text/plain;base64,…` |
| `name` | | |
| `phone` | | |
| `topicId` / `topic_id` | | Help topic ID |
| `deptId` / `dept_id` | | Department ID |
| `priority` / `priorityId` | | Priority ID or name (`"High"`) |
| `source` | | Defaults to `api` |
| `ip` | | The end user's IP, if you're relaying a form |
| `autorespond` | | Default `true`. Send the auto-response. |
| `alert` | | Default `true`. Alert agents. |
| `attachments` | | See below |
| *custom field name* | | Any [[custom field|Custom Fields]] by its variable name |

Required custom fields aren't enforced through the API, so existing forms keep working when you add a field. Routing still goes through help topics, [[Ticket Filters]] and add-ons, any of which can reject the ticket.

### Attachments

Either form:

```json
"attachments": [
  { "report.pdf": "data:application/pdf;base64,JVBERi0x…" },
  { "name": "photo.jpg", "type": "image/jpeg", "data": "/9j/4AAQ…", "encoding": "base64" }
]
```

Attachments must fit the size limit and allowed extensions in **Admin → Settings → Attachments**.

### Responses

| Status | Body |
|---|---|
| `201` | `{"id": 12, "number": "482915", "url": "https://help.example.com/tickets/482915"}` |
| `201` with `Accept: text/plain` (or `?format=text`) | `482915` – just the number, like osTicket |
| `400` | `{"error": "Validation failed", "details": ["subject is required", …]}` |
| `401` | Missing or invalid key, or the key lacks the permission |
| `403` | The key isn't allowed from this IP |
| `422` | The ticket was rejected, for example by a filter, the ban list or an add-on |

## Examples

**PHP**

```php
$ch = curl_init('https://help.example.com/api/tickets.json');
curl_setopt_array($ch, [
    CURLOPT_POST => true,
    CURLOPT_RETURNTRANSFER => true,
    CURLOPT_HTTPHEADER => ['X-API-Key: ' . $key, 'Content-Type: application/json'],
    CURLOPT_POSTFIELDS => json_encode([
        'name' => $name, 'email' => $email, 'subject' => $subject, 'message' => $message,
    ]),
]);
$result = json_decode(curl_exec($ch), true);
```

**JavaScript (server-side)**

```js
const res = await fetch('https://help.example.com/api/tickets.json', {
  method: 'POST',
  headers: { 'X-API-Key': process.env.HELPCENTRE_KEY, 'Content-Type': 'application/json' },
  body: JSON.stringify({ name, email, subject, message }),
});
const { number } = await res.json();
```

Never put an API key in browser JavaScript – post the form to your own server and call the API from there.
