---
layout: default
title: Administration
parent: Interface tour
nav_order: 3
redirect_from:
  - /gui/settings.html
  - /gui/ldap-configuration.html
  - /gui/credential-manager.html
  - /gui/backups.html
  - /gui/restore.html
  - /gui/server-log.html
  - /gui/swagger-interface.html
---

# Administration
{: .no_toc }

The Settings menu: the system, its appearance, access, connections and logs
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## The Settings menu

**Settings** in the header opens the administration pages, grouped in the left menu under **System**, **Appearance**, **Access**, **Connections** and **Logs**. Each entry shows only to a user with the role option its page needs: `allowBackupOps` for **Backups**, `showLogs` for **Server log**, and `showSettings` for every other page. From 7.3.0 three options open a part of them without the rest:

| Role option | Opens |
|---|---|
| `showAppearanceSettings` | The **Appearance** pages |
| `showConnectionsSettings` | The **Connections** pages, except **Syslog**; repositories, secret stores and guarded credentials stay an admin's to change |
| `showAuditLog` | The **Audit log** |

See [Roles](../repositories/role-options.html) for the role options.

---

## Lists and record pages

From 7.3.0 the settings lists and record pages share one layout, with their controls on a row of their own under the title:

| Part | How it works |
|---|---|
| Search box | First in that row on every settings page and record page. A word narrows every tab at once: the matching fields, rows or lines show under their tab's name |
| Page size | A table shows as many rows as fit the screen until a page size is picked: 10, 20, 50 or 100 |
| Columns | Every named column sorts, and an empty cell shows `–` |
| Checkboxes | Rows have them only where something can be done with the rows ticked, and the row menu (⋮) offers the same action |
| Row menu | Short labels, such as **Edit** and **Delete**. A list with an **Enabled** column has it first, and offers **Enable** or **Disable** in each row menu, whichever applies |

The lists with an **Enabled** column are the SSO providers, the LDAP directories, the runners, the schedules, the notification channels, the syslog servers, the announcements, the labels and the disclaimer's versions, and from 7.9.0 the repositories, the registries, the credentials, the secret stores, the databases and the builders.

---

## System

The instance itself: its settings, its health and its backups.

| Page | What it is for |
|---|---|
| **General** | The environment variables, in tabs from Server to Logging. See [Environment Variables](../customization/). |
| **Status** | The health of the instance and the systems it depends on, in the tabs Checks and Information. See [Monitoring](../production/monitoring.html). |
| **Backups** | Take, restore and delete backups of the database and the Designer's local folders. See [Backups](../production/backups.html). |

![Settings > General](../assets/screenshots/settings.jpg)

### Backups

The list of backups, nightly and manual: **Create backup** takes one now, and a row's menu has **Open**, **Download**, **Restore** and **Delete**. From 7.11.0 **Import backup** brings in a downloaded backup, of this host or another one.

![Settings > Backups](../assets/screenshots/backups.jpg)

### Restore

**Restore** shows what the backup holds, then restores it; **Create a new backup before restoring (recommended)** is ticked by default.

![Restoring a backup](../assets/screenshots/restore.jpg)

---

## Appearance

How the instance looks for everyone, and the messages it shows.

| Page | What it is for |
|---|---|
| **Defaults** | The theme, language, forms view, time zone, date format and menu width of users who chose none. See [Defaults](../appearance.html#defaults). |
| **Branding** | From 7.12.0 one page with three tabs: the application's [name](../appearance.html#name), the [logo](../appearance.html#logo) in the header and the [icon](../appearance.html#icon) in the browser tab. |
| **Links** | The Designer link, and your own links and menus in the header. See [Links](../appearance.html#links). |
| **Labels** | Labels beside the logo, such as PRODUCTION and EU. See [Labels](../appearance.html#labels). |
| **Announcements** | Messages under the header, each from its start to its end. See [Announcements](../announcements.html). |

---

## Access

Who may sign in, and what they may do once in.

| Page | What it is for |
|---|---|
| **Disclaimer** | Terms every user accepts once, and who accepted which version. See [Disclaimer](../disclaimer.html). |
| **Users** | The local users, and the LDAP and single sign-on ones. See [Users and groups](../users-and-groups.html). |
| **Groups** | The local groups, and the LDAP and single sign-on ones. See [Users and groups](../users-and-groups/local-group.html). |
| **Roles** | The roles: who has them and what they allow. See [Roles](../repositories/roles.html). |
| **Delegations** | Who approves for whom while they are away, from 7.12.0. See [Managing delegations](../profile/approvals/managing.html). |
| **LDAP** | Sign-in with an LDAP directory or Active Directory. See [LDAP](../authentication/ldap.html). |
| **SSO** | Single sign-on with Entra ID or OpenID Connect providers. See [Authentication](../authentication/). |

![Access > LDAP, the main directory](../assets/screenshots/ldap.jpg)

---

## Connections

The systems AnsibleForms reaches, and what it logs in to them with.

| Page | What it is for |
|---|---|
| **Repositories** | The git repositories the forms and playbooks come from. See [Git repositories](../repositories/). |
| **Registries** | The container registries the execution environments are pushed to, from 7.9.0. See [Registries](../registries.html). |
| **Credentials** | The accounts and secrets that forms, playbooks and connections use. See [Credentials](../credentials.html). |
| **Secret stores** | HashiCorp Vault and CyberArk, where credentials can be read from. See [Secret stores](../secret-stores/). |
| **Databases** | The databases forms query, each with its credential. See [Databases](../databases.html). |
| **Runners** | Where jobs run: AnsibleForms runners for playbooks, and AWX and the like for templates. See [runners](../runners.html). |
| **Builders** | The builders that build the execution environments' images, from 7.9.0. See [AnsibleForms builder](../rte/builder.html). Each builder's **Settings** tab sets its **Max concurrent builds**. |
| **SSH** | The key pair the app connects to git with, and the known hosts. See [SSH](../repositories/authentication.html#ssh-with-the-generated-key). |
| **Notifications** | SMTP servers, Slack, Microsoft Teams, Telegram and webhooks. See [Notification channels](../notification-channels.html). |
| **Chat assistant** | The AI provider of the chat assistant. See [Chat assistant](../chat/). |
| **MCP** | The MCP server for AI agents. See [MCP](../mcp/). |
| **Syslog** | Syslog servers that receive the server log, the audit log, or both. See [Syslog](../production/logs.html#syslog). |
| **Tracing** | The collectors each job's OpenTelemetry trace is sent to, from 7.13.0. See [Tracing](../production/tracing.html). |

![Connections > Credentials, a credential's Login tab](../assets/screenshots/credentials.jpg)

---

## Logs

What happened on the instance.

| Page | What it is for |
|---|---|
| **Audit log** | Who changed what, and whether it was allowed, filtered by user, action and outcome. See [Audit trail](../production/logs.html#audit-trail). |
| **Server log** | The server's own log, for troubleshooting. See [Logs](../production/logs.html). |

### Server log

The last lines of today's log, the newest at the bottom, followed as they are written. The date before the search box opens another day, and the search box filters the lines (a regular expression). **Reset** goes back to today's log without a search, and **Download** saves the whole log of the day shown.

![Logs > Server log](../assets/screenshots/logs.jpg)

---

## API docs

**API docs** in the help menu (the question mark in the header) links to the Swagger UI of the REST API at `/api/v2/docs`. See [API](../api/).

![Swagger Interface](../assets/screenshots/swagger.jpg)
