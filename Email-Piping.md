# Email Piping

Piping hands each message to the help desk as soon as it arrives, with no polling. Use it when your mail server runs on the same machine (local pipe) or can make HTTPS requests (remote pipe).

You can still add the address under **Admin → Mailboxes** for outgoing mail and so mail from it is recognised as your own.

## Local pipe

The MTA runs `bin/pipe.php` and writes the raw message to its standard input.

Make it executable:

```bash
chmod +x bin/pipe.php
```

### cPanel

**Forwarders → Add Forwarder → Advanced options → Pipe to a Program**:

```
/home/USER/BAKKBONE-Help-Centre/bin/pipe.php
```

### Postfix / Exim aliases

`/etc/aliases`:

```
support: "|php /var/www/BAKKBONE-Help-Centre/bin/pipe.php"
```

Then run `newaliases`.

### Exit codes

The script exits with code **75** (`EX_TEMPFAIL`) on temporary errors, such as the database being unreachable, so the MTA keeps the message and retries later.

## Remote pipe

For a mail server on another machine.

1. Create an API key under **Admin → API keys** with **Can pipe email**. Optionally restrict it to the mail server's IP.
2. Have the mail server POST the raw message:

```bash
curl -sS -H "X-API-Key: bkhc_…" -H "Content-Type: message/rfc822" \
  --data-binary @- https://help.example.com/api/tickets.email
```

| Response | Meaning |
|---|---|
| `201` | A ticket was created, or a message was added to an existing ticket. |
| `200` | Accepted but not turned into a ticket (for example a bounce or a banned sender). The JSON `status` says why. |
| `400` | Empty body. |
| `401` / `403` | Bad key, missing permission, or IP not allowed. |
| `500` | Processing failed – resend the message. |

osTicket's address `/api/http.php/tickets.email` also works, so existing pipe scripts only need the domain changed.

## Which mailbox is it for?

The help desk works out which of your addresses the message was sent to from its recipients, so one pipe can serve several addresses. [[Ticket Filters]] can route on the recipient mailbox.
