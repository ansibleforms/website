---
layout: default
title: "Recursos"
nav_order: 7
translated_from: 9c6d9a72b982f205e70143c3009dfb767ccd4318
---

# Recursos
{: .no_toc }

La CPU, la memoria, las peticiones y el espacio en disco que usa el servidor
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Desde la 7.14.0 los recursos son cuatro páginas, cada una con el uso actual y un historial de 90 días. En la 7.13 eran una sola página, solo con los últimos 10 minutos. El [período, el gráfico y la tabla](./#the-period) funcionan igual en todas ellas.

---

## Cómputo

La CPU del servidor, medida cada 5 segundos. El historial la conserva por horas:

| Tarjeta | Qué muestra |
|---|---|
| **CPU ahora** | Cuánto de sus núcleos usa el servidor ahora, y la parte del propio AnsibleForms. Su tooltip tiene el hilo principal, la carga y desde cuándo se ejecuta AnsibleForms |
| **CPU media** | La media del período |
| **CPU máxima** | El minuto con más carga del período |
| **Tiempo > 90 %** | Cuánto tiempo estuvo la CPU así de ocupada |

El hilo principal responde a todas las peticiones: cuando está cerca del 100 %, AnsibleForms va lento por muchos núcleos que haya libres.

En el gráfico, la parte azul de una barra es la media y la parte gris llega hasta el máximo. La tabla tiene una fila para cada hora, o para cada nodo cuando hay varios.

---

## Memoria

La memoria del servidor, medida y conservada igual que la CPU. La caché de archivos del sistema no cuenta como usada:

| Tarjeta | Qué muestra |
|---|---|
| **Memoria ahora** | La memoria en uso, sobre el total. Su tooltip tiene la parte de AnsibleForms, su heap de JavaScript y la swap |
| **Memoria media** | La media del período |
| **Memoria máxima** | El minuto del período con más memoria en uso |
| **Parte AnsibleForms** | La parte de la memoria del servidor que ocupa AnsibleForms |

El heap tiene un límite propio, y AnsibleForms se detiene cuando está lleno. El gráfico y la tabla son los de **Cómputo**.

---

## Red

Las peticiones HTTP que recibe y hace el servidor. La base de datos, LDAP y el correo por SMTP no son HTTP, así que no cuentan:

| Tarjeta | Qué muestra |
|---|---|
| **Peticiones entrantes** | Las peticiones que recibe AnsibleForms, como las de un navegador o un script, y cuántas por minuto ahora |
| **Peticiones salientes** | Las que hace AnsibleForms, como a un runner, un almacén de secretos o un canal de notificación |
| **Peticiones fallidas** | Las entrantes que el servidor respondió con un error propio (500 o más), y las salientes rechazadas (400 o más) o sin respuesta |
| **Respuesta media** | Cuánto tardó el servidor en responder una petición entrante, y la más lenta |

La tabla tiene una fila para cada hora y ruta, o host para una petición saliente, con sus peticiones, las fallidas y la duración media. Los ids de una ruta aparecen como `:id`, y la query de una dirección no se guarda nunca. La tabla contiene las últimas 5000 filas del período.

---

## Almacenamiento

El disco de la carpeta de datos, el que contiene [`BACKUP_PATH`](../customization/paths.html#env_BACKUP_PATH), y el tamaño de cada carpeta persistente:

| Tarjeta | Qué muestra |
|---|---|
| **Espacio total en disco** | El tamaño del disco |
| **Espacio usado** | Lo que está en uso en él, sea por lo que sea |
| **Espacio libre** | Lo que queda |
| **Todas las carpetas** | Lo que ocupan juntas las carpetas persistentes |

El gráfico muestra cómo de lleno estaba el disco cada día, y un clic en un día muestra las tarjetas y las carpetas de ese día. Cada tarjeta se compara con el último día medido antes.

La tabla tiene una fila para cada carpeta, con su tamaño, su parte del disco, sus archivos y cuándo cambió uno por última vez. Las carpetas se vuelven a medir al abrir la página, cada 5 minutos como máximo, y con **Actualizar**.

---

## Qué se mide

En un contenedor con su propio límite de CPU o de memoria, el uso se mide respecto a ese límite, y sin límite respecto a toda la máquina. La CPU, la memoria y el disco se marcan como **Alto** a partir del 85 % y **Muy alto** a partir del 95 %.

Con varios nodos controladores, lo que se dice de ahora es del nodo que responde. El historial de **Cómputo**, **Memoria** y **Red** tiene todos los nodos.
