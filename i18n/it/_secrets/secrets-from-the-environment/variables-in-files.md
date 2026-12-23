---
layout: default
title: "Variabili in un file"
parent: "Segreti dall'ambiente"
nav_order: 1
translated_from: 1e6724a21fa742f8e40a087fad8121d483bc0e70
---

# Variabili in un file
{: .no_toc }

Scrivere una variabile al posto di un segreto, nel config seed o in git
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Per gli amministratori: cosa fa `${VARIABLE}` in un file, e in cosa differiscono le regole del seed e di un repository.

---

## Scrivere una variabile

Una variabile si scrive come `${NAME}`, con lettere, cifre e `_` nel suo nome:

| Scrivi | Cosa succede |
|---|---|
| `password: ${LDAP_BIND_PASSWORD}` | Il valore della variabile è la password |
| `password: ${LDAP_BIND_PASSWORD:-changeme}` | Non è una variabile: non ci sono valori predefiniti |
| `password: $LDAP_BIND_PASSWORD` | Non è una variabile: servono le parentesi graffe |

Scegli nomi che dicano a cosa serve il segreto, e che non siano un'[impostazione del server](../customization/).

---

## Il seed e un repository

Il [config seed](../seed/) e i file di un [repository git](../repositories/config-as-code.html) leggono le variabili con regole leggermente diverse:

|  | Seed di configurazione | Repository git |
|---|---|---|
| Dove `${VARIABLE}` viene sostituita | In ogni valore di testo | Solo nei campi segreti, come `password`, `client_key` o `api_key`; altrove resta com'è scritta |
| Un segreto scritto in chiaro | Accettato, quindi fai attenzione a usare una variabile | Rifiutato, e nominato nell'output del pull |
| Una variabile non impostata | Il server rifiuta di avviarsi, e la nomina | La voce viene rifiutata, e nominata nell'output del pull |
| Le variabili proprie del server (`DB_*`, `ACCESS_TOKEN_*`, `ENCRYPTION_*`, `ADMIN_*`, `METRICS_TOKEN`, `RTE_JOIN_TOKEN` …) | Si possono leggere | Rifiutate, così un file in git non può mai leggerle |

Un repository è più severo perché può farvi il push più gente di quanta possa modificare il server.

---

## Cambiare il segreto nell'app

Quando una voce in git dà un segreto come variabile, l'app rifiuta un nuovo valore digitato nella pagina di quell'oggetto, perché il pull successivo lo annullerebbe. [Cambia la variabile](changing-a-secret.html), o la voce in git.

Un segreto omesso da una voce in git mantiene il valore digitato nell'app.
