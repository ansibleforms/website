---
layout: default
title: "バックアップ"
nav_order: 6
redirect_from:
  - /production/backups-and-logs.html
translated_from: bcdd491ac62c7e80be847814314e9cb0d815c764
---

# バックアップ
{: .no_toc }

夜間バックアップ、その内容、復元、ほかに保持すべきもの
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## バックアップの対象

夜間バックアップには、データベースとデザイナーのローカルファイルが含まれます。それ以外は自分でコピーする必要があります。

| 対象 | 夜間バックアップに含まれるか | やること |
|---|---|---|
| データベース | はい | なし |
| ローカルのフォーム、ロール、カテゴリ、定数、ワークフロー、変数ファイル、インベントリ | はい | なし |
| 設定ページの環境ファイル `.env` | はい。マスターシークレットは除きます | シークレットを次の行のとおり保管します |
| `ENCRYPTION_SECRET` と `ACCESS_TOKEN_SECRET` | 決して含まれません。そのように設計されています | シークレット管理ツールに保管します。暗号化シークレットがないと、バックアップの認証情報を読み取れません |
| バックアップ自体 | いいえ。インスタンスと同じボリュームにあります | [`BACKUP_PATH`](../customization/paths.html#env_BACKUP_PATH) を別のホストにコピーするか、バックアップを [ダウンロード](#download-and-import) します |
| ローカルのプレイブック、アップロード、証明書、ログ | いいえ | [永続フォルダー](../how-it-works.html#in-the-persistent-folder) をバックアップするか、プレイブックをリポジトリに保持します |
| SSH キーと既知のホスト | いいえ | [`HOME_PATH`](../customization/paths.html#env_HOME_PATH) の `.ssh` フォルダーをバックアップします |
| Git リポジトリのクローン | いいえ。再びクローンできます | 待っている変更を **プッシュ** します。プッシュしていない変更はクローンにしかないためです |

Docker Compose プロジェクトの場合は、 `data/` フォルダー全体をコピーすれば、SSH キー、カスタム関数、Ansible のロールとコレクションも含め、すべてのファイルがそろいます。

---

## 夜間バックアップ

AnsibleForms は毎晩午前 0 時に、 [`LOG_TZ`](../customization/logging.html#env_LOG_TZ) のタイムゾーン（既定は UTC）で自分自身をバックアップします。7.8.0 からはシステム処理 **データベースをバックアップ** で、管理者が **ジョブ > システム** でその時刻を変更します（ [`NIGHTLY_BACKUP_CRON`](../customization/system-tasks.html#env_NIGHTLY_BACKUP_CRON) ）。 [システム処理](../jobs/system-tasks.html) を参照してください。次の設定で制御します。

| 変数 | 既定値 | 意味 |
|----------|---------|---------|
| [`BACKUP_PATH`](../customization/paths.html#env_BACKUP_PATH) | `%PERSISTENT_FOLDER%/backups` | バックアップの書き込み先。バックアップごとにタイムスタンプ付きのフォルダーが一つ作られます |
| [`NIGHTLY_BACKUP_RETENTION`](../customization/retention.html#env_NIGHTLY_BACKUP_RETENTION) | `30` | 保持する自動バックアップ（夜間のものとアップグレード前のもの）の数。 `0` ですべて保持します。7.5 までの既定は `7` でした |
| [`MYSQLDUMP_COMMAND`](../customization/retention.html#env_MYSQLDUMP_COMMAND) | `mariadb-dump --ssl-verify-server-cert=OFF` | データベースをダンプするコマンド |
| [`MYSQL_COMMAND`](../customization/retention.html#env_MYSQL_COMMAND) | `mariadb --ssl-verify-server-cert=OFF` | 復元時にダンプを再生するコマンド |
| [`BACKUP_COMMAND_TIMEOUT_SECONDS`](../customization/retention.html#env_BACKUP_COMMAND_TIMEOUT_SECONDS) | `3600` | ダンプと復元を実行できる時間 |

ロールオプション `allowBackupOps` を持つユーザーは、 **バックアップ** ページの **バックアップを作成** でいつでもバックアップを取ることもできます。保持設定によって削除されるのはこれらの自動バックアップだけで、数に含まれるのは使用可能なダンプを持つバックアップだけです。そのため、何晩も続けて失敗しても、最後の正常なバックアップが押し出されることはありません。

アップグレードでデータベースが変更される前に、ワーカーはまず通常のバックアップを、リリースごとに一度、 *Before the upgrade to &lt;version&gt;* という名前で取ります。これは **バックアップ** ページに表示されます。7.15.0 以降は夜間バックアップと合わせて保持数に数えられ、削除されます。それより前は削除されることはありませんでした。失敗した場合（ダンプツールがない、 `BACKUP_PATH` に書き込めないなど）、アップグレードは理由を示して停止するため、アップグレードが中途半端なデータベースでアプリが起動することはありません。 [`UPGRADE_BACKUP`](../customization/retention.html#env_UPGRADE_BACKUP)`=0` にすると、バックアップなしでアップグレードします。

コマンドは、最初の単語がローカルに存在すれば、 `docker exec <container> mysqldump` のようなラッパーでもかまいません。7.3.0 からはシェルなしで実行されます。引用符とコマンドの環境の `$NAME` は使えますが、 `;` 、 `|` 、 `&&` 、 `>` 、 `<` は拒否されます。

---

## データベースの権限

ダンプは [`DB_USER`](../customization/server.html#env_DB_USER) として実行され、アプリケーション自体が必要とする以上の権限は不要です。

```sql
CREATE USER 'ansibleforms'@'%' IDENTIFIED BY '<password>';
GRANT ALL PRIVILEGES ON `AnsibleForms`.* TO 'ansibleforms'@'%';
```

ダンプは `--no-tablespaces` で取られるため、サーバー全体の `PROCESS` 権限は不要です。また、実行中のプロセスを表すテーブル（ `nodes` 、 `cache_epochs` 、 `designer_lock` 、 `runner_leases` 、 `runner_checks` ）はスキップされます。復元は同じユーザーで再生されます。ユーザーが `root` のようにすべてのデータベースに対する権限を持っている場合、 **ステータス** ページの **データベースユーザー** チェックに警告が表示されます。

---

## バックアップの内容

各バックアップは `BACKUP_PATH` の下のフォルダーで、UTC のタイムスタンプ（ `YYYYMMDDHHmmss` ）にちなんだ名前が付き、次のものを含みます。

| ファイル | 内容 |
|------|---------|
| `ansibleforms.sql` | `AnsibleForms` データベースのダンプ。ユーザー、グループ、認証情報、ジョブ、設定、監査証跡 |
| `config.yaml` | [`CONFIG_PATH`](../customization/paths.html#env_CONFIG_PATH) にあるファイル。 7.11.0 から非推奨で、存在する間のみ |
| `forms/` | [`FORMS_FOLDER_PATH`](../customization/paths.html#env_FORMS_FOLDER_PATH) にあるフォルダー |
| `roles/`, `categories/`, `constants/` | [`ROLES_PATH`](../customization/paths.html#env_ROLES_PATH) 、 [`CATEGORIES_PATH`](../customization/paths.html#env_CATEGORIES_PATH) 、 [`CONSTANTS_PATH`](../customization/paths.html#env_CONSTANTS_PATH) にあるフォルダー（ 7.11.0 から） |
| `workflows/`, `vars/`, `inventories/` | [`WORKFLOWS_PATH`](../customization/paths.html#env_WORKFLOWS_PATH) 、 [`VARS_FILES_PATH`](../customization/paths.html#env_VARS_FILES_PATH) 、 [`INVENTORY_PATH`](../customization/paths.html#env_INVENTORY_PATH) にあるフォルダー（ 7.11.0 から） |
| `staging/` | [`FORMS_STAGING_PATH`](../customization/paths.html#env_FORMS_STAGING_PATH) にあるフォルダー（ 7.11.0 から） |
| `managed.env` | 設定ページが書き込む環境ファイル。 `ENCRYPTION_SECRET` 、 `ENCRYPTION_SECRET_PREVIOUS` 、 `ACCESS_TOKEN_SECRET` は含みません |
| `meta.yaml` | バックアップの説明 |

各フォルダーにはシンボリックリンクも含まれ、 `<folder>-links.json` に一覧されます。設定されていないフォルダーや存在しないフォルダーは除かれます。バックアップページには、含まれるフォルダーごとに一つのフィールドが表示されます。

[`ANSIBLE_PATH`](../customization/paths.html#env_ANSIBLE_PATH) にあるプレイブックはバックアップに **含まれません** 。ランナーのものであり、大きくなることがあるためです。リポジトリに置くか、そのフォルダーまたは永続ボリュームを自分でバックアップしてください。

ダンプに失敗したバックアップは再び削除され、エラーとしてログに記録されます。 **ステータス** ページは、バックアップがないとき、または最新のものが 2 日より古いときに警告し、最新のものに使用可能なダンプがないときは問題として表示します。ダンプツールが存在するかも確認します。

[`OLD_BACKUP_DAYS`](../customization/retention.html#env_OLD_BACKUP_DAYS) は、代わりにデザイナーの復元ポイントを保持します（既定は 60 日）。

---

## ダウンロードとインポート

バックアップは、 **バックアップ** ページから一つの `.tar.gz` ファイルとしてホストの外に持ち出し、元のホストや別のホストに取り込むことができます。

| 操作 | 動作 |
|---|---|
| **ダウンロード** | バックアップの行メニューとそのページにあります（7.4.0 から）。バックアップフォルダーを `ansibleforms-backup-<folder>.tar.gz` として保存します。 |
| **バックアップをインポート** | リストの上にあります（7.11.0 から）。ダウンロードしたファイルと、任意の説明（アーカイブ自体の説明を置き換えます）を受け取り、新しいバックアップとしてリストに追加します。この時点では何も復元されません。 |

インポートできるのは最大 10 GiB、展開後は 20 GiB までです。AnsibleForms が作成したバックアップではないアーカイブや、データベースダンプのないアーカイブは拒否されます。どちらの操作も [監査証跡](../observability/audit-log.html) に記録されます。ダウンロードしたファイルには、データベース全体と、 `DB_PASSWORD` などのほかの認証情報を含む環境ファイルが入っているので、インスタンス自体と同じように安全に保管してください。

---

## バックアップの復元

[**バックアップ** ページ](../gui/administration.html#restore) から、 **復元する前に新しいバックアップを作成する** をオンにして復元します。復元では次のことが行われます。

* `ansibleforms.sql` を再生し、データベース全体を置き換えます。7.3.0 からは、古いリリースのバックアップはその後、新しいリリースの起動時と同じように再びアップグレードされ、失敗したパッチは報告されます。7.14.0 からは、バックアップに含まれない、新しいリリースで追加されたテーブルは、そのアップグレードの前に削除されます。そうしないと、AWX 接続のトークンやメールサーバーのログイン情報が失われることがありました
* バックアップに `config.yaml` があれば書き戻し、含まれる各フォルダーをバックアップのコピーに置き換えます。バックアップにないファイルは残さずに削除され、フォルダーのリンクとモードは維持され、コピーに失敗するとフォルダーはロールバックされます。フォームだけを含む 7.11.0 より前のバックアップのように、バックアップに含まれないフォルダーはそのまま残ります
* `managed.env` は **復元しません** 。バックアップ元のホストを表すものだからです。 **環境を復元** ボタンを押すと要求に応じて戻し、現在のファイルを `.env.bak` として残します。再起動が必要です。

古いリリースに戻すには、 **そのリリース** を実行している状態で、または手動でバックアップを復元します。新しいリリースでは決して復元しないでください。データベースがすぐに再びアップグレードされてしまいます。 [古いリリースに戻す](../upgrading/index.html#going-back-to-an-older-release) を参照してください。

使用可能なダンプのないバックアップは拒否されます。7.14.0 からは、ダンプが途中で切れているバックアップも、何かを変更する前に拒否されます。復元が途中で失敗すると、データベースは一部だけ復元された状態になります。原因を修正し、AnsibleForms が再起動する前に再度復元してください。

バックアップの取得時に実行中だったジョブは、追跡するものがもうないため、 `abandoned` として戻ります。

新しいホストでは、復元の前に同じ `ENCRYPTION_SECRET` を設定してください。そうしないと、保存されている認証情報を復号できません。キーが異なる場合は、 [復元の方法](../security/secrets/backups-and-loss.html#restoring-it) を参照してください。
