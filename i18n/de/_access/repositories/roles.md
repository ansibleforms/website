---
layout: default
title: "Rollen"
nav_order: 4
has_children: true
has_toc: false
redirect_from:
  - /config/roles.html
translated_from: 2cdda9447ad48e93cfc1ee81813f99b13d4ea1e4
---

# Rollen
{: .no_toc }

Welche Formulare Benutzer sehen und was sie in der App tun dürfen
{: .fs-6 .fw-300 }

---

Für Admins: Die Rollen sagen, wer sich anmelden darf, welche Formulare jeder Benutzer sieht und ausführt und was er sonst in der App tun darf.

---

## Wie Rollen funktionieren

Eine Rolle nennt Benutzer und Gruppen, und alle, die sie nennt, erhalten, was sie gibt. Ein Formular listet die Rollen, die es ausführen dürfen, in seinem `roles` auf.

```yaml
controller_roles:
  - name: operators
    description: Run the daily forms
    groups:
      - local/operators          # wer die Rolle erhält
    options:
      allowJobRelaunch: true     # was sie ihnen erlaubt
```

| Frage | Wo die Antwort steht |
|---|---|
| Welche Formulare sieht ein Benutzer? | Die, die eine seiner Rollen auflisten, siehe [Formulare](../forms/) |
| Was darf er sonst noch in der App tun? | Die `options` der Rolle: [Rollenoptionen](role-options.html) |
| Was, wenn ein Benutzer mehrere Rollen hat? | Er sieht die Formulare aller Rollen; eine Option, die eine von ihnen ausschaltet, bleibt aus: [Wie sich mehrere Rollen kombinieren](role-options.html#how-several-roles-combine) |
| Was, wenn keine Rolle einen Benutzer nennt? | Er hat trotzdem die [Rolle `default`](roles/admin-and-default.html#the-default-role), wie jeder angemeldete Benutzer |

---

## In diesem Abschnitt

Jedes Thema hat eine eigene Seite:

| Seite | Inhalt |
|---|---|
| [Wer eine Rolle erhält](roles/members.html) | Benutzer und Gruppen, lokale oder externe, in einer Rolle nennen |
| [Die Rollen admin und default](roles/admin-and-default.html) | Die zwei Rollen, die es immer gibt |
| [Rollenfelder](roles/fields.html) | Alles, was eine Rolle enthalten kann |
| [Rollenoptionen](role-options.html) | Was eine Rolle ihren Mitgliedern erlaubt, und wie sich mehrere Rollen kombinieren |
| [Rollen in der App bearbeiten](roles/editing.html) | Die Seite Rollen, ihr Assistent und wer sie ändern darf |
| [Wo Rollen aufbewahrt werden](roles/files.html) | In einem Git-Repository oder in einem lokalen Ordner |
