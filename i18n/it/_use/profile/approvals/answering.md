---
layout: default
title: "Rispondere a un'approvazione"
parent: "Approvazioni"
nav_order: 1
translated_from: 16ac16af03f0b2145e691a5a13d33168d1b54aef
---

# Rispondere a un'approvazione
{: .no_toc }

Approvare o rifiutare un job nell'app, in Slack, o da un messaggio in Teams, Telegram o nella tua mail
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Per chiunque approvi job: dove ti arrivano le richieste, come rispondere, e cosa fa la tua risposta.

---

## I job che ti attendono

Un modulo può avere un [punto di approvazione](../../forms/approval.html): il suo job si ferma lì, nello stato `approve`, finché le persone che nomina non hanno risposto. Lo scopri in più posti:

- **La campanella** nell'intestazione conta i job in attesa di un'approvazione che puoi dare (vedi [Nell'app](../../notifications/in-the-app.html)).
- **Job > In attesa di approvazione** li elenca.
- **Una notifica desktop**, quando le hai attivate (vedi [Notifiche](../notifications.html)).
- **Un messaggio** in Slack, Microsoft Teams, Telegram o nella tua mail, quando il modulo ne invia uno lì.

---

## Dove puoi rispondere

Dalla 7.12.0 anche un messaggio porta **Approva** e **Rifiuta**, così puoi partire da dove lo leggi:

| Dove | Cosa fanno Approva e Rifiuta |
|---|---|
| **L'app** | Decidi nell'esame del job, con un commento se vuoi |
| **Slack**, tramite un'app Slack | Votano in Slack stesso, dopo che Slack ti chiede di confermare |
| **Slack**, tramite un webhook | Aprono l'esame del job in AnsibleForms, dove confermi |
| **Microsoft Teams** | Aprono l'esame del job in AnsibleForms, dove confermi |
| **Telegram** | Aprono l'esame del job in AnsibleForms, dove confermi; sono link nel testo |
| **Mail** | Aprono l'esame del job in AnsibleForms, dove confermi |
| **Una notifica desktop**, in Chrome ed Edge | Votano subito, senza aprire l'app |

Se non hai effettuato l'accesso, un link ti porta prima all'accesso, poi all'esame. Un link la cui approvazione è già decisa lo dice e non cambia nulla.

Un admin sceglie come funziona Slack quando aggiunge il canale (vedi [Votare da Slack](../../notification-channels/slack.html#voting-from-slack)). Per votare in Slack, il tuo account Slack deve avere lo stesso indirizzo email del tuo utente AnsibleForms. Se accedi tramite una directory o il single sign-on, devi aver già effettuato l'accesso ad AnsibleForms. L'aspetto di ogni messaggio è descritto in [Richieste di approvazione](../../notifications/approvals.html).

---

## Approvare o rifiutare

**Esamina approvazione**, nella pagina del job o nel menu della sua riga, mostra cosa viene chiesto, il modulo, chi ha avviato il job e quando. Mostra anche quante approvazioni ha finora e quando scade, se il modulo lo imposta o, dalla 7.14.0, se l'istanza ha un [limite di tempo](../../forms/approval.html#a-time-limit).

| Risposta | Cosa succede |
|---|---|
| **Approva** | Il job prosegue, o attende gli altri approvatori o la sua fase successiva |
| **Rifiuta** | Il job termina come `rejected`, qualunque cosa abbiano detto gli altri approvatori. In un [workflow](../../workflows/running.html#approvals) fallisce solo l'approvazione, e il workflow prosegue lungo i suoi collegamenti *in caso di errore* |

Dalla 7.12.0 puoi aggiungere un **Commento**, come un numero di ticket o il motivo di un rifiuto. Viene conservato con il tuo voto. Un voto da Slack o da una notifica desktop non ha commento.

Voti una sola volta su un'approvazione, e non puoi cambiare il tuo voto in seguito.

---

## Cosa non puoi approvare

In due casi a un approvatore può essere negata l'approvazione, così che più di una persona esamini un job:

- **Un job che hai avviato tu**, salvo che il suo modulo imposti `allowSelf`. Se sei uno dei suoi approvatori, puoi comunque rifiutarlo, per ritirarlo.
- **Una seconda fase dello stesso job** (dalla 7.12.0), quando ne hai approvata una precedente, salvo che il suo modulo imposti `allowSameApprover`.

Nessuna delle due vale per un admin, che può approvare qualsiasi job.

---

## Più approvatori, fasi e limiti di tempo

Dalla 7.12.0 un modulo può chiedere più di una risposta, o una risposta entro un certo tempo:

- **Più approvatori**: il job attende che abbia approvato un numero sufficiente di persone diverse, per esempio 2 su 3. Basta un rifiuto per respingerlo.
- **Fasi**: un gruppo approva dopo l'altro, per esempio un team lead, poi i DBA. Ti viene chiesto quando inizia la tua fase.
- **Un limite di tempo**: quando nessuno decide in tempo, il job viene rifiutato o approvato da solo, come dice il modulo.

Mentre sei via, qualcun altro può rispondere per te: vedi [Delegare le tue approvazioni](delegating.html). Come un modulo imposta il resto è descritto in [Punti di approvazione](../../forms/approval.html#approvers-and-stages).

---

## Chi ha votato

Dalla 7.12.0 la pagina del job elenca i **Voti**: chi ha approvato o rifiutato, quando, per chi se era un delegato, e il suo commento. Con le fasi, mostra ogni fase e a che punto è.

Lo dice anche l'output del job, per esempio `approved by maria, 1 of 2`, e `in Slack` per un voto dato lì. Telegram, e Slack quando funziona tramite la sua app, modificano il loro messaggio a ogni voto; Teams e un webhook di Slack ricevono un breve messaggio quando una fase è decisa.

I voti sopravvivono al job: vengono conservati quando questo viene ripulito. Un admin, o chiunque possa vedere il registro di audit, li legge tutti nell'API con `GET /api/v2/approval-votes`.
