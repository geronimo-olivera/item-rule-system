# Changelog

All notable changes to the Item Rule System are listed here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow [Semantic Versioning](https://semver.org/): a major version for changes that break an installed org, a minor one for new features, a patch for fixes.

## [Unreleased]

### Fixed

- **Items that can't be updated:** when a record is saved and one of its Items can't be updated (for example, a validation rule of your org rejects it), only that Item is left as it was, with an entry in **Item Rule Logs**. Before, no Item of that save was created or updated.
- **Daily Digest:** with more than 1,000 people to email in one day, nobody got the digest and the daily job stopped there, without deleting old logs or old closed Items. The digest now reaches any number of people and the daily job goes on.

### Planned

Plans, not commitments: what each version contains is final only when it is released.

- **1.4.0 — Item dependencies.** An Item can depend on other Items and wait until they are completed, for example *Send the contract* only after *Legal review*.
- **1.5.0 — Field conditions.** Rules that keep a record from moving on until its data meets conditions, such as a filled-in field or a related record that exists, without an Item for each one. Based on the [Field Transition Framework](https://github.com/geronimo-olivera/Field-Transition-Framework).

## [1.2.0] - 2026-12-18

Fixes from a full QA of 1.1.0, screen by screen, with every kind of user. Package version Id `04tfj000000tkmzAAA`. Installs over 1.0.0 and 1.1.0 with no extra steps.

### Fixed

- **Comments and Status:** comments typed on an Item and not saved yet are now saved when its Status changes, so the reviewer reads them with the new Status. Before, they were lost.
- **Spanish:** the Status badge and the read-only Status of the Items component show the Status in the user's language (for example *Rechazado*), not its English name. The **My Items** and **Item Rule Setup** tabs and the **Change Assignment** action are now translated too, and the **Item Rule Logs** tab is *Registros de reglas de ítems* instead of a mix of both languages.
- **Daily Job:** after **Run Now**, Last Run and Recent Runs show the new run when it ends, without reloading the page.
- **Object Settings:** a new setting no longer offers objects that already have one, and a setting saved without an object says "Choose the object this setting is for."
- **Health Check:** the advice to add or fix an object setting names the section by its name, **Object Settings**.
- **Rule editor:** a user who can't manage rules no longer sees an empty form for a moment before the message saying so.

### Changed

- **Installation Guide:** Spanish needs Spanish **Active** in Translation Workbench, in every org; without it, values such as an Item's Status stay in English.

## [1.1.0] - 2026-12-18

Bug fixes. Package version Id `04tfj000000tjfdAAA`. Installs over 1.0.0 with no extra steps.

### Fixed

- **Items component of the record page:** typing comments on a completed Item no longer closes its section, and Items the user opened or closed stay that way when another Item changes or the list reloads.
- **Save Comments:** the button no longer sits right against the comments box.

## [1.0.0] - 2026-12-14

First version. Package version Id `04tfj000000sYXlAAM`.

### Added

- **Item Rules**: create checklist Items when a record of any object reaches a value of a picklist or text field, for records that meet criteria combined with AND, OR, NOT and parentheses. Test Rule, Clone and Apply To Existing Records. The editor warns when a rule of a queue escalates to a manager, which a queue doesn't have.
- **Assignment and review**: Items worked by the record owner, a user or a queue, with an optional reviewer who is never the user who sent the Item for review; Change Assignment; Items that follow the record owner.
- **Stage blocking**: open Items can keep their record at its value, with values that are always allowed.
- **Due dates**: from the Item's creation or a date field of the record, in calendar or business days.
- **Notifications**: email and Salesforce notifications on assignment and status changes, reminders, overdue notices, escalations and a daily digest.
- **My Items**, the **Items** component of the record page, the Item page, and **Mass Actions** for administrators.
- **Item Rule Setup**: object settings, defaults, Items retention, emails and notifications, the daily job (scheduled or Run Now, one run at a time), logs, due dates and a health check.
- **Public Apex API**: `ItemRules.createItems` for triggers and the **Create Items From Item Rules** Flow action.
- **Permission sets** Item Rule Administrator, Contributor, Read Only and Bypass Validation, assigned by hand: they are the only source of access. The package has no custom permissions, so installing it gives the System Administrator profile no way into the Item Rule System; without a permission set, even a System Administrator can't use the app or change rules, object settings or Items from any channel.
- **Health check** of Items assigned to users who can't work them and of objects without a trigger or Flow.
- **Spanish translation** of every label, object, field and picklist value.
