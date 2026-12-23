---
layout: default
title: "承認依頼"
nav_order: 3
translated_from: 7141b3c80d8dfe51f975d9fc7707a3d260a313f5
---

# 承認依頼
{: .no_toc }

メールやチャットで承認を求め、メッセージから決める
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## 仕組み

ジョブは [承認ポイント](../forms/approval.html) に達すると止まり、決定を待ちます。AnsibleForms は、決定できる人にメール、チャット、またはその両方で承認依頼を送ります。受け取った人はジョブが何をしようとしているかを読み、メッセージから直接答えます。

例えば本番データベースの変更では、次のようになります。

1. Ann がフォームを起動し、ジョブはその承認で止まります。
2. DBA チームにメールと、Teams チャネルへのメッセージが届きます。
3. Maria がスマートフォンで **承認** をタップして確定すると、ジョブが実行されます。
4. Teams チャネルに短い通知が届きます：「Job 42: approved by maria at 10:42」。

---

## 依頼先

承認は、依頼の送り先を 2 つのリストで指定します。

- `notifications`：承認メールを受け取るメールアドレス。
- `channels`：メッセージとして受け取る [通知チャネル](../notification-channels.html)。

```yaml
approval:
  title: Production database change
  message: Change $(db_name) on $(environment)
  notifications:
    - dba-team@example.com
  channels:
    - dba-teams
    - dba-slack
  roles:
    - dba
```

いくつかの補足です。

- `channels` 内のメールチャネルは、そのサーバーで承認メールを送ります。
- 誰が決定できるかは、これらのリストではなく `roles`、 `groups`、 `users` で決まります。
- 依頼を送っても、その人が承認者になるわけではありません。

### 段階がある場合

承認に [段階](../forms/approval.html) がある場合、各段階は開始時に依頼します。

- タイトルでどの段階かがわかります：「Production database change: DBAs (stage 2 of 2)」。
- 段階は独自の `notifications` と `channels` を指定できます。
- 何も指定しない段階は、承認のものを使います。

こうして、チームリーダーにはメールで、DBA には後で専用のチャネルで依頼できます。

---

## メッセージからの決定

7.12.0 から、すべての依頼に 3 つのボタンが付きます。

- **承認**：承認を選んだ状態でジョブのレビューを開きます。
- **却下**：却下を選んだ状態でジョブのレビューを開きます。
- **ジョブを開く**：ジョブのページを開きます。

表示される場所は次のとおりです。

- **メール、Microsoft Teams、Slack**：ボタンとして。
- **Telegram**：テキスト内のリンクとして。
- **Webhook**：ペイロード用の {% raw %}`{{approveLink}}`{% endraw %} と {% raw %}`{{rejectLink}}`{% endraw %} として。

承認と却下は AnsibleForms に移動し、承認者は 1 クリックで確定します。サインインしていない人は、シングルサインオンも含めて先にサインインし、同じダイアログに戻ります。[Slack アプリ](../notification-channels/slack.html#voting-from-slack) では、承認者は代わりに Slack 上で投票します。

### リンクが安全な理由

- リンクだけでは何も決まりません。承認者がまだ確定する必要があります。
- 投票はほかの投票と同じく確認されるので、その段階の承認者だけが投票できます。
- メールスキャナーやチャットのプレビューがリンクを開いても、何も変わりません。
- 終わった段階のリンクは、承認がすでに決まっていることを示します。

リンクは `https://af.example.com/jobs/42?decide=approve&round=89c3...` のような形です。

### リンクに必要なもの

リンクはアプリ自身のアドレス、つまり **システム > 全般** の **サーバー** タブにある **公開ルート URL** から作られます（[リバースプロキシ](../production/reverse-proxy.html) を参照）。これがなければ、承認のメールは送信されず、Teams、Telegram、Slack の依頼にリンクは付きません。[Slack アプリ](../notification-channels/slack.html#voting-from-slack) だけは、Slack 上で投票する「承認」と「却下」が残ります。

---

## 段階が決まったら

7.12.0 から、チャネルには各段階の結果も届くので、ほかの人がすでに答えた依頼を開くことはありません。

- **Microsoft Teams、Slack**：段階が終わったときに短いフォローアップが 1 通届きます。
- **Telegram**：投票のたびにメッセージが編集され、最後にリンクが消えます。
- **Slack アプリ**：投票のたびにメッセージが編集され、最後にボタンが消えます。
- **メール、Webhook**：依頼の後は何も届きません。

フォローアップは、段階がどう終わったか、誰が決めたかを伝えます。

- 「Job 42: approved by maria at 10:42」
- 「Job 42: rejected by tom at 11:05」
- タイムアウトした段階、中止された段階、ジョブが削除された段階も同様です。

投票者の数に関係なく段階ごとに 1 回なので、3 つの承認が必要な段階でもチャネルが埋まることはありません。時刻はアプリのタイムゾーン（**設定 > 外観 > 既定値**）です。代理の投票は誰の代わりかを示します：「approved by john, for ldap/maria」（[委任](../forms/approval.html) を参照）。
