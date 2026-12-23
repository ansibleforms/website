---
layout: default
title: "Sessioni e token"
nav_order: 5
has_children: true
has_toc: false
translated_from: e815e95741f4052e70cdafa49cff7993263e0863
---

# Sessioni e token
{: .no_toc }

Quanto durano un accesso e un token API, e cosa li termina prima
{: .fs-6 .fw-300 }

---

Per gli amministratori: stabilisci per quanto tempo gli utenti restano connessi, e scopri come terminare subito una sessione o un token.

---

## Cosa dà accesso

Tutto ciò che chiama AnsibleForms presenta un token, e ne esistono tre tipi:

| Token | Chi lo usa | Quanto dura |
|---|---|---|
| Una **sessione** | Un browser, dopo un accesso | Finché viene usata; `24h` senza uso per impostazione predefinita, vedi [Sessioni del browser](sessions-and-tokens/sessions.html) |
| Un **token API** | Uno script, una pipeline o un agente IA, a nome dell'utente che lo ha creato | I giorni scelti alla creazione, al massimo `90` per impostazione predefinita, oppure per sempre, vedi [Token API](sessions-and-tokens/api-tokens.html) |
| Un **token del tuo identity provider** | Un'integrazione che ha già il token del suo utente, dalla 7.10.0 | Quanto stabilisce il provider, vedi [Autenticazione JWT](authentication/jwt.html) |

AnsibleForms firma i primi due con un'unica chiave, e tiene una lista di quelli che ha terminato, condivisa da tutti i nodi dell'app. Così una sessione o un token API si può sempre terminare prima della scadenza.

---

## In questa sezione

Ogni argomento ha una pagina dedicata:

| Pagina | Cosa tratta |
|---|---|
| [Sessioni del browser](sessions-and-tokens/sessions.html) | Come resta attiva una sessione, quanto dura, e quando le arriva un nuovo ruolo |
| [Token API](sessions-and-tokens/api-tokens.html) | Chi può crearne uno, quanto dura, e di chi ha i ruoli |
| [Terminarli prima](sessions-and-tokens/ending.html) | Disconnettere un utente, revocare un token, o terminare tutte le sessioni insieme |
| [La chiave di firma](sessions-and-tokens/signing-key.html) | La chiave dietro ogni token, su uno o più nodi |
| [Risoluzione dei problemi](sessions-and-tokens/troubleshooting.html) | Utenti disconnessi troppo presto, e script che ricevono un 401 |
