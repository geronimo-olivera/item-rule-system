# Item Rule System — User Guide

For people who work Items: what an Item is, where to find yours, how to complete it and how reviews work. No technical knowledge needed.

**Contents:** [What an Item is](#what-an-item-is) · [An example](#an-example) · [Where to find your Items](#where-to-find-your-items) · [Working an Item](#working-an-item) · [Reviews](#reviews) · [Notifications you can get](#notifications-you-can-get) · [When a record can't move on](#when-a-record-cant-move-on) · [Common questions](#common-questions)

## What an Item is

An Item is a task that appears on a record when it reaches a step, for example *Upload signed NDA* when an Opportunity moves to Qualification. Each Item has a status, a due date, someone who works it and, sometimes, a reviewer who approves it. Some Items keep the record at its step until they're done.

Your Salesforce administrator decides which Items appear, for which records and for whom. You don't need to create them: they appear by themselves when the record is saved at that step.

### Words you'll see

| Word | Meaning |
|---|---|
| **Assignee** | Who works the Item: you, someone else, or a **queue** (a team; anyone in it can work the Item). |
| **Reviewer** | Who approves the Item when its work is done. Not every Item has one. |
| **Status** | Where the Item stands: New, In Progress, In Review, Completed, Canceled or Declined. |
| **Due Date** | When the Item should be done. It shows in orange when it's close and in red when it's late. |
| **Open / closed** | An Item is open while it's New, In Progress or In Review. Completed, Canceled and Declined Items are closed. |

## An example

Ana is a sales rep. Her company asks for a signed NDA, checked by the legal team, on every big deal.

1. Ana moves her Opportunity *Acme renewal* to **Qualification** and saves it.
2. The Item **Upload signed NDA** appears on the Opportunity, assigned to her, due in a week. Ana gets a notification, and the Item shows in her **My Items**.
3. She opens the Item and sets it to **In Progress**.
4. When the customer signs, she uploads the PDF in **Files** and sets the Item to **In Review**.
5. The legal team gets a notification. Marta, from legal, opens the Item from **My Items → To Review**, checks the PDF and sets it to **Completed**. If something were wrong, she would set it back to **In Progress** with a comment, or **Declined** with a reason.
6. Ana is told it's completed. Now she can move the Opportunity to the next stage. Before that, Salesforce would have stopped her with a message naming the Item.

If Ana doesn't finish by the due date, she gets a reminder the day before and an overdue notice the day after. A few days later, her manager is told too.

## Where to find your Items

- **My Items** tab, in the Item Rule System app (find the app in the App Launcher, the grid of dots at the top left):
  - **Assigned to Me**: Items you work.
  - **My Queues**: Items of the teams (queues) you belong to. Anyone in the team can work them.
  - **To Review**: Items waiting for your review. Items you sent for review yourself aren't here: someone else reviews them.
  - **Overdue**: Items of the first two tabs that are past their due date.

  The soonest due come first. Click an Item or its record to open it.
- **The record page**: the **Items** component (often in a tab called **Checklist Items**) shows one tab per step, with how many of its Items are done. Items added by an administrator by hand are marked **Added manually**.
- **Notifications**: an email or a Salesforce notification (the bell at the top right) when there's something for you. See [Notifications you can get](#notifications-you-can-get).

## Working an Item

You can work an Item from the record page or from the Item's own page.

1. Open the record, or the Item from My Items.
2. Change the **Status**:
   - **In Progress** when you start.
   - **In Review** when it needs a reviewer's approval.
   - **Completed** when it's done (if it has no reviewer).
   - **Canceled** if it's no longer needed, or **Declined** if it can't be done. Both ask for a reason.
3. Write **Comments** for whoever comes next, and save them.
4. **Upload Files** if the Item needs a document. An Item that requires a document can't be sent for review or completed without one, and its page tells you so.

The Status only offers the steps you're allowed to take. Completed and Declined Items are final; a Canceled Item can be reopened (back to In Progress).

On the Item page, click the pencil next to Status or Comments to change them, then **Save**. The page tells you, at the top, what to do next: upload a file, wait for the review, that it's overdue, and so on.

## Reviews

If an Item has a reviewer, you send it to **In Review** when your part is done. The reviewer then:

- completes it,
- declines it, with a reason, or
- sends it back to **In Progress**, usually with a comment saying what's missing.

If you're the reviewer, the Item is in **My Items → To Review**, and its page tells you it's waiting for your review. If the reviewer is a team, any member can decide, and the first one to do it closes the review.

Nobody approves their own work: if you sent an Item for review, you can't complete, decline or send it back, even if you are also its reviewer or belong to the reviewing team. The Item page tells you so. Someone else in the team reviews it, or your administrator assigns another reviewer.

## Notifications you can get

Which ones you get depends on how your administrator set up each Item. They can come by email, as a Salesforce notification (the bell), or both.

| Notification | When |
|---|---|
| *… was assigned to you* | A new Item is yours or your team's, or one was reassigned to you. |
| *… moved to In Review* | An Item you review is waiting for you. |
| *… moved to Completed / Declined / In Progress* | An Item you work changed status, for example after its review. |
| *… is due on …* | A reminder, a few days before the due date. |
| *… is overdue* | The day after the due date, if it's still open. |
| *Overdue: … was due on … and is still …* | You're the manager (or the person chosen) of someone whose Item is late. |
| *Updates on your Items* | A daily summary email, instead of one email per change, if your administrator chose it. |

You're never notified about a change you made yourself.

## When a record can't move on

If saving a record shows *"This record cannot leave … until these Items are completed, canceled or declined: …"*, an Item of the current step must be closed first. Complete the Items named in the message, or ask whoever works them. Some values, such as *Closed Lost*, are always allowed.

## Common questions

| Question | Answer |
|---|---|
| I can see an Item but not change it. | Only its assignee, its reviewer and Item Rule Administrators change it. The record owner can only view it. |
| I'm the reviewer but can't complete an Item. | You sent it for review yourself. Someone else must review it; ask your administrator if nobody else can. |
| I can't send an Item to In Review or complete it. | It needs a document: upload a file first. |
| An Item went back to In Progress by itself. | It needed a file and its last file was deleted. Upload a file and send it for review again. |
| An Item says the record no longer meets its rule. | The record changed after the Item was created. Ask your administrator whether it's still needed, or cancel it. |
| An Item disappeared from My Items. | It was closed, or reassigned to someone else. My Items only lists open Items. |
| The due date of an Item changed. | It follows a date of the record (such as the Close Date), or an administrator changed it. |
| I moved a record back to a step it was at before. | Its Items of that step are still there, as they were. No new copies are created. |
| Can I create or delete an Item? | No: Items come from your administrator's rules. Administrators can add one by hand with **New Item**. |
| I don't get emails. | Check your spam folder, and ask your administrator whether the Item sends emails or only Salesforce notifications. |
| I got an error with a reference number. | Send the reference to your Salesforce administrator: it points to the details. |
