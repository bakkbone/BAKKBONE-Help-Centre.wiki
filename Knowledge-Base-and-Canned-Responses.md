# Knowledge Base and Canned Responses

## Knowledge base

Agents with the **Manage the knowledge base** permission manage it under **Knowledge base** in the agent panel (`/panel/kb`).

- **Categories** group articles.
- **Articles** are HTML pages within a category.
- The portal shows the knowledge base at `/kb`, with search on the home page.
- Agents can search articles from the panel.

Hide the portal knowledge base under **Admin → Settings → Portal pages → Show the knowledge base in the portal**.

Articles are imported from osTicket's FAQ ([[Migrating from osTicket]]) and brought across by the catch-up import between help desks ([[Copying a Help Desk]]).

## Canned responses

Pre-written replies that agents insert into a reply. Manage them under **Canned responses** (`/panel/canned`, needs **Manage canned responses**).

- Available to **all departments** or to **one department**.
- Can contain **merge tags**, filled in for the ticket when inserted.

```html
<p>Hi %{user.first_name},</p>
<p>Thanks for getting in touch about ticket #%{ticket.number}. …</p>
```

See [[Email Templates and Merge Tags]] for the full list of tags.
