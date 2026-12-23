---
layout: default
title: "Pianificazioni"
nav_order: 3
has_children: true
has_toc: false
redirect_from:
  - /schedules.html
  - /schedules/
  - /schedules/scheduling.html
  - /schedules/schedules-page.html
translated_from: 4776cba75043f92640e942cd03a6c5bb740f68e8
---

# Pianificazioni
{: .no_toc }

Eseguire un modulo più tardi, secondo un cron o una rrule, e gestire tutte le pianificazioni
{: .fs-6 .fw-300 }

---

Per chiunque voglia che un modulo giri senza essere presente: cos'è una pianificazione, e chi può crearne una.

---

## Cos'è una pianificazione

Una pianificazione esegue un modulo da sola, con i valori con cui è stata creata: una volta a un'ora stabilita, o ripetutamente. Ogni esecuzione è un normale [job](./), con il proprio stato e output.

Ne crei una da un modulo, con la freccia accanto a **Invia**, o in **Job > Pianificati**. Cosa puoi fare dipende dalle tue [opzioni dei ruoli](../repositories/role-options.html):

| Opzione di ruolo | Cosa permette |
|---|---|
| `allowPlannedJobs` | **Esegui più tardi**: pianificare per te stesso l'esecuzione di un modulo, una volta |
| `allowScheduledJobs` | Creare, vedere e modificare ogni pianificazione, una tantum e ricorrente: un'opzione di livello admin (vedi [l'avvertenza](schedules/creating.html#the-form-actions)) |

---

## In questa sezione

Ogni argomento ha una pagina dedicata:

| Pagina | Cosa tratta |
|---|---|
| [Pianificare un modulo](schedules/creating.html) | Eseguire un modulo più tardi, o ripetutamente, dal modulo stesso |
| [La pagina delle pianificazioni](schedules/list.html) | Ogni pianificazione in un unico elenco, e la pagina di ciascuna |
| [Orari e fine](schedules/timing.html) | Con un cron, con una regola di ricorrenza o una volta sola, e quando si ferma |
| [Come gira una pianificazione](schedules/running.html) | La coda, l'utente con cui gira un'esecuzione, e il job che crea |
| [Esecuzioni pianificate](schedules/planned-runs.html) | Cosa fa Esegui più tardi: una sola esecuzione di un modulo, come l'utente che l'ha pianificata |
| [In git e nell'API](schedules/as-code.html) | Le pianificazioni tenute in un repository git, e i loro campi nell'API |
