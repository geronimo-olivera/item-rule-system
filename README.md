# Item Rule System

**Checklists that follow your Salesforce records.** When a record reaches a step, for example an Opportunity moving to *Qualification*, the Item Rule System creates the tasks that step needs, assigns them, reminds people when they're due, and can keep the record at that step until they're done.

It works on any object, standard or custom, with no code. It's a free managed package for Salesforce, in English and Spanish.

## What it does

- **Rules without code.** Choose the object, the field and value that start the rule, the criteria (combined with AND, OR, NOT), and the Item to create. **Test Rule** shows which records match before you save.
- **Assignment and review.** Items go to the record owner, a user or a queue, with an optional reviewer who approves them. Nobody approves their own work.
- **Stage blocking.** Open Items can keep a record from moving on, with values that are always allowed (such as *Closed Lost*).
- **Due dates.** From when the Item is created or from a date of the record, in calendar or business days.
- **Notifications.** Email and Salesforce notifications, reminders, overdue notices, escalations and a daily digest.
- **For the people doing the work.** A **My Items** tab, the Items of each record on its page, required documents and comments.
- **For administrators.** Mass Actions, a health check, logs, and permission sets for administrators, contributors and read-only users.
- **Safe by design.** Runs entirely inside your org: no external calls, no data leaves Salesforce.

## Install

The first version is being prepared. Its installation link will be published here and in [Releases](../../releases).

Requirements: Enterprise, Unlimited, Performance or Developer Edition, with Lightning Experience.

## Documentation

- [Installation Guide](docs/installation-guide.md): install, give access, set up the first object.
- [Administrator Guide](docs/admin-guide.md): rules, assignment, notifications, Item Rule Setup, troubleshooting.
- [User Guide](docs/user-guide.md): working your Items.
- [Release notes](CHANGELOG.md)

## Report a problem or suggest an idea

Open an [issue](../../issues/new/choose): there is a form for problems and one for ideas. Please don't include customer data or anything private.

To report a security vulnerability, don't open an issue: see [SECURITY.md](SECURITY.md).

## License

Free to install and use. The source code is private and may not be copied, modified or redistributed. See [LICENSE](LICENSE).
