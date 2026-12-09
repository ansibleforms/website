---
layout: default
title: 設定
parent: 環境変数
nav_order: 5
translated_from: 764eecd198486ecf90c20c13cf5df2062957cd53
---

# 設定
{: .no_toc }

構成シード、デザイナーの内容の保存場所、git と ytt
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

構成シードで設定を宣言し、git や ytt テンプレートを使うには、これらを変更します。

---

## 例

マウントした構成シードを適用して 5 分ごとに確認します。 `docker-compose.yml` では次のようにします。

```yaml
    environment:
      - CONFIG_SEED_PATH=/seed/seed.yaml
      - "CONFIG_SEED_RELOAD_CRON=*/5 * * * *"
      - ALLOW_ENV_EDIT=0              # the environment is declared here, not on the settings pages
    volumes:
      - ./seed:/seed:ro
```

シードが無効な場合、サーバーは起動しません。ファイル形式については [構成シード](../seed/) を参照してください。

---

## デザイナーの内容の保存場所

7.11.0 以降、デザイナーの内容はデータベースに保存されます。フォーム、ロール、カテゴリ、定数、ワークフロー、vars ファイル、インベントリ、実行環境です。プレイブックはファイルのままで、 [`ANSIBLE_PATH`](paths.html#env_ANSIBLE_PATH) またはリポジトリの作業ツリーにあります。

| 内容 | 取得元 |
|---|---|
| リポジトリのファイル | その作業ツリー。clone、pull、push のたびにデータベースへ読み込まれます。デザイナーでの保存は作業ツリーにもファイルを書き込むので、 **プッシュ** でコミットされます |
| ローカルファイル | データベースのみ。それぞれ直近 10 バージョンを保持し、デザイナーの **復元** でバックアップから戻せます |

ローカルのインベントリと vars ファイルは、変更のたびに [`INVENTORY_PATH`](paths.html#env_INVENTORY_PATH) と [`VARS_FILES_PATH`](paths.html#env_VARS_FILES_PATH) にも書き出されます。アプリのファイルを共有するランナーや、パスで読み込むプレイブックのためです。

### 7.11.0 へのアップグレード
{: .no_toc }

7.11.0 の初回起動時に、アップグレード前のバックアップの後で、以前の内容が一度だけインポートされます。

1. 基本設定。データベースにコピーがあればそれ、なければフォームリポジトリの `config.yaml`、それもなければ `CONFIG_PATH` のファイル。そのロール、カテゴリ、定数は、リポジトリがすでにそのキーを提供していない限り、ローカルファイル `roles.yaml` 、 `categories.yaml` 、 `constants.yaml` になります。
2. ローカルフォルダ： `FORMS_FOLDER_PATH` （フォーム用のリポジトリがない場合）、 `VARS_FILES_PATH` 、 `INVENTORY_PATH` 、 `WORKFLOWS_PATH` 、 `CATEGORIES_PATH` 、 `CONSTANTS_PATH` 。
3. `FORMS_STAGING_PATH` で待機しているフォーム。最初のフォームリポジトリに移されます。

ディスク上のものは何も削除されず、インポートは再実行されません。 `CONFIG_PATH` 、 `ENABLE_CONFIG_IN_DATABASE` 、 `FORMS_FOLDER_PATH` 、 `FORMS_STAGING_PATH` 、 `WORKFLOWS_PATH` 、 `CATEGORIES_PATH` 、 `CONSTANTS_PATH` 、 `OLD_BACKUP_DAYS` は非推奨です。いずれかが設定されている間、サーバーは起動時に警告をログに出力し、8.0 で削除されます。設定 > 一般には **設定** タブがなくなり、 **構成シードファイル** は **サーバー** タブにあります。

`GET /api/v2/settings/config` は、設定 > ロール用に引き続きロールを `config_yaml` として返します。 `PUT /api/v2/settings/importConfig` 、 `PUT /api/v2/settings/exportConfig` 、 `GET /api/v2/config/mode` は `410 Gone` を返します。

---

## 変数

このグループのすべての変数と、その型、既定値、説明：

{% include env_vars_table.html group="configuration" %}
