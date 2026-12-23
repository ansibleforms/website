---
layout: default
title: "Horari i final"
parent: "Programacions"
nav_order: 3
translated_from: f960a5558cd4baa6295a0ce7897a851b444eb9dc
---

# Horari i final
{: .no_toc }

Amb un cron, amb una regla de recurrència o una vegada, i quan s'atura
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Per a usuaris amb `allowScheduledJobs`: quan s'executa una programació, i quan acaba.

---

## Temporitzar una programació

Una programació es temporitza d'una de tres maneres, triada a **Tipus de programació** a la seva pestanya **Programació**; la rrule és nova a la 7.8.0.

| Temporització | S'executa | Vegeu |
|---|---|---|
| **Cron** | De manera recurrent, segons una expressió cron a la zona horària del servidor | [Expressions cron i zona horària](#cron-expressions-and-time-zone) |
| **Regla de recurrència (rrule)** | De manera recurrent, segons una regla iCal a la seva pròpia zona horària | [Regles de recurrència](#recurrence-rules) |
| **Execució única** | Una vegada, en una data i hora | [Com s'executa una programació](running.html#how-a-schedule-runs) |

Amb un cron o una rrule, l'editor mostra les tres properes execucions, i les atura al final de la programació. Canviar la temporització només conserva la triada: una programació que passa d'un cron a una rrule perd el seu cron.

---

## Expressions cron i zona horària

Una programació recurrent pot fer servir una expressió cron estàndard de 5 camps: minut, hora, dia del mes, mes i dia de la setmana.

| Expressió | S'executa |
|---|---|
| `*/15 * * * *` | Cada 15 minuts |
| `0 2 * * *` | Cada dia a les 02:00 |
| `30 7 * * 1-5` | De dilluns a divendres a les 07:30 |
| `0 0 1 * *` | A mitjanit el primer dia de cada mes |

L'editor de cron descriu l'expressió amb paraules, ofereix valors predefinits i previsualitza les properes execucions. El servidor rebutja una expressió que no pot executar, o una que no es pot produir mai. Trobaràs més exemples, i les funcions de cron que l'editor no accepta, a les PMF, a [Quines expressions cron puc fer servir?](../../faq.html#which-cron-expressions-can-i-use).

{: .note }
> Les programacions cron s'executen a la zona horària del servidor, definida amb [`LOG_TZ`](../../customization/logging.html#env_LOG_TZ) (per defecte `UTC`), no a la zona horària del teu perfil ni del teu navegador. L'editor de cron previsualitza les properes execucions en aquesta mateixa zona.

---

## Regles de recurrència

A partir de la 7.8.0, una programació recurrent pot fer servir en canvi una regla de recurrència iCal (rrule), que s'executa en una zona horària pròpia.

```text
DTSTART;TZID=Europe/Brussels:20261020T020000 RRULE:FREQ=DAILY;INTERVAL=1
DTSTART:20261019T060000Z RRULE:FREQ=WEEKLY;INTERVAL=1;BYDAY=MO
DTSTART;TZID=America/New_York:20261101T073000 RRULE:FREQ=MONTHLY;INTERVAL=1;BYDAY=MO,TU,WE,TH,FR;BYSETPOS=-1
```

La primera s'executa cada dia a les 02:00 a Brussel·les, la segona cada dilluns a les 06:00 UTC, la tercera l'últim dia feiner de cada mes a les 07:30 a Nova York. Una regla és una sola línia, amb les seves parts separades per espais:

| Part | Què diu |
|---|---|
| `DTSTART` | La primera execució, amb un `TZID` (una zona IANA com ara `Europe/Brussels`, o un desplaçament com ara `UTC+5` o `GMT-3`), o en UTC acabada en `Z` |
| `RRULE` | Quan es repeteix: `FREQ` amb un `INTERVAL` d'almenys 1, i `BYDAY`, `BYHOUR`, `BYMONTHDAY`, `COUNT`, `UNTIL` … segons calgui; una o més |
| `EXRULE` | Opcional: una regla d'execucions que s'ometen |

El servidor rebutja una regla que no pot executar, i diu per què:

- cap `DTSTART`, més d'un, o un sense zona horària, i `EXDATE` o `RDATE`;
- una regla sense `INTERVAL`, `FREQ=SECONDLY`, `BYDAY` amb un número (`5MO`), o `COUNT` juntament amb `UNTIL`;
- `COUNT` per sobre de 999, un número `BYxxx` fora del seu interval (`BYHOUR` de 0 a 23, `BYSETPOS` d'1 a 366 o de -366 a -1 …), un `WKST` que no és cap dia de la setmana, un `DTSTART` o `UNTIL` que no és cap data real (`20300230`), o una part que apareix dues vegades en una regla;
- una regla que no s'activa mai: cap execució en els 50 anys posteriors al seu `DTSTART`, com ara `FREQ=HOURLY;INTERVAL=2;BYHOUR=1` des de mitjanit, que només coincideix amb hores parelles.

L'editor és un quadre de text: una rrule nova comença com a cada dia a mitjanit a la zona horària del teu navegador. Diu de seguida per què una regla es rebutjaria, i si no, mostra les seves tres properes execucions a la zona horària pròpia de la regla, o **Aquesta rrule no té cap execució per davant.** quan el seu `UNTIL` o `COUNT` ja ha passat. Una hora que un canvi d'horari d'estiu se salta s'executa quan el rellotge hi arriba (les 02:30 s'executen a les 03:30 la nit que el rellotge passa de les 02:00 a les 03:00), com fa un cron; una hora que el rellotge mostra dues vegades s'executa una vegada, la primera.

---

## El final d'una programació

A partir de la 7.8.0, una programació temporitzada per un cron o una rrule pot acabar; a **Acaba**, a la seva pestanya **Programació**, tria una opció.

| Acaba | La programació acaba |
|---|---|
| **Mai** | Mai: el valor per defecte, i totes les programacions d'abans de la 7.8.0 |
| **En una data** | A la data i l'hora triades: cap execució després |
| **Després de** … **execucions** | Quan ha iniciat aquest nombre de tasques en total, les que mostra la seva pestanya **Execucions**; el camp diu quantes fins ara |

**En acabar**, es desactiva (**Desactivar-la**, el valor per defecte) o se suprimeix (**Eliminar-la**). La tasca del sistema **Acabar programacions vençudes** aplica els finals cada minut, i una programació que arriba al seu nombre d'execucions acaba just després de l'última. El `UNTIL` o el `COUNT` propis d'una rrule continuen aplicant-se; el final s'hi afegeix.

Una programació d'una sola vegada no té final: acaba amb la seva execució. El seu interruptor **Eliminar després d'executar-se**, activat per defecte, la suprimeix després de la seva execució; desactivat, la programació es desactiva després de la seva execució i es conserva amb el seu resultat.
