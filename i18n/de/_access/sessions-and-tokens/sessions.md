---
layout: default
title: "Browser-Sitzungen"
parent: "Sitzungen und Tokens"
nav_order: 1
translated_from: c4da245cc6b923a1ba29a82bced988d6fd87ff32
---

# Browser-Sitzungen
{: .no_toc }

Wie eine Sitzung bestehen bleibt, wie lange sie dauert und wann eine neue Rolle sie erreicht
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Für Administratoren: was zwischen einer Anmeldung und einer Abmeldung geschieht.

---

## Wie eine Sitzung funktioniert

Eine Anmeldung, mit Passwort oder über Single Sign-on, gibt dem Browser zwei Token:

| Token | Wofür sie ist | Gilt |
|---|---|---|
| Zugriffstoken | Mit jeder Anfrage gesendet | Standardmäßig `30m` |
| Refresh-Token | Holt ein neues Paar Token, sobald das Zugriffstoken abgelaufen ist | Standardmäßig `24h`, und es funktioniert einmal |

1. Der Browser sendet sein Zugriffstoken mit jeder Anfrage.
2. Sobald dieses Token abgelaufen ist, fordert der Browser mit seinem Refresh-Token ein neues Paar an und sendet die Anfrage erneut. Der Benutzer bemerkt nichts.
3. Das neue Refresh-Token gilt wieder die volle Zeit, sodass eine verwendete Sitzung nicht endet.
4. Ein Browser, der länger wegbleibt, als das Refresh-Token gilt, kehrt zur Anmeldeseite zurück.

Die Token liegen im lokalen Speicher des Browsers: Alle Tabs teilen sich die Sitzung, und das Schließen des Browsers beendet sie nicht. **Abmelden** schon.

---

## Wie lange sie dauert

Zwei Einstellungen entscheiden darüber. Eine unter **Einstellungen > System > Sicherheit** im Tab **Token** (**Allgemein**, Tab **Authentifizierung**, bis 7.13) gespeicherte Änderung gilt ohne Neustart, für die ab dann ausgegebenen Token:

| Einstellung | Standard | Was sie entscheidet |
|---|---|---|
| [`ACCESS_TOKEN_EXPIRATION`](../customization/security.html#env_ACCESS_TOKEN_EXPIRATION) | `30m` | Wie lange ein abgefangenes Zugriffstoken verwendet werden könnte und wie schnell eine neue Rolle den Benutzer erreicht |
| [`ACCESS_TOKEN_REFRESH_EXPIRATION`](../customization/security.html#env_ACCESS_TOKEN_REFRESH_EXPIRATION) | `24h` | Wie lange ein unbenutzter Browser angemeldet bleibt |

Schreiben Sie die Einheit zur Zahl: `15m`, `8h` oder `7d`. Eine Zahl allein wird als Millisekunden gelesen.

Dies meldet zum Beispiel einen Browser nach acht Stunden ohne Verwendung ab, sodass sich Benutzer einmal pro Arbeitstag anmelden:

```bash
ACCESS_TOKEN_EXPIRATION=15m
ACCESS_TOKEN_REFRESH_EXPIRATION=8h
```

Ein Refresh-Token wird in jedem Fall nach 30 Tagen vergessen, durch die [Systemaufgabe](../jobs/system-tasks.html) **Abgelaufene Tokens entfernen**. Ein längeres `ACCESS_TOKEN_REFRESH_EXPIRATION` hält einen unbenutzten Browser daher höchstens 30 Tage angemeldet.

---

## Wann eine Rollenänderung sie erreicht

Die Rollen und Rollenoptionen einer Sitzung werden jedes Mal neu ermittelt, wenn der Browser ein neues Paar Token erhält:

| Was sich geändert hat | Wann ein angemeldeter Benutzer sie erhält |
|---|---|
| Eine Rolle, in der App oder in Git | Beim nächsten neuen Paar, also innerhalb von `ACCESS_TOKEN_EXPIRATION` |
| Die Gruppen eines lokalen Benutzers | Ebenso |
| Die Gruppen eines LDAP- oder SSO-Benutzers, in seinem Verzeichnis oder bei seinem Anbieter | Bei seiner nächsten Anmeldung, da die Gruppen dann gelesen werden |

Ein Benutzer, der nicht warten kann, meldet sich ab und wieder an. Um den Zugriff sofort zu entziehen, [beenden Sie seine Sitzungen](ending.html).
