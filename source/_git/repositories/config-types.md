---
layout: default
title: "Every type, with an example"
parent: Configuration in git
nav_order: 1
---

# Every type, with an example
{: .no_toc }

The YAML of each kind of setting a repository can hold
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

For admins: what to write under each key of [Configuration in git](config-as-code.html).

Each type's entries are in the config seed's format, so a seed item and a repository entry are interchangeable. The file names below are examples: any name and any folder would do.

---

## Categories, constants and roles

The categories and the roles are lists, the constants one map, each under its own key.

```yaml
# config/categories.yaml
controller_categories:
  - name: Default
    icon: bars
  - name: Storage
    icon: database
# config/constants.yaml
controller_constants:
  mail_domain: example.com
# config/roles.yaml
controller_roles:
  - name: admin
    groups:
      - local/admins
  - name: default
    groups: []
  - name: operators
    groups:
      - local/operators
    options:
      allowJobRelaunch: true
```

Each role is checked on its own: one that is not valid is refused alone, and the others are served. The roles may be spread over several files, served in the order of their files. See [Roles](roles.html), [Categories](categories.html) and [Constants](constants.html) for their fields.

---

## Execution environments

From 7.9.0 the execution environments are a `runner_execution_environments:` list, in as many repositories as the teams like.

```yaml
# rte-netapp/execution_environment.yaml
runner_execution_environments:
  - name: rte-netapp
    description: NetApp playbooks of the storage team
    ansible_collections:
      - name: netapp.ontap
    python_packages:
      - netapp-lib
    registry:
      name: ghcr
```

