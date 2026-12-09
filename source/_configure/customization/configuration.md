---
layout: default
title: Configuration
parent: Environment Variables
nav_order: 5
---

# Configuration
{: .no_toc }

The config seed, where the Designer's content is kept, git and ytt
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Change these to declare the configuration in a config seed, and to use git or ytt templates.

---

## Example

Apply a mounted config seed and check it every five minutes. In `docker-compose.yml`:

```yaml
    environment:
      - CONFIG_SEED_PATH=/seed/seed.yaml
      - "CONFIG_SEED_RELOAD_CRON=*/5 * * * *"
      - ALLOW_ENV_EDIT=0              # the environment is declared here, not on the settings pages
    volumes:
      - ./seed:/seed:ro
```

An invalid seed stops the server from starting. See [Config seed](../seed/) for the file format.

---

## Where the Designer's content is kept

Since 7.11.0 the Designer's content is kept in the database: the forms, the roles, the categories, the constants, the workflows, the vars files, the inventories and the execution environments. The playbooks stay files, in [`ANSIBLE_PATH`](paths.html#env_ANSIBLE_PATH) or a repository's working tree.

| Content | Where it comes from |
|---|---|
| A repository's files | Its working tree, read into the database after every clone, pull and push. A save in the Designer writes the file into the working tree as well, so **Push** commits it |
| Local files | The database only. Each keeps its last ten versions, and the Designer's **Restore** puts them back from a backup |

The local inventories and vars files are also written to [`INVENTORY_PATH`](paths.html#env_INVENTORY_PATH) and [`VARS_FILES_PATH`](paths.html#env_VARS_FILES_PATH) on every change, for a runner that shares the app's files and a playbook that reads one by its path.

### Upgrading to 7.11.0
{: .no_toc }

The first start of 7.11.0 imports the content of before once, after the upgrade's backup:

1. The base configuration, its database copy when it was kept there, else a forms repository's `config.yaml`, else the file at `CONFIG_PATH`: its roles, categories and constants become local files `roles.yaml`, `categories.yaml` and `constants.yaml`, unless a repository already gives that key.
2. The local folders: `FORMS_FOLDER_PATH` (when no repository is used for forms), `VARS_FILES_PATH`, `INVENTORY_PATH`, `WORKFLOWS_PATH`, `CATEGORIES_PATH` and `CONSTANTS_PATH`.
3. The forms waiting in `FORMS_STAGING_PATH`, moved into the first forms repository.

Nothing on disk is deleted, and the import does not run again. `CONFIG_PATH`, `ENABLE_CONFIG_IN_DATABASE`, `FORMS_FOLDER_PATH`, `FORMS_STAGING_PATH`, `WORKFLOWS_PATH`, `CATEGORIES_PATH`, `CONSTANTS_PATH` and `OLD_BACKUP_DAYS` are deprecated: the server logs a warning at its start while one is set, and they go in 8.0. Settings > General has no **Configuration** tab any more; **Config seed file** is on its **Server** tab.

`GET /api/v2/settings/config` still returns the roles as `config_yaml`, for Settings > Roles; `PUT /api/v2/settings/importConfig`, `PUT /api/v2/settings/exportConfig` and `GET /api/v2/config/mode` answer `410 Gone`.

---

## Variables

Every variable of this group, with its type, default and description:

{% include env_vars_table.html group="configuration" %}
