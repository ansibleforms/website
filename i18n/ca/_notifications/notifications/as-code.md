---
layout: default
title: Com a codi
nav_order: 6
translated_from: 87cfad9d64237bc718156f3178d3242d4b20e2f7
---

# Com a codi
{: .no_toc }

Els canals de notificació en un repositori o al config seed
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## En un repositori

Un repositori amb el tipus d'ús **Notificacions** (`use_for_notifications`) guarda els canals en una llista `controller_notifications:`, en qualsevol dels seus fitxers YAML, cadascun trobat pel seu `name` (vegeu [Configuració a git](../repositories/config-as-code.html)). Un exemple per tipus:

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

Una URL de webhook i qualsevol altre secret és només una referència `${ENV}` o una credencial, mai escrit al fitxer.

---

## Al config seed

La secció `notifications:` del seed declara les mateixes entrades sota `items:` (`notification_channels` abans de 7.8.0); són de només lectura a la seva pàgina. Vegeu l'[exemple de seed](../seed/example.html) per al fitxer complet.

```yaml
notifications:
  items:
    - name: ops-teams
      type: teams
      webhook_url: ${SEED_TEAMS_WEBHOOK}
```
