---
layout: default
title: "Último uso y ejecuciones"
parent: "Trabajos almacenados"
nav_order: 3
translated_from: 6fb75afa213169f189dbf21109b9ff674ce335e5
---

# Último uso y ejecuciones
{: .no_toc }

Cuándo se usó por última vez un trabajo almacenado, y los trabajos lanzados desde él
{: .fs-6 .fw-300 }

---

Para quien mantiene la lista en orden: qué trabajos almacenados siguen en uso.

Desde la 7.7.0 un trabajo almacenado registra su último uso y los trabajos lanzados desde él, para saber cuáles siguen en uso.

Estos lanzamientos cuentan como un uso de un trabajo almacenado:

| Lanzamiento | Cuándo cuenta |
|---|---|
| El formulario abierto desde él (**Abrir en el formulario**), o rellenado con **Cargar desde almacén** | Cuando se lanza el trabajo |
| **Ejecutar más tarde** desde ese formulario | Cuando se dispara la ejecución planificada, no cuando se planifica |
| Un **relanzamiento** de un trabajo lanzado desde él | Cuando empieza el relanzamiento, con los mismos valores o con otros |
| `launch_job` o `plan_job` de MCP con él | Igual que arriba |

Las ejecuciones de una programación nunca cuentan, ni siquiera las de una creada desde un trabajo almacenado: una programación guarda su propia copia de los valores. Un lanzamiento solo cuenta si el usuario puede ver el trabajo almacenado; uno eliminado u ocultado desde entonces se omite y el trabajo se ejecuta igualmente.

La página del trabajo indica el trabajo almacenado desde el que se lanzó, con un enlace, cuando puedes verlo. La pestaña **Ejecuciones** de la página del trabajo almacenado lista los trabajos lanzados desde él que puedes ver, con su estado, inicio, fin y duración.
