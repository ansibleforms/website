---
layout: default
title: 承認依頼
nav_order: 4
translated_from: 31b667454aa68727a0ae909452ee407818919c83
---

# 承認依頼
{: .no_toc }

メールやチャネルで承認を求め、メッセージから決める
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## 誰に依頼するか

ジョブが[承認ポイント](../forms/approval.html)に達すると待機し、承認の依頼が送られます。

- `notifications`：承認メールを受け取るメールアドレス。
- `channels`：承認メッセージを受け取る[通知チャネル](../notification-channels.html)（Slack、Microsoft Teams、Telegram、Webhook）。リスト内のメールチャネルは、既定のサーバーではなくそのサーバーで承認メールを送ります。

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

[段階](../forms/approval.html#approvers-and-stages)がある場合、各段階は開始時に段階名入りのタイトル（「タイトル: DBAs (stage 2 of 2)」）で依頼を送ります。段階は独自の `notifications` と `channels` を指定でき、なければ承認のものを使います。

---

## 承認・却下リンク

7.12.0 から依頼には **承認**、**却下**、**ジョブを開く** の 3 つのボタンがあります。Teams カード、Slack メッセージ、メールにあり、Telegram ではテキスト内のリンクです。Webhook は最初の 2 つを `{{approveLink}}` と `{{rejectLink}}` で受け取ります。

**承認** と **却下** は、必要ならサインイン（シングルサインオンも）の後、その選択を入れたジョブのレビューダイアログを開きます。

```text
https://af.example.com/jobs/42?decide=approve&round=89c33307-...
```

リンクだけでは何も決まりません。承認者はダイアログで選択をクリックし、ほかの投票と同じく確認されるので、メールスキャナーが開いても何も変わりません。終わった段階のリンクは承認が決定済みと表示し、決められない人にはその旨を伝えます。**公開ルート URL**（**システム > 全般** の **サーバー** タブ、[リバースプロキシ](../production/reverse-proxy.html)を参照）がなければ、メッセージにリンクは付きません。

---

## 段階が決まったら

7.12.0 から、チャネルには結果が届きます。

| チャネル | 受け取るもの |
|---|---|
| Microsoft Teams、Slack | 段階の終了時に短いフォローアップ 1 通：「Job 42: approved by maria at 10:42」、または却下、タイムアウト、中止、削除 |
| Telegram | 投票ごとに、誰がいつ投票したかでメッセージを編集し、段階が終わると承認・却下リンクを外す |
| メール、Webhook | 追加なし |

時刻はアプリのタイムゾーン（**設定 > 外観 > 既定値**）です。フォローアップは投票者の数に関係なく段階ごとに 1 回です。代理の投票は誰の代わりかを示します：「approved by john, for ldap/maria」（[委任](../forms/approval.html#delegation)を参照）。
