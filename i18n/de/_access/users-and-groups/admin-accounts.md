---
layout: default
title: "Konten, die Admin-Rechte geben"
parent: "Benutzer und Gruppen"
nav_order: 5
translated_from: 112c99301725f30e1c9ae69c22dbe81fb4a3b0e9
---

# Konten, die Admin-Rechte geben
{: .no_toc }

Die Benutzer und Gruppen, die nur ein Admin ändern darf
{: .fs-6 .fw-300 }

---

Für Administratoren, die `showSettings` oder, ab 7.13.0, `showAccessSettings` an Benutzer ohne die Rolle admin vergeben.

Die [Rolle admin](../repositories/roles/admin-and-default.html#the-admin-role) nennt lokale Gruppen und Benutzer, daher darf nur ein Admin die Konten und Gruppen ändern, die sie nennt. Ab 7.6.0 gilt dasselbe für jede andere Rolle mit der [Option `admin`](../repositories/role-options.html): Im Folgenden steht die Rolle admin für sie alle. Ein Benutzer mit `showSettings`, aber ohne die Rolle admin kann ein lokales Konto, das die Rolle admin nennt (direkt oder über eine seiner Gruppen), weder ändern noch sperren, umgruppieren oder löschen, noch sein Passwort setzen oder seine API-Token widerrufen. Ebenso wenig kann er eine Gruppe, die die Rolle admin nennt, anlegen, umbenennen oder löschen oder einen Benutzer in eine solche aufnehmen. Dasselbe gilt für einen LDAP- oder SSO-Benutzer, der der Rolle admin zugeordnet ist: Ihn zu sperren, seine Sitzungen zu beenden, ihn zu vergessen und seine API-Token zu widerrufen, ist Sache eines Admins. Der Server beantwortet eine solche Anfrage mit `403`.

Ein Benutzer mit `showAccessSettings`, aber ohne `showSettings` ist weiter eingeschränkt: Er kann nur die Konten und Gruppen ändern, die nicht mehr Rechte haben als er selbst, ob sie nun einem Admin gehören oder nicht.
