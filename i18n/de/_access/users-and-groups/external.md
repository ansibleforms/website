---
layout: default
title: "Externe Benutzer und Gruppen"
parent: "Benutzer und Gruppen"
nav_order: 3
redirect_from:
  - /users-and-groups/directory.html
translated_from: 60a8fa25ce9bcd6dd565b11663a122b876bd518b
---

# Externe Benutzer und Gruppen
{: .no_toc }

Die Benutzer und Gruppen aus LDAP, Entra ID und OIDC
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Für Administratoren: Externe Benutzer und Gruppen kommen aus LDAP, Entra ID oder OIDC. Diese Seite sagt, was die App von ihnen aufbewahrt.

---

## Die Seite eines externen Benutzers

Ein Benutzer aus LDAP, Entra ID oder OIDC hat seine Seite unter `/settings/users/<source>/<name>`, mit `ldap`, `azuread` oder `oidc` als Herkunft, etwa `/settings/users/ldap/jdoe`. Sie zeigt schreibgeschützt, was bei der letzten Anmeldung des Benutzers festgehalten wurde, da das Verzeichnis oder der Identitätsanbieter bestimmt, wer der Benutzer ist und welche Gruppen er hat. Nur der Schalter **Anmeldung erlauben** und die Rollen lassen sich hier ändern.

Ihre Tabs sind die eines lokalen Benutzers. **Details** hat den Schalter **Anmeldung erlauben**, den Benutzernamen, die Herkunft, den Namen, die E-Mail, wann der Benutzer zum ersten Mal gesehen wurde, und seine letzte Anmeldung. Den Schalter schreibt **Speichern**. **Gruppen** listet die Gruppen der letzten Anmeldung auf. **Rollen** listet die Rollen des Benutzers auf, mit **Rolle hinzufügen** und mit **Aus Rolle entfernen** bei denen, die den Benutzer selbst nennen. **API-Token** listet die API-Token des Benutzers auf, und **Widerrufen** beendet eines sofort.

---

## Sitzungen beenden und einen Benutzer vergessen

Oben rechts meldet **Sitzungen beenden** den Benutzer jetzt überall ab. **Vergessen** entfernt den Datensatz, der bei seiner nächsten Anmeldung zurückkommt; seine Jobs, gespeicherten Jobs und Zeitpläne bleiben. Ein gesperrter Benutzer kann nicht vergessen werden, da ihn das wieder hereinlassen würde: Der Server antwortet mit `409`, erlauben Sie also zuerst seine Anmeldung. Ein Benutzer, der nur aufgelistet ist, weil eine Rolle ihn nennt, hat noch keinen Datensatz, es gibt also nichts zu vergessen.

Die Gruppen dieses Datensatzes sind auch die Gruppen, mit denen die Sitzung des Benutzers arbeitet, live gelesen. Einen angemeldeten Benutzer zu vergessen, lässt ihn ohne Gruppen und ohne die Rollen, die diese Gruppen gewähren, bis er sich erneut anmeldet.

---

## Die Seite einer externen Gruppe

Eine externe Gruppe hat ihre Seite unter `/settings/groups/<source>/<name>`, mit den Tabs **Details**, **Benutzer** (die Benutzer, die bei ihrer letzten Anmeldung in ihr gesehen wurden), **Rollen** und **Formulare**. Sie ist bis auf ihre Rollen schreibgeschützt: **Rolle hinzufügen** und **Aus Rolle entfernen** im Tab **Rollen** ändern, welche Rollen die Gruppe nennen.
