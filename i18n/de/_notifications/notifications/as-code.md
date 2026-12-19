---
layout: default
title: Als Code
nav_order: 6
translated_from: 87cfad9d64237bc718156f3178d3242d4b20e2f7
---

# Als Code
{: .no_toc }

Die Benachrichtigungskanäle in einem Repository oder im Config-Seed
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## In einem Repository

Ein Repository mit dem Nutzungstyp **Benachrichtigungen** (`use_for_notifications`) hält die Kanäle in einer Liste `controller_notifications:`, in einer beliebigen seiner YAML-Dateien, jeder über seinen `name` gefunden (siehe [Konfiguration in git](../repositories/config-as-code.html)). Ein Beispiel pro Typ:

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

Eine Webhook-URL und jedes andere Geheimnis ist nur eine `${ENV}`-Referenz oder ein Credential, nie in der Datei geschrieben.

---

## Im Config-Seed

Der Abschnitt `notifications:` des Seeds deklariert dieselben Einträge unter `items:` (`notification_channels` vor 7.8.0); auf ihrer Seite sind sie schreibgeschützt. Siehe das [Seed-Beispiel](../seed/example.html) für die ganze Datei.

```yaml
notifications:
  items:
    - name: ops-teams
      type: teams
      webhook_url: ${SEED_TEAMS_WEBHOOK}
```
