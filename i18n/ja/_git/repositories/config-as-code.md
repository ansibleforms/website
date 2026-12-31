---
layout: default
title: "git での設定"
nav_order: 2
has_children: true
has_toc: false
redirect_from:
  - /config/
translated_from: 862f2f12fa5c02788878f9cc8411e025cfd0ee3b
---

# git での設定
{: .no_toc }

すべての設定を git リポジトリで管理し、双方向に読み書きする
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

7.8.0 以降、AnsibleForms の設定、ユーザー、接続を git でレビューし、バージョン管理したい管理者向けです。

---

## 用途の種類

リポジトリの **用途** ステップ (ウィザード内とリポジトリのページの **用途** タブ) で、アプリがそこから何を取り込むかを指定します。種類は 6 つの見出しの下にまとめられ、各見出しには含まれる種類の数が付きます (例: **デザイナー (8)** )。種類ごとにチェックボックスと、そのためにリポジトリが何を保持するかを示す短い説明があります。見出しのチェックボックスは、その見出しのチェックできるすべての種類をまとめてオンまたはオフにします。

| 見出し | 用途の種類 (フラグ) |
|---|---|
| **デザイナー** | **カテゴリ** ( `use_for_categories` )、 **定数** ( `use_for_constants` )、 **フォーム** ( `use_for_forms` )、 **インベントリ** ( `use_for_inventories` )、 **Playbook** ( `use_for_playbooks` )、 **ワークフロー** ( `use_for_workflows` )、 **実行環境** ( `use_for_rte` 、7.9.0 以降)、 **認証情報タイプ** ( `use_for_credential_types` 、7.15.0 以降) |
| **ジョブ** | **スケジュール** ( `use_for_schedules` ) |
| **システム** | **全般** ( `use_for_general` 、 **ジョブ** と **セキュリティ** のページの設定を含む )、7.13 までは **接続** の下にあった **SSH** ( `use_for_ssh` )、 **チャットアシスタント** ( `use_for_chat_assistant` )、 **MCP** ( `use_for_mcp` ) |
| **外観** | **既定値** ( `use_for_defaults` )、 **ロゴ** ( `use_for_logo` )、 **アイコン** ( `use_for_icon` )、 **名前** ( `use_for_name` )、 **リンク** ( `use_for_links` )、 **ラベル** ( `use_for_labels` )、 **お知らせ** ( `use_for_announcements` ) |
| **アクセス** | **免責事項** ( `use_for_disclaimer` )、 **ユーザー** ( `use_for_users` )、 **グループ** ( `use_for_groups` )、 **ロール** ( `use_for_roles` )、 **委任** ( `use_for_delegations` 、7.12.0 以降)、 **LDAP** ( `use_for_ldap` )、 **SSO** ( `use_for_sso` ) |
| **接続** | **リポジトリ** ( `use_for_repositories` )、 **認証情報** ( `use_for_credentials` )、 **シークレットストア** ( `use_for_secret_stores` )、 **レジストリ** ( `use_for_registries` 、7.9.0 以降)、 **データベース** ( `use_for_databases` )、 **ランナー** ( `use_for_runners` )、 **通知** ( `use_for_notifications` )、 **Syslog** ( `use_for_syslog` )、 **トレース** ( `use_for_tracing`、7.13.0 から) |

**フォーム**、 **認証情報タイプ**、 **インベントリ**、 **Playbook**、 **ワークフロー**、 **実行環境** は複数のリポジトリでチェックできます。フォームは最初の **Playbook** リポジトリのプレイブックを実行しますが、 `playbookRepository` で自分のリポジトリを指定した場合はそちらを使います。ほかの種類はすべて最大 1 つのリポジトリにしか属さず、2 つ目は API でも構成シードでも拒否されます。別のリポジトリが保持している種類は、チェック済みのグレーで無効として表示され、ツールチップにそのリポジトリの名前が示されます: `Already managed by the "platform" repository`。

