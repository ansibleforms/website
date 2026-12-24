---
layout: default
title: "Los roles admin y default"
parent: "Roles"
nav_order: 2
translated_from: 4883dd859e8747ec73cb9744254e9de5de555c0a
---

# Los roles admin y default
{: .no_toc }

Los dos roles que siempre están ahí
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Para admins: quién lo tiene todo, y qué reciben todos.

Todo conjunto de roles tiene un rol `admin` y un rol `default`, y la página de roles muestra ambos como **Requerido**: se rechaza un guardado sin alguno de los dos.

---

## El rol admin

Los miembros de `admin` son administradores: todos los formularios, el diseñador, la configuración y los usuarios. Un rol con otro nombre hace también administradores a sus miembros con la [opción `admin`](../role-options.html), así un equipo conserva su propia nomenclatura (`platformAdmins`, `infra_admins`). Cuando los roles no se pueden leer en absoluto, los miembros de `local/admins` siguen recibiendo el rol `admin`, para que puedan iniciar sesión y corregirlos.

---

## El rol default

Todo usuario con sesión iniciada tiene el rol `default`, así que un formulario con `roles: [default]` está abierto a todos los que pueden iniciar sesión. No hay acceso anónimo: nadie recibe este rol sin iniciar sesión. No nombra grupos ni usuarios, ya que se aplica a todos, ni puede definir la opción `admin` ni limitar las credenciales, los almacenes de secretos o los runners. Sus `options` son los valores predeterminados de todos, como se describe en [Opciones de rol](../role-options.html).

---

## Su nombre antiguo, public

`default` se llamaba `public` antes de la 7.0.0, y el nombre antiguo sigue funcionando:

- **En un formulario**, `roles: [public]` sigue coincidiendo con todos los usuarios, así que tus formularios no necesitan cambios.
- **En la configuración base**, un rol llamado `public` se renombra a `default` al cargarse, tras una copia de seguridad.
- **En un archivo de roles**, el de la carpeta local se renombra en el archivo. El de un repositorio se sirve como `default`, con un aviso en el log, hasta que lo renombres en git.
- **En una plantilla ytt**, el rol se renombra solo en lo que produce, con un aviso; la 8.0 rechaza ahí `public`.

Un conjunto de roles con un rol `default` y un rol `public` a la vez se rechaza, porque son el mismo rol.
