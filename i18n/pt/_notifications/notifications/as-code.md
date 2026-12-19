---
layout: default
title: Como código
nav_order: 6
translated_from: 87cfad9d64237bc718156f3178d3242d4b20e2f7
---

# Como código
{: .no_toc }

Os canais de notificação num repositório ou no config seed
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Num repositório

Um repositório com o tipo de uso **Notificações** (`use_for_notifications`) guarda os canais numa lista `controller_notifications:`, em qualquer dos seus ficheiros YAML, cada um encontrado pelo seu `name` (ver [Configuração em git](../repositories/config-as-code.html)). Um exemplo por tipo:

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

Um URL de webhook e qualquer outro segredo é apenas uma referência `${ENV}` ou uma credencial, nunca escrito no ficheiro.

---

## No config seed

A secção `notifications:` do seed declara as mesmas entradas em `items:` (`notification_channels` antes de 7.8.0); são só de leitura na sua página. Ver o [exemplo de seed](../seed/example.html) para o ficheiro completo.

```yaml
notifications:
  items:
    - name: ops-teams
      type: teams
      webhook_url: ${SEED_TEAMS_WEBHOOK}
```
