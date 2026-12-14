# Item Rule System — Administrator Guide

For Item Rule Administrators: how rules work, how to set them up and how to keep the system healthy. Installing, and the checklist of what to set up after installing or upgrading, are in the [Installation Guide](installation-guide.md).

## How it works

1. An **Object Setting** says which object uses rules and which field starts them, for example the Stage of an Opportunity.
2. An **Item Rule** says: when that field changes to a value (the **Trigger Value**) and the record meets the **criteria**, create an **Item** with this name, assigned to this person, due on this date.
3. People work the Items from the record page or **My Items**. A rule can keep the record from moving on until its Items are done.

Items are created for whoever saves the record, even users without an Item Rule permission set. The same rule never creates the same Item twice for a record.

**Example.** An Object Setting for Opportunity uses the Stage field. A rule says: when the Stage changes to *Qualification* and the Amount is 10,000 or more, create *Confirm budget*, assigned to the Opportunity owner, due in 5 days, reviewed by the sales manager. A rep moves a 25,000 Opportunity to Qualification: the Item appears on the Opportunity and in the rep's **My Items**, and the rep gets a notification. When the rep finishes, they send it to **In Review**, and the manager completes it.

### Words used in this guide

| Word | Meaning |
|---|---|
| **Item** | One task of the checklist of a record, such as *Upload signed NDA*. |
| **Item Rule** | The instruction that creates an Item: on which object, at which value, for which records, for whom. |
| **Object Setting** | Turns rules on for an object (Opportunity, Case, a custom object…) and says which field starts them. |
| **Trigger Field / Trigger Value** | The field that marks the steps of a record (such as Stage) and the step at which a rule runs (such as *Qualification*). |
| **Criteria** | Conditions the record must meet for the rule to create the Item, such as *Amount ≥ 10,000*. |
| **Assignee** | Who works the Item: a user, or the members of a **queue** (a group of users in Salesforce). |
| **Reviewer** | Optional. Who approves the Item once the assignee sends it to In Review. |
| **Permission set** | What gives each person access to the Item Rule System. Assigned by an administrator in Setup. |
| **Flow / trigger** | Salesforce automation that runs when a record is saved. One of them tells the Item Rule System to check the rules (see the [Installation Guide](installation-guide.md)). |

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
- **Reviewer**: no review, the record owner, a user or a queue. With a reviewer, the assignee sends the Item to **In Review**, and only the reviewer completes it, declines it or sends it back (see [Working with Items](#working-with-items)).

### Due date

- **Due In Days**, counted from when the Item is created or from a date field of the record (for example 7 days before the Close Date). From a record field, the due date follows the field while the Item is open.
- **Business Days**: count only the days your business hours are open.

### Notifications

- **Send Email** and/or **Send Salesforce Notification** (the bell).
- **Notify When**: when the Item is assigned and the statuses it moves to.
- **Email Frequency**: one email per event, or a **Daily Digest** each morning.
- **Reminder Days Before Due Date**, then an overdue notice.
- **Escalate After Days Overdue**: tells the assignee's manager, a user or a queue, once.

Who is told: the assignee (or every active member of the assigned queue), the record owner if **Also Notify the Record Owner** is checked, and, when the Item is sent for review, the reviewer, except whoever sent it. Whoever made a change isn't told about their own change, and inactive users are never told.

### Rule actions

- **Clone**: copies the rule and its criteria, inactive.
- **Apply To Existing Records**: creates the missing Items for records already at the Trigger Value, in the background.
- A rule with Items can't be deleted: deactivate it instead.

## Working with Items

**Items without a reviewer:**

| From | Can move to |
|---|---|
| New | In Progress, In Review, Completed, Canceled, Declined |
| In Progress | In Review, Completed, Canceled, Declined |
| In Review | Completed, Canceled, Declined |
| Canceled | In Progress |
| Completed, Declined | Nothing: they are final |

**Items with a reviewer:**

| From | The assignee can move it to | Only the reviewer can move it to |
|---|---|---|
| New | In Progress, In Review, Canceled | |
| In Progress | In Review, Canceled | |
| In Review | Canceled | Completed, Declined, back to In Progress |
| Canceled | In Progress | |

Nobody approves their own work: whoever sends an Item to In Review (shown in **Sent To Review By**) can't complete, decline or send it back, even if they are the reviewer or a member of the reviewing queue. Another member of the queue decides, or an Item Rule Administrator changes the reviewer with **Change Assignment**.

Canceled and Declined need a reason. Files of closed Items can't be deleted.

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
| Daily Job | Schedule, Run Now, and a summary of the last 7 runs. Only one run goes at a time: while one is going, Run Now asks you to try again in a few minutes. |
| Logs | How long logs are kept and which levels are saved. |
| Due Dates | The business hours of business-day due dates. |
| Mass Actions | See above. |
| Health Check | Everything that could keep the system from working, with how to fix it. |

## Troubleshooting

| Symptom | Check |
|---|---|
| No Items are created | The Object Setting is Active and its Status is OK; the rule is Active and has criteria; the object has the Flow or the trigger; **Health Check** shows no criteria on fields that no longer exist; **Test Rule** shows the record matches. |
| Emails don't arrive | Health Check: deliverability, Org-Wide Email Address, verified domain, DKIM. Setup → **Email Log Files** shows what each receiver answered: Gmail and Outlook reject mail without DKIM (for example `550-5.7.30 ... DKIM authentication didn't pass`). Salesforce notifications (the bell) work regardless. |
| No reminders or digests | Health Check: the daily job is scheduled and its owner is active. Use **Run Now** to test. |
| A user can't change an Item | They must be its assignee, reviewer or an Item Rule Administrator, with the Contributor or Admin permission set. |
| A reviewer can't complete an Item In Review | They sent it for review themselves (**Sent To Review By**). Another reviewer decides, or change the reviewer with Change Assignment. |
| Overdue Items of a queue are never escalated | The rule escalates to the **Manager of the Assignee**, and a queue has no manager (the rule editor warns about it). Escalate to a user or a queue instead. |
| A very large Apex update fails with a CPU limit | One Apex `update` of more than about 2,000 records that enter a value with several rules can reach the 10-second CPU limit. Split it, or load with Data Loader, which saves 200 records at a time. |
| An error message with a reference | Open **Item Rule Logs** and search the reference: the log has the details. |
