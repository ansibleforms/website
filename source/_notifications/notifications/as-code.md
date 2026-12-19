---
layout: default
title: As code
nav_order: 6
---

# As code
{: .no_toc }

The notification channels in a repository or in the config seed
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## In a repository

A repository with the **Notifications** usage type (`use_for_notifications`) holds the channels in a `controller_notifications:` list, in any of its YAML files, each found by its `name` (see [Config as code](../repositories/config-as-code.html)). One example per type:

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

A webhook URL and every other secret is only an `${ENV}` reference or a credential, never written in the file.

---

## In the config seed

The seed's `notifications:` section declares the same entries under `items:` (`notification_channels` before 7.8.0); they are read only on their page. See the [seed example](../seed/example.html) for the whole file.

```yaml
notifications:
  items:
    - name: ops-teams
      type: teams
      webhook_url: ${SEED_TEAMS_WEBHOOK}
```
