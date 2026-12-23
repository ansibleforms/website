---
layout: default
title: "Com a codi"
nav_order: 6
translated_from: a82965520c949836e80abd4f2c8a4b373adfd442
---

# Com a codi
{: .no_toc }

Els canals de notificació en un repositori o al config seed
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Per què guardar-los com a codi

Els canals normalment s'afegeixen a mà a **Connexions > Notificacions**. També poden viure en fitxers: en un repositori git, revisats i versionats com els formularis, o al config seed, que configura una instància nova d'un sol cop. Un equip que té un AnsibleForms de prova i un de producció pot donar així els mateixos canals a tots dos, cadascun apuntant al seu propi webhook mitjançant una variable d'entorn.

Els secrets mai no van en aquests fitxers. L'adreça d'un webhook és una referència `${ENV}`, i una contrasenya o un token és una credencial que el canal anomena.

---

## En un repositori

Un repositori amb el tipus d'ús **Notificacions** (`use_for_notifications`) guarda els canals en una llista `controller_notifications:`, en qualsevol dels seus fitxers YAML. Cada entrada es troba pel seu `name`, així que canviar-li el nom crea un canal nou (vegeu [Configuració com a codi](../repositories/config-as-code.html)).

Un exemple de cada tipus:

{% raw %}
```yaml
controller_notifications:
  - name: mail
    type: mail
    credential: smtp-login           # una credencial smtp: servidor, port, TLS i inici de sessió
    from_address: ansibleforms@example.com
    is_active: true                  # el canal de correu amb què l'aplicació envia el seu propi correu

  - name: m365
    type: mail
    credential: m365-mail            # una credencial entraid: correu per Microsoft 365
    send_through: graph              # graph (el predeterminat) o smtp
    from_address: noreply@example.com

  - name: ops-slack
    type: slack
    webhook_url: ${SLACK_WEBHOOK}    # un webhook d'entrada de Slack

  - name: dba-slack
    type: slack
    delivery: app                    # una aplicació de Slack, des de la 7.12.0
    chat_id: C0123456789             # l'ID del canal de Slack
    token_credential: slack-bot      # una credencial api la contrasenya de la qual és el token del bot
    app_token_credential: slack-app  # una credencial api la contrasenya de la qual és el token de l'aplicació

  - name: ops-teams
    type: teams
    webhook_url: ${TEAMS_WEBHOOK}    # un webhook de Workflows de Teams

  - name: ops-telegram
    type: telegram
    chat_id: "-1001234567890"        # el xat, grup o canal on publica el bot
    token_credential: telegram-bot   # una credencial api la contrasenya de la qual és el token del bot

  - name: itsm
    type: webhook
    url: https://itsm.example.com/api/events
    method: POST
    token_credential: itsm-token     # s'envia com a token bearer
    payload: '{ "summary": "{{title}}", "detail": "{{text}}", "link": "{{link}}" }'
```
{% endraw %}

Cada entrada també pot dir `enabled: false` per mantenir un canal desactivat, i `description` per a una línia sobre ell. Només un canal de correu pot ser `is_active`.

---

## Al config seed

El [config seed](../seed/) declara les mateixes entrades a la seva secció `notifications:`, sota `items:` (`notification_channels` abans de la 7.8.0). Un canal que declara el seed és de només lectura a la seva pàgina de l'aplicació. L'[exemple de seed](../seed/example.html) mostra el fitxer complet.

```yaml
notifications:
  items:
    - name: ops-teams
      type: teams
      webhook_url: ${SEED_TEAMS_WEBHOOK}
```
