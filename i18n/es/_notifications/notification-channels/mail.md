---
layout: default
title: "Correo"
parent: "Canales"
nav_order: 1
translated_from: a49cc61a5d7bcb893b5236725a1d13ae0862dbd7
---

# Correo
{: .no_toc }

Correo por un servidor SMTP, y el servidor de correo predeterminado
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Para qué sirve

Un canal de correo es un servidor de correo a través del cual envía AnsibleForms: las solicitudes de aprobación que pide un formulario, sus notificaciones de trabajos y los correos propios de la aplicación. Puede ser un servidor SMTP, o Microsoft 365 desde la 7.6.0, descrito en [Microsoft 365](microsoft-365.html). Puedes tener varios, por ejemplo uno por departamento, y un formulario elige uno nombrándolo en `channels:`. Un formulario que no nombra ningún canal de correo envía sus correos por el **predeterminado**.

---

## Qué necesitas antes

La dirección y el puerto del servidor de correo, si usa TLS, y la cuenta con la que inicia sesión, si la hay. En AnsibleForms todo esto va en una credencial: en [Conexiones > Credenciales](../credentials.html), crea una credencial **smtp** con el **Servidor de correo**, el **Puerto de correo**, **Usar TLS** y el inicio de sesión. Un relay que acepta correo sin inicio de sesión recibe una credencial smtp con **Sin inicio de sesión**: solo el servidor, el puerto y TLS, sin usuario ni contraseña.

---

## Añadirlo

En **Conexiones > Notificaciones**, **Añadir canal de notificación**, ponle un nombre como `mail-ops` y elige el tipo **Correo**. Siguen dos pasos:

- **Credenciales**: la **Credencial** que creaste, la smtp, o una de Microsoft Entra ID para enviar a través de Microsoft 365. Con Entra ID aparece también **Enviar a través de**; consulta [Microsoft 365](microsoft-365.html).
- **Remitente**: **Correo de**, la dirección desde la que los destinatarios ven llegar el correo, como `ansibleforms@example.com`.

El primer canal de correo pasa a ser el predeterminado.

---

## El canal de correo predeterminado

Un solo canal de correo a la vez es el predeterminado, marcado con una etiqueta **Predeterminado** en la lista. **Usar como predeterminado** en el menú de una fila lo pasa a otro canal, igual que el interruptor **Predeterminado** de la pestaña **Detalles** de la página de un canal.

Desde la 7.6.0, la aplicación no envía ningún correo mientras ningún canal de correo sea el predeterminado, o mientras el predeterminado esté desactivado; solo un formulario que nombra un canal de correo propio sigue enviando por ese canal. Antes de la 7.6.0, los ajustes de correo estaban en la página de configuración; la actualización los convirtió en un canal de correo predeterminado llamado `default`, con una nueva credencial smtp `mail-login` para su inicio de sesión.

---

## Canales antiguos con su propio servidor

Un canal creado antes de que las credenciales guardaran un servidor conserva en su página su propio **Servidor de correo**, **Puerto de correo** y **Usar TLS**, e inicia sesión con el usuario de su credencial. Un canal sin ninguna credencial es un relay: envía sin inicio de sesión a través del servidor de su página. En cuanto un canal nombra una credencial que tiene un servidor, el servidor escrito en el canal se olvida.

---

## Qué envía

Una solicitud de aprobación es un correo con el título y el mensaje del formulario y, desde la 7.12.0, tres botones: **Aprobar**, **Rechazar** y **Abrir el trabajo**. Aprobar y Rechazar abren la revisión del trabajo en AnsibleForms con esa opción lista; el aprobador aún confirma allí. Una notificación de trabajo es un correo con su título, su texto y un botón al trabajo; cuando un trabajo termina, el texto es la salida del trabajo. Mientras la **URL raíz pública** (**Sistema > General**, pestaña **Servidor**) esté vacía, no se envía ninguno de los dos y el registro lo indica, aunque **Enviar prueba** funciona.

---

## Como código

En un repositorio o en la semilla de configuración, un canal de correo nombra su credencial:

```yaml
controller_notifications:
  - name: mail-ops
    type: mail
    credential: smtp-login
    from_address: ansibleforms@example.com
    is_active: true          # el canal de correo predeterminado
```

En la [semilla de configuración](../seed/), la misma entrada va en `notifications:` (`notification_channels:` antes de la 7.8.0, aún leído pero obsoleto); las antiguas claves `mail_*` de `settings:` siguen funcionando, pero también están obsoletas. Consulta [Como código](../notifications/as-code.html).

---

## Probar

**Enviar prueba** pide una dirección y le envía un correo de prueba a través del canal tal como está guardado. Funciona en un canal desactivado, y si falla, el diálogo dice por qué.
