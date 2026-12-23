---
layout: default
title: "Approvazioni"
nav_order: 5
has_children: true
has_toc: false
translated_from: ba18c917823bc7a7112f5147e4a48d3883fd4a74
---

# Approvazioni
{: .no_toc }

Approvare o rifiutare i job che ti attendono, e passare ad altri le tue approvazioni mentre sei via
{: .fs-6 .fw-300 }

---

Per chiunque approvi job: cosa ti attende, e chi risponde mentre sei via.

---

## Come funzionano le approvazioni

Un modulo può chiedere un'approvazione prima di essere eseguito, o tra due dei suoi passi. Il suo job attende allora che le persone nominate dal modulo abbiano risposto, e prosegue o termina secondo la loro risposta.

Puoi rispondere nell'app, o partire da un messaggio: dalla 7.12.0 una richiesta in Slack, Microsoft Teams, Telegram o nella tua mail ha **Approva** e **Rifiuta**. Con un'[app Slack](../notification-channels/slack.html#voting-from-slack) voti in Slack stesso; gli altri aprono il job in AnsibleForms, dove confermi (vedi [Dove puoi rispondere](approvals/answering.html#where-you-can-answer)).

Mentre sei via, una delega permette a qualcun altro di rispondere per te. Come un modulo chiede un'approvazione è descritto in [Punti di approvazione](../forms/approval.html), per chi crea i moduli.

---

## Cosa può fare un'approvazione

La release 7.12.0 ha introdotto tutto questo. Il modulo imposta gli approvatori, le fasi e il limite di tempo; il resto vale per ogni approvazione:

| Cosa | Cosa significa per te | Per saperne di più |
|---|---|---|
| **Più approvatori (quorum)** | Il job attende che abbia approvato un numero sufficiente di persone diverse, per esempio 2 su 3 | [Più approvatori](../forms/approval.html#several-approvers) |
| **Fasi** | Un gruppo approva dopo l'altro, ogni fase con i propri approvatori e il proprio quorum | [Approvatori e fasi](../forms/approval.html#approvers-and-stages) |
| **Gruppi e utenti** | Gli approvatori si nominano per gruppo o per utente, oltre che per ruolo | [Approvatori e fasi](../forms/approval.html#approvers-and-stages) |
| **Limite di tempo** | Quando nessuno decide in tempo, il job viene rifiutato, o approvato, da solo | [Un limite di tempo](../forms/approval.html#a-time-limit) |
| **Delega** | Un utente, un gruppo o un ruolo risponde per te mentre sei via | [Delegare le tue approvazioni](approvals/delegating.html) |
| **Rispondere da un messaggio** | Slack, Teams, Telegram e la mail portano **Approva** e **Rifiuta** | [Dove puoi rispondere](approvals/answering.html#where-you-can-answer) |
| **Commenti e voti** | Tu dici perché, e il job mostra chi ha votato, quando e per chi | [Chi ha votato](approvals/answering.html#who-voted) |

Due regole garantiscono che guardi anche una seconda persona: dalla 7.3.0 non approvi un job che hai avviato tu, e dalla 7.12.0 non approvi due fasi dello stesso job. Un modulo può togliere l'una o l'altra.

---

## In questa sezione

Ogni argomento ha una pagina dedicata:

| Pagina | Cosa tratta |
|---|---|
| [Rispondere a un'approvazione](approvals/answering.html) | Approvare o rifiutare un job nell'app, in Slack, o da un messaggio in Teams, Telegram o nella tua mail |
| [Delegare le tue approvazioni](approvals/delegating.html) | Far approvare qualcun altro per te mentre sei via |
| [Gestire le deleghe](approvals/managing.html) | Chi può delegare, e le deleghe di ogni utente |
