---
layout: default
title: "Account che concedono l'admin"
parent: "Utenti e gruppi"
nav_order: 5
translated_from: 112c99301725f30e1c9ae69c22dbe81fb4a3b0e9
---

# Account che concedono l'admin
{: .no_toc }

Gli utenti e i gruppi che solo un admin può modificare
{: .fs-6 .fw-300 }

---

Per gli amministratori che danno `showSettings` o, dalla 7.13.0, `showAccessSettings` a utenti senza il ruolo admin.

Il [ruolo admin](../repositories/roles/admin-and-default.html#the-admin-role) indica gruppi e utenti locali, quindi solo un admin può modificare gli account e i gruppi che indica. Dalla 7.6.0 lo stesso vale per ogni altro ruolo con l'[opzione `admin`](../repositories/role-options.html): qui sotto, il ruolo admin li rappresenta tutti. Un utente con `showSettings` ma senza il ruolo admin non può modificare, bloccare, cambiare di gruppo o eliminare un account locale indicato dal ruolo admin (direttamente o tramite uno dei suoi gruppi), né impostarne la password o revocarne i token API. Né può creare, rinominare o eliminare un gruppo indicato dal ruolo admin, o metterci un utente. Lo stesso vale per un utente LDAP o SSO che corrisponde al ruolo admin: bloccarlo, terminarne le sessioni, dimenticarlo e revocarne i token API spetta a un admin. Il server risponde a una richiesta del genere con `403`.

Un utente con `showAccessSettings` ma non `showSettings` è limitato ancora di più: può modificare solo gli account e i gruppi che non hanno più diritti dei suoi, che siano di un admin o no.
