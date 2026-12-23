---
layout: default
title: "Usuaris i grups externs"
parent: "Usuaris i grups"
nav_order: 3
redirect_from:
  - /users-and-groups/directory.html
translated_from: 60a8fa25ce9bcd6dd565b11663a122b876bd518b
---

# Usuaris i grups externs
{: .no_toc }

Els usuaris i grups de LDAP, Entra ID i OIDC
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Per a administradors: els usuaris i grups externs venen de LDAP, Entra ID o OIDC. Aquesta pàgina explica què en conserva l'aplicació.

---

## La pàgina d'un usuari extern

Un usuari de LDAP, Entra ID o OIDC té la seva pàgina a `/settings/users/<source>/<name>`, amb `ldap`, `azuread` o `oidc` com a origen, per exemple `/settings/users/ldap/jdoe`. Mostra el que es va registrar al darrer inici de sessió de l'usuari, només de lectura, ja que és el directori o el proveïdor d'identitat qui decideix qui és l'usuari i quins són els seus grups. Aquí només es poden canviar l'interruptor **Permet l'inici de sessió** i els rols.

Les seves pestanyes són les d'un usuari local. **Detalls** té l'interruptor **Permet l'inici de sessió**, el nom d'usuari, l'origen, el nom, el correu, quan es va veure l'usuari per primer cop i el seu darrer inici de sessió. L'interruptor s'escriu amb **Desa**. **Grups** llista els grups del darrer inici de sessió. **Rols** llista els rols de l'usuari, amb **Afegeix un rol** i **Treu del rol** per als que nomenen l'usuari mateix. **Tokens d'API** llista els tokens d'API de l'usuari, i **Revoca** n'acaba un a l'instant.

---

## Tancar les sessions i oblidar un usuari

A dalt a la dreta, **Tanca les sessions** tanca ara mateix la sessió de l'usuari a tot arreu. **Oblida** elimina el registre, que torna al seu proper inici de sessió; les seves tasques, tasques desades i programacions es conserven. Un usuari bloquejat no es pot oblidar, perquè això el deixaria tornar a entrar: el servidor respon `409`, així que primer permet-ne l'inici de sessió. Un usuari que només surt a la llista perquè un rol el nomena encara no té cap registre, així que no hi ha res a oblidar.

Els grups d'aquest registre són també els grups amb què treballa la sessió de l'usuari, llegits en directe. Oblidar un usuari que té la sessió iniciada el deixa sense grups, i sense els rols que donen aquests grups, fins que torna a iniciar sessió.

---

## La pàgina d'un grup extern

Un grup extern té la seva pàgina a `/settings/groups/<source>/<name>`, amb les pestanyes **Detalls**, **Usuaris** (els usuaris que hi eren al seu darrer inici de sessió), **Rols** i **Formularis**. És només de lectura, tret dels rols: **Afegeix un rol** i **Treu del rol** a la pestanya **Rols** canvien quins rols nomenen el grup.
