---
layout: default
title: "Webhook"
parent: "Canali"
nav_order: 6
translated_from: f2cd59a946033af4dd8221a4979b930cf45fd83e
---

# Webhook
{: .no_toc }

Una richiesta JSON a qualsiasi endpoint HTTP, costruita da un template
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## A cosa serve

Un canale webhook invia una richiesta JSON a qualsiasi indirizzo web: uno strumento di ticketing, una chat che non è Slack né Teams, o uno script tuo. Decidi tu l'aspetto del JSON con un template, così il lato ricevente ottiene i campi che si aspetta. Un modulo di patch notturne può aprire un ticket nel tuo service desk quando la sua esecuzione fallisce, indicando un canale webhook nelle sue notifiche.

---

## Aggiungerlo

In **Connessioni > Notifiche**, **Aggiungi canale di notifica**, dagli un nome come `servicedesk` e scegli il tipo **Webhook**. Seguono tre passaggi:

- **Credenziali**: il **Token bearer**, una credenziale **api** di [Connessioni > Credenziali](../credentials.html) la cui password viene inviata come `Authorization: Bearer <password>`. Lascialo vuoto quando l'endpoint non richiede un token.
- **Endpoint**: l'**Url** a cui va la richiesta, il **Metodo**, `POST` per impostazione predefinita o `PUT`, e **Verifica il certificato TLS**, attivo per impostazione predefinita. Disattiva la verifica solo per un endpoint con un certificato autofirmato.
- **Contenuto**: le **Intestazioni** aggiuntive come oggetto JSON, come `{ "X-Source": "ansibleforms" }`, e il **Contenuto**, il template JSON del corpo. Lascia vuoto il contenuto per inviare quello predefinito mostrato sotto.

L'endpoint ha 10 secondi per rispondere con uno stato di successo; altrimenti il log dice perché non è riuscito, e la richiesta non viene inviata di nuovo.

---

## Il template

{% raw %}
Il contenuto è JSON con segnaposto tra doppie graffe, compilati per ogni messaggio:

- `{{title}}` e `{{text}}`: il titolo e il testo della notifica.
- `{{status}}` e `{{event}}`: lo stato del job, come `failed`, e l'evento, come `approval`.
- `{{statusMessage}}`: perché il job [richiede attenzione](../jobs/statuses.html#a-job-that-needs-attention) quando il suo stato è `warning`; vuoto altrimenti (dalla 7.8.0).
- `{{jobId}}`, `{{form}}` e `{{user}}`: l'id del job, il suo modulo e l'utente che l'ha avviato.
- `{{link}}`: il link al job.
- `{{approveLink}}` e `{{rejectLink}}`: per una richiesta di approvazione, i [link Approva e Rifiuta](../notifications/approvals.html#deciding-from-the-message); vuoti altrimenti (dalla 7.12.0).

Un segnaposto che è un'intera stringa JSON, come `"{{text}}"`, viene sostituito dal valore in JSON. Dentro una stringa più lunga, il suo testo viene sottoposto a escape per JSON. Un segnaposto che l'app non conosce resta come è scritto. Un contenuto vuoto invia questo template:

```json
{
  "title": "{{title}}",
  "text": "{{text}}",
  "status": "{{status}}",
  "event": "{{event}}",
  "job": { "id": "{{jobId}}", "form": "{{form}}", "user": "{{user}}" },
  "link": "{{link}}"
}
```
{% endraw %}

---

## Come codice

In un repository o nel config seed, il canale indica la sua credenziale:

```yaml
controller_notifications:
  - name: servicedesk
    type: webhook
    url: https://servicedesk.example.com/api/tickets
    method: POST
    token_credential: servicedesk-token
```

Vedi [Come codice](../notifications/as-code.html).

---

## Provare

**Invia prova**, sulla pagina del canale o nel menu della sua riga, invia una richiesta di prova all'endpoint. La prova usa il canale così come è salvato, quindi salva prima le tue modifiche, e funziona su un canale disattivato. Se non riesce, la finestra di dialogo dice perché.
