---
layout: default
title: "変更のプル"
parent: "Git リポジトリ"
nav_order: 3
translated_from: 469902fad0e3bc2ac8813228079223ea338db544
---

# 変更のプル
{: .no_toc }

スケジュール、手動、API によるプルと、ローカルの変更
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## 変更のプル

リポジトリは、スケジュールに従って、起動時に、ページから、または API を通じてプルされます。Webhook のエンドポイントはありません。7.9.0 以降、オフにしたリポジトリはどの方法でもプルされません（ [リポジトリをオフにする](adding.html#turning-a-repository-off) を参照）。

| トリガー | 方法 |
|---|---|
| スケジュール | **定期プルを有効にする** と **プルのスケジュール** 。たとえば `0 * * * *` で 1 時間ごと |
| 起動時 | **アプリ起動時にプル** で、リポジトリをクローンするか、すでにクローン済みならプルします |
| 設定ページ | 行メニューの **プル** 、または一覧の上の **すべてプル** (7.7.0 からはその横の **すべてプッシュ** で、まだプッシュしていない変更があるリポジトリをすべてプッシュします) |
| デザイナー | **読み込み (リポジトリ)** 。フォーム、カテゴリ、定数の再読み込みボタンで、フォームリポジトリをプルしてデザイナーを再読み込みします。デザイナーのロックを取得したときにも、先にすべてのフォームリポジトリがプルされます |
| API | `POST /api/v2/repository/<name>/pull` ( `showSettings` または `showConnectionsSettings` ) または `POST /api/v2/forms-repos/pull/<name>` (下記参照) |

7.11.0 からは、前回のプルが失敗したリポジトリは、プルが成功するまでヘッダーの [ベル](../notifications/in-the-app.html#the-bell) で数えられます。

### パイプラインや Webhook からプルする

AnsibleForms には専用の Webhook 受信機能はありませんが、CI ジョブや git サーバーの Webhook からプルのエンドポイントを呼び出せます。

```bash
curl -X POST -H "Authorization: Bearer $TOKEN" https://af.example.com/api/v2/repository/forms/pull
```

トークンは [API トークン](../profile/api-token.html) の説明に従い、ロールに `showSettings` または `showConnectionsSettings` を持つユーザーで作成します。 `/api/v2/forms-repos/pull/<name>` には代わりに `showDesigner` と `allowFormDesign` が必要で、デザイナーが有効になっている必要があります ( [`SHOW_DESIGNER`](../customization/features.html#env_SHOW_DESIGNER) )。 `GET /api/v2/repository/<name>` は `head`、 `pull_status`、 `pull_output` を返すため、パイプラインはプルの後にインスタンスがどのコミットで動いているかを確認できます。

### ローカルの変更

プルが、まだプッシュしていない作業を上書きすることはありません。どのプルも、まず作業ツリーに、コミットしていない変更とプッシュしていないコミットがないかを確認します。

| プル | まだプッシュしていない変更がある場合 |
|---|---|
| スケジュールによるプル | スキップされます。誰かがデザイナーのロックを持っている間も同様です |
| **すべてプル** | スキップされ、メッセージにリポジトリの名前が示されます。ほかのリポジトリはプルされます |
| **プル** 、または API | 拒否され（API では `409` ）、下のメッセージが表示されます |

```
Repository '<name>' has changes not pushed yet: push them first (Push), or reset the repository to discard them
```

変更をプッシュするか、行メニューの **リセット** で破棄してください。リセットは作業ツリーを削除して再度クローンします。
