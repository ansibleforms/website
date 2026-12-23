---
layout: default
title: "Tokens de API"
parent: "Sesiones y tokens"
nav_order: 2
translated_from: 130e30fa23b75fc1d1ecb6446aa7b8e172ac40fd
---

# Tokens de API
{: .no_toc }

Quién puede crear uno, cuánto vive y de quién son sus roles
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Para administradores: decide qué usuarios pueden crear tokens de API, y no los pierdas de vista. Cómo crea uno un usuario está en [Token de API](../profile/api-token.html).

---

## Quién puede crear uno

Lo deciden dos [opciones de rol](../repositories/role-options.html). Desde la 7.7.0 los admins tienen `allowApiTokens` salvo que uno de sus roles la desactive; los demás necesitan un rol que la dé:

| Opción de rol | Qué permite |
|---|---|
| `allowApiTokens` | Tokens de API que viven un número de días |
| `extendedTokenExpiration` | Junto con ella, también tokens que no caducan nunca |

Dalas solo a los roles que necesitan la API desde scripts, como un rol para automatización:

```yaml
controller_roles:
  - name: automation
    groups:
      - local/automation
    options:
      allowApiTokens: true
```

Un admin no puede crear un token para otra persona: un token siempre lo crea su propio usuario. Para un pipeline, crea un usuario local propio, solo con los roles que necesita, e inicia sesión como ese usuario para crear el token.

---

## Cuánto vive

El usuario elige los días, hasta [`API_TOKEN_MAX_DAYS`](../customization/security.html#env_API_TOKEN_MAX_DAYS) (`90` por defecto); una petición más larga se recorta a ese valor.

Un token que no caduca nunca vive 50 años, y se puede terminar como cualquier otro. Bajar `API_TOKEN_MAX_DAYS` no acorta los tokens ya creados: revoca los que vivan demasiado.

---

## Qué protege su creación

Un token de API sobrevive a la sesión desde la que se crea, así que crear uno exige más que haber iniciado sesión:

| Regla | Por qué |
|---|---|
| Un usuario local o LDAP vuelve a escribir su contraseña; un usuario SSO vuelve a iniciar sesión en el proveedor, como mucho 10 minutos antes | Un navegador que se dejó abierto no se puede convertir en un token de meses |
| Un token de API no puede crear otro | Un token no puede sobrevivirse a sí mismo |
| El token se muestra una sola vez | AnsibleForms no puede volver a mostrarlo: un token perdido se revoca y se crea uno nuevo |

---

## De quién son sus roles

Un token de API actúa como su usuario, con los roles que ese usuario tiene ahora, no los del día en que se creó. Un cambio le llega en 30 segundos como mucho:

- **Un rol** cambiado en la aplicación o en git.
- **Los grupos de un usuario local**, tal como los define un admin.
- **Los grupos de un usuario LDAP o SSO**, tal como los registró su último inicio de sesión. Un grupo cambiado en el directorio llega al token cuando el usuario vuelve a iniciar sesión.

Lo que un script hace con él se audita a nombre del usuario. No se le pide que acepte el [aviso legal](../disclaimer.html).

---

## Ver quién tiene uno

La pestaña **Tokens de API** de la página de un usuario, en **Configuración > Acceso > Usuarios**, lista sus tokens con la fecha en que cada uno se creó, caduca y se usó por última vez. Un token que lleva mucho sin usarse es buen candidato para revocarlo, con **Revocar** en el menú de su fila.
