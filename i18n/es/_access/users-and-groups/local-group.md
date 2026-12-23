---
layout: default
title: "Grupos locales"
parent: "Usuarios y grupos"
nav_order: 2
translated_from: f0cae634a85840cbd926079e5c82ecf181a87d8c
---

# Grupos locales
{: .no_toc }

Añadir un grupo, sus usuarios y sus roles
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Para administradores: da los mismos roles a varios usuarios locales a la vez.

---

## Añadir un grupo

Desde la 7.8.0, **Agregar grupo** abre el asistente **Nuevo grupo** en tres pasos: **Detalles** (el nombre y la descripción), **Usuarios** (los usuarios locales que se ponen en el grupo) y **Roles** (los roles que se le dan, para que sus usuarios los tengan). Solo el nombre es obligatorio. **Guardar**, en el último paso, crea el grupo, luego añade los usuarios y da los roles: lo que falla se nombra en un mensaje, y el grupo se queda.

---

## La página de un grupo

La página de un grupo, `/settings/groups/<id>`, tiene estas pestañas:

| Pestaña | Qué muestra |
|---|---|
| **Detalles** | El nombre y la descripción |
| **Usuarios** | Los usuarios del grupo; **Agregar usuario** añade uno, el menú de una fila o las casillas quitan uno |
| **Roles** | Los roles que nombran al grupo; **Agregar rol** le da uno, **Quitar del rol** se lo quita |
| **Formularios** | Los formularios que abren esos roles |

Un grupo con usuarios no se puede eliminar: quita antes sus usuarios. El grupo `admins` nunca se puede eliminar ni renombrar.
