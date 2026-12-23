---
layout: default
title: "Konto und Passwort"
parent: "Ihr Profil"
nav_order: 1
redirect_from:
  - /profile/password.html
translated_from: ab3c7e87b08637f36762e4741aa481ed45ae19be
---

# Konto und Passwort
{: .no_toc }

Als wer Sie angemeldet sind und wie Sie das Passwort eines lokalen Kontos ändern
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Für jeden Benutzer: die Ansichten **Konto** und **Passwort** Ihres [Profils](./).

---

## Konto

Die Ansicht Konto zeigt, als wer Sie angemeldet sind und was Ihren Zugriff bestimmt. Ab 7.12.0 hat sie drei Tabs, jeder eine Tabelle wie seine Liste unter **Einstellungen > Zugriff**, die nur Sie zeigt:

- **Benutzer**: Ihre Zeile der Benutzerliste, mit Ihrem Benutzernamen, seiner Herkunft (ein lokales Konto, LDAP, Microsoft Entra ID oder OpenID Connect), Ihrer E-Mail-Adresse und Ihrer letzten Anmeldung. Ein Klick darauf öffnet Ihre eigene Seite, auf der Sie Ihre Beschreibung ändern und bei einem lokalen Konto die E-Mail-Adresse, an die AnsibleForms Ihre Mails sendet. Die E-Mail-Adresse eines Kontos von LDAP, Entra ID oder OpenID Connect kommt bei jeder Anmeldung aus dessen Verzeichnis.
- **Gruppen**: die Gruppen, die mit Ihrer Anmeldung kommen, etwa `local/admins` oder `ldap/Domain Admins`.
- **Rollen**: die [Rollen](../repositories/roles.html), die zu diesen Gruppen und Ihrem Benutzer passen. Sie bestimmen, welche Formulare Sie sehen und welche Optionen Sie haben.

Jeder Tab hat seine eigene Adresse (`/profile/account/groups`, `/profile/account/roles`) und seine eigene Suche, Spalten und Export, wie jede Liste. Vor 7.12.0 war die Ansicht eine Karte mit Zeilen.

---

## Passwort

Geben Sie Ihr aktuelles Passwort und zweimal das neue ein, und klicken Sie dann auf **Passwort ändern**. Das beendet alle Ihre Sitzungen, melden Sie sich also mit dem neuen Passwort erneut an.

Konten von LDAP, Entra ID und OpenID Connect ändern ihr Passwort stattdessen bei diesem Anbieter.
