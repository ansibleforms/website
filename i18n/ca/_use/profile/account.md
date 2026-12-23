---
layout: default
title: "Compte i contrasenya"
parent: "El teu perfil"
nav_order: 1
redirect_from:
  - /profile/password.html
translated_from: ab3c7e87b08637f36762e4741aa481ed45ae19be
---

# Compte i contrasenya
{: .no_toc }

Amb quin usuari has iniciat la sessió, i com canviar la contrasenya d'un compte local
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Per a tots els usuaris: les vistes **Compte** i **Contrasenya** del teu [perfil](./).

---

## Compte

La vista Compte mostra amb quin usuari has iniciat la sessió i què determina el teu accés. Des de la 7.12.0 té tres pestanyes, cadascuna una taula com la seva llista a **Configuració > Accés**, que només et mostra a tu:

- **Usuari**: la teva fila de la llista d'usuaris, amb el teu nom d'usuari, el seu origen (un compte local, LDAP, Microsoft Entra ID o OpenID Connect), el correu i l'últim inici de sessió. Un clic a la fila obre la teva pròpia pàgina, on canvies la teva descripció i, per a un compte local, l'adreça de correu on AnsibleForms t'envia els correus. El correu d'un compte LDAP, Entra ID o OpenID Connect ve del seu directori a cada inici de sessió.
- **Grups**: els grups que arriben amb el teu inici de sessió, com `local/admins` o `ldap/Domain Admins`.
- **Rols**: els [rols](../repositories/roles.html) que coincideixen amb aquests grups i el teu usuari. Determinen quins formularis veus i quines opcions tens.

Cada pestanya té la seva pròpia adreça (`/profile/account/groups`, `/profile/account/roles`) i la seva pròpia cerca, columnes i exportació, com qualsevol llista. Abans de la 7.12.0 la vista era una targeta de files.

---

## Contrasenya

Introdueix la teva contrasenya actual i la nova dues vegades, i després fes clic a **Canvia la contrasenya**. Això acaba totes les teves sessions, així que tornes a iniciar sessió amb la contrasenya nova.

Els comptes d'LDAP, Entra ID i OpenID Connect canvien la contrasenya amb el seu proveïdor.
