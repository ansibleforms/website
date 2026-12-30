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

The Settings menu: the system, its appearance, access and connections, and the Observability pages
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## The Settings menu

**Settings** in the header opens the administration pages, grouped in the left menu under **System**, **Appearance**, **Access** and **Connections**. Each entry shows only to a user with the role option its page needs: `allowBackupOps` for **Backups**, and `showSettings` for every other page. From 7.3.0 three options open a part of them without the rest:

| Role option | Opens |
|---|---|
| `showAppearanceSettings` | The **Appearance** pages |
| `showAccessSettings` | The **Access** pages, except **LDAP**, **SSO** and **Credentials**, from 7.13.0; only what has no more rights than the user's own can be changed |
| `showConnectionsSettings` | The **Connections** pages, except **Syslog** and **Tracing**, and **Credentials** (under **Access** from 7.15.0), **SSH**, **Chat assistant** and **MCP** (under **System** from 7.14.0); repositories, secret stores and guarded credentials stay an admin's to change |

See [Roles](../repositories/role-options.html) for the role options.

---

## Lists and record pages

From 7.3.0 the settings lists and record pages share one layout, with their controls on a row of their own under the title:

| Part | How it works |
|---|---|
| Search box | First in that row on every settings page and record page. A word narrows every tab at once: the matching fields, rows or lines show under their tab's name |
| Page size | A table shows as many rows as fit the screen until a page size is picked: 10, 20, 50 or 100 |
| Columns | Every named column sorts, and an empty cell shows `–`. Drag the line at the right of a column's header to resize it, from 7.1.0; a double-click gives it back its own width |
| **Columns** button | Shows or hides columns. **Save as preset** keeps the choice under a name, in this browser |
| **Export CSV** | Saves the ticked rows, or every row the search keeps when none is ticked, with all their columns |
| Checkboxes | Rows have them only where something can be done with the rows ticked, and the row menu (⋮) offers the same action |
| Row menu | Short labels, such as **Edit** and **Delete**. A list with an **Enabled** column has it first, and offers **Enable** or **Disable** in each row menu, whichever applies |

The lists with an **Enabled** column are the SSO providers, the LDAP directories, the runners, the schedules, the notification channels, the syslog servers, the announcements, the labels and the disclaimer's versions, and from 7.9.0 the repositories, the registries, the credentials, the secret stores, the databases and the builders, and from 7.13.0 the trace collectors.

---

## System

The instance itself: its settings, its backups and, from 7.14.0, its SSH key, its chat assistant and its MCP server.

| Page | What it is for |
|---|---|
| **General** | The server's environment variables, in tabs, from 7.14.0 **Server**, **Database**, **Folders**, **Retention**, **Backups**, **Git**, **YTT** and **Logging**. It leaves out those another page changes (**Jobs**, **Security**, **MCP**, **Chat assistant**, the [system tasks](../jobs/system-tasks.html)) and those only the environment sets, such as `OTEL_*`. See [Environment Variables](../customization/). |
| **Jobs** | From 7.14.0, how the jobs run and what a launch may do, in tabs: **Launch**, **Output**, **Limits**, **Uploads** and **AWX / Ascender**. Up to 7.13 these settings were under **General**. See [Features](../customization/features.html). |
| **Backups** | Take, restore and delete backups of the database and the Designer's local folders. See [Backups](../production/backups.html). |
| **SSH** | The key pair the app connects to git with, and the known hosts. Under **Connections** up to 7.13. See [SSH](../repositories/authentication.html#ssh-with-the-generated-key). |
| **Security** | From 7.14.0, the rules that keep the instance safe, in tabs: **Sign-in**, **Tokens**, **HTTPS**, **Headers** and **Expressions**. Up to 7.13 these settings were under **General**. See [Security variables](../customization/security.html). |
| **Chat assistant** | The AI provider of the chat assistant. Under **Connections** up to 7.13. See [Chat assistant](../chat/). |
| **MCP** | The MCP server for AI agents. Under **Connections** up to 7.13. See [MCP](../mcp/). |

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
| **Links** | The Designer link and, from 7.14.0, the Observability one, and your own links and menus in the header. See [Links](../appearance.html#links). |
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
| **Credentials** | The accounts and secrets that forms, playbooks and connections use. Under **Connections** up to 7.14. See [Credentials](../credentials.html). |

![Access > LDAP, the main directory](../assets/screenshots/ldap.jpg)

![Access > Credentials, a credential's Login tab](../assets/screenshots/credentials.jpg)

---

## Connections

The systems AnsibleForms reaches, and what it logs in to them with.

| Page | What it is for |
|---|---|
| **Repositories** | The git repositories the forms and playbooks come from. See [Git repositories](../repositories/). |
| **Registries** | The container registries the execution environments are pushed to, from 7.9.0. See [Registries](../registries.html). |
| **Secret stores** | HashiCorp Vault and CyberArk, where credentials can be read from. See [Secret stores](../secret-stores/). |
| **Databases** | The databases forms query, each with its credential. See [Databases](../databases.html). |
| **Runners** | Where jobs run: AnsibleForms runners for playbooks, and AWX and the like for templates. See [runners](../runners.html). |
| **Builders** | The builders that build the execution environments' images, from 7.9.0. See [AnsibleForms builder](../rte/builder.html). Each builder's **Settings** tab sets its **Max concurrent builds**. |
| **Notifications** | SMTP servers, Slack, Microsoft Teams, Telegram and webhooks. See [Notification channels](../notification-channels.html). |
| **Syslog** | Syslog servers that receive the server log, the audit log, or both. See [Syslog](../production/logs.html#syslog). |
| **Tracing** | The collectors each job's OpenTelemetry trace is sent to, from 7.13.0. See [Tracing](../production/tracing.html). |

---

## Observability

How the instance is doing and what happened on it, under **Observability** in the header from 7.13.0. The pages below are those of 7.14.0; see [The Observability pages](../observability/).

| Page | What it shows |
|---|---|
| [**Summary**](../observability/summary.html) | What needs attention, the jobs of a period and the system at a glance |
| [**Jobs**](../observability/jobs.html) | The jobs scheduled, running and waiting now, and those that ended in a period |
| [**Topology**](../observability/topology.html) | The controller nodes, the runners and the builders, and how each one is connected |
| [**Status**](../observability/status.html) | The health of the instance and of the systems it depends on |
| [**Insights**](../observability/insights.html) | **Form runs**, **Host changes**, **Host failures** and **Approvals**: what the last days came to |
| [**Resources**](../observability/resources.html) | **Compute**, **Memory**, **Network** and **Storage**: what the server uses |
| [**Connections**](../observability/connections.html) | **Repositories**, **Runners**, **Builders** and **Notifications**: whether they work and keep up |
| [**Audit log**](../observability/audit-log.html) | Who changed what, and whether it was allowed |
| [**Server log**](../production/logs.html) | The server's own log, for troubleshooting |

### Server log

The lines of the log for the period picked beside the title, today when it opens, the newest first and followed as they are written. Cards and a chart count the errors and the warnings, and a click on a day of the chart shows only that day. The search box finds a text in the lines, and **Export CSV** saves those it finds. See [The Server log page](../production/logs.html#the-server-log-page).

![Observability > Server log](../assets/screenshots/logs.jpg)

---

## API docs

**API docs** in the help menu (the question mark in the header) links to the Swagger UI of the REST API at `/api/v2/docs`. See [API](../api/).

![Swagger Interface](../assets/screenshots/swagger.jpg)
