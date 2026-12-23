---
layout: default
title: "チャネル"
nav_order: 5
has_children: true
has_toc: false
redirect_from:
  - /notification-channels/testing.html
permalink: /notification-channels.html
translated_from: a9890260c15489e264d0d5d1b62ca55abd022cc5
---

# 通知チャネル
{: .no_toc }

メールとチャットの送り先：メール、Slack、Teams、Telegram、Webhook
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## チャネルとは

通知チャネルは、AnsibleForms がメッセージを送れる送り先の 1 つです。メールサーバー、Slack のチャネル、Microsoft Teams のチャネル、Telegram のチャット、または JSON を受け付ける任意の Web アドレスです。管理者がチャネルを一度追加すれば、フォームは `notifications` と `approval` の中で `channels:` を使ってそれを指定します。夜間パッチのフォームが `ops-teams` を指定していれば、Teams の Webhook が変わったときも、すべてのフォームではなくその 1 つのチャネルで変更します。

送れなかったメッセージはログに書かれます。対象のジョブや承認を失敗させることはありません。

---

## 種類

各チャネルは、作成時に選ぶ 1 つの種類を持ちます。種類ごとにこのサイトのページがあります。

- [メール](notification-channels/mail.html)：SMTP サーバー経由のメール。承認依頼で最もよく使われます。
- [Microsoft 365](notification-channels/microsoft-365.html)：パスワードの代わりにアプリの登録を使う、Microsoft 365 経由のメール（7.6.0 から）。
- [Slack](notification-channels/slack.html)：受信 Webhook、または 7.12.0 からは Slack アプリによる Slack チャネルへのメッセージ。
- [Microsoft Teams](notification-channels/teams.html)：Workflows の Webhook による Teams チャネルへのカード。
- [Telegram](notification-channels/telegram.html)：Telegram のチャットへのボットからのメッセージ。
- [Webhook](notification-channels/webhook.html)：チケット管理ツールなど任意の HTTP エンドポイントへの、テンプレートから組み立てた JSON リクエスト。

7.12.0 から、Slack、Teams、Telegram、メールに送る承認依頼には、ジョブへのリンクに加えて **承認** と **却下** が付きます。[承認依頼](notifications/approvals.html) を参照してください。

---

## チャネルの追加

チャネルは **接続 > 通知** にあります。一覧には、各チャネルが有効かどうかと、名前、種類、説明が表示され、既定のメールサーバーでは種類の後に **既定** のピルが付きます。

**通知チャネルを追加** を押すと、ステップ形式のダイアログが開きます。まず **チャネル** で、フォームが `channels:` に書く名前と、任意の説明を入力します。次に **種類** を選びますが、これは後から変更できません。その後のステップは種類によって異なり、各種類のページで説明しています。メールチャネルは認証情報と送信者、Slack のチャネルは配信方法に続いて Webhook または Slack アプリ、Teams のチャネルは Webhook、Telegram のチャネルはボット、Webhook はエンドポイントとペイロードを尋ねます。

作成後、行をクリックするとチャネルのページが開き、 **詳細** の後にほかのステップがタブとして並び、右上に **テスト送信** 、 **削除** 、 **保存** があります。 **詳細** の **有効** スイッチでチャネルをオンまたはオフにします。オフのチャネルはスキップされ、ログにその旨が書かれます。メールチャネルには **既定** スイッチもあります。これをオフにするには、別のチャネルを既定にするしかありません。どちらも **保存** で書き込まれます。行メニューにも同じ操作があります： **編集** 、 **有効にする** または **無効にする** 、メールの **既定にする** 、 **テスト送信** 、 **削除** 。

---

## チャネルを変更できるユーザー

管理者と、ロールオプション `showConnectionsSettings` を持つユーザーです。このようなユーザーは、管理者だけが指定できる認証情報を選べません（ [認証情報を変更できるユーザー](credentials.html#who-may-change-a-credential) を参照）。Webhook のアドレスや Telegram の Bot API アドレスなど、チャネルの送信先を変更すると、同じ変更で認証情報を選ばない限り、チャネルは指定していた認証情報を外します。これにより、誰も選んでいないのにトークンが新しい送信先に送られることはありません。Microsoft 365 経由で送信するメールチャネルでは、 **送信元アドレス** と **送信方法** を変更できるのは管理者だけです。

[構成シード](seed/) で宣言されたチャネルは、このページでは読み取り専用ですが、テストはできます。チャネルはリポジトリに置くこともできます。[コードとして](notifications/as-code.html) を参照してください。
