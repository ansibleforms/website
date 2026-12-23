---
layout: default
title: "API-Token"
parent: "Sitzungen und Tokens"
nav_order: 2
translated_from: 130e30fa23b75fc1d1ecb6446aa7b8e172ac40fd
---

# API-Token
{: .no_toc }

Wer eines erstellen darf, wie lange es gilt und wessen Rollen es hat
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Für Administratoren: Entscheiden Sie, welche Benutzer API-Token erstellen dürfen, und behalten Sie diese im Blick. Wie ein Benutzer eines erstellt, steht unter [API-Token](../profile/api-token.html).

---

## Wer eines erstellen darf

Zwei [Rollenoptionen](../repositories/role-options.html) entscheiden darüber. Ab 7.7.0 haben Admins `allowApiTokens`, sofern keine ihrer Rollen es ausschaltet; alle anderen brauchen eine Rolle, die es gibt:

| Rollenoption | Was sie erlaubt |
|---|---|
| `allowApiTokens` | API-Token, die eine Anzahl von Tagen gelten |
| `extendedTokenExpiration` | Zusammen mit ihr auch Token, die nie ablaufen |

Geben Sie sie nur Rollen, die die API aus Skripten brauchen, etwa einer Rolle für die Automatisierung:

```yaml
controller_roles:
  - name: automation
    groups:
      - local/automation
    options:
      allowApiTokens: true
```

Ein Admin kann kein Token für jemand anderen erstellen: Ein Token wird immer von seinem eigenen Benutzer erstellt. Legen Sie für eine Pipeline einen eigenen lokalen Benutzer an, nur mit den Rollen, die sie braucht, und melden Sie sich als dieser Benutzer an, um das Token zu erstellen.

---

## Wie lange es gilt

Der Benutzer wählt die Tage, bis zu [`API_TOKEN_MAX_DAYS`](../customization/security.html#env_API_TOKEN_MAX_DAYS) (standardmäßig `90`); eine längere Anforderung wird darauf gekürzt.

Ein Token, das nie abläuft, gilt 50 Jahre und lässt sich wie jedes andere beenden. `API_TOKEN_MAX_DAYS` zu senken verkürzt die bereits erstellten Token nicht: Widerrufen Sie die, die zu lange gelten.

---

## Was seine Erstellung schützt

Ein API-Token überlebt die Sitzung, aus der es erstellt wird, daher verlangt seine Erstellung mehr, als nur angemeldet zu sein:

| Regel | Warum |
|---|---|
| Ein lokaler oder LDAP-Benutzer gibt sein Passwort erneut ein; ein SSO-Benutzer meldet sich erneut beim Anbieter an, höchstens 10 Minuten vorher | Aus einem offen gelassenen Browser lässt sich kein Token für Monate machen |
| Ein API-Token kann kein weiteres erstellen | Ein Token kann sich nicht selbst überleben |
| Das Token wird einmal angezeigt | AnsibleForms kann es nicht noch einmal anzeigen: Ein verlorenes Token wird widerrufen und ein neues erstellt |

---

## Wessen Rollen es hat

Ein API-Token handelt als sein Benutzer, mit den Rollen, die dieser Benutzer jetzt hat, nicht mit denen vom Tag seiner Erstellung. Eine Änderung erreicht es innerhalb von 30 Sekunden:

- **Eine Rolle**, in der App oder in Git geändert.
- **Die Gruppen eines lokalen Benutzers**, wie ein Admin sie setzt.
- **Die Gruppen eines LDAP- oder SSO-Benutzers**, wie seine letzte Anmeldung sie festgehalten hat. Eine im Verzeichnis geänderte Gruppe erreicht das Token, wenn sich der Benutzer erneut anmeldet.

Was ein Skript damit tut, wird unter dem Namen des Benutzers auditiert. Es wird nicht gebeten, den [Haftungsausschluss](../disclaimer.html) zu akzeptieren.

---

## Sehen, wer eines hat

Der Tab **API-Token** der Seite eines Benutzers, unter **Einstellungen > Zugriff > Benutzer**, listet seine Token auf und zeigt, wann jedes erstellt wurde, abläuft und zuletzt verwendet wurde. Ein lange nicht verwendetes Token ist ein guter Kandidat zum Widerrufen, mit **Widerrufen** im Menü seiner Zeile.
