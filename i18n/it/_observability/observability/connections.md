---
layout: default
title: "Connessioni"
nav_order: 8
translated_from: 83ae340d83d2e4415b4e58a361e8a3c7f1e3ffd7
---

# Connessioni
{: .no_toc }

Se i repository, i runner, i builder e le notifiche funzionano
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Dalla 7.14.0 le pagine di Connessioni mostrano cosa è stato dei sistemi configurati in **Impostazioni > Connessioni**. Il [periodo, il grafico e la tabella](./#the-period) funzionano allo stesso modo in tutte.

---

## Repository

Ogni pull e push dei [repository](../repositories/). Un clone e un ripristino contano come pull:

| Scheda | Cosa mostra |
|---|---|
| **Pull** | I pull, compresi quelli falliti |
| **Push** | I push, compresi quelli falliti |
| **Fallite** | I pull e i push falliti |
| **Tempo medio** | Quanto hanno impiegato quelli riusciti |

La tabella ha una riga per ciascuno: il repository, chi o cosa l'ha avviato, quanto ha impiegato, se è riuscito e, quando è fallito, l'errore di git. Ad avviarne uno è un utente, una pianificazione, un workflow, l'avvio del server o una modifica delle impostazioni. Uno il cui nodo si è fermato a metà compare come **Interrotto**.

Le schede e il grafico contano ogni pull e push, e la tabella elenca gli ultimi 1000. La cronologia comincia con la 7.14.0 e viene conservata per 90 giorni.

---

## Runner

Se i runner tengono il passo, o hanno bisogno di più slot:

| Scheda | Cosa mostra |
|---|---|
| **In corso ora** | I job in esecuzione sugli slot di tutti i runner, quelli in attesa di uno slot, e quanti runner sono connessi. È segnalata come **Disconnesso** quando uno non lo è, e **Pieno** quando non resta alcuno slot |
| **Massimo insieme** | Il maggior numero di job eseguiti nello stesso momento nel periodo, e la media |
| **Job terminati** | I job terminati, e quanti di essi sono falliti |
| **Tempo con job in attesa** | Per quanto tempo almeno un job ha atteso uno slot |

Il grafico mostra i job terminati secondo come sono finiti. La tabella ha una riga per ogni ora e runner, con gli stessi numeri e il tempo in cui il runner è stato disconnesso.

Quando i job attendono spesso, dai più slot ai runner o aggiungi un runner. AWX, Jenkins e gli altri prodotti esterni hanno una propria coda che AnsibleForms non vede: i loro job contano tutti come in esecuzione.

La cronologia comincia con la 7.14.0 e viene conservata per 90 giorni. I job terminati si leggono dai job, quindi anche i giorni precedenti li mostrano.

---

## Builder

La stessa pagina per i [builder](../rte/builder.html), sulle immagini che creano: le schede, il grafico, la tabella e la cronologia sono quelli di **Runner**.

---

## Notifiche

Le notifiche che AnsibleForms ha inviato tramite i [canali](../notification-channels.html), e quelle che non ha inviato:

| Scheda | Cosa mostra |
|---|---|
| **Notifiche** | Tutte, una per ogni canale |
| **Tasso di successo** | La quota inviata, tra quelle inviate o fallite |
| **Fallita** | Quelle che non è stato possibile inviare |
| **Saltata** | Quelle non tentate, come quando il canale è disattivato o non c'è un server mail |

La tabella ha una riga per ciascuna: il canale e il suo tipo, di cosa trattava, il modulo, i destinatari di una mail, l'esito e il motivo. Il numero del job apre il job. Il messaggio stesso non viene conservato.

La cronologia comincia con la 7.14.0 e viene conservata per 90 giorni.
