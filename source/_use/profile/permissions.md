---
layout: default
title: Permissions
parent: Your profile
nav_order: 4
---

# Permissions
{: .no_toc }

What your roles allow you to do
{: .fs-6 .fw-300 }

---

The role options are grouped in tabs, each with how many of its options you have, such as `5/8`:

| Tab | Options about |
|---|---|
| **Access and integrations** | Being an admin, signing in, the chat assistant, the MCP server and API tokens |
| **Designer** | Opening the designer, editing forms, playbooks, workflows, inventories, vars files and execution environments, and managing builders |
| **Jobs** | Seeing jobs and their extravars or artifacts, relaunching, deleting, scheduling and storing jobs, uploading files, and delegating your approvals |
| **Observability** | The observability pages, the server log and the audit log |
| **Settings** | The settings pages, all of them or only Appearance, Access or Connections, and backups |
| **Other** | An option set in a role by hand that is in no other tab; always the last tab |

The other tabs are in alphabetical order. Each tab is a table with the columns **Setting** (the option), **Description** (what it does) and **Your access**: **Allowed** or **Not allowed**. An option that applies because of another one says so under its description: **Included in** an option you have turns it on, and **Needs** an option you lack keeps it off.

Options come from the `options` of your roles; the [Roles](../repositories/role-options.html) page explains how they combine.
