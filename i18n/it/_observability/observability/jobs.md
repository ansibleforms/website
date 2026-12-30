---
layout: default
title: "Job"
nav_order: 3
translated_from: 0fb57a26d7ef6369f15e9ec3c8cefdf15a26e3cf
---

# Job
{: .no_toc }

I job pianificati, in esecuzione e in attesa ora, e quelli terminati in un periodo
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Le schede

Dalla 7.14.0 questa pagina mostra i job del [periodo](./#the-period) scelto accanto al titolo, oggi all'apertura. Nella 7.13 erano nella pagina [Riepilogo](summary.html). Ogni scheda ha un conteggio e apre la sua tabella:

| Scheda | Cosa conta |
|---|---|
| **Job pianificati per oggi** | Le esecuzioni pianificate ancora da venire oggi, una per ogni esecuzione; solo per gli utenti che possono vedere le pianificazioni |
| **Job in esecuzione** | I job in esecuzione ora |
| **Job in pausa** | I job in pausa ora |
| **Job da approvare** | I job che attendono un'approvazione ora |
| **Job riusciti oggi** | I job riusciti; **Job riusciti** per un periodo più lungo |
| **Job falliti oggi** | I job falliti; **Job falliti** per un periodo più lungo |

Le prime quattro riguardano il momento attuale, quindi sono in grigio per **Settimana scorsa** e **Mese scorso**. Un job terminato con un avviso non è in nessuna delle ultime due: il [Riepilogo](summary.html) lo conta tra ciò che richiede attenzione.

---

## Le tabelle

La pagina si apre sulla prima scheda che contiene qualcosa. Un clic su una riga apre il job, o la pianificazione di un'esecuzione pianificata. La ricerca guarda in tutte le schede insieme, e ogni scheda conta allora le righe che trova.

Una tabella mostra tante righe quante ne entrano nella finestra, i job più recenti per primi. Ogni job, con i suoi filtri e le sue azioni, è in [**Job**](../jobs/) nell'intestazione. La pagina si aggiorna ogni 30 secondi, e subito quando cambia un job; un periodo già finito viene letto una volta sola.
