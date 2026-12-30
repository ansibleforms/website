---
layout: default
title: "示例"
parent: "配置种子"
nav_order: 1
translated_from: f2c1e6b975405e8b44de2f28a1a07485f1c61c5d
---

# 示例
{: .no_toc }

一个完整的种子文件，逐部分说明
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## 文件

下面的种子文件声明了除已弃用的 `awx` 之外的所有部分。密钥来自 `${SEED_AWX_TOKEN}` 这样的环境变量，各部分使用 7.8.0 的名称（参见 [已重命名的部分](./#renamed-sections)）：

```yaml
version: 1

runners:
  items:
    - name: rte01
      type: rte                  # rte (AnsibleForms), awx, semaphore, rundeck or jenkins
      rte_mode: inbound          # an AnsibleForms runner's RTE_MODE: outbound, inbound or database (deprecated, the default)
      credential: rte01          # a credential of the credentials section, of the runner's type
      is_default: true           # playbook forms that name no runner run here
    - name: tower
      type: awx
      credential: tower
      is_default: true           # one default per type
      enabled: true              # false: no job goes to it; left as it is when not declared

secret_stores:
  items:
    - name: vault
      type: vault
      credential: vault-login    # a vault credential of the credentials section: the store's address and token

credentials:
  items:
    - name: vault-login
      credential_type: vault     # how the secret store vault logs in, and where
      url: https://vault.example.com:8200
      password: ${SEED_VAULT_TOKEN}   # the Vault token
    - name: rte01
      credential_type: rte       # an AnsibleForms runner's token, and its address unless it is outbound
      url: http://rte01.example.com:8000
      password: ${SEED_RTE_TOKEN}   # the RTE_TOKEN of that runner
    - name: tower
      credential_type: awx       # also aap, ascender, semaphore, rundeck, jenkins
      url: https://tower.example.com
      password: ${SEED_AWX_TOKEN}
    - name: production-db
      user: svc_forms
      password: ${SEED_DB_PW}
      host: db.example.com
      port: 3306
      db_type: mysql
      credential_type: database
    - name: ontap-rest
      credential_type: userpass   # a user and password for a REST API, the default
      user: svc_forms
      password: ${SEED_ONTAP_PW}
    - name: smtp-login
      credential_type: smtp      # a mail server and its login: host is required
      host: smtp.example.com
      port: 587
      secure: false              # true: Use TLS to the mail server
      user: svc_forms            # leave user and password out for a relay
      password: ${SEED_SMTP_PW}
    - name: m365-mail
      credential_type: entraid   # an app registration, to send through Microsoft 365 (from 7.6.0)
      tenant_id: ${SEED_M365_TENANT}
      user: ${SEED_M365_CLIENT_ID}    # the client ID
      password: ${SEED_M365_SECRET}   # the client secret ; or client_cert and client_key
    - name: slack-bot
      credential_type: api       # 一个令牌，作为其密码
      password: ${SEED_SLACK_BOT_TOKEN}
    - name: slack-app
      credential_type: api
      password: ${SEED_SLACK_APP_TOKEN}
    - name: ghcr-login
      credential_type: registry  # a container registry's login, without an address (from 7.9.0)
      user: af-bot
      password: ${SEED_GHCR_TOKEN}   # its password or token
    - name: tempo-login
      credential_type: tracing   # a trace collector's token (from 7.13.0)
      password: ${SEED_TEMPO_TOKEN}

registries:                      # from 7.9.0
  items:
    - name: ghcr                 # the name an execution environment's registry gives
      url: ghcr.io/myorg         # its host, with its port and path if any; https only
      credential: ghcr-login     # a credential of type registry; none for a public registry
      tls_verify: true           # false for a self-signed certificate

databases:                       # from 7.5.0
  items:
    - name: production-db        # the name a field's dbConfig gives
      description: The CMDB
      credential: production-db  # a credential of the credentials section, of type database
      enabled: true              # from 7.9.0, false: no form queries it

sso:                             # oauth2 before 7.8.0
  items:
    - name: corp
      provider: entraid          # entraid（Microsoft Entra ID，7.8.0 之前为 azuread）、oidc 或 jwt
      tenant_id: ${SEED_ENTRA_TENANT}
      client_id: ${SEED_ENTRA_CLIENT_ID}
      client_secret: ${SEED_ENTRA_SECRET}   # or credential: an entraid credential
      enable: true
      auto_login: false          # true：登录页面直接转到该提供商，最多一个提供商
    - name: portal               # 从 7.10.0 起：使用该颁发者令牌的 API 调用，没有登录按钮
      provider: jwt
      issuer: https://keycloak.example.com/realms/example
      audience: ansibleforms-api
      username_claim: preferred_username   # 省略时为 email
      groups_claim: groups
      enable: true

repositories:
  prune: true
  items:
    - name: forms
      uri: https://git.example.com/forms.git
      branch: main
      path: prod                 # from 7.10.0: the folder read as its root; none: the whole repository
      use_for_forms: true
      use_for_roles: true        # since 7.8.0, with use_for_categories and use_for_constants
      use_for_categories: true   # instead of use_for_config
      use_for_constants: true
      rebase_on_start: true

syslog:                          # syslog_servers before 7.8.0
  items:
    - name: siem
      host: siem.example.com
      port: 6514
      protocol: tls4             # udp4 (default), udp6, tcp4, tcp6, tls4, tls6, unix, unix-connect
      type: "5424"               # BSD (default) or 5424
      receives: audit            # log, audit or both (default)
      enabled: true
    - name: syslog
      host: syslog.example.com
      level: notice              # the lowest level of the server log it gets (info by default)
      receives: log

tracing:                         # from 7.13.0
  items:
    - name: tempo
      url: https://tempo.example.com:4318   # the collector's OTLP/HTTP address
      credential: tempo-login    # a tracing credential ; none for a collector without a token
      service_name: ansibleforms # the name its traces are listed under
      sample_percent: 50         # the share of the jobs it gets, 1 to 100 (100 by default)
      enabled: true

notifications:                   # notification_channels before 7.8.0
  items:
    - name: mail
      type: mail                 # mail, slack, teams, telegram or webhook
      credential: smtp-login     # an smtp credential: the server, port, TLS and login it sends with
      from_address: ansibleforms@example.com
      is_active: true            # the mail channel the application sends its mail with
    - name: relay
      type: mail                 # no credential (from 7.6.0): its own server, sent without a login
      server: relay.example.com
      port: 25
      secure: false
      from_address: ansibleforms@example.com
    - name: m365
      type: mail
      credential: m365-mail      # an entraid credential: mail through Microsoft 365
      send_through: graph        # graph (the default) or smtp
      from_address: noreply@example.com
    - name: ops-slack
      type: slack
      webhook_url: ${SEED_SLACK_WEBHOOK}
    - name: dba-slack            # 从 7.12.0 起：一个 Slack 应用，在 Slack 中答复审批
      type: slack
      delivery: app              # webhook（默认）或 app
      chat_id: C0123456789       # 频道的 ID
      token_credential: slack-bot       # 一个 api 凭据：机器人令牌
      app_token_credential: slack-app   # 一个 api 凭据：应用级令牌

labels:
  items:
    - name: Production           # the text of a label beside the header's logo, 40 characters at most
      color: red                 # blue, green, amber, orange, red or grey
      enabled: true
      position: 1                # its place among the labels, lowest first

# ldap is a single-row section, so EVERY field must be declared : see "Single-row
# sections are all or nothing" on Managed objects. Empty is a perfectly good value.
ldap:
  server: ldap.example.com
  port: 389
  ignore_certs: false
  enable_tls: false
  cert: ""
  ca_bundle: ""
  bind_user_dn: cn=bind,dc=example,dc=com
  bind_user_pw: ${SEED_LDAP_PW}
  search_base: dc=example,dc=com
  username_attribute: uid
  groups_attribute: memberOf
  enable: true
  groups_search_base: ""
  group_class: ""
  group_member_attribute: ""
  group_member_user_attribute: ""
  mail_attribute: mail
  groupfilter: ""            # optional

settings:
  url: https://forms.example.com   # the only key it needs from 7.6.0

chat_assistant:              # the chat assistant's model provider ; chat before 7.8.0
  provider: anthropic        # see below, or "" (chat off)
  api_key: ${SEED_CHAT_API_KEY}   # or "" with credential: an api credential (since 7.8.0)
  base_url: ""               # empty for the provider default ; azure and custom need one
  model: claude-opus-5-5
  max_turns: 20
  max_tool_rounds: 6
  timeout_seconds: 60
  allow_job_status: true
  # optional - for a proxy or a vendor with its own ways
  auth_type: ""              # "" (provider default) | bearer | api-key | x-api-key | none
  api_version: ""            # e.g. 2024-10-21 for Azure OpenAI
  request_user: ""           # sent as user, e.g. for a proxy that requires one
  ignore_certs: false        # true skips the certificate check (a self-signed proxy) - insecure
  extra_headers:             # a mapping of extra request headers
    X-Org: ops

# since 7.8.0 : made or changed at each apply, never deleted
groups:
  items:
    - name: operators
      description: Run the day-to-day forms
      users:                 # its members : usernames of local users
        - alice

users:
  items:
    - username: alice        # a local user (type: local, the default)
      email: alice@example.com
      password: ${SEED_ALICE_PW}
    - username: jdoe
      type: ldap             # ldap, entraid or oidc : only description and blocked
      blocked: true
      description: Left on 2026-10-31

# since 7.12.0 : made or changed at each apply, never deleted
approval_delegations:
  items:
    - user: ldap/maria       # whose approvals, as <type>/<username>
      delegate_type: user    # user, group or role ; user when left out
      delegate_to: alice     # to whom ; a bare name is a local user
      start: 2026-12-24      # the first and the last day, both included
      end: 2027-01-06
      comment: Christmas holidays

# since 7.8.0 : each declared field read only on its Settings page
defaults:
  default_theme: dark        # system, light or dark
  default_language: fr
  default_timezone: Europe/Brussels
  default_date_format: DD/MM/YYYY
  default_forms_view: tiles
  default_menu_width: 21      # rem, 16 to 32

logo:
  logo: images/logo.png      # relative to the seed file ; "" restores the bundled one

icon:
  icon: images/icon.svg

name:
  app_name: ACME Automation

links:
  show_observability: true    # from 7.14.0
  show_designer: true
  header_links:
    - id: docs
      label: Docs
      url: https://docs.example.com
      icon: book
      newTab: true

mcp:                         # environment variable names in lower case
  enable_mcp: true
  mcp_read_only: true
  mcp_chat_forms_only: false

# since 7.8.0 : made or changed at each apply, never read only
announcements:
  items:
    - name: Maintenance
      message: The app is down on Sunday from 8 to 10.
      level: warning           # info, warning or danger
      start_at: 2030-01-06T08:00:00Z
      end_at: 2030-01-06T10:00:00Z

disclaimer:
  items:
    - version: 2
      title: Terms of use
      text: Use this tool for your own team's systems only.
      checkbox_label: I agree
      enabled: true          # the version in force, one at most
      ask_again: true        # a changed text asks everyone who accepted it again

ssh:
  private_key: ${SEED_SSH_PRIVATE_KEY}
  known_hosts:               # one known_hosts line each ; [] clears them
    - git.example.com ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIOMqqnkVzrm0SdG6UOoqKLsabgH5C9okWi0dh2l9GKJl
```

下面各节说明那些仅靠注释不够清楚的部分。

---

## 运行器

从 7.3.0 起，运行器使用其类型的凭据登录，该凭据在 `url` 中保存其服务器的地址。自带 `token`，或 `username` 和 `password` 的运行器仍然有效：种子会记录一条警告，并将它们转换为这样一个以运行器命名的凭据。引用 `api` 或 `userpass` 凭据的运行器也仍然有效，同样会有警告：请改为将该凭据设为运行器的类型。两者都自 7.3.0 起弃用，并将在 8.0.0 中移除。没有 `rte_mode` 的 AnsibleForms 运行器处于数据库模式，已弃用（参见 [模式](../rte/modes.html)）。`enabled: false` 的运行器不会接收任何作业，即使它是该类型的默认运行器（参见 [默认与已启用](../runners/list.html#default-and-enabled)）；没有 `enabled` 时，种子会保持其现状。

除了 `name`、`type`、`description`、`credential`、`is_default` 和 `enabled` 之外，运行器项还接受以下键：

| 键 | 设置的内容 |
|---|---|
| `rte_mode` | AnsibleForms 运行器的模式：`outbound`、`inbound` 或 `database`（已弃用，默认值） |
| `rte_max_jobs` | 套接字模式运行器的 **最大并发作业数**，`0` 到 `10000`（`0`：不限制） |
| `rte_cache_mb` | 其 **作业文件缓存**，单位为 MB，`0` 到 `1048576`（`0` 表示不保留） |
| `rte_files` | 其 **作业文件**：`transfer` 或 `local` |
| `rte_drain_seconds` | 其 **停止时的等待时间**，单位为秒，`0` 到 `86400` |
| `rte_default_image` | 从 7.9.0 起，AnsibleForms 运行器的[默认镜像](../runners/runner-page.html#the-settings-tab)：表单未指定镜像时，其作业在该镜像中运行 |
| `flavour` | 属于 AAP 或 Ascender 的 `awx` 运行器：`aap` 或 `ascender`；AWX 不设置 |
| `project` | Semaphore 运行器的项目 ID、Rundeck 运行器的项目名称、Jenkins 运行器的文件夹 |
| `uri`、`ignore_certs`、`ca_bundle` | 7.3.0 之前运行器自己的地址和 TLS：仅在其凭据中没有 `url` 时使用 |

这四项 `rte_*` 设置就是运行器页面“设置”选项卡上的设置（参见 [设置选项卡](../runners/runner-page.html#the-settings-tab)）：它们优先于运行器上设置的同名变量，数据库模式的运行器会忽略它们。超出范围的值会导致种子验证失败。

数据库模式的 [Node 运行器](../rte/run.html)可能会在种子应用之前自行注册。当种子中 AnsibleForms 运行器的 `uri` 与这样一个运行器注册时使用的地址相同时，它会 **接管** 那一行：它采用声明的名称和字段，运行器不再应答时 worker 也不会再删除它，从而不会为同一个运行器出现第二个条目。

从 7.5.0 起，`databases` 部分声明表单查询的 [数据库](../databases.html)。每一项有一个 `name`、一个类型为数据库的 `credential` 和可选的 `description`；种子在凭据之后应用它，并拒绝其他类型的凭据。

从 7.9.0 起，`registries` 部分声明执行环境推送到的[镜像仓库](../registries.html)。每一项有一个 `name` 和一个 `url`，以及可选的 `description`、类型为 registry 的 `credential` 和 `tls_verify`（除非另行说明，否则开启）；种子在凭据之后应用它，并拒绝其他类型的凭据。

从 7.9.0 起，仓库、凭据、密钥库、数据库和镜像仓库可用 `enabled: false` 关闭：保留，但不使用（参见[停用仓库](../repositories/adding.html#turning-a-repository-off)）。没有 `enabled` 的新对象为开启。

---

## 密钥库、凭据和通知

除上述文件中的键之外，这些部分的项还接受应用中对应页面的键：

| 部分 | 键 | 设置的内容 |
|---|---|---|
| `secret_stores` | `type` | `vault`（HashiCorp Vault）或 `cyberark_ccp`（CyberArk） |
| | `namespace`, `kv_version`, `default_mount` | Vault 的命名空间、KV 版本（`1` 或 `2`）和默认挂载点 |
| | `cache_ttl_seconds`, `extra` | 密钥的缓存时间（默认 60），以及密钥库的额外选项（一个映射） |
| | `url`, `token`, `app_id`, `client_cert`, `client_key`, `ignore_certs`, `ca_bundle` | 未指定 `credential` 的密钥库的地址和登录信息 |
| `credentials` | `secret_store`, `secret_ref` | 从中读取用户和密码的[密钥库](../secret-stores/)，以及其中的引用 |
| | `tenant_id`, `issuer`, `redirect_uri` | `entraid` 凭据的租户、`oidc` 凭据的颁发者，以及两者的重定向 URI |
| | `client_cert`, `client_key`, `key_passphrase` | 客户端证书及其私钥；`ssh` 或 `signing_key` 凭据的私钥就是其 `client_key`，并带有其密码短语 |
| | `url`, `ignore_certs`, `ca_bundle` | 运行器或密钥库的凭据所登录的地址，及其 TLS |
| | `token_header` | 发送 `tracing` 凭据的令牌所用的标头 |
| `notifications` | `chat_id`, `token_credential`, `api_url` | `telegram` 通道的聊天、机器人令牌和 Bot API 地址；Slack 应用的也是如此 |
| | `url`, `method`, `headers`, `payload`, `verify_tls` | `webhook` 通道的地址、`POST` 或 `PUT`、标头和正文（两者均为文本形式的 JSON），以及证书检查 |

其中的机密是 `${ENV}` 引用，与文件中一样。

---

## SSO

`sso` 部分（7.8.0 之前为 `oauth2`）声明 [SSO 提供商](../authentication/)，每个提供商都有其客户端：一个 `client_id` 和 `client_secret`，或凭据部分中的一个 `credential`。自 7.8.0 起，Microsoft Entra ID 写作 `provider: entraid`，与仓库中的写法相同。它以前的名称 `provider: azuread` 仍会被同样读取，但自 7.8.0 起弃用，并将在 8 中移除，服务器日志中会有警告。提供商的种类如下：

| `provider` | 它需要什么 | `enable: true` |
|---|---|---|
| `entraid`, `oidc` | 其客户端，如上所述 | 每种最多在一个上开启 |
| `jwt`，从 7.10.0 起 | `issuer` 和 `audience`，没有客户端：它在 API 中接受该颁发者的令牌（参见 [JWT 身份验证](../authentication/jwt.html)） | 可按需在任意多个上开启 |

在某个提供商上设置 `auto_login: true` 会为它跳过登录页面。

---

## 仓库

仓库项包含 `name`、`uri`、可选的 `branch`（省略时为远程的默认分支）、`credential`、`rebase_on_start`、拉取计划 `cron`，以及每种用途类型的一个 `use_for_*` 标志：应用从该仓库读取的内容。从 7.10.0 起，可选的 `path` 把仓库的一个文件夹作为根目录读取，例如 `prod` 或 `envs/prod` ：多个实例可以共享一个仓库和一个分支，各自读取自己的文件夹。它是相对路径，不能含 `..` 、 `//` 或以 `/` 开头，否则种子会被拒绝。参见[一个文件夹作为根目录](../repositories/adding.html#one-folder-as-the-root)。

自 7.8.0 起，每种用途类型都有自己的标志。`use_for_forms`、`use_for_playbooks`、`use_for_workflows` 和 `use_for_inventories` 以前就有，其余都是新的：

| 类别 | 标志 |
|---|---|
| 设计器 | `use_for_categories`、`use_for_constants`、`use_for_forms`、`use_for_inventories`、`use_for_playbooks`、`use_for_workflows`、`use_for_rte`（自 7.9.0 起） |
| 作业 | `use_for_schedules` |
| 系统 | `use_for_general` |
| 外观 | `use_for_defaults`、`use_for_logo`、`use_for_icon`、`use_for_name`、`use_for_links`、`use_for_labels`、`use_for_announcements` |
| 访问 | `use_for_disclaimer`、`use_for_users`、`use_for_groups`、`use_for_roles`、`use_for_delegations`（自 7.12.0 起）、`use_for_ldap`、`use_for_sso`、`use_for_credentials` |
| 连接 | `use_for_repositories`、`use_for_secret_stores`、`use_for_registries`（自 7.9.0 起）、`use_for_databases`、`use_for_runners`、`use_for_ssh`、`use_for_notifications`、`use_for_chat_assistant`、`use_for_mcp`、`use_for_syslog`、`use_for_tracing`（自 7.13.0 起） |

表单、playbook、工作流、清单和执行环境可以由多个仓库保存。其他每种类型最多由一个仓库保存：在两个仓库上设置同一个这类标志的种子会被拒绝。每种类型在 git 中保存什么，请参见 [Git 仓库](../repositories/)。

`use_for_config` 自 7.8.0 起弃用，并将在 8 中移除。它仍会被读取为 `use_for_roles`、`use_for_categories` 和 `use_for_constants`，并在服务器日志中记录警告。当多个仓库声明它时，已经拥有这三个标志的仓库会保留它们（否则为文件中的第一个仓库），其他仓库则一个也得不到。请改为声明这三个标志。

---

## 邮件

邮件通过 `notifications:` 中的邮件通道发送（参见 [邮件](../notification-channels/mail.html)）。`settings:` 下的 `mail_server`、`mail_port`、`mail_secure`、`mail_username`、`mail_password` 和 `mail_from` 键自 7.6.0 起弃用，并将在 8.0.0 中移除。它们仍然有效，并会记录一次警告：种子会将它们转换为名为 `default` 的邮件通道，有 `mail_username` 时带有 smtp 凭据 `mail-login`，中继时则使用其自身的服务器。请改为自行声明邮件通道及其凭据，如上文文件中的 `mail` 和 `smtp-login`。

---

## 聊天助手

`chat_assistant` 部分（7.8.0 之前为 `chat`）设置聊天助手的模型提供商。`provider` 为以下之一：

* `anthropic`
* `openai`
* `azure`
* `gemini`
* `grok`
* `mistral`
* `deepseek`
* `groq`
* `openrouter`
* `ollama`
* `custom`：任何其他兼容 OpenAI 的端点

与 `ldap` 一样，`chat_assistant` 部分是单行记录，因此除可选字段外，所有字段都是必填的；省略的可选字段保持不变。

自 7.8.0 起，它还接受 `credential`：凭据部分中的一个 api 凭据，其密码就是密钥，用来代替 `api_key`（此时请声明 `api_key: ""`）。聊天助手还需要 `ENABLE_CHAT=1`，种子不会设置它；参见 [聊天助手](../chat/) 页面。

---

## 用户和组

自 7.8.0 起，`groups` 和 `users` 部分声明本地组和用户。它们在每次应用时被创建或修改，从不删除，并且在应用中仍可编辑（参见 [用户和组](../users-and-groups.html)）。组项包含 `name`、可选的 `description`，以及 `users` 中的成员：本地用户的用户名。用户项不提及其所属的组，因此由组在一个地方列出其成员。种子先应用组，再应用用户。

用户项包含 `username` 和 `type`：

| 类型 | 其项提供的内容 |
|---|---|
| `local`（默认） | `email`、`description`、`blocked`，以及作为 `${ENV}` 引用的 `password`，与种子的每个密钥一样 |
| `ldap`、`entraid`、`oidc` | 仅 `description` 和 `blocked`：其余内容在每次登录时来自其目录 |

新的本地用户会加入种子中列出它的组，因此请至少给它一个组。没有 `password` 时，在管理员于应用中设置密码之前它无法登录。外部用户（LDAP、Entra ID 或 OIDC）在首次登录之前就会被创建，因此离职人员在尝试登录之前就会被阻止。内置管理员从不声明：它始终是重新进入系统的途径。

自 7.12.0 起，`approval_delegations` 部分把用户的审批从 `start` 到 `end` 交给另一位用户、组或角色（参见 [审批](../profile/approvals/managing.html)）。每个条目由其 `user` 和 `start` 确定，每次应用时创建或更改，从不删除。

---

## 外观、MCP 和 SSH

自 7.8.0 起，种子还会声明应用只有一份的设置，每个部分都采用 git 仓库中同一页面的格式。

| 部分 | 页面 | 键 |
|---|---|---|
| `defaults` | **设置 > 外观 > 默认值** | `default_theme`、`default_theme_color`、`default_forms_view`、`default_timezone`、`default_date_format`、`default_language`、`default_menu_width` |
| `logo`, `icon` | **设置 > 外观 > 品牌**，位于选项卡 **徽标** 和 **图标** | `logo` 或 `icon`：图像文件的路径，相对于种子文件；`""` 恢复内置的图像 |
| `name` | **设置 > 外观 > 品牌**，位于选项卡 **名称** | `app_name` |
| `links` | **设置 > 外观 > 链接** | `header_links`（每项含 `id`、`label`、`url`、`icon`、`newTab`、`parent`）、`show_designer`，以及从 7.14.0 起的 `show_observability` |
| `mcp` | **设置 > 系统 > MCP**（7.13 及之前为 **连接**） | `enable_mcp`、`mcp_read_only`、`mcp_chat_forms_only` |
| `ssh` | **设置 > 系统 > SSH**（7.13 及之前为 **连接**） | `private_key` 和 `known_hosts` |
| `announcements` | **设置 > 外观 > 公告** | 含 `name`、`message`、`level`、`enabled`、`start_at`、`end_at` 的项 |
| `disclaimer` | **设置 > 访问 > 免责声明** | 含 `version`、`title`、`text`、`checkbox_label`、`enabled`、`ask_again` 的项 |

每个键都是可选的：部分中省略的内容保持应用中的现状。徽标和图标会像上传一样被检查（必须是图像，徽标最大 900 KB，图标最大 256 KB）。

`mcp` 的键是 [MCP 服务器](../mcp/) 的环境变量的小写形式。实际环境中设置的变量保留环境中的值：服务器日志会说明这一点，启动继续进行。

`ssh` 保存应用的私钥（作为 `${ENV}` 引用，公钥由它生成），以及应用信任的服务器，每行一条 known_hosts（主机、密钥类型和密钥）。它在每次启动时应用。

`end_at` 已过的公告会被忽略。免责声明的 `version` 是一个数字，最多只有一个 `enabled`，修改文本即是对该版本的更正；设置 `ask_again: true` 时，会再次询问所有已接受它的人。

种子在多大程度上拥有这些内容，请参见 [托管对象](managed-objects.html#settings-the-seed-declares)。
