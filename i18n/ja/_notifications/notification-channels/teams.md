---
layout: default
title: "Microsoft Teams"
parent: "チャネル"
nav_order: 4
translated_from: 2f925084e9927c555812bd909b3a3f6fd2caa024
---

# Microsoft Teams
{: .no_toc }

Workflows の Webhook による Teams チャネルへのカード
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## 用途

Microsoft Teams チャネルは、チームの 1 つのチャネル（例えば運用チームの General チャネル）にカードを投稿します。夜間のパッチ実行の失敗や、ボタン付きの承認依頼などです。AnsibleForms は Workflows の Webhook、つまり Teams がそのチャネル用に発行するシークレットのアドレスを通じて投稿するので、Teams が AnsibleForms にアクセスする必要はありません。

---

## Teams での Webhook の作成

Webhook はチャネルのワークフローです。

1. Teams のチャネルで **...** を開き、 **Workflows** を選びます。
2. **Post to a channel when a webhook request is received** を選び、名前を付け、チームとチャネルを確認します。
3. 作成後にワークフローが表示する URL をコピーします。

Teams のチャネルごとに専用のワークフローが必要です。2 つのチャネルなら、ワークフローを 2 つ、AnsibleForms のチャネルを 2 つ追加します。

---

## 追加

**接続 > 通知** で **通知チャネルを追加** を押し、 `ops-teams` などの名前を付けて種類 **Microsoft Teams** を選びます。 **Webhook** ステップで尋ねるのは **Webhook** の 1 つだけで、コピーした URL を貼り付けます。

このアドレスを知っている人は誰でもチャネルに投稿できるため、AnsibleForms はこれをシークレットとして扱います。暗号化して保存され、一度保存すると二度と表示されません。変更するには新しいものを貼り付けます。

---

## 投稿される内容

各メッセージは、太字のタイトル、本文、その下のボタンを持つ Adaptive Card です。

- [ジョブ通知](../notifications/jobs.html) には、ジョブへのボタンが 1 つあります。
- [承認依頼](../notifications/approvals.html) には、7.12.0 から **承認**、 **却下**、 **ジョブを開く** があります。承認と却下は、その選択を入れたジョブのレビューを AnsibleForms で開き、承認者は必要ならサインインした後、そこで確定します。Teams では、Microsoft が公開アドレスで呼び出すボットがなければカードの中で投票を受け付けられませんが、AnsibleForms はそのようなボットを必要としません。
- 承認の段階が決まると、「Job 42: approved by maria at 10:42」のような短いフォローアップのカードが、ジョブへのボタン付きで届きます（7.12.0 から）。投稿したカードは変更できないため、チャネルはこのフォローアップで結果を知ります。

**公開ルート URL**（**システム > 全般** の **サーバー** タブ）がなければ、リンク先のアドレスがないため、カードにボタンは付きません。

---

## コードとして

リポジトリや構成シードでは、Webhook は環境変数から取るので、git に置かれることはありません。

```yaml
controller_notifications:
  - name: ops-teams
    type: teams
    webhook_url: ${TEAMS_WEBHOOK}
```

[コードとして](../notifications/as-code.html) を参照してください。

---

## テスト

チャネルのページや行メニューの **テスト送信** は、Teams のチャネルにテストカードを投稿します。テストは保存済みのチャネルを使うので、先に変更を保存してください。オフのチャネルでも動作し、失敗した場合はダイアログに理由が表示されます。
