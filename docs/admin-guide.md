# Item Rule System — Administrator Guide

For Item Rule Administrators: how rules work, how to set them up and how to keep the system healthy. Installing is covered in the [Installation Guide](installation-guide.md).

## How it works

1. An **Object Setting** says which object uses rules and which field starts them, for example the Stage of an Opportunity.
2. An **Item Rule** says: when that field changes to a value (the **Trigger Value**) and the record meets the **criteria**, create an **Item** with this name, assigned to this person, due on this date.
3. People work the Items from the record page or **My Items**. A rule can keep the record from moving on until its Items are done.

Items are created for whoever saves the record, even users without an Item Rule permission set. The same rule never creates the same Item twice for a record.

## Object Settings

Item Rule Setup → **Object Settings**.

| Field | What it does |
|---|---|
| Object | The object whose records get Items. It can't change later. |
| Trigger Field | A picklist or text field. Its values are the Trigger Values of the rules. |
| Item Lookup Field | Optional lookup on Item to this object, so its records can show an Items related list. |
| Evaluate On Insert | Also create Items when a record is created already at a Trigger Value. |
| Always Allowed Values | Values a record can always move to, even with Items that block it (for example *Closed Lost*). |
| Active | Turns all the rules of the object on or off. |

The **Status** column warns when a setting no longer matches the object, for example because its field was deleted.

## Item Rules

**Item Rules → New** opens the rule editor.

### Rule

- **Item Rule Name**: for administrators. Users see the **Item Name**.
- **Object** and **Trigger Value**: when the rule runs.
- **Requires Document To Complete**: the Item needs at least one file before it can be sent for review or completed.
- **Blocks Stage Change**: while one of its Items is open, the record can't leave the Trigger Value.

### Criteria and logic

Each criterion compares a field of the record with a value. Operators depend on the field type: equals, contains, greater than, is empty, relative dates such as *This month* or *Last N days*, and more. By default every criterion must match; check **Use Custom Conditions** to combine them, for example `1 AND (2 OR 3)`.

A criterion can also read a field of a related record, one level up. In the **Field** list, each lookup is followed by an option such as **Account fields ›**: choose it to list the Account's fields, then pick one, for example **Account › Industry**. **‹ Back to the fields of the object** returns to the record's own fields. Owner and lookups that can point to several objects (such as *Related To*) can't be opened: compare Owner by the Id of a user or a queue. The related record is read when the record reaches the Trigger Value; if the related record changes later, the rule isn't checked again.

If a field used by a criterion is later deleted, renamed or changes type (also a lookup that is renamed or points to another object), the criterion stops matching and the rule stops creating Items. The **Health Check** lists it under **Criteria fields**, and the rule shows the criterion in red: open the rule and choose another field.

Click **Test Rule** to see how many records at the Trigger Value match right now. Nothing is saved or created.

### Assignment and review

- **Assign To**: the record owner (the Item follows the record if its owner changes), a user or a queue.
- **Reviewer**: no review, the record owner, a user or a queue. With a reviewer, the assignee sends the Item to **In Review**, and only the reviewer completes it, declines it or sends it back.

### Due date

- **Due In Days**, counted from when the Item is created or from a date field of the record (for example 7 days before the Close Date). From a record field, the due date follows the field while the Item is open.
- **Business Days**: count only the days your business hours are open.

### Notifications

- **Send Email** and/or **Send Salesforce Notification** (the bell).
- **Notify When**: when the Item is assigned and the statuses it moves to.
- **Email Frequency**: one email per event, or a **Daily Digest** each morning.
- **Reminder Days Before Due Date**, then an overdue notice.
- **Escalate After Days Overdue**: tells the assignee's manager, a user or a queue, once.

### Rule actions

- **Clone**: copies the rule and its criteria, inactive.
- **Apply To Existing Records**: creates the missing Items for records already at the Trigger Value, in the background.
- A rule with Items can't be deleted: deactivate it instead.

## Working with Items

| From | Can move to |
|---|---|
| New | In Progress, In Review, Completed, Canceled, Declined |
| In Progress | In Review, Completed, Canceled, Declined |
| In Review | Completed, Canceled, Declined |
| Canceled | In Progress |
| Completed, Declined | Final |

With a reviewer, only the reviewer moves an Item out of In Review. Canceled and Declined need a reason. Files of closed Items can't be deleted.

Only the assignee, the reviewer and Item Rule Administrators change an Item, from any screen or tool. The record owner can see it.

- **New Item** (record page): adds an Item by hand, with its own assignee, reviewer and due date.
- **Change Assignment** (Item page): changes who works or reviews an Item.
- **Mass Actions** (Item Rule Setup): finds open Items by assignee, rule, object, status, overdue or inactive assignee, and reassigns them, moves their due date or cancels them, up to 200 at a time.

## Item Rule Setup

| Section | What it holds |
|---|---|
| Object Settings | The objects that use rules. |
| Defaults | What new rules and new manual Items start with. |
| Items | Deleting closed Items after some days (off by default), hiding Canceled and Declined Items, the "due soon" mark. |
| Emails and Notifications | Sender address, email template, pausing all notifications or only emails. |
| Daily Job | Schedule, Run Now, and a summary of the last 7 runs. |
| Logs | How long logs are kept and which levels are saved. |
| Due Dates | The business hours of business-day due dates. |
| Mass Actions | See above. |
| Health Check | Everything that could keep the system from working, with how to fix it. |

## Troubleshooting

| Symptom | Check |
|---|---|
| No Items are created | The Object Setting is Active and its Status is OK; the rule is Active and has criteria; the object has the Flow or the trigger; **Health Check** shows no criteria on fields that no longer exist; **Test Rule** shows the record matches. |
| Emails don't arrive | Health Check: deliverability, Org-Wide Email Address, verified domain, DKIM. Salesforce notifications (the bell) work regardless. |
| No reminders or digests | Health Check: the daily job is scheduled and its owner is active. Use **Run Now** to test. |
| A user can't change an Item | They must be its assignee, reviewer or an Item Rule Administrator, with the Contributor or Admin permission set. |
| An error message with a reference | Open **Item Rule Logs** and search the reference: the log has the details. |
