---
layout: default
title: "Resumen"
nav_order: 2
translated_from: cf57ed44d8b43264c2ae84fe82597df53a21ef73
---

# Resumen
{: .no_toc }

Qué se ejecuta ahora, cómo ha ido el día y qué requiere atención
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Qué requiere atención

Estas líneas aparecen arriba en la página, solo mientras hay algo que mirar. Un clic en una de ellas abre su página:

| Línea | Aparece cuando |
|---|---|
| **Jobs terminados hoy que requieren atención** | Un trabajo de hoy terminó con un aviso |
| **Runners esperando aprobación** | Un runner o un builder pidió unirse |
| **No conectados** | Un runner o un builder activado no está conectado |
| **Repositorio con un pull fallido** | El último pull de un repositorio falló |
| **Repositorio con un push fallido** | El último push de un repositorio falló |
| **Disco casi lleno** | El disco de la carpeta de datos está lleno al 85 % o más |
| **Comprobaciones con aviso** | Una comprobación de la página [Estado](status.html) está en ámbar; una en rojo tiene su propia línea |

---

## Los trabajos de hoy

Cada grupo de abajo tiene una tarjeta con su número, y un clic en la tarjeta abre su tabla:

* **Jobs previstos para hoy**
* **Jobs en ejecución**
* **Jobs en pausa**
* **Jobs por aprobar**
* **Jobs correctos hoy**
* **Jobs fallidos hoy**

Hoy empieza a medianoche en la zona horaria de tu navegador. La página muestra los trabajos que puedes ver en **Trabajos**, y los programados solo si puedes ver las programaciones. Se actualiza cada 30 segundos, y al momento cuando cambia un trabajo, un runner o un repositorio. Las comprobaciones de la página **Estado** preguntan a otros sistemas, así que se ejecutan con menos frecuencia: al abrir la página, cada 5 minutos después, y con **Actualizar**.
