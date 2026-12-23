---
layout: default
title: "Bloccare un accesso"
parent: "Utenti e gruppi"
nav_order: 4
translated_from: e25457cd15d05260cbf0901d45d8d4ce88073fe8
---

# Bloccare un accesso
{: .no_toc }

Tenere fuori un utente senza eliminare nulla
{: .fs-6 .fw-300 }

---

Per gli amministratori: terminare le sessioni di un utente e rifiutarne l'accesso successivo.

L'interruttore **Consenti accesso** nella pagina di un utente blocca l'utente, locale o di una directory, senza eliminare nulla.

Se lo disattivi e salvi con **Salva**, dopo una conferma, le sessioni e i token API dell'utente terminano subito e ogni accesso viene rifiutato finché non lo riattivi. La lista degli utenti ha **Blocca accesso** e **Consenti accesso** nel menu di ogni riga per fare lo stesso, senza un salvataggio. Un token di un provider di [Autenticazione JWT](../authentication/jwt.html) viene rifiutato entro 30 secondi.

Non puoi bloccare l'utente `admin`, né il tuo stesso accesso.
