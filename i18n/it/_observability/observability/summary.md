---
layout: default
title: "Riepilogo"
nav_order: 2
translated_from: bd6ae0aba9aeaba5df4db0ea032d76cb6611c9f4
---

# Riepilogo
{: .no_toc }

Cosa richiede attenzione, i job di un periodo e il sistema a colpo d'occhio
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Cosa richiede attenzione

Queste righe compaiono in cima alla pagina, solo quando c'è qualcosa da guardare. Un clic su una di esse apre la sua pagina, e la × le chiude finché non apri di nuovo la pagina:

| Riga | Compare quando |
|---|---|
| **Job terminati oggi che richiedono attenzione** | Un job del periodo è terminato con un avviso |
| **Runner in attesa di approvazione** | Un runner o un builder ha chiesto di unirsi |
| **Non connessi** | Un runner o un builder attivato non è connesso |
| **Repository con pull non riuscito** | L'ultimo pull di un repository è fallito |
| **Repository con push non riuscito** | L'ultimo push di un repository è fallito |
| **Disco quasi pieno** | Il disco della cartella dei dati è pieno all'85% o più |
| **Controlli con avviso** | Un controllo della pagina [Stato](status.html) è giallo; uno rosso ha una riga tutta sua |

---

## I job

Dalla 7.14.0 la pagina mostra il [periodo](./#the-period) scelto accanto al titolo, oggi all'apertura. Le sue schede contano i job pianificati, in esecuzione, in pausa e in attesa di approvazione ora, e quelli riusciti e falliti nel periodo. Un clic su una scheda apre la sua tabella nella pagina [Job](jobs.html). Nella 7.13 era la pagina stessa a elencare i job di oggi.

Sotto le schede ci sono le esecuzioni del periodo, in un grafico secondo come sono finite, con il loro numero, il tasso di successo e quelle fallite. Un clic su un giorno del grafico mostra solo quel giorno, anche nelle schede e negli ultimi errori. Il titolo porta a [Esecuzioni dei moduli](insights.html#form-runs), per lo stesso periodo.

---

## Il sistema

Quattro schede mostrano come sta l'istanza ora, qualunque sia il periodo. Ognuna apre la sua pagina:

| Scheda | Cosa mostra |
|---|---|
| **Runner** | Quanti sono connessi tra quelli attivati, con i job che eseguono e quelli in attesa di uno |
| **Calcolo** | La CPU in uso |
| **Memoria** | La memoria in uso |
| **Archiviazione** | Quanto è pieno il disco della cartella dei dati |

---

## Gli ultimi errori

Gli ultimi cinque job falliti nel periodo, ognuno con l'host su cui è fallito e il motivo. Un clic su uno apre il job, e il titolo porta a [Errori degli host](insights.html#host-failures).

---

## Quanto è aggiornata

La pagina legge i job ogni 30 secondi, e subito quando cambia un job, un runner o un repository. Il grafico segue al massimo ogni minuto. I controlli della pagina **Stato** interrogano altri sistemi, quindi vengono eseguiti meno spesso: quando la pagina si apre, poi ogni 5 minuti, e con **Aggiorna**.
