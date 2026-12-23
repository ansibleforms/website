---
layout: default
title: "Como código"
nav_order: 6
translated_from: a82965520c949836e80abd4f2c8a4b373adfd442
---

# Como código
{: .no_toc }

Os canais de notificação num repositório ou no config seed
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Porquê mantê-los como código

Os canais são normalmente adicionados à mão em **Ligações > Notificações**. Também podem estar em ficheiros: num repositório git, revistos e versionados como os formulários, ou no config seed, que configura uma instância nova de uma só vez. Uma equipa que tem um AnsibleForms de teste e um de produção pode então dar a ambos os mesmos canais, cada um a apontar para o seu próprio webhook através de uma variável de ambiente.

Os segredos nunca vão nestes ficheiros. O endereço de um webhook é uma referência `${ENV}`, e uma palavra-passe ou um token é uma credencial que o canal indica.

---

## Num repositório

Um repositório com o tipo de uso **Notificações** (`use_for_notifications`) guarda os canais numa lista `controller_notifications:`, em qualquer dos seus ficheiros YAML. Cada entrada é encontrada pelo seu `name`, por isso mudar-lhe o nome cria um canal novo (consulte [Configuração em git](../repositories/config-as-code.html)).

Um exemplo de cada tipo:

{% raw %}
```yaml
controller_notifications:
  - name: mail
    type: mail
    credential: smtp-login           # uma credencial smtp: servidor, porta, TLS e acesso
    from_address: ansibleforms@example.com
    is_active: true                  # o canal de email com que a aplicação envia o seu próprio email

  - name: m365
    type: mail
    credential: m365-mail            # uma credencial entraid: email através do Microsoft 365
    send_through: graph              # graph (a predefinição) ou smtp
    from_address: noreply@example.com

  - name: ops-slack
    type: slack
    webhook_url: ${SLACK_WEBHOOK}    # um webhook de entrada do Slack

  - name: dba-slack
    type: slack
    delivery: app                    # uma aplicação do Slack, a partir da 7.12.0
    chat_id: C0123456789             # o ID do canal do Slack
    token_credential: slack-bot      # uma credencial api cuja palavra-passe é o token do bot
    app_token_credential: slack-app  # uma credencial api cuja palavra-passe é o token da aplicação

  - name: ops-teams
    type: teams
    webhook_url: ${TEAMS_WEBHOOK}    # um webhook do Workflows do Teams

  - name: ops-telegram
    type: telegram
    chat_id: "-1001234567890"        # o chat, grupo ou canal onde o bot publica
    token_credential: telegram-bot   # uma credencial api cuja palavra-passe é o token do bot

  - name: itsm
    type: webhook
    url: https://itsm.example.com/api/events
    method: POST
    token_credential: itsm-token     # enviado como token bearer
    payload: '{ "summary": "{{title}}", "detail": "{{text}}", "link": "{{link}}" }'
```
{% endraw %}

Cada entrada pode também indicar `enabled: false` para manter um canal desligado, e `description` para uma linha sobre ele. Só um canal de email pode ser `is_active`.

---

## No config seed

O [config seed](../seed/) declara as mesmas entradas na sua secção `notifications:`, em `items:` (`notification_channels` antes da 7.8.0). Um canal que o seed declara é só de leitura na sua página na aplicação. O [exemplo de seed](../seed/example.html) mostra o ficheiro completo.

```yaml
notifications:
  items:
    - name: ops-teams
      type: teams
      webhook_url: ${SEED_TEAMS_WEBHOOK}
```
