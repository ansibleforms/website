---
layout: default
title: "Recursos"
nav_order: 4
translated_from: ad74fca748b99897dac1115aa617bda76a16b406
---

# Recursos
{: .no_toc }

La CPU, la memòria i el disc que fa servir el servidor
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Les targetes

El servidor es mesura cada 5 segons, i la pàgina el segueix:

| Targeta | Què mostra |
|---|---|
| **CPU** | Quina part dels seus nuclis fa servir el servidor, ara i en els últims 10 minuts |
| **Memòria** | La memòria en ús, ara i en els últims 10 minuts; la memòria cau de fitxers del sistema no compta |
| **Disc** | Com de ple és el disc de la carpeta de dades, el que conté [`BACKUP_PATH`](../customization/paths.html#env_BACKUP_PATH), i què queda lliure |

Una targeta es marca com a **Alt** a partir del 85% i **Molt alt** a partir del 95%.

---

## Què es mesura

En un contenidor amb un límit propi de CPU o de memòria, l'ús es mesura respecte d'aquest límit, i sense límit respecte de tota la màquina. Amb diversos nodes controladors, la pàgina mostra el node que respon.
