---
layout: default
title: "Come gira una pianificazione"
parent: "Pianificazioni"
nav_order: 4
translated_from: ba47f3a87d4374ba1c98c6374398200b52b61c19
---

# Come gira una pianificazione
{: .no_toc }

La coda, l'utente con cui gira un'esecuzione, e il job che crea
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Per gli amministratori e gli autori di playbook: cosa succede quando arriva l'ora di una pianificazione.

---

## Quando arriva la sua ora
{: #how-a-schedule-runs }

Quando una pianificazione è dovuta, viene messa in coda, e il server avvia le pianificazioni in coda una alla volta, controllando la coda ogni 10 secondi.

- Le pianificazioni **ricorrenti** saltano un'esecuzione finché la precedente è ancora in coda o in fase di avvio. Il job stesso non viene atteso: un job che dura più del tempo tra due esecuzioni si sovrappone a quello successivo.
- Le pianificazioni **una tantum** girano entro un minuto dal loro momento, poi vengono eliminate (o conservate, disattivate, quando **Rimuovi dopo l'esecuzione** è disattivato), anche quando vengono avviate con **Esegui ora**.
- **Stato** è `success` quando il job è stato avviato e `failed` quando non è stato possibile. Un `success` dice solo che il job è stato avviato: apri il job per vedere come è finito.

Una pianificazione creata con `allowScheduledJobs` gira come l'utente integrato `Schedule Service` (tipo `schedule`) con il ruolo `admin`. Può eseguire qualsiasi modulo, qualunque sia l'accesso della persona che ha creato la pianificazione, e `ansibleforms_user` nelle sue extravars descrive quell'utente. Un'[esecuzione pianificata](planned-runs.html) gira invece come l'utente che l'ha pianificata.

Il job riceve anche un oggetto `schedule`, così un playbook sa che l'ha avviato una pianificazione:

```yaml
schedule:
  id: 3
  name: Nightly cleanup
  description: ''
  form: Cleanup servers
  one_time_run: null
```

Il suo `one_time_run` è il momento dell'esecuzione di una pianificazione una tantum, `null` per una ricorrente. Porta anche le altre impostazioni della pianificazione, come `enabled` e `repository`, e `run_at`: lo stesso momento con il suo nome precedente alla 7.8.0 (deprecato, rimosso nella 8).

---

## Quando il modulo cambia

Una pianificazione fa riferimento al suo modulo per nome e lo esegue così com'è definito al momento di ogni esecuzione.

- **Il modulo viene modificato**: l'esecuzione successiva usa la nuova definizione (playbook, template, inventario) con le extravars salvate nella pianificazione. Il modulo non viene visualizzato, quindi nessun campo viene ricalcolato; modifica le variabili extra della pianificazione di conseguenza.
- **Il modulo viene rinominato o rimosso**: l'esecuzione fallisce, **Stato** diventa `failed` e **Ultimo avvio**, al passaggio del mouse, riporta `Failed to launch: No such form '<name>'`. Modifica la pianificazione e scegli il modulo giusto, oppure eliminala.

---

## I job pianificati nello storico dei job

Ogni esecuzione di una pianificazione crea un job normale, elencato nella pagina [Job](../) con `Schedule Service` come utente, oppure, per un'esecuzione pianificata, con l'utente che l'ha pianificata. Un job di `Schedule Service` non appartiene alla persona che ha creato la pianificazione, quindi è visibile solo agli amministratori e agli utenti con `showAllJobLogs`; il job di un'esecuzione pianificata è visibile anche al suo utente. La scheda **Esecuzioni** della pianificazione elenca i job che ha avviato, e il suo **Job avviato** rimanda all'ultimo.
