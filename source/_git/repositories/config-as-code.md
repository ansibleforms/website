---
layout: default
title: Configuration in git
nav_order: 2
has_children: true
has_toc: false
redirect_from:
  - /config/
---

# Configuration in git
{: .no_toc }

Every setting kept in a git repository, read and written both ways
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

For admins who want the settings, the users and the connections of AnsibleForms reviewed and versioned in git, since 7.8.0.

---

## The usage types

A repository's **Usage** step, in its wizard and on the **Usage** tab of its page, says what the app takes from it. The types are grouped under six headings, each with the number of types it holds, for example **Designer (8)**. Every type has its own checkbox and a short line saying what the repository holds for it; the box on a heading ticks or unticks every type of that heading that can be ticked.

| Heading | Usage types (flag) |
|---|---|
| **Designer** | **Categories** (`use_for_categories`), **Constants** (`use_for_constants`), **Forms** (`use_for_forms`), **Inventories** (`use_for_inventories`), **Playbooks** (`use_for_playbooks`), **Workflows** (`use_for_workflows`), **Execution environments** (`use_for_rte`, from 7.9.0), **Credential types** (`use_for_credential_types`, from 7.15.0) |
| **Jobs** | **Schedules** (`use_for_schedules`) |
| **System** | **General** (`use_for_general`, the settings of the **Jobs** and **Security** pages included) and, under **Connections** up to 7.13, **SSH** (`use_for_ssh`), **Chat assistant** (`use_for_chat_assistant`) and **MCP** (`use_for_mcp`) |
| **Appearance** | **Defaults** (`use_for_defaults`), **Logo** (`use_for_logo`), **Icon** (`use_for_icon`), **Name** (`use_for_name`), **Links** (`use_for_links`), **Labels** (`use_for_labels`), **Announcements** (`use_for_announcements`) |
| **Access** | **Disclaimer** (`use_for_disclaimer`), **Users** (`use_for_users`), **Groups** (`use_for_groups`), **Roles** (`use_for_roles`), **Delegations** (`use_for_delegations`, from 7.12.0), **LDAP** (`use_for_ldap`), **SSO** (`use_for_sso`) |
| **Connections** | **Repositories** (`use_for_repositories`), **Credentials** (`use_for_credentials`), **Secret stores** (`use_for_secret_stores`), **Registries** (`use_for_registries`, from 7.9.0), **Databases** (`use_for_databases`), **Runners** (`use_for_runners`), **Notifications** (`use_for_notifications`), **Syslog** (`use_for_syslog`), **Tracing** (`use_for_tracing`, from 7.13.0) |

**Forms**, **Credential types**, **Inventories**, **Playbooks**, **Workflows** and **Execution environments** may be ticked on several repositories. A form runs the playbooks of the first **Playbooks** repository, unless it names its own with `playbookRepository`. Every other type belongs to one repository at most, and a second one is refused by the API and by the config seed. A type another repository holds shows ticked in grey and disabled, its tooltip naming that repository: `Already managed by the "platform" repository`.

Turning a usage type on or off is an admin's change only, as the **Uri** and the **Branch** are (see [Who may change a repository](adding.html#who-may-change-a-repository)).

---

## Where a repository keeps them

A repository holds a type in any YAML file, of any name, in any folder: the file's top-level key says which type it holds. That key is `controller_` and the type's key: `controller_credentials:`, `controller_roles:`, `controller_defaults:`. Only the execution environments have another one, `runner_execution_environments:`. Every `.yaml` or `.yml` file of the repository is looked at, at any depth, hidden files and folders left out. A file may hold several types, and a type may be spread over many files.

| Key | Holds |
|---|---|
| `controller_general:`, `controller_mcp:`, `controller_ssh:`, `controller_chat_assistant:`, `controller_defaults:`, `controller_logo:`, `controller_icon:`, `controller_name:`, `controller_links:` | one map, for what the app has one of; one file at most gives it |
| `controller_users:` | a list of users, each found by its `type` (local when left out) and its `username` |
| `controller_disclaimer:` | a list of versions, each found by its `version` |
| `controller_approval_delegations:` | a list of delegations, each found by its `user` and its `start` |
| `controller_roles:`, `controller_categories:`, `controller_constants:` | the roles and the categories as lists, the constants as one map: see [Roles](roles.html), [Categories](categories.html), [Constants](constants.html) |
| `runner_execution_environments:` | a list of [execution environments](../rte/designer.html), each found by its `name`, unique across the repositories (`runner_rte:` before 7.10.0, still read) |
| `controller_credential_types:` | a list of [custom credential types](../credentials/custom-types.html), each found by its `name`, unique across the repositories; from 7.15.0 |
| every other `controller_` key | a list of entries, each found by its `name` |

