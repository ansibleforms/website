---
layout: default
title: "Vertretungen verwalten"
parent: "Genehmigungen"
nav_order: 3
translated_from: 0e7e776d5522db6be72a855a9b4ad8e997202376
---

# Vertretungen verwalten
{: .no_toc }

Wer übertragen darf und die Vertretungen aller Benutzer
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Für Administratoren: die Rollenoption, die Liste in den Einstellungen und in Dateien aufbewahrte Vertretungen.

---

## Wer übertragen darf

Jeder Benutzer darf, außer eine seiner Rollen schaltet die Rollenoption `allowApprovalDelegation` aus (siehe [Rollenoptionen](../../repositories/role-options.html)). Dann sagt die Ansicht es und bietet keine **Neue Vertretung** an.

---

## Alle Vertretungen, in den Einstellungen

**Einstellungen > Zugriff > Vertretungen** listet für Benutzer mit der Rollenoption `showSettings` oder, ab 7.13.0, `showAccessSettings` die Vertretungen aller Benutzer auf, mit dem Symbol eines Benutzers, einer Gruppe oder einer Rolle vor jedem Vertreter. **Vertretung hinzufügen** und **Bearbeiten** öffnen denselben Dialog, zusätzlich mit **Benutzer**. Eine Vertretung kann auch aus einem Repository mit dem Verwendungstyp **Vertretungen** kommen, in einer Liste `controller_approval_delegations:` (siehe [Konfiguration als Code](../../repositories/config-types.html#approval-delegations)), oder aus dem Abschnitt `approval_delegations:` des Config-Seeds:

```yaml
controller_approval_delegations:
  - user: ldap/maria
    delegate_to: ldap/john
    start: 2026-12-24
    end: 2027-01-06
    comment: Christmas holidays

  - user: ldap/tom
    delegate_type: group
    delegate_to: ldap/DBAs
    start: 2027-02-01
    end: 2027-02-14
```

`delegate_type` ist `user`, `group` oder `role`, `user`, wenn es fehlt, und sagt, was `delegate_to` nennt. Jeder Eintrag wird über seinen Benutzer und seinen ersten Tag gefunden.
