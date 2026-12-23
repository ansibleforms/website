---
layout: default
title: "承認"
nav_order: 5
has_children: true
has_toc: false
translated_from: ba18c917823bc7a7112f5147e4a48d3883fd4a74
---

# 承認
{: .no_toc }

自分を待っているジョブを承認または却下し、不在の間は承認をほかの人に任せます
{: .fs-6 .fw-300 }

---

ジョブを承認するすべてのユーザー向けです。自分を待っているものと、不在の間に代わりに応答する人について説明します。

---

## 承認の仕組み

フォームは、実行前、または 2 つのステップの間で承認を求めることができます。その場合、ジョブはフォームが指定した人が応答するまで待機し、その応答に従って続行または終了します。

アプリで応答するほか、メッセージからも始められます。7.12.0 から、Slack、Microsoft Teams、Telegram、メールの依頼には **承認** と **却下** が付きます。 [Slack アプリ](../notification-channels/slack.html#voting-from-slack) では Slack 上でそのまま投票します。ほかの場合は AnsibleForms でジョブが開き、そこで確定します（[応答できる場所](approvals/answering.html#where-you-can-answer) を参照）。

不在の間は、委任によってほかの人に代わりに応答してもらえます。フォームで承認を求める方法は、フォームの作成者向けの [承認ポイント](../forms/approval.html) で説明しています。

---

## 承認でできること

以下はすべてリリース 7.12.0 で追加されました。承認者、段階、制限時間はフォームで設定し、それ以外はすべての承認で使えます。

| 対象 | 自分にとっての意味 | 詳細 |
|---|---|---|
| **複数の承認者（定足数）** | 3 人中 2 人など、必要な人数の異なる人が承認するまで、ジョブは待機します | [複数の承認者](../forms/approval.html#several-approvers) |
| **段階** | グループが順番に承認します。各段階にはそれぞれの承認者と定足数があります | [承認者と段階](../forms/approval.html#approvers-and-stages) |
| **グループとユーザー** | 承認者は、ロールのほかに、グループまたはユーザーでも指定できます | [承認者と段階](../forms/approval.html#approvers-and-stages) |
| **制限時間** | 時間内に誰も決めなければ、ジョブは自動的に却下または承認されます | [制限時間](../forms/approval.html#a-time-limit) |
| **委任** | 不在の間、ユーザー、グループ、ロールが代わりに応答します | [承認を委任する](approvals/delegating.html) |
| **メッセージからの応答** | Slack、Teams、Telegram、メールに **承認** と **却下** が付きます | [応答できる場所](approvals/answering.html#where-you-can-answer) |
| **コメントと投票** | 理由を書くことができ、ジョブには誰が、いつ、誰の代わりに投票したかが表示されます | [投票した人](approvals/answering.html#who-voted) |

必ず 2 人目が確認するように、2 つの規則があります。7.3.0 からは自分が起動したジョブを承認できず、7.12.0 からは同じジョブの 2 つの段階を承認できません。どちらの規則もフォームで解除できます。

---

## このセクションの内容

各トピックはそれぞれのページで説明しています。

| ページ | 内容 |
|---|---|
| [承認への応答](approvals/answering.html) | アプリ、Slack、または Teams、Telegram、メールのメッセージから、ジョブを承認または却下する |
| [承認を委任する](approvals/delegating.html) | 不在の間、ほかの人に代わりに承認してもらう |
| [委任の管理](approvals/managing.html) | 委任できる人と、すべてのユーザーの委任 |
