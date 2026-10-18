# Custom Fields

Add your own fields to tickets under **Admin → Custom fields**.

## Field settings

| Setting | Meaning |
|---|---|
| Label | What people see. |
| Variable name | Lower-case letters, numbers and underscores. Used in merge tags as `%{ticket.field.NAME}` and as the key in API requests. Generated from the label if left blank. |
| Type | See below. |
| Choices | One per line, for drop-down and radio fields. |
| Help text | Shown under the field. |
| Required | Must be filled in on the portal and agent forms. |
| Shown to end users | Appears on the portal form and in the portal ticket view. Turn off for agent-only fields. |
| Only for these help topics | Limit the field to some topics. None selected means all topics. |
| Sort order, Active | |

## Types

| Type | Notes |
|---|---|
| Short text | |
| Long text | |
| Drop-down | Uses *Choices* |
| Choice (radio) | Uses *Choices* |
| Checkbox | |
| Date | |
| Number | |
| Email | Validated |
| Phone | |
| Website URL | Validated |

## Using field values

- **Merge tags:** `%{ticket.field.florist_website}` in [[email templates|Email Templates and Merge Tags]], canned responses and [[Webhooks]].
- **API:** send the field by its variable name in the JSON body:
  ```json
  { "email": "jane@example.com", "subject": "…", "message": "…", "florist_website": "https://jane.example" }
  ```
  Required fields aren't enforced through the API (like osTicket), so existing website forms keep working when you add a field.
- **Editing:** agents can change values on the ticket's **Edit** page.
- **Add-ons:** values are in the ticket context passed to hooks.
