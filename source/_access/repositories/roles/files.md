---
layout: default
title: Where roles are kept
parent: Roles
nav_order: 6
---

# Where roles are kept
{: .no_toc }

In a git repository, or in a local folder
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

For admins who keep the roles in files: where they go, and how they are checked.

---

## The roles in a repository

The roles are a list under `controller_roles:`, read from the repository with the **Roles** usage type, one repository at most.

```yaml
# roles.yaml
controller_roles:
  - name: admin
    groups:
      - local/admins
      - ldap/Domain Admins
  - name: operators
    description: Run the daily forms
    groups:
      - local/operators
      - entraid/6f1c2a4e-0b7d-4c55-9a1e-3d2f8b7c9e10
    users:
      - ldap/jdoe
    runners:
      - rte-main
    options:
      allowJobRelaunch: true
  - name: default
    groups: []
    options:
      showDebugButtons: false
```

The **Roles** usage type is under **Access** in a repository's **Usage** step (see [The usage types](../config-as-code.html#the-usage-types)). Any YAML file of the repository, of any name and in any folder, that gives `controller_roles:` at its top level holds roles: one file may hold them all, or they may be spread over several, served in the order of their files. A role is found by its name, so it is given once, in one file.

---

## How the file is checked

Each role is checked on its own: one that is not valid is refused alone, its last version read served meanwhile, and the others are served. A role that names a local group or user, a runner or a secret store that is not there is served as it is, and the name is said on the repository's page and in its pull output, so a typo does not go unnoticed. The `admin` and the `default` role are always there: one that a pull no longer gives keeps its last version, else `admin` holds `local/admins` and `default` nothing more than the app's defaults.

---

## Without a repository

Without a repository for them, the roles are files of the local folder [`ROLES_PATH`](../../customization/paths.html#env_ROLES_PATH) from 7.11.0, in the same format and checked the same way, edited on the **Roles** page. From 7.12.0 a new installation starts with a `roles.yaml` there, holding the `admin` and `default` roles. The roles of `config.yaml`, deprecated, move into its `roles.yaml` on the start (see [Where the roles, categories and constants are kept](../../customization/configuration.html#where-the-roles-categories-and-constants-are-kept)). Turning on **Roles** for a repository writes them to it, waiting for its **Push** (see [Turning a usage on or off](../config-as-code.html#turning-a-usage-on-or-off)).
