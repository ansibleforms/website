---
layout: default
title: "Benutzer und Gruppen"
nav_order: 3
has_children: true
has_toc: false
permalink: /users-and-groups.html
translated_from: d1f1559f8c0326e162e5cef1a611e26fff2ed5ba
---

# Benutzer und Gruppen
{: .no_toc }

Die lokalen Benutzer und Gruppen, die aus LDAP und Single Sign-on daneben und das Sperren einer Anmeldung
{: .fs-6 .fw-300 }

---

Für Administratoren: Verwalten Sie unter **Einstellungen > Zugriff > Benutzer** und **Gruppen**, wer sich anmelden darf, mit der Rollenoption `showSettings`. Ab 7.13.0 genügt die [Option](repositories/role-options.html) `showAccessSettings` allein, für die Konten und Gruppen, die nicht mehr Rechte haben als Sie selbst.

Der integrierte Admin, die Anmeldereihenfolge und die Rollenzuordnung lokaler Konten stehen unter [Lokale Konten](authentication/local.html).

---

## Die Listen

Die Listen **Benutzer** und **Gruppen** zeigen die lokalen Benutzer und Gruppen und daneben die aus LDAP und Single Sign-on. Ein Benutzer oder eine Gruppe aus LDAP, Entra ID oder OIDC wird aufgeführt, sobald er sich angemeldet hat (oder bei einer Anmeldung gesehen wurde) oder sobald eine Rolle ihn nennt. Die Spalte **Herkunft** sagt, woher jeder stammt: Lokal, LDAP, Microsoft Entra ID oder OIDC. Ab 7.3.0 hat die Liste **Benutzer** außerdem eine Spalte **Letzte Anmeldung**, die sagt, wann sich jeder Benutzer zuletzt angemeldet hat.

Eine Zeile öffnet die Seite ihres Benutzers oder ihrer Gruppe. **Benutzer hinzufügen** und **Gruppe hinzufügen** legen einen lokalen Benutzer oder eine lokale Gruppe an. Ab 7.8.0 lassen sich die lokalen Benutzer und Gruppen auch in einem Git-Repository aufbewahren, siehe [Konfiguration als Code](repositories/config-types.html#users-and-groups).

---

## In diesem Abschnitt

Jedes Thema hat eine eigene Seite:

| Seite | Inhalt |
|---|---|
| [Lokale Benutzer](users-and-groups/local-user.html) | Einen Benutzer hinzufügen, seine Seite und seine Gruppen |
| [Lokale Gruppen](users-and-groups/local-group.html) | Eine Gruppe hinzufügen, ihre Benutzer und ihre Rollen |
| [Externe Benutzer und Gruppen](users-and-groups/external.html) | Die Benutzer und Gruppen aus LDAP, Entra ID und OIDC |
| [Eine Anmeldung sperren](users-and-groups/blocking-a-sign-in.html) | Einen Benutzer aussperren, ohne etwas zu löschen |
| [Konten, die Admin-Rechte geben](users-and-groups/admin-accounts.html) | Die Benutzer und Gruppen, die nur ein Admin ändern darf |
