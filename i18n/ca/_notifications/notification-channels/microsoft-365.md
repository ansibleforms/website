---
layout: default
title: Microsoft 365
parent: Canals de notificació
nav_order: 1.5
translated_from: d76e2b412476b46bd58d2895e9339fc79a0da4d5
---

# Microsoft 365
{: .no_toc }

Correu per Microsoft 365 amb un registre d'aplicació, sense contrasenya
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Per què fer-lo servir

Microsoft desactiva per defecte l'inici de sessió SMTP amb usuari i contrasenya (autenticació bàsica) a Exchange Online a finals de desembre de 2026. Des de la 7.6.0 un canal de correu pot enviar per Microsoft 365 amb un registre d'aplicació: el canal anomena una credencial **Microsoft Entra ID** en lloc d'una smtp. Els canals de correu amb una credencial smtp continuen enviant com abans.

Hi ha dues maneres d'enviar, que es trien amb **Envia a través de** al pas **Credencials** del canal:

- **Microsoft Graph**, el predeterminat, envia per HTTPS a Microsoft Graph, sense SMTP. L'aplicació necessita el permís `Mail.Send`, que pots limitar a la bústia que envia. És la més senzilla.
- **SMTP (OAuth2)** envia per `smtp.office365.com` al port 587 amb STARTTLS, iniciant la sessió amb un token en lloc d'una contrasenya. L'aplicació necessita el permís `SMTP.SendAsApp`, ha d'estar registrada a Exchange, i la bústia necessita l'SMTP AUTH activat.

En tots dos casos, el **Remitent** del pas **Remitent** és la bústia en nom de la qual s'envia el correu, com ara `noreply@contoso.com`.

---

## El registre d'aplicació

Totes dues maneres comencen amb un registre d'aplicació al Microsoft Entra admin center, i una credencial que el conté:

1. **App registrations > New registration**, d'un sol tenant. Anota'n l'**Application (client) ID** i el **Directory (tenant) ID**.
2. **Certificates & secrets**: un secret de client nou (copia'n el *Value*, no l'ID), o un certificat, vegeu [Un certificat en lloc d'un secret](#a-certificate-instead-of-a-secret).
3. A AnsibleForms, a **Connexions > Credencials**, una credencial de tipus **Microsoft Entra ID** amb l'**ID del tenant** i l'**ID del client**, i **Inicia la sessió amb** a **Secret** (i llavors el valor del secret com a **Secret del client**) o a **Certificat**.
4. Al canal de correu, tria aquesta credencial i l'opció **Envia a través de**.

El token es conserva fins a cinc minuts abans que caduqui; un secret o un certificat canviat n'obté un de nou. Un núvol nacional defineix [`ENTRA_AUTHORITY_URI`](../customization/security.html#env_ENTRA_AUTHORITY_URI) per al token i [`ENTRA_GRAPH_URI`](../customization/security.html#env_ENTRA_GRAPH_URI) per a Graph.

---

## Microsoft Graph

Graph envia amb el permís d'aplicació `Mail.Send`, que permet a l'aplicació enviar com qualsevol bústia tret que Exchange ho limiti:

1. **API permissions > Add a permission > Microsoft Graph > Application permissions > Mail.Send**, i després **Grant admin consent**.
2. Per limitar l'aplicació a la bústia que envia, dona-li el permís mitjançant Exchange RBAC for Applications: treu `Mail.Send` del registre d'aplicació i, a Exchange Online PowerShell:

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

L'SMTP amb OAuth2 necessita un permís d'Exchange, l'aplicació registrada a Exchange i l'SMTP AUTH activat per a la bústia que envia:

1. Al registre d'aplicació, **API permissions > Add a permission > APIs my organization uses > Office 365 Exchange Online > Application permissions > SMTP.SendAsApp**, i després **Grant admin consent**: l'SMTP no necessita cap permís de Graph.
2. A Exchange Online PowerShell, registra l'aplicació a Exchange, dona-li la bústia i activa l'SMTP AUTH per a aquesta bústia:

```powershell
New-ServicePrincipal -AppId <client-id> -ObjectId <enterprise-app-object-id> -DisplayName "AnsibleForms mail"
Add-MailboxPermission -Identity noreply@contoso.com -User <enterprise-app-object-id> -AccessRights FullAccess
Set-CASMailbox -Identity noreply@contoso.com -SmtpClientAuthenticationDisabled $false
```

---

## Un certificat en lloc d'un secret

Una credencial Entra ID pot iniciar la sessió amb un certificat en lloc del seu secret de client, només per al correu:

1. Crea un certificat i la seva clau, per exemple:

   ```bash
   openssl req -x509 -newkey rsa:2048 -nodes -days 730 -subj "/CN=AnsibleForms mail" -keyout ansibleforms-mail.key -out ansibleforms-mail.pem
   ```

2. Puja el certificat (`ansibleforms-mail.pem`) al registre d'aplicació, a **Certificates & secrets > Certificates**.
3. A la credencial, posa **Inicia la sessió amb** a **Certificat** i enganxa el **Certificat** i la seva clau privada, la **Clau del client** (PEM, RSA, sense frase de pas). Tots dos es comproven en fer **Desa**; la clau es desa xifrada i no es torna a mostrar mai.

L'inici de sessió SSO sempre fa servir el secret de client: amb **Certificat** triat, la credencial mostra un **Secret del client** opcional per a això, així que una mateixa credencial pot servir per a l'inici de sessió i per al correu. Al [config seed](../seed/), una credencial `entraid` porta el certificat a `client_cert` i la seva clau a `client_key`, i el canal de correu pren `send_through: graph` o `send_through: smtp`.

---

## Quan Microsoft ho rebutja

**Envia una prova** al canal diu en paraules planeres què falta, i mai mostra el secret, la clau ni el token. Les causes habituals són:

- falta el permís `Mail.Send`, o no se n'ha concedit el consentiment d'administrador;
- la bústia del remitent és fora de l'abast de l'aplicació (Exchange RBAC for Applications), o no existeix;
- el secret de client o el certificat és incorrecte o ha caducat;
- l'SMTP AUTH està desactivat per a la bústia, amb **SMTP (OAuth2)**.