用途の種類のオンとオフを切り替えられるのは、 **URI** や **ブランチ** と同じく管理者だけです。詳しくは [リポジトリを変更できるユーザー](adding.html#who-may-change-a-repository) を参照してください。

---

## リポジトリでの保存場所

リポジトリは種類を、任意の名前で任意のフォルダーにある YAML ファイルに保持します。ファイルの最上位のキーが、どの種類かを示します。そのキーは `controller_` と種類のキーを続けたものです: `controller_credentials:`、 `controller_roles:`、 `controller_defaults:`。実行環境だけはキーが異なり、 `runner_execution_environments:` です。リポジトリ内のすべての `.yaml` または `.yml` ファイルが、階層の深さに関係なく調べられます (隠しファイルと隠しフォルダーは除きます)。1 つのファイルに複数の種類を入れることも、1 つの種類を多くのファイルに分けることもできます。

| キー | 内容 |
|---|---|
| `controller_general:`、 `controller_mcp:`、 `controller_ssh:`、 `controller_chat_assistant:`、 `controller_defaults:`、 `controller_logo:`、 `controller_icon:`、 `controller_name:`、 `controller_links:` | 1 つのマップ。アプリに 1 つしかないもの用で、これを持つファイルは最大 1 つです |
| `controller_users:` | ユーザーの一覧。各ユーザーは `type` (省略時はローカル) と `username` で識別されます |
| `controller_disclaimer:` | バージョンの一覧。各バージョンは `version` で識別されます |
| `controller_approval_delegations:` | 委任の一覧。各委任は `user` と `start` で識別されます |
| `controller_roles:`、 `controller_categories:`、 `controller_constants:` | ロールとカテゴリはリストで、定数は 1 つのマップで: [ロール](roles.html)、 [カテゴリ](categories.html)、 [定数](constants.html) を参照 |
| `runner_execution_environments:` | [実行環境](../rte/designer.html) のリスト。それぞれ、すべてのリポジトリを通して一意の `name` で識別されます (7.10.0 より前は `runner_rte:`。今も読み込まれます) |
| `controller_credential_types:` | [カスタム認証情報タイプ](../credentials/custom-types.html) のリスト。それぞれ `name` で識別され、名前は全リポジトリで一意です。7.15.0 以降 |
| そのほかの `controller_` キー | 項目の一覧。各項目は `name` で識別されます |

オブジェクトは種類の中で名前によって識別され、ファイルによって識別されることはありません。別のファイルに移した項目も同じオブジェクトのままです。通常のキー ( `credentials:`、Galaxy の requirements ファイルの `roles:`、変数ファイルの `labels:` ) はどの種類のものでもなく、アプリはそれを読むことも書くこともありません。フォームが種類のファイルになることはなく、リポジトリが使われていない種類のキーはそのまま残され、プルの出力にヒントが表示されます。

### ロール、カテゴリ、定数

3 つはそれぞれ独自の用途の種類で、保持できるリポジトリは 1 つまでです。それぞれに専用のページがあります: [ロール](roles.html)、 [カテゴリ](categories.html)、 [定数](constants.html)。

それぞれ、リポジトリ内でそのキーを最上位に持つファイルから読み取られます。名前もフォルダーも任意で、1 つのファイルに 3 つすべてを入れることもできます。それぞれ複数のファイルに分けることもでき、各ロール、カテゴリ、定数は一度だけ記述します。デザイナーはカテゴリと定数のファイルをエディターの横に表示し、フォルダーやファイルの追加と削除ができます。どのリポジトリも保持していないキーはローカルに残り、そのローカルフォルダー [`ROLES_PATH`](../customization/paths.html#env_ROLES_PATH) 、 [`CATEGORIES_PATH`](../customization/paths.html#env_CATEGORIES_PATH) 、 [`CONSTANTS_PATH`](../customization/paths.html#env_CONSTANTS_PATH) のファイルに置かれます。 7.11.0 から非推奨の `config.yaml` にまだあるものは、起動時にそこへ移動されます。

{: .note }
> 通常のキー `roles:`、 `categories:`、 `constants:` を持つリポジトリの以前の統合ファイルは、7.x ではどのファイルも提供しないキーについて引き続き読み取られます。これは 7.8.0 で非推奨となり、8.0 では読み取られなくなります。サーバーのログ、プルの出力、リポジトリのページにその旨が表示されます。各キーはそれぞれ専用のファイルに移してください (たとえば `controller_roles:` を持つ `roles.yaml` )。7.9.0 からは、基本設定は起動時にカテゴリと定数をそれぞれのローカルフォルダーに渡し、どのリポジトリも保持していないロールを保持します。

以前の **設定に使用しますか?** スイッチは廃止されました。アップグレードしたインスタンスでは、それを持っていたリポジトリに **ロール**、 **カテゴリ**、 **定数** が与えられます。構成シード、リポジトリの `controller_repositories:` の項目、API では、 `use_for_config` が 3 つの非推奨の別名として警告付きで引き続き使えます。

---

## 双方向: git とアプリ

ある種類に使われるリポジトリは、両方向でアプリと同期されます。実際に動作するのは、引き続きアプリのデータベースです。

| 方向 | 動作 |
|---|---|
| git からアプリへ | リポジトリのプル、クローン、リセットのたびと、サーバーの起動時に、ファイルが読み込まれます。新しい名前はオブジェクトを作成し、変更された項目はそれを変更し、削除された項目はそれを削除します。リセットの後は、項目のないオブジェクトは削除されず、リポジトリとのリンクを解除されてアプリに残ります |
| アプリから git へ | アプリでの保存は、その項目のファイルに書き戻されます。変更したフィールドだけが書かれ、ファイルのコメント、ほかのキー、ほかの項目は残ります。新しいオブジェクトは、その種類のキーを持つ最初のファイルの末尾に追加され、なければルートに種類の名前のファイル ( `credentials.yaml`、 `delegations.yaml` ) が作成されてそこに入ります。削除はその項目を取り除きます。いずれもリポジトリの **プッシュ** を待ちます |

項目が省略したもの、または意図的に取り除いたものは、次の 2 つのルールに従います。ロール、カテゴリ、実行環境は対象外です。

- リストの項目から **取り除いたキー** は、新しいオブジェクトが持つ値に戻ります。保持されるのはシークレットだけです。 `controller_defaults:` のように 1 つのマップである種類では、ファイルが省略したものはアプリでの値のままです。
- リストの項目の **`state: absent`** は、項目を削除した場合と同じくそのオブジェクトを削除し、リセットの後でも同様です。構成シードでは使えません。

一部の項目はそのままでは適用されず、プルの出力にその旨が示されます。

| 項目 | 結果 |
|---|---|
| 有効でない | その項目だけが拒否され、場所と理由が示されます。同じ名前のオブジェクトは元のままで、ほかの項目は適用されます |
| 同じ名前の項目が二つある | どちらも拒否され、両方の場所が示されます |
| ランナーの認証情報のように、まだ存在しないオブジェクトを指定している | 保留され、その種類が次にプルされたときに再び読み込まれます |
| オブジェクトがまだ使われている間に、項目が削除された | 拒否されます。何からも使われなくなるまで、オブジェクトは保持されます |
| git で名前が変更された | ファイルから一つの名前が消え、新しい名前が一つ現れ、残りが変わっていない場合は、名前の変更として扱われます。オブジェクトのシークレットと、それを使うものは維持されます |
| [構成シード](../seed/) でも宣言されている | 適用されません。シードのオブジェクト、またはシードが宣言するページのフィールドは、シードのもののままです |

### 用途のオンとオフ

種類をオンまたはオフにしてリポジトリを保存すると、先にどうするかを確認し、その変更で何が起きるかを示します。

| 変更 | 確認 | 動作 |
|---|---|---|
| オン | **認証情報 をオンにする**: `platform を 認証情報 に使用しますか？` | リポジトリがプルされ、項目が読み込まれます。両方にある名前では git が優先されます。アプリのほかのオブジェクトはシークレットを除いてリポジトリに書き込まれ、 **プッシュ** を待ちます |
| オフ | **認証情報 をオフにする**: `platform を 認証情報 に使用するのをやめますか？` | リポジトリがもう一度プルされたあと、オブジェクトのリンクが解除されます。オブジェクトはそのままアプリに残り、git のファイルもそのまま残ります |
| 複数 | **用途を変更**: `platform の用途を変更しますか？` | 種類ごとのセクションを持つ 1 つの確認で、 **用途を保存** で確定します |

確認には、アプリに残るものも一覧表示されます: 構成シードのオブジェクト、データベースモードで [自分自身を登録した](../runners/list.html#registration-in-database-mode) ランナー、承認待ちのものです。そのあと、種類ごとに何が取り込まれたかがメッセージで示されます。例: `認証情報：2 件をファイルから読み込み、3 件をリポジトリに書き込み（Push 待ち）、1 件を git で置き換え、0 件をこのアプリに残しました。`

### プルの出力の内容

リポジトリの **前回のプルの出力を表示** には、git 自体の出力のあとに種類ごとに 1 行が表示されます。

```
Credentials: 1 created, 2 updated, 0 deleted, 5 unchanged, 1 refused
Refused connections.yaml#ops-api: password must be an ${ENV} reference: a secret is never written plain in git
Renamed prod-db to main-db (its secrets kept)
Not in git, their secrets kept from the database: smtp-login
Waiting runners.yaml#rte-lab: waits for the credential 'rte-lab' (credential), not there yet (read again when it is pulled)
```

リポジトリで管理されているオブジェクトのページには **リポジトリ: platform** (そのリポジトリの名前) が表示され、ツールチップに項目のファイルが示されます。保存するとそのファイルに書き込まれ、リポジトリの **プッシュ** で git に送られます。

---

## シークレット

git が平文のシークレットを保持することはありません。項目のシークレットのフィールドは、環境から解決される `${ENV}` 参照だけです。パスワード、トークン、クライアントシークレット、鍵は、 [構成シード](../seed/) と同じく `${SEED_RTE_TOKEN}` のように書きます。平文のシークレットを持つ項目や、設定されていない変数を指定する項目は拒否され、プルの出力に名前が示されます。サーバー自体の変数 ( `DB_*`、 `ACCESS_TOKEN_*`、 `ENCRYPTION_*`、 `ADMIN_*`、 `METRICS_TOKEN`、 `RTE_JOIN_TOKEN` …) を指定する項目も同様です。項目で省略したシークレットはアプリのデータベースにあるものが保持され、アプリは自分のオブジェクトをシークレットなしで git に書き込みます。

項目が `${ENV}` 参照で指定しているオブジェクトのシークレットをアプリで入力すると、拒否されます。変数を変更するか、git の項目を変更してください。各プラットフォームでの変数の設定方法は [環境からのシークレット](../secrets-from-the-environment.html) にあります。

---

## デザイナーとこれらのファイル

デザイナーは用途の種類が所有するファイルには触れません。そのため、フォームの編集で設定が変わることはありません。デザイナーは、リポジトリが保持する種類のキーを持つファイルや、そのようなファイルが指定する画像を、一覧表示、読み取り、書き込み、削除のいずれも行いません。また、内容が種類のキーを持つことになるファイルの書き込みを拒否し、フォームの読み込みでもそのようなファイルをフォームとして読み取りません。

---

## すべての種類とその例

各種類の項目は構成シードの形式なので、シードの項目とリポジトリの項目は相互に置き換えられます。 [すべての種類と例](config-types.html) に、それぞれの YAML があります。

- [カテゴリ、定数、ロール](config-types.html#categories-constants-and-roles){: #categories-constants-and-roles}
- [実行環境](config-types.html#execution-environments){: #execution-environments}
- [スケジュール](config-types.html#schedules){: #schedules}
- [全般](config-types.html#general){: #general}
- [既定値、ロゴ、アイコン、名前、リンク](config-types.html#defaults-logo-icon-name-and-links){: #defaults-logo-icon-name-and-links}
- [ラベルとお知らせ](config-types.html#labels-and-announcements){: #labels-and-announcements}
- [免責事項](config-types.html#disclaimer){: #disclaimer}
- [ユーザーとグループ](config-types.html#users-and-groups){: #users-and-groups}
- [承認の委任](config-types.html#approval-delegations){: #approval-delegations}
- [LDAP と SSO](config-types.html#ldap-and-sso){: #ldap-and-sso}
- [リポジトリ](config-types.html#repositories){: #repositories}
- [認証情報、シークレットストア、データベース](config-types.html#credentials-secret-stores-and-databases){: #credentials-secret-stores-and-databases}
- [レジストリ](config-types.html#registries){: #registries}
- [ランナー](config-types.html#runners){: #runners}
- [オフにしたもの](config-types.html#turned-off){: #turned-off}
- [SSH](config-types.html#ssh){: #ssh}
- [通知と Syslog](config-types.html#notifications-and-syslog){: #notifications-and-syslog}
- [チャットアシスタントと MCP](config-types.html#chat-assistant-and-mcp){: #chat-assistant-and-mcp}
