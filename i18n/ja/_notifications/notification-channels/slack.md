---
layout: default
title: Slack
parent: 通知チャネル
nav_order: 2
redirect_from:
  - /notification-channels/slack-and-teams.html
translated_from: 41aa8bc5d95db8de29026e874fa6765770713ee5
---

# Slack
{: .no_toc }

受信 Webhook による Slack チャネルへのメッセージ
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Webhook の作成

Slack は Slack アプリの受信 Webhook で投稿します。

1. [api.slack.com/apps](https://api.slack.com/apps) で、ワークスペースに **Create New App**（from scratch）を作ります。
2. **Incoming Webhooks** で **Activate Incoming Webhooks** をオンにします。
3. **Add New Webhook to Workspace** でチャネルを選び、許可します。
4. Webhook の URL `https://hooks.slack.com/services/...` をコピーします。

---

## チャネル

**接続 > 通知** で、**通知チャネルを追加** から種類 **Slack** を選びます。**Webhook** ステップの項目は 1 つです。

| 項目 | 意味 |
|---|---|
| Webhook | 受信 Webhook の URL。 |

このアドレスは、誰でもチャネルに投稿できるようにするシークレットです。暗号化して保存され、一度保存すると二度と表示されません。

リポジトリや config seed では、チャネルは `type: slack` と `webhook_url: ${SLACK_WEBHOOK}` です。[コードとして](../notifications/as-code.html)を参照してください。

---

## 投稿される内容

太字のタイトル、本文、ボタンのあるメッセージです。

| 内容 | ボタン |
|---|---|
| [ジョブ通知](../notifications/jobs.html) | ジョブへのボタン 1 つ |
| [承認依頼](../notifications/approvals.html) | **承認**、**却下**、**ジョブを開く**（7.12.0 から） |
| 決まった段階 | 短いフォローアップ 1 通「Job 42: approved by maria at 10:42」、ジョブへのボタン付き（7.12.0 から） |

**承認** と **却下** は、その選択を入れたジョブのレビューダイアログを AnsibleForms で開きます。投票はそこでのクリックです。**公開ルート URL** がなければ、メッセージにボタンは付きません。

受信 Webhook で投稿したメッセージも変更できません。承認の結果はフォローアップで届きます。

---

## テスト

チャネルのページや行メニューの **テスト送信** は、チャネルにテストメッセージを投稿します。[チャネルのテスト](testing.html)を参照してください。
