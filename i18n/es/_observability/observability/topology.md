---
layout: default
title: "Topología"
nav_order: 4
translated_from: c6ec644e937714e068b3512b53e69d795f0d2cf7
---

# Topología
{: .no_toc }

Los nodos controladores, los runners y los builders, y cómo está conectado cada uno
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## El grafo

Los nodos controladores están a la izquierda, los builders a la derecha y los runners debajo de ellos. La línea hacia cada uno es continua mientras está conectado y discontinua cuando no lo está. El grafo se arrastra, se amplía y se abre a pantalla completa. Se actualiza cada 10 segundos, y **Actualizar** vuelve a preguntar a cada runner. El cuadro de búsqueda deja los runners y los builders cuya tarjeta contiene el texto, como un nombre o un estado.

---

## Los detalles de una tarjeta

Un clic en una tarjeta muestra lo que se sabe de ella:

* Su estado, y el motivo cuando no está conectado
* Su versión, marcada cuando es más antigua que la del controlador
* Los trabajos que ejecuta ahora
* **Activado** para un runner o un builder, que lo activa o desactiva al instante; uno declarado en la [semilla de configuración](../seed/) se cambia allí
* **Probar conexión** y un botón a su página, para un usuario que pueda abrir esa página

Un runner o un builder que espera aprobación se aprueba o se rechaza allí, por un usuario que pueda hacerlo.

---

## Añadir un runner o un builder

Un admin puede añadir un runner desde esta página, y un usuario con la opción de rol `manageBuilders` un builder. Desde la 7.14.0 este último también necesita acceso a la configuración de conexiones (`showConnectionsSettings`). Los diálogos son los de **Configuración > Conexiones**.
