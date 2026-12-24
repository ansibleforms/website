---
layout: default
title: "Editar roles en la aplicación"
parent: "Roles"
nav_order: 5
translated_from: 170073701a8428dd15a2deed7ea583d7c32f66e6
---

# Editar roles en la aplicación
{: .no_toc }

La página Roles, su asistente y quién puede cambiarlos
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Para admins: añade y cambia roles sin tocar un archivo.

Los roles se editan en **Configuración > Acceso > Roles**, y un guardado los escribe de vuelta allí de donde se leen.

---

## Añadir un rol

**Agregar rol** abre el asistente **Nuevo rol**, en cuatro pasos desde la 7.8.0:

| Paso | Qué pide |
|---|---|
| **Detalles** | El nombre, único entre los roles, y la descripción. **Siguiente** espera un nombre que no tenga ningún otro rol |
| **Permisos** | Las [opciones de rol](../role-options.html), en sus cinco grupos, partiendo de los valores predeterminados de todos |
| **Usuarios** | Los usuarios que nombra el rol, cada uno elegido con **Agregar usuario** |
| **Grupos** | Los grupos que nombra el rol, cada uno elegido con **Agregar grupo** |

**Guardar**, en el último paso, añade el rol y guarda los roles; cuando se rechaza el guardado, el asistente sigue abierto y no se añade nada. Una fila de la lista abre la página del rol, con sus pestañas **Detalles** (nombre, descripción y permisos), **Usuarios**, **Grupos** y **Formularios**. **Detalles** se escribe con **Guardar**; añadir o quitar un usuario o un grupo se guarda al instante. **Agregar rol** está desactivado mientras los roles no se pueden guardar desde la página, por ejemplo cuando vienen de una plantilla ytt.

---

## Quién puede cambiarlos

Un usuario con la opción de rol `showSettings` cambia los roles; solo con `showAccessSettings`, desde la 7.13.0, son de solo lectura. Solo un administrador cambia quién es administrador, mediante el rol `admin` o un rol con la opción `admin`, o quita una opción a los administradores. Ningún guardado puede quitar la administración, el inicio de sesión (`allowLogin`) ni la configuración (`showSettings`) al administrador que guarda. Un guardado se rechaza mientras alguien tiene el [bloqueo del diseñador](../../designer/lock.html).

---

## Con un repositorio

Con un repositorio para los roles, un guardado escribe solo los roles que cambió, cada uno en su propio archivo, conservando los comentarios y las demás entradas, y el cambio espera el **Push** del repositorio. Se rechaza mientras el repositorio no está clonado, mientras sus roles son una plantilla ytt, o mientras git contiene un rol que la aplicación rechaza: corrígelo primero en git.
