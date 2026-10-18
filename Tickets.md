# Tickets

## Where tickets come from

| Source | How |
|---|---|
| Email | Fetched from a mailbox or piped in – [[Email Setup]] |
| Web | The end-user portal at `/open` – [[Portals and Sign-In]] |
| API | `POST /api/tickets.json` – [[REST API]] |
| Phone, walk-in, other | An agent opens it at **Tickets → New** on the user's behalf |

**Ticket numbers** are random by default. Set a format under **Admin → Settings → Tickets → Ticket number format**: each `#` becomes a random digit, so `BB-######` gives numbers like `BB-482915`.

## The thread

A ticket is a threaded conversation with three entry types:

- **Messages** from the end user or collaborators
- **Replies** from agents, emailed to the user
- **Internal notes**, visible only to agents

The full event history – assigned, transferred, status changed, priority changed, merged, edited, collaborators changed – appears inline in the thread.

## Organising tickets

| Concept | Where to manage | Notes |
|---|---|---|
| **Departments** | Admin → Departments | Each has a manager, default SLA, outgoing mailbox, signature, and switches for auto-responses and member alerts. A department that still has tickets can't be deleted. |
| **Help topics** | Admin → Help topics | What the user picks in the portal. Each sets a department, priority, SLA, auto-assignment (agent or team), initial status and can disable the auto-response. |
| **Priorities** | Admin → Priorities | Name, colour, urgency (higher = more urgent) and whether users can see it. |
| **Statuses** | Admin → Statuses | Each is in the *open* or *closed* state and can have a different name shown to users. |
| **SLA plans** | Admin → SLA plans | A grace period in hours, with an option to disable overdue alerts. |
| **Teams** | Admin → Teams | Groups of agents with a lead; tickets can be assigned to a team. |

Which status means "resolved" (user close and auto-close) and which the **Close** button uses are set under **Admin → Settings → Tickets**.

## Assignment

- Assign to an **agent** or a **team**, or leave unassigned.
- Agents can **claim** a ticket. With **Assign unassigned tickets to the agent who replies** on, replying claims it automatically.
- **Transfer** moves a ticket to another department, with an optional comment.
- Help topics and [[Ticket Filters]] can assign automatically.

An agent can see a ticket if it's assigned to them, to one of their teams, or is in one of their departments (primary or extra). Admins see everything. See [[Agents, Roles and Permissions]].

## SLA and overdue tickets

Open, **unanswered** tickets past their SLA plan's grace period are flagged **overdue** by cron, and overdue alerts are sent (unless the plan disables them). The clock restarts when the customer replies. SLA time runs around the clock – business hours and holidays aren't supported yet.

The SLA comes from the help topic, else the department, else **Admin → Settings → Tickets → Default SLA plan**. A ticket's due date can also be edited directly.

## Collaborators (CC)

- CC'd addresses on incoming email are added automatically (setting: **Add CC'd addresses as collaborators**).
- Collaborators receive replies and can reply by email.
- Each can be paused or removed on the ticket.
- **Collaborators can see the ticket in the portal** is a setting.

## Merging

Merge from the ticket view or as a bulk action. Threads, attachments and collaborators move to the parent ticket; the merged tickets get the **Close** status and point to the parent, and later email replies to them land on the parent.

## Collision avoidance

Opening a ticket takes a **lock** for **Ticket lock duration** minutes (0 turns locking off). Other agents see a warning that someone else is working on it.

## Queues and search

The ticket list has these queues: **Open**, **My tickets**, **Unassigned**, **Overdue**, **Answered**, **Closed** and **All**.

**Advanced search** filters by any field and searches message text. Searches can be **saved** and appear alongside the queues.

## Bulk actions

Select tickets in a list to **assign**, **change status**, **transfer**, **change priority**, **merge** or **delete**.

## Other tools

- **Ban sender** – adds the user's address to the ban list and closes the ticket.
- **CSV export** of the current list (needs the *Export tickets* permission).
- **Print view** – use your browser's *Save as PDF* for a PDF.
- **Tasks** – internal to-dos with an assignee and due date, optionally linked to a ticket. Listed under **Tasks** and on the dashboard.
- **Edit** – change subject, user, priority, help topic, SLA, due date and custom fields.

## Behaviour switches

Under **Admin → Settings → Tickets**:

- **Reopen closed tickets when the user replies**
- **Auto-resolve answered tickets after N days** without a user reply
- **Allow users to resolve their own tickets**
- **Maximum open tickets per user**

See [[Admin Settings Reference]] for every option.

## The dashboard

`/panel` shows ticket counts, a 14-day trend, open tickets by department, and the signed-in agent's own tickets and tasks. Add-ons can add cards to it.
