---
layout: default
title: "Salvare e caricare"
parent: "Job salvati"
nav_order: 1
translated_from: d36d758e375f574b555b98f93461278715017aad
---

# Salvare e caricare
{: .no_toc }

Salvare i valori di un modulo, e compilarlo di nuovo con essi
{: .fs-6 .fw-300 }

---

Per chiunque abbia un ruolo con `allowStoredJobs`: salvare i valori di un modulo, e caricarli.

I job salvati conservano i valori di un modulo così puoi ricaricarli, invece di compilare ogni volta gli stessi campi.

Per salvare, compila il modulo, apri il menu a tendina accanto a **Invia** e scegli **Salva**. Nel pannello che si apre, intitolato **Salva** con il nome del modulo, inserisci un **Nome**, una **Descrizione** facoltativa e quando viene **Rimosso** (vedi [Quando viene rimosso](removal.html)), poi fai clic su **Salva**. I campi password e costante non vengono mai salvati. La finestra di dialogo di un sottomodulo, come la riga di una lista, ha **Carica da archivio** e **Salva in archivio** propri, e conserva i valori non completati senza validarli.

Per caricare, seleziona **Carica da archivio** in cima al modulo. Il pannello elenca i tuoi job salvati per quel modulo, con le date di creazione e di scadenza; selezionane uno per compilare il modulo con i suoi valori. Non gira nulla finché non invii.

Dalla 7.5.0 un job salvato si può condividere. Resta tuo: gli altri possono caricarlo, e solo tu, o un utente con `showSettings`, puoi modificarlo o eliminarlo. Entrambe le parti hanno bisogno di un'opzione di ruolo:

| Opzione di ruolo | Cosa permette |
|---|---|
| `allowStoredJobsShare` | Attivare **Condividi con altri utenti** al momento del salvataggio, o nella pagina del job salvato |
| `allowStoredJobsViewAll` | Vedere quelli condivisi da altri utenti in **Carica da archivio**, ognuno con il nome del suo proprietario |

Per impostazione predefinita le hanno solo gli admin. Gli altri vedono solo un job salvato di un modulo che possono aprire, senza i valori delle sue password, e un modulo con `allowStoredJobSharing: false` disattiva la condivisione dei suoi job salvati.

Dalla 7.14.0 un job salvato non conserva password a nessun livello: anche quelle digitate nelle righe di una lista, in un sottomodulo YAML o nella finestra di un sottomodulo, che fino alla 7.13 venivano salvate, vengono lasciate fuori. I job salvati più vecchi vengono ripuliti al primo avvio dopo l'aggiornamento. Uno il cui modulo non si può caricare viene mostrato senza alcun valore, indicato nel log e riprovato ogni giorno e a ogni avvio. I [backup](../../production/backups.html) fatti prima, compreso quello preso prima dell'aggiornamento, contengono ancora i vecchi valori.

I job salvati vengono conservati nel database di AnsibleForms (tabella `stored_jobs`), con il nome del modulo, il tuo utente come `<type>/<username>` (per esempio `local/admin`) e i valori in JSON. Un nome deve essere univoco per utente e modulo; salvarne un secondo con lo stesso nome fallisce con "A saved form with this name already exists."
