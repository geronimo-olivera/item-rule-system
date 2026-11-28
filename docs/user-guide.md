# Item Rule System — User Guide

For people who work Items: what an Item is, where to find yours and how to complete it.

## What an Item is

An Item is a task that appears on a record when it reaches a step, for example *Upload signed NDA* when an Opportunity moves to Qualification. Each Item has a status, a due date, someone who works it and, sometimes, a reviewer. Some Items keep the record at its step until they're done.

## Where to find your Items

- **My Items** tab, in the Item Rule System app:
  - **Assigned to Me**: Items you work.
  - **My Queues**: Items of the queues you belong to.
  - **To Review**: Items waiting for your review.
  - **Overdue**: everything past its due date.
- **The record page**: the **Items** component shows one tab per step, with the progress of each.
- **Notifications**: an email or a Salesforce notification (the bell) when an Item is assigned to you, changes status, is due soon or is overdue, depending on how the rule is set up.

## Working an Item

1. Open the record, or the Item from My Items.
2. Change the **Status**:
   - **In Progress** when you start.
   - **In Review** when it needs a reviewer's approval.
   - **Completed** when it's done.
   - **Canceled** or **Declined** need a reason.
3. Write **Comments** and click **Save Comments**.
4. **Upload Files** if the Item needs a document. An Item that requires a document can't be sent for review or completed without one.

The status only offers the steps you're allowed to take. Completed and Declined Items are final.

## Reviews

If an Item has a reviewer, you send it to **In Review** when your part is done. The reviewer then:

- completes it,
- declines it, or
- sends it back to **In Progress** with comments.

If you're the reviewer, the Item page tells you it's waiting for your review.

## When a record can't move on

If saving a record shows *"This record cannot leave … until these Items are completed, canceled or declined"*, complete the Items named in the message, or ask whoever works them. Some values, such as *Closed Lost*, are always allowed.

## Common questions

| Question | Answer |
|---|---|
| I can see an Item but not change it. | Only its assignee, its reviewer and Item Rule Administrators change it. The record owner can only view it. |
| An Item went back to In Progress by itself. | It needed a file and its last file was deleted. Upload a file and send it for review again. |
| An Item says the record no longer meets its rule. | The record changed after the Item was created. Cancel it if it's no longer needed. |
| I got an error with a reference number. | Send the reference to your Salesforce administrator: it points to the details. |
