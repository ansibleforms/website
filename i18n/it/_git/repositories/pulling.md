---
layout: default
title: "Fare il pull delle modifiche"
parent: "Repository Git"
nav_order: 3
translated_from: 469902fad0e3bc2ac8813228079223ea338db544
---

# Fare il pull delle modifiche
{: .no_toc }

Pull pianificati, manuali e via API, e modifiche locali
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Fare il pull delle modifiche

Il pull di un repository avviene secondo la sua pianificazione, all'avvio, dalla pagina, o tramite l'API; non esiste un endpoint per i webhook. Dalla 7.9.0 un repository disattivato non viene aggiornato da nessuno di questi (vedi [Disattivare un repository](adding.html#turning-a-repository-off)).

| Attivazione | Come |
|---|---|
| Pianificazione | **Attiva il pull pianificato** e una **Pianificazione del pull**, per esempio `0 * * * *` per ogni ora |
| Avvio | **Pull all'avvio dell'app** clona il repository, o ne fa il pull se è già clonato |
| Pagina delle impostazioni | **Pull** nel menu della riga, o **Pull di tutti** sopra l'elenco (accanto, dalla 7.7.0, **Push di tutti** fa il push di ogni repository con modifiche non ancora inviate) |
| Designer | **Carica (repository)**, il pulsante Ricarica di Moduli, Categorie e Costanti, che fa il pull dei repository dei moduli e ricarica il designer; anche prendere il blocco del designer fa prima il pull di ogni repository di moduli |
| API | `POST /api/v2/repository/<name>/pull` (`showSettings` o `showConnectionsSettings`) oppure `POST /api/v2/forms-repos/pull/<name>` (vedi sotto) |

Dalla 7.11.0 un repository il cui ultimo pull non è riuscito conta nella [campanella](../notifications/in-the-app.html#the-bell) dell'intestazione finché un pull non riesce.

### Pull da una pipeline o da un webhook

AnsibleForms non ha un ricevitore di webhook dedicato, ma un job di CI o un webhook del server git può chiamare l'endpoint di pull.

```bash
curl -X POST -H "Authorization: Bearer $TOKEN" https://af.example.com/api/v2/repository/forms/pull
```

Crea il token come descritto in [Token API](../profile/api-token.html), per un utente il cui ruolo ha `showSettings` o `showConnectionsSettings`. `/api/v2/forms-repos/pull/<name>` richiede invece `showDesigner` e `allowFormDesign`, con il designer attivo ([`SHOW_DESIGNER`](../customization/features.html#env_SHOW_DESIGNER)). `GET /api/v2/repository/<name>` restituisce `head`, `pull_status` e `pull_output`, così una pipeline può verificare quale commit esegue l'istanza dopo un pull.

### Modifiche locali

Un pull non sovrascrive mai il lavoro non ancora inviato: ogni pull controlla prima la copia di lavoro, alla ricerca di modifiche senza commit e di commit non inviati.

| Pull | Con modifiche non ancora inviate |
|---|---|
| Secondo la sua pianificazione | Saltato, anche mentre qualcuno tiene il blocco del designer |
| **Pull di tutti** | Saltato, con il repository indicato in un messaggio; degli altri viene fatto il pull |
| **Pull**, o l'API | Rifiutato (`409` nell'API), con il messaggio qui sotto |

```
Repository '<name>' has changes not pushed yet: push them first (Push), or reset the repository to discard them
```

Invia le modifiche con push, oppure scartale con **Reimposta** nel menu della riga, che elimina la copia di lavoro e la clona di nuovo.
