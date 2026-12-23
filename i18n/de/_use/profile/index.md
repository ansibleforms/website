---
layout: default
title: "Ihr Profil"
nav_order: 7
has_children: true
has_toc: false
description: "Ihr Konto, Ihre Einstellungen, Ihre Benachrichtigungen, Ihr Passwort, Ihre Berechtigungen, Ihre Genehmigungen und Ihre API-Token"
permalink: /profile/
translated_from: d9704a397d1d0b9e30bbd3e9813cdeb5a2ab9aff
---

# Ihr Profil
{: .no_toc }

Ihr Konto, Ihre Einstellungen, Ihre Benachrichtigungen, Ihr Passwort, Ihre Berechtigungen, Ihre Genehmigungen und Ihre API-Token
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Für jeden Benutzer: Ihr eigenes Konto, Ihre Einstellungen, Ihre Benachrichtigungen, Ihr Passwort, Ihre Berechtigungen, Ihre Genehmigungen und Ihre API-Token.

Öffnen Sie Ihr Profil über den Avatar oben rechts: **Profil**.

---

## Eine Ansicht öffnen

Das linke Menü listet die Ansichten des Profils in alphabetischer Reihenfolge auf. Jede Ansicht hat ihre eigene Adresse, sodass Sie direkt darauf verlinken können:

| Ansicht | Adresse |
|---|---|
| Konto | `/profile/account` |
| API-Token | `/profile/token` |
| Genehmigungen | `/profile/approvals` |
| Benachrichtigungen | `/profile/notifications` |
| Passwort | `/profile/password` |
| Berechtigungen | `/profile/permissions` |
| Einstellungen | `/profile/preferences` |

`/profile` allein öffnet die erste Ansicht des Menüs. Ansichten, die Ihre Rollen nicht erlauben, sind ausgeblendet; ihre Adresse öffnet stattdessen die erste Ansicht. **API-Token** wird nur angezeigt, wenn eine Ihrer Rollen die Rollenoption `allowApiTokens` hat, und **Benachrichtigungen** nur, wenn eine `showJobs` hat.

**Genehmigungen** und **Benachrichtigungen** sind neu in 7.12.0. **Genehmigungen** überträgt Ihre Genehmigungen jemand anderem, während Sie abwesend sind: siehe [Ihre Genehmigungen übertragen](approvals/delegating.html).

---

## In diesem Abschnitt

Jedes Thema ist auf einer eigenen Seite beschrieben:

| Seite | Inhalt |
|---|---|
| [Konto und Passwort](account.html) | Als wer Sie angemeldet sind und wie Sie das Passwort eines lokalen Kontos ändern |
| [Einstellungen](preferences.html) | Sprache, Design, Datum und Menübreite |
| [Benachrichtigungen](notifications.html) | Desktop-Benachrichtigungen zu Ihren Jobs und welche Jobs eine auslösen |
| [Berechtigungen](permissions.html) | Was Ihre Rollen Ihnen erlauben |
| [Genehmigungen](approvals.html) | Jobs genehmigen und Ihre Genehmigungen in Ihrer Abwesenheit übertragen |
| [API-Token](api-token.html) | Ein Token für Skripte und KI-Agenten erstellen |
