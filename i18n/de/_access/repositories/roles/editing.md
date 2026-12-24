---
layout: default
title: "Rollen in der App bearbeiten"
parent: "Rollen"
nav_order: 5
translated_from: ea5195e8d27a358197018b067109d82e927fea72
---

# Rollen in der App bearbeiten
{: .no_toc }

Die Seite Rollen, ihr Assistent und wer sie ändern darf
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Für Admins: Rollen hinzufügen und ändern, ohne eine Datei anzufassen.

Die Rollen werden unter **Einstellungen > Zugriff > Rollen** bearbeitet, und ein Speichern schreibt sie dorthin zurück, woher sie gelesen werden.

---

## Eine Rolle hinzufügen

**Rolle hinzufügen** öffnet den Assistenten **Neue Rolle**, seit 7.8.0 in vier Schritten:

| Schritt | Was er abfragt |
|---|---|
| **Details** | Den Namen, eindeutig unter den Rollen, und die Beschreibung. **Weiter** wartet auf einen Namen, den keine andere Rolle hat |
| **Berechtigungen** | Die [Rollenoptionen](../role-options.html) in ihren fünf Gruppen, ausgehend von den Standardwerten für alle |
| **Benutzer** | Die Benutzer, die die Rolle nennt, jeder mit **Benutzer hinzufügen** ausgewählt |
| **Gruppen** | Die Gruppen, die die Rolle nennt, jede mit **Gruppe hinzufügen** ausgewählt |

**Speichern** im letzten Schritt fügt die Rolle hinzu und speichert die Rollen; wird das Speichern abgelehnt, bleibt der Assistent offen und nichts wird hinzugefügt. Eine Zeile der Liste öffnet die Seite der Rolle mit ihren Tabs **Details** (Name, Beschreibung und Berechtigungen), **Benutzer**, **Gruppen** und **Formulare**. **Details** wird durch **Speichern** geschrieben; das Hinzufügen oder Entfernen eines Benutzers oder einer Gruppe wird sofort gespeichert. **Rolle hinzufügen** ist deaktiviert, solange die Rollen nicht von der Seite gespeichert werden können, etwa wenn sie aus einem ytt-Template stammen.

---

## Wer sie ändern darf

Ein Benutzer mit der Rollenoption `showSettings` ändert die Rollen; mit `showAccessSettings` allein, ab 7.13.0, sind sie schreibgeschützt. Nur ein Admin ändert, wer Admin ist, über die Rolle `admin` oder eine Rolle mit der Option `admin`, oder nimmt den Admins eine Option weg. Kein Speichern darf dem speichernden Admin die Admin-Rechte, die Anmeldung (`allowLogin`) oder die Einstellungen (`showSettings`) nehmen. Ein Speichern wird abgelehnt, solange jemand die [Designer-Sperre](../../designer/lock.html) hält.

---

## Mit einem Repository

Mit einem Repository für die Rollen schreibt ein Speichern nur die geänderten Rollen, jede in ihre eigene Datei, wobei die Kommentare und die anderen Einträge erhalten bleiben, und die Änderung wartet auf den **Push** des Repositorys. Es wird abgelehnt, solange das Repository nicht geklont ist, solange seine Rollen ein ytt-Template sind oder solange Git eine Rolle enthält, die die App ablehnt: Korrigieren Sie sie zuerst in git.
