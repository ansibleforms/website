---
layout: default
title: 作为代码
nav_order: 6
translated_from: 87cfad9d64237bc718156f3178d3242d4b20e2f7
---

# 作为代码
{: .no_toc }

仓库或 config seed 中的通知频道
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## 在仓库中

用途为 **通知**（`use_for_notifications`）的仓库在其任意 YAML 文件的 `controller_notifications:` 列表中保存频道，每个按其 `name` 识别（见 [git 中的配置](../repositories/config-as-code.html)）。每种类型一个示例：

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

Webhook URL 和其他任何机密都只是 `${ENV}` 引用或凭据，从不写在文件里。

---

## 在 config seed 中

seed 的 `notifications:` 部分在 `items:` 下声明相同的条目（7.8.0 之前为 `notification_channels`）；它们在其页面上只读。完整文件见 [seed 示例](../seed/example.html)。

```yaml
notifications:
  items:
    - name: ops-teams
      type: teams
      webhook_url: ${SEED_TEAMS_WEBHOOK}
```
