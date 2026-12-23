---
layout: default
title: "Eine Anmeldung sperren"
parent: "Benutzer und Gruppen"
nav_order: 4
translated_from: e25457cd15d05260cbf0901d45d8d4ce88073fe8
---

# Eine Anmeldung sperren
{: .no_toc }

Einen Benutzer aussperren, ohne etwas zu löschen
{: .fs-6 .fw-300 }

---

Für Administratoren: die Sitzungen eines Benutzers beenden und seine nächste Anmeldung abweisen.

Der Schalter **Anmeldung erlauben** auf der Seite eines Benutzers sperrt den Benutzer, lokal oder aus einem Verzeichnis, ohne etwas zu löschen.

Ausgeschaltet und mit **Speichern** gespeichert, nach einer Bestätigung, enden die Sitzungen und API-Token des Benutzers sofort, und jede Anmeldung wird abgewiesen, bis Sie den Schalter wieder einschalten. Die Benutzerliste hat dafür **Anmeldung sperren** und **Anmeldung erlauben** im Menü jeder Zeile, ohne Speichern. Ein Token eines Anbieters für [JWT-Authentifizierung](../authentication/jwt.html) wird innerhalb von 30 Sekunden abgewiesen.

Sie können den Benutzer `admin` nicht sperren, und auch nicht Ihre eigene Anmeldung.
