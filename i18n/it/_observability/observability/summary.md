---
layout: default
title: "Riepilogo"
nav_order: 2
translated_from: cf57ed44d8b43264c2ae84fe82597df53a21ef73
---

# Riepilogo
{: .no_toc }

Cosa è in esecuzione ora, com'è andata la giornata e cosa richiede attenzione
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Cosa richiede attenzione

Queste righe compaiono in cima alla pagina, solo quando c'è qualcosa da guardare. Un clic su una di esse apre la sua pagina:

| Riga | Compare quando |
|---|---|
| **Job terminati oggi che richiedono attenzione** | Un job di oggi è terminato con un avviso |
| **Runner in attesa di approvazione** | Un runner o un builder ha chiesto di unirsi |
| **Non connessi** | Un runner o un builder attivato non è connesso |
| **Repository con pull non riuscito** | L'ultimo pull di un repository è fallito |
| **Repository con push non riuscito** | L'ultimo push di un repository è fallito |
| **Disco quasi pieno** | Il disco della cartella dei dati è pieno all'85% o più |
| **Controlli con avviso** | Un controllo della pagina [Stato](status.html) è giallo; uno rosso ha una riga tutta sua |

---

## I job di oggi

Ogni gruppo qui sotto ha una scheda con il suo numero, e un clic sulla scheda apre la sua tabella:

* **Job pianificati per oggi**
* **Job in esecuzione**
* **Job in pausa**
* **Job da approvare**
* **Job riusciti oggi**
* **Job falliti oggi**

Oggi comincia a mezzanotte nel fuso orario del tuo browser. La pagina mostra i job che puoi vedere in **Job**, e quelli pianificati solo se puoi vedere le pianificazioni. Si aggiorna ogni 30 secondi, e subito quando cambia un job, un runner o un repository. I controlli della pagina **Stato** interrogano altri sistemi, quindi vengono eseguiti meno spesso: quando la pagina si apre, poi ogni 5 minuti, e con **Aggiorna**.
