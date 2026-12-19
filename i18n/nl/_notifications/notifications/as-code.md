---
layout: default
title: Als code
nav_order: 6
translated_from: 87cfad9d64237bc718156f3178d3242d4b20e2f7
---

# Als code
{: .no_toc }

De meldingskanalen in een repository of in de config seed
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## In een repository

Een repository met het gebruikstype **Meldingen** (`use_for_notifications`) houdt de kanalen in een lijst `controller_notifications:`, in een van zijn YAML-bestanden, elk gevonden op zijn `name` (zie [Configuratie in git](../repositories/config-as-code.html)). Een voorbeeld per type:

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

Een webhook-URL en elk ander geheim is alleen een `${ENV}`-verwijzing of een credential, nooit in het bestand geschreven.

---

## In de config seed

De sectie `notifications:` van de seed declareert dezelfde items onder `items:` (`notification_channels` vóór 7.8.0); op hun pagina zijn ze alleen-lezen. Zie het [seed-voorbeeld](../seed/example.html) voor het hele bestand.

```yaml
notifications:
  items:
    - name: ops-teams
      type: teams
      webhook_url: ${SEED_TEAMS_WEBHOOK}
```
