---
layout: default
title: Notifiche
nav_order: 1
permalink: /notifications/
translated_from: 88763d0ad478a07ded674cf26098f2d275df30e2
---

# Notifiche
{: .no_toc }

Cosa AnsibleForms dice a chi, quando, e dove lo invia
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Cosa viene inviato

AnsibleForms informa sui job in tre modi: una mail o un messaggio di canale chiesto da un form, una richiesta di approvazione, e ciò che appare nell'app stessa.

| Cosa | Quando | A chi | Impostato in |
|---|---|---|---|
| [Notifiche dei job](jobs.html) | Un job finisce, o gli succede qualcosa (avviato, approvato, eliminato...) | I `recipients` e `channels` del form | Le `notifications` del form |
| [Richieste di approvazione](approvals.html) | Un job attende un'approvazione, a ogni fase; un breve seguito quando la fase è decisa | Le `notifications` e `channels` dell'approvazione | L'`approval` del form |
| [La campanella](in-the-app.html#the-bell) | Qualcosa ti aspetta: un job in pausa, un'approvazione, un runner, un pull fallito | Tu, nell'intestazione | Niente: segue i tuoi ruoli |
| [Notifiche desktop](in-the-app.html#desktop-notifications) | Un job che hai avviato finisce, un job attende la tua approvazione | Tu, in questo browser | **Profilo > Preferenze** |

---

## Dove viene inviato

Mail e messaggi di canale passano per i [canali di notifica](../notification-channels.html) che un admin aggiunge in **Connessioni > Notifiche**: server mail, Microsoft 365, Slack, Microsoft Teams, Telegram e webhook. Un form li nomina per nome. Possono anche stare in un repository o nel config seed: vedi [Come codice](as-code.html).

Una notifica che non può essere inviata viene scritta nel log; non fa mai fallire un job né un'approvazione.

---

## In questa sezione

| Pagina | Cosa tratta |
|---|---|
| [Canali di notifica](../notification-channels.html) | I server mail e i canali di chat, una pagina per tipo |
| [Notifiche dei job](jobs.html) | Le `notifications` di un form: chi viene informato dei suoi job, e quando |
| [Richieste di approvazione](approvals.html) | Chiedere un'approvazione, Approva e Rifiuta dal messaggio, il seguito |
| [Nell'app](in-the-app.html) | La campanella e le notifiche desktop |
| [Come codice](as-code.html) | I canali in un repository o nel config seed |
