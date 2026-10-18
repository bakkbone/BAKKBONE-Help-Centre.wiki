# Ticket Filters

Filters run when a **new ticket** is created and can reject it or change how it's routed. Manage them under **Admin → Filters**.

## How a filter works

Each filter has:

- **Rules** – one or more conditions.
- **Match** – *all* rules must match, or *any* rule.
- **Sources** – optionally limit the filter to email, web, API or phone tickets.
- **Actions** – what happens when it matches.
- **Order** and **Stop on match** – filters run in order; with *stop on match*, later filters are skipped once this one matches.
- **Active** – switch it off without deleting it.

## Rule fields

| Field | Matches against |
|---|---|
| Sender email | The full address |
| Sender name | The display name |
| Sender domain | The part after `@` |
| Subject | The subject line |
| Message body | The message text |
| Recipient mailbox (To) | Which of your addresses it was sent to |
| CC addresses | CC'd addresses |
| Source | `email`, `web`, `api` or `phone` |
| Help topic name | The topic chosen in the portal or API |

## Operators

`contains`, `does not contain`, `equals`, `does not equal`, `starts with`, `ends with`, `matches regex`, `does not match regex`.

## Actions

| Action | Effect |
|---|---|
| Reject ticket | Silently discard it. Later filters don't run. |
| Set department | |
| Set help topic | |
| Set priority | |
| Set SLA plan | |
| Set status | |
| Assign to agent | |
| Assign to team | |
| Disable auto-response | No auto-response is sent to the user. |

When several filters set the same thing, the last matching one wins. Filters override the help topic's routing, and add-ons using the `ticket.before_create` filter override both (see [[Add-on Development]]).

## Examples

**Route website enquiries to Sales**
- Rule: Recipient mailbox (To) *equals* `sales@example.com`
- Action: Set department → Sales

**Escalate a VIP client's domain**
- Rule: Sender domain *equals* `bigclient.com.au`
- Actions: Set priority → High; Assign to team → Account managers

**Drop obvious spam**
- Rule: Subject *matches regex* `/(viagra|crypto giveaway)/i`
- Action: Reject ticket

To block a sender entirely, the **ban list** (Admin → Ban list, or **Ban sender** on a ticket) is simpler than a filter.

## Imported filters

Filters imported from osTicket arrive **switched off** so you can review them. Anything that couldn't be copied is listed in each filter's notes. See [[Migrating from osTicket]].
