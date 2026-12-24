---
layout: default
title: "Die Rollen admin und default"
parent: "Rollen"
nav_order: 2
translated_from: c9733aa5cdd64305272f60730d82841c6891ce53
---

# Die Rollen admin und default
{: .no_toc }

Die zwei Rollen, die es immer gibt
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Für Admins: wer alles hat und was alle bekommen.

Jeder Satz von Rollen hat eine Rolle `admin` und eine Rolle `default`, und die Rollenseite zeigt beide als **Erforderlich**: Ein Speichern ohne eine von ihnen wird abgelehnt.

---

## Die Rolle admin

Die Mitglieder von `admin` sind Admins: jedes Formular, der Designer, die Einstellungen und die Benutzer. Eine Rolle mit anderem Namen macht ihre Mitglieder mit der [Option `admin`](../role-options.html) ebenfalls zu Admins, sodass ein Team seine eigene Benennung behält (`platformAdmins`, `infra_admins`). Können die Rollen gar nicht gelesen werden, erhalten die Mitglieder von `local/admins` trotzdem die Rolle `admin`, damit sie sich anmelden und sie reparieren können.

---

## Die Rolle default

Jeder angemeldete Benutzer hat die Rolle `default`, daher steht ein Formular mit `roles: [default]` jedem offen, der sich anmelden kann. Es gibt keinen anonymen Zugriff: Niemand erhält diese Rolle, ohne sich anzumelden. Sie nennt keine Gruppen und keine Benutzer, da sie bereits für alle gilt, und sie kann weder die Option `admin` setzen noch die Anmeldedaten, Secret Stores oder Runner einschränken. Ihre `options` sind die Standardwerte für alle, wie unter [Rollenoptionen](../role-options.html) beschrieben.

---

## Ihr alter Name, public

`default` hieß vor 7.0.0 `public`, und der alte Name funktioniert weiterhin:

- **In einem Formular** passt `roles: [public]` weiterhin zu jedem Benutzer, Formulare brauchen keine Änderung.
- **In der Basiskonfiguration** wird eine Rolle `public` beim Laden in `default` umbenannt, nach einem Backup.
- **In einer Rollendatei**: Eine im lokalen Ordner wird in der Datei umbenannt. Eine in einem Repository wird als `default` bereitgestellt, mit einer Warnung im Protokoll, bis Sie sie in Git umbenennen.
- **In einem ytt-Template** wird die Rolle nur im Ergebnis umbenannt, mit einer Warnung; 8.0 lehnt `public` dort ab.

Ein Satz von Rollen mit sowohl einer Rolle `default` als auch einer Rolle `public` wird abgelehnt, da es dieselbe Rolle ist.
