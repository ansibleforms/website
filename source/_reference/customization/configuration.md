---
layout: default
title: Configuration
parent: Environment variables
nav_order: 5
---

# Configuration
{: .no_toc }

The config seed, where the configuration is kept, git and ytt
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Change these to decide where the configuration comes from: a config seed, the database, git or ytt templates.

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

## Where the roles, categories and constants are kept

Each of the roles, the categories and the constants is read from files of its own, in this order:

1. The repository with the **Roles**, **Categories** or **Constants** usage type: its files giving `controller_roles:`, `controller_categories:` or `controller_constants:`, else the combined file of before at its root (deprecated).
2. Otherwise, the files of its local folder giving that key: [`ROLES_PATH`](paths.html#env_ROLES_PATH), [`CATEGORIES_PATH`](paths.html#env_CATEGORIES_PATH) or [`CONSTANTS_PATH`](paths.html#env_CONSTANTS_PATH).
3. Otherwise, what is left in `config.yaml` (deprecated, see below).

See [Configuration in git](../repositories/config-as-code.html#roles-categories-and-constants), [Roles](../repositories/roles.html), [Categories](../repositories/categories.html) and [Constants](../repositories/constants.html).

### config.yaml is deprecated
{: .no_toc }

Since 7.11.0 `config.yaml` is deprecated, and it is no longer read in 8.0. On the start, after a restore point, the app moves its `roles:`, `categories:` and `constants:` into `roles.yaml` of `ROLES_PATH`, `categories.yaml` of `CATEGORIES_PATH` and `constants.yaml` of `CONSTANTS_PATH`, their comments kept. It does the same with the copy kept in the database by [`ENABLE_CONFIG_IN_DATABASE`](#env_ENABLE_CONFIG_IN_DATABASE). A key is moved only while no repository holds it and its folder has no file giving it yet.

What cannot move stays in `config.yaml` and is read from it until 8.0, said in the server log: a ytt template, or a file the app cannot write, such as one mounted from a ConfigMap. Move such keys into files of their own by hand, or into a repository used for them.

`CONFIG_PATH` and `ENABLE_CONFIG_IN_DATABASE` log a warning at the start while they are set, and so does each call of `PUT /api/v2/settings/importConfig` and `PUT /api/v2/settings/exportConfig`. **Settings > System > General** has no **Configuration** tab any more: the **Config seed file** shows on its **Server** tab, the one it opens on.

---

## Variables

Every variable of this group, with its type, default and description:

{% include env_vars_table.html group="configuration" %}
