# Item Rule System — Administrator Guide

For Item Rule Administrators: how rules work, how to set them up, examples of common setups, what happens in each situation, and how to keep the system healthy. Installing, and the checklist of what to set up after installing or upgrading, are in the [Installation Guide](installation-guide.md). The people who work Items have their own [User Guide](user-guide.md).

**Contents:** [How it works](#how-it-works) · [Who can do what](#who-can-do-what) · [Object Settings](#object-settings) · [Item Rules](#item-rules) · [Examples](#examples) · [Working with Items](#working-with-items) · [Notifications](#notifications) · [What happens when…](#what-happens-when) · [Item Rule Setup](#item-rule-setup) · [Troubleshooting](#troubleshooting)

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
| **Open / closed** | An Item is open while it is New, In Progress or In Review, and closed once it is Completed, Canceled or Declined. |
| **Permission set** | What gives each person access to the Item Rule System. Assigned by an administrator in Setup. |
| **Flow / trigger** | Salesforce automation that runs when a record is saved. One of them tells the Item Rule System to check the rules (see the [Installation Guide](installation-guide.md)). |

## Who can do what

Access comes only from the package's permission sets, assigned by hand. A System Administrator without one can't use the app either.

| Person | Permission set | Can |
|---|---|---|
| Sets up the system | **Item Rule Administrator** | Everything: rules, object settings, Item Rule Setup, any Item (status, due date, assignment), New Item, Mass Actions, Item Rule Logs. |
| Works or reviews Items | **Item Rule Contributor** | See every Item; change the status, comments and files of the Items they work or review (themselves or through a queue). |
| Only looks | **Item Rule Read Only** | See every Item and rule. Change nothing. |
| Moves records forward (anyone) | None needed | Save records: their Items are created anyway. If an Item blocks the stage, they can't move the record until it's done. |
| Owner of the record | Contributor or Read Only, to see the Items | See the record's Items. Change them only if they are also the assignee or reviewer. |

Rules, New Item, Change Assignment and Mass Actions only accept assignees and reviewers who have Item Rule Contributor or Administrator.

## Object Settings

Item Rule Setup → **Object Settings**.

| Field | What it does |
|---|---|
| Object | The object whose records get Items. It can't change later. |
| Trigger Field | A picklist or text field. Its values are the Trigger Values of the rules. |
| Item Lookup Field | Optional lookup on Item to this object, so its records can show an Items related list. |
| Evaluate On Insert | Also create Items when a record is created already at a Trigger Value. |
| Always Allowed Values | Values a record can always move to, even with Items that block it (for example *Closed Lost*), separated by `;`. |
| Exclusion Field | Optional checkbox of the object. No rule creates Items for the records that have it checked. See [Excluding records](#excluding-records). |
| Active | Turns all the rules of the object on or off. |

The **Status** column warns when a setting no longer matches the object, for example because its field was deleted.

### Excluding records

To keep some records without Items, for example an internal Account:

1. In Setup → Object Manager, create a **Checkbox** field on the object, with any name, for example *No Items*, and add it to the page layout.
2. In **Object Settings**, edit the object and choose that checkbox as its **Exclusion Field**. You do this once per object: it applies to all its rules, also those you create later.
3. Check it on the records to exclude, by hand, with a Flow or with a data load.

While it is checked, no rule creates Items for the record. The Items it already has at its current step stay, flagged **Criteria No Longer Met**, and stop blocking the stage; cancel them if nobody should work them, because their reminders continue. You can still add Items by hand with **New Item**, and those do block if you say so. When you clear the checkbox, the rules are checked again.

Anyone who can edit the checkbox can skip a blocked stage, so give edit access to it only to the people who may decide that.

Besides the setting, each object needs its Flow or trigger, and the **Item Rule Items** component on its record page: see step 4 of the [Installation Guide](installation-guide.md#4-set-up-your-first-object).

## Item Rules

**Item Rules → New** opens the rule editor. **Edit** on a rule opens the same editor.

### Rule

- **Item Rule Name**: for administrators. Users see the **Item Name**.
- **Object** and **Trigger Value**: when the rule runs. For a text trigger field, the value must match exactly, upper and lower case included: *Won* and *won* are different.
- **Active**: only active rules create Items.
- **Requires Document To Complete**: the Item needs at least one file before it can be sent for review or completed.
- **Blocks Stage Change**: while one of its Items is open, the record can't leave the Trigger Value.

Two rules of the same object and Trigger Value can't have the same Item Name, so a record never gets two Items with the same name at the same step. Several rules can share a Trigger Value: each creates its own Item.

### Criteria and logic

Each criterion compares a field of the record with a value. Operators depend on the field type:

| Field type | Operators |
|---|---|
| Text, email, phone, URL | equals, not equal to, contains, does not contain, starts with, is empty, is not empty |
| Picklist | equals, not equal to, is any of, is none of, is empty, is not empty |
| Multi-select picklist | includes, excludes, equals, is empty, is not empty |
| Checkbox | equals true or false |
| Number, currency, percent | equals, not equal to, greater than, greater or equal, less than, less or equal, is empty, is not empty |
| Date, date/time | the same as numbers (shown as before, on or before, after, on or after), with a date or a relative date such as *Today*, *This month*, *Last N days* or *Next N days* |
| Lookup, Id | equals or not equal to an Id, is empty, is not empty |

Text and picklist comparisons ignore upper and lower case.

By default every criterion must match. Check **Use Custom Conditions** to combine them with `AND`, `OR`, `NOT` and parentheses, using the criterion numbers:

| Custom Conditions | Means |
|---|---|
| `1 AND 2 AND 3` | All three (the default). |
| `1 OR 2` | Any of the two. |
| `1 AND (2 OR 3)` | The first, and also the second or the third. |
| `(1 OR 2) AND NOT 3` | The first or the second, but not the third. |

`AND` and `OR` can't be mixed without parentheses: write `(1 AND 2) OR 3`, not `1 AND 2 OR 3`. Every criterion must appear.

**Fields of a related record.** A criterion can also read a field of a related record, one level up. In the **Field** list, each lookup is followed by an option such as **Account fields ›**: choose it to list the Account's fields, then pick one, for example **Account › Industry**. **‹ Back to the fields of the object** returns to the record's own fields. Owner and lookups that can point to several objects (such as *Related To*) can't be opened: compare Owner by the Id of a user or a queue. The related record is read when the record reaches the Trigger Value; if the related record changes later, the rule isn't checked again.

If a field used by a criterion is later deleted, renamed or changes type (also a lookup that is renamed or points to another object), the criterion stops matching and the rule stops creating Items. The **Health Check** lists it under **Criteria fields**, and the rule shows the criterion in red: open the rule and choose another field.

Click **Test Rule** to see how many records at the Trigger Value match right now, with the first 10. Nothing is saved or created. It checks at most the 2,000 most recent records you can see.

### Assignment and review

- **Assign To**: the record owner (the Item follows the record if its owner changes), a user or a queue. Objects without an owner (such as the detail of a master-detail) can't use Record Owner.
- **Reviewer**: no review, the record owner, a user or a queue. With a reviewer, the assignee sends the Item to **In Review**, and only the reviewer completes it, declines it or sends it back (see [Working with Items](#working-with-items)).

A queue must have **Item** in its Supported Objects (Setup → Queues), and its members need Item Rule Contributor.

### Due date

- **Due In Days**, counted from when the Item is created or from a date field of the record. From a record field it can be negative: *-7 from the Close Date* means a week before it. From a record field, the due date follows the field while the Item is open.
- **Business Days**: count only the days your business hours are open (chosen in Item Rule Setup → Due Dates).
- Blank: the Item has no due date, so no reminders, overdue notices or escalations.

### Notifications

- **Send Email** and/or **Send Salesforce Notification** (the bell). Without either, nothing is sent.
- **Notify When**: when the Item is assigned, and the statuses it moves to.
- **Email Frequency**: one email per event, or a **Daily Digest**: one email per person a day, sent by the daily job.
- **Reminder Days Before Due Date** (0: on the day), then an overdue notice the day after the due date.
- **Escalate After Days Overdue** and **Escalate To**: tells the manager of the assigned user, a user or the members of a queue, once.
- **Also Notify the Record Owner**.

Who is told, and when, is in [Notifications](#notifications).

When a rule assigns its Items to a queue and escalates to the **Manager of the Assignee**, the editor warns you: a queue has no manager, so those Items are never escalated. Escalate to a user or a queue instead.

### Rule actions

- **Clone**: copies the rule and its criteria, inactive, named "Copy of …".
- **Apply To Existing Records**: creates the missing Items for records already at the Trigger Value, in the background. The rule must be active.
- A rule with Items can't be deleted: deactivate it instead. Its Items stay and keep working.

## Examples

Each example says what you want, what to set up, and what happens. They use Opportunity and Case, but any object works the same way once it has its Object Setting and its Flow or trigger.

### 1. A simple checklist when a deal is qualified

*When an Opportunity of 10,000 or more reaches Qualification, the owner must confirm the budget within 5 days.*

| Field | Value |
|---|---|
| Object / Trigger Value | Opportunity / Qualification |
| Item Name | Confirm budget |
| Criteria | Amount greater or equal 10,000 |
| Assign To | Record Owner |
| Due In Days | 5, from when the Item is created |
| Notifications | Send Salesforce Notification; Notify When: Assigned; Reminder 1 day before |

**What happens.** A rep moves a 25,000 Opportunity to Qualification. *Confirm budget* appears on the Opportunity, due in 5 days, and the rep gets a bell notification. A day before the due date they get a reminder; if it's still open the day after, an overdue notice. A 5,000 Opportunity gets nothing.

### 2. A document approved by legal, before the deal moves on

*Big deals need a signed NDA, checked by the legal team, before leaving Qualification. It must be done a week before the Close Date.*

| Field | Value |
|---|---|
| Object / Trigger Value | Opportunity / Qualification |
| Item Name | Upload signed NDA |
| Criteria | Amount greater or equal 50,000 |
| Requires Document To Complete | Checked |
| Blocks Stage Change | Checked |
| Assign To | Record Owner |
| Reviewer | Queue: *Legal* |
| Due In Days | -7, from the record field Close Date |
| Notifications | Email and Salesforce Notification; Notify When: Assigned, In Review, Completed, Declined; Reminder 2 days before; Escalate After 1 day to the Manager of the Assignee |

**What happens.**
1. The rep uploads the NDA in the Item's Files and moves it to **In Review**. Without a file, In Review isn't offered.
2. Everyone in the Legal queue gets a notification. One of them opens the Item and moves it to **Completed**, or **Declined** with a reason, or back to **In Progress** with a comment.
3. The rep is told the result.
4. Until the Item is closed, moving the Opportunity to another stage fails with a message naming the Item. *Closed Lost* still works if it's an Always Allowed Value of the setting.
5. If the Close Date moves, the due date moves with it. If the Item is still open a day after its due date, the rep's manager hears about it.

### 3. Support cases worked by a team

*When a high-priority Case is escalated, the Tier 2 team must call the customer within 1 business day, and the support manager hears about it if not.*

Object Setting: Case, Trigger Field **Status**.

| Field | Value |
|---|---|
| Object / Trigger Value | Case / Escalated |
| Item Name | Call the customer |
| Criteria | Priority equals High |
| Assign To | Queue: *Tier 2* |
| Due In Days | 1, Business Days |
| Notifications | Salesforce Notification; Notify When: Assigned; Escalate After 1 day to User: *the support manager* |

**What happens.** Everyone in Tier 2 sees the Item in **My Items → My Queues** and gets a notification. Any of them can work it. If it's still open a day after its due date, the support manager is told. Escalating to the **Manager of the Assignee** wouldn't work here: a queue has no manager.

### 4. A condition on a related record

*Opportunities of healthcare customers need a compliance check.*

| Field | Value |
|---|---|
| Object / Trigger Value | Opportunity / Proposal |
| Item Name | Compliance check |
| Criteria | **Account › Industry** equals Healthcare |
| Assign To | User: *the compliance officer* |

**What happens.** The rule reads the Industry of the Opportunity's Account when the Opportunity reaches Proposal. If the Account's Industry changes later, the rule isn't checked again for that Opportunity.

### 5. Combining conditions

*New-business deals over 20,000, or any deal of a German customer, need a pricing approval, unless they come from a partner.*

| # | Criterion |
|---|---|
| 1 | Type equals New Business |
| 2 | Amount greater than 20,000 |
| 3 | **Account › Billing Country** equals Germany |
| 4 | Lead Source equals Partner |

Custom Conditions: `((1 AND 2) OR 3) AND NOT 4`. Click **Test Rule** to check it against the Opportunities already at that stage.

### 6. Less email: a daily digest

*Low-urgency Items shouldn't send one email each.* Set **Email Frequency** to **Daily Digest**. Once a day, with the daily job, each person gets one email listing the Items assigned to them, the status changes and what is due or overdue. Salesforce notifications, if on, still arrive right away, and escalation emails are never held for the digest.

### 7. One-off tasks

*A deal needs something no rule covers.* On the record page, an Item Rule Administrator clicks **New Item** in the Items component: name, stage, assignee, reviewer, due date, whether it needs a document and whether it blocks the stage. It's marked **Added manually**. It has no rule, so only its first "assigned" notification is sent.

### 8. Records that were already at the stage

*You created rule 1 today, but 40 Opportunities were already at Qualification.* Rules only see records when they are saved. Open the rule and click **Apply To Existing Records**: it creates the missing Items for those 40, in the background, as if each had just been saved.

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
- **Change Assignment** (Item page): changes who works or reviews an Item. The Item is marked **Reassigned Manually**.
- **Mass Actions** (Item Rule Setup): finds open Items by assignee, rule, object, status, overdue or inactive assignee, and reassigns them, moves their due date or cancels them, up to 200 at a time. Items that can't change are listed with the reason; the rest are saved.

The **Items** tab has list views for administrators: **My Open Items**, **Overdue Items**, **Items To Review** (Items whose record no longer meets their rule) and **All**.

## Notifications

What each rule sends depends on its Notifications section. Who gets each one:

| Event | Who is told | When |
|---|---|---|
| Item assigned (created, or given a new assignee while open) | The assignee: the user, or every active member of the queue | Right away (with Daily Digest, the email goes in the next digest) |
| Status changes to one chosen in Notify When | The assignee | Right away (with Daily Digest, the email goes in the next digest) |
| Item sent to In Review | Also the reviewer: the user, or every active member of the queue, except whoever sent it | Right away |
| Any of the above, with **Also Notify the Record Owner** | Also the owner of the record | Same |
| Reminder, before the due date | The assignee | Daily job |
| Overdue notice, the day after the due date | The assignee | Daily job |
| Escalation, the chosen days after the due date | The manager of the assigned user, a user or the queue members; not the assignee | Daily job, by email right away even with Daily Digest |

Whoever made a change isn't told about their own change, and inactive users are never told. Each reminder, overdue notice and escalation goes out once per due date: changing the due date sends them again.

Reminders, overdue notices, escalations and digests need the **daily job** to be scheduled (Item Rule Setup → Daily Job). Emails are delivered only from an **Org-Wide Email Address** on a verified domain with DKIM (see the [Installation Guide](installation-guide.md#3-item-rule-setup)).

## What happens when…

| Situation | What happens |
|---|---|
| A record reaches a Trigger Value | Every active rule of that value is checked; each rule whose criteria match creates its Item. |
| A record is created already at a Trigger Value | Items only if the Object Setting has **Evaluate On Insert**. |
| Records were already at the value before the rule existed | Nothing, until they are saved at that value again. Use **Apply To Existing Records**. |
| The record leaves the value and comes back | No second Item. The existing one stays as it is. |
| The record moves on while its Items are open | Allowed, unless an open Item **Blocks Stage Change**. Then it fails with a message naming the Items, except to an Always Allowed Value. |
| The record no longer meets the criteria (a field changed) | The Item is flagged **Criteria No Longer Met** and never deleted. It stops blocking the stage. The flag clears if the record matches again. Review them in the **Items To Review** list view. |
| The record is excluded (its Exclusion Field is checked) | No rule creates Items for it. Its Items from rules at that step are flagged **Criteria No Longer Met** and no longer block the stage. Clearing the checkbox applies the rules again. |
| The record changes owner | Its Items get the new owner, and open Items assigned to the record owner move to the new owner. Items assigned to a user or a queue keep their assignee. |
| One of its Items can't be created or updated, for example because a validation rule of your org rejects it | The record and its other Items are saved. That Item stays as it was, or isn't created, and **Item Rule Logs** says why. Fix the cause and save the record again. |
| The record's date used by the due date changes | Open Items of that rule get the new due date, and their reminders are sent again. |
| The record is deleted | Its Items stay, with the record's name; the lookup to it, if any, is cleared. Delete them from the Items tab if you don't need them. |
| The record is owned by a queue | Items assigned to the record owner go to that queue, if it supports Item. |
| The rule's assignee is inactive, or its queue no longer supports Item | New Items go to the record owner. |
| An assignee leaves the company | Their open Items stay with them. The Health Check lists them, and **Mass Actions** (filter: inactive assignee) reassigns them. |
| The assignee is also the reviewer and sends the Item for review | Someone else in the reviewing queue decides, or an administrator changes the reviewer. |
| The last file of an In Review Item that needs one is deleted | The Item goes back to In Progress, and says why. |
| A field used by a criterion is deleted or renamed | The criterion never matches, so the rule stops creating Items. Health Check, the rule page and the rule editor show it. Existing Items stay. |
| A rule is deactivated | It creates no new Items. Its Items stay and keep their reminders. |
| You change a rule | New Items follow the change. Items already created keep their name, assignee, reviewer, due date and document and blocking settings; their notifications, reminders and escalations follow the rule as it is now. |
| The Object Setting is deactivated | No rule of that object runs, and its Items no longer block. Existing Items stay. |
| Data is loaded or migrated | Each record is checked as it's saved, 200 at a time with Data Loader. To load Items or rules as they are, use a user with **Item Rule Bypass Validation** for the load only, and pause notifications (Emails and Notifications → Send Notifications off). |
| Notifications are paused | Nothing is sent. Items are still created and worked. Reminders still due go out at the first daily job after they're back, and the first daily digest covers the paused days, up to the last 7. The other notifications of those days aren't sent. |
| A user without an Item Rule permission set | Can save records (their Items are created), but can't see or change Items, even as the record owner. |

## Item Rule Setup

| Section | What it holds |
|---|---|
| Object Settings | The objects that use rules. |
| Defaults | What new rules and new manual Items start with. Existing rules don't change. |
| Items | Deleting closed Items after some days (off by default; an Item whose record is still at its value is kept), hiding Canceled and Declined Items on the record page, and the "due soon" mark. |
| Emails and Notifications | Sender address, email template, pausing all notifications or only emails. |
| Daily Job | Schedule, Run Now, the result of the last run and a summary of the last 7. Only one run goes at a time: while one is going, and for a few seconds after it ends, Run Now asks you to try again in a few minutes. |
| Logs | How long logs are kept (30 days by default) and which levels are saved. |
| Due Dates | The business hours of business-day due dates. |
| Mass Actions | See [Working with Items](#working-with-items). |
| Health Check | Everything that could keep the system from working, with how to fix it. Open it after any change to your setup. |

## Troubleshooting

| Symptom | Check |
|---|---|
| Users in Spanish see values such as the Status (New, Completed…) in English | In Setup → **Translation Language Settings**, Translation Workbench is on and Spanish is **Active** (see the [Installation Guide](installation-guide.md#before-you-install)). |
| No Items are created | The Object Setting is Active and its Status is OK; the rule is Active and has criteria; the Trigger Value matches exactly (case included, for a text field); the object has the Flow or the trigger; **Health Check** shows no criteria on fields that no longer exist; **Test Rule** shows the record matches; the record doesn't have the object's Exclusion Field checked. Records that were already at the value need **Apply To Existing Records**. |
| The record is checked twice, or saves are slow | The object has both the Flow and a trigger that call the Item Rule System. Keep only one. |
| A record can't move to another stage | An open Item blocks it: the message names it. Close the Item, or add the stage to the Always Allowed Values of the setting. |
| Emails don't arrive | Health Check: deliverability, Org-Wide Email Address, verified domain, DKIM. The sender must be verified too, or its emails are lost without any error (see the [Installation Guide](installation-guide.md#3-item-rule-setup)). Setup → **Email Log Files** shows what happened: an email that isn't listed never left Salesforce, usually because of an unverified sender. For the others it shows what each receiver answered: Gmail and Outlook reject mail without DKIM (for example `550-5.7.30 ... DKIM authentication didn't pass`). Salesforce notifications (the bell) work regardless. |
| No reminders or digests | Health Check: the daily job is scheduled and its owner is active; the rule has a due date and Reminder Days. Use **Run Now** to test. |
| A user can't change an Item | They must be its assignee, reviewer or an Item Rule Administrator, with the Contributor or Admin permission set. |
| A user isn't accepted as assignee or reviewer | They need Item Rule Contributor or Administrator. A queue needs Item in its Supported Objects. |
| A reviewer can't complete an Item In Review | They sent it for review themselves (**Sent To Review By**). Another reviewer decides, or change the reviewer with Change Assignment. |
| Overdue Items of a queue are never escalated | The rule escalates to the **Manager of the Assignee**, and a queue has no manager (the rule editor warns about it). Escalate to a user or a queue instead. |
| Overdue Items of a user are never escalated | The user has no manager in their user record, or the manager is inactive. |
| A very large Apex update fails with a CPU limit | One Apex `update` of more than about 2,000 records that enter a value with several rules can reach the 10-second CPU limit. Split it, or load with Data Loader, which saves 200 records at a time. |
| An Item didn't get the record's new owner or due date, or its **Criteria No Longer Met** is out of date | Open **Item Rule Logs**: the log of that Item says why it couldn't be saved. Fix the cause and save the record again. |
| An error message with a reference | Open **Item Rule Logs** and search the reference: the log has the details. |
