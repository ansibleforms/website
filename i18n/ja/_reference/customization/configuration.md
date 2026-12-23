---
layout: default
title: "設定"
parent: "環境変数"
nav_order: 5
translated_from: 9bc9a56287827f155bfa6ff2594b13ec09cc95f1
---

# 設定
{: .no_toc }

構成シード、設定の保存場所、git と ytt
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

設定の取得元（構成シード、データベース、git、ytt テンプレート）を決めるには、これらを変更します。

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

## ロール、カテゴリ、定数の保存場所

ロール、カテゴリ、定数は、それぞれ自身のファイルから次の順序で読み込まれます。

1. 用途の種類 **ロール** 、 **カテゴリ** 、 **定数** を持つリポジトリ: `controller_roles:`, `controller_categories:` または `controller_constants:` を持つそのファイル、なければルートにある以前の結合ファイル（非推奨）。
2. それ以外は、そのキーを持つローカルフォルダーのファイル: [`ROLES_PATH`](paths.html#env_ROLES_PATH) 、 [`CATEGORIES_PATH`](paths.html#env_CATEGORIES_PATH) 、 [`CONSTANTS_PATH`](paths.html#env_CONSTANTS_PATH) 。
3. それ以外は、 `config.yaml` に残っているもの（非推奨、下記を参照）。

[git での設定](../repositories/config-as-code.html#roles-categories-and-constants) 、 [ロール](../repositories/roles.html) 、 [カテゴリ](../repositories/categories.html) 、 [定数](../repositories/constants.html) を参照してください。

### config.yaml は非推奨
{: .no_toc }

7.11.0 から `config.yaml` は非推奨で、 8.0 では読み込まれなくなります。起動時に、復元ポイントを作成した後、アプリはその `roles:` 、 `categories:` 、 `constants:` を `ROLES_PATH` の `roles.yaml` 、 `CATEGORIES_PATH` の `categories.yaml` 、 `CONSTANTS_PATH` の `constants.yaml` へコメントごと移動します。 [`ENABLE_CONFIG_IN_DATABASE`](#env_ENABLE_CONFIG_IN_DATABASE) によってデータベースに保持されたコピーにも同じことを行います。キーが移動されるのは、どのリポジトリもそれを保持しておらず、そのフォルダーにまだそのキーを持つファイルがない場合だけです。

移動できないものは `config.yaml` に残り、 8.0 まではそこから読み込まれ、サーバーログにそう記録されます。 ytt テンプレートや、 ConfigMap からマウントしたファイルのようにアプリが書き込めないファイルです。そのようなキーは手作業で専用のファイルか、それ用のリポジトリへ移してください。

`CONFIG_PATH` と `ENABLE_CONFIG_IN_DATABASE` は、設定されている間は起動時に警告をログに記録します。 `PUT /api/v2/settings/importConfig` と `PUT /api/v2/settings/exportConfig` の呼び出しも毎回同様です。 **設定 > システム > 全般** には **設定** タブがなくなりました。 **Config seed file** は、ページが最初に開く **サーバー** タブにあります。

---

## 変数

このグループのすべての変数と、その型、既定値、説明：

{% include env_vars_table.html group="configuration" %}
