---
layout: default
title: "Aceptaciones"
parent: "Aviso legal"
nav_order: 3
translated_from: c8ca42236e07cd774ab8dac1b6a3ba7ff0a95969
---

# Aceptaciones
{: .no_toc }

Quién aceptó qué versión, y volver a pedirlo a algunos usuarios
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Para administradores: el registro de la respuesta de cada usuario, para una auditoría o para volver a pedirla.

---

## Quién la aceptó

La pestaña **Aceptaciones** de la [página de una versión](versions.html#a-versions-page) las lista, la más reciente primero:

| Columna | Significado |
|---|---|
| **Usuario** | El nombre de usuario |
| **Inicio de sesión** | Cómo inició sesión: Local, LDAP, Microsoft Entra ID u OpenID Connect |
| **Aceptado** | Cuándo |
| **Dirección IP** | Desde dónde |
| **Navegador** | Su navegador |

La lista se puede exportar, como cualquier tabla. Detrás de un proxy inverso, define `TRUST_PROXY` para que la dirección sea la del usuario y no la del proxy: consulta [Direcciones de los clientes](../production/reverse-proxy.html#client-addresses).

---

## Volver a pedirla

Desde la 7.3.0 se puede pedir a los usuarios que elijas que vuelvan a aceptar una versión, sin pedírselo a todos:

1. Abre la versión y su pestaña **Aceptaciones**.
2. Usa **Volver a pedir** en el menú de la fila de un usuario, o marca varias filas y usa **Volver a pedir** sobre la lista.
3. Confirma.

Se borran sus aceptaciones, y reciben el aviso legal en su próxima página o acción, sin iniciar sesión de nuevo.

---

## En el registro de auditoría

El [registro de auditoría](../production/logs.html#audit-trail) también guarda cada aceptación, cada rechazo y cada cambio del aviso legal. Un rechazo aparece ahí, no en la pestaña **Aceptaciones**.
