---
layout: default
title: "La pagina delle pianificazioni"
parent: "Pianificazioni"
nav_order: 2
translated_from: d70617aa49be61ec3f27e6c22414ae83d41da6dd
---

# La pagina delle pianificazioni
{: .no_toc }

Ogni pianificazione in un unico elenco, e la pagina di ciascuna
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Per gli utenti con `allowScheduledJobs`: trovare, modificare, eseguire e disattivare le pianificazioni.

---

## L'elenco delle pianificazioni

**Job > Pianificati** elenca tutte le pianificazioni e richiede `allowScheduledJobs`; una riga apre la pagina della pianificazione.

| Colonna | Mostra |
|---|---|
| **Abilitato** | Se la pianificazione gira secondo la propria tempistica |
| **Nome** e **Modulo** | La pianificazione, e il modulo che esegue |
| **Pianificazione** | La sua tempistica in linguaggio corrente, come *At 02:00 AM*; passaci sopra per vedere il cron o la regola stessa |
| **Ultima esecuzione** | Quando ha girato l'ultima volta |
| **Prossima esecuzione** | Quando gira la prossima volta, un trattino quando non ha esecuzioni in programma |
| **Stato** | Il suo ultimo avvio: se ha avviato un job, o **Avvio…** mentre ne avvia uno |

La colonna **Pianificazione** indica una pianificazione una tantum come **Esecuzione una tantum**. Una rrule che il linguaggio corrente non sa descrivere viene mostrata così com'è. Il menu di ogni riga offre:

| Azione | Cosa fa |
|---|---|
| **Modifica** | Apre la pagina della pianificazione |
| **Esegui ora** | Esegue subito la pianificazione, senza attendere la sua tempistica |
| **Attiva** o **Disattiva** | Attiva o disattiva la pianificazione, a seconda del caso, come mostra la sua colonna **Abilitato** |
| **Elimina** | Rimuove la pianificazione; smette subito di girare |

**Nuova pianificazione** ne crea una da zero, in tre passaggi: **Dettagli** (il suo **Nome**, la **Descrizione** e il **Modulo**), **Pianificazione** (la sua tempistica e la sua fine) e **Variabili extra**. **Variabili extra** è YAML senza un modulo che lo compili, quindi aggiungi tu i valori di cui il playbook ha bisogno, come dizionario (coppie chiave: valore).

---

## La pagina di una pianificazione

La pagina di una pianificazione riprende i passaggi della sua finestra di dialogo come schede, con **Esegui ora**, **Elimina** e **Salva** in alto a destra.

| Scheda | Cosa contiene |
|---|---|
| **Dettagli** | **Nome**, **Descrizione**, **Modulo**, poi **Ultimo avvio**, **Job avviato**, **Ultima esecuzione**, **Prossima esecuzione** e **Abilitato** |
| **Pianificazione** | Come è temporizzata (vedi [La tempistica di una pianificazione](timing.html#timing-a-schedule)) e come termina (vedi [La fine di una pianificazione](timing.html#the-end-of-a-schedule)) |
| **Variabili extra** | Lo YAML che riceve il job; per una pianificazione tenuta in git, anche i prompt del suo file |
| **Esecuzioni** | I job che ha avviato, il più recente per primo; una riga apre il job |

**Ultimo avvio** dice com'è andato il suo ultimo avvio, come stato: uno fallito ne dice il motivo al passaggio del mouse. **Job avviato** rimanda al job che ha avviato, così puoi aprirlo e vedere come è finito. La scheda **Esecuzioni** elenca i job che puoi vedere, con l'utente con cui hanno girato, il loro inizio, la fine, la durata e lo stato; il loro numero è nel titolo della scheda.

L'interruttore **Abilitato** mette in pausa una pianificazione senza eliminarla, e viene salvato con **Salva**, come ogni campo della pagina. Una pianificazione disattivata resta nell'elenco con le sue impostazioni, ma non gira da sola: una ricorrente salta le sue esecuzioni, e una una tantum attende oltre il suo momento finché non viene riattivata. **Esegui ora** la esegue comunque su richiesta. Una nuova pianificazione è attiva.
