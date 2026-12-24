---
layout: default
title: "Cuentas que conceden admin"
parent: "Usuarios y grupos"
nav_order: 5
translated_from: 112c99301725f30e1c9ae69c22dbe81fb4a3b0e9
---

# Cuentas que conceden admin
{: .no_toc }

Los usuarios y grupos que solo un admin puede cambiar
{: .fs-6 .fw-300 }

---

Para administradores que dan `showSettings` o, desde la 7.13.0, `showAccessSettings` a usuarios sin el rol admin.

El [rol admin](../repositories/roles/admin-and-default.html#the-admin-role) nombra grupos y usuarios locales, así que solo un admin puede cambiar las cuentas y los grupos que nombra. Desde la 7.6.0 lo mismo vale para cualquier otro rol con la [opción `admin`](../repositories/role-options.html): a continuación, el rol admin los representa a todos. Un usuario con `showSettings` pero sin el rol admin no puede cambiar, bloquear, cambiar de grupo, poner la contraseña, revocar los tokens de API ni eliminar una cuenta local que el rol admin nombra (directamente o a través de uno de sus grupos). Tampoco puede crear, renombrar ni eliminar un grupo que el rol admin nombra, ni meter a un usuario en uno. Lo mismo vale para un usuario LDAP o SSO que se asigna al rol admin: bloquearlo, cerrar sus sesiones, olvidarlo y revocar sus tokens de API son cosa de un admin. El servidor responde a una petición así con `403`.

Un usuario con `showAccessSettings` pero sin `showSettings` está más limitado: solo puede cambiar las cuentas y los grupos sin más permisos que los suyos, sean o no de un admin.
