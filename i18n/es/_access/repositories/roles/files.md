---
layout: default
title: "Dónde se guardan los roles"
parent: "Roles"
nav_order: 6
translated_from: 0abccace306705b494d4c6b2f7c332dd6bd62731
---

# Dónde se guardan los roles
{: .no_toc }

En un repositorio git o en una carpeta local
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Para admins que guardan los roles en archivos: dónde van y cómo se comprueban.

---

## Los roles en un repositorio

Los roles son una lista bajo `controller_roles:`, leída del repositorio que tiene el tipo de uso **Roles**, un repositorio como máximo.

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

El tipo de uso **Roles** está bajo **Acceso** en el paso **Uso** de un repositorio (consulta [Los tipos de uso](../config-as-code.html#the-usage-types)). Cualquier archivo YAML del repositorio, con cualquier nombre y en cualquier carpeta, que dé `controller_roles:` en su nivel superior contiene roles: un archivo puede contenerlos todos, o pueden repartirse en varios, servidos en el orden de sus archivos. Un rol se identifica por su nombre, así que se da una sola vez, en un solo archivo.

---

## Cómo se comprueba el archivo

Cada rol se comprueba por separado: uno que no es válido se rechaza solo, se sirve mientras tanto la última versión leída, y los demás se sirven. Un rol que nombra un grupo o usuario local, un runner o un almacén de secretos que no existe se sirve tal cual, y el nombre se indica en la página del repositorio y en la salida de su pull, para que una errata no pase desapercibida. Los roles `admin` y `default` existen siempre: uno que un pull ya no da conserva su última versión, y si no, `admin` contiene `local/admins` y `default` nada más que los valores predeterminados de la aplicación.

---

## Sin un repositorio

Sin un repositorio para ellos, los roles son archivos de la carpeta local [`ROLES_PATH`](../../customization/paths.html#env_ROLES_PATH) desde la 7.11.0, en el mismo formato y comprobados de la misma forma, editados en la página **Roles**. Desde la 7.12.0 una instalación nueva empieza con un `roles.yaml` ahí, con los roles `admin` y `default`. Los roles de `config.yaml`, obsoleto, se mueven al `roles.yaml` de esa carpeta al arrancar (consulta [Dónde se guardan los roles, las categorías y las constantes](../../customization/configuration.html#where-the-roles-categories-and-constants-are-kept)). Activar **Roles** para un repositorio los escribe en él, a la espera de su **Push** (consulta [Activar o desactivar un uso](../config-as-code.html#turning-a-usage-on-or-off)).
