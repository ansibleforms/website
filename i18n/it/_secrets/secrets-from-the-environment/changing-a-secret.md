---
layout: default
title: "Cambiare un segreto"
parent: "Segreti dall'ambiente"
nav_order: 5
translated_from: 83313cb8242195321bb331afd8828acfeff08aa4
---

# Cambiare un segreto
{: .no_toc }

Dare al server un nuovo valore, e farglielo usare
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Per gli amministratori: il server legge il suo ambiente solo all'avvio, quindi un nuovo valore richiede un riavvio.

---

## I passi

Un repository git richiede anche un pull dopo il riavvio:

1. Cambia il valore dove è conservato: il gestore di segreti, il `Secret` o il file.
2. [Riavvia il server](#restarting-the-server).
3. Il config seed viene applicato all'avvio. Per un repository git, usa **Pull** sul repository, o attendi il suo prossimo pull.

---

## Riavviare il server

Come riavviare dipende da dove gira il server:

| Dove | Comando |
|---|---|
| Kubernetes | `kubectl rollout restart deployment/<name>` |
| Docker Compose | `docker compose up -d` |
| Docker o Podman | Rimuovi il container ed eseguilo di nuovo: un semplice riavvio mantiene le vecchie variabili |
| Installazione nativa | `sudo systemctl restart ansibleforms` |

Un `Secret` che cambia non riavvia i pod che lo leggono come variabili, chiunque lo abbia cambiato. Con più nodi dell'app, riavviali tutti.
