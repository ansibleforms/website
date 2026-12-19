---
layout: default
title: Microsoft Teams
parent: Canali di notifica
nav_order: 2.5
translated_from: 0f83cd0fc204c88de9b0a7708e9d1100ff8966c2
---

# Microsoft Teams
{: .no_toc }

Una scheda in un canale Teams, tramite un webhook di Workflows
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Creare il webhook

Teams pubblica tramite un webhook di Workflows del canale:

1. In Teams, sul canale, apri **...** > **Workflows**.
2. Scegli **Post to a channel when a webhook request is received**, dagli un nome e conferma team e canale.
3. Copia l'URL che il workflow mostra una volta creato.

---

## Il canale

In **Connessioni > Notifiche**, **Aggiungi canale di notifica** con il tipo **Microsoft Teams**. Il suo passo **Webhook** ha un campo:

| Campo | Significato |
|---|---|
| Webhook | L'URL del webhook di Workflows. |

L'indirizzo è il segreto che permette a chiunque di pubblicare nel canale: è salvato cifrato e non viene più mostrato una volta salvato.

In un repository o nel config seed, il canale è `type: teams` con `webhook_url: ${TEAMS_WEBHOOK}`; vedi [Come codice](../notifications/as-code.html).

---

## Cosa pubblica

Una Adaptive Card con il titolo in grassetto, il testo e dei pulsanti:

| Cosa | Pulsanti |
|---|---|
| Una [notifica di job](../notifications/jobs.html) | Uno verso il job |
| Una [richiesta di approvazione](../notifications/approvals.html) | **Approva**, **Rifiuta** e **Apri il job** (da 7.12.0) |
| Una fase decisa | Un breve seguito, "Job 42: approved by maria at 10:42", con un pulsante verso il job (da 7.12.0) |

**Approva** e **Rifiuta** aprono la finestra di revisione del job in AnsibleForms con quella scelta; il voto resta un clic lì. Senza **URL radice pubblica** i messaggi non hanno pulsanti.

Una scheda pubblicata non si può più cambiare: l'esito di un'approvazione arriva come seguito.

---

## Provare

**Invia prova**, sulla pagina del canale o nel menu della riga, pubblica un messaggio di prova nel canale: vedi [Provare un canale](testing.html).
