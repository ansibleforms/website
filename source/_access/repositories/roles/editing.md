---
layout: default
title: Editing roles in the app
parent: Roles
nav_order: 5
---

# Editing roles in the app
{: .no_toc }

The Roles page, its wizard, and who may change them
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

For admins: add and change roles without touching a file.

The roles are edited under **Settings > Access > Roles**, and a save writes them back where they are read from.

---

## Adding a role

**Add role** opens the **New role** wizard, in four steps since 7.8.0:

| Step | What it asks |
|---|---|
| **Details** | The name, unique among the roles, and the description. **Next** waits for a name no other role has |
| **Permissions** | The [role options](../role-options.html), in their five groups, starting from everyone's defaults |
| **Users** | The users the role names, each picked with **Add user** |
| **Groups** | The groups the role names, each picked with **Add group** |

**Save**, on the last step, adds the role and saves the roles; when the save is refused, the wizard stays open and nothing is added. A row of the list opens the role's page, with its **Details** (name, description and permissions), **Users**, **Groups** and **Forms** tabs. **Details** is written by **Save**; adding or removing a user or a group is saved at once. **Add role** is disabled while the roles cannot be saved from the page, for example when they come from a ytt template.

---

## Who may change them

A user with the `showSettings` role option changes the roles; with `showAccessSettings` alone, from 7.13.0, they are read only. Only an admin changes who is an admin, through the `admin` role or a role with the `admin` option, or takes an option away from the admins. No save may take admin, the sign-in (`allowLogin`) or the settings (`showSettings`) away from the admin saving it. A save is refused while someone holds the [designer lock](../../designer/lock.html).

---

## With a repository

With a repository for the roles, a save writes only the roles it changed, each into its own file, the comments and the other entries kept, and the change waits for the repository's **Push**. It is refused while the repository is not cloned, while its roles are a ytt template, or while git holds a role the app refuses: fix it in git first.
