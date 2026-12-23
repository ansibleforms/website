---
layout: default
title: "プロフィール"
nav_order: 7
has_children: true
has_toc: false
description: "アカウント、個人設定、通知、パスワード、権限、承認、API トークン"
permalink: /profile/
translated_from: d9704a397d1d0b9e30bbd3e9813cdeb5a2ab9aff
---

# プロフィール
{: .no_toc }

アカウント、個人設定、通知、パスワード、権限、承認、API トークン
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

すべてのユーザー向けです。自分のアカウント、個人設定、通知、パスワード、権限、承認、API トークンについて説明します。

プロフィールは、右上のアバターから **プロフィール** を選んで開きます。

---

## ビューを開く

左側のメニューには、プロフィールのビューがアルファベット順に並んでいます。各ビューには固有のアドレスがあるため、直接リンクできます。

| ビュー | アドレス |
|---|---|
| アカウント | `/profile/account` |
| API トークン | `/profile/token` |
| 承認 | `/profile/approvals` |
| 通知 | `/profile/notifications` |
| パスワード | `/profile/password` |
| 権限 | `/profile/permissions` |
| 個人設定 | `/profile/preferences` |

`/profile` だけを指定すると、メニューの最初のビューが開きます。ロールで許可されていないビューは表示されず、そのアドレスを開くと代わりに最初のビューが開きます。 **API トークン** は、ロールのいずれかに `allowApiTokens` ロールオプションがある場合にだけ、 **通知** は `showJobs` がある場合にだけ表示されます。

**承認** と **通知** は 7.12.0 で追加されました。 **承認** では、不在の間、自分の承認をほかの人に任せます。 [承認を委任する](approvals/delegating.html) を参照してください。

---

## このセクションの内容

各トピックはそれぞれのページで説明しています。

| ページ | 内容 |
|---|---|
| [アカウントとパスワード](account.html) | どのユーザーとしてサインインしているかと、ローカルアカウントのパスワードの変更 |
| [個人設定](preferences.html) | 言語、テーマ、日付、メニュー幅 |
| [通知](notifications.html) | ジョブについてのデスクトップ通知と、通知の対象になるジョブ |
| [権限](permissions.html) | ロールで何が許可されているか |
| [承認](approvals.html) | ジョブの承認と、不在の間の承認の委任 |
| [API トークン](api-token.html) | スクリプトや AI エージェント用のトークンを作成する |
