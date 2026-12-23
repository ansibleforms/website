---
layout: default
title: "La página de trabajos almacenados"
parent: "Trabajos almacenados"
nav_order: 2
translated_from: 16e22dc0b82ec264d3b7252c3514d4fe7b552eba
---

# La página de trabajos almacenados
{: .no_toc }

Buscar, cambiar, abrir y eliminar los trabajos almacenados
{: .fs-6 .fw-300 }

---

Para todos aquellos cuyo rol tiene `allowStoredJobs`: la lista, y qué ofrece cada fila.

**Trabajos > Guardados** lista tus trabajos almacenados con su formulario, su usuario, su visibilidad (**Privado** o **Compartido**) y sus fechas de creación y de caducidad. Un usuario con `showSettings` ve los de todos. Lo que otros compartieron contigo no está aquí: lo encuentras en **Cargar desde almacén** en su formulario.

Desde la 7.6.0 basta `allowStoredJobs` para abrir **Trabajos > Guardados** y su botón **Nuevo trabajo almacenado**, que antes requerían también `showSettings` o `allowScheduledJobs`. Su lista **Formulario** ofrece los formularios que abren tus roles; los usuarios con `showSettings` o `allowScheduledJobs` tienen todos los formularios.

Desde la 7.7.0 la lista tiene una columna ordenable **Último uso**, que separa los trabajos almacenados en uso de los abandonados.

- **Editar** abre la página propia del trabajo almacenado: sus **Detalles** (nombre, descripción, formulario, usuario, si está compartido, cuándo se creó y se usó por última vez, y cuándo se elimina), sus **Valores**, los valores de los campos guardados en YAML, que se pueden cambiar y guardar ahí, y sus **Ejecuciones**.
- **Abrir en el formulario** abre su formulario con los valores guardados ya rellenados; no se ejecuta nada hasta que lo envías.
- **Eliminar** lo borra. Puedes cambiar y eliminar tus propios trabajos almacenados; los usuarios con `showSettings` pueden hacerlo con cualquiera.
