---
layout: default
title: Microsoft Teams
parent: 通知チャネル
nav_order: 2.5
translated_from: 0f83cd0fc204c88de9b0a7708e9d1100ff8966c2
---

# Microsoft Teams
{: .no_toc }

Workflows の Webhook による Teams チャネルへのカード
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Webhook の作成

Teams はチャネルの Workflows の Webhook で投稿します。

1. Teams のチャネルで **...** > **Workflows** を開きます。
2. **Post to a channel when a webhook request is received** を選び、名前を付け、チームとチャネルを確認します。
3. 作成後にワークフローが表示する URL をコピーします。

---

## チャネル

**接続 > 通知** で、**通知チャネルを追加** から種類 **Microsoft Teams** を選びます。**Webhook** ステップの項目は 1 つです。

| 項目 | 意味 |
|---|---|
| Webhook | Workflows の Webhook の URL。 |

このアドレスは、誰でもチャネルに投稿できるようにするシークレットです。暗号化して保存され、一度保存すると二度と表示されません。

リポジトリや config seed では、チャネルは `type: teams` と `webhook_url: ${TEAMS_WEBHOOK}` です。[コードとして](../notifications/as-code.html)を参照してください。

---

## 投稿される内容

太字のタイトル、本文、ボタンのある Adaptive Card です。

| 内容 | ボタン |
|---|---|
| [ジョブ通知](../notifications/jobs.html) | ジョブへのボタン 1 つ |
| [承認依頼](../notifications/approvals.html) | **承認**、**却下**、**ジョブを開く**（7.12.0 から） |
| 決まった段階 | 短いフォローアップ 1 通「Job 42: approved by maria at 10:42」、ジョブへのボタン付き（7.12.0 から） |

**承認** と **却下** は、その選択を入れたジョブのレビューダイアログを AnsibleForms で開きます。投票はそこでのクリックです。**公開ルート URL** がなければ、メッセージにボタンは付きません。

投稿したカードは後から変更できません。承認の結果はフォローアップで届きます。

---

## テスト

チャネルのページや行メニューの **テスト送信** は、チャネルにテストメッセージを投稿します。[チャネルのテスト](testing.html)を参照してください。
