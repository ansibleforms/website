---
layout: default
title: "Horarios y fin"
parent: "Programaciones"
nav_order: 3
translated_from: f960a5558cd4baa6295a0ce7897a851b444eb9dc
---

# Horarios y fin
{: .no_toc }

Con un cron, con una regla de recurrencia o una vez, y cuándo se detiene
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Para usuarios con `allowScheduledJobs`: cuándo se ejecuta una programación, y cuándo termina.

---

## Temporizar una programación

Una programación se temporiza de una de tres formas, elegida en **Tipo de programación** en su pestaña **Programación**; la rrule es nueva en 7.8.0.

| Temporización | Se ejecuta | Consulta |
|---|---|---|
| **Cron** | De forma recurrente, según una expresión cron en la zona horaria del servidor | [Expresiones cron y zona horaria](#cron-expressions-and-time-zone) |
| **Regla de recurrencia (rrule)** | De forma recurrente, según una regla iCal en su propia zona horaria | [Reglas de recurrencia](#recurrence-rules) |
| **Ejecución única** | Una vez, en una fecha y hora | [Cómo se ejecuta una programación](running.html#how-a-schedule-runs) |

Con un cron o una rrule, el editor muestra las tres próximas ejecuciones, y las detiene en el fin de la programación. Cambiar la temporización conserva solo la elegida: una programación que pasa de un cron a una rrule pierde su cron.

---

## Expresiones cron y zona horaria

Una programación recurrente admite una expresión cron estándar de 5 campos: minuto, hora, día del mes, mes y día de la semana.

| Expresión | Se ejecuta |
|---|---|
| `*/15 * * * *` | Cada 15 minutos |
| `0 2 * * *` | Todos los días a las 02:00 |
| `30 7 * * 1-5` | De lunes a viernes a las 07:30 |
| `0 0 1 * *` | A medianoche del primer día de cada mes |

El editor de cron describe la expresión con palabras, ofrece valores predefinidos y muestra las próximas ejecuciones. El servidor rechaza una expresión que no puede ejecutar, o una que nunca puede darse. Hay más ejemplos, y las funciones de cron que el editor no acepta, en las preguntas frecuentes, en [¿Qué expresiones cron puedo usar?](../../faq.html#which-cron-expressions-can-i-use).

{: .note }
> Las programaciones cron se ejecutan en la zona horaria del servidor, definida con [`LOG_TZ`](../../customization/logging.html#env_LOG_TZ) (por defecto `UTC`), no en la zona horaria de tu perfil ni de tu navegador. El editor de cron muestra las próximas ejecuciones en esa misma zona.

---

## Reglas de recurrencia

Desde la 7.8.0 una programación recurrente puede usar en su lugar una regla de recurrencia iCal (rrule), que se ejecuta en una zona horaria propia.

```text
DTSTART;TZID=Europe/Brussels:20261020T020000 RRULE:FREQ=DAILY;INTERVAL=1
DTSTART:20261019T060000Z RRULE:FREQ=WEEKLY;INTERVAL=1;BYDAY=MO
DTSTART;TZID=America/New_York:20261101T073000 RRULE:FREQ=MONTHLY;INTERVAL=1;BYDAY=MO,TU,WE,TH,FR;BYSETPOS=-1
```

La primera se ejecuta cada día a las 02:00 en Bruselas, la segunda cada lunes a las 06:00 UTC, la tercera el último día laborable de cada mes a las 07:30 en Nueva York. Una regla ocupa una línea, con sus partes separadas por espacios:

| Parte | Qué indica |
|---|---|
| `DTSTART` | La primera ejecución, con un `TZID` (una zona IANA como `Europe/Brussels`, o un desfase como `UTC+5` o `GMT-3`), o en UTC terminada en `Z` |
| `RRULE` | Cuándo se repite: `FREQ` con un `INTERVAL` de al menos 1, y `BYDAY`, `BYHOUR`, `BYMONTHDAY`, `COUNT`, `UNTIL` … según haga falta; una o más |
| `EXRULE` | Opcional: una regla de ejecuciones que se saltan |

El servidor rechaza una regla que no puede ejecutar, y dice por qué:

- ningún `DTSTART`, más de uno, o uno sin zona horaria, y `EXDATE` o `RDATE`;
- una regla sin `INTERVAL`, `FREQ=SECONDLY`, `BYDAY` con un número (`5MO`), o `COUNT` junto con `UNTIL`;
- `COUNT` por encima de 999, un número `BYxxx` fuera de su rango (`BYHOUR` de 0 a 23, `BYSETPOS` de 1 a 366 o de -366 a -1 …), un `WKST` que no es un día de la semana, un `DTSTART` o `UNTIL` que no es una fecha real (`20300230`), o una parte dada dos veces en una regla;
- una regla que nunca se dispara: ninguna ejecución en los 50 años siguientes a su `DTSTART`, como `FREQ=HOURLY;INTERVAL=2;BYHOUR=1` desde medianoche, que solo alcanza horas pares.

El editor es un cuadro de texto: una rrule nueva empieza como cada día a medianoche en la zona horaria de tu navegador. Dice al instante por qué se rechazaría una regla, o si no muestra sus tres próximas ejecuciones en la zona horaria de la propia regla, o **Esta rrule no tiene más ejecuciones por delante.** cuando su `UNTIL` o `COUNT` ya ha pasado. Una hora que un cambio de horario de verano se salta se ejecuta cuando el reloj la alcanza (las 02:30 se ejecutan a las 03:30 la noche en que el reloj pasa de las 02:00 a las 03:00), igual que un cron; una hora que el reloj muestra dos veces se ejecuta una vez, en la primera.

---

## El fin de una programación

Desde la 7.8.0 una programación temporizada por un cron o una rrule puede terminar; en **Termina**, en su pestaña **Programación**, elige una opción.

| Termina | La programación termina |
|---|---|
| **Nunca** | Nunca: el valor predeterminado, y el de toda programación anterior a 7.8.0 |
| **En una fecha** | En la fecha y hora elegidas: ninguna ejecución después |
| **Tras** … **ejecuciones** | Cuando ha iniciado ese número de trabajos en total, los que lista su pestaña **Ejecuciones**; el campo indica cuántos lleva |

**Al terminar**, se desactiva (**Desactivarla**, el valor predeterminado) o se elimina (**Eliminarla**). La tarea del sistema **Terminar programaciones vencidas** aplica los fines cada minuto, y una programación que alcanza su número de ejecuciones termina justo después de la última. El propio `UNTIL` o `COUNT` de una rrule sigue aplicándose; el fin se añade a él.

Una programación de una sola vez no tiene fin: termina con su ejecución. Su interruptor **Eliminar tras ejecutarse**, activado por defecto, la elimina tras su ejecución; desactivado, la programación se desactiva tras su ejecución y se conserva con su resultado.
