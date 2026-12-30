---
layout: default
title: "Lanzar un formulario"
nav_order: 1
translated_from: 0e95028adc716756c6a7ec511ea412b657e9313e
---

# Lanzar un formulario
{: .no_toc }

Encuentra un formulario, rellénalo e inicia su trabajo ahora o más tarde
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Para todos los que usan formularios: de la página de formularios a un trabajo en ejecución.

---

## Encontrar el formulario

**Formularios**, en la cabecera, muestra todos los formularios que puedes ejecutar. Lo que ves depende de tus [roles](profile/permissions.html), así que un compañero puede ver otros formularios.

![La página de formularios](assets/screenshots/dashboard.jpg)

- **Categorías**: el menú de la izquierda agrupa los formularios; **Todos los formularios** los muestra todos.
- **Buscar**: el cuadro encima de los formularios los filtra por nombre.
- **Favoritos**: desde la 7.11.0, la estrella de un formulario, o **Favorito** en su página, lo añade a tus favoritos, y **Favoritos** muestra entonces solo esos. Te siguen a cualquier navegador.
- **Mosaicos** o **Lista**: cambia cómo se muestran los formularios.

Si no ves un formulario que esperabas, casi siempre es cuestión de roles: consulta [Falta un formulario en el panel](troubleshooting.html#a-form-is-missing-from-the-dashboard).

---

## Rellenarlo

Abre el formulario y rellena sus campos. Un campo puede depender de otro: una lista puede rellenarse sola después de que elijas un valor más arriba, y un campo puede aparecer o desaparecer sobre la marcha.

![Un formulario](assets/screenshots/form.jpg)

- **Los campos obligatorios** deben tener un valor, y un valor que incumple una regla se marca con el motivo.
- **Páginas**: un [asistente](forms/wizard.html) pide sus campos paso a paso.
- **Buscar**, encima de los campos, resalta los campos cuyo nombre contiene el texto que escribes; **Intro** pasa al siguiente.
- **Cargar desde almacén**, encima de los campos cuando tu rol lo tiene, rellena el formulario con valores que [guardaste](jobs/stored-jobs.html) antes.
- **Historial** muestra cuánto suele tardar el formulario, con qué frecuencia termina con éxito y sus últimas ejecuciones, desde la 7.14.0 (consulta [Historial del formulario](jobs/actions.html#form-history)).
- **Variables extra**, cuando tu rol lo tiene, muestra de antemano lo que recibirá el trabajo.
- **Un enlace con valores**: `/form/<name>?field=value` abre el formulario con ese campo relleno, en lugar de su valor predeterminado. Une varios con `&`, y repite un campo que admite varios valores: `?env=dev&env=test`.
- **El panel de avisos**: un triángulo naranja encima de los campos indica que el formulario tiene un problema, como una consulta que falla o una referencia a un campo desconocido; haz clic en él para leerlos.
- **Los botones de depuración**, con la [opción de rol](repositories/role-options.html) `showDebugButtons`: la lupa encima de los campos muestra los campos ocultos, la que está junto a un campo su expresión, y el ojo su valor en bruto.

---

## Lanzarlo

**Enviar** inicia el trabajo. La flecha de al lado contiene las demás opciones, cada una visible cuando tu rol la permite:

| Opción | Qué ocurre |
|---|---|
| **Enviar** | El trabajo empieza ahora |
| **Ejecutar más tarde (una sola vez)** | El trabajo se ejecuta una vez, en la fecha y a la hora que elijas |
| **Programación (recurrente)** | El formulario se ejecuta una y otra vez, según una programación |
| **Almacén** | No se ejecuta nada: los valores se guardan, para volver a cargarlos más tarde |

La segunda y la tercera se describen en [Programaciones](jobs/schedules.html), la última en [Trabajos almacenados](jobs/stored-jobs.html).

---

## Después del lanzamiento

La salida del trabajo aparece bajo el formulario y sigue al trabajo hasta que termina. Puedes salir de la página: el trabajo continúa, y lo vuelves a encontrar en **Trabajos**.

- **Espera una aprobación**: alguien tiene que dar antes su visto bueno, consulta [Aprobaciones](profile/approvals.html).
- **Se está ejecutando**: sigue su salida, o detenlo con **Abortar**, consulta [Seguir un trabajo](jobs/following.html).
- **Ha terminado**: **Cerrar salida** vuelve al formulario con sus valores. Desde la 7.10.0, la flecha junto al estado tiene un menú para programar esos valores, ejecutarlos más tarde o guardarlos.
- **Ha fallado**: lee la salida, y después [relánzalo](jobs/actions.html#relaunch-a-job) cuando tu rol lo permita.

Qué comprueba el servidor en un lanzamiento, y las demás formas de iniciar un trabajo, se describe en [Lanzar un trabajo](jobs/actions.html#launch-a-job).
