---
layout: default
title: "Token de API"
parent: "Tu perfil"
nav_order: 5
translated_from: a7f705bc4c79250d395f5b3b2ccd777a9a877a94
---

# Token de API
{: .no_toc }

Crea un token para scripts y agentes de IA
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Quién puede crear uno

Un token de larga duración permite que los scripts llamen a la API sin tu contraseña. Desde la 7.3.0 necesita la opción de rol `allowApiTokens`, que los admins tienen por defecto desde la 7.7.0:

```yaml
controller_roles:
  - name: automation
    groups:
      - local/automation
    options:
      allowApiTokens: true
      extendedTokenExpiration: true   # also tokens that never expire
```

Hasta la 7.2.0 la opción era solo `extendedTokenExpiration`. Un rol anterior a 7.3.0 que solo define esa opción recibe `allowApiTokens`, así que conserva sus tokens; con ambas, también se puede crear un token que no caduca nunca. Consulta [Opciones de rol](../repositories/role-options.html).

---

## Crear un token

**Nuevo token**, en la línea del título de **Perfil > Tokens de API**, abre un asistente de tres pasos:

1. **Detalles**: un nombre, para reconocer el token en la lista, y cuánto tiempo sigue siendo válido. Las opciones son 30, 90, 180 o 365 días hasta [`API_TOKEN_MAX_DAYS`](../customization/security.html#env_API_TOKEN_MAX_DAYS) (90 por defecto), ese mismo máximo, y **No caduca nunca** con `extendedTokenExpiration`. Elige el periodo más corto que necesite tu script.
2. **Confirmar**: una cuenta local o LDAP introduce su contraseña, que no se guarda en el token. Una cuenta de Microsoft Entra ID u OIDC no tiene contraseña aquí: vuelves a iniciar sesión en el proveedor, como mucho 10 minutos antes de que se cree el token.
3. **Copiar**: el token, que se muestra **una sola vez**. Cópialo con **Copiar** y guárdalo con el mismo cuidado que una contraseña.

Envía el token en la cabecera `Authorization` de cada llamada a la API:

```bash
curl -H "Authorization: Bearer $TOKEN" https://af.example.com/api/v2/job
```

Un token de API no puede crear otro. Un token tiene tus roles tal como son ahora, no como eran cuando lo creaste. Un grupo cambiado en tu directorio o en tu proveedor de identidad le llega cuando vuelves a iniciar sesión.

---

## Tus tokens

Los tokens que has creado aparecen con su nombre y cuándo se creó, caduca y se usó por última vez cada uno; **Revocar** en el menú de una fila termina uno, y encima de la lista termina los marcados. Un administrador también los ve y los revoca en tu página, en **Configuración > Acceso > Usuarios**. Un token termina al caducar, o antes:

- **una revocación**, desde la lista;
- **un cierre de sesión con el token** (`POST /api/v2/auth/logout` con el token en la cabecera `Authorization`), que termina solo ese token;
- **un cambio de contraseña**, que termina todos los tokens y sesiones de tu cuenta creados antes, y un bloqueo de tu cuenta.

Un token que no caduca nunca también termina en estos casos. Un script también puede pedir un token por sí mismo a través de la API de inicio de sesión y su parámetro `expiryDays` (`POST /api/v2/auth/login?expiryDays=90`, o `expiryDays=never`); un `expiryDays` más largo se recorta a `API_TOKEN_MAX_DAYS`. Añade `&name=` para dar un nombre al token en la lista.
