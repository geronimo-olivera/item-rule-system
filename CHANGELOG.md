# Changelog

All notable changes to the Item Rule System are listed here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow [Semantic Versioning](https://semver.org/): a major version for changes that break an installed org, a minor one for new features, a patch for fixes.

## [Unreleased]

First version, to be released as 1.0.0.

### Added

- **Item Rules**: create checklist Items when a record of any object reaches a value of a picklist or text field, for records that meet criteria combined with AND, OR, NOT and parentheses. Test Rule, Clone and Apply To Existing Records.
- **Assignment and review**: Items worked by the record owner, a user or a queue, with an optional reviewer; Change Assignment; Items that follow the record owner.
- **Stage blocking**: open Items can keep their record at its value, with values that are always allowed.
- **Due dates**: from the Item's creation or a date field of the record, in calendar or business days.
- **Notifications**: email and Salesforce notifications on assignment and status changes, reminders, overdue notices, escalations and a daily digest.
- **My Items**, the **Items** component of the record page, the Item page, and **Mass Actions** for administrators.
- **Item Rule Setup**: object settings, defaults, Items retention, emails and notifications, the daily job, logs, due dates and a health check.
- **Public Apex API**: `ItemRules.createItems` for triggers and the **Create Items From Item Rules** Flow action.
- **Permission sets** Item Rule Administrator, Contributor, Read Only and Bypass Validation.
- **Post-install script** that gives the installer Item Rule Administrator.
- **Spanish translation** of every label, object, field and picklist value.
