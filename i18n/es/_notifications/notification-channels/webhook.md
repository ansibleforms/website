---
layout: default
title: "Webhook"
parent: "Canales"
nav_order: 6
translated_from: f2cd59a946033af4dd8221a4979b930cf45fd83e
---

# Webhook
{: .no_toc }

Una petición JSON a cualquier endpoint HTTP, desde una plantilla
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Para qué sirve

Un canal webhook envía una petición JSON a cualquier dirección web: una herramienta de tickets, un chat que no es Slack ni Teams, o un script propio. Tú decides cómo es el JSON con una plantilla, así que el lado receptor recibe los campos que espera. Un formulario de parches nocturnos puede abrir un ticket en tu service desk cuando su ejecución falla, nombrando un canal webhook en sus notificaciones.

---

## Añadirlo

En **Conexiones > Notificaciones**, **Añadir canal de notificación**, ponle un nombre como `servicedesk` y elige el tipo **Webhook**. Siguen tres pasos:

- **Credenciales**: el **Token bearer**, una credencial **api** de [Conexiones > Credenciales](../credentials.html) cuya contraseña se envía como `Authorization: Bearer <password>`. Déjalo vacío cuando el endpoint no necesita token.
- **Endpoint**: la **Url** a la que va la petición, el **Método**, `POST` por defecto o `PUT`, y **Comprobar el certificado TLS**, activado por defecto. Desactiva la comprobación solo para un endpoint con un certificado autofirmado.
- **Contenido**: **Cabeceras** adicionales como un objeto JSON, como `{ "X-Source": "ansibleforms" }`, y el **Contenido**, la plantilla JSON del cuerpo. Deja el contenido vacío para enviar el predeterminado que se muestra abajo.

El endpoint tiene 10 segundos para responder con un estado de éxito; si no, el registro indica por qué falló, y la solicitud no se vuelve a enviar.

---

## La plantilla

{% raw %}
El contenido es JSON con marcadores entre llaves dobles, que se rellenan para cada mensaje:

- `{{title}}` y `{{text}}`: el título y el texto de la notificación.
- `{{status}}` y `{{event}}`: el estado del trabajo, como `failed`, y el evento, como `approval`.
- `{{statusMessage}}`: por qué el trabajo [requiere atención](../jobs/statuses.html#a-job-that-needs-attention) cuando su estado es `warning`; vacío en otro caso (desde la 7.8.0).
- `{{jobId}}`, `{{form}}` y `{{user}}`: el id del trabajo, su formulario y el usuario que lo lanzó.
- `{{link}}`: el enlace al trabajo.
- `{{approveLink}}` y `{{rejectLink}}`: para una solicitud de aprobación, los [enlaces Aprobar y Rechazar](../notifications/approvals.html#deciding-from-the-message); vacíos en otro caso (desde la 7.12.0).

Un marcador que ocupa una cadena JSON entera, como `"{{text}}"`, se sustituye por el valor como JSON. Dentro de una cadena más larga, su texto se escapa para JSON. Un marcador que la aplicación no conoce se deja tal cual. Un contenido vacío envía esta plantilla:

```json
{
  "title": "{{title}}",
  "text": "{{text}}",
  "status": "{{status}}",
  "event": "{{event}}",
  "job": { "id": "{{jobId}}", "form": "{{form}}", "user": "{{user}}" },
  "link": "{{link}}"
}
```
{% endraw %}

---

## Como código

En un repositorio o en la semilla de configuración, el canal nombra su credencial:

```yaml
controller_notifications:
  - name: servicedesk
    type: webhook
    url: https://servicedesk.example.com/api/tickets
    method: POST
    token_credential: servicedesk-token
```

Consulta [Como código](../notifications/as-code.html).

---

## Probar

**Enviar prueba**, en la página del canal o en el menú de su fila, envía una petición de prueba al endpoint. La prueba usa el canal tal como está guardado, así que guarda antes tus cambios, y funciona en un canal desactivado. Si falla, el diálogo dice por qué.
