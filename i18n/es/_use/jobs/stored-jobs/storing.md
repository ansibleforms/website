---
layout: default
title: "Guardar y cargar"
parent: "Trabajos almacenados"
nav_order: 1
translated_from: 58c5817381de39fe62259b9f2d44f098e41dc0fc
---

# Guardar y cargar
{: .no_toc }

Guardar los valores de un formulario, y volver a rellenarlo con ellos
{: .fs-6 .fw-300 }

---

Para todos aquellos cuyo rol tiene `allowStoredJobs`: guardar los valores de un formulario, y cargarlos.

Los trabajos almacenados conservan los valores de un formulario para que puedas volver a cargarlos, en lugar de rellenar los mismos campos cada vez.

Para guardar, rellena el formulario, abre el desplegable junto a **Enviar** y elige **Almacén**. En el panel que se abre, titulado **Guardar** con el nombre del formulario, escribe un **Nombre**, una **Descripción** opcional y cuándo se elimina en **Eliminado** (consulta [Cuándo se elimina](removal.html)), y haz clic en **Guardar**. Los campos de contraseña y las constantes no se guardan nunca. El diálogo de un subformulario, como la fila de una lista, tiene sus propios **Cargar desde almacén** y **Guardar en almacén**, y conserva los valores sin terminar sin validarlos.

Para cargar, selecciona **Cargar desde almacén** en la parte superior del formulario. El panel lista tus trabajos almacenados de ese formulario, con sus fechas de creación y de caducidad; selecciona uno para rellenar el formulario con sus valores. No se ejecuta nada hasta que lo envías.

Desde la 7.5.0 un trabajo almacenado se puede compartir. Sigue siendo tuyo: los demás pueden cargarlo, y solo tú, o un usuario con `showSettings`, puede cambiarlo o eliminarlo. Ambos lados necesitan una opción de rol:

| Opción de rol | Qué permite |
|---|---|
| `allowStoredJobsShare` | Activar **Compartir con otros usuarios** al guardar, o en la página del trabajo almacenado |
| `allowStoredJobsViewAll` | Ver los compartidos por otros usuarios en **Cargar desde almacén**, cada uno con el nombre de su propietario |

Por defecto solo las tienen los admins. Los demás solo ven un trabajo almacenado de un formulario que pueden abrir, sin sus valores de contraseña, y un formulario con `allowStoredJobSharing: false` desactiva el uso compartido de sus trabajos almacenados.

Los trabajos almacenados se conservan en la base de datos de AnsibleForms (tabla `stored_jobs`), con el nombre del formulario, tu usuario como `<type>/<username>` (por ejemplo `local/admin`) y los valores en JSON. Un nombre debe ser único por usuario y formulario; guardar un segundo con el mismo nombre falla con "A saved form with this name already exists."
