---
layout: default
title: Jako kod
nav_order: 6
translated_from: 87cfad9d64237bc718156f3178d3242d4b20e2f7
---

# Jako kod
{: .no_toc }

Kanały powiadomień w repozytorium lub w config seed
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## W repozytorium

Repozytorium z typem użycia **Powiadomienia** (`use_for_notifications`) trzyma kanały na liście `controller_notifications:`, w dowolnym ze swoich plików YAML, każdy znajdowany po `name` (zobacz [Konfiguracja w git](../repositories/config-as-code.html)). Jeden przykład na typ:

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

URL webhooka i każdy inny sekret to tylko odwołanie `${ENV}` lub poświadczenie, nigdy zapisane w pliku.

---

## W config seed

Sekcja `notifications:` seeda deklaruje te same wpisy pod `items:` (`notification_channels` przed 7.8.0); na swojej stronie są tylko do odczytu. Cały plik w [przykładzie seeda](../seed/example.html).

```yaml
notifications:
  items:
    - name: ops-teams
      type: teams
      webhook_url: ${SEED_TEAMS_WEBHOOK}
```
