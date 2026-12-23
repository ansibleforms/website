---
layout: default
title: "Usuarios locales"
parent: "Usuarios y grupos"
nav_order: 1
redirect_from:
  - /users-and-groups/several-groups.html
translated_from: 31fa39f025b29f151d306796cc7c86582222942f
---

# Usuarios locales
{: .no_toc }

Añadir un usuario, su página y sus grupos
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Para administradores: los usuarios que inician sesión con una contraseña guardada en AnsibleForms.

---

## Añadir un usuario

**Agregar usuario** abre el asistente **Nuevo usuario** en cuatro pasos:

| Paso | Qué pide |
|---|---|
| **Usuario** | El nombre de usuario, la descripción y el correo; solo el nombre de usuario es obligatorio |
| **Contraseña** | La contraseña, escrita dos veces: **Siguiente** espera a que las dos coincidan. Consulta las [reglas para una contraseña](../security/hardening.html#sign-in-limits-and-passwords) |
| **Grupo** | El grupo local al que pertenece el usuario, y que le da los roles del grupo |
| **Roles** | Los roles que se dan al propio usuario, cada uno elegido con **Agregar rol**; no hace falta ninguno |

El paso **Roles** y la contraseña escrita dos veces son nuevos en la 7.8.0. **Guardar**, en el último paso, crea el usuario y luego le da los roles elegidos: un rol que no se le pudo dar se nombra en un mensaje, y el usuario se crea igualmente.

---

## La página de un usuario

La página de un usuario, `/settings/users/<id>`, tiene estas pestañas:

| Pestaña | Qué muestra |
|---|---|
| **Detalles** | El interruptor **Permitir inicio de sesión**, el nombre de usuario, la descripción, el correo y, desde la 7.3.0, el **Último inicio de sesión** |
| **Grupos** | Los grupos a los que pertenece el usuario |
| **Roles** | Los roles que tiene el usuario y qué le da cada uno: **Directamente**, **A través de** un grupo, o **Todos**. **Agregar rol** da uno al propio usuario, **Quitar del rol** se lo quita |
| **Formularios** | Los formularios que abren esos roles |
| **Trabajos** | Los trabajos que lanzó el usuario, del más reciente al más antiguo |
| **Trabajos almacenados** | Los valores de formulario que el usuario guardó para volver a ejecutarlos |
| **Programaciones** | Los trabajos que el usuario planificó con Ejecutar más tarde |
| **Actividad** | Lo que el registro de auditoría registró que hizo el usuario |
| **Tokens de API** | Los tokens de API del usuario, con cuándo se creó, cuándo caduca y cuándo se usó por última vez cada uno; **Revocar** termina uno al instante |

Desde la 7.3.0 los inicios de sesión de un usuario local se registran, como ya pasaba con los de un usuario LDAP o SSO: **Último inicio de sesión** muestra el más reciente, y la lista de usuarios tiene una columna **Último inicio de sesión** ordenable para todos los orígenes, así que una cuenta que nadie usa salta a la vista. Un inicio de sesión rechazado no se registra, y un usuario local que no ha iniciado sesión desde la actualización muestra `–`.

**Cambiar contraseña** y **Eliminar** están arriba a la derecha. Lo que cambias en **Detalles**, incluido el interruptor **Permitir inicio de sesión**, se escribe con **Guardar**. El nombre de usuario sigue siendo el que se le dio al crearlo, y el usuario `admin` no se puede eliminar nunca.

---

## Varios grupos

Un usuario local puede pertenecer a varios grupos, y recibe los roles de todos ellos: los roles nombran un grupo como `local/<group>`.

En la pestaña **Grupos**, **Agregar grupo** añade al usuario a otro grupo, y el menú de una fila o las casillas quitan uno. Un usuario conserva al menos un grupo. La lista de usuarios tiene **Añadir a un grupo** en el menú de cada fila para lo mismo.
