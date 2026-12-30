---
layout: default
title: "Registro di audit"
nav_order: 9
translated_from: bdb04ff06dd60805a4f67120f2e20acd570a69e1
---

# Registro di audit
{: .no_toc }

Chi ha cambiato cosa, e se era consentito
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Registro di audit

La pagina **Registro di audit** (in **Osservabilità > Log**) registra chi ha cambiato cosa, una domanda a cui i file di log non rispondono bene. Registra:

* ogni modifica fatta tramite l'API (`POST`, `PUT`, `PATCH`, `DELETE`), compresi i tentativi rifiutati con 401 o 403
* gli accessi, con il nome utente che è stato provato
* gli eventi dell'applicazione stessa, come i backup notturni, i backup rimossi, i job eliminati e le applicazioni del config seed

Ogni voce ha la sua ora, l'attore (un utente, o l'applicazione stessa per le sue attività), l'indirizzo IP del client, l'azione, il suo obiettivo e il suo esito: `success`, `failure` o `denied`. La freccia di una riga mostra il suo obiettivo e i suoi dettagli così come sono salvati. Le voci non si possono modificare o eliminare dalla pagina. Possono aprirla gli utenti con l'opzione di ruolo `showSettings` o `showAuditLog`.

L'indirizzo IP è quello che vede AnsibleForms, cioè quello del proxy quando gira dietro un proxy. Imposta [`TRUST_PROXY`](../customization/server.html#env_TRUST_PROXY) con il numero o gli indirizzi dei tuoi proxy, e AnsibleForms registra invece l'indirizzo del client che il proxy riporta in `X-Forwarded-For`; vedi [Reverse proxy](../production/reverse-proxy.html).

---

## Leggerlo

Dalla 7.14.0 la pagina mostra le voci del [periodo](./#the-period) scelto accanto al titolo, oggi all'apertura. Le sue schede confrontano il periodo con quello precedente:

| Scheda | Cosa mostra |
|---|---|
| **Voci** | Le voci del periodo |
| **Utenti** | Da quanti utenti diversi provengono |
| **Fallito** | Le azioni fallite |
| **Negato** | Le azioni rifiutate |

Il grafico mostra le voci per esito, e un clic su un giorno mostra solo quel giorno. I giorni e gli orari sono nel fuso orario delle tue [preferenze](../profile/preferences.html).

La ricerca trova le voci che hanno ciascuna delle sue parole in una delle colonne. Un clic sull'intestazione di una colonna ordina per essa, o filtra: **Ora** su un primo e un ultimo giorno, che allora sostituiscono il periodo, e **Utente**, **Azione** ed **Esito** su un valore.

**Colonne** nasconde le colonne, ed **Esporta CSV** salva ogni voce che la ricerca e i filtri mantengono, non solo la pagina mostrata. Fino alla 7.13 i filtri erano sopra la tabella, con un anno, un mese e un giorno al posto del periodo, e il pulsante si chiamava **Scarica**.

Uno script ottiene lo stesso file da `/api/v2/audit/download`, e i conteggi delle schede e del grafico, dalla 7.14.0, da `/api/v2/audit/summary`.

---

## Conservarlo fuori dall'istanza

Per tenere il registro di audit fuori dall'istanza, per un SIEM, aggiungi un server syslog che riceve le voci di audit (vedi [Syslog](../production/logs.html#syslog)). Ogni voce viene inviata quando avviene, come una riga `audit {...}` con la voce in JSON, qualunque sia il livello del server. La copia syslog non viene rimossa dalla [conservazione](../production/logs.html#retention), né sostituita da un ripristino del database.
