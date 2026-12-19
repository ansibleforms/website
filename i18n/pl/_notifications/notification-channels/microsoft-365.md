---
layout: default
title: Microsoft 365
parent: Kanały powiadomień
nav_order: 1.5
translated_from: d76e2b412476b46bd58d2895e9339fc79a0da4d5
---

# Microsoft 365
{: .no_toc }

Poczta przez Microsoft 365 z rejestracją aplikacji, nie z hasłem
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Dlaczego warto

Microsoft domyślnie wyłącza w Exchange Online logowanie SMTP użytkownikiem i hasłem (basic auth) z końcem grudnia 2026. Od 7.6.0 kanał pocztowy może zamiast tego wysyłać przez Microsoft 365 z rejestracją aplikacji: kanał wskazuje poświadczenie **Microsoft Entra ID** zamiast poświadczenia smtp. Kanały pocztowe z poświadczeniem smtp wysyłają dalej jak dotąd.

Są dwa sposoby wysyłania, wybierane polem **Wysyłaj przez** w kroku **Poświadczenia** kanału:

- **Microsoft Graph**, domyślny, wysyła przez HTTPS do Microsoft Graph, bez SMTP. Aplikacja potrzebuje uprawnienia `Mail.Send`, które możesz ograniczyć do skrzynki nadawcy. To prostszy sposób.
- **SMTP (OAuth2)** wysyła przez `smtp.office365.com` na porcie 587 ze STARTTLS, logując się tokenem zamiast hasła. Aplikacja potrzebuje uprawnienia `SMTP.SendAsApp`, musi być zarejestrowana w Exchange, a skrzynka musi mieć włączone SMTP AUTH.

W obu przypadkach pole **Nadawca** w kroku **Nadawca** to skrzynka, w imieniu której wysyłana jest poczta, na przykład `noreply@contoso.com`.

---

## Rejestracja aplikacji

Oba sposoby zaczynają się od rejestracji aplikacji w centrum administracyjnym Microsoft Entra i poświadczenia, które ją przechowuje:

1. **App registrations > New registration**, single tenant. Zanotuj jej **Application (client) ID** i **Directory (tenant) ID**.
2. **Certificates & secrets**: nowy client secret (skopiuj jego *Value*, nie ID) albo certyfikat, zobacz [Certyfikat zamiast sekretu](#a-certificate-instead-of-a-secret).
3. W AnsibleForms, w **Połączenia > Poświadczenia**, poświadczenie typu **Microsoft Entra ID** z **Tenant ID** i **Client ID** oraz **Logowanie za pomocą** ustawionym na **Sekret** (wtedy wartość sekretu jako **Client secret**) lub **Certyfikat**.
4. W kanale pocztowym wybierz to poświadczenie i **Wysyłaj przez**.

Token jest przechowywany do pięciu minut przed wygaśnięciem; zmieniony sekret lub certyfikat dostaje nowy. Chmura krajowa ustawia [`ENTRA_AUTHORITY_URI`](../customization/security.html#env_ENTRA_AUTHORITY_URI) dla tokenu i [`ENTRA_GRAPH_URI`](../customization/security.html#env_ENTRA_GRAPH_URI) dla Graph.

---

## Microsoft Graph

Graph wysyła z uprawnieniem aplikacji `Mail.Send`, które pozwala aplikacji wysyłać jako dowolna skrzynka, chyba że Exchange to ogranicza:

1. **API permissions > Add a permission > Microsoft Graph > Application permissions > Mail.Send**, potem **Grant admin consent**.
2. Aby ograniczyć aplikację do skrzynki nadawcy, nadaj jej to uprawnienie zamiast tego przez Exchange RBAC for Applications: usuń `Mail.Send` z rejestracji aplikacji i w Exchange Online PowerShell wykonaj:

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

SMTP z OAuth2 wymaga uprawnienia Exchange, aplikacji zarejestrowanej w Exchange i SMTP AUTH włączonego dla skrzynki nadawcy:

1. W rejestracji aplikacji **API permissions > Add a permission > APIs my organization uses > Office 365 Exchange Online > Application permissions > SMTP.SendAsApp**, potem **Grant admin consent**: SMTP nie potrzebuje żadnego uprawnienia Graph.
2. W Exchange Online PowerShell zarejestruj aplikację w Exchange, daj jej dostęp do skrzynki i włącz SMTP AUTH dla tej skrzynki:

```powershell
New-ServicePrincipal -AppId <client-id> -ObjectId <enterprise-app-object-id> -DisplayName "AnsibleForms mail"
Add-MailboxPermission -Identity noreply@contoso.com -User <enterprise-app-object-id> -AccessRights FullAccess
Set-CASMailbox -Identity noreply@contoso.com -SmtpClientAuthenticationDisabled $false
```

---

## Certyfikat zamiast sekretu

Poświadczenie Entra ID może logować się certyfikatem zamiast client secret, tylko na potrzeby poczty:

1. Utwórz certyfikat i jego klucz, na przykład:

   ```bash
   openssl req -x509 -newkey rsa:2048 -nodes -days 730 -subj "/CN=AnsibleForms mail" -keyout ansibleforms-mail.key -out ansibleforms-mail.pem
   ```

2. Prześlij certyfikat (`ansibleforms-mail.pem`) do rejestracji aplikacji, w **Certificates & secrets > Certificates**.
3. W poświadczeniu ustaw **Logowanie za pomocą** na **Certyfikat** i wklej **Certyfikat** oraz jego klucz prywatny, **Klucz klienta** (PEM, RSA, bez hasła klucza). Oba są sprawdzane przy **Zapisz**; klucz jest przechowywany zaszyfrowany i nigdy więcej nie jest pokazywany.

Logowanie SSO zawsze używa client secret: przy wybranym **Certyfikat** poświadczenie pokazuje do tego opcjonalne pole **Client secret**, więc jedno poświadczenie może służyć i do logowania, i do poczty. W [config seed](../seed/) poświadczenie `entraid` niesie certyfikat w `client_cert`, a jego klucz w `client_key`, a kanał pocztowy przyjmuje `send_through: graph` lub `send_through: smtp`.

---

## Gdy Microsoft odmawia

**Wyślij test** w kanale mówi prostymi słowami, czego brakuje, i nigdy nie pokazuje sekretu, klucza ani tokenu. Typowe przyczyny to:

- brakuje uprawnienia `Mail.Send` lub nie udzielono dla niego zgody administratora;
- skrzynka nadawcy jest poza zakresem aplikacji (Exchange RBAC for Applications) lub nie istnieje;
- client secret lub certyfikat jest błędny albo wygasł;
- SMTP AUTH jest wyłączone dla skrzynki, przy **SMTP (OAuth2)**.
