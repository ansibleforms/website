---
layout: default
title: "Canali"
nav_order: 5
has_children: true
has_toc: false
redirect_from:
  - /notification-channels/testing.html
permalink: /notification-channels.html
translated_from: a9890260c15489e264d0d5d1b62ca55abd022cc5
---

# Canali di notifica
{: .no_toc }

Dove vanno mail e messaggi: mail, Slack, Teams, Telegram, webhook
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Cos'è un canale

Un canale di notifica è un posto a cui AnsibleForms può inviare un messaggio: un server mail, un canale Slack, un canale Microsoft Teams, una chat Telegram o qualsiasi indirizzo web che accetta JSON. Un admin aggiunge i canali una volta, e i moduli poi li indicano nelle loro `notifications` e nella loro `approval` con `channels:`. Un modulo di patch notturne può indicare `ops-teams`, e quando il webhook di Teams cambia, lo cambi su quel solo canale, non in ogni modulo.

Un messaggio che non si può inviare viene scritto nel log. Non fa mai fallire il job o l'approvazione di cui parlava.

---

## I tipi

Ogni canale ha un tipo, scelto quando lo crei. Ognuno ha qui una pagina propria:

- [Mail](notification-channels/mail.html): mail tramite un server SMTP, la scelta più comune per le richieste di approvazione.
- [Microsoft 365](notification-channels/microsoft-365.html): mail tramite Microsoft 365 con una registrazione dell'app invece di una password, dalla 7.6.0.
- [Slack](notification-channels/slack.html): un messaggio in un canale Slack, tramite un webhook in entrata o, dalla 7.12.0, un'app Slack.
- [Microsoft Teams](notification-channels/teams.html): una scheda in un canale Teams, tramite un webhook di Workflows.
- [Telegram](notification-channels/telegram.html): un messaggio di un bot in una chat Telegram.
- [Webhook](notification-channels/webhook.html): una richiesta JSON a qualsiasi endpoint HTTP, come uno strumento di ticketing, costruita da un template.

Dalla 7.12.0, una richiesta di approvazione inviata a Slack, Teams, Telegram o via mail porta **Approva** e **Rifiuta** oltre al link al job. Vedi [Richieste di approvazione](notifications/approvals.html).

---

## Aggiungere un canale

I canali si trovano in **Connessioni > Notifiche**. L'elenco mostra se ogni canale è abilitato, il suo nome, il suo tipo e la sua descrizione; il server mail predefinito ha una pillola **Predefinito** dopo il suo tipo.

**Aggiungi canale di notifica** apre una finestra di dialogo a passaggi. Prima il **Canale**: il suo nome, che è ciò che i moduli scrivono in `channels:`, e una descrizione facoltativa. Poi il **Tipo**, che non si può cambiare in seguito. I passaggi successivi dipendono dal tipo e sono spiegati nella sua pagina: un canale mail chiede la sua credenziale e il suo mittente, un canale Slack la sua modalità di consegna, poi il suo webhook o la sua app Slack, un canale Teams il suo webhook, un canale Telegram il suo bot, un webhook il suo endpoint e il suo contenuto.

Una volta creato, una riga apre la pagina del canale, con gli altri passaggi come schede dopo **Dettagli**, e **Invia prova**, **Elimina** e **Salva** in alto a destra. In **Dettagli**, l'interruttore **Abilitato** attiva o disattiva il canale; un canale disattivato viene saltato e il log lo dice. Un canale mail ha lì anche l'interruttore **Predefinito**; si disattiva solo rendendo predefinito un altro canale. Entrambi vengono scritti da **Salva**. Il menu della riga offre le stesse azioni: **Modifica**, **Attiva** o **Disattiva**, **Imposta come predefinito** per la mail, **Invia prova** ed **Elimina**.

---

## Chi può modificare i canali

Gli admin, e gli utenti con l'opzione di ruolo `showConnectionsSettings`. Un utente del genere non può scegliere una credenziale che solo un admin può indicare (vedi [Chi può modificare una credenziale](credentials.html#who-may-change-a-credential)). Quando cambia dove invia un canale, come l'indirizzo di un webhook o l'indirizzo di una Bot API di Telegram, il canale perde la credenziale che indicava, a meno che non ne scelga una nella stessa modifica, così un token non viene mai inviato a un nuovo indirizzo senza che qualcuno lo scelga. Su un canale mail che invia tramite Microsoft 365, solo un admin può modificare **Mittente mail** e **Invia tramite**.

Un canale dichiarato nel [config seed](seed/) è in sola lettura in questa pagina, e si può comunque provare. I canali possono anche stare in un repository; vedi [Come codice](notifications/as-code.html).
