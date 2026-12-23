---
layout: default
title: "Job salvati"
nav_order: 4
has_children: true
has_toc: false
redirect_from:
  - /schedules/stored-jobs.html
translated_from: 1248471eb46b5348a8f63682528fb9870ae9b98c
---

# Job salvati
{: .no_toc }

Conservare i dati di un modulo per ricaricarli più tardi
{: .fs-6 .fw-300 }

---

Per chiunque compili più volte lo stesso modulo: cos'è un job salvato, e cosa non è.

---

## Cos'è un job salvato

Un job salvato sono i valori di un modulo, salvati con un nome, con cui compilare il modulo in seguito. Non è un job, e nulla viene eseguito finché non lo carichi e invii il modulo. Per eseguire invece un modulo a un'ora stabilita, crea una [pianificazione](schedules.html).

Salvare richiede l'opzione di ruolo `allowStoredJobs` (vedi [Opzioni dei ruoli](../repositories/role-options.html)).

---

## In questa sezione

Ogni argomento ha una pagina dedicata:

| Pagina | Cosa tratta |
|---|---|
| [Salvare e caricare](stored-jobs/storing.html) | Salvare i valori di un modulo, e compilarlo di nuovo con essi |
| [La pagina dei job salvati](stored-jobs/managing.html) | Trovare, modificare, aprire ed eliminare i job salvati |
| [Ultimo uso ed esecuzioni](stored-jobs/runs.html) | Quando un job salvato è stato usato l'ultima volta, e i job avviati da esso |
| [Quando viene rimosso](stored-jobs/removal.html) | In una data, dopo giorni senza uso, o mai |
