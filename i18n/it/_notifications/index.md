---
layout: default
title: "Cosa viene inviato"
nav_order: 1
permalink: /notifications/
translated_from: d1b166d8b1dfcd52317b257df2b7c905e52b3bd1
---

# Cosa viene inviato
{: .no_toc }

Ogni messaggio che AnsibleForms invia, quando, e a chi
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Messaggi sui job

Un modulo può far sapere alle persone come vanno i suoi job. Le sue notifiche inviano aggiornamenti via mail, Slack, Microsoft Teams, Telegram o un webhook: quando un job termina con un dato stato, o quando gli succede qualcosa, come il suo avvio o la sua approvazione. Un'esecuzione notturna di patch fallita può mandare una mail al team operativo e pubblicare nel suo canale Teams, mentre una riuscita resta in silenzio. Vedi [Notifiche dei job](jobs.html).

---

## Richieste di approvazione

Un job che richiede un'approvazione la chiede. L'`approval` del modulo indica gli indirizzi mail e i canali da interpellare, per ogni fase quando l'approvazione ne ha più di una, e ogni fase viene chiesta quando inizia. Dalla 7.12.0 il messaggio porta **Approva** e **Rifiuta**, che aprono l'esame del job in AnsibleForms con quella scelta pronta, così un approvatore decide in due clic da una mail o da una chat; con un'app Slack si vota direttamente in Slack. Una volta decisa la fase, Slack e Teams ricevono un breve seguito che dice chi l'ha decisa e quando; il messaggio di Telegram o di un'app Slack viene modificato per dirlo. Vedi [Richieste di approvazione](approvals.html).

---

## Nell'app

Alcuni avvisi non lasciano mai AnsibleForms. La campanella nell'intestazione conta ciò che ti aspetta, come un job in attesa della tua approvazione, un job in pausa o un pull di repository fallito; segue i tuoi ruoli e non richiede alcuna impostazione. Le notifiche desktop compaiono nel tuo browser quando un job che hai avviato termina o un job attende la tua approvazione; le attivi in **Profilo > Notifiche**. Vedi [Nell'app](in-the-app.html).

---

## Dove viene inviato

Mail e messaggi di chat passano per i [canali di notifica](../notification-channels.html) che un admin aggiunge in **Connessioni > Notifiche**: server mail, Microsoft 365, Slack, Microsoft Teams, Telegram e webhook. Un modulo indica un canale per nome, così il webhook o la password di un canale si cambiano in un solo posto. I canali possono anche stare in un repository o nel config seed, come descritto in [Come codice](as-code.html).

Un messaggio che non si può inviare viene scritto nel log. Non fa mai fallire un job né un'approvazione. Le mail sui job e sulle approvazioni richiedono l'**URL radice pubblica** (**Sistema > Generale**, scheda **Server**): finché è vuoto, non ne viene inviata nessuna.
