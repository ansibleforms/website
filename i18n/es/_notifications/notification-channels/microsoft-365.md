---
layout: default
title: Microsoft 365
parent: Canales de notificación
nav_order: 1.5
translated_from: d76e2b412476b46bd58d2895e9339fc79a0da4d5
---

# Microsoft 365
{: .no_toc }

Correo por Microsoft 365 con un registro de aplicación, sin contraseña
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Por qué usarlo

Microsoft desactiva por defecto el inicio de sesión SMTP con usuario y contraseña (basic auth) en Exchange Online a finales de diciembre de 2026. Desde la 7.6.0 un canal de correo puede enviar a través de Microsoft 365 con un registro de aplicación en su lugar: el canal nombra una credencial **Microsoft Entra ID** en lugar de una smtp. Los canales de correo con una credencial smtp siguen enviando como antes.

Hay dos formas de enviar, que se eligen con **Enviar a través de** en el paso **Credenciales** del canal:

- **Microsoft Graph**, la predeterminada, envía por HTTPS a Microsoft Graph, sin SMTP. La aplicación necesita el permiso `Mail.Send`, que puedes limitar al buzón remitente. Es la más sencilla.
- **SMTP (OAuth2)** envía a través de `smtp.office365.com` en el puerto 587 con STARTTLS, iniciando sesión con un token en lugar de una contraseña. La aplicación necesita el permiso `SMTP.SendAsApp`, debe estar registrada en Exchange, y el buzón necesita SMTP AUTH activado.

En ambos casos, **Correo de** en el paso **Remitente** es el buzón como el que se envía el correo, como `noreply@contoso.com`.

---

## El registro de aplicación

Ambas formas empiezan con un registro de aplicación en el Microsoft Entra admin center, y una credencial que lo contiene:

1. **App registrations > New registration**, de un solo inquilino. Anota su **Application (client) ID** y su **Directory (tenant) ID**.
2. **Certificates & secrets**: un nuevo secreto de cliente (copia su *Value*, no su ID), o un certificado, consulta [Un certificado en lugar de un secreto](#a-certificate-instead-of-a-secret).
3. En AnsibleForms, en **Conexiones > Credenciales**, una credencial de tipo **Microsoft Entra ID** con el **ID de inquilino** y el **ID de cliente**, e **Iniciar sesión con** en **Secreto** (y después el valor del secreto como **Secreto de cliente**) o en **Certificado**.
4. En el canal de correo, elige esa credencial y el **Enviar a través de**.

El token se conserva hasta cinco minutos antes de que caduque; un secreto o un certificado cambiado obtiene uno nuevo. Una nube nacional define [`ENTRA_AUTHORITY_URI`](../customization/security.html#env_ENTRA_AUTHORITY_URI) para el token y [`ENTRA_GRAPH_URI`](../customization/security.html#env_ENTRA_GRAPH_URI) para Graph.

---

## Microsoft Graph

Graph envía con el permiso de aplicación `Mail.Send`, con el que la aplicación puede enviar como cualquier buzón salvo que Exchange lo limite:

1. **API permissions > Add a permission > Microsoft Graph > Application permissions > Mail.Send**, y después **Grant admin consent**.
2. Para limitar la aplicación al buzón remitente, dale el permiso mediante Exchange RBAC for Applications en su lugar: quita `Mail.Send` del registro de aplicación y, en Exchange Online PowerShell:

```powershell
# the ObjectId is the one of the Enterprise application (service principal), not of the app registration
New-ServicePrincipal -AppId <client-id> -ObjectId <enterprise-app-object-id> -DisplayName "AnsibleForms mail"
New-ManagementScope -Name "AnsibleForms mail" -RecipientRestrictionFilter "PrimarySmtpAddress -eq 'noreply@contoso.com'"
New-ManagementRoleAssignment -App <client-id> -Role "Application Mail.Send" -CustomResourceScope "AnsibleForms mail"
# check: InScope is True for the sender, False for another mailbox
Test-ServicePrincipalAuthorization -Identity <client-id> -Resource noreply@contoso.com
```

---

## SMTP (OAuth2)

SMTP con OAuth2 necesita un permiso de Exchange, la aplicación registrada en Exchange y SMTP AUTH activado para el buzón remitente:

1. En el registro de aplicación, **API permissions > Add a permission > APIs my organization uses > Office 365 Exchange Online > Application permissions > SMTP.SendAsApp**, y después **Grant admin consent**: SMTP no necesita ningún permiso de Graph.
2. En Exchange Online PowerShell, registra la aplicación en Exchange, dale el buzón y activa SMTP AUTH para ese buzón:

```powershell
New-ServicePrincipal -AppId <client-id> -ObjectId <enterprise-app-object-id> -DisplayName "AnsibleForms mail"
Add-MailboxPermission -Identity noreply@contoso.com -User <enterprise-app-object-id> -AccessRights FullAccess
Set-CASMailbox -Identity noreply@contoso.com -SmtpClientAuthenticationDisabled $false
```

---

## Un certificado en lugar de un secreto

Una credencial Entra ID puede iniciar sesión con un certificado en lugar de su secreto de cliente, solo para el correo:

1. Crea un certificado y su clave, por ejemplo:

   ```bash
   openssl req -x509 -newkey rsa:2048 -nodes -days 730 -subj "/CN=AnsibleForms mail" -keyout ansibleforms-mail.key -out ansibleforms-mail.pem
   ```

2. Sube el certificado (`ansibleforms-mail.pem`) al registro de aplicación, en **Certificates & secrets > Certificates**.
3. En la credencial, pon **Iniciar sesión con** en **Certificado** y pega el **Certificado** y su clave privada, la **Clave de cliente** (PEM, RSA, sin frase de contraseña). Ambos se comprueban al pulsar **Guardar**; la clave se guarda cifrada y no se vuelve a mostrar.

El inicio de sesión SSO siempre usa el secreto de cliente: con **Certificado** elegido, la credencial muestra un **Secreto de cliente** opcional para ello, así que una misma credencial puede servir para el inicio de sesión y para el correo. En la [semilla de configuración](../seed/), una credencial `entraid` lleva el certificado en `client_cert` y su clave en `client_key`, y el canal de correo toma `send_through: graph` o `send_through: smtp`.

---

## Cuando Microsoft rechaza

**Enviar prueba** en el canal dice con palabras claras qué falta, y nunca muestra el secreto, la clave ni el token. Las causas habituales son:

- falta el permiso `Mail.Send`, o no se concedió su consentimiento de administrador;
- el buzón remitente está fuera del ámbito de la aplicación (Exchange RBAC for Applications), o no existe;
- el secreto de cliente o el certificado es incorrecto o ha caducado;
- SMTP AUTH está desactivado para el buzón, con **SMTP (OAuth2)**.
