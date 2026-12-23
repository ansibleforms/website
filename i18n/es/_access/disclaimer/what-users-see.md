---
layout: default
title: "Qué ven los usuarios"
parent: "Aviso legal"
nav_order: 1
translated_from: f0d26642fb81d856bdeb0bcbf1ecef246d679254
---

# Qué ven los usuarios
{: .no_toc }

El diálogo, cuándo vuelve a aparecer y qué responde la API hasta entonces
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Para administradores: qué cambia un aviso legal habilitado para los usuarios y para los scripts.

---

## El diálogo

Con una versión habilitada, todo usuario que inicia sesión la recibe en un diálogo antes que nada, admins incluidos:

1. Leen su título y su texto.
2. Marcan la casilla y pulsan **Aceptar**. **Rechazar**, en rojo, cierra su sesión en su lugar.

Desde la 7.3.0 la página detrás del diálogo se ve desenfocada hasta que responden.

---

## Cuándo se vuelve a pedir a los usuarios

Un usuario acepta cada versión una vez, así que el siguiente inicio de sesión no vuelve a pedirla. Esto sí lo hace:

| Qué hace un admin | A quién se vuelve a pedir |
|---|---|
| Habilita [otra versión](versions.html#enabling-a-version) | A cada usuario que no ha aceptado esa |
| Guarda un [texto modificado](versions.html#changing-the-text) con **Pedirlo a todos de nuevo** | A todos los usuarios |
| Usa [**Volver a pedir**](acceptances.html#asking-users-again) en aceptaciones | A esos usuarios |

Reciben el diálogo en su próxima página o acción, sin iniciar sesión de nuevo.

---

## Qué responde la API

Hasta que el usuario acepta, la API responde a las llamadas de su sesión con el estado `403` y el código `disclaimer_required`. Tres cosas siguen funcionando:

- `/api/v2/disclaimer`, para leerlo, aceptarlo o rechazarlo.
- `/api/v2/profile`, el perfil del propio usuario.
- Los eventos en directo que sigue el navegador.

A un [token de API](../profile/api-token.html) nunca se le pide, ya que un script no tiene a nadie que haga clic.
