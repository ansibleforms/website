---
layout: default
title: Come codice
nav_order: 6
translated_from: 87cfad9d64237bc718156f3178d3242d4b20e2f7
---

# Come codice
{: .no_toc }

I canali di notifica in un repository o nel config seed
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## In un repository

Un repository con il tipo di uso **Notifiche** (`use_for_notifications`) tiene i canali in una lista `controller_notifications:`, in uno qualsiasi dei suoi file YAML, ognuno trovato dal suo `name` (vedi [Configurazione in git](../repositories/config-as-code.html)). Un esempio per tipo:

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

Un URL di webhook e ogni altro segreto è solo un riferimento `${ENV}` o una credenziale, mai scritto nel file.

---

## Nel config seed

La sezione `notifications:` del seed dichiara le stesse voci sotto `items:` (`notification_channels` prima di 7.8.0); sono di sola lettura sulla loro pagina. Vedi l'[esempio di seed](../seed/example.html) per il file completo.

```yaml
notifications:
  items:
    - name: ops-teams
      type: teams
      webhook_url: ${SEED_TEAMS_WEBHOOK}
```
