---
layout: default
title: Compte
parent: El teu perfil
nav_order: 1
translated_from: f70bede1728efd0d7cc26efcef2d4ff341ef5ca6
---

# Compte
{: .no_toc }

Amb quin usuari has iniciat la sessió
{: .fs-6 .fw-300 }

---

La vista Compte mostra amb quin usuari has iniciat la sessió i què determina el teu accés. Des de la 7.12.0 té tres pestanyes, cadascuna una taula de només lectura com la seva llista a **Configuració > Accés**, que només et mostra a tu:

- **Usuari**: la teva fila de la llista d'usuaris, amb el nom d'usuari, l'origen (compte local, LDAP, Microsoft Entra ID o OpenID Connect), el correu i l'últim inici de sessió.
- **Grups**: els grups que arriben amb el teu inici de sessió, com `local/admins` o `ldap/Domain Admins`.
- **Rols**: els [rols](../repositories/roles.html) que coincideixen amb aquests grups i el teu usuari. Determinen quins formularis veus i quines opcions tens.

Cada pestanya té la seva pròpia adreça (`/profile/account/groups`, `/profile/account/roles`) i la seva pròpia cerca, columnes i exportació, com qualsevol llista. Abans de la 7.12.0 la vista era una targeta de files.
