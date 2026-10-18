# Agents, Roles and Permissions

**Agents** (staff) sign in to the agent panel at `/panel`. **Administrators** are agents with the admin flag: they have every permission, see every ticket and can open the admin area.

## Adding agents

**Admin → Agents → Add**:

- Name, username, email, phone
- **Primary department** and any **extra departments** they can access
- **Role** (what they can do)
- **Administrator** flag
- **On vacation** – not alerted and not auto-assigned
- **Active** – inactive agents can't sign in

Team membership is set on the team, under **Admin → Teams**. Admins can **reset an agent's 2FA** from the agent's page.

## What an agent can see

An agent can see a ticket when any of these is true:

- it's assigned to them;
- it's assigned to a team they belong to;
- it's in their primary department or one of their extra departments.

Administrators can see all tickets.

## Roles

A role is a named set of permissions, managed under **Admin → Roles**. Each agent has one role, which applies in every department they can access. (Different roles per department aren't supported yet.)

| Permission | Allows |
|---|---|
| `ticket.create` | Create tickets on behalf of users |
| `ticket.edit` | Edit ticket details |
| `ticket.assign` | Assign tickets |
| `ticket.transfer` | Transfer tickets between departments |
| `ticket.reply` | Post replies to users |
| `ticket.close` | Close / resolve tickets |
| `ticket.merge` | Merge tickets |
| `ticket.delete` | Delete tickets |
| `ticket.export` | Export tickets to CSV |
| `task.manage` | Create and manage tasks |
| `user.manage` | Create and edit users |
| `user.delete` | Delete users |
| `org.manage` | Create and edit organisations |
| `kb.manage` | Manage the knowledge base |
| `canned.manage` | Manage canned responses |
| `ban.manage` | Manage the ban list |

Add-ons can register extra permissions, which appear in the same list. A role that's still assigned to an agent can't be deleted.

## Teams

Teams (**Admin → Teams**) group agents across departments. A ticket assigned to a team is visible to every member. A team has a lead and can alert its members when a ticket is assigned to it.

## Agent profile

Each agent manages these under **Profile**:

- Name, phone and HTML **signature**
- Which signature to use by default when replying
- Password
- **Two-factor authentication** (TOTP app, QR code shown)

## Sign-in

See [Portals and Sign-In](Portals-and-Sign-In#agent-sign-in).

## Audit log

Agent actions such as ticket and settings changes are recorded in **Admin → Audit log**.
