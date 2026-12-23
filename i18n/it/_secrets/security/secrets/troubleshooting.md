---
layout: default
title: "Risoluzione dei problemi"
parent: "Chiavi di cifratura"
nav_order: 4
translated_from: 0884dd258a26616ebd85c82aa661328a3f40d89b
---

# Risoluzione dei problemi
{: .no_toc }

I messaggi all'avvio, e cosa fare
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Per gli amministratori: i messaggi sulla chiave sono nel log del server, in quello del worker quando `AF_ROLE` divide il server. La maggior parte inizia con `[SECURITY]`.

---

## I messaggi

Ognuno dice se è stato cambiato qualcosa:

| Messaggio | Cosa fare |
|---|---|
| `ENCRYPTION_SECRET is not set. Stored passwords are encrypted with the default key` | Solo un avviso. [Imposta una chiave](encryption-secret.html#setting-it): i segreti salvati vengono ricifrati con essa |
| `The stored secrets were encrypted with a key that is not ENCRYPTION_SECRET` | Il server non si avvia, e nulla è stato cambiato. Imposta `ENCRYPTION_SECRET_PREVIOUS` sulla vecchia chiave, o rimetti la vecchia chiave |
| `Could not re-encrypt the stored secrets with ENCRYPTION_SECRET, nothing was changed` | Il resto del messaggio dice perché. I segreti hanno ancora la vecchia chiave |
| `Re-encrypted 14 stored secrets from the default key with ENCRYPTION_SECRET` | Nulla: ha funzionato |

---

## La chiave non è stata cambiata, ma il server rifiuta di avviarsi

Il valore che arriva al server non è allora quello che pensi:

| Cosa verificare | Perché |
|---|---|
| Virgolette o apici attorno al valore | `docker run --env-file` li rende parte della chiave |
| Un `$` nel valore | Docker Compose lo sostituisce: metti il valore tra apici singoli |
| Un a capo alla fine | Un `Secret` creato con `echo` ne contiene uno: usa `printf '%s'` |
| Un altro file o `Secret` | Il nuovo container ne legge uno diverso da prima |

Maggiori dettagli in [Segreti dall'ambiente](../../secrets-from-the-environment/troubleshooting.html).

---

## Ogni accesso a un altro sistema fallisce

LDAP, i runner e i repository rifiutano tutti insieme la loro password quando un nodo legge i segreti con un'altra chiave:

- **Su un solo nodo**: non ha lo stesso `ENCRYPTION_SECRET` degli altri.
- **Dopo un ripristino**: il backup è stato fatto con un'altra chiave, vedi [Ripristinarlo](backups-and-loss.html#restoring-it).
- **`Invalid key length` nel log**: la chiave contiene una lettera accentata, vedi [Crearne uno buono](encryption-secret.html#making-a-good-one).
