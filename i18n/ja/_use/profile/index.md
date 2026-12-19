---
layout: default
title: プロフィール
nav_order: 4
description: アカウント、個人設定、パスワード、権限、承認、API トークン
has_children: true
has_toc: false
permalink: /profile/
translated_from: 39a0cb71e45ba689dc18f3b0baac828be95222cb
---

# プロフィール
{: .no_toc }

アカウント、個人設定、パスワード、権限、承認、API トークン
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

すべてのユーザー向け: 自分のアカウント、個人設定、パスワード、権限、承認、API トークンについて説明します。

プロフィールは、右上のアバターから **プロフィール** を選んで開きます。

---

## ビューを開く

左側のメニューには、プロフィールのビューがアルファベット順に並んでいます。各ビューには固有のアドレスがあるため、直接リンクできます。

| ビュー | アドレス |
|---|---|
| アカウント | `/profile/account` |
| API トークン | `/profile/token` |
| 承認 | `/profile/approvals` |
| パスワード | `/profile/password` |
| 権限 | `/profile/permissions` |
| 個人設定 | `/profile/preferences` |

`/profile` だけを指定すると、メニューの最初のビューが開きます。ロールで許可されていないビューは表示されず、そのアドレスを開くと代わりに最初のビューが開きます。 **API トークン** は、ロールのいずれかに `allowApiTokens` ロールオプションがある場合にだけ表示されます。

7.12.0 から、 **承認** で不在中の承認を別のユーザーに委任できます。 [承認](approvals.html) を参照してください。

---

## このセクションの内容

各トピックはそれぞれのページで説明しています。

| ページ | 内容 |
|---|---|
| [アカウント](account.html) | どのユーザーとしてサインインしているか |
| [個人設定](preferences.html) | 言語、テーマ、日付、メニュー幅、デスクトップ通知 |
| [パスワード](password.html) | ローカルアカウントのパスワードを変更する |
| [権限](permissions.html) | ロールで何が許可されているか |
| [API トークン](api-token.html) | スクリプトや AI エージェント用のトークンを作成する |
