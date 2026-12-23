---
layout: default
title: "La pagina dei job salvati"
parent: "Job salvati"
nav_order: 2
translated_from: 16e22dc0b82ec264d3b7252c3514d4fe7b552eba
---

# La pagina dei job salvati
{: .no_toc }

Trovare, modificare, aprire ed eliminare i job salvati
{: .fs-6 .fw-300 }

---

Per chiunque abbia un ruolo con `allowStoredJobs`: l'elenco, e cosa offre ogni riga.

**Job > Salvati** elenca i tuoi job salvati con il loro modulo, utente, visibilità (**Privato** o **Condiviso**), data di creazione e di scadenza. Un utente con `showSettings` vede quelli di tutti. Ciò che altri hanno condiviso con te non è qui: lo trovi in **Carica da archivio** nel suo modulo.

Dalla 7.6.0 basta `allowStoredJobs` per aprire **Job > Salvati** e il suo pulsante **Nuovo job salvato**, che prima richiedevano anche `showSettings` o `allowScheduledJobs`. La lista **Modulo** offre i moduli aperti dai tuoi ruoli; con `showSettings` o `allowScheduledJobs` li offre tutti.

Dalla 7.7.0 l'elenco ha una colonna ordinabile **Ultimo uso**, così i job salvati ancora in uso si distinguono da quelli abbandonati.

- **Modifica** apre la pagina del job salvato: i suoi **Dettagli** (nome, descrizione, modulo, utente, se è condiviso, quando è stato creato e usato l'ultima volta, e quando viene rimosso), i suoi **Valori**, i valori dei campi salvati in YAML, che lì si possono modificare e salvare, e le sue **Esecuzioni**.
- **Apri nel modulo** apre il suo modulo con i valori salvati già compilati; non gira nulla finché non invii.
- **Elimina** lo rimuove. Puoi modificare ed eliminare i tuoi job salvati; gli utenti con `showSettings` possono farlo con qualsiasi job salvato.
