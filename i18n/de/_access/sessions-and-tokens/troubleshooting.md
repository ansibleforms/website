---
layout: default
title: "Fehlerbehebung"
parent: "Sitzungen und Tokens"
nav_order: 5
translated_from: b3ff6e7c36acadb3a2a20dbcb1d5de4a71d68f89
---

# Fehlerbehebung
{: .no_toc }

Zu früh abgemeldete Benutzer und Skripte, die 401 als Antwort erhalten
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Für Administratoren: Gehen Sie von dem aus, was der Benutzer oder das Skript sieht.

---

## Benutzer werden zu früh abgemeldet

| Wann es geschieht | Warum | Was zu tun ist |
|---|---|---|
| Nach jedem Neustart | `ACCESS_TOKEN_SECRET` ist nicht gesetzt, daher erzeugt jeder Start einen neuen Schlüssel | [Setzen Sie es](signing-key.html#setting-it) |
| Nach einer Nacht oder einem Wochenende | Der Browser war länger unbenutzt, als das Refresh-Token gilt | Erhöhen Sie [`ACCESS_TOKEN_REFRESH_EXPIRATION`](../customization/security.html#env_ACCESS_TOKEN_REFRESH_EXPIRATION) |
| Ab und zu, bei mehreren Controller-Knoten | Die Knoten haben nicht dasselbe `ACCESS_TOKEN_SECRET` | Geben Sie allen dasselbe |
| Direkt nach dem Ändern des Passworts | Ein neues Passwort beendet jede Sitzung, auch diese | Nichts: Melden Sie sich mit dem neuen an |
| Sekunden oder Minuten nach jeder Anmeldung | Eine Ablaufzeit ohne Einheit, als Millisekunden gelesen | Schreiben Sie `30m` oder `24h`, nicht nur eine Zahl |

---

## Ein Skript erhält 401 als Antwort

Das Token wird nicht akzeptiert. Prüfen Sie der Reihe nach:

1. **Es ist abgelaufen oder wurde beendet.** Es steht dann nicht mehr im Tab **API-Token** des Benutzers: Erstellen Sie ein neues.
2. **Der Benutzer hat sein Passwort geändert oder wurde gesperrt.** Beides beendet alle seine API-Token.
3. **`ACCESS_TOKEN_SECRET` hat sich geändert** oder ist nicht gesetzt und die App wurde neu gestartet. Der Tab listet das Token womöglich noch auf.
4. **Der Header ist falsch.** Er lautet `Authorization: Bearer <token>`, in einer Zeile.

---

## Das Erstellen eines Tokens wird abgelehnt

| Meldung | Warum |
|---|---|
| `Your role does not allow API tokens` | Keine der Rollen des Benutzers gibt `allowApiTokens`, oder eine von ihnen setzt es auf `false` |
| `Sign in again to make an API token: your last sign-in is too long ago` | Ein SSO-Benutzer hat sich in den letzten 10 Minuten nicht beim Anbieter bestätigt. Ab- und wieder anmelden genügt nicht: Verwenden Sie **Neues Token** im Profil, das den Anbieter erneut um die Anmeldung bittet |
| `An API token cannot make another API token` | Die Anfrage wurde mit einem API-Token oder mit dem Token eines [JWT-Anbieters](../authentication/jwt.html) statt mit einer Sitzung gesendet |

---

## Die Antwort ist 429

Zu viele Anmeldungen sind fehlgeschlagen, oder zu viele Anmeldeanfragen kamen von einer Adresse: Das Konto oder die Adresse wird eine Zeit lang zurückgehalten. Die Grenzen sind unter [Härtung](../security/hardening.html) beschrieben.
