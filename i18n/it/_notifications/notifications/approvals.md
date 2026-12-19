---
layout: default
title: Richieste di approvazione
nav_order: 4
translated_from: 31b667454aa68727a0ae909452ee407818919c83
---

# Richieste di approvazione
{: .no_toc }

Chiedere un'approvazione via mail o canale, e decidere dal messaggio
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Chi viene interpellato

Quando un job raggiunge un [punto di approvazione](../forms/approval.html), attende e la richiesta dell'approvazione parte:

- `notifications`: gli indirizzi email che ricevono la mail di approvazione;
- `channels`: i [canali di notifica](../notification-channels.html) che ricevono il messaggio di approvazione, Slack, Microsoft Teams, Telegram o un webhook. Un canale mail nella lista invia la mail di approvazione tramite quel server invece di quello predefinito.

```yaml
approval:
  title: Production database change
  message: Change $(db_name) on $(environment)
  notifications:
    - dba-team@example.com
  channels:
    - dba-teams
    - dba-slack
  roles:
    - dba
```

Con le [fasi](../forms/approval.html#approvers-and-stages), ogni fase invia la propria richiesta quando inizia, con la fase nel titolo ("Titolo: DBAs (fase 2 di 2)"). Una fase può nominare le proprie `notifications` e `channels`; senza, usa quelle dell'approvazione.

---

## Link Approva e Rifiuta

Da 7.12.0 la richiesta ha tre pulsanti, **Approva**, **Rifiuta** e **Apri il job**: sulla scheda Teams, sul messaggio Slack, nella mail, e come link nel testo Telegram. Un webhook riceve i primi due come `{{approveLink}}` e `{{rejectLink}}`.

**Approva** e **Rifiuta** aprono la finestra di revisione del job con quella scelta compilata, dopo un accesso se serve (anche single sign-on):

```text
https://af.example.com/jobs/42?decide=approve&round=89c33307-...
```

Un link non decide nulla da solo: l'approvatore clicca ancora la scelta nella finestra, verificata come ogni altro voto, quindi uno scanner di mail che lo apre non cambia nulla. Un link di una fase conclusa dice che l'approvazione è già decisa, e chi non può decidere viene avvisato. Senza **URL radice pubblica** (**Sistema > Generale**, scheda **Server**, vedi [Reverse proxy](../production/reverse-proxy.html)), i messaggi non hanno link.

---

## Quando una fase è decisa

Da 7.12.0 i canali sanno come è finita:

| Canale | Cosa riceve |
|---|---|
| Microsoft Teams, Slack | Un breve seguito quando la fase finisce: "Job 42: approved by maria at 10:42", o rifiutato, scaduto, interrotto, eliminato |
| Telegram | Il suo messaggio modificato a ogni voto, con chi ha votato e quando, e senza i link Approva e Rifiuta quando la fase finisce |
| Mail, webhook | Nient'altro |

Gli orari sono nel fuso orario dell'app (**Impostazioni > Aspetto > Valori predefiniti**). Un seguito arriva una volta per fase, comunque siano molti i votanti. Il voto di un delegato dice per chi: "approved by john, for ldap/maria" (vedi [Delega](../forms/approval.html#delegation)).
