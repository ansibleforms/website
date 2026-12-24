---
layout: default
title: "Il segreto di cifratura"
parent: "Chiavi di cifratura"
nav_order: 1
translated_from: 7b50556f4e7e5fe2339245933369396d4add8247
---

# Il segreto di cifratura
{: .no_toc }

Cosa cifra, come crearne uno buono, e quali server ne hanno bisogno
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Per gli amministratori: [`ENCRYPTION_SECRET`](../../customization/security.html#env_ENCRYPTION_SECRET) è la chiave di ogni segreto salvato nel database.

---

## Cosa cifra

Ogni segreto salvato è cifrato con AES-256, con un proprio valore iniziale casuale, così due password uguali non si somigliano nel database:

| Segreto salvato | Dove lo inserisci |
|---|---|
| Password, token, chiavi client e passphrase delle chiavi | [Credenziali](../../credentials.html) |
| Indirizzi dei webhook di Slack e Teams | [Canali di notifica](../../notification-channels.html) |
| La chiave API del modello, quando è stata data senza una credenziale | L'[assistente chat](../../chat/) nel config seed o in un repository; l'app chiede una credenziale |
| I fact e le variabili di un playbook in pausa, finché il suo job non termina | In nessun posto: li conservano i [checkpoint](../../jobs/pausing.html) |
| I campi password di un job avviato, dalla 7.13.0 | Il modulo |

I campi password dei job non vengono cifrati di nuovo quando [la chiave cambia](changing.html). Il rilancio di un job creato con la vecchia chiave viene allora rifiutato, a meno che [`ENCRYPTION_SECRET_PREVIOUS`](../../customization/security.html#env_ENCRYPTION_SECRET_PREVIOUS) non contenga ancora quella chiave: avvia di nuovo il modulo e inserisci la password.

Questi non ne dipendono:

- **Le password degli utenti locali** sono conservate come hash unidirezionale, quindi nessuno può rileggerle, con o senza la chiave.
- **Le sessioni e i token API** sono firmati con [`ACCESS_TOKEN_SECRET`](../../sessions-and-tokens/signing-key.html).
- **I segreti in un [archivio di segreti](../../secret-stores/)** restano lì; nel database c'è solo l'accesso dell'archivio stesso.

---

## Crearne uno buono

Questo comando crea 32 caratteri casuali, il massimo che la chiave può contenere:

```bash
openssl rand -base64 24
```

| Regola | Perché |
|---|---|
| 32 caratteri | Contano solo i primi 32. Uno più corto viene completato con un testo pubblico nel codice sorgente, quindi è più debole di quanto sembri |
| Lettere semplici, cifre e segni, senza accenti | Con una lettera accentata non si può cifrare nulla |
| Diverso da `ACCESS_TOKEN_SECRET` | Uno che trapela non rivela l'altro |

---

## Impostarla

Impostalo nell'ambiente del server, prima di salvare la prima credenziale:

| Dove gira il server | Dove impostarlo |
|---|---|
| Kubernetes | I valori del chart, un `Secret` generato o uno tuo: vedi [Kubernetes](../../installation/kubernetes.html#3-set-the-credentials) |
| Docker e Podman | Il file d'ambiente dell'app: vedi [Docker](../../installation/docker.html) |
| Installazione nativa | `app.env`: vedi [Nativa](../../installation/native.html) |

Le pagine delle impostazioni rifiutano di modificarlo, e l'API non lo restituisce mai.

---

## Quali server ne hanno bisogno

Ogni server che legge il database ha bisogno dello stesso valore:

| Server | Ne ha bisogno |
|---|---|
| Ogni nodo del controller e il worker | Sì, lo stesso su tutti: vedi [Scalabilità](../../production/scaling.html) |
| Un runner in una modalità socket, `outbound` o `inbound` | No |
| Un [runner Node](../../rte/run.html) nella modalità database deprecata che si registra da solo | Sì, vedi [Modalità](../../rte/modes.html) |

Non darlo a nient'altro: con la chiave e una copia del database, chiunque può leggere ogni segreto salvato.
