---
layout: default
title: "Roles"
nav_order: 4
has_children: true
has_toc: false
redirect_from:
  - /config/roles.html
translated_from: 2cdda9447ad48e93cfc1ee81813f99b13d4ea1e4
---

# Roles
{: .no_toc }

Qué formularios ven los usuarios, y qué pueden hacer en la aplicación
{: .fs-6 .fw-300 }

---

Para administradores: los roles dicen quién puede iniciar sesión, qué formularios ve y ejecuta cada usuario y qué más puede hacer en la aplicación.

---

## Cómo funcionan los roles

Un rol nombra usuarios y grupos, y todos los que nombra reciben lo que da. Un formulario lista en su `roles` los roles que pueden ejecutarlo.

```yaml
controller_roles:
  - name: operators
    description: Run the daily forms
    groups:
      - local/operators          # quién recibe el rol
    options:
      allowJobRelaunch: true     # qué les permite hacer
```

| Pregunta | Dónde está la respuesta |
|---|---|
| ¿Qué formularios ve un usuario? | Los que listan uno de sus roles, consulta [Formularios](../forms/) |
| ¿Qué más puede hacer en la aplicación? | Las `options` del rol: [Opciones de rol](role-options.html) |
| ¿Y si un usuario tiene varios roles? | Ve los formularios de todos ellos; una opción que uno de ellos desactiva queda desactivada: [Cómo se combinan varios roles](role-options.html#how-several-roles-combine) |
| ¿Y si ningún rol nombra a un usuario? | Sigue teniendo el [rol `default`](roles/admin-and-default.html#the-default-role), como todo usuario que ha iniciado sesión |

---

## En esta sección

Cada tema tiene su propia página:

| Página | Qué cubre |
|---|---|
| [Quién recibe un rol](roles/members.html) | Nombrar usuarios y grupos, locales o externos, en un rol |
| [Los roles admin y default](roles/admin-and-default.html) | Los dos roles que siempre están ahí |
| [Campos de un rol](roles/fields.html) | Todo lo que puede contener un rol |
| [Opciones de rol](role-options.html) | Qué permite un rol a sus miembros, y cómo se combinan varios roles |
| [Editar roles en la aplicación](roles/editing.html) | La página Roles, su asistente y quién puede cambiarlos |
| [Dónde se guardan los roles](roles/files.html) | En un repositorio git o en una carpeta local |
