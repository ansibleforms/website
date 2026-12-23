---
layout: default
title: "Risoluzione dei problemi"
parent: "Sessioni e token"
nav_order: 5
translated_from: b3ff6e7c36acadb3a2a20dbcb1d5de4a71d68f89
---

# Risoluzione dei problemi
{: .no_toc }

Utenti disconnessi troppo presto, e script che ricevono un 401
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Per gli amministratori: parti da ciò che vede l'utente o lo script.

---

## Gli utenti vengono disconnessi troppo presto

| Quando succede | Perché | Cosa fare |
|---|---|---|
| Dopo ogni riavvio | `ACCESS_TOKEN_SECRET` non è impostato, quindi ogni avvio crea una nuova chiave | [Impostalo](signing-key.html#setting-it) |
| Dopo una notte o un fine settimana | Il browser è rimasto inattivo più a lungo della durata del refresh token | Aumenta [`ACCESS_TOKEN_REFRESH_EXPIRATION`](../customization/security.html#env_ACCESS_TOKEN_REFRESH_EXPIRATION) |
| Di tanto in tanto, con più nodi del controller | I nodi non hanno lo stesso `ACCESS_TOKEN_SECRET` | Assegna a tutti lo stesso |
| Subito dopo aver cambiato la password | Una nuova password termina ogni sessione, compresa questa | Niente: accedi con quella nuova |
| Entro secondi o minuti da ogni accesso | Una scadenza senza unità, letta come millisecondi | Scrivi `30m` o `24h`, non un numero da solo |

---

## Uno script riceve un 401

Il token non viene accettato. Verifica questi punti nell'ordine:

1. **È scaduto, o è stato terminato.** Allora non è più nella scheda **Token API** dell'utente: creane uno nuovo.
2. **L'utente ha cambiato la password, o è stato bloccato.** In entrambi i casi terminano tutti i suoi token API.
3. **`ACCESS_TOKEN_SECRET` è cambiato**, o non è impostato e l'app è stata riavviata. La scheda può elencare ancora il token.
4. **L'intestazione è sbagliata.** È `Authorization: Bearer <token>`, su una sola riga.

---

## La creazione di un token viene rifiutata

| Messaggio | Perché |
|---|---|
| `Your role does not allow API tokens` | Nessuno dei ruoli dell'utente concede `allowApiTokens`, o uno di essi la imposta a `false` |
| `Sign in again to make an API token: your last sign-in is too long ago` | Un utente SSO non ha confermato presso il provider negli ultimi 10 minuti. Uscire e rientrare non basta: usa **Nuovo token** nel profilo, che chiede di nuovo l'accesso al provider |
| `An API token cannot make another API token` | La richiesta è stata inviata con un token API, o con il token di un [provider JWT](../authentication/jwt.html), invece che con una sessione |

---

## La risposta è 429

Troppi accessi sono falliti, o troppe richieste di accesso sono arrivate da un solo indirizzo: l'account o l'indirizzo viene trattenuto per un po'. I limiti sono descritti in [Hardening](../security/hardening.html).