The Designer makes each one in a folder of its own. A name is unique across the repositories: two of a name are both named in an error, and neither is built. See [The definition](../rte/designer.html#the-definition) for every key.

---

## Schedules

The schedules are a `controller_schedules:` list, each entry naming the form it runs and timed by exactly one of `cron`, `rrule` or `one_time_run`.

```yaml
controller_schedules:
  - name: Nightly cleanup
    form: Cleanup
    rrule: DTSTART;TZID=Europe/Brussels:20261201T020000 RRULE:FREQ=DAILY;INTERVAL=1
    extra_data:
      retention_days: 14
  - name: Workday backup
    form: Backup
    cron: '30 22 * * 1-5'
```

The "Run later" jobs users plan stay in the app. See [Timing and end](../jobs/schedules/timing.html) for the timings and the prompts.

---

## General

The **General** settings are one map, by their environment variable names in lower case. Those of the **Jobs** and **Security** pages are among them.

```yaml
controller_general:
  job_retention_days: 30
  log_level: info
  metrics_token: ${AF_METRICS_TOKEN}
```

Only the variables these pages change are taken; a key in upper case, or a variable set in the real environment, is refused. So are the variables that decide what the server runs, reads or trusts, which only the pages change: the `*_COMMAND` and `*_PATH` ones, `DB_*`, `HTTPS*`, `PORT`, `ENABLE_CONFIG_IN_DATABASE`, `USE_YTT`, `YTT_*`, `EXPRESSION_SANITIZER`, `CONTENT_SECURITY_POLICY`, `REST_ALLOWED_HOSTS`, `REST_DENIED_HOSTS`, `REST_IGNORE_CERTS`, `TRUST_PROXY` and the Microsoft sign-in's `ENTRA_AUTHORITY_URI`, `ENTRA_GRAPH_URI`, `AZURE_AUTHORITY_URI` and `AZURE_GRAPH_URI`. A variable whose name ends in `_PASSWORD`, `_PASSPHRASE`, `_SECRET`, `_SECRET_PREVIOUS` or `_TOKEN` is only an `${ENV}` reference, to a variable of another name: `${METRICS_TOKEN}` itself is the server's own, and is refused.

From 7.14.0 a variable the app no longer reads, such as `jobs_list_size`, is passed over instead of refused. The rest of the file is applied, and a `Deprecated` line of the pull output names it (see [the variables no longer read](../upgrading/#from-713-to-714)).

---

## Defaults, logo, icon, name and links

The Appearance pages are one map each, holding what the page saves.

```yaml
# branding.yaml, its images in the assets folder beside it
controller_defaults:
  default_theme: dark
  default_theme_color: "#198754"
  default_forms_view: tiles
  default_menu_width: 21
  default_timezone: Europe/Brussels
  default_date_format: DD/MM/YYYY
  default_language: fr
controller_logo:
  logo: assets/logo.png
controller_icon:
  icon: assets/icon.svg
controller_name:
  app_name: ACME Automation
controller_links:
  show_observability: true    # from 7.14.0
  show_designer: true
  header_links:
    - id: docs
      label: Docs
      url: https://docs.example.com
      icon: book
      newTab: true
```

The logo and the icon are images of the repository, named relative to the file naming them. A field the config seed declares stays the seed's.

---

## Labels and announcements

The labels and the announcements are lists of entries, each found by its name.

```yaml
controller_labels:
  - name: Production
    color: red
    enabled: true
    position: 1
controller_announcements:
  - name: Maintenance
    message: The app is down on Sunday from 8 to 10.
    level: warning
    start_at: 2030-01-06T08:00:00Z
    end_at: 2030-01-06T10:00:00Z
```

An announcement whose end is already past is not imported, said on a `Not imported` line of the pull output.

---

## Disclaimer

The disclaimer is a list of versions, each found by its `version`, one of them enabled at most.

```yaml
controller_disclaimer:
  - version: 2
    title: Terms of use
    text: Use this tool for your own team's systems only.
    checkbox_label: I agree
    enabled: true
    ask_again: true
```

A changed text from git corrects that version; `ask_again: true` asks everyone who accepted it again. Who accepted what is never in git.

---

## Users and groups

A group's entry lists its local members; a user's entry says nothing of its groups.

```yaml
controller_groups:
  - name: operators
    description: Run the daily forms
    users:
      - alice
      - bob
controller_users:
  - username: alice
    email: alice@example.com
  - username: bob
    email: bob@example.com
    password: ${BOB_PASSWORD}
  - username: jdoe
    type: ldap
    blocked: true
    description: Left on 2026-10-31
```

A local user's `password` is only an `${ENV}` reference, hashed when read. An external user (`ldap`, `entraid`, `oidc`) gives only its `description` and `blocked`. The built-in admin is never read from nor written to git.

A new local user needs a group: its entry is refused until a group's entry lists it in `users`. Removing the entry of a blocked external user lifts the block: they can sign in again, so keep the entry of a leaver.

---

## Approval delegations

From 7.12.0 the [approval delegations](../profile/approvals/managing.html) are a `controller_approval_delegations:` list: a user's approvals go to a user, a group or a role from the first day to the last, both included.

```yaml
controller_approval_delegations:
  - user: ldap/maria
    delegate_to: ldap/john
    start: 2026-12-24
    end: 2027-01-06
    comment: Christmas holidays

  - user: ldap/tom
    delegate_type: group
    delegate_to: ldap/DBAs
    start: 2027-02-01
    end: 2027-02-14
```

`delegate_type` is `user`, `group` or `role`, `user` when left out, and says what `delegate_to` names.

---

## LDAP and SSO

The LDAP directories and the SSO providers are lists, each naming the credential it signs in with.

```yaml
controller_ldap:
  - name: main
    server: ldap.example.com
    credential: ldap-bind
    position: 1
controller_sso:
  - name: corp
    provider: entraid
    credential: corp-client
    enable: true
  - name: portal
    provider: jwt
    issuer: https://keycloak.example.com/realms/example
    audience: ansibleforms-api
    username_claim: preferred_username
    groups_claim: groups
    enable: true
```

The entry named `main` is the main directory, which is never renamed nor deleted. `position` keeps the lookup order, and `domains` the directory's sign-in domains.

A `provider` is one of three, and `auto_login: true` on one entry skips the login page for it:

| `provider` | What it is | Enabled at once |
|---|---|---|
| `entraid` | [Microsoft Entra ID](../authentication/entra-id.html) | one |
| `oidc` | [OIDC](../authentication/oidc.html) | one |
| `jwt` | [JWT Authentication](../authentication/jwt.html), for the API only, from 7.10.0; it has no credential | several |

---

## Repositories

A repository may hold the other repositories, in the format of the config seed's `repositories:` items.

```yaml
controller_repositories:
  - name: forms
    uri: https://git.example.com/forms.git
    branch: main
    credential: git-bot
    use_for_forms: true
    cron: "*/15 * * * *"
```

The repository holding them is never in its own files, an entry never sets `use_for_repositories`, and a user or a token in the `uri` is refused: name a credential instead. An entry removed deletes its repository, unless it has changes not pushed yet. When no file gives `controller_repositories:` any more, the repositories stay in the app, unlinked. A usage another repository already holds is refused, and the rest of the entry applied.

---

## Credentials, secret stores and databases

The credentials are read first, then everything that names one of them.

```yaml
controller_credentials:
  - name: git-bot
    credential_type: git
    user: bot
    password: ${GIT_BOT_TOKEN}
  - name: cmdb-login
    credential_type: database
    db_type: mysql
    host: db.example.com
    port: 3306
    user: svc_forms
    password: ${CMDB_PASSWORD}
controller_secret_stores:
  - name: vault
    type: vault
    credential: vault-login
controller_databases:
  - name: cmdb
    description: The CMDB
    credential: cmdb-login
```

Removing a credential's entry while something still uses it is refused, said in the pull output.

---

## Registries

From 7.9.0 the [registries](../registries.html) are a `controller_registries:` list, each naming its credential, of type registry.

```yaml
controller_registries:
  - name: ghcr
    description: The team's images
    url: ghcr.io/myorg
    credential: ghcr-login
  - name: lab
    url: registry.lab.example.com:5000
    tls_verify: false
```

A registry's `url` is its host, with its port and path if any. Its `credential` is left out for a public registry, and `tls_verify` is on unless said. An entry still named by an execution environment (`registry: { name: ghcr }`) cannot be removed.

---

## Runners

A runner names its credential, of the runner's type, and waits while it is missing.

```yaml
controller_runners:
  - name: rte-main
    type: rte
    rte_mode: outbound
    credential: rte-main
    rte_max_jobs: 4
    is_default: true
    enabled: true
```

A runner that [registered itself](../runners/list.html#registration-in-database-mode) in database mode, or one waiting for approval, stays in the app.

---

## Turned off

From 7.9.0 an entry of a repository, a credential, a secret store, a database or a registry that is turned off says `enabled: false`.

The app writes it only for one that is off, and an entry without it is on. See [Turning a repository off](adding.html#turning-a-repository-off) and [Turning a credential off](../credentials.html#turning-a-credential-off).

---

## SSH

The app's SSH key and the hosts it trusts are one map, read right after the repositories, before they are cloned.

```yaml
controller_ssh:
  private_key: ${SSH_PRIVATE_KEY}
  known_hosts:
    - git.example.com ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIOMqqnkVzrm0SdG6UOoqKLsabgH5C9okWi0dh2l9GKJl
```

`private_key` is only an `${ENV}` reference, never written to git: left out, the app keeps its own. `known_hosts` holds one known_hosts line per server, and an empty list clears them.

---

## Notifications and syslog

The notification channels, the syslog servers and, from 7.13.0, the trace collectors are lists of entries; a Slack app, from 7.12.0, names a credential for each of its two tokens.

```yaml
controller_notifications:
  - name: mail
    type: mail
    credential: smtp-login
    from_address: ansibleforms@example.com
    is_active: true
  - name: ops-slack
    type: slack
    webhook_url: ${SLACK_WEBHOOK}
  - name: dba-slack                    # a Slack app: approvals are answered in Slack
    type: slack
    delivery: app
    chat_id: C0123456789
    token_credential: slack-bot
    app_token_credential: slack-app
controller_syslog:
  - name: siem
    host: siem.example.com
    port: 6514
    protocol: tls4
    receives: audit
controller_tracing:                    # the collectors of Connections > Tracing
  - name: tempo
    url: https://tempo.example.com:4318
    credential: tempo-login            # a credential of type tracing
    sample_percent: 50
```

---

## Chat assistant and MCP

The chat assistant and the MCP settings are one map each.

```yaml
controller_chat_assistant:
  enable_chat: true
  provider: openai
  model: gpt-5
  api_key: ${CHAT_API_KEY}
  allow_job_status: false
controller_mcp:
  enable_mcp: true
  mcp_read_only: true
  mcp_chat_forms_only: false
```

`enable_chat` and the MCP keys are environment variable names in lower case. A variable set in the real environment is never written, and a map giving it is refused. `api_key` is only an `${ENV}` reference, or left out. A file that changes the chat's provider, address or certificate check without giving its key or credential clears the stored ones, so the key never goes to another server.
