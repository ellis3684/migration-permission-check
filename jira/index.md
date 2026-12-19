---
title: Documentation (Jira)
---

# Migration Permission Check for Jira

Find out who **lost or gained access** to each Jira project when you moved from Data Center to Cloud.

The Jira Cloud Migration Assistant skips permission entries that point at deleted users or roles, and Atlassian's post-migration checklist asks admins to check project and issue visibility by hand. This app compares your Data Center permission schemes, project roles and issue security levels with what Jira Cloud has now, project by project and holder by holder, and shows every difference.

*Looking for the Confluence app? See [Migration Permission Check for Confluence](../).*

- [Before you start](#before-you-start)
- [1. Export permissions from Data Center](#1-export-permissions-from-data-center)
- [2. Run the check in Jira Cloud](#2-run-the-check-in-jira-cloud)
- [3. Read the results](#3-read-the-results)
- [What is compared](#what-is-compared)
- [Troubleshooting](#troubleshooting)
- [Privacy and security](#privacy-and-security)

## Before you start

You need:

- **Jira Cloud administrator** access (the *Administer Jira* global permission), to open the app and read every project's permission scheme, roles and issue security.
- **Read access to the Jira Data Center database**, or to a restored backup of it, to run one `SELECT` query.

The best time to export is just before you migrate. If you've already migrated, run the query against a backup taken before the migration.

## 1. Export permissions from Data Center

Run this read-only query against your Data Center database and save the result as **CSV with the header row**. It is written for PostgreSQL, MySQL, SQL Server and Oracle. The same query is shown on the app's page with a copy button.

```sql
-- Migration Permission Check for Jira: Data Center project permission export.
--
-- Run this against your Jira Data Center database BEFORE migrating (or
-- against a restored backup of it), save the result as CSV with the header
-- row, and upload the CSV to the Migration Permission Check page in Jira Cloud.
--
-- It only reads. It works on PostgreSQL, MySQL, SQL Server and Oracle.
-- One row per grant, with `area` saying what kind:
--   * permission  a permission scheme entry of a project's scheme
--                 (target = permission key, e.g. BROWSE_PROJECTS)
--   * role        a project role member in a project
--                 (target = role name)
--   * security    an issue security level member of a project's scheme
--                 (target = level name)
--   * roledef     a project role's ID and name, so role holders can be named
-- holder_type / holder_param are stored as Jira stores them (a group name, a
-- user key, a role ID, a custom field ID...). User rows carry the username,
-- display name and email; a user in several directories can appear on more
-- than one row, and the app de-duplicates them.
--
-- Examples:
--   PostgreSQL:  psql -d jira --csv -f project-permissions.sql -o project-permissions.csv
--   MySQL:       export the result from MySQL Workbench as CSV

SELECT
    'permission'        AS area,
    p.pkey              AS project_key,
    p.pname             AS project_name,
    sp.permission_key   AS target,
    sp.perm_type        AS holder_type,
    sp.perm_parameter   AS holder_param,
    sp.id               AS ref_id,
    au.lower_user_name  AS username,
    cu.display_name     AS display_name,
    cu.email_address    AS email
FROM project p
JOIN nodeassociation na
    ON na.source_node_id = p.id
   AND na.source_node_entity = 'Project'
   AND na.sink_node_entity = 'PermissionScheme'
JOIN schemepermissions sp
    ON sp.scheme = na.sink_node_id
LEFT JOIN app_user au
    ON au.user_key = sp.perm_parameter AND sp.perm_type = 'user'
LEFT JOIN cwd_user cu
    ON cu.lower_user_name = au.lower_user_name

UNION ALL

SELECT
    'role',
    p.pkey,
    p.pname,
    pr.name,
    pra.roletype,
    pra.roletypeparameter,
    pra.id,
    au.lower_user_name,
    cu.display_name,
    cu.email_address
FROM projectroleactor pra
JOIN project p
    ON p.id = pra.pid
JOIN projectrole pr
    ON pr.id = pra.projectroleid
LEFT JOIN app_user au
    ON au.user_key = pra.roletypeparameter AND pra.roletype = 'atlassian-user-role-actor'
LEFT JOIN cwd_user cu
    ON cu.lower_user_name = au.lower_user_name

UNION ALL

SELECT
    'security',
    p.pkey,
    p.pname,
    lvl.name,
    sis.sec_type,
    sis.sec_parameter,
    sis.id,
    au.lower_user_name,
    cu.display_name,
    cu.email_address
FROM project p
JOIN nodeassociation na
    ON na.source_node_id = p.id
   AND na.source_node_entity = 'Project'
   AND na.sink_node_entity = 'IssueSecurityScheme'
JOIN schemeissuesecuritylevels lvl
    ON lvl.scheme = na.sink_node_id
JOIN schemeissuesecurities sis
    ON sis.security = lvl.id
LEFT JOIN app_user au
    ON au.user_key = sis.sec_parameter AND sis.sec_type = 'user'
LEFT JOIN cwd_user cu
    ON cu.lower_user_name = au.lower_user_name

UNION ALL

SELECT
    'roledef',
    NULL,
    NULL,
    pr.name,
    NULL,
    NULL,
    pr.id,
    NULL,
    NULL,
    NULL
FROM projectrole pr

ORDER BY 1, 2, 4;
```

Each row is one grant. The `area` column says what kind: a permission scheme entry, a project role member, an issue security level member, or a role definition (so role holders can be named).

## 2. Run the check in Jira Cloud

1. Go to **Settings** (the gear icon) → **Apps** → **Migration Permission Check**. The first time, Jira asks you to allow the app to read projects on your behalf.
2. Under **Data Center export**, choose the CSV from step 1.
3. Optional but recommended: under **Cloud user export**, choose the user export from **Atlassian Administration → Users → Export users**. Jira Cloud often hides email addresses; with this file every account is matched by email instead of by display name.
4. Click **Check permissions**. The page shows progress as each project is checked.

## 3. Read the results

The summary tiles count projects that lost access, grants lost and gained, projects missing from Cloud, Data Center users with no Cloud match, and projects that couldn't be checked.

Each project then lists every holder whose access changed:

| Column | Meaning |
| --- | --- |
| **Who** | The user, group, project role, or special holder (Anyone, Project lead, Reporter, a user or group field...), with how it was matched. |
| **Lost** | Permissions, role memberships or security levels they had in Data Center and don't have in Cloud. |
| **Gained** | What they have in Cloud that they didn't have in Data Center. |

Project badges:

- **N grants lost**: someone lost access. Start here.
- **Not in Cloud**: no Cloud project has this key. It wasn't migrated, or its key changed.
- **Not checked**: Jira returned an error for this project.
- **Nothing lost** / **Unchanged**: no losses.

Use **Only show projects with lost access** to focus on problems, and **Download CSV** for the full report to share or track fixes.

## What is compared

- **Permission schemes:** every entry of each project's scheme, by permission key and holder. Only permission keys that appear in your Data Center export are compared, so Cloud-only permissions don't show up as noise.
- **Project roles:** each role's user and group members in each project. Roles match by name, because role IDs change during migration.
- **Issue security levels:** each level's members in the project's security scheme. Levels match by name. Team-managed projects have no security levels and are skipped for this part.

**How people are matched.** Groups match by name. Users match by email address (from the optional user export, or from Jira where the person's profile shows it), then by display name if exactly one Cloud account has that name. Data Center users with no match are listed rather than dropped. Grants to users who no longer exist in Data Center are called out separately: the migration can't carry those over.

**Built into Cloud.** Cloud adds holders Data Center doesn't have, such as the `atlassian-addons-project-access` and `jira-guest-member` roles and app accounts. They're marked and hidden by default; tick **Show Cloud built-in holders** to see them.

**Not compared yet:** access inherited through group membership, global permissions, filter, dashboard and board shares, and Jira Service Management customer permissions.

## Troubleshooting

**"You don't have permission to read this project's permissions."** The check needs the *Administer Jira* global permission. Ask a site admin to grant it, then run the check again.

**Every user shows as "not matched".** Jira is hiding email addresses. Add the Cloud user export in step 2.

**The CSV is rejected.** Make sure it has the header row and the column names from the query (`area, project_key, project_name, target, holder_type, holder_param, ref_id, username, display_name, email`). Save as CSV from a SQL client if your command-line tool writes tab-separated output.

**A project shows "Not in Cloud" but it was migrated.** Its project key changed during migration. Compare the Data Center and Cloud keys by hand for that project.

**Security levels show as lost on a Free plan.** Issue security needs Jira Standard or above in Cloud. On Free, every Data Center security level shows as lost.

## Privacy and security

The app runs entirely on Atlassian Forge. Your files are read in your browser, nothing is stored, and no data leaves Atlassian. See the [privacy policy](privacy.html) and [security policy](security.html).

## Support

Questions or problems: [{{ site.contact_email }}](mailto:{{ site.contact_email }}). See [Support](support.html).
