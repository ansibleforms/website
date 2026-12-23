---
layout: default
title: "Verschlüsselungsschlüssel"
nav_order: 4
has_children: true
has_toc: false
translated_from: 46e0b6ec365155cbfb80583e0e825c6fc50ba93f
---

# Verschlüsselungsschlüssel
{: .no_toc }

Die beiden Hauptschlüssel, was sie schützen und wie Sie sie ändern
{: .fs-6 .fw-300 }

---

Für Administratoren: die Schlüssel, die AnsibleForms selbst braucht. Die Secrets, mit denen es sich bei anderen Systemen anmeldet, sind [Anmeldedaten](../credentials.html), und wie ein Secret dorthin gelangt, steht unter [Secrets aus der Umgebung](../secrets-from-the-environment.html).

---

## Die beiden Hauptgeheimnisse

Zwei Schlüssel schützen alles andere, und jeder hat seine eigene Aufgabe:

| Geheimnis | Was es schützt | Wenn es nicht gesetzt ist | Wenn er sich ändert |
|---|---|---|---|
| [`ENCRYPTION_SECRET`](../customization/security.html#env_ENCRYPTION_SECRET) | Die in der Datenbank gespeicherten Passwörter und Token | Ein Standardschlüssel wird verwendet, der im Quellcode öffentlich ist | Die gespeicherten Secrets werden [neu verschlüsselt](secrets/changing.html), wenn Sie auch den alten Schlüssel angeben |
| [`ACCESS_TOKEN_SECRET`](../customization/security.html#env_ACCESS_TOKEN_SECRET) | Die Sitzungen und die API-Token | Bei jedem Start wird ein zufälliger Schlüssel erzeugt, sodass jeder Neustart alle abmeldet | Jede Sitzung und jedes API-Token endet |

Setzen Sie beide, bevor die Instanz echte Daten enthält:

1. Erzeugen Sie zwei verschiedene zufällige Werte, einen für jeden.
2. Legen Sie sie in der Umgebung des Servers ab, nie in einer Datei, die Sie committen.
3. Bewahren Sie eine Kopie von beiden in Ihrem Secret-Manager auf: AnsibleForms zeigt sie nie und lässt sie in seinen Backups weg.

Solange einer fehlt, protokolliert jeder Start eine `[SECURITY]`-Warnung, und die Prüfung **Geheimnisse** der [Überwachung](../production/monitoring.html) ist gelb.

---

## In diesem Abschnitt

Jedes Thema hat eine eigene Seite:

| Seite | Inhalt |
|---|---|
| [Das Verschlüsselungs-Secret](secrets/encryption-secret.html) | Was es verschlüsselt, wie Sie ein gutes erzeugen und welche Server es brauchen |
| [Den Schlüssel ändern](secrets/changing.html) | Ihn zum ersten Mal setzen oder ersetzen, ohne ein gespeichertes Secret zu verlieren |
| [Backups und ein verlorener Schlüssel](secrets/backups-and-loss.html) | Auf einem anderen Host wiederherstellen oder ohne den alten Schlüssel neu beginnen |
| [Fehlerbehebung](secrets/troubleshooting.html) | Die Meldungen beim Start und was zu tun ist |
| [Der Signaturschlüssel](../sessions-and-tokens/signing-key.html) | `ACCESS_TOKEN_SECRET`, im Abschnitt Sitzungen und Tokens |
