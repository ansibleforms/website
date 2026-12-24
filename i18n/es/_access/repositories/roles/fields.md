---
layout: default
title: "Campos de un rol"
parent: "Roles"
nav_order: 3
translated_from: 82c0140d333e5426a2644fe15d6fb04abe87c11a
---

# Campos de un rol
{: .no_toc }

Todo lo que puede contener un rol
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Para admins que escriben los roles a mano, o que quieren saber qué puede limitar un rol.

---

## Los campos

Cada entrada de `controller_roles:` tiene estos campos; un rol nombra al menos un grupo o un usuario, salvo el rol `default`.

| Campo | Qué contiene |
|---|---|
| `name` | El nombre del rol, único entre los roles; un formulario lo lista en sus `roles` |
| `description` | Para qué sirve el rol, mostrado en la lista de roles |
| `groups` | Los grupos cuyos miembros reciben el rol, cada uno con su prefijo: `local/operators`, `ldap/Domain Admins` |
| `users` | Los usuarios que reciben el rol, cada uno con su prefijo: `local/jane`, `ldap/jdoe`, `entraid/jane@example.com` |
| `options` | Lo que pueden hacer los usuarios del rol, consulta [Opciones de rol](../role-options.html) |
| `credentials` | Las credenciales que pueden usar los usuarios del rol, como expresiones regulares que cubren el nombre entero (desde la 7.0.0) |
| `secretStores` | Los almacenes de secretos que los usuarios del rol pueden leer en línea, por nombre (desde la 7.0.0) |
| `runners` | Los runners en los que pueden ejecutarse los trabajos del rol, por nombre (desde la 7.0.0) |

El rol `default` solo admite `name`, `description` y `options`, sin la opción `admin`: un grupo, un usuario o un límite en él se rechaza.

---

## Límites sobre credenciales, almacenes de secretos y runners

Un usuario sin ningún rol que liste `credentials` puede usar todas las credenciales. En cuanto uno de sus roles las lista, puede usar lo que permita cualquiera de los roles que las listan, y el rol `admin` nunca está limitado; `__self__` es la propia base de datos de AnsibleForms. Un lanzamiento que necesita una credencial que los roles no permiten se rechaza antes de crear el trabajo. Cuando los roles listan `credentials` pero no `secretStores`, un secreto leído en línea también tiene que encajar con `credentials`, con su referencia completa, como `vault:secret/myapp/.*`. `secretStores` y `runners` se combinan entre roles de la misma forma: `runners` limita el `runner` del formulario, o el runner predeterminado cuando no nombra ninguno.
