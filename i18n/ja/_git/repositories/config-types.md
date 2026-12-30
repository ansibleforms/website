---
layout: default
title: "すべての種類と例"
parent: "git での設定"
nav_order: 1
translated_from: 9ab695b7f634b8531ed0134cf97dca3b48b5adcd
---

# すべての種類と例
{: .no_toc }

リポジトリに保持できる各種類の設定の YAML
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

管理者向けです。 [git での設定](config-as-code.html) の各キーの下に何を書くかを説明します。

各種類の項目は構成シードの形式なので、シードの項目とリポジトリの項目は相互に置き換えられます。以下のファイル名は例です。名前もフォルダーも任意です。

---

## カテゴリ、定数、ロール

カテゴリとロールは一覧、定数は 1 つのマップで、それぞれ独自のキーの下に置きます。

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

各ロールは個別に検証されます。有効でないロールはそれだけが拒否され、ほかのロールは使われます。ロールは複数のファイルに分けることができ、ファイルの順に使われます。各フィールドについては [ロール](roles.html)、 [カテゴリ](categories.html)、 [定数](constants.html) を参照してください。

---

## 実行環境

7.9.0 からは、実行環境は `runner_execution_environments:` リストで、チームが望むだけの数のリポジトリに置けます。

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

デザイナーは、それぞれを専用のフォルダーに作成します。名前はすべてのリポジトリを通して一意です。同じ名前が二つある場合、エラーに両方が示され、どちらもビルドされません。すべてのキーについては [定義](../rte/designer.html#the-definition) を参照してください。

---

## スケジュール

スケジュールは `controller_schedules:` の一覧です。各項目は実行するフォームを指定し、 `cron`、 `rrule`、 `one_time_run` のいずれか 1 つだけでタイミングを決めます。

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

ユーザーが計画した「後で実行」のジョブはアプリに残ります。タイミングと入力については [タイミングと終了](../jobs/schedules/timing.html) を参照してください。

---

## 全般

**全般** の設定は 1 つのマップで、環境変数名を小文字にしたキーで指定します。 **ジョブ** と **セキュリティ** のページの設定も含まれます。

```yaml
controller_general:
  job_retention_days: 30
  log_level: info
  metrics_token: ${AF_METRICS_TOKEN}
```

受け付けられるのは、これらのページで変更できる変数だけです。大文字のキーや、実際の環境で設定されている変数は拒否されます。サーバーが何を実行し、読み取り、信頼するかを決める変数も拒否され、これらはページでしか変更できません。該当するのは `*_COMMAND` と `*_PATH` の変数、 `DB_*`、 `HTTPS*`、 `PORT`、 `ENABLE_CONFIG_IN_DATABASE`、 `USE_YTT`、 `YTT_*`、 `EXPRESSION_SANITIZER`、 `CONTENT_SECURITY_POLICY`、 `REST_ALLOWED_HOSTS`、 `REST_DENIED_HOSTS`、 `REST_IGNORE_CERTS`、 `TRUST_PROXY` と、Microsoft サインインの `ENTRA_AUTHORITY_URI`、 `ENTRA_GRAPH_URI`、 `AZURE_AUTHORITY_URI`、 `AZURE_GRAPH_URI` です。名前が `_PASSWORD`、 `_PASSPHRASE`、 `_SECRET`、 `_SECRET_PREVIOUS`、 `_TOKEN` で終わる変数は、別の名前の変数への `${ENV}` 参照だけです。 `${METRICS_TOKEN}` そのものはサーバー自身の変数なので拒否されます。

7.14.0 からは、 `jobs_list_size` のようにアプリが読み込まなくなった変数は、拒否されずに無視されます。ファイルの残りは適用され、プルの出力の `Deprecated` 行にその変数の名前が示されます（ [読み込まれなくなった変数](../upgrading/#from-713-to-714) を参照）。

---

## 既定値、ロゴ、アイコン、名前、リンク

外観のページはそれぞれ 1 つのマップで、そのページが保存する内容を持ちます。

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

ロゴとアイコンはリポジトリ内の画像で、それを指定するファイルからの相対パスで指定します。構成シードが宣言しているフィールドはシードのものが使われます。

---

## ラベルとお知らせ

ラベルとお知らせは項目の一覧で、各項目は名前で識別されます。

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

終了日時がすでに過ぎたお知らせはインポートされず、プルの出力の `Not imported` 行に示されます。

---

## 免責事項

免責事項はバージョンの一覧で、各バージョンは `version` で識別され、有効にできるのは最大 1 つです。

```yaml
controller_disclaimer:
  - version: 2
    title: Terms of use
    text: Use this tool for your own team's systems only.
    checkbox_label: I agree
    enabled: true
    ask_again: true
```

git で変更されたテキストはそのバージョンを修正します。 `ask_again: true` は、それに同意した全員に再度同意を求めます。誰が何に同意したかが git に入ることはありません。

---

## ユーザーとグループ

グループの項目にはそのローカルのメンバーを列挙します。ユーザーの項目にはグループについて何も書きません。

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

ローカルユーザーの `password` は `${ENV}` 参照だけで、読み込み時にハッシュ化されます。外部ユーザー ( `ldap`、 `entraid`、 `oidc` ) は `description` と `blocked` だけを指定します。組み込みの admin が git から読み込まれたり git に書き込まれたりすることはありません。

新しいローカルユーザーにはグループが必要です。グループの項目の `users` にそのユーザーが入るまで、ユーザーの項目は拒否されます。ブロックした外部ユーザーの項目を削除すると、ブロックは解除されます。再びサインインできるようになるので、退職者の項目は残してください。

---

## 承認の委任

7.12.0 から、 [承認の委任](../profile/approvals/managing.html) は `controller_approval_delegations:` リストです。ユーザーの承認は、初日から最終日まで（両日を含む）別のユーザー、グループ、ロールに渡ります。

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

`delegate_type` は `user`、 `group`、 `role` のいずれかで、省略時は `user` です。 `delegate_to` が何を指すかを示します。

---

## LDAP と SSO

LDAP ディレクトリと SSO プロバイダーは一覧で、各項目はサインインに使う認証情報を指定します。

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

`main` という名前の項目はメインのディレクトリで、名前の変更も削除もできません。 `position` は検索の順序を、 `domains` はディレクトリのサインインドメインを保ちます。

`provider` は次の三つのいずれかです。一つの項目で `auto_login: true` にすると、ログインページを省略してそのプロバイダーに直接進みます。

| `provider` | 内容 | 同時に有効にできる数 |
|---|---|---|
| `entraid` | [Microsoft Entra ID](../authentication/entra-id.html) | 一つ |
| `oidc` | [OIDC](../authentication/oidc.html) | 一つ |
| `jwt` | [JWT 認証](../authentication/jwt.html) 。API 専用です (7.10.0 から)。認証情報はありません | 複数 |

---

## リポジトリ

リポジトリは、構成シードの `repositories:` の項目の形式で、ほかのリポジトリを保持できます。

```yaml
controller_repositories:
  - name: forms
    uri: https://git.example.com/forms.git
    branch: main
    credential: git-bot
    use_for_forms: true
    cron: "*/15 * * * *"
```

それらを保持するリポジトリ自体が自分のファイルに入ることはなく、項目で `use_for_repositories` を設定することはできません。 `uri` に含まれるユーザーやトークンは拒否されるので、代わりに認証情報を指定してください。削除された項目はそのリポジトリを削除します (まだプッシュしていない変更がある場合を除きます)。 `controller_repositories:` を持つファイルがなくなると、リポジトリはリンクを解除されてアプリに残ります。ほかのリポジトリがすでに持っている用途は拒否され、項目の残りは適用されます。

---

## 認証情報、シークレットストア、データベース

最初に認証情報が読み込まれ、次にそれを指定するものすべてが読み込まれます。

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

まだ何かが使っている認証情報の項目を削除すると拒否され、プルの出力にそのことが示されます。

---

## レジストリ

7.9.0 以降、 [レジストリ](../registries.html) は `controller_registries:` のリストで、それぞれ種類がレジストリの認証情報を指定します。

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

レジストリの `url` はホストで、ポートとパスがあればそれも含みます。 `credential` は公開レジストリでは省略し、 `tls_verify` は指定がなければオンです。実行環境がまだ指定している項目 ( `registry: { name: ghcr }` ) は削除できません。

---

## ランナー

ランナーはランナーの種類の認証情報を指定し、それがない間は待機します。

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

データベースモードで [自分自身を登録した](../runners/list.html#registration-in-database-mode) ランナーや、承認待ちのランナーはアプリに残ります。

---

## オフにしたもの

7.9.0 以降、オフにしたリポジトリ、認証情報、シークレットストア、データベース、レジストリの項目には `enabled: false` と書かれます。

アプリはオフのものにだけそれを書き込み、それがない項目はオンです。 [リポジトリをオフにする](adding.html#turning-a-repository-off) と [認証情報をオフにする](../credentials.html#turning-a-credential-off) を参照してください。

---

## SSH

アプリの SSH 鍵と信頼するホストは 1 つのマップで、リポジトリの直後、それらがクローンされる前に読み込まれます。

```yaml
controller_ssh:
  private_key: ${SSH_PRIVATE_KEY}
  known_hosts:
    - git.example.com ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIOMqqnkVzrm0SdG6UOoqKLsabgH5C9okWi0dh2l9GKJl
```

`private_key` は `${ENV}` 参照だけで、git に書き込まれることはありません。省略すると、アプリは自分の鍵を保持します。 `known_hosts` はサーバーごとに 1 行の known_hosts 行を持ち、空の一覧にするとすべて消去されます。

---

## 通知と Syslog

通知チャネル、Syslog サーバー、7.13.0 からはトレースコレクターも、項目のリストです。Slack アプリ (7.12.0 から) では、二つのトークンそれぞれに認証情報を指定します。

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
  - name: dba-slack                    # Slack アプリ: 承認に Slack で回答する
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

## チャットアシスタントと MCP

チャットアシスタントと MCP の設定は、それぞれ 1 つのマップです。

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

`enable_chat` と MCP のキーは、環境変数名を小文字にしたものです。実際の環境で設定されている変数が書き込まれることはなく、それを指定するマップは拒否されます。 `api_key` は `${ENV}` 参照だけか、省略します。キーも認証情報も指定せずに、チャットのプロバイダー、アドレス、証明書の確認を変更するファイルは、保存されているキーと認証情報を消去します。そのため、キーが別のサーバーに送られることはありません。
