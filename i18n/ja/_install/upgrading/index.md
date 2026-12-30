---
layout: default
title: "アップグレード"
nav_order: 3
has_children: true
has_toc: false
permalink: /upgrading/
translated_from: dfe42294c177845db49eaa2f18203090e45e26a0
---

# アップグレード
{: .no_toc }

AnsibleForms を新しいリリースに移行します
{: .fs-6 .fw-300 }

---

稼働中のインスタンスの管理者向けです。インストールしたときと同じ方法で、新しいリリースに移行します。

---

## このセクションの内容

アップグレードの手順は、AnsibleForms をどの方法でインストールしたかによって異なります。それぞれの方法を個別のページで説明しています。

| ページ | 内容 |
|---|---|
| [v7 へのアップグレード](../upgrade-7.html) | 7 に移行する前に、6.5 のうちに変更しておくこと |
| [インストーラーで](../installation/installer.html#upgrade) | インストーラーで作成した、またはインストーラーが引き継げるインストールに対する `ansibleforms-installer upgrade` 。バックアップ、リリースノート、ロールバック |
| [Docker](docker.html) | 新しいイメージを pull し、同じ設定でコンテナーを作り直します |
| [Docker Compose](docker-compose.html) | 新しいイメージを pull し、docker-compose プロジェクトを再起動します |
| [ソースから](from-source.html) | 新しいコードを pull し、再ビルドしてアプリケーションを再起動します |
| [Kubernetes](kubernetes.html) | チャートリポジトリを更新し、自分の values で `helm upgrade` を実行します |

{: .note }
> **まずバックアップ** アップグレードの前にバックアップを取ってください（ **設定 → バックアップ** ）。データベースのスキーマは新しいリリースの初回起動時にアップグレードされるため、問題が起きたときにはバックアップがロールバックの起点になります。7.3.0 以降は、古いリリースからアップグレードする前にワーカー自身もリリース名を付けたバックアップを取ります。ただし [`UPGRADE_BACKUP`](../customization/retention.html#env_UPGRADE_BACKUP) が `0` の場合は取りません。

受け取るリリースは、実行しているイメージのタグによって決まります。 `latest` は最新のメジャーバージョンを追いかけ、 `7` のようなタグはそのメジャーバージョンに留まります。すべてのタグは [イメージタグ](../installation/#image-tags) に記載されています。

---

## 7.13 から 7.14 へ

7.14.0 では設定が用途ごとにまとめられ、いくつかはなくなるか、読み込まれ方が変わりました。どの方法でも、アップグレードの後に次の点を確認してください。

* **移動した設定**: ジョブの設定は専用のページ **設定 > システム > ジョブ** に、サインイン、トークン、HTTPS、ヘッダー、式の設定は **設定 > システム > セキュリティ** にあります。 **SSH** 、 **チャットアシスタント** 、 **MCP** は **接続** から **システム** に移りました。値はそのまま残ります
* **コンソールのログレベル**: コンソールは [`LOG_LEVEL`](../customization/logging.html#env_LOG_LEVEL) に従います。 `LOG_CONSOLE_LEVEL` （未設定なら `notice` ）がそれと異なっていた場合、 `docker logs` や `kubectl logs` に表示される行は以前より増えるか減ります
* **ジョブ出力のフィルター**: 既定値は `[low]` というテキストではなく、 `low` という単語になりました。自分で設定した値は残ります（ [ジョブを追跡する](../jobs/following.html#follow-a-job) を参照）
* **サーバーログの検索**: 正規表現ではなく、入力したテキストを探します

四つの変数は読み込まれなくなりました。環境から削除してください。まだ設定されているものは起動時にログに名前が示され、リポジトリの `controller_general:` にあるものは無視されて、プルの出力に名前が示されます。

| 変数 | 現在の動作 |
|---|---|
| `LOG_CONSOLE_LEVEL` | `LOG_LEVEL` がコンソールのレベルにもなります |
| `JOBS_LIST_SIZE` | ジョブ一覧には、すべてのジョブがページに分けて表示されます |
| `LOG_VIEW_LINES` | サーバーログには、すべての行がページに分けて表示されます |
| `RTE_FILES_MAX_MB` | ランナーに送るフォルダーにサイズの制限はありません |

移動したページの古いアドレスは見つからなくなり、リダイレクトもされません。それらを使うブックマークやリンクを変更してください。

| 7.13 まで | 7.14.0 から |
|---|---|
| `/settings/general/authentication` | `/settings/security` |
| `/settings/general/security` | `/settings/security` 。起動時の検証、マスクする extravars、ユーザーのフィールドは `/settings/jobs` |
| `/settings/general/jobs` | `/settings/jobs` 。フォルダーは `/settings/general/folders` |
| `/settings/environment` | `/settings/labels` |
| `/observability/resources` | `/observability/compute` 、 `/observability/memory` 、 `/observability/network` 、 `/observability/storage` |
| `/observability/summary/<tab>` | `/observability/jobs/<tab>` |

---

## 古いリリースに戻す

古いリリースは、新しいリリースがアップグレードしたデータベースでも起動し、正常に見えることがありますが、アップグレードで移されたものの一部を見つけられなくなります。何を復元するかは、戻る先のリリースによって決まります。

| 戻る先 | 復元するもの | 理由 |
|---|---|---|
| 7.11.0 以降 | なし | これらのリリースは同じデータベースとファイルを読み取ります |
| 7.8.0 から 7.10.x | バックアップの `config.yaml` 、またはバックアップ全体 | ロールは 7.11.0 で、カテゴリと定数は 7.9.0 で、`config.yaml` から専用のフォルダーに移されました。これらがないとフォームは表示されず、ジョブも実行されません |
| 7.7.x 以前 | バックアップ全体 | 7.8.0 では 1 回限りのスケジュールの日時の保存方法も変わり、7.6.0 では設定の列の名前が変わりました |
| 6.5 | バックアップ全体 | AWX の接続、メールの設定、データソースの定義は移されたか削除されており、6.5 はフォームの代わりにスキーマのページを表示します |

アップグレードの **前** に作成したバックアップを使ってください。自分で取ったもの、または 7.3.0 以降で AnsibleForms がデータベースをアップグレードする前に自ら作成するもの（説明は *Before the upgrade to* と新しいバージョン）です。新しいリリースで作成したバックアップの `config.yaml` は空です。全体を復元すると、バックアップの後に保存したものはジョブも含めてすべて失われます。

どの方法にも、次の 3 点が当てはまります。

* **先にデータベースを空にして** から、バックアップを読み込みます。そうしないと、新しいリリースにしかないテーブルが残り、次のアップグレードを混乱させます
* 7.11.0 より前に戻る場合は、 `config.yaml` を戻したら **フォルダー `roles` を削除します** 。7.9.0 より前に戻る場合は `categories` と `constants` も削除しますが、これらを使う 7.9 と 7.10 では決して削除しないでください。古いリリースは削除対象のフォルダーを無視しますが、次のアップグレードでは `config.yaml` の代わりに使われてしまいます
* アップグレードで MySQL が 9.7 に移行した場合は、 **MySQL を 9.7 のままにします** 。MySQL 8.4 は 9.7 のファイルでは起動を拒否しますが、AnsibleForms の古いリリースは 9.7 で動作します

それぞれの方法の手順は、各ページの **ロールバック** にあります： [Docker Compose](docker-compose.html#roll-back) 、 [Docker](docker.html#roll-back) 、 [ソースから](from-source.html#roll-back) 、 [Kubernetes](kubernetes.html#roll-back) 。 [インストーラー](../installation/installer.html#load-a-backup-by-hand) は新しいバージョンが応答しないときに独自のロールバックを提案し、データベースと、インストーラー 7.14.0 からは 7.11.0 より前のバージョンの `config.yaml` を復元します。Kubernetes での外部データベースは自分で復元してください。
