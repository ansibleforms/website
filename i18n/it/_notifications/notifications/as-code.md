---
layout: default
title: "Come codice"
nav_order: 6
translated_from: a82965520c949836e80abd4f2c8a4b373adfd442
---

# Come codice
{: .no_toc }

I canali di notifica in un repository o nel config seed
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Perché tenerli come codice

Di solito i canali si aggiungono a mano in **Connessioni > Notifiche**. Possono anche stare in file: in un repository git, revisionati e versionati come i moduli, o nel config seed, che configura una nuova istanza in un colpo solo. Un team che gestisce un AnsibleForms di test e uno di produzione può allora dare a entrambi gli stessi canali, ognuno puntato al proprio webhook tramite una variabile d'ambiente.

I segreti non vanno mai in questi file. L'indirizzo di un webhook è un riferimento `${ENV}`, e una password o un token è una credenziale che il canale indica.

---

## In un repository

Un repository con il tipo di uso **Notifiche** (`use_for_notifications`) tiene i canali in una lista `controller_notifications:`, in uno qualsiasi dei suoi file YAML. Ogni voce è trovata dal suo `name`, quindi rinominarne una crea un nuovo canale (vedi [Configurazione in git](../repositories/config-as-code.html)).

Un esempio per tipo:

{% raw %}
```yaml
controller_notifications:
  - name: mail
    type: mail
    credential: smtp-login           # una credenziale smtp: server, porta, TLS e accesso
    from_address: ansibleforms@example.com
    is_active: true                  # il canale mail con cui l'app invia le proprie mail

  - name: m365
    type: mail
    credential: m365-mail            # una credenziale entraid: mail tramite Microsoft 365
    send_through: graph              # graph (il predefinito) o smtp
    from_address: noreply@example.com

  - name: ops-slack
    type: slack
    webhook_url: ${SLACK_WEBHOOK}    # un webhook in entrata di Slack

  - name: dba-slack
    type: slack
    delivery: app                    # un'app Slack, dalla 7.12.0
    chat_id: C0123456789             # l'ID del canale Slack
    token_credential: slack-bot      # una credenziale api la cui password è il token del bot
    app_token_credential: slack-app  # una credenziale api la cui password è il token dell'app

  - name: ops-teams
    type: teams
    webhook_url: ${TEAMS_WEBHOOK}    # un webhook di Workflows di Teams

  - name: ops-telegram
    type: telegram
    chat_id: "-1001234567890"        # la chat, il gruppo o il canale in cui pubblica il bot
    token_credential: telegram-bot   # una credenziale api la cui password è il token del bot

  - name: itsm
    type: webhook
    url: https://itsm.example.com/api/events
    method: POST
    token_credential: itsm-token     # inviato come token bearer
    payload: '{ "summary": "{{title}}", "detail": "{{text}}", "link": "{{link}}" }'
```
{% endraw %}

Ogni voce può anche indicare `enabled: false` per tenere un canale disattivato, e `description` per una riga su di esso. Un solo canale mail può essere `is_active`.

---

## Nel config seed

Il [config seed](../seed/) dichiara le stesse voci nella sua sezione `notifications:`, sotto `items:` (`notification_channels` prima della 7.8.0). Un canale che il seed dichiara è in sola lettura sulla sua pagina nell'app. L'[esempio di seed](../seed/example.html) mostra il file completo.

```yaml
notifications:
  items:
    - name: ops-teams
      type: teams
      webhook_url: ${SEED_TEAMS_WEBHOOK}
```
