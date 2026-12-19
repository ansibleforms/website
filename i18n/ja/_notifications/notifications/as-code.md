---
layout: default
title: コードとして
nav_order: 6
translated_from: 87cfad9d64237bc718156f3178d3242d4b20e2f7
---

# コードとして
{: .no_toc }

リポジトリや config seed 内の通知チャネル
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## リポジトリ内

用途 **通知**（`use_for_notifications`）のリポジトリは、任意の YAML ファイルの `controller_notifications:` リストにチャネルを持ち、それぞれ `name` で特定されます（[git での設定](../repositories/config-as-code.html)を参照）。種類ごとの例：

```yaml
controller_notifications:
  - name: mail
    type: mail
    credential: smtp-login           # an smtp credential: server, port, TLS and login
    from_address: ansibleforms@example.com
    is_active: true                  # the mail channel the app sends its own mail with
  - name: m365
    type: mail
    credential: m365-mail            # an entraid credential: mail through Microsoft 365
    send_through: graph              # graph (the default) or smtp
    from_address: noreply@example.com
  - name: ops-slack
    type: slack
    webhook_url: ${SLACK_WEBHOOK}    # a Slack incoming webhook
  - name: ops-teams
    type: teams
    webhook_url: ${TEAMS_WEBHOOK}    # a Teams Workflows webhook
  - name: ops-telegram
    type: telegram
    chat_id: "-1001234567890"        # the chat, group or channel the bot posts in
    token_credential: telegram-bot   # an api credential whose password is the bot token
  - name: itsm
    type: webhook
    url: https://itsm.example.com/api/events
    method: POST
    token_credential: itsm-token     # sent as a bearer token
    payload: '{ "summary": "{{title}}", "detail": "{{text}}", "link": "{{link}}" }'
```

Webhook の URL やその他の秘密は `${ENV}` 参照か認証情報だけで、ファイルには書きません。

---

## config seed 内

seed の `notifications:` セクションは同じエントリを `items:` の下に宣言します（7.8.0 より前は `notification_channels`）。そのページでは読み取り専用です。ファイル全体は [seed の例](../seed/example.html)を参照してください。

```yaml
notifications:
  items:
    - name: ops-teams
      type: teams
      webhook_url: ${SEED_TEAMS_WEBHOOK}
```
