---
layout: default
title: "Webhook"
parent: "チャネル"
nav_order: 6
translated_from: d38d9082a800f60f83acc8d8d462d7e9c305811c
---

# Webhook
{: .no_toc }

任意の HTTP エンドポイントへ、テンプレートで組み立てた JSON
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## 用途

Webhook チャネルは、任意の Web アドレスに JSON リクエストを送ります。チケット管理ツール、Slack や Teams 以外のチャット、独自のスクリプトなどです。JSON の形はテンプレートで決めるので、受信側は期待するフィールドを受け取れます。夜間パッチのフォームは、通知で Webhook チャネルを指定すれば、実行が失敗したときにサービスデスクでチケットを起票できます。

---

## 追加

**接続 > 通知** で **通知チャネルを追加** を押し、 `servicedesk` などの名前を付けて種類 **Webhook** を選びます。続くステップは 3 つです。

- **認証情報**：**Bearer トークン**。[アクセス > 認証情報](../credentials.html) の **api** 認証情報で、そのパスワードが `Authorization: Bearer <password>` として送られます。エンドポイントにトークンが不要なら空のままにします。
- **エンドポイント**：リクエストの送信先の **URL**、 **メソッド**（既定は `POST`、または `PUT`）、既定でオンの **TLS 証明書を検証**。この検証をオフにするのは、自己署名証明書を使うエンドポイントの場合だけにしてください。
- **ペイロード**：`{ "X-Source": "ansibleforms" }` のような JSON オブジェクトで指定する追加の **ヘッダー** と、本文の JSON テンプレートである **ペイロード**。ペイロードを空にすると、下に示す既定のものが送られます。

エンドポイントは 10 秒以内に成功のステータスで応答する必要があります。そうでなければ失敗の理由がログに書かれ、リクエストは再送されません。

---

## テンプレート

{% raw %}
ペイロードは、二重の波かっこで囲んだプレースホルダーを含む JSON で、メッセージごとに値が埋め込まれます。

- `{{title}}` と `{{text}}`：通知のタイトルと本文。
- `{{status}}` と `{{event}}`：`failed` のようなジョブのステータスと、 `approval` のようなイベント。
- `{{statusMessage}}`：ステータスが `warning` のとき、ジョブが [対応を必要とする](../jobs/statuses.html#a-job-that-needs-attention) 理由。それ以外は空（7.8.0 から）。
- `{{jobId}}`、 `{{form}}`、 `{{user}}`：ジョブの ID、そのフォーム、ジョブを開始したユーザー。
- `{{link}}`：ジョブへのリンク。
- `{{approveLink}}` と `{{rejectLink}}`：承認依頼では [承認と却下のリンク](../notifications/approvals.html#deciding-from-the-message)。それ以外は空（7.12.0 から）。

JSON の文字列全体であるプレースホルダー（`"{{text}}"` など）は、値を JSON にしたものに置き換えられます。より長い文字列の中では、そのテキストは JSON 用にエスケープされます。アプリが知らないプレースホルダーは書かれたまま残ります。ペイロードが空の場合は、次のテンプレートが送られます。

```json
{
  "title": "{{title}}",
  "text": "{{text}}",
  "status": "{{status}}",
  "event": "{{event}}",
  "job": { "id": "{{jobId}}", "form": "{{form}}", "user": "{{user}}" },
  "link": "{{link}}"
}
```
{% endraw %}

---

## コードとして

リポジトリや構成シードでは、チャネルは認証情報を指定します。

```yaml
controller_notifications:
  - name: servicedesk
    type: webhook
    url: https://servicedesk.example.com/api/tickets
    method: POST
    token_credential: servicedesk-token
```

[コードとして](../notifications/as-code.html) を参照してください。

---

## テスト

チャネルのページや行メニューの **テスト送信** は、エンドポイントにテストリクエストを送ります。テストは保存済みのチャネルを使うので、先に変更を保存してください。オフのチャネルでも動作し、失敗した場合はダイアログに理由が表示されます。
