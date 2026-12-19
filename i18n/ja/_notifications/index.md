---
layout: default
title: 通知
nav_order: 1
permalink: /notifications/
translated_from: b22a59a5bace18204c53c26d766d1b09035f1166
---

# 通知
{: .no_toc }

AnsibleForms が誰に、いつ、どこへ知らせるか
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## 送られるもの

AnsibleForms はジョブについて 3 つの方法で知らせます。フォームが求めるメールやチャネルメッセージ、承認依頼、そしてアプリ自体の表示です。

| 内容 | いつ | 誰に | 設定場所 |
|---|---|---|---|
| [ジョブ通知](notifications/jobs.html) | ジョブが終わる、または何かが起きる（起動、承認、削除...） | フォームの `recipients` と `channels` | フォームの `notifications` |
| [承認依頼](notifications/approvals.html) | ジョブが各段階で承認を待つとき。段階が決まると短いフォローアップ | 承認の `notifications` と `channels` | フォームの `approval` |
| [ベル](notifications/in-the-app.html#the-bell) | あなたを待つもの：一時停止したジョブ、承認、Runner、失敗した Pull | あなた、ヘッダーで | なし：ロールに従います |
| [デスクトップ通知](notifications/in-the-app.html#desktop-notifications) | 起動したジョブが終わる、ジョブがあなたの承認を待つ | あなた、このブラウザーで | **プロフィール > 個人設定** |

---

## 送り先

メールとチャネルメッセージは、管理者が **接続 > 通知** で追加する[通知チャネル](notification-channels.html)を通ります。メールサーバー、Microsoft 365、Slack、Microsoft Teams、Telegram、Webhook です。フォームは名前で指定します。リポジトリや config seed に置くこともできます。[コードとして](notifications/as-code.html)を参照してください。

送れなかった通知はログに書かれます。ジョブや承認を失敗させることはありません。

---

## このセクション

| ページ | 内容 |
|---|---|
| [通知チャネル](notification-channels.html) | メールサーバーとチャットチャネル、種類ごとに 1 ページ |
| [ジョブ通知](notifications/jobs.html) | フォームの `notifications`：誰がいつジョブを知るか |
| [承認依頼](notifications/approvals.html) | 承認を求める、メッセージから承認・却下する、フォローアップ |
| [アプリ内](notifications/in-the-app.html) | ベルとデスクトップ通知 |
| [コードとして](notifications/as-code.html) | リポジトリや config seed 内のチャネル |
