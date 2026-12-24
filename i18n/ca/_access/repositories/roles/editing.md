---
layout: default
title: "Editar els rols a l'aplicació"
parent: "Rols"
nav_order: 5
translated_from: 170073701a8428dd15a2deed7ea583d7c32f66e6
---

# Editar els rols a l'aplicació
{: .no_toc }

La pàgina de rols, el seu assistent i qui els pot canviar
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Per a administradors: afegir i canviar rols sense tocar cap fitxer.

Els rols s'editen a **Configuració > Accés > Rols**, i un desament els torna a escriure allà d'on es llegeixen.

---

## Afegir un rol

**Afegeix un rol** obre l'assistent **Rol nou**, en quatre passos des de la 7.8.0:

| Pas | Què demana |
|---|---|
| **Detalls** | El nom, únic entre els rols, i la descripció. **Següent** espera un nom que no tingui cap altre rol |
| **Permisos** | Les [opcions de rol](../role-options.html), en els seus cinc grups, partint dels valors predeterminats de tothom |
| **Usuaris** | Els usuaris que nomena el rol, cadascun triat amb **Afegeix un usuari** |
| **Grups** | Els grups que nomena el rol, cadascun triat amb **Afegeix un grup** |

**Desa**, a l'últim pas, afegeix el rol i desa els rols; quan es rebutja el desament, l'assistent continua obert i no s'afegeix res. Una fila de la llista obre la pàgina del rol, amb les pestanyes **Detalls** (nom, descripció i permisos), **Usuaris**, **Grups** i **Formularis**. **Detalls** s'escriu amb **Desa**; afegir o treure un usuari o un grup es desa a l'instant. **Afegeix un rol** està desactivat mentre els rols no es poden desar des de la pàgina, per exemple quan provenen d'una plantilla ytt.

---

## Qui els pot canviar

Un usuari amb l'opció de rol `showSettings` canvia els rols; només amb `showAccessSettings`, des de la 7.13.0, són de només lectura. Només un administrador canvia qui és administrador, a través del rol `admin` o d'un rol amb l'opció `admin`, o treu una opció als administradors. Cap desament no pot treure l'administració, l'inici de sessió (`allowLogin`) ni la configuració (`showSettings`) a l'administrador que desa. Es rebutja un desament mentre algú té el [bloqueig del dissenyador](../../designer/lock.html).

---

## Amb un repositori

Amb un repositori per als rols, un desament només escriu els rols que ha canviat, cadascun al seu fitxer, conservant els comentaris i les altres entrades, i el canvi espera el **Push** del repositori. Es rebutja mentre el repositori no està clonat, mentre els seus rols són una plantilla ytt, o mentre git conté un rol que l'aplicació rebutja: corregeix-lo primer a git.
