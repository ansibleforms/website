---
layout: default
title: Ihr Profil
nav_order: 4
description: Ihr Konto, Ihre Einstellungen, Ihr Passwort, Ihre Berechtigungen, Ihre Genehmigungen und Ihre API-Tokens
has_children: true
has_toc: false
permalink: /profile/
translated_from: 39a0cb71e45ba689dc18f3b0baac828be95222cb
---

# Ihr Profil
{: .no_toc }

Ihr Konto, Ihre Einstellungen, Ihr Passwort, Ihre Berechtigungen, Ihre Genehmigungen und Ihre API-Tokens
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Für jeden Benutzer: Ihr eigenes Konto, Ihre Einstellungen, Ihr Passwort, Ihre Berechtigungen, Ihre Genehmigungen und Ihre API-Tokens.

Öffnen Sie Ihr Profil über den Avatar oben rechts: **Profil**.

---

## Eine Ansicht öffnen

Das linke Menü listet die Ansichten des Profils in alphabetischer Reihenfolge auf. Jede Ansicht hat ihre eigene Adresse, sodass Sie direkt darauf verlinken können:

| Ansicht | Adresse |
|---|---|
| Konto | `/profile/account` |
| API-Tokens | `/profile/token` |
| Genehmigungen | `/profile/approvals` |
| Passwort | `/profile/password` |
| Berechtigungen | `/profile/permissions` |
| Einstellungen | `/profile/preferences` |

`/profile` allein öffnet die erste Ansicht des Menüs. Ansichten, die Ihre Rollen nicht erlauben, sind ausgeblendet; ihre Adresse öffnet stattdessen die erste Ansicht. **API-Tokens** wird nur angezeigt, wenn eine Ihrer Rollen die Rollenoption `allowApiTokens` hat.

Ab 7.12.0 übergibt **Genehmigungen** Ihre Genehmigungen an einen anderen Benutzer, während Sie abwesend sind: siehe [Genehmigungen](approvals.html).

---

## In diesem Abschnitt

Jedes Thema ist auf einer eigenen Seite beschrieben:

| Seite | Inhalt |
|---|---|
| [Konto](account.html) | Als wer Sie angemeldet sind |
| [Einstellungen](preferences.html) | Sprache, Design, Datum, Menübreite und Desktop-Benachrichtigungen |
| [Passwort](password.html) | Das Passwort eines lokalen Kontos ändern |
| [Berechtigungen](permissions.html) | Was Ihre Rollen Ihnen erlauben |
| [API-Tokens](api-token.html) | Ein Token für Skripte und KI-Agenten erstellen |
