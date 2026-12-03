# Item Rule System — User Guide

For people who work Items: what an Item is, where to find yours and how to complete it. No technical knowledge needed.

## What an Item is

An Item is a task that appears on a record when it reaches a step, for example *Upload signed NDA* when an Opportunity moves to Qualification. Each Item has a status, a due date, someone who works it and, sometimes, a reviewer who approves it. Some Items keep the record at its step until they're done.

Your Salesforce administrator decides which Items appear, for which records and for whom. You don't need to create them: they appear by themselves.

### Words you'll see

| Word | Meaning |
|---|---|
| **Assignee** | Who works the Item: you, someone else, or a **queue** (a group of people, any of whom can work it). |
| **Reviewer** | Who approves the Item when its work is done. Not every Item has one. |
| **Status** | Where the Item stands: New, In Progress, In Review, Completed, Canceled or Declined. |
| **Due Date** | When the Item should be done. It shows in orange when it's close and in red when it's late. |

## Where to find your Items

- **My Items** tab, in the Item Rule System app (find it in the App Launcher, the grid of dots at the top left):
  - **Assigned to Me**: Items you work.
  - **My Queues**: Items of the queues you belong to.
  - **To Review**: Items waiting for your review. Items you sent for review yourself aren't here: someone else reviews them.
  - **Overdue**: Items of the first two tabs that are past their due date.
- **The record page**: the **Items** component shows one tab per step, with the progress of each.
- **Notifications**: an email or a Salesforce notification (the bell at the top right) when an Item is assigned to you, changes status, is due soon or is overdue, depending on how your administrator set it up.

## Working an Item

1. Open the record, or the Item from My Items.
2. Change the **Status**:
   - **In Progress** when you start.
   - **In Review** when it needs a reviewer's approval.
   - **Completed** when it's done.
   - **Canceled** or **Declined** need a reason.
3. Write **Comments** and click **Save Comments**.
4. **Upload Files** if the Item needs a document. An Item that requires a document can't be sent for review or completed without one.

The Status only offers the steps you're allowed to take. Completed and Declined Items are final.

## Reviews

If an Item has a reviewer, you send it to **In Review** when your part is done. The reviewer then:

- completes it,
- declines it, or
- sends it back to **In Progress** with comments.

If you're the reviewer, the Item page tells you it's waiting for your review.

Nobody approves their own work: if you sent an Item for review, you can't complete, decline or send it back, even if you are also its reviewer or belong to the reviewing queue. The Item page tells you so. Someone else in the queue reviews it, or your administrator assigns another reviewer.

## When a record can't move on

If saving a record shows *"This record cannot leave … until these Items are completed, canceled or declined"*, complete the Items named in the message, or ask whoever works them. Some values, such as *Closed Lost*, are always allowed.

## Common questions

| Question | Answer |
|---|---|
| I can see an Item but not change it. | Only its assignee, its reviewer and Item Rule Administrators change it. The record owner can only view it. |
| I'm the reviewer but can't complete an Item. | You sent it for review yourself. Someone else must review it; ask your administrator if nobody else can. |
| An Item went back to In Progress by itself. | It needed a file and its last file was deleted. Upload a file and send it for review again. |
| An Item says the record no longer meets its rule. | The record changed after the Item was created. Cancel it if it's no longer needed. |
| I don't get emails. | Check your spam folder, and ask your administrator whether the rule sends emails or only Salesforce notifications. |
| I got an error with a reference number. | Send the reference to your Salesforce administrator: it points to the details. |
