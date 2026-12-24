---
layout: default
title: "I ruoli admin e default"
parent: "Ruoli"
nav_order: 2
translated_from: c9733aa5cdd64305272f60730d82841c6891ce53
---

# I ruoli admin e default
{: .no_toc }

I due ruoli che ci sono sempre
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Per gli admin: chi ha tutto, e cosa ricevono tutti.

Ogni insieme di ruoli ha un ruolo `admin` e un ruolo `default`, e la pagina dei ruoli li mostra entrambi come **Obbligatorio**: un salvataggio senza uno dei due viene rifiutato.

---

## Il ruolo admin

I membri di `admin` sono amministratori: ogni modulo, il designer, le impostazioni e gli utenti. Un ruolo con un altro nome rende amministratori anche i suoi membri con l'[opzione `admin`](../role-options.html), così un team mantiene la propria nomenclatura (`platformAdmins`, `infra_admins`). Quando i ruoli non si possono leggere affatto, i membri di `local/admins` ricevono comunque il ruolo `admin`, così possono accedere e correggerli.

---

## Il ruolo default

Ogni utente che ha effettuato l'accesso ha il ruolo `default`, quindi un modulo con `roles: [default]` è aperto a chiunque possa accedere. Non esiste un accesso anonimo: nessuno riceve questo ruolo senza accedere. Non indica gruppi né utenti, perché si applica già a tutti, né può impostare l'opzione `admin` o limitare le credenziali, gli archivi di segreti o i runner. Le sue `options` sono i valori predefiniti di tutti, come descritto in [Opzioni dei ruoli](../role-options.html).

---

## Il suo vecchio nome, public

`default` si chiamava `public` prima della 7.0.0, e il vecchio nome continua a funzionare:

- **In un modulo**, `roles: [public]` corrisponde ancora a ogni utente, quindi i moduli nei tuoi repository non vanno modificati.
- **Nella configurazione di base**, un ruolo chiamato `public` viene rinominato `default` quando viene caricato, dopo un backup.
- **In un file dei ruoli**, uno nella cartella locale viene rinominato nel file. Uno in un repository viene servito come `default`, con un avviso nel log, finché non lo rinomini in git.
- **In un template ytt**, il ruolo viene rinominato solo in ciò che produce, con un avviso; la 8.0 lì rifiuta `public`.

Un insieme di ruoli con sia un ruolo `default` sia un ruolo `public` viene rifiutato, perché sono lo stesso ruolo.
