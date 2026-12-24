---
layout: default
title: "Recursos"
nav_order: 4
translated_from: e789236997fd4e8fbc98a4a5aac6cef7e023ff63
---

# Recursos
{: .no_toc }

La CPU, la memoria y el disco que usa el servidor
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Las tarjetas

El servidor se mide cada 5 segundos, y la página lo sigue:

| Tarjeta | Qué muestra |
|---|---|
| **CPU** | Cuánto de sus núcleos usa el servidor, ahora y en los últimos 10 minutos |
| **Memoria** | La memoria en uso, ahora y en los últimos 10 minutos; la caché de archivos del sistema no cuenta |
| **Disco** | Cómo de lleno está el disco de la carpeta de datos, el que contiene [`BACKUP_PATH`](../customization/paths.html#env_BACKUP_PATH), y cuánto queda libre |

Una tarjeta se marca como **Alto** a partir del 85 % y **Muy alto** a partir del 95 %.

---

## Qué se mide

En un contenedor con su propio límite de CPU o de memoria, el uso se mide respecto a ese límite, y sin límite respecto a toda la máquina. Con varios nodos controladores, la página muestra el nodo que responde.
