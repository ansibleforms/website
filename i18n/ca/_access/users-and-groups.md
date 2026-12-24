---
layout: default
title: "Usuaris i grups"
nav_order: 3
has_children: true
has_toc: false
permalink: /users-and-groups.html
translated_from: c15f20cd26a116941913f8a9f532b25fb25d9503
---

# Usuaris i grups
{: .no_toc }

Els usuaris i grups locals, al costat dels de LDAP i d'inici de sessió únic, i com bloquejar un inici de sessió
{: .fs-6 .fw-300 }

---

Per a administradors: gestiona qui pot iniciar sessió a **Configuració > Accés > Usuaris** i **Grups**, amb l'opció de rol `showSettings`. Des de la 7.13.0 n'hi ha prou amb l'[opció](repositories/role-options.html) `showAccessSettings`, per als comptes i els grups que no tenen més drets que els teus.

L'admin integrat, l'ordre d'inici de sessió i l'assignació de rols dels comptes locals són a [Comptes locals](authentication/local.html).

---

## Les llistes

Les llistes **Usuaris** i **Grups** mostren els usuaris i grups locals i, al seu costat, els de LDAP i d'inici de sessió únic. Un usuari o un grup de LDAP, Entra ID o OIDC apareix a la llista quan ha iniciat sessió (o s'ha vist en un inici de sessió), o quan un rol el nomena. La columna **Origen** indica d'on ve cadascun: Local, LDAP, Microsoft Entra ID o OIDC. Des de la 7.3.0 la llista **Usuaris** també té una columna **Darrer inici de sessió**, que indica quan va iniciar sessió cada usuari per última vegada.

Una fila obre la pàgina del seu usuari o grup. **Afegeix un usuari** i **Afegeix un grup** en creen un de local. Des de la 7.8.0 els usuaris i grups locals també es poden desar en un repositori git, vegeu [Configuració com a codi](repositories/config-types.html#users-and-groups).

---

## En aquesta secció

Cada tema té la seva pròpia pàgina:

| Pàgina | Què tracta |
|---|---|
| [Usuaris locals](users-and-groups/local-user.html) | Afegir un usuari, la seva pàgina i els seus grups |
| [Grups locals](users-and-groups/local-group.html) | Afegir un grup, els seus usuaris i els seus rols |
| [Usuaris i grups externs](users-and-groups/external.html) | Els usuaris i grups de LDAP, Entra ID i OIDC |
| [Bloquejar un inici de sessió](users-and-groups/blocking-a-sign-in.html) | Deixar fora un usuari sense suprimir res |
| [Comptes que donen admin](users-and-groups/admin-accounts.html) | Els usuaris i grups que només un admin pot canviar |
