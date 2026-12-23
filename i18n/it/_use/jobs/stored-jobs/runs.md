---
layout: default
title: "Ultimo uso ed esecuzioni"
parent: "Job salvati"
nav_order: 3
translated_from: 6fb75afa213169f189dbf21109b9ff674ce335e5
---

# Ultimo uso ed esecuzioni
{: .no_toc }

Quando un job salvato è stato usato l'ultima volta, e i job avviati da esso
{: .fs-6 .fw-300 }

---

Per chi tiene in ordine l'elenco: quali job salvati sono ancora in uso.

Dalla 7.7.0 un job salvato registra il suo ultimo uso e i job avviati da esso, così puoi capire quali sono ancora in uso.

Questi avvii contano come un uso di un job salvato:

| Avvio | Quando conta |
|---|---|
| Il modulo aperto da esso (**Apri nel modulo**), o compilato con **Carica da archivio** | Quando il job viene avviato |
| **Esegui più tardi** da quel modulo | Quando parte l'esecuzione pianificata, non quando viene pianificata |
| Un **rilancio** di un job avviato da esso | Quando parte il rilancio, con gli stessi valori o con valori modificati |
| `launch_job` o `plan_job` di MCP con esso | Come sopra |

Le esecuzioni di una pianificazione non contano mai, nemmeno di una creata da un job salvato: una pianificazione tiene una propria copia dei valori. Un avvio conta solo se l'utente può vedere il job salvato; uno eliminato o nascosto nel frattempo viene saltato e il job viene eseguito comunque.

La pagina del job indica il job salvato da cui è stato avviato, con un link, quando puoi vederlo. La scheda **Esecuzioni** della pagina del job salvato elenca i job avviati da esso che puoi vedere, con stato, inizio, fine e durata.
