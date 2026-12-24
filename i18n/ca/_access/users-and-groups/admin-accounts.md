---
layout: default
title: "Comptes que donen admin"
parent: "Usuaris i grups"
nav_order: 5
translated_from: 112c99301725f30e1c9ae69c22dbe81fb4a3b0e9
---

# Comptes que donen admin
{: .no_toc }

Els usuaris i grups que només un admin pot canviar
{: .fs-6 .fw-300 }

---

Per a administradors que donen `showSettings` o, des de la 7.13.0, `showAccessSettings` a usuaris sense el rol admin.

El [rol admin](../repositories/roles/admin-and-default.html#the-admin-role) nomena grups i usuaris locals, així que només un admin pot canviar els comptes i els grups que nomena. Des de la 7.6.0 el mateix val per a qualsevol altre rol amb l'[opció `admin`](../repositories/role-options.html): aquí sota, el rol admin els representa tots. Un usuari amb `showSettings` però sense el rol admin no pot canviar, bloquejar, canviar de grup, posar la contrasenya, revocar els tokens d'API ni suprimir un compte local que el rol admin nomena (directament o a través d'un dels seus grups). Tampoc no pot crear, reanomenar ni suprimir un grup que el rol admin nomena, ni posar-hi un usuari. El mateix val per a un usuari LDAP o SSO que s'assigna al rol admin: bloquejar-lo, tancar-ne les sessions, oblidar-lo i revocar-ne els tokens d'API són cosa d'un admin. El servidor respon a una petició així amb `403`.

Un usuari amb `showAccessSettings` però sense `showSettings` està encara més limitat: només pot canviar els comptes i els grups que no tenen més drets que els seus, tant si són d'un admin com si no.
