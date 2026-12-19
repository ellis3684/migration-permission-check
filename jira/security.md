---
title: Security policy (Jira)
---

# Security policy

*Migration Permission Check for Jira Cloud. Last updated {{ site.jira_policy_date }}.*

## How the app is built

- **Runs on Atlassian.** The app is built on Atlassian Forge and uses only Atlassian-hosted compute. It declares no external network access (egress) and no remote backend, so it cannot send your data anywhere outside Atlassian.
- **No storage.** The app keeps no data between uses: no Forge storage, no database, no files.
- **Read-only in practice.** The app makes only `GET` requests to Jira. Its scopes are:
  - `read:jira-work` to find projects and read project roles,
  - `read:jira-user` to show account names, account types and visible email addresses,
  - `manage:jira-configuration` and `manage:jira-project`, because Jira's API requires these scopes to *read* permission schemes, role definitions and issue security scheme members. The app uses them for reads only and never changes configuration.
- **Acts as the user.** Every Jira API call is made as the signed-in administrator, never as the app, so a check can never read more than that person could see in Jira.
- **Admin-only.** The app's only page sits in Jira administration settings.
- **Browser-side processing.** Uploaded files are parsed and compared in the administrator's browser. Only project keys and project IDs are sent to the backend function.
- **Safe reports.** Report cells that a spreadsheet would run as a formula are escaped.
- **Read-only export.** The Data Center export is a plain `SELECT` query that you can read in full before running it.

## Reporting a vulnerability

Email [{{ site.security_email }}](mailto:{{ site.security_email }}) with the subject "Security". Please include steps to reproduce. We acknowledge reports within 3 business days, keep you informed while we fix them, and credit you if you wish. Please don't publicly disclose an issue before a fix is released.

## Fixes

Security fixes are released as Forge app updates, which Atlassian rolls out to every installed site automatically for changes that need no new permissions.

## Dependencies

The app depends only on Atlassian's Forge libraries (`@forge/api`, `@forge/bridge`, `@forge/resolver`) at runtime. Dependencies are kept current and checked with `npm audit` before each release.
