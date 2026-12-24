---
layout: default
title: "Impostazioni"
parent: "Builder AnsibleForms"
nav_order: 5
translated_from: 48742da6fd1ff62030af7363fa4c8a296e0b99aa
---

# Impostazioni
{: .no_toc }

Le variabili d'ambiente del builder, e le build in parallelo
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Per gli amministratori: cosa legge un builder quando si avvia, e quante build esegue insieme.

---

## Impostazioni

Ogni impostazione è una variabile d'ambiente del container del builder; solo `CONTROLLER_URL` e `RTE_TOKEN` sono obbligatorie.

| Variabile | Cosa imposta |
|---|---|
| `CONTROLLER_URL` | L'indirizzo del controller, come lo aprono le persone |
| `RTE_NAME` | Il suo nome in **Builder** (predefinito `builder-<hostname>-<port>`) |
| `RTE_TOKEN` | Il token della sua credenziale, almeno 16 caratteri |
| `RTE_JOIN_TOKEN` | Solo per un builder non aggiunto prima in **Builder**: un token di adesione che lo approva la prima volta |
| `CONTROLLER_TLS_VERIFY` | `0` accetta il certificato autofirmato del controller, solo in una rete fidata |
| `NODE_EXTRA_CA_CERTS` | Un file PEM con la CA che ha firmato il certificato del controller, per una CA privata |
| `BUILDKIT_HOST` | Un altro BuildKit con cui costruire; vuoto, il suo BuildKit rootless |
| `BUILDKIT_SNAPSHOTTER` | Solo con Podman rootless: lo snapshotter del suo buildkitd (`overlayfs`), `native` o `fuse-overlayfs` |
| `BUILDER_WORK_PATH` | Il suo spool, i file delle sue build e la cache di BuildKit (`/home/node/work`) |
| `BUILDER_MAX_JOBS` | Quante build esegue insieme (1), finché **Build simultanee max** della sua pagina resta invariato |
| `HTTPS_PROXY`, `NO_PROXY` | Il proxy attraverso cui chiama il controller. I passi di una build (`apt-get`, `pip`, `ansible-galaxy`) non lo ricevono: hanno bisogno di una propria via verso l'esterno |
| `PORT` | I suoi `/live` e `/ready` (8000) |
| `LISTEN_HOST` | L'indirizzo su cui ascoltano `/live` e `/ready` (tutti, `0.0.0.0`) |
| `LOG_LEVEL` | `debug`, `info`, `notice` (predefinito), `warning` o `error` |

---

## Build in parallelo

Per impostazione predefinita un builder esegue una build alla volta; le altre attendono un posto libero come job in esecuzione, e falliscono dopo `RTE_QUEUE_MINUTES` (60 per impostazione predefinita). Per costruire in parallelo, aggiungi builder, o alza **Build simultanee max** nella scheda **Impostazioni** del builder (Connessioni > Builder > il builder), su un host con CPU, memoria e disco sufficienti: ogni build scarica le sue immagini di base e installa le sue collection e i suoi pacchetti, e l'altra architettura gira sotto QEMU, molto più lenta. Il campo mostra 1, o il `BUILDER_MAX_JOBS` proprio del builder quando ne imposta uno; un numero salvato lì prevale su `BUILDER_MAX_JOBS` e raggiunge subito il builder, senza riavvio.

---

## La pagina del builder

Un builder di **Impostazioni > Connessioni > Builder** si apre in una pagina propria, con **Testa connessione**, **Elimina** e **Salva** in alto:

| Scheda | Cosa contiene |
|---|---|
| Dettagli | Il suo nome, la sua descrizione, la sua connessione e la sua versione, poi **Abilitato**: se è disattivato, non riceve nessuna build, ma resta connesso |
| Impostazioni | **Build simultanee max** |
| Credenziali | La credenziale AnsibleForms con il cui token accede |
| Build | Le build che ha eseguito, ognuna con la sua immagine, il riferimento con cui è stata inviata e il suo stato; una riga apre il job della build |

Una build va al builder online con meno build in esecuzione, e viene rifiutata quando nessuno è online.
