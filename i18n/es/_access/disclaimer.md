---
layout: default
title: "Aviso legal"
nav_order: 2
has_children: true
has_toc: false
redirect_from:
  - /disclaimer/general.html
permalink: /disclaimer.html
translated_from: f577fad02296fb204a6059b8318d6bff776d9bf4
---

# Aviso legal
{: .no_toc }

Condiciones que cada usuario acepta una vez antes de usar la aplicación, registrando quién aceptó qué versión y cuándo
{: .fs-6 .fw-300 }

---

Para administradores: pide a todos los usuarios que acepten unas condiciones de uso, en **Configuración > Acceso > Aviso legal**, con la opción de rol `showSettings` o, desde la 7.13.0, `showAccessSettings`.

---

## Cómo funciona

Un aviso legal es un título, un texto y una casilla, guardados en versiones numeradas:

1. [Añades una versión](disclaimer/versions.html#adding-a-version) con tu texto. Nadie la ve todavía.
2. [La habilitas](disclaimer/versions.html#enabling-a-version). Como mucho hay una versión habilitada: la que aceptan los usuarios.
3. Cada usuario [la acepta una vez](disclaimer/what-users-see.html), tras iniciar sesión, y hasta entonces la aplicación no hace nada más por él.
4. Cada [aceptación](disclaimer/acceptances.html) queda registrada: quién, qué versión, cuándo y desde dónde.

Sin ninguna versión habilitada, no se pregunta nada a nadie.

---

## En esta sección

Cada tema tiene su propia página:

| Página | Qué cubre |
|---|---|
| [Qué ven los usuarios](disclaimer/what-users-see.html) | El diálogo, cuándo vuelve a aparecer y qué responde la API hasta entonces |
| [Versiones](disclaimer/versions.html) | Añadir, habilitar, cambiar y eliminar una versión |
| [Aceptaciones](disclaimer/acceptances.html) | Quién aceptó, y volver a pedirlo a algunos usuarios |
| [En git](disclaimer/in-git.html) | Guardar las versiones en un repositorio o en la semilla |

Desde la 7.3.0 la página lista todas las versiones, y cada versión tiene una página propia. Hasta la 7.2 tenía en su lugar tres pestañas (**General**, **Versiones** y **Aceptaciones**); la actualización conserva todas las versiones.
