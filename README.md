# Item Rule System

**Checklists that follow your Salesforce records.** When a record reaches a step, for example an Opportunity moving to *Qualification*, the Item Rule System creates the tasks that step needs, assigns them, reminds people when they're due, and can keep the record at that step until they're done.

It works on any object, standard or custom, with no code. It's a free managed package for Salesforce, in English and Spanish.

**An example.** An administrator sets up a rule: *when an Opportunity of 50,000 or more reaches Qualification, create "Upload signed NDA", assigned to the Opportunity owner, reviewed by the Legal team, due a week before the Close Date*. A rep moves a deal to Qualification: the task appears on the Opportunity and in the rep's **My Items**, with a notification. The rep uploads the NDA and sends it for review; someone from Legal approves it. Until then, the deal can't move to the next stage, and if it's late, the rep gets a reminder and their manager is told.

## What it does

- **Rules without code.** Choose the object, the field and value that start the rule, the criteria (combined with AND, OR, NOT), and the Item to create. **Test Rule** shows which records match before you save.
- **Assignment and review.** Items go to the record owner, a user or a queue, with an optional reviewer who approves them. Nobody approves their own work.
- **Stage blocking.** Open Items can keep a record from moving on, with values that are always allowed (such as *Closed Lost*).
- **Exclusions.** A checkbox of your own on each object keeps the records you choose without Items.
- **Due dates.** From when the Item is created or from a date of the record, in calendar or business days.
- **Notifications.** Email and Salesforce notifications, reminders, overdue notices, escalations and a daily digest.
- **For the people doing the work.** A **My Items** tab, the Items of each record on its page, required documents and comments.
- **For administrators.** Mass Actions, a health check, logs, and permission sets for administrators, contributors and read-only users.
- **Safe by design.** Runs entirely inside your org: no external calls, no data leaves Salesforce.

## Install

Latest version: **1.2.0** ([release notes](CHANGELOG.md)).

- Production or Developer Edition: [install](https://login.salesforce.com/packaging/installPackage.apexp?p0=04tfj000000tkmzAAA)
- Sandbox: [install](https://test.salesforce.com/packaging/installPackage.apexp?p0=04tfj000000tkmzAAA)

Then follow the [Installation Guide](docs/installation-guide.md). Every version and its links are in [Releases](../../releases).

Requirements: Enterprise, Unlimited, Performance or Developer Edition, with Lightning Experience.

## What's next

- **1.4.0 — Item dependencies:** an Item can depend on other Items and wait until they're done.
- **1.5.0 — Field conditions:** keep a record at its step until its data meets conditions, such as a filled-in field or a related record that exists.

Plans, not commitments: see the [release notes](CHANGELOG.md).

## Documentation

- [Installation Guide](docs/installation-guide.md), for the Salesforce administrator: install, give access, set up the first object, check that it works, upgrade and uninstall.
- [Administrator Guide](docs/admin-guide.md): rules, assignment and review, notifications, eight worked examples, what happens in each situation, Item Rule Setup and troubleshooting.
- [User Guide](docs/user-guide.md), for the people who do the work: finding and working your Items, reviews, notifications, common questions. No technical knowledge needed.
- [Release notes](CHANGELOG.md)

## Report a problem or suggest an idea

Open an [issue](../../issues/new/choose): there is a form for problems and one for ideas. Please don't include customer data or anything private.

To report a security vulnerability, don't open an issue: see [SECURITY.md](SECURITY.md).

## License

Free to install and use. The source code is private and may not be copied, modified or redistributed. See [LICENSE](LICENSE).
