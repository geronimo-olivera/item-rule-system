# Security Policy

## Reporting a vulnerability

Please report security issues privately, never in a public issue: open this repository's **Security** tab and choose **Report a vulnerability**. Only the maintainer sees the report.

Include the package version, the steps to reproduce, and the impact you observed. Reports are acknowledged within 2 business days, and you're kept informed until the issue is fixed. Please allow a reasonable time for a fix before disclosing it.

## Supported versions

Security fixes are released for the latest major version of the package. Upgrade to get them.

## How the package handles data

- It runs entirely inside your Salesforce org: no external callouts, and no data leaves Salesforce.
- It stores no passwords, tokens or secrets.
- Access comes only from its permission sets; Items are private and shared only with whoever works or reviews them.
- Logs keep user and record Ids and error details, and are deleted after a retention period you choose (30 days by default).
