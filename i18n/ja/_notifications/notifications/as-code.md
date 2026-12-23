---
layout: default
title: "コードとして"
nav_order: 6
translated_from: a82965520c949836e80abd4f2c8a4b373adfd442
---

# コードとして
{: .no_toc }

リポジトリや構成シード内の通知チャネル
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## コードとして保つ理由

チャネルは通常、 **接続 > 通知** で手作業で追加します。ファイルに置くこともできます。フォームと同じくレビューされバージョン管理される git リポジトリ、または新しいインスタンスを一度にセットアップする構成シードです。テスト用と本番用の AnsibleForms を運用するチームは、両方に同じチャネルを持たせ、それぞれ環境変数で自分の Webhook を指すようにできます。

シークレットはこれらのファイルに書きません。Webhook のアドレスは `${ENV}` 参照で、パスワードやトークンはチャネルが指定する認証情報です。

---

## リポジトリ内

用途 **通知**（`use_for_notifications`）のリポジトリは、任意の YAML ファイルの `controller_notifications:` リストにチャネルを持ちます。各エントリは `name` で特定されるので、名前を変えると新しいチャネルになります（[git での設定](../repositories/config-as-code.html) を参照）。

種類ごとの例です。

{% raw %}
```yaml
controller_notifications:
  - name: mail
    type: mail
    credential: smtp-login           # smtp 認証情報：サーバー、ポート、TLS、ログイン
    from_address: ansibleforms@example.com
    is_active: true                  # アプリが自身のメールを送るメールチャネル

  - name: m365
    type: mail
    credential: m365-mail            # entraid 認証情報：Microsoft 365 経由のメール
    send_through: graph              # graph（既定）または smtp
    from_address: noreply@example.com

  - name: ops-slack
    type: slack
    webhook_url: ${SLACK_WEBHOOK}    # Slack の受信 Webhook

  - name: dba-slack
    type: slack
    delivery: app                    # Slack アプリ、7.12.0 から
    chat_id: C0123456789             # Slack チャンネルの ID
    token_credential: slack-bot      # パスワードがボットトークンである api 認証情報
    app_token_credential: slack-app  # パスワードがアプリレベルトークンである api 認証情報

  - name: ops-teams
    type: teams
    webhook_url: ${TEAMS_WEBHOOK}    # Teams の Workflows の Webhook

  - name: ops-telegram
    type: telegram
    chat_id: "-1001234567890"        # ボットが投稿するチャット、グループ、チャネル
    token_credential: telegram-bot   # パスワードがボットトークンである api 認証情報

  - name: itsm
    type: webhook
    url: https://itsm.example.com/api/events
    method: POST
    token_credential: itsm-token     # Bearer トークンとして送られる
    payload: '{ "summary": "{{title}}", "detail": "{{text}}", "link": "{{link}}" }'
```
{% endraw %}

各エントリには、チャネルをオフのままにする `enabled: false` や、説明を 1 行書く `description` も指定できます。 `is_active` にできるメールチャネルは 1 つだけです。

---

## 構成シード内

[構成シード](../seed/) は、同じエントリを `notifications:` セクションの `items:` の下に宣言します（7.8.0 より前は `notification_channels`）。シードが宣言したチャネルは、アプリのそのページでは読み取り専用です。ファイル全体は [シードの例](../seed/example.html) を参照してください。

```yaml
notifications:
  items:
    - name: ops-teams
      type: teams
      webhook_url: ${SEED_TEAMS_WEBHOOK}
```