An object is found by its name within its type, never by its file: an entry moved to another file keeps its object. A plain key (`credentials:`, a Galaxy requirements file's `roles:`, a vars file's `labels:`) is no type's, and the app never reads nor writes it. A form is never a type's file, and a key of a type the repository is not used for is left alone, with a hint in the pull output.

### Roles, categories and constants

Each of the three is a usage type of its own, held by one repository at most, and has a page of its own: [Roles](roles.html), [Categories](categories.html) and [Constants](constants.html).

Each is read from the files of its repository that give its key at the top level, any name and any folder; one file may give all three. Each may be spread over several files, each role, category or constant given once: the Designer shows the categories' and the constants' files beside their editors, where you add a folder or a file and delete one. A key no repository holds stays local, in files of its local folder: [`ROLES_PATH`](../customization/paths.html#env_ROLES_PATH), [`CATEGORIES_PATH`](../customization/paths.html#env_CATEGORIES_PATH) or [`CONSTANTS_PATH`](../customization/paths.html#env_CONSTANTS_PATH). The ones `config.yaml` still holds, deprecated since 7.11.0, move there on the start.

{: .note }
> A repository's combined file of before, with plain `roles:`, `categories:` and `constants:` keys, is still read in 7.x for a key no file gives: deprecated since 7.8.0 and no longer read in 8.0, as the server log, the pull output and the repository's page say. Move each key to a file of its own, `roles.yaml` holding `controller_roles:` for instance. From 7.9.0 the base configuration gives its categories and constants to their local folders at the start, and keeps the roles no repository holds.

The **Use for config** switch of before is gone: an upgraded instance gives **Roles**, **Categories** and **Constants** to the repository that had it. The config seed, a repository's `controller_repositories:` entries and the API still take `use_for_config` as a deprecated alias of the three, with a warning.

---

## Both ways: git and the app

A repository used for a type is kept in step with the app in both directions, the app's database staying what runs.

| Direction | What happens |
|---|---|
| Git to the app | After each pull, clone or reset of the repository, and when the server starts, its files are read in: a new name makes an object, a changed entry changes it, a removed entry removes it. After a reset, an object without an entry is kept in the app instead, unlinked from the repository |
| The app to git | A save in the app writes back into the file of the entry: only the fields it changed, the file's comments, other keys and other entries kept. A new object goes at the end of the first file giving the type's key, else into a file named after the type at the root (`credentials.yaml`, `delegations.yaml`), made; a delete removes its entry. It waits for the repository's **Push** |

What an entry leaves out, or removes on purpose, follows two rules, the roles, categories and execution environments aside:

- **A key removed** from an entry of a list goes back to the value a new object gets; only a secret is kept. In a type that is one map, such as `controller_defaults:`, what the file leaves out stays as the app has it.
- **`state: absent`** in an entry of a list removes its object, as removing the entry does, after a reset too. The config seed does not take it.

Some entries are not applied as they are, and the pull output says so:

| Entry | What happens |
|---|---|
| Not valid | Refused alone, with its place and why; the object of its name stays as it was, and the other entries are applied |
| Two of one name | Both refused, naming both places |
| Names an object not there yet, as a runner its credential | Waits, and is read again when that type is next pulled |
| Removed, while something still uses its object | Refused: the object is kept until nothing uses it |
| Renamed in git | Followed when one name leaves a file and one new name appears in it, the rest unchanged: the object keeps its secrets and what uses it |
| Declared by the [config seed](../seed/) too | Not applied: the seed's object, or the page's field it declares, stays the seed's |

### Turning a usage on or off

Saving a repository with a type turned on or off first asks what to do, and shows what the change will do.

| Change | Question | What it does |
|---|---|---|
| On | **Turn on Credentials**: `Use platform for Credentials?` | The repository is pulled and its entries read in; git wins on a name both have; the app's other objects are written to the repository, waiting for **Push**, without their secrets |
| Off | **Turn off Credentials**: `Stop using platform for Credentials?` | The repository is pulled once more, then its objects are unlinked: they stay in the app as they are, and the files in git are left alone |
| Several | **Change the usage**: `Change what platform is used for?` | One question, a section per type, confirmed with **Save the usage** |

The question also lists what stays in the app: the objects of the config seed, runners that [registered themselves](../runners/list.html#registration-in-database-mode) in database mode, and those waiting for approval. A message then says what each type took, for example `Credentials: 2 read in from its files, 3 written to the repository (waiting for Push), 1 replaced by git, 0 kept in this app.`

### What the pull output says

The repository's **Show last pull output** holds a line per type after git's own output.

```
Credentials: 1 created, 2 updated, 0 deleted, 5 unchanged, 1 refused
Refused connections.yaml#ops-api: password must be an ${ENV} reference: a secret is never written plain in git
Renamed prod-db to main-db (its secrets kept)
Not in git, their secrets kept from the database: smtp-login
Waiting runners.yaml#rte-lab: waits for the credential 'rte-lab' (credential), not there yet (read again when it is pulled)
```

An object kept in a repository shows **Repository: platform** on its page (its repository's name), the file of its entry in its tooltip. A save of it writes that file, and the repository's **Push** sends it to git.

---

## Secrets

Git never holds a plain secret: a secret field of an entry is only an `${ENV}` reference, resolved from the environment. Passwords, tokens, client secrets and keys are written as `${SEED_RTE_TOKEN}`, as in the [config seed](../seed/). An entry with a plain secret, or naming a variable that is not set, is refused and named in the pull output; so is a variable of the server itself (`DB_*`, `ACCESS_TOKEN_*`, `ENCRYPTION_*`, `ADMIN_*`, `METRICS_TOKEN`, `RTE_JOIN_TOKEN` …). A secret left out of an entry keeps the one in the app's database, and the app writes its own objects to git without their secrets.

A secret typed in the app for an object whose entry gives it as an `${ENV}` reference is refused: change the variable, or the entry in git. How to set the variables on each platform is on [Secrets from the environment](../secrets-from-the-environment.html).

---

## The designer and these files

The designer keeps out of the files the usage types own, so a form edit never changes a setting. It never lists, reads, writes nor deletes a file giving the key of a type its repository holds, nor the images such a file names. It also refuses to write a file whose content would give a type's key, and its forms load never reads such a file as a form.

---

## Every type, with an example

Each type's entries are in the config seed's format, so a seed item and a repository entry are interchangeable. [Every type, with an example](config-types.html) shows the YAML of each:

- [Categories, constants and roles](config-types.html#categories-constants-and-roles){: #categories-constants-and-roles}
- [Execution environments](config-types.html#execution-environments){: #execution-environments}
- [Schedules](config-types.html#schedules){: #schedules}
- [General](config-types.html#general){: #general}
- [Defaults, logo, icon, name and links](config-types.html#defaults-logo-icon-name-and-links){: #defaults-logo-icon-name-and-links}
- [Labels and announcements](config-types.html#labels-and-announcements){: #labels-and-announcements}
- [Disclaimer](config-types.html#disclaimer){: #disclaimer}
- [Users and groups](config-types.html#users-and-groups){: #users-and-groups}
- [Approval delegations](config-types.html#approval-delegations){: #approval-delegations}
- [LDAP and SSO](config-types.html#ldap-and-sso){: #ldap-and-sso}
- [Repositories](config-types.html#repositories){: #repositories}
- [Credentials, secret stores and databases](config-types.html#credentials-secret-stores-and-databases){: #credentials-secret-stores-and-databases}
- [Registries](config-types.html#registries){: #registries}
- [Runners](config-types.html#runners){: #runners}
- [Turned off](config-types.html#turned-off){: #turned-off}
- [SSH](config-types.html#ssh){: #ssh}
- [Notifications and syslog](config-types.html#notifications-and-syslog){: #notifications-and-syslog}
- [Chat assistant and MCP](config-types.html#chat-assistant-and-mcp){: #chat-assistant-and-mcp}
