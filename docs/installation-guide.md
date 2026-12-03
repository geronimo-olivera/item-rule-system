# Item Rule System — Installation Guide

For the Salesforce administrator who installs the package. It takes about 30 minutes.

In short, you will:

1. install the package in your org;
2. give people access with permission sets;
3. choose the sender address of the emails and schedule the daily reminders;
4. tell the package which object to follow (for example Opportunity and its Stage);
5. create a first rule and try it.

## Before you install

- **Editions:** Enterprise, Unlimited, Performance and Developer Edition. Lightning Experience is required.
- **Who installs:** a System Administrator. After installing, assign yourself the **Item Rule Administrator** permission set (step 2): without it you can't open the Item Rule Setup or change rules, even as System Administrator.
- **Language:** the package is in English and Spanish. To use Spanish, users set their language to Español; if your org translates its own metadata, keep **Translation Workbench** on (Setup → Translation Language Settings).

## 1. Install the package

1. Open the installation link you received.
2. Choose **Install for Admins Only**. Access is given later with permission sets, not profiles: even a System Administrator can't use the Item Rule System until you assign them one.
3. Approve the package and wait for the confirmation email.

## 2. Give access

Assign one permission set per user (Setup → Users → the user → Permission Set Assignments):

| Permission set | For |
|---|---|
| **Item Rule Administrator** | People who set up rules and objects, and can change any Item: assignment, due dates, Mass Actions, Item Rule Logs. |
| **Item Rule Contributor** | People who work or review Items: they change the status, comments and files of the Items assigned to them or to their queues. |
| **Item Rule Read Only** | People who only need to see Items. |

Nothing is assigned automatically: a user without one of them, System Administrators included, can't use the app (its screens show that they have no access), change rules or work Items. They can still save records: the package creates the Items for them anyway. Rules can only assign Items to users with Item Rule Contributor or Item Rule Administrator.

Integration users and data loads that change Items need **Item Rule Administrator**, plus **Item Rule Bypass Validation** to skip the status rules during migrations. Item Rule Bypass Validation opens no screen by itself, but whoever has it can change rules, settings and Items as far as their profile allows: give it only for the load and remove it afterwards.

## 3. Item Rule Setup

Open the **Item Rule System** app → **Item Rule Setup**.

1. **Emails and Notifications**
   - Choose an **Org-Wide Email Address** (a shared sender address set up in Setup → Organization-Wide Addresses, such as *salesforce@yourcompany.com*) on a domain you verified. Without one, emails come from the user who makes the change and may never be delivered.
   - In Setup → DKIM Keys, create and activate a DKIM key for that domain. DKIM is a signature that proves the emails really come from your company, so they don't go to spam.
2. **Daily Job:** choose the hour and click **Schedule**. Once a day it sends reminders, overdue notices, escalations and the daily digest, and deletes old logs. Nothing of that is sent until it is scheduled. Schedule it as a user that stays active: the job runs as that user.
3. **Due Dates:** if any rule counts business days, choose business hours that are closed on weekends.
4. **Health Check:** everything should be green. Each warning says what to fix.

## 4. Set up your first object

Example with Opportunity and its Stage:

1. **Item Rule Setup → Object Settings → New**: choose **Opportunity** and the **Stage** field. Check **Evaluate On Insert** if Opportunities can be created at a stage that has rules.
2. **Run the rules when the record is saved.** Salesforce needs a small piece of automation on the object that tells the Item Rule System "this record was saved, check the rules". Choose one:
   - **Flow (no code):** create a record-triggered Flow on Opportunity, after save, on create and update, with no entry conditions. Add the **Create Items From Item Rules** action with:
     - Record Id: `{!$Record.Id}`
     - Previous Value: `{!$Record__Prior.StageName}`
     - Is New Record: a formula resource with `ISNEW()`

     Add a Decision on the action's **Blocked Message**: when it has a value, a **Custom Error** element shows it and stops the save.
   - **Apex trigger** (if your developers already have one on the object): in an after insert and after update trigger, call `irsys.ItemRules.createItems(Trigger.new, Trigger.oldMap);`.

   Use one of them per object, not both.
3. **Show the Items on the record page:** in Lightning App Builder, add a tab to the Opportunity page and drag the **Item Rule Items** component into it.
4. **Optional, related list:** create a lookup field on **Item** to Opportunity, choose it as the **Item Lookup Field** of the setting, and add the Items related list to the page layout.

## 5. Create a rule and try it

1. **Item Rules → New**: name it, choose Opportunity, the Trigger Value (for example *Qualification*), the Item Name, who works it and at least one criterion.
2. Click **Test Rule** to see which records match, without creating anything.
3. Save, move an Opportunity to Qualification, and open its Items tab.

To create the Items of records that were already at that stage, open the rule and click **Apply To Existing Records**.

## Checklist after installing

Everything above, in one list to tick off. Installing changes nothing in your org by itself: the package runs no setup script, so each of these is done by hand.

**Access**

- [ ] **Item Rule Administrator** assigned to yourself and to whoever sets up rules (System Administrators too: their profile gives them nothing here).
- [ ] **Item Rule Contributor** assigned to everyone who works or reviews Items, including every member of the queues that work or review them.
- [ ] **Item Rule Read Only** assigned to people who only need to see Items.
- [ ] Integration users and data loads that change Items: **Item Rule Administrator**, plus **Item Rule Bypass Validation** only during the load.
- [ ] If you created a lookup on Item to your object (step 4): read access to that field for the people who use the related list (a permission set of your own, or their profile). Same for fields you add to the **Item Additional Fields** field set.

**Queues** (only if rules assign or review with a queue)

- [ ] The queue has **Item** in its Supported Objects (Setup → Queues → the queue → Edit). Otherwise it can't be chosen.
- [ ] Its members are active users with Item Rule Contributor.

**Emails and notifications**

- [ ] Setup → Deliverability: **Access level** set to **All email**.
- [ ] An **Org-Wide Email Address** on a verified domain, chosen in Item Rule Setup → Emails and Notifications.
- [ ] A DKIM key active for that domain.

**Daily job**

- [ ] Scheduled in Item Rule Setup → Daily Job, as a user that stays active. Click **Run Now** once to test it.

**Each object that uses rules**

- [ ] An Object Setting, Active.
- [ ] A Flow or an Apex trigger that calls the Item Rule System (step 4.2), only one of them.
- [ ] The **Item Rule Items** component on its record page.
- [ ] Optional: the lookup on Item and the Items related list.

**Last**

- [ ] For Spanish: users set their language to Español, and Translation Workbench is on if your org translates its own metadata.
- [ ] Item Rule Setup → **Health Check** is all green. It checks most of this list: deliverability, sender address, DKIM, daily job, object settings, Flows and triggers, and Items assigned to users who can't work them.

## Upgrading

Upgrades keep every rule, setting, Item and permission set assignment. Before upgrading, unschedule the daily job (**Daily Job → Unschedule**) if the installer warns that a scheduled job uses the package.

After upgrading:

- [ ] Schedule the daily job again, if you unscheduled it.
- [ ] Read the [release notes](https://github.com/geronimo-olivera/item-rule-system/blob/main/CHANGELOG.md) of the new version for any new step.
- [ ] Open Item Rule Setup → **Health Check**.

## Uninstalling

1. **Daily Job → Unschedule.** Salesforce doesn't uninstall a package while one of its jobs is scheduled.
2. Delete your own Flows and triggers that call **Create Items From Item Rules** or `ItemRules.createItems`.
3. Setup → Installed Packages → **Uninstall**. Export your Items first if you want to keep them: uninstalling deletes them.
