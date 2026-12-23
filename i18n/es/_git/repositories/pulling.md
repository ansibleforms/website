---
layout: default
title: "Traer cambios"
parent: "Repositorios git"
nav_order: 3
translated_from: 469902fad0e3bc2ac8813228079223ea338db544
---

# Traer cambios
{: .no_toc }

Pulls programados, manuales y por API, y cambios locales
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Traer cambios

Se hace pull de un repositorio según su programación, al iniciar, desde la página o a través de la API; no hay endpoint de webhook. Desde la 7.9.0 un repositorio desactivado no se trae por ninguno de ellos (consulta [Desactivar un repositorio](adding.html#turning-a-repository-off)).

| Disparador | Cómo |
|---|---|
| Programación | **Activar el pull programado** y una **Programación del pull**, por ejemplo `0 * * * *` para cada hora |
| Inicio | **Hacer pull al iniciar la aplicación** clona el repositorio, o hace pull cuando ya está clonado |
| Página de configuración | **Pull** en el menú de la fila, o **Pull de todos** encima de la lista (a su lado, desde la 7.7.0, **Push de todos** hace push de cada repositorio con cambios aún sin enviar) |
| Diseñador | **Cargar (repositorio)**, el botón Recargar de Formularios, Categorías y Constantes, que hace pull de los repositorios de formularios y recarga el diseñador; tomar el bloqueo del diseñador también hace antes pull de todos los repositorios de formularios |
| API | `POST /api/v2/repository/<name>/pull` (`showSettings` o `showConnectionsSettings`) o `POST /api/v2/forms-repos/pull/<name>` (ver abajo) |

Desde la 7.11.0 un repositorio cuyo último pull falló cuenta en la [campana](../notifications/in-the-app.html#the-bell) de la cabecera hasta que un pull funcione.

### Pull desde un pipeline o un webhook

AnsibleForms no tiene un receptor de webhooks propio, pero un job de CI o un webhook del servidor git puede llamar al endpoint de pull.

```bash
curl -X POST -H "Authorization: Bearer $TOKEN" https://af.example.com/api/v2/repository/forms/pull
```

Crea el token como se describe en [Tokens de API](../profile/api-token.html), para un usuario cuyo rol tenga `showSettings` o `showConnectionsSettings`. `/api/v2/forms-repos/pull/<name>` necesita en cambio `showDesigner` y `allowFormDesign`, con el diseñador activado ([`SHOW_DESIGNER`](../customization/features.html#env_SHOW_DESIGNER)). `GET /api/v2/repository/<name>` devuelve `head`, `pull_status` y `pull_output`, para que un pipeline pueda comprobar qué commit ejecuta la instancia tras un pull.

### Cambios locales

Un pull nunca sobrescribe trabajo que aún no se ha enviado: cada pull comprueba primero el árbol de trabajo, en busca de cambios sin commit y de commits sin enviar.

| Pull | Con cambios sin enviar |
|---|---|
| Según su programación | Se omite, y también mientras alguien tiene el bloqueo del diseñador |
| **Pull de todos** | Se omite, y un mensaje nombra el repositorio; se hace pull de los demás |
| **Pull**, o la API | Se rechaza (`409` en la API), con el mensaje de abajo |

```
Repository '<name>' has changes not pushed yet: push them first (Push), or reset the repository to discard them
```

Haz push de los cambios, o descártalos con **Restablecer** en el menú de la fila, que borra el árbol de trabajo y lo vuelve a clonar.
