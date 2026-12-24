---
layout: default
title: "フォームとジョブ"
parent: "インターフェースの紹介"
nav_order: 1
redirect_from:
  - /gui/login.html
  - /gui/the-dashboard.html
  - /gui/a-form.html
  - /gui/form-json-preview.html
  - /gui/running-job.html
  - /gui/job-output.html
  - /gui/job-logs.html
  - /gui/multi-step.html
  - /gui/schedules.html
translated_from: 479c15da3ca2892df3ddc82f0da0ba95e07f7999
---

# フォームとジョブ
{: .no_toc }

サインイン、ダッシュボード、フォームの入力、そのジョブの追跡
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## ログイン

ユーザー認証のページです。ローカル、LDAP、Entra ID、OIDC の認証に対応しています。

![ログイン](../assets/screenshots/login.jpg)

---

## ダッシュボード

メインのダッシュボードには、利用できるすべてのフォームがカテゴリ別に表示されます。

![ダッシュボード](../assets/screenshots/dashboard.jpg)

ヘッダーの虫眼鏡、 `/` 、または `Ctrl+K` （Mac では `Cmd+K` ）で、自分が開けるフォームとページの検索が開きます。矢印キーで結果の間を移動し、 `Enter` で開きます。

アップグレードの後、すでに開いていたタブでは、ヘッダーの下に *AnsibleForms の新しいバージョンが利用可能です。* と表示されます。 **再読み込み** で新しいバージョンが読み込まれます。自動では再読み込みされないので、先にフォームに入力した内容を保存してください。

---

## フォーム

外部のデータソースと動的なフィールドを持つフォームの例です。

![フォームの例](../assets/screenshots/form.jpg)

---

## フォームの JSON プレビュー

ジョブを実行する前に、JSON のペイロードと Ansible に渡される追加変数をプレビューします。

![フォームの JSON プレビュー](../assets/screenshots/form-json.jpg)

---

## 実行中のジョブ

Ansible プレイブックをリアルタイムで実行し、出力をその場で表示します。

![実行中のジョブ](../assets/screenshots/run.jpg)

---

## ジョブの出力

実行した Ansible プレイブックの出力全体です。

![ジョブの出力](../assets/screenshots/job-output.jpg)

---

## ジョブのログ

すべてのジョブをステータスと時刻とともに表示します。左メニューでステータスごとに絞り込めます。

![ジョブのログ](../assets/screenshots/job-log.jpg)

---

## マルチステップ

マルチステップのジョブで、各ステップの出力がメインのジョブの下に表示されます。マルチステップフォームは 7 以降非推奨です。代わりに [ワークフロー](../workflows/) でプレイブック、テンプレート、承認をつなげます。

![マルチステップフォーム](../assets/screenshots/multistep.jpg)

---

## スケジュール

フォームを特定の時刻や間隔で実行するようにスケジュールします。 [cron の例](../faq.html#which-cron-expressions-can-i-use) では、よく使う式と、スケジュールがどのタイムゾーンで実行されるかを説明しています。

![スケジュール](../assets/screenshots/schedules.jpg)
