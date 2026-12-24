---
layout: default
title: "Utenti e gruppi"
nav_order: 3
has_children: true
has_toc: false
permalink: /users-and-groups.html
translated_from: d1f1559f8c0326e162e5cef1a611e26fff2ed5ba
---

# Utenti e gruppi
{: .no_toc }

Gli utenti e i gruppi locali, quelli LDAP e single sign-on accanto a loro, e come bloccare un accesso
{: .fs-6 .fw-300 }

---

Per gli amministratori: gestisci chi può accedere in **Impostazioni > Accesso > Utenti** e **Gruppi**, con l'opzione di ruolo `showSettings`. Dalla 7.13.0 basta la sola [opzione](repositories/role-options.html) `showAccessSettings`, per gli account e i gruppi che non hanno più diritti dei tuoi.

L'admin integrato, l'ordine di accesso e la corrispondenza con i ruoli degli account locali sono in [Account locali](authentication/local.html).

---

## Le liste

Le liste **Utenti** e **Gruppi** mostrano gli utenti e i gruppi locali e, accanto a loro, quelli LDAP e single sign-on. Un utente o un gruppo di LDAP, Entra ID o OIDC compare nella lista una volta che ha effettuato l'accesso (o è stato visto in un accesso), o una volta che un ruolo lo indica. La colonna **Origine** dice da dove arriva ciascuno: Locale, LDAP, Microsoft Entra ID o OIDC. Dalla 7.3.0 la lista **Utenti** ha anche una colonna **Ultimo accesso**, che dice quando ogni utente ha effettuato l'ultimo accesso.

Una riga apre la pagina del suo utente o gruppo. **Aggiungi utente** e **Aggiungi gruppo** ne creano uno locale. Dalla 7.8.0 gli utenti e i gruppi locali si possono tenere anche in un repository git, vedi [Configurazione come codice](repositories/config-types.html#users-and-groups).

---

## In questa sezione

Ogni argomento ha una pagina dedicata:

| Pagina | Cosa tratta |
|---|---|
| [Utenti locali](users-and-groups/local-user.html) | Aggiungere un utente, la sua pagina, e i suoi gruppi |
| [Gruppi locali](users-and-groups/local-group.html) | Aggiungere un gruppo, i suoi utenti e i suoi ruoli |
| [Utenti e gruppi esterni](users-and-groups/external.html) | Gli utenti e i gruppi di LDAP, Entra ID e OIDC |
| [Bloccare un accesso](users-and-groups/blocking-a-sign-in.html) | Tenere fuori un utente senza eliminare nulla |
| [Account che concedono l'admin](users-and-groups/admin-accounts.html) | Gli utenti e i gruppi che solo un admin può modificare |
