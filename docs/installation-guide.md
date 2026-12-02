# Item Rule System — Installation Guide

For the Salesforce administrator who installs the package. It takes about 30 minutes.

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
   - Choose an **Org-Wide Email Address** on a verified domain. Without one, emails come from the user who makes the change and may never be delivered.
   - In Setup → DKIM Keys, create and activate a DKIM key for that domain, so emails don't go to spam.
2. **Daily Job:** choose the hour and click **Schedule**. It sends reminders, overdue notices, escalations and the daily digest, and deletes old logs. Schedule it as a user that stays active.
3. **Due Dates:** if any rule counts business days, choose business hours that are closed on weekends.
4. **Health Check:** everything should be green. Each warning says what to fix.

## 4. Set up your first object

Example with Opportunity and its Stage:

1. **Item Rule Setup → Object Settings → New**: choose **Opportunity** and the **Stage** field. Check **Evaluate On Insert** if Opportunities can be created at a stage that has rules.
2. **Run the rules when the record is saved.** Choose one:
   - **Flow (no code):** create a record-triggered Flow on Opportunity, after save, on create and update, with no entry conditions. Add the **Create Items From Item Rules** action with:
     - Record Id: `{!$Record.Id}`
     - Previous Value: `{!$Record__Prior.StageName}`
     - Is New Record: a formula resource with `ISNEW()`

     Add a Decision on the action's **Blocked Message**: when it has a value, a **Custom Error** element shows it and stops the save.
   - **Apex trigger:** in an after insert and after update trigger, call `<namespace>.ItemRules.createItems(Trigger.new, Trigger.oldMap);`.

   Use one of them per object, not both.
3. **Show the Items on the record page:** in Lightning App Builder, add a tab to the Opportunity page and drag the **Item Rule Items** component into it.
4. **Optional, related list:** create a lookup field on **Item** to Opportunity, choose it as the **Item Lookup Field** of the setting, and add the Items related list to the page layout.

## 5. Create a rule and try it

1. **Item Rules → New**: name it, choose Opportunity, the Trigger Value (for example *Qualification*), the Item Name, who works it and at least one criterion.
2. Click **Test Rule** to see which records match, without creating anything.
3. Save, move an Opportunity to Qualification, and open its Items tab.

To create the Items of records that were already at that stage, open the rule and click **Apply To Existing Records**.

## Upgrading

Upgrades keep every rule, setting and Item. Before upgrading, unschedule the daily job (**Daily Job → Unschedule**) if the installer warns that a scheduled job uses the package, and schedule it again after.

## Uninstalling

1. **Daily Job → Unschedule.** Salesforce doesn't uninstall a package while one of its jobs is scheduled.
2. Delete your own Flows and triggers that call **Create Items From Item Rules** or `ItemRules.createItems`.
3. Setup → Installed Packages → **Uninstall**. Export your Items first if you want to keep them: uninstalling deletes them.
