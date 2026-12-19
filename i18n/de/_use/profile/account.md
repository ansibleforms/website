---
layout: default
title: Konto
parent: Ihr Profil
nav_order: 1
translated_from: f70bede1728efd0d7cc26efcef2d4ff341ef5ca6
---

# Konto
{: .no_toc }

Als wer Sie angemeldet sind
{: .fs-6 .fw-300 }

---

Die Ansicht Konto zeigt, als wer Sie angemeldet sind und was Ihren Zugriff bestimmt. Ab 7.12.0 hat sie drei Tabs, jeder eine schreibgeschützte Tabelle wie seine Liste unter **Einstellungen > Zugriff**, die nur Sie zeigt:

- **Benutzer**: Ihre Zeile der Benutzerliste, mit Benutzername, Quelle (lokales Konto, LDAP, Microsoft Entra ID oder OpenID Connect), E-Mail und letzter Anmeldung.
- **Gruppen**: die Gruppen, die mit Ihrer Anmeldung kommen, etwa `local/admins` oder `ldap/Domain Admins`.
- **Rollen**: die [Rollen](../repositories/roles.html), die zu diesen Gruppen und Ihrem Benutzer passen. Sie bestimmen, welche Formulare Sie sehen und welche Optionen Sie haben.

Jeder Tab hat seine eigene Adresse (`/profile/account/groups`, `/profile/account/roles`) und seine eigene Suche, Spalten und Export, wie jede Liste. Vor 7.12.0 war die Ansicht eine Karte mit Zeilen.
