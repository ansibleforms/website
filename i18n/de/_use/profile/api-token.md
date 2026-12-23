---
layout: default
title: "API-Token"
parent: "Ihr Profil"
nav_order: 5
translated_from: a7f705bc4c79250d395f5b3b2ccd777a9a877a94
---

# API-Token
{: .no_toc }

Ein Token für Skripte und KI-Agenten erstellen
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Wer eines erstellen kann

Ein langlebiges Token lässt Skripte die API ohne Ihr Passwort aufrufen. Ab 7.3.0 braucht es die Rollenoption `allowApiTokens`, die Admins ab 7.7.0 standardmäßig haben:

```yaml
controller_roles:
  - name: automation
    groups:
      - local/automation
    options:
      allowApiTokens: true
      extendedTokenExpiration: true   # also tokens that never expire
```

Bis 7.2.0 gab es nur die Option `extendedTokenExpiration`. Eine Rolle aus der Zeit vor 7.3.0, die nur diese Option setzt, erhält `allowApiTokens`, sodass sie ihre Tokens behält; mit beiden lässt sich auch ein Token erstellen, das nie abläuft. Siehe [Rollenoptionen](../repositories/role-options.html).

---

## Ein Token erstellen

**Neues Token** in der Titelzeile von **Profil > API-Token** öffnet einen Wizard mit drei Schritten:

1. **Details**: ein Name, damit Sie das Token in der Liste wiedererkennen, und wie lange es gültig bleibt. Zur Wahl stehen 30, 90, 180 oder 365 Tage bis [`API_TOKEN_MAX_DAYS`](../customization/security.html#env_API_TOKEN_MAX_DAYS) (standardmäßig 90), dieses Maximum selbst und, mit `extendedTokenExpiration`, **Läuft nie ab**. Wählen Sie die kürzeste Zeit, die Ihr Skript braucht.
2. **Bestätigen**: Ein lokales oder LDAP-Konto gibt sein Passwort ein, das nicht im Token gespeichert wird. Ein Konto von Microsoft Entra ID oder OIDC hat hier kein Passwort: Sie melden sich erneut beim Anbieter an, höchstens 10 Minuten, bevor das Token erstellt wird.
3. **Kopieren**: das Token, **nur einmal** angezeigt. Kopieren Sie es mit **Kopieren** und bewahren Sie es so sicher auf wie ein Passwort.

Senden Sie das Token im Header `Authorization` jedes API-Aufrufs:

```bash
curl -H "Authorization: Bearer $TOKEN" https://af.example.com/api/v2/job
```

Ein API-Token kann kein weiteres erstellen. Ein Token hat Ihre Rollen, wie sie jetzt sind, nicht, wie sie beim Erstellen waren. Eine in Ihrem Verzeichnis oder bei Ihrem Identitätsanbieter geänderte Gruppe erreicht es, wenn Sie sich wieder anmelden.

---

## Ihre Tokens

Die Tokens, die Sie erstellt haben, werden mit ihrem Namen aufgelistet und damit, wann jedes erstellt wurde, abläuft und zuletzt verwendet wurde; **Widerrufen** im Menü einer Zeile beendet eines, über der Liste die ausgewählten. Ein Admin sieht und widerruft sie auch auf Ihrer Seite unter **Einstellungen > Zugriff > Benutzer**. Ein Token endet mit seinem Ablauf, oder früher:

- durch **einen Widerruf** aus der Liste;
- durch **eine Abmeldung mit dem Token** (`POST /api/v2/auth/logout` mit dem Token im Header `Authorization`), die nur dieses Token beendet;
- durch **eine Passwortänderung**, die jedes vorher erstellte Token und jede Sitzung Ihres Kontos beendet, und durch eine Sperrung Ihres Kontos.

Ein Token, das nie abläuft, endet in diesen Fällen trotzdem. Ein Skript kann auch selbst ein Token über die Login-API und ihren Parameter `expiryDays` anfordern (`POST /api/v2/auth/login?expiryDays=90` oder `expiryDays=never`); ein längeres `expiryDays` wird auf `API_TOKEN_MAX_DAYS` gekürzt. Fügen Sie `&name=` hinzu, um dem Token in der Liste einen Namen zu geben.
