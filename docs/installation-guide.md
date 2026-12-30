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
- **Language:** the package is in English and Spanish. To use Spanish:
  1. In Setup → **Translation Language Settings**, turn on Translation Workbench, then **Add** Spanish (or **Edit** it, if it's already listed) and check **Active**. Without this, the names of fields and screens show in Spanish, but values such as an Item's Status (New, Completed…) stay in English.
  2. Each user sets their language to **Español** (their settings → Language & Time Zone).

## 1. Install the package

1. Open the installation link of the latest version: [production or Developer Edition](https://login.salesforce.com/packaging/installPackage.apexp?p0=04tfj000000tkmzAAA), or [sandbox](https://test.salesforce.com/packaging/installPackage.apexp?p0=04tfj000000tkmzAAA). Every version is listed in [Releases](https://github.com/geronimo-olivera/item-rule-system/releases). Log in as a System Administrator of the org.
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
   - Choose an **Org-Wide Email Address** (a shared sender address set up in Setup → Organization-Wide Addresses, such as *salesforce@yourcompany.com*) on a domain you verified.
   - **Verify the address too:** Salesforce sends it an email with a link, and someone who can read that mailbox has to open it. In Setup → Organization-Wide Addresses its status must not be *Verification Request Sent*, and Item Rule Setup shows *(not verified)* next to it until then.
   - Without an Org-Wide Email Address, emails come from the user who makes the change, and that user's own email must be verified (Setup → Users → the user: **[Verify]** next to the email means it isn't).
   - **An email from a sender that isn't verified is lost without any error:** Salesforce accepts it and never sends it, so neither the Item Rule Logs nor the daily job show a problem.
   - In Setup → DKIM Keys, create and activate a DKIM key for that domain. DKIM is a signature that proves the emails really come from your company, so they don't go to spam.
2. **Daily Job:** choose the hour and click **Schedule**. Once a day it sends reminders, overdue notices, escalations and the daily digest, and deletes old logs. Nothing of that is sent until it is scheduled. Schedule it as a user that stays active: the job runs as that user.
3. **Due Dates:** if any rule counts business days, choose business hours that are closed on weekends.
4. **Health Check:** everything should be green. Each warning says what to fix.

## 4. Set up your first object

Example with Opportunity and its Stage:

1. **Item Rule Setup → Object Settings → New**: choose **Opportunity** and the **Stage** field. Check **Evaluate On Insert** if Opportunities can be created at a stage that has rules.
2. **Run the rules when the record is saved.** Salesforce needs a small piece of automation on the object that tells the Item Rule System "this record was saved, check the rules". Choose one:
   - **Flow (no code).** In Setup → Flows → **New Flow**:
     1. Choose **Record-Triggered Flow**. Object: **Opportunity**. Trigger: **A record is created or updated**. Entry conditions: **None**. Optimize for: **Actions and Related Records** (after save).
     2. In **Toolbox → New Resource**, create a **Formula** named `IsNewRecord`, data type **Boolean**, formula `ISNEW()`.
     3. Add an **Action** element: search **Create Items From Item Rules** and set:
        - Record Id: `{!$Record.Id}`
        - Previous Value: `{!$Record__Prior.StageName}` (for another object, its trigger field)
        - Is New Record: `{!IsNewRecord}`
     4. After the action, add a **Decision** named *Is Blocked*, with an outcome where the action's **Blocked Message** *Is Null* **False**.
     5. On that outcome, add a **Custom Error** element whose message is the action's **Blocked Message**. It stops the save and shows the user which Items keep the record at its stage.
     6. Save, name it (for example *Item Rules - Opportunity*) and **Activate** it.
   - **Apex trigger** (if your developers prefer code, or already have a trigger on the object). It does the same as the Flow, including stopping the save of a blocked record:

     ```apex
     trigger OpportunityItemRules on Opportunity (after insert, after update) {
         irsys.ItemRules.createItems(Trigger.new, Trigger.oldMap);
     }
     ```

     In an existing trigger, add the same line to its after insert and after update handling.

   Use one of them per object, not both: each would check the record.
3. **Show the Items on the record page:** in Lightning App Builder, add a tab to the Opportunity page and drag the **Item Rule Items** component into it.
4. **Optional, related list:** create a lookup field on **Item** to Opportunity, choose it as the **Item Lookup Field** of the setting, and add the Items related list to the page layout.

## 5. Create a rule and try it

1. **Item Rules → New**: name it, choose Opportunity, the Trigger Value (for example *Qualification*), the Item Name, who works it and at least one criterion (for example *Amount greater or equal 10,000*). Check **Active**.
2. Click **Test Rule** to see which records match, without creating anything.
3. Save, move an Opportunity that meets the criteria to Qualification, and open its Items tab: the Item is there.

To create the Items of records that were already at that stage, open the rule and click **Apply To Existing Records**.

The [Administrator Guide](admin-guide.md#examples) has more examples: reviews, required documents, stage blocking, teams, escalations and daily digests.

### Check that everything works

| Check | How | Expected |
|---|---|---|
| Items are created | Move a matching record to the Trigger Value. | The Item shows on the record and in the assignee's **My Items**. |
| The stage is blocked | With a rule that has **Blocks Stage Change**, try to move the record on while its Item is open. | The save fails with a message naming the Item. |
| Notifications | Set the rule to notify on Assigned, and have another user move a record (you aren't told about your own changes). | The assignee gets the bell notification and, with email on, the email. |
| Emails are delivered | Setup → **Email Log Files** → request a log of the last hour. | Each email shows as delivered. A rejection says why, for example missing DKIM. |
| The daily job | Item Rule Setup → Daily Job → **Run Now**, then refresh. | A new line in **Recent Runs** with what it sent. |
| Everything else | Item Rule Setup → **Health Check**. | All green. |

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
- [ ] That address is verified: someone opened the link Salesforce sent to it.
- [ ] A DKIM key active for that domain.
- [ ] A test email arrived: assign an Item to a colleague, with a rule that sends emails right away.

**Daily job**

- [ ] Scheduled in Item Rule Setup → Daily Job, as a user that stays active. Click **Run Now** once to test it.

**Each object that uses rules**

- [ ] An Object Setting, Active.
- [ ] A Flow or an Apex trigger that calls the Item Rule System (step 4.2), only one of them.
- [ ] The **Item Rule Items** component on its record page.
- [ ] Optional: the lookup on Item and the Items related list.

**Last**

- [ ] For Spanish: Translation Workbench is on with Spanish **Active** (Setup → Translation Language Settings), and users set their language to Español.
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
