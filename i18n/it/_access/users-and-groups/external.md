---
layout: default
title: "Utenti e gruppi esterni"
parent: "Utenti e gruppi"
nav_order: 3
redirect_from:
  - /users-and-groups/directory.html
translated_from: 60a8fa25ce9bcd6dd565b11663a122b876bd518b
---

# Utenti e gruppi esterni
{: .no_toc }

Gli utenti e i gruppi di LDAP, Entra ID e OIDC
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Per gli amministratori: gli utenti e i gruppi esterni arrivano da LDAP, Entra ID o OIDC. Questa pagina dice cosa ne conserva l'app.

---

## La pagina di un utente esterno

Un utente LDAP, Entra ID o OIDC ha la sua pagina in `/settings/users/<source>/<name>`, con `ldap`, `azuread` o `oidc` come origine, come `/settings/users/ldap/jdoe`. Mostra ciò che è stato registrato all'ultimo accesso dell'utente, in sola lettura, perché è la directory o l'identity provider a stabilire chi è l'utente e quali sono i suoi gruppi. Qui si possono modificare solo l'interruttore **Consenti accesso** e i ruoli.

Le sue schede sono quelle di un utente locale. **Dettagli** ha l'interruttore **Consenti accesso**, il nome utente, l'origine, il nome, l'email, quando l'utente è stato visto per la prima volta e il suo ultimo accesso. L'interruttore viene scritto da **Salva**. **Gruppi** elenca i gruppi dell'ultimo accesso. **Ruoli** elenca i ruoli dell'utente, con **Aggiungi ruolo** e **Rimuovi dal ruolo** per quelli che indicano l'utente stesso. **Token API** elenca i token API dell'utente, e **Revoca** ne termina uno subito.

---

## Terminare le sessioni e dimenticare un utente

In alto a destra, **Termina sessioni** disconnette subito l'utente ovunque. **Dimentica** rimuove il record, che torna al suo accesso successivo; i suoi job, job salvati e pianificazioni restano. Un utente bloccato non si può dimenticare, perché lo farebbe rientrare: il server risponde `409`, quindi consentine prima l'accesso. Un utente elencato solo perché un ruolo lo indica non ha ancora un record, quindi non c'è nulla da dimenticare.

I gruppi di questo record sono anche i gruppi con cui lavora la sessione dell'utente, letti in tempo reale. Dimenticare un utente che ha effettuato l'accesso lo lascia senza gruppi, e senza i ruoli che quei gruppi concedono, finché non accede di nuovo.

---

## La pagina di un gruppo esterno

Un gruppo esterno ha la sua pagina in `/settings/groups/<source>/<name>`, con le schede **Dettagli**, **Utenti** (gli utenti visti nel gruppo al loro ultimo accesso), **Ruoli** e **Moduli**. È in sola lettura tranne che per i suoi ruoli: **Aggiungi ruolo** e **Rimuovi dal ruolo** nella scheda **Ruoli** cambiano quali ruoli indicano il gruppo.
