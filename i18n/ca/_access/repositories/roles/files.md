---
layout: default
title: "On es desen els rols"
parent: "Rols"
nav_order: 6
translated_from: 0abccace306705b494d4c6b2f7c332dd6bd62731
---

# On es desen els rols
{: .no_toc }

En un repositori git o en una carpeta local
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Per a administradors que desen els rols en fitxers: on van, i com es comproven.

---

## Els rols en un repositori

Els rols són una llista sota `controller_roles:`, que es llegeix del repositori amb el tipus d'ús **Rols**, com a màxim un repositori.

```yaml
# roles.yaml
controller_roles:
  - name: admin
    groups:
      - local/admins
      - ldap/Domain Admins
  - name: operators
    description: Run the daily forms
    groups:
      - local/operators
      - entraid/6f1c2a4e-0b7d-4c55-9a1e-3d2f8b7c9e10
    users:
      - ldap/jdoe
    runners:
      - rte-main
    options:
      allowJobRelaunch: true
  - name: default
    groups: []
    options:
      showDebugButtons: false
```

El tipus d'ús **Rols** és sota **Accés** al pas **Ús** d'un repositori (vegeu [Els tipus d'ús](../config-as-code.html#the-usage-types)). Qualsevol fitxer YAML del repositori, amb qualsevol nom i a qualsevol carpeta, que dona `controller_roles:` al nivell superior conté rols: un fitxer els pot contenir tots, o es poden repartir en diversos, servits en l'ordre dels seus fitxers. Un rol es troba pel seu nom, així que es dona una sola vegada, en un sol fitxer.

---

## Com es comprova el fitxer

Cada rol es comprova per separat: un que no és vàlid es rebutja sol, mentrestant se serveix l'última versió llegida, i els altres se serveixen. Un rol que nomena un grup o un usuari local, un runner o un magatzem de secrets que no existeix se serveix tal com és, i el nom s'indica a la pàgina del repositori i a la sortida del seu pull, perquè un error tipogràfic no passi desapercebut. Els rols `admin` i `default` hi són sempre: el que un pull ja no dona conserva la seva última versió, i si no, `admin` conté `local/admins` i `default` només els valors predeterminats de l'aplicació.

---

## Sense un repositori

Sense un repositori per a ells, els rols són fitxers de la carpeta local [`ROLES_PATH`](../../customization/paths.html#env_ROLES_PATH) des de la 7.11.0, en el mateix format i comprovats de la mateixa manera, editats a la pàgina **Rols**. Des de la 7.12.0 una instal·lació nova comença amb un `roles.yaml` en aquesta carpeta, amb els rols `admin` i `default`. Els rols de `config.yaml`, obsolet, es mouen al `roles.yaml` d'aquesta carpeta en arrencar (vegeu [On es desen els rols, les categories i les constants](../../customization/configuration.html#where-the-roles-categories-and-constants-are-kept)). Activar **Rols** per a un repositori els hi escriu, a l'espera del seu **Push** (vegeu [Activar o desactivar un ús](../config-as-code.html#turning-a-usage-on-or-off)).
