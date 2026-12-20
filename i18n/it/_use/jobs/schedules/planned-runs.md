---
layout: default
title: "Esecuzioni pianificate"
parent: "Pianificazioni"
nav_order: 5
translated_from: 0024423cf160796d590e61f88e396ad3f231f69b
---

# Esecuzioni pianificate
{: .no_toc }

Cosa fa Esegui più tardi: una sola esecuzione di un modulo, come l'utente che l'ha pianificata
{: .fs-6 .fw-300 }

---

Per gli amministratori: le esecuzioni che gli utenti pianificano per sé, e come vengono controllate.

**Esegui più tardi (una volta)** crea un'esecuzione pianificata: una pianificazione una tantum legata all'utente che l'ha scelta. Dalla 7.2.0 questo vale per ogni utente, compreso un admin o uno con `allowScheduledJobs`.

- **Quando viene pianificata**, il server verifica che l'utente possa eseguire il modulo (i suoi `roles`), e la modalità verbose richiede `allowVerboseMode`. Un'esecuzione pianificata è sempre una tantum; un'espressione cron o una rrule viene rifiutata. Dalla 7.13.0 la [modalità check](../actions.html#check-mode) richiede `allowCheckMode`.
- **Con la validazione all'avvio in `enforce`**, i valori dei campi vengono controllati quando viene pianificata, così un'esecuzione che verrebbe rifiutata viene rifiutata mentre l'utente è ancora davanti allo schermo.
- **Quando gira**, il job gira come quell'utente, di sua proprietà, con gli stessi controlli di un avvio dal browser: i ruoli del modulo come sono in quel momento, le extravars riservate rimosse, e la validazione all'avvio. `ansibleforms_user` descrive l'utente.

Chi pianifica senza `allowScheduledJobs` non vede **Job > Pianificati**; il job compare nel suo storico dei job. Un'esecuzione pianificata viene sempre rimossa dopo che è stata eseguita.
