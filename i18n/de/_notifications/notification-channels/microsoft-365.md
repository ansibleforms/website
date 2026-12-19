---
layout: default
title: Microsoft 365
parent: Benachrichtigungskanäle
nav_order: 1.5
translated_from: d76e2b412476b46bd58d2895e9339fc79a0da4d5
---

# Microsoft 365
{: .no_toc }

Mail über Microsoft 365 mit einer App-Registrierung, nicht mit einem Passwort
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Wozu

Microsoft schaltet die SMTP-Anmeldung mit Benutzer und Passwort (Basic Auth) in Exchange Online Ende Dezember 2026 standardmäßig ab. Ab 7.6.0 kann ein Mailkanal stattdessen über Microsoft 365 mit einer App-Registrierung senden: der Kanal nennt **Microsoft Entra ID**-Anmeldedaten statt smtp-Anmeldedaten. Mailkanäle mit smtp-Anmeldedaten senden weiter wie bisher.

Es gibt zwei Wege zu senden, gewählt mit **Senden über** im Schritt **Anmeldedaten** des Kanals:

- **Microsoft Graph**, der Standard, sendet per HTTPS an Microsoft Graph, ohne SMTP. Die App braucht die Berechtigung `Mail.Send`, die Sie auf das sendende Postfach beschränken können. Das ist der einfachere Weg.
- **SMTP (OAuth2)** sendet über `smtp.office365.com` auf Port 587 mit STARTTLS und meldet sich mit einem Token statt eines Passworts an. Die App braucht die Berechtigung `SMTP.SendAsApp`, muss in Exchange registriert sein, und das Postfach braucht eingeschaltetes SMTP AUTH.

In beiden Fällen ist **Mail von** im Schritt **Absender** das Postfach, als das die Mail gesendet wird, etwa `noreply@contoso.com`.

---

## Die App-Registrierung

Beide Wege beginnen mit einer App-Registrierung im Microsoft Entra Admin Center und Anmeldedaten, die sie enthalten:

1. **App registrations > New registration**, Single Tenant. Notieren Sie **Application (client) ID** und **Directory (tenant) ID**.
2. **Certificates & secrets**: ein neues Client Secret (kopieren Sie seinen *Value*, nicht seine ID) oder ein Zertifikat, siehe [Ein Zertifikat statt eines Secrets](#a-certificate-instead-of-a-secret).
3. In AnsibleForms unter **Verbindungen > Anmeldedaten** Anmeldedaten vom Typ **Microsoft Entra ID** mit **Tenant ID** und **Client ID**, und **Anmelden mit** auf **Secret** (dann den Wert des Secrets als **Client Secret**) oder **Zertifikat**.
4. Am Mailkanal diese Anmeldedaten und **Senden über** wählen.

Das Token wird bis fünf Minuten vor seinem Ablauf behalten; ein geändertes Secret oder Zertifikat bekommt ein neues. Eine nationale Cloud setzt [`ENTRA_AUTHORITY_URI`](../customization/security.html#env_ENTRA_AUTHORITY_URI) für das Token und [`ENTRA_GRAPH_URI`](../customization/security.html#env_ENTRA_GRAPH_URI) für Graph.

---

## Microsoft Graph

Graph sendet mit der Anwendungsberechtigung `Mail.Send`, die der App erlaubt, als jedes Postfach zu senden, sofern Exchange sie nicht beschränkt:

1. **API permissions > Add a permission > Microsoft Graph > Application permissions > Mail.Send**, dann **Grant admin consent**.
2. Um die App auf das sendende Postfach zu beschränken, geben Sie ihr die Berechtigung stattdessen über Exchange RBAC for Applications: entfernen Sie `Mail.Send` aus der App-Registrierung und in Exchange Online PowerShell:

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

SMTP mit OAuth2 braucht eine Exchange-Berechtigung, die in Exchange registrierte App und eingeschaltetes SMTP AUTH für das sendende Postfach:

1. In der App-Registrierung **API permissions > Add a permission > APIs my organization uses > Office 365 Exchange Online > Application permissions > SMTP.SendAsApp**, dann **Grant admin consent**: SMTP braucht keine Graph-Berechtigung.
2. In Exchange Online PowerShell die App in Exchange registrieren, ihr das Postfach geben und SMTP AUTH für dieses Postfach einschalten:

```powershell
New-ServicePrincipal -AppId <client-id> -ObjectId <enterprise-app-object-id> -DisplayName "AnsibleForms mail"
Add-MailboxPermission -Identity noreply@contoso.com -User <enterprise-app-object-id> -AccessRights FullAccess
Set-CASMailbox -Identity noreply@contoso.com -SmtpClientAuthenticationDisabled $false
```

---

## Ein Zertifikat statt eines Secrets

Entra-ID-Anmeldedaten können sich statt mit ihrem Client Secret mit einem Zertifikat anmelden, nur für Mail:

1. Erstellen Sie ein Zertifikat und seinen Schlüssel, zum Beispiel:

   ```bash
   openssl req -x509 -newkey rsa:2048 -nodes -days 730 -subj "/CN=AnsibleForms mail" -keyout ansibleforms-mail.key -out ansibleforms-mail.pem
   ```

2. Laden Sie das Zertifikat (`ansibleforms-mail.pem`) in der App-Registrierung hoch, unter **Certificates & secrets > Certificates**.
3. An den Anmeldedaten **Anmelden mit** auf **Zertifikat** setzen und das **Zertifikat** und seinen privaten Schlüssel einfügen, den **Client Key** (PEM, RSA, ohne Passphrase). Beide werden beim **Speichern** geprüft; der Schlüssel wird verschlüsselt gespeichert und nie wieder angezeigt.

Die SSO-Anmeldung nutzt immer das Client Secret: mit **Zertifikat** zeigen die Anmeldedaten ein optionales **Client Secret** dafür, sodass dieselben Anmeldedaten für Anmeldung und Mail dienen können. Im [Config-Seed](../seed/) tragen `entraid`-Anmeldedaten das Zertifikat in `client_cert` und den Schlüssel in `client_key`, und der Mailkanal nimmt `send_through: graph` oder `send_through: smtp`.

---

## Wenn Microsoft ablehnt

**Test senden** am Kanal sagt in klaren Worten, was fehlt, und zeigt nie das Secret, den Schlüssel oder das Token. Die üblichen Ursachen sind:

- die Berechtigung `Mail.Send` fehlt oder ihr Admin Consent wurde nicht erteilt;
- das Absenderpostfach liegt außerhalb des Bereichs der App (Exchange RBAC for Applications) oder existiert nicht;
- das Client Secret oder das Zertifikat ist falsch oder abgelaufen;
- SMTP AUTH ist für das Postfach ausgeschaltet, mit **SMTP (OAuth2)**.
