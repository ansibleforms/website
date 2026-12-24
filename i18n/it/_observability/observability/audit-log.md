---
layout: default
title: "Registro di audit"
nav_order: 6
translated_from: b00f507feacd3aa363df714ea9be54676df1aa29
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

Ogni voce ha la sua ora, l'attore (un utente, o l'applicazione stessa per le sue attività), l'indirizzo IP del client, l'azione, il suo obiettivo e il suo esito: `success`, `failure` o `denied`. La pagina filtra per attore, azione, esito e, dalla 7.7.0, per anno, mese o giorno, e **Scarica** salva le voci in un file CSV. Possono aprirla gli utenti con l'opzione di ruolo `showSettings` o `showAuditLog`.

L'indirizzo IP è quello che vede AnsibleForms, cioè quello del proxy quando gira dietro un proxy. Imposta [`TRUST_PROXY`](../customization/server.html#env_TRUST_PROXY) con il numero o gli indirizzi dei tuoi proxy, e AnsibleForms registra invece l'indirizzo del client che il proxy riporta in `X-Forwarded-For`; vedi [Reverse proxy](../production/reverse-proxy.html).

---

## Conservarlo fuori dall'istanza

Per tenere il registro di audit fuori dall'istanza, per un SIEM, aggiungi un server syslog che riceve le voci di audit (vedi [Syslog](../production/logs.html#syslog)). Ogni voce viene inviata quando avviene, come una riga `audit {...}` con la voce in JSON, qualunque sia il livello del server. La copia syslog non viene rimossa dalla [conservazione](../production/logs.html#retention), né sostituita da un ripristino del database.
