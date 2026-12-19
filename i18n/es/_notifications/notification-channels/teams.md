---
layout: default
title: Microsoft Teams
parent: Canales de notificación
nav_order: 2.5
translated_from: 745271bd6fa254e117784569f7599d25c5d5011c
---

# Microsoft Teams
{: .no_toc }

Una tarjeta en un canal de Teams, mediante un webhook de Workflows
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Para qué sirve

Un canal de Microsoft Teams publica tarjetas en un canal de un equipo, por ejemplo el canal General del equipo de Operaciones: una ejecución nocturna de parches fallida, o una solicitud de aprobación con botones. AnsibleForms publica mediante un webhook de Workflows, una dirección secreta que Teams te da para ese canal, así que Teams nunca necesita llegar a AnsibleForms.

---

## Crear el webhook en Teams

El webhook es un workflow del canal:

1. En Teams, en el canal, abre **...** y elige **Workflows**.
2. Elige **Post to a channel when a webhook request is received**, ponle un nombre y confirma el equipo y el canal.
3. Copia la URL que muestra el workflow una vez creado.

Cada canal de Teams necesita su propio workflow: para dos canales, añade dos workflows y dos canales en AnsibleForms.

---

## Añadirlo

En **Conexiones > Notificaciones**, **Añadir canal de notificación**, ponle un nombre como `ops-teams` y elige el tipo **Microsoft Teams**. El paso **Webhook** pide una sola cosa, el **Webhook**: pega la URL que copiaste.

Cualquiera que tenga esa dirección puede publicar en tu canal, así que AnsibleForms la trata como un secreto: se guarda cifrada y no se vuelve a mostrar una vez guardada. Para cambiarla, pega una nueva.

---

## Qué publica

Cada mensaje es una Adaptive Card con su título en negrita, su texto y botones debajo:

- Una [notificación de trabajo](../notifications/jobs.html) tiene un botón, al trabajo.
- Una [solicitud de aprobación](../notifications/approvals.html) tiene, desde la 7.12.0, **Aprobar**, **Rechazar** y **Abrir el trabajo**. Aprobar y Rechazar abren la revisión del trabajo en AnsibleForms con esa opción lista; el aprobador aún confirma allí, tras iniciar sesión si hace falta. Teams no puede recoger un voto dentro de la propia tarjeta sin un bot al que Microsoft llame en una dirección pública, algo que AnsibleForms no necesita.
- Cuando se decide una etapa de aprobación, llega una breve tarjeta de seguimiento, como "Job 42: approved by maria at 10:42", con un botón al trabajo (desde la 7.12.0). Una tarjeta publicada no se puede cambiar, así que el seguimiento es como el canal se entera del resultado.

Sin **URL raíz pública** (**Sistema > General**, pestaña **Servidor**) las tarjetas no llevan botones, ya que no hay ninguna dirección a la que enlazar.

---

## Como código

En un repositorio o en el config seed, el webhook sale de una variable de entorno, así que nunca está en git:

```yaml
controller_notifications:
  - name: ops-teams
    type: teams
    webhook_url: ${TEAMS_WEBHOOK}
```

Consulta [Como código](../notifications/as-code.html).

---

## Probar

**Enviar prueba**, en la página del canal o en el menú de su fila, publica una tarjeta de prueba en el canal de Teams. La prueba usa el canal tal como está guardado, así que guarda antes tus cambios, y funciona en un canal desactivado. Si falla, el diálogo dice por qué.
