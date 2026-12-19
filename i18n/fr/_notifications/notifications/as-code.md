---
layout: default
title: En code
nav_order: 6
translated_from: 87cfad9d64237bc718156f3178d3242d4b20e2f7
---

# En code
{: .no_toc }

Les canaux de notification dans un dépôt ou dans le config seed
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Dans un dépôt

Un dépôt avec le type d'usage **Notifications** (`use_for_notifications`) garde les canaux dans une liste `controller_notifications:`, dans n'importe lequel de ses fichiers YAML, chacun trouvé par son `name` (voir [Configuration dans git](../repositories/config-as-code.html)). Un exemple par type :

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

Une URL de webhook et tout autre secret n'est qu'une référence `${ENV}` ou un credential, jamais écrit dans le fichier.

---

## Dans le config seed

La section `notifications:` du seed déclare les mêmes entrées sous `items:` (`notification_channels` avant 7.8.0) ; elles sont en lecture seule sur leur page. Voir l'[exemple de seed](../seed/example.html) pour le fichier complet.

```yaml
notifications:
  items:
    - name: ops-teams
      type: teams
      webhook_url: ${SEED_TEAMS_WEBHOOK}
```
