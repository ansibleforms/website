---
layout: default
title: Slack
parent: Canali di notifica
nav_order: 2
redirect_from:
  - /notification-channels/slack-and-teams.html
translated_from: 41aa8bc5d95db8de29026e874fa6765770713ee5
---

# Slack
{: .no_toc }

Un messaggio in un canale Slack, tramite un webhook in entrata
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Creare il webhook

Slack pubblica tramite un webhook in entrata di un'app Slack:

1. Su [api.slack.com/apps](https://api.slack.com/apps), **Create New App** (from scratch) nel tuo workspace.
2. In **Incoming Webhooks**, attiva **Activate Incoming Webhooks**.
3. **Add New Webhook to Workspace**, scegli il canale e autorizzalo.
4. Copia l'URL del webhook, `https://hooks.slack.com/services/...`.

---

## Il canale

In **Connessioni > Notifiche**, **Aggiungi canale di notifica** con il tipo **Slack**. Il suo passo **Webhook** ha un campo:

| Campo | Significato |
|---|---|
| Webhook | L'URL del webhook in entrata. |

L'indirizzo è il segreto che permette a chiunque di pubblicare nel canale: è salvato cifrato e non viene più mostrato una volta salvato.

In un repository o nel config seed, il canale è `type: slack` con `webhook_url: ${SLACK_WEBHOOK}`; vedi [Come codice](../notifications/as-code.html).

---

## Cosa pubblica

Un messaggio con il titolo in grassetto, il testo e dei pulsanti:

| Cosa | Pulsanti |
|---|---|
| Una [notifica di job](../notifications/jobs.html) | Uno verso il job |
| Una [richiesta di approvazione](../notifications/approvals.html) | **Approva**, **Rifiuta** e **Apri il job** (da 7.12.0) |
| Una fase decisa | Un breve seguito, "Job 42: approved by maria at 10:42", con un pulsante verso il job (da 7.12.0) |

**Approva** e **Rifiuta** aprono la finestra di revisione del job in AnsibleForms con quella scelta; il voto resta un clic lì. Senza **URL radice pubblica** i messaggi non hanno pulsanti.

Anche un messaggio pubblicato tramite un webhook in entrata non si può cambiare: l'esito di un'approvazione arriva come seguito.

---

## Provare

**Invia prova**, sulla pagina del canale o nel menu della riga, pubblica un messaggio di prova nel canale: vedi [Provare un canale](testing.html).
