---
layout: default
title: "Password"
parent: "Validazione all'avvio"
nav_order: 5
translated_from: 4cd3ef37c226aa4027fc81021ea1dce3bd9be947
---

# Password
{: .no_toc }

Come vengono validati, salvati e tenuti fuori dalle API i campi password
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Un campo password viene validato come qualsiasi altro campo. Il suo valore, però, resta sul server e non viene mai restituito a un client.

---

## Dove viene conservata una password

Il server salva la password con il job, nelle sue extravars:

* Un'**approvazione** può così proseguire il job con la password inserita dall'utente.
* Un **rilancio così com'era stato eseguito** può riutilizzarla, quando la validazione all'avvio non è `enforce`.

Dalla 7.13.0 la password viene salvata cifrata, con [`ENCRYPTION_SECRET`](../security/secrets/encryption-secret.html), e decifrata solo quando il job va al suo runner. Un job salvato prima conserva la sua password com'era. Quando una password non si può più decifrare, perché il segreto è cambiato, il rilancio del job così com'era stato eseguito viene rifiutato: avvia di nuovo il modulo e inseriscila.

La password salvata viene usata solo sul server.

---

## Cosa restituiscono le API

Nessuna API restituisce mai una password:

* Un job letto tramite la REST API o il `get_job` del server MCP maschera ogni campo `password` del suo modulo, anche dentro le righe delle liste e i sottomoduli YAML.
* `MASK_EXTRAVARS_REGEX` (predefinito `password|secret|token`) maschera anche ogni extravar il cui nome corrisponde, per i segreti che non sono campi password.
* Dalla 7.13.0 il titolo o il messaggio di un'approvazione che nomina un campo password, `$(field)`, ne mostra la maschera nella richiesta di approvazione.

---

## Cosa riceve un rilancio

Per precompilare un rilancio, il browser riceve i dati grezzi del modulo del job. Quei dati non contengono mai una password, nemmeno dentro le righe delle liste o i sottomoduli YAML, quindi l'utente inserisce di nuovo la password.

Un campo password nascosto dalle dipendenze del modulo non serve, e non va inserito di nuovo.
