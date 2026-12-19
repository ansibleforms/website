---
layout: default
title: Como código
nav_order: 6
translated_from: 87cfad9d64237bc718156f3178d3242d4b20e2f7
---

# Como código
{: .no_toc }

Los canales de notificación en un repositorio o en el config seed
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## En un repositorio

Un repositorio con el tipo de uso **Notificaciones** (`use_for_notifications`) guarda los canales en una lista `controller_notifications:`, en cualquiera de sus archivos YAML, cada uno encontrado por su `name` (ver [Configuración en git](../repositories/config-as-code.html)). Un ejemplo por tipo:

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

Una URL de webhook y cualquier otro secreto es solo una referencia `${ENV}` o una credencial, nunca escrito en el archivo.

---

## En el config seed

La sección `notifications:` del seed declara las mismas entradas bajo `items:` (`notification_channels` antes de 7.8.0); son de solo lectura en su página. Ver el [ejemplo de seed](../seed/example.html) para el archivo completo.

```yaml
notifications:
  items:
    - name: ops-teams
      type: teams
      webhook_url: ${SEED_TEAMS_WEBHOOK}
```
