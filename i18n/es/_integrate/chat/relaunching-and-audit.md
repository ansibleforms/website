---
layout: default
title: "Relanzamiento y auditoría"
parent: "Asistente de chat"
nav_order: 4
translated_from: fb24fe9417e868ce469a94f6e1fdf322c340b4b7
---

# Relanzamiento y auditoría
{: .no_toc }

Relanzar desde el chat, el registro de auditoría y las limitaciones
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Relanzar

Una petición como "Vuelve a ejecutar el trabajo 1234" (el usuario debe escribir el ID del trabajo, salvo que ese mismo chat lo haya lanzado), para un trabajo de un formulario que participa, prepara una vista previa del relanzamiento con las mismas reglas que el `relaunch_job` del servidor MCP, incluida la regla de las contraseñas de la [validación del lanzamiento](../launch-validation), y muestra un resumen **Relanzar**; el botón lo lanza una vez. "Vuelve a ejecutar el trabajo 1234 con el servidor web02" cambia solo ese campo.

---

## Auditoría

Cada lanzamiento desde el chat se registra como **chat.launch** con el usuario, el trabajo, el formulario, el proveedor, el hash del payload del resumen que se aprobó y, para un relanzamiento, el trabajo que vuelve a ejecutar. Los cambios en los ajustes del chat se registran como cualquier otro cambio de ajustes.

---

## Limitaciones

El asistente de chat todavía no hace todo lo que hace un navegador:

- Las contraseñas y las subidas de archivos no se rellenan: un formulario que necesita una se lanza desde el navegador.
- **Los formularios con asistente (wizard)** participan solo desde la 7.4.1. Un paso opcional para el que el usuario no da respuesta se omite, y el asistente de chat lo dice.
- Las respuestas llegan de una sola vez; todavía no se admite el streaming.
- El modelo puede malinterpretar una petición. La tarjeta de resumen muestra exactamente lo que se enviará; revísala antes de hacer clic en **Lanzar**.
