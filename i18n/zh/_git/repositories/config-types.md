---
layout: default
title: "每种类型及示例"
parent: "git 中的配置"
nav_order: 1
translated_from: 9ab695b7f634b8531ed0134cf97dca3b48b5adcd
---

# 每种类型及示例
{: .no_toc }

仓库可以保存的每种设置的 YAML
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

面向管理员：在 [git 中的配置](config-as-code.html)的每个键下写什么。

每种类型的条目采用配置种子的格式，因此种子项和仓库条目可以互换。下面的文件名只是示例：任何名称和任何文件夹都可以。

---

## 类别、常量和角色

类别和角色是列表，常量是一个映射，各自位于自己的键下。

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

每个角色单独检查：无效的角色会被单独拒绝，其他角色照常提供。角色可以分散在多个文件中，按文件的顺序提供。其字段参见[角色](roles.html)、[类别](categories.html)和[常量](constants.html)。

---

## 执行环境

从 7.9.0 起，执行环境是一个 `runner_execution_environments:` 列表，团队想用多少个仓库保存都可以。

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

设计器为每个执行环境创建各自的文件夹。名称在各仓库之间唯一：两个同名的执行环境都会在错误中列出，且都不会构建。每个键的说明参见[定义](../rte/designer.html#the-definition)。

---

## 调度

调度是一个 `controller_schedules:` 列表，每个条目指定它运行的表单，并且只用 `cron`、 `rrule` 或 `one_time_run` 中的一个来定时。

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

用户计划的“稍后运行”作业保留在应用中。定时方式和提示参见[时间与结束](../jobs/schedules/timing.html)。

---

## 常规

**常规**设置是一个映射，键为其环境变量名的小写形式。**作业** 和 **安全** 页面的设置也包含在内。

```yaml
controller_general:
  job_retention_days: 30
  log_level: info
  metrics_token: ${AF_METRICS_TOKEN}
```

只接受这些页面可以更改的变量；大写的键，或已在真实环境中设置的变量，会被拒绝。决定服务器运行、读取或信任什么的变量也会被拒绝，它们只能在这些页面上更改：`*_COMMAND` 和 `*_PATH` 变量、`DB_*`、`HTTPS*`、`PORT`、`ENABLE_CONFIG_IN_DATABASE`、`USE_YTT`、`YTT_*`、`EXPRESSION_SANITIZER`、`CONTENT_SECURITY_POLICY`、`REST_ALLOWED_HOSTS`、`REST_DENIED_HOSTS`、`REST_IGNORE_CERTS`、`TRUST_PROXY`，以及 Microsoft 登录的 `ENTRA_AUTHORITY_URI`、`ENTRA_GRAPH_URI`、`AZURE_AUTHORITY_URI` 和 `AZURE_GRAPH_URI`。名称以 `_PASSWORD`、`_PASSPHRASE`、`_SECRET`、`_SECRET_PREVIOUS` 或 `_TOKEN` 结尾的变量只能是 `${ENV}` 引用，且指向另一个名称的变量：`${METRICS_TOKEN}` 本身属于服务器，会被拒绝。

从 7.14.0 起，应用不再读取的变量（例如 `jobs_list_size`）会被跳过，而不是被拒绝。文件的其余部分会被应用，拉取输出中的一行 `Deprecated` 会写明该变量（参见 [不再读取的变量](../upgrading/#from-713-to-714)）。

---

## 默认值、徽标、图标、名称和链接

外观页面各是一个映射，包含该页面保存的内容。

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

徽标和图标是仓库中的图片，以相对于引用它们的文件的路径指定。配置种子声明的字段保持为种子中的值。

---

## 标签和公告

标签和公告是条目列表，每个条目由其名称确定。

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

结束时间已过的公告不会被导入，这会在拉取输出的 `Not imported` 行中说明。

---

## 免责声明

免责声明是一个版本列表，每个版本由其 `version` 确定，最多启用其中一个。

```yaml
controller_disclaimer:
  - version: 2
    title: Terms of use
    text: Use this tool for your own team's systems only.
    checkbox_label: I agree
    enabled: true
    ask_again: true
```

来自 git 的文本更改会修正该版本；`ask_again: true` 会让所有已接受它的人重新确认。谁接受了什么从不保存在 git 中。

---

## 用户和组

组的条目列出其本地成员；用户的条目不涉及其所属的组。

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

本地用户的 `password` 只能是 `${ENV}` 引用，读取时进行哈希。外部用户（`ldap`、`entraid`、`oidc`）只给出其 `description` 和 `blocked`。内置的 admin 从不从 git 读取，也从不写入 git。

新的本地用户需要一个组：在某个组的条目将其列入 `users` 之前，其条目会被拒绝。删除被阻止的外部用户的条目会解除阻止：该用户又可以登录，因此请保留离职人员的条目。

---

## 审批委托

自 7.12.0 起，[审批委托](../profile/approvals/managing.html) 是一个 `controller_approval_delegations:` 列表：用户的审批从第一天到最后一天（含两端）交给另一位用户、组或角色。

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

`delegate_type` 取值为 `user`、`group` 或 `role`，省略时为 `user`，表示 `delegate_to` 指的是什么。

---

## LDAP 和 SSO

LDAP 目录和 SSO 提供商是列表，每个条目指定其登录所用的凭据。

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

名为 `main` 的条目是主目录，从不重命名也不删除。`position` 保持查找顺序，`domains` 保存该目录的登录域。

`provider` 是以下三种之一；在某个条目上设置 `auto_login: true` 会为它跳过登录页面：

| `provider` | 含义 | 可同时启用 |
|---|---|---|
| `entraid` | [Microsoft Entra ID](../authentication/entra-id.html) | 一个 |
| `oidc` | [OIDC](../authentication/oidc.html) | 一个 |
| `jwt` | [JWT 身份验证](../authentication/jwt.html)，仅用于 API，从 7.10.0 起；它没有凭据 | 多个 |

---

## 仓库

一个仓库可以包含其他仓库，格式与配置种子的 `repositories:` 项相同。

```yaml
controller_repositories:
  - name: forms
    uri: https://git.example.com/forms.git
    branch: main
    credential: git-bot
    use_for_forms: true
    cron: "*/15 * * * *"
```

包含它们的仓库从不出现在它自己的文件中，条目从不设置 `use_for_repositories`，`uri` 中的用户或令牌会被拒绝：请改为指定凭据。删除的条目会删除其仓库，除非该仓库有尚未推送的更改。当不再有任何文件给出 `controller_repositories:` 时，仓库会留在应用中，但不再关联。另一个仓库已占用的用途会被拒绝，条目的其余部分照常应用。

---

## 凭据、密钥库和数据库

先读取凭据，再读取引用它们的所有内容。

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

在凭据仍被使用时删除其条目会被拒绝，这会在拉取输出中说明。

---

## 镜像仓库

自 7.9.0 起，[镜像仓库](../registries.html)是一个 `controller_registries:` 列表，每个都指定其凭据，类型为 registry。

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

镜像仓库的 `url` 是其主机，如有端口和路径则一并给出。公共镜像仓库省略其 `credential`，`tls_verify` 除非另行说明，否则开启。仍被执行环境引用的条目（`registry: { name: ghcr }`）不能删除。

---

## 运行器

运行器指定其凭据（运行器类型的凭据），凭据缺失时会等待。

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

以数据库模式[自行注册](../runners/list.html#registration-in-database-mode)的运行器，或等待批准的运行器，保留在应用中。

---

## 已关闭

自 7.9.0 起，已关闭的仓库、凭据、密钥库、数据库或镜像仓库的条目写作 `enabled: false`。

应用只为已关闭的对象写入它，没有它的条目为开启。参见 [停用仓库](adding.html#turning-a-repository-off)和[停用凭据](../credentials.html#turning-a-credential-off)。

---

## SSH

应用的 SSH 密钥及其信任的主机是一个映射，紧接在仓库之后、克隆仓库之前读取。

```yaml
controller_ssh:
  private_key: ${SSH_PRIVATE_KEY}
  known_hosts:
    - git.example.com ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIOMqqnkVzrm0SdG6UOoqKLsabgH5C9okWi0dh2l9GKJl
```

`private_key` 只能是 `${ENV}` 引用，从不写入 git：省略时，应用保留自己的密钥。`known_hosts` 每台服务器包含一行 known_hosts 行，空列表会清除它们。

---

## 通知和 Syslog

通知通道、syslog 服务器以及（从 7.13.0 起）追踪收集器都是条目列表；Slack 应用（从 7.12.0 起）为其两个令牌各指定一个凭据。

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
  - name: dba-slack                    # 一个 Slack 应用：在 Slack 中答复审批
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

## 聊天助手和 MCP

聊天助手和 MCP 设置各是一个映射。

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

`enable_chat` 和 MCP 的键是环境变量名的小写形式。在真实环境中已设置的变量从不写入，给出它的映射会被拒绝。`api_key` 只能是 `${ENV}` 引用，或者省略。如果文件更改了聊天的提供商、地址或证书检查，却没有给出其密钥或凭据，则会清除已存储的密钥和凭据，因此密钥绝不会发往另一台服务器。
