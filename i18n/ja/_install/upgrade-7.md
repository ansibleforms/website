---
layout: default
title: "v7 へのアップグレード"
parent: "アップグレード"
nav_order: 1
translated_from: 22993d635f42618e03590ff445765080d9769842
---

# v7 へのアップグレード
{: .no_toc }

6.5 のうちに変更しておくこと、そしてバージョン 7 に移行すると変わること
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

バージョン 7 では、6.x で非推奨になったものがすべて削除されます。古いものと新しいものの両方が動く 6.5 のうちに修正してから、アップグレードしてください。

---

## アップグレードの前に（6.5 で）

### フォームは専用のファイルに置く

フォームはフォームフォルダー（ `FORMS_FOLDER_PATH` ）またはフォームのリポジトリにだけ置かれます。カテゴリ、ロール、定数は、7.11.0 より前は `config.yaml` にありました。それ以降は専用のファイルに置かれ、最初の起動時にそこへ移動されます（ [7 で非推奨](#deprecated-in-7-removed-in-8) を参照）。

- **`forms.yaml` ファイル:** `config.yaml` に名前を変更します。6.5 では、設定ページにそのための **Convert forms.yaml to config.yaml** ボタンがあります。
- **ベース設定の `forms:` セクション:** バージョン 7 ではエラーになります。各フォームを専用のファイルに移してください。たとえば6.5 のデザイナーでフォームをファイルにドラッグします。
- **環境変数:**

  | 削除されたもの | 代わりに使うもの |
  |---|---|
  | `FORMS_PATH` | `CONFIG_PATH` と `FORMS_FOLDER_PATH` |
  | `ENABLE_FORMS_YAML_IN_DATABASE` | `ENABLE_CONFIG_IN_DATABASE` |

### `table` フィールド

バージョン 7 では `table` フィールドはエラーになり、そのプロパティ（ `tableFields` 、 `insertColumns` 、 `readonlyColumns` 、 `tableTitleAdd` 、 `tableTitleEdit` ）も一緒に削除されます。 `subform` を持つ `list` フィールドを使い、各列の `from` を `__parent__` に対する式に置き換えてください（ [FAQ](faq#how-do-i-migrate-from-table--tablefields-to-list--subform) を参照）。

7.6.0 からは、 `list` フィールドは、すでに持っている行に対して再び `readonlyColumns` を受け付けます（ [List](formfields/list.html) を参照）。

### 名前が変わったプロパティ

削除された各プロパティには、そのまま置き換えられるものがあります。

| 削除されたもの | 代わりに使うもの |
|---|---|
| `disableRelaunch: true` （フォーム） | `allowRelaunch: false` |
| `noOutput: true` （フィールド） | `output: false` |
| `enableLogin` （ロールオプション） | `allowLogin` |

### データソースとデータスキーマ

データソースのインポートとその管理ページは削除されました。それらのためだけのモジュールを持っていた AnsibleForms Galaxy コレクションも削除されています。

- スケジュールされたインポートは停止し、データソースのテーブルは削除されます。必要なものは先に控えておいてください。
- インポートが埋めていたデータスキーマはそれ自体が独立したデータベースなので残ります。認証情報を使ってそれを照会するフォームは引き続き動作します。
- データを最新に保つには、たとえばスケジュールから、インポートを独自のプレイブックとして実行してください。

### API v1

`/api/v1/*` は削除されました。 `/api/v2/*` を使ってください（対話型のドキュメントは `/api/v2/docs` ）。スクリプトでよく使われる呼び出しは次のとおりです。

| v1 | v2 |
|---|---|
| `POST /api/v1/auth/login` | `POST /api/v2/auth/login` |
| `POST /api/v1/token` | `POST /api/v2/token` |
| `POST /api/v1/job` | `POST /api/v2/job` |

v2 は HTTP ステータスコード（ `400` 、 `403` 、 `404` 、 `422` ）とプレーンな JSON 本文で応答し、v1 の `{ status, message, data }` という包みは使いません。

**シングルサインオンのコールバックも同様です。** `/api/v1/` を含むリダイレクト URL は応答しなくなり、サインインはサインインしないままログインページに戻ります。2 か所で `/api/v2/` に変更してください。AnsibleForms の SSO プロバイダーと、ID プロバイダー側（Entra ID のアプリ登録のリダイレクト URI、OIDC クライアントの有効なリダイレクト URI）です。

- Entra ID: `https://<your host>/api/v2/auth/azureadoauth2/callback` 、7.3.0 以降は `/api/v2/auth/entraid/callback`
- OIDC: `https://<your host>/api/v2/auth/oidc/callback`

---

## 7 で変わること

バージョン 7 ではプレイブックの実行方法が変わり、いくつかの既定値が厳しくなります。6.5 から移行するときは、以下の各項目と、読み込まれなくなった四つの変数など、 [7.14.0 での設定の変更](upgrading/index.html#from-713-to-714) を確認してください。

### プレイブックはランナーで実行される

バージョン 7 では、AnsibleForms のコンテナーで `ansible-playbook` を実行しなくなり、アプリのイメージには ansible も python も含まれなくなりました。プレイブックのフォームのジョブは種類 AnsibleForms の [ランナー](runners.html) に渡され、ランナーはそれを実行環境、つまり python、ansible-core、コレクションを備えたイメージで実行します（ [ジョブの実行の流れ](run/) を参照）。アプリの隣でどのランナーが動くかは、AnsibleForms のインストール方法で決まります。

| AnsibleForms の実行方法 | そのランナー |
|---|---|
| [Docker Compose](installation/docker-compose.html) | `rte` サービス、つまり [AnsibleForms ランナー](rte/runner/) 。エンジンのソケットを通じて各ジョブを専用のコンテナーで |
| [Helm チャート](installation/kubernetes.html) | サーバー Pod の `rte` コンテナー、既定では AnsibleForms ランナー。各ジョブを専用の Pod で |
| [Docker](installation/docker.html) | `rte` コンテナー、つまり AnsibleForms ランナー。Docker Compose と同じ |
| [ソースから](installation/from-source.html) 、 [コンテナーなし](installation/native.html) | 非推奨の [Node ランナー](rte/run.html) 。 `AF_ROLE=rte` の コントローラーで、各プレイブックはその子プロセス |

7.3.0 以降、アプリはランナーに接続して 1 本の WebSocket を開いたままにします（[モード](rte/modes.html) を参照）。ランナーはデータベースの設定も `ENCRYPTION_SECRET` も受け取りません。ランナーの設定は次のとおりです。

| 設定 | 値 |
|---|---|
| `RTE_MODE` | `inbound` 。アプリがランナーに接続します。別のネットワークにあるランナーは `outbound` を使います（ [モード](rte/modes.html) を参照）。 |
| `RTE_TOKEN` | 16 文字以上のトークン。アプリはこれでランナーのソケットにサインインし、ランナーはこれがないと起動しません。 |
| `RTE_FILES` | アプリの隣に置く場合のように、ランナーがアプリと同じ永続フォルダーをマウントするときは `local` 。これでプレイブックとリポジトリを見つけられます。 |
| `AF_ROLE` | Node ランナーのみ： `rte` 。実行環境のイメージではすでに設定されています。 |

次に、6.5 のアプリのコンテナーが ansible 用にマウントしていたものをジョブに渡します。 `/etc/ansible/ansible.cfg` の `ansible.cfg` 、 `/etc/ansible/roles` のロール、 `/etc/ansible/collections` のコレクション、 `/home/node/.ssh` の ssh フォルダーです。

- **AnsibleForms ランナー** ：Docker Compose プロジェクトと同じく、 [`RTE_JOB_MOUNTS`](rte/runner/docker.html#host-folders-in-the-jobs) に指定します
- **Helm チャートのランナー** ： `containers.rte.podPerJob.mounts` に指定します
- **Node ランナー** ：プレイブックが実行される、そのランナー自身のコンテナーにマウントします

その後、Docker Compose プロジェクトと Helm チャートと同じように [構成シード](seed/) で、または **接続 → ランナー** で、ランナーを宣言します。ランナーのアドレス（たとえば `http://rte:8000` ）と同じトークンを持つ AnsibleForms の認証情報と、それを指定する種類 AnsibleForms、モード inbound のランナーです。

```yaml
credentials:
  items:
    - name: rte
      credential_type: rte
      url: http://rte:8000
      password: ${RTE_TOKEN}
runners:
  items:
    - name: rte
      type: rte
      rte_mode: inbound
      credential: rte
      is_default: true
```

シードは `RTE_TOKEN` をアプリの環境から読み取ります。 [ランナー](runners.html) と [AnsibleForms ランナー](rte/runner/) を参照してください。

{: .warning }
> **アプリとランナーは同じ契約** アプリはジョブの認証情報を解決し、そのランナー用に封をしてランナーに渡します。両方が同じ契約で通信する必要があり、ソケットモードでは 7.3.0 から契約 3 です。別の契約のランナーは拒否されます。ランナーはアプリと同じリリースに保ち、両方を一緒にアップグレードしてください。古い 7 系のリリースのランナーも、契約が同じである限り引き続き動作します（ [契約](rte/images.html#the-contract) を参照）。


### EE イメージの内容

実行環境のイメージは 3 つのレイヤーで提供され、それぞれ前のレイヤーの上にビルドされています。AnsibleForms ランナーは各ジョブをそのいずれか（ `RTE_IMAGE` ）で実行し、Node ランナーはそのいずれかの中で自身が動きます。プレイブックに合ったものを選んでください。

| イメージ | 内容 |
|---|---|
| `ansibleforms-rte-full` | Docker Compose プロジェクトと Helm チャートの既定。Ansible 15 と ansible-core 2.22（7.8.0 より前は Ansible 14）、そして 6.5 のイメージにあったコレクションと python ライブラリ。 |
| `ansibleforms-rte-core` | Python 3.15（7.13.0 より前は 3.14）、ansible-core、いくつかの一般的なライブラリ。コレクションは含みません。これをベースにしたイメージで独自に追加します。 |
| `ansibleforms-rte-base` | Node.js と コントローラー（Node ランナー）のみ。python も ansible も含まず、独自のバージョンでイメージをビルドするためのものです。 |

6.5（ansible 12 と ansible-core 2.19）からの移行では、プレイブックに関して次の点も変わります。

- **ansible-core 2.22:** 2.20、2.21、2.22 の [移植ガイド](https://docs.ansible.com/ansible/latest/porting_guides/porting_guides.html) を読んでください。
- **Python 3.15:** 実行環境のイメージは 7.13.0 から python 3.15 で、それより前は 3.14 で動作します。
- **`boto` の廃止:** 古い `boto` 2 ライブラリはなくなりました。 `amazon.aws` コレクションは同梱の `boto3` を使います。

次の二つの環境変数はランナーのものになったので、ランナーで設定してください。

| 変数 | 変更点 |
|---|---|
| `ANSIBLE_PATH` | ランナー上のプレイブックフォルダー。アプリも、デザイナーに表示するプレイブックと、 `RTE_FILES=transfer` のランナーに送るプレイブックのために読み取ります。変更するときは両方で設定してください。 |
| `PROCESS_MAX_BUFFER` | 既定が 50 MB になりました。これを超えるとジョブの出力は保存されなくなります（ジョブにその旨が表示されます）が、プレイブックは停止せずに続行します。 |


### コンテナーは uid 1000 で動作する

アプリと RTE のイメージは root ではなくユーザー `node` （uid 1000）として動作し、ホームフォルダーは `/home/node` です。

- **ボリュームの所有者を一度だけ uid 1000 にします。** 永続ボリュームと ssh ボリュームには `docker run --rm -v <volume>:/v alpine chown -R 1000:1000 /v` を、ホストのフォルダーには `sudo chown -R 1000:1000 <folder>` を実行します。Kubernetes では `fsGroup: 1000` を設定します。
- **ssh フォルダーは `/root/.ssh` ではなく `/home/node/.ssh` にマウントします。** [`HOME_PATH`](customization/paths.html#env_HOME_PATH) を `/root` に設定している場合は、削除するか `/home/node` に設定してください。
- いずれかのイメージレイヤーをベースにした **独自の EE イメージ** では、インストールの間だけ `USER root` に切り替え、最後に `USER node` に戻します。


### 起動時の検証が有効

[`LAUNCH_VALIDATION`](customization/features.html#env_LAUNCH_VALIDATION) の既定が `enforce` になりました（6.5 では `off` ）。ブラウザーからでも `POST /api/v2/job` からでも、すべての起動がフォームのルールに照らしてチェックされ、ジョブはチェック済みの値からサーバーが組み立てた extravars と認証情報で実行されます。

- **REST の呼び出し元は `rawFormData` を送る必要があります。** これはブラウザーが送るのと同じ、フィールドの生の値です。 `extravars` だけの起動は、値をチェックできないため拒否されます。
- **何が拒否されるかを先に確認するには** 、 `LAUNCH_VALIDATION=log` を設定し、ログの警告を読みます。 `off` にすると6.5 の動作に戻ります。

詳しくは [起動時の検証](launch-validation/) を参照してください。


### プレイブックからアプリの設定が見えなくなった

プレイブックは、AnsibleForms 自身が読み取る環境変数を継承しなくなりました。 `ENCRYPTION_SECRET` 、 `DB_*` の設定、 `ACCESS_TOKEN_SECRET` 、 `RTE_TOKEN` 、 `VAULT_*` の設定、その他ドキュメントに記載されているすべての変数、そしてすべての `MYSQL_*` 変数です。Node ランナーでは、 `PATH` 、プロキシ、 `ANSIBLE_*` の設定、クラウドの認証情報など、それ以外の環境はこれまでどおり渡されます。AnsibleForms ランナーでは、ジョブのコンテナーはイメージの環境を持ち、ランナー自身の環境からは `PYTHONPATH` と `TZ` だけを受け取ります。それ以外はイメージで設定してください。

`lookup('env', ...)` でこれらのいずれかを読んでいたプレイブックは、別の方法で値を受け取る必要があります。extravar や認証情報として渡すか、イメージで別の名前で設定するか、Node ランナーで設定してください。

### ランナーと管理者を管理できるのは admin ロールだけ

設定へのアクセス権を持つユーザーでも、誰が管理者になるか、認証情報がどこへ渡るかを完全には制御できなくなりました。

- **ランナー:** ランナーは実行するジョブの認証情報を受け取るため、ランナーの追加、変更、削除は admin ロールだけが行えます。設定へのアクセス権を持つユーザーは、引き続きランナーを表示してテストできます。
- **管理者のアカウントとグループ:** 管理者権限を与えられるのは admin ロールだけです。admin ロールがないユーザーは、admin ロールが指定するグループにアカウントを入れることも、管理者アカウントやそのようなグループを変更、リセット、削除することもできません。
- **ロール:** admin ロールのないデザイナーはロールを変更できません。ロールが異なる保存や復元は拒否されます。

ランナー、管理者、ロールを管理する人には admin ロールを与えてください。

### 既定のパスワードは変更が必須

公開されている既定のパスワード `AnsibleForms!123` でサインインしたユーザーは、まずパスワードを変更する必要があります。変更するまで、ほかのすべての API 呼び出しはコード `password_change_required` 付きの `403` を返し、ブラウザーにはパスワード変更ページが表示されます。

一度サインインして新しいパスワードを設定するか、初回起動の前に [`ADMIN_PASSWORD`](customization/server.html#env_ADMIN_PASSWORD) を設定してください。既定のパスワードでログインするスクリプトは、別のパスワードを使う必要があります。

### トークンはログアウトとパスワード変更で失効する

ログアウトするとそのセッションのトークンが失効し、パスワードを変更するとそのユーザーのすべてのセッションが終了します。パスワードを変更した後はもう一度サインインしてください。

`?expiryDays=` で要求した API トークンの有効期間は、最大で [`API_TOKEN_MAX_DAYS`](customization/security.html#env_API_TOKEN_MAX_DAYS) 日（既定は 90 日）です。長期間有効な API トークンを使うスクリプトは、期限が切れる前に新しいトークンを要求する必要があります。

### Entra ID にはテナントが必要

Entra ID（Azure AD）のサインインは、自分のテナントに対する OpenID Connect だけを使うようになり、別のテナントのユーザーはサインインできません。テナント ID がない、または `common` 、 `organizations` 、 `consumers` を指定したプロバイダーは拒否されます。

- SSO プロバイダーに **テナント ID を設定します。** ディレクトリ（テナント）ID の GUID、またはテナントのドメインです。
- **Graph のアクセス許可を付与します。** ログインは `openid profile email User.Read GroupMember.Read.All` を要求します。アプリ登録に Microsoft Graph の委任されたアクセス許可 `User.Read` と `GroupMember.Read.All` を、管理者の同意付きで与えてください。
- **ロールではグループ ID を使うことをお勧めします。** グループは表示名ではなく `azuread/<object id>` （7.3.0 以降は `entraid/<object id>` ）で指定します。

設定方法は [Entra ID](authentication/entra-id.html) を参照してください。

### パスワードには最小の長さがある

アプリケーションで設定するローカルのパスワードは、少なくとも [`PASSWORD_MIN_LENGTH`](customization/security.html#env_PASSWORD_MIN_LENGTH) 文字（既定は 8）が必要で、ユーザー名や既定のパスワードと同じにはできません。 `PASSWORD_MIN_LENGTH=0` で長さのチェックを無効にできます。既存のパスワードは引き続き使えます。

### 再起動ポリシーを付けてコンテナーを実行する

捕捉されない例外が発生すると、プロセスを不明な状態のまま動かし続けるのではなく、レベル `crit` でログに記録してプロセスを終了するようになりました。Docker の `--restart unless-stopped` のような再起動ポリシーを付けてコンテナーを実行してください（docker-compose プロジェクトでは設定済みです）。Kubernetes は Pod を自動的に再起動します。

### AWX の接続とホームリンク

7 ではさらに 2 つのものがなくなりましたが、6.5 で行うことはありません。

- **AWX と AAP の接続:** `awx` テーブル、 `/api/v2/awx` 、A.A.P. ページはなくなりました。アップグレードでは、すべての AWX またはAAP の接続が種類 `awx` のランナーとして **接続 → ランナー** に移され、 `awx:` を持つフォームは引き続き動作します。
- **`NAV_HOME_LABEL` と `NAV_HOME_ICON`:** 読み取られなくなりました。ヘッダーの最初のリンクは常に「フォーム」です。

### サーバー側の式で使える構文が減ります

7.13.0 から、AnsibleForms はサーバーで実行される式の構文を検査し、以前は通していた次のものを拒否します。

- **波かっこで囲んだ関数本体** ( `x => { return x.name }` など): `x => x.name` と書きます。オブジェクトの場合は `x => ({ n: x.name })` です。
- **代入と `this`** ( `x => x.a = 1` など): `x => ({ ...x, a: 1 })` のように新しいオブジェクトを返します。
- **式の中で求めるプロパティ名** ( `x[y.key]` など): `x.name` や `x['name']` のように名前を直接書きます。
- 関数に対する **`call` 、 `apply` 、 `bind`** 。

該当するフィールドのエラーには `is not allowed in a server expression` と表示されます。これらが必要な式は、 [`runLocal: true`](expressions/local.html) でブラウザー側で実行するか、 [独自の関数](expressions/remote.html#your-own-functions) にしてください。

### 7 で非推奨、8 で削除

これらは 7 ではまだ動作しますが、使うたびに警告がログに記録されます。バージョン 8 より前に代替のものへ移行してください。

| 非推奨 | 代わりに使うもの |
|---|---|
| `VAULT_*` 環境変数 | `vault` という名前のシークレットストア（ **接続 → シークレットストア** ）。7 の初回起動時に、変数をそのストアとして一度だけインポートし、以降は無視します。 |
| `LOG_SYSLOG_*` 環境変数 | Syslog サーバー（ **接続 → Syslog** ）。 `LOG_SYSLOG_HOST` が設定されている場合、7 の初回起動時にサーバー `syslog` として一度だけインポートし、これまでどおりサーバーログを送り、以降は無視します。監査エントリも送るには、両方を受け取るように設定します。 |
| 認証情報の `vault_path` （API、構成シード） | `secret_store` と `secret_ref` 。 [シークレットストア](secret-stores/) を参照してください。 |
| 基本設定のロール `public` | ロール `default` 。設定の読み込み時にファイル内で名前が変更されます。ytt テンプレートは手動で変更してください。フォームの `roles:` にある `public` は引き続き一致します。 |
| `POST /api/v2/config/vault/check` 、 `GET /api/v2/config/vault/mounts` | `POST /api/v2/secretstore/{id}/check` 、 `GET /api/v2/secretstore/{id}/mounts` |
| フォームまたはステップの `hasApproval` | `approval` 。 `hasApproval` には効果がありません。 |
| フォームの `awx: <name>` | `runner: <name>` 。AWX の接続は種類 `awx` のランナーです。 |
| フォームの `type: multistep` とその `steps` | `runner` を指定するノードを持つ `type: workflow` 。 [ワークフローフォーム](forms/workflow.html) を参照してください。 |
| 構成シードの `awx:` セクション | `type: awx` を持つ `runners:` の項目 |
| `LOCK_PATH` | なし。読み取られなくなり、デザイナーのロックはデータベースに保存されます。 |
| 7.3.0 以降、データベースモードの Node ランナー: `RTE_MODE=database` または `RTE_MODE` なしで、ランナーにデータベースの `DB_*` と `ENCRYPTION_SECRET` がある | `DB_*` なしの `RTE_MODE=outbound` または `RTE_MODE=inbound` 。ランナーは参加トークン（ `RTE_JOIN_TOKEN` ）で一度だけ参加するか、自分のトークンを使い続けます。後者の場合は、AnsibleForms が **接続 → ランナー** にあるそのランナーを自動で新しいモードに移行します。構成シードのランナーのモードは、シードで設定します（ `rte_mode` ）。 [モード](rte/modes.html) を参照してください。 |
| 7.3.0 以降の `RTE_REGISTER` （データベースモードのみ） | 参加トークン（ `RTE_JOIN_TOKEN` ）。ランナーは自分自身を追加し、AnsibleForms の認証情報でサインインします。 |
| 7.3.0 以降、構成シードのランナーにある `api` または `userpass` の認証情報 | ランナーの種類に合った認証情報（ `credential_type: rte` 、 `awx` 、 `aap` 、 `ascender` 、 `semaphore` 、 `rundeck` 、 `jenkins` ）。サーバーは `url` に指定します。 |
| 7.3.0 以降、独自の `token` 、または `username` と `password` を持つ構成シードのランナー | `credentials` セクションにある、ランナーの種類に合った認証情報。サーバーは `url` に指定し、ランナーは `credential:` でそれを指定します。それまでの間、シードはランナー名を付けた認証情報を 1 つ作成します。 |
| 7.3.0 以降、 `AZURE_AUTHORITY_URI` と `AZURE_GRAPH_URI` | `ENTRA_AUTHORITY_URI` と `ENTRA_GRAPH_URI` |
| 7.3.0 以降、ロールでグループやユーザーの前に付ける `azuread/` | `entraid/` |
| 7.6.0 以降、構成シードの `settings:` にあるメールのキー（ `mail_server` 、 `mail_port` 、 `mail_secure` 、 `mail_username` 、 `mail_password` 、 `mail_from` ） | `notifications:` （7.8.0 より前は `notification_channels:` ）の下のメールチャネル。 `credentials` セクションの smtp 認証情報を使うか、リレーの場合は独自の `server` 、 `port` 、 `secure` を持ちます。それまでの間、シードはこれらをメールチャネル `default` にします。 [メール](notification-channels/mail.html) を参照してください。 |
| 7.6.0 以降、 `GET` と `PUT /api/v2/settings/config` の `forms_yaml` | `config_yaml` 。 `forms_yaml` を使った `PUT` も引き続き動作し、警告をログに記録します。 |
| `CONFIG_PATH` 、 `ENABLE_CONFIG_IN_DATABASE` 、 `config.yaml` （ファイルでもデータベースでも）。7.11.0 から | 専用のファイル、またはそれらに使用するリポジトリに置いたロール、カテゴリ、定数。最初の起動時に、復元ポイントを作成した後、一度だけそこへ移動されます。ytt テンプレートと読み取り専用のファイルはそのまま残り、8.0 まで引き続き読み込まれます。 |
| `PUT /api/v2/settings/importConfig` と `/exportConfig` 。7.11.0 から | 同じ専用のファイル。 |
| `CONFIG_SEED_RELOAD_SECONDS` 。7.8.0 から | `CONFIG_SEED_RELOAD_CRON` |
| ランナーの `APP_URL` と `APP_TLS_VERIFY` 。7.8.0 から | `CONTROLLER_URL` と `CONTROLLER_TLS_VERIFY` |
| `AF_ROLE=app` 。7.8.0 から | `AF_ROLE=controller` |
| 構成シードのセクション `oauth2:` 、 `syslog_servers:` 、 `notification_channels:` 、 `chat:` 。7.8.0 から | `sso:` 、 `syslog:` 、 `notifications:` 、 `chat_assistant:` |
| リポジトリの `use_for_config` （API、構成シード）。7.8.0 から | `use_for_roles` 、 `use_for_categories` 、 `use_for_constants` |
| 構成シードまたはリポジトリの SSO プロバイダーの `provider: azuread` 。7.8.0 から | `provider: entraid` |
| スケジュールの `run_at` （ `one_time_run: true` の有無にかかわらず。API）。7.8.0 から | 実行の時刻を指定した `one_time_run` 。オフセットまたは `Z` 付きの ISO 8601 の時刻 |
| スケジュールされたジョブの extra vars の `schedule.run_at` 。7.8.0 から | 同じ時刻の `schedule.one_time_run` |
| `PUT /api/v2/settings` の `mail_*` フィールドと、 `POST /api/v2/settings/mailcheck` 。7.6.0 から | メールチャネルと、それをテストする `POST /api/v2/notificationchannel/{id}/test` |
| 7.8.0 以降、 `roles:` 、 `categories:` 、 `constants:` を持つリポジトリの以前の統合ファイル | キーごとに専用のファイル。たとえば `controller_roles:` を持つ `roles.yaml` 。7.x では、どのファイルも提供しないキーについて警告付きで引き続き読み取られますが、8.0 では読み取られなくなります。 [ロール](repositories/roles.html) 、 [カテゴリ](repositories/categories.html) 、 [定数](repositories/constants.html) を参照してください。 |

`ENABLE_SSO` と `SSO_AUTO_LOGIN` は 7.3.0 以降読み取られなくなりました。7.3 の初回起動時に一度だけ引き継がれます。 `ENABLE_SSO=0` はすべての SSO プロバイダーを無効にし、 `SSO_AUTO_LOGIN=1` は唯一有効なプロバイダーの **ログインページをスキップ** にチェックを入れます。その後は無視されます。設定されている間は起動のたびに警告がログに記録され、各プロバイダーの **有効** と **ログインページをスキップ** は **アクセス → SSO** にあります。

---

## イメージタグ

7.0.0 で `latest` は 7 に移ります。6 に留まるには、 `latest` ではなくタグ `6` （または `6.5` ）を使います。すべてのタグは [イメージタグ](installation/#image-tags) に記載されています。

---

## ロールバック

アップグレードの前にバックアップを取ってください（ **設定 → バックアップ** ）。6.5 に戻るにはこれが必要です。6.5 は 7 にアップグレードされたデータベースでも起動しますが、AWX の接続、メールの設定、スケジュール、ロール、データソースの定義は失われており、フォームの代わりにスキーマのページが表示されます。手順は [古いリリースに戻す](upgrading/index.html#going-back-to-an-older-release) を参照してください。
