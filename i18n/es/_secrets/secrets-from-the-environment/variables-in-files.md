---
layout: default
title: "Variables en un archivo"
parent: "Secretos desde el entorno"
nav_order: 1
translated_from: 1e6724a21fa742f8e40a087fad8121d483bc0e70
---

# Variables en un archivo
{: .no_toc }

Escribe una variable en lugar de un secreto, en la semilla de configuración o en git
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Para administradores: qué hace `${VARIABLE}` en un archivo, y en qué se diferencian las reglas de la semilla y las de un repositorio.

---

## Escribir una variable

Una variable se escribe como `${NAME}`, con letras, dígitos y `_` en su nombre:

| Escribes | Qué ocurre |
|---|---|
| `password: ${LDAP_BIND_PASSWORD}` | El valor de la variable es la contraseña |
| `password: ${LDAP_BIND_PASSWORD:-changeme}` | No es una variable: no hay valores por defecto |
| `password: $LDAP_BIND_PASSWORD` | No es una variable: las llaves son necesarias |

Elige nombres que digan para qué es el secreto, y que no sean un [ajuste del servidor](../customization/).

---

## La semilla y un repositorio

La [semilla de configuración](../seed/) y los archivos de un [repositorio git](../repositories/config-as-code.html) leen las variables con reglas algo distintas:

|  | Seed de configuración | Repositorio git |
|---|---|---|
| Dónde se sustituye `${VARIABLE}` | En todos los valores de texto | Solo en los campos secretos, como `password`, `client_key` o `api_key`; en los demás se queda como está escrito |
| Un secreto escrito en claro | Se acepta, así que cuida de usar una variable | Se rechaza, y se nombra en la salida del pull |
| Una variable que no está definida | El servidor se niega a arrancar, y la nombra | La entrada se rechaza, y se nombra en la salida del pull |
| Las variables del propio servidor (`DB_*`, `ACCESS_TOKEN_*`, `ENCRYPTION_*`, `ADMIN_*`, `METRICS_TOKEN`, `RTE_JOIN_TOKEN` …) | Se pueden leer | Se rechazan, así que un archivo en git nunca puede leerlas |

Un repositorio es más estricto porque puede haber más personas que hagan push a él que personas que puedan cambiar el servidor.

---

## Cambiar el secreto en la aplicación

Cuando una entrada en git da un secreto como variable, la aplicación rechaza un valor nuevo escrito en la página de ese objeto, ya que el próximo pull lo desharía. [Cambia la variable](changing-a-secret.html), o la entrada en git.

Un secreto que no figura en una entrada en git conserva el valor escrito en la aplicación.
