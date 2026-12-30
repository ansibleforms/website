---
layout: default
title: "Slack"
parent: "チャネル"
nav_order: 3
redirect_from:
  - /notification-channels/slack-and-teams.html
translated_from: a0deb8ec763ead88c19a1bfc317092d2896fb4e1
---

# Slack
{: .no_toc }

受信 Webhook による Slack チャネルへのメッセージ
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## 用途

Slack チャネルは、Slack ワークスペースの 1 つのチャネル（例えば `#ops`）にメッセージを投稿します。夜間のパッチ実行の失敗や、チームがスマートフォンから対応できる承認依頼などです。AnsibleForms は受信 Webhook、つまり Slack がそのチャネル用に発行するシークレットのアドレスを通じて投稿するので、Slack が AnsibleForms にアクセスする必要はありません。

投稿方法、つまり **配信方法** は 2 つあります。 **受信 Webhook** が最も簡単で、その承認と却下のボタンは AnsibleForms を開き、承認者はそこで確定します。7.12.0 からの **Slack アプリ** では、[Slack からの投票](#voting-from-slack) で説明するように、承認者が Slack 上で投票できます。

---

## Slack での Webhook の作成

受信 Webhook は Slack アプリに属し、そのアプリはワークスペースに一度だけ作成します。

1. [api.slack.com/apps](https://api.slack.com/apps) で **Create New App**、次に **From scratch** を選び、ワークスペースを選びます。
2. **Incoming Webhooks** で **Activate Incoming Webhooks** をオンにします。
3. **Add New Webhook to Workspace** を選び、 `#ops` などのチャネルを選んで許可します。
4. Webhook の URL をコピーします。 `https://hooks.slack.com/services/` で始まります。

Slack のチャネルごとに専用の Webhook が必要です。 `#ops` と `#dba-approvals` なら、Webhook を 2 つ、AnsibleForms のチャネルを 2 つ追加します。

---

## 追加

**接続 > 通知** で **通知チャネルを追加** を押し、 `ops-slack` などの名前を付けて種類 **Slack** を選びます。 **配信方法** ステップ（7.12.0 から）では **受信 Webhook** のままにします。 **Webhook** ステップで尋ねるのは **Webhook** の 1 つだけで、コピーした URL を貼り付けます。

このアドレスを知っている人は誰でもチャネルに投稿できるため、AnsibleForms はこれをシークレットとして扱います。暗号化して保存され、一度保存すると二度と表示されません。変更するには新しいものを貼り付けます。

---

## 投稿される内容

各メッセージには、太字のタイトル、本文、その下のボタンがあります。

- [ジョブ通知](../notifications/jobs.html) には、ジョブへのボタンが 1 つあります。
- [承認依頼](../notifications/approvals.html) には、7.12.0 から **承認**、 **却下**、 **ジョブを開く** があります。承認と却下は、その選択を入れたジョブのレビューを AnsibleForms で開き、承認者は必要ならサインインした後、そこで確定します。
- 承認の段階が決まると、「Job 42: approved by maria at 10:42」のような短いフォローアップが、ジョブへのボタン付きで届きます（7.12.0 から）。Webhook で投稿したメッセージは後から変更できないため、チャネルはこのフォローアップで結果を知ります。

**公開ルート URL**（**システム > 全般** の **サーバー** タブ）がなければ、リンク先のアドレスがないため、メッセージにボタンは付きません。Slack アプリの「承認」と「却下」だけは、Slack 上で投票するものなので残ります。

---

## コードとして

リポジトリや構成シードでは、Webhook は環境変数から取るので、git に置かれることはありません。

```yaml
controller_notifications:
  - name: ops-slack
    type: slack
    webhook_url: ${SLACK_WEBHOOK}
```

[コードとして](../notifications/as-code.html) を参照してください。

---

## テスト

チャネルのページや行メニューの **テスト送信** は、Slack のチャネルにテストメッセージを投稿します。テストは保存済みのチャネルを使うので、先に変更を保存してください。オフのチャネルでも動作し、失敗した場合はダイアログに理由が表示されます。

---

## Slack からの投票

7.12.0 から、Slack チャネルは Webhook の代わりに Slack アプリを通じて投稿できます。その場合、承認依頼の **承認** と **却下** のボタンは、Slack が承認者に確認を求めた後、Slack 上で投票します。メッセージは投票のたびに「Approved by maria at 10:42. 1 of 2 approvals.」のように編集され、段階が決まるとボタンが消えます。

インターネット側から AnsibleForms にアクセスする必要はありません。AnsibleForms が自ら Slack への接続を開き（Slack ではこれを Socket Mode と呼びます）、クリックはその接続を通じて戻ってきます。

### Slack アプリの作成

1. [api.slack.com/apps](https://api.slack.com/apps) で **Create New App**、次に **From an app manifest** を選び、ワークスペースを選びます。
2. 下のマニフェストを貼り付けて、アプリを作成します。
3. **Basic Information** で、スコープ `connections:write` を持つ **App-Level Token** を作成します。 `xapp-` で始まります。
4. **Install App** でワークスペースにインストールし、 **Bot User OAuth Token** をコピーします。 `xoxb-` で始まります。
5. Slack のチャネルで `/invite @AnsibleForms` を使ってボットを招待し、チャネルの詳細の下部から `C0123456789` のようなチャネル ID をコピーします。

```yaml
display_information:
  name: AnsibleForms
features:
  bot_user:
    display_name: AnsibleForms
oauth_config:
  scopes:
    bot:
      - chat:write
      - users:read
      - users:read.email
settings:
  interactivity:
    is_enabled: true
  socket_mode_enabled: true
```

AnsibleForms のインスタンスごとに Slack アプリを 1 つ作成してください。Slack は各クリックをアプリの 1 つの接続にしか渡さないため、テスト用と本番用のインスタンスが 1 つのアプリを共有すると、それぞれがクリックを取りこぼします。

### AnsibleForms での追加

まず、 **アクセス > 認証情報** で各トークンを種類 **API** の認証情報に、トークンをパスワードとして保存します。ボットトークン用に 1 つ、アプリレベルトークン用に 1 つです。次に、種類 **Slack**、配信方法 **Slack アプリ** でチャネルを追加します。 **ボットトークン** の認証情報と **アプリレベルトークン** の認証情報、続いて **チャンネル ID** を尋ねられます。

保存後、チャネルのページには **接続** が表示されます。接続済みか、そうでなければその理由です。 **テスト送信** は両方のトークンを確認してテストメッセージを投稿するので、チャネルに招待されていないボットはすぐにわかります。

### 投票する人

クリックした人は、Slack アカウントと同じメールアドレスを持つ AnsibleForms ユーザーとみなされます。ローカルユーザーか、以前 AnsibleForms にサインインしたことのあるディレクトリまたはシングルサインオンのユーザーです。その投票はアプリでの投票と同じく扱われ、承認の承認者、委任、必要な承認数、依頼者は自分のジョブを承認できないという規則がすべて適用されます。ジョブの出力には「approved by maria, in Slack」のように記録されます。

クリックが数えられない場合、その理由はクリックした人にだけ Slack で表示されます。メールがどのユーザーとも一致しない、同じメールのユーザーが複数いる、この段階の承認者ではない、段階がすでに決まっている、のいずれかです。

### コードとして

Slack アプリのチャネルは 2 つの認証情報を指定します。ここではチャネルの横で宣言し、トークンは環境変数に置いています。

```yaml
controller_credentials:
  - name: slack-bot
    credential_type: api
    password: ${SLACK_BOT_TOKEN}

  - name: slack-app
    credential_type: api
    password: ${SLACK_APP_TOKEN}
controller_notifications:
  - name: dba-slack
    type: slack
    delivery: app
    chat_id: C0123456789
    token_credential: slack-bot
    app_token_credential: slack-app
```

Slack アプリのチャネルは `https://slack.com/api` を呼び出します。GovSlack など別の Slack では、その Web API のアドレスをチャネルの `api_url` に設定します。アプリにはそのフィールドはありません。
