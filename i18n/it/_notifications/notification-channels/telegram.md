---
layout: default
title: Telegram
parent: Canali di notifica
nav_order: 3
translated_from: e5901e558d29fbb2fcd9d548dc4babcfe7c96fdd
---

# Telegram
{: .no_toc }

Un messaggio di un bot in una chat, un gruppo o un canale Telegram
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## A cosa serve

Un canale Telegram fa pubblicare a un tuo bot in una chat, un gruppo o un canale Telegram, per esempio il gruppo di reperibilità: un'esecuzione notturna di patch fallita, o una richiesta di approvazione con i suoi link. AnsibleForms chiama la Bot API di Telegram; Telegram non ha mai bisogno di raggiungere AnsibleForms.

---

## Cosa ti serve prima

Un bot e l'id della chat in cui pubblica:

1. In Telegram, scrivi a **@BotFather**, invia `/newbot` e rispondi alle sue domande. Risponde con il token del bot, come `123456789:AAE...`.
2. Aggiungi il bot al gruppo o al canale in cui deve pubblicare. In un canale, rendilo un admin che può pubblicare messaggi.
3. Trova l'id della chat: invia un messaggio nel gruppo, poi apri `https://api.telegram.org/bot<token>/getUpdates` in un browser e leggi `chat.id` nella risposta. L'id di un gruppo o di un canale è un numero negativo, come `-1001234567890`.

In AnsibleForms, tieni il token in una credenziale: in [Connessioni > Credenziali](../credentials.html), crea una credenziale **api** la cui password è il token del bot.

---

## Aggiungerlo

In **Connessioni > Notifiche**, **Aggiungi canale di notifica**, dagli un nome come `oncall-telegram` e scegli il tipo **Telegram**. Seguono due passaggi:

- **Credenziali**: il **Token del bot**, la credenziale api che hai creato.
- **Bot**: l'**Id della chat** in cui pubblica il bot, e l'**Indirizzo della Bot API**, che lasci vuoto a meno che tu non gestisca un tuo server Bot API; vuoto significa `api.telegram.org`.

---

## Cosa pubblica

Ogni messaggio ha il suo titolo in grassetto, il suo testo, e dei link sotto:

- Una [notifica di job](../notifications/jobs.html) ha un link al job.
- Una [richiesta di approvazione](../notifications/approvals.html) ha, dalla 7.12.0, **Approva**, **Rifiuta** e **Apri il job** come link nel testo. Approva e Rifiuta aprono la revisione del job in AnsibleForms con quella scelta pronta; l'approvatore conferma comunque lì. Sono link e non pulsanti perché Telegram rifiuta i pulsanti verso indirizzi che ritiene non validi, come un nome di intranet, e scarterebbe l'intero messaggio.
- A differenza di Slack e Teams, un messaggio Telegram si può modificare: dalla 7.12.0 la richiesta di approvazione stessa viene aggiornata a ogni voto, come "Approved by maria at 10:42. 1 of 2 approvals.", e perde i suoi link Approva e Rifiuta una volta decisa la fase.

Senza **URL radice pubblica** (**Sistema > Generale**, scheda **Server**) i messaggi non hanno link.

---

## Come codice

In un repository o nel config seed, il canale indica la sua credenziale:

```yaml
controller_notifications:
  - name: oncall-telegram
    type: telegram
    token_credential: telegram-bot
    chat_id: "-1001234567890"
```

Vedi [Come codice](../notifications/as-code.html).

---

## Provare

**Invia prova**, sulla pagina del canale o nel menu della sua riga, fa pubblicare al bot un messaggio di prova nella chat. La prova usa il canale così come è salvato, quindi salva prima le tue modifiche, e funziona su un canale disattivato. Se non riesce, la finestra di dialogo dice perché.
