---
layout: default
title: "Analisi"
nav_order: 6
translated_from: e6160dacfb4bb80df04dd31af390c4d1b1b779ed
---

# Analisi
{: .no_toc }

Il bilancio degli ultimi giorni: le esecuzioni, le modifiche, gli errori e le approvazioni
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Dalla 7.14.0 le pagine di Analisi riassumono i job di un periodo. Il [periodo, il grafico e la tabella](./#the-period) funzionano allo stesso modo in tutte.

---

## Esecuzioni dei moduli

Quanto spesso viene eseguito ogni modulo, quante esecuzioni riescono e quanto durano. Un'esecuzione è un job terminato; i passi di un modulo multistep o di un workflow non contano da soli:

| Scheda | Cosa mostra |
|---|---|
| **Esecuzioni** | I job terminati, comunque siano finiti |
| **Tasso di successo** | La quota riuscita, tra quelle riuscite o fallite. Un job terminato con un avviso conta come riuscito |
| **Esecuzioni fallite** | I job falliti |
| **Durata media** | Quanto sono durate le esecuzioni riuscite, senza il tempo in cui erano in pausa |
| **Attesa media** | Quanto hanno atteso i job per un runner |

Il grafico mostra le esecuzioni secondo come sono finite: riuscite, fallite, interrotte, rifiutate o abbandonate. La tabella ha una riga per ogni modulo, con gli stessi numeri, la sua esecuzione più lunga, quanti utenti l'hanno eseguito, chi l'ha eseguito di più e la sua ultima esecuzione.

La pagina comprende ogni job ancora conservato, anche quelli precedenti alla 7.14.0. Solo l'attesa viene registrata dalla 7.14.0 in poi.

---

## Modifiche agli host

Cosa hanno cambiato i job su ogni host. Le schede contano le modifiche, e gli host, i job e i moduli da cui provengono. Una modifica è un task che Ansible segnala come changed, e un job in [modalità check](../jobs/actions.html#check-mode) non ne ha nessuna.

La tabella ha una riga per ogni job e host: i task che hanno cambiato qualcosa, il modulo, chi l'ha avviato e chi l'ha approvato. La freccia di una riga elenca i suoi task uno per uno, e il numero del job apre il job. La pagina comprende ogni job ancora conservato.

---

## Errori degli host

Cosa è fallito su ogni host, e perché. Le schede contano gli errori, e gli host, i job e i moduli da cui provengono. Il grafico distingue i task falliti dagli host che erano **Non raggiungibile**.

La tabella è quella di **Modifiche agli host**, con l'errore di ogni task al posto degli approvatori. Ciò che un playbook ignora o recupera non è un errore, e un job fallito prima di raggiungere un host non è qui: cercalo nella pagina [Job](jobs.html). La pagina comprende ogni job ancora conservato.

---

## Approvazioni

Come è finita ogni [approvazione](../forms/approval.html). Un'approvazione con più fasi conta una volta per ogni fase:

| Scheda | Cosa mostra |
|---|---|
| **Approvate** | Le approvazioni che qualcuno ha approvato |
| **Rifiutate** | Quelle che qualcuno ha rifiutato |
| **Scadute** | Quelle che nessuno ha deciso in tempo, sia che il job sia poi proseguito sia che sia stato rifiutato |
| **Attesa media** | Quanto hanno atteso i job per la decisione |

La tabella ha una riga per ciascuna: il modulo, l'approvazione, chi l'ha decisa e per conto di chi, quanto ha atteso il job, l'esito e il commento. Il numero del job apre il job.

La cronologia comincia con la 7.14.0 e viene conservata per 90 giorni. L'aggiornamento la riempie con i voti dei 90 giorni precedenti, senza quanto hanno atteso i job né le approvazioni scadute.
