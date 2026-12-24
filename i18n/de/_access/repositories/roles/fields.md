---
layout: default
title: "Rollenfelder"
parent: "Rollen"
nav_order: 3
translated_from: 62bc4bd4c867ab38c3896cfb6f93887bc5e82293
---

# Rollenfelder
{: .no_toc }

Alles, was eine Rolle enthalten kann
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Für Admins, die Rollen von Hand schreiben oder wissen möchten, was eine Rolle einschränken kann.

---

## Die Felder

Jeder Eintrag von `controller_roles:` hat diese Felder; eine Rolle nennt mindestens eine Gruppe oder einen Benutzer, die Rolle `default` ausgenommen.

| Feld | Was es enthält |
|---|---|
| `name` | Der Name der Rolle, eindeutig unter den Rollen; ein Formular nennt ihn in seinen `roles` |
| `description` | Wofür die Rolle da ist, in der Liste der Rollen angezeigt |
| `groups` | Die Gruppen, deren Mitglieder die Rolle erhalten, jede mit ihrem Präfix: `local/operators`, `ldap/Domain Admins` |
| `users` | Die Benutzer, die die Rolle erhalten, jeder mit seinem Präfix: `local/jane`, `ldap/jdoe`, `entraid/jane@example.com` |
| `options` | Was die Benutzer der Rolle tun dürfen, siehe [Rollenoptionen](../role-options.html) |
| `credentials` | Die Anmeldedaten, die die Benutzer der Rolle verwenden dürfen, als reguläre Ausdrücke für den ganzen Namen (ab 7.0.0) |
| `secretStores` | Die Secret Stores, die die Benutzer der Rolle inline lesen dürfen, nach Name (ab 7.0.0) |
| `runners` | Die Runner, auf denen die Jobs der Rolle laufen dürfen, nach Name (ab 7.0.0) |

Die Rolle `default` nimmt nur `name`, `description` und `options` an, ohne die Option `admin`: Eine Gruppe, ein Benutzer oder eine Einschränkung darin wird abgelehnt.

---

## Einschränkungen für Anmeldedaten, Secret Stores und Runner

Ein Benutzer, von dessen Rollen keine `credentials` auflistet, darf alle Anmeldedaten verwenden. Sobald eine seiner Rollen sie auflistet, darf er verwenden, was irgendeine der Rollen erlaubt, die sie auflisten, und die Rolle `admin` ist nie eingeschränkt; `__self__` ist die eigene Datenbank von AnsibleForms. Ein Start, der Anmeldedaten braucht, die die Rollen nicht erlauben, wird abgelehnt, bevor der Job angelegt wird. Wenn die Rollen `credentials`, aber keine `secretStores` auflisten, muss ein inline gelesenes Secret ebenfalls zu `credentials` passen, mit seinem ganzen Verweis, etwa `vault:secret/myapp/.*`. `secretStores` und `runners` werden über die Rollen auf dieselbe Weise kombiniert: `runners` begrenzt den `runner` des Formulars oder den Standard-Runner, wenn es keinen nennt.
