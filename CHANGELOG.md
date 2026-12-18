# Changelog

All notable changes to the Item Rule System are listed here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow [Semantic Versioning](https://semver.org/): a major version for changes that break an installed org, a minor one for new features, a patch for fixes.

## [Unreleased]

### Planned

Plans, not commitments: what each version contains is final only when it is released.

- **1.2.0 — Item dependencies.** An Item can depend on other Items and wait until they are completed, for example *Send the contract* only after *Legal review*.
- **1.3.0 — Field conditions.** Rules that keep a record from moving on until its data meets conditions, such as a filled-in field or a related record that exists, without an Item for each one. Based on the [Field Transition Framework](https://github.com/geronimo-olivera/Field-Transition-Framework).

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
