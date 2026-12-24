---
layout: default
title: "En git"
parent: "Aviso legal"
nav_order: 4
translated_from: 8e9960b1f3abd3b45a3576a3ef1ca7db07a10c89
---

# En git
{: .no_toc }

Guardar las versiones del aviso legal en un repositorio o en la semilla
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Para administradores: los textos pueden vivir en git, revisados como cualquier otro archivo, desde la 7.8.0. Quién los aceptó se queda solo en la aplicación.

---

## Dónde escribirlas

Los dos sitios aceptan los mismos elementos:

| Sitio | Clave | Más información |
|---|---|---|
| Un repositorio con `use_for_disclaimer` | `controller_disclaimer:` | [Configuración como código](../repositories/config-as-code.html) y su tipo [Aviso legal](../repositories/config-types.html#disclaimer) |
| La semilla de configuración | `disclaimer:`, con sus versiones en `items:` | [Ejemplo](../seed/example.html) |

Por ejemplo, en un repositorio:

```yaml
controller_disclaimer:
  - version: 2
    title: Terms of use
    text: |
      This system is for authorised use only.
      Everything you do in it is recorded.
    checkbox_label: I have read and agree to these terms.
    enabled: true
```

---

## Los campos

Una versión se busca por su número, así que nunca cambies el número de una que ya esté en uso:

| Campo | Significado |
|---|---|
| `version` | Su número, desde 1. Obligatorio |
| `title`, `text`, `checkbox_label` | Lo que muestra el diálogo: un título y una etiqueta de 200 caracteres como máximo, un texto de 20000 como máximo |
| `enabled` | Si los usuarios aceptan esta; una versión como mucho |
| `ask_again` | Con un título, un texto o una etiqueta modificados, `true` vuelve a pedirlo a todos los que la aceptaron |

---

## Cambiar un texto en git

Qué escribir depende de a quién se deba volver a pedir:

| Qué quieres | Qué cambiar |
|---|---|
| Corregir una errata, sin volver a pedirlo a nadie | El texto de la versión |
| Cambiar el texto y volver a pedirlo a todos | El texto, con `ask_again: true` |
| Condiciones nuevas, conservando el registro de las antiguas | Añade una entrada con el siguiente `version` y `enabled: true`, y pon la antigua a `enabled: false` |
