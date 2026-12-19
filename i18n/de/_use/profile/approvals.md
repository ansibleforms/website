---
layout: default
title: Genehmigungen
parent: Ihr Profil
nav_order: 6
translated_from: ee21a50a3e8e328c74d2ed11236047ca0b9ab300
---

# Genehmigungen
{: .no_toc }

Genehmigungen in Ihrer Abwesenheit an Benutzer, Gruppe oder Rolle
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Was eine Vertretung bewirkt

Ab 7.12.0 übergibt eine Vertretung Ihre Genehmigungen für eine Weile an jemand anderen, etwa für einen Urlaub. Sie geht an eines von dreien:

- **Einen Benutzer**: Dieser Benutzer stimmt für Sie ab.
- **Eine Gruppe**: Jedes Mitglied der Gruppe stimmt für Sie ab.
- **Eine Rolle**: Jeder mit der Rolle stimmt für Sie ab.

Vom ersten bis zum letzten Tag, beide eingeschlossen, in der Zeitzone der App (**Einstellungen > Erscheinungsbild > Standardwerte**), genehmigt oder lehnt Ihre Vertretung für Sie in jeder Genehmigungsstufe ab, die Sie nennt: über eine Ihrer Rollen, eine Ihrer Gruppen oder Ihren Benutzer. Siehe [Vertretung](../forms/approval.html#delegation) auf der Seite der Genehmigung.

- Eine Gruppe oder Rolle wird bei der Abstimmung geprüft: Wer dann darin ist, darf für Sie abstimmen.
- Sie zählen einmal im Quorum der Stufe, wer auch immer für Sie abstimmt.
- Die Stimmen des Jobs sagen, wer für wen abgestimmt hat: `approved by john, for ldap/maria`.
- Über eine Gruppe oder Rolle sagen sie auch, welche: `approved by john (ldap/DBAs), for ldap/maria`.
- Ihre Vertretung stimmt nie für Sie bei einem Job ab, den Sie selbst gestartet haben, außer die Genehmigung setzt `allowSelf`.
- Ihre Vertretung kann nicht weitergeben, was Sie übertragen haben, und eine Vertretung wirkt nicht, solange einer von Ihnen gesperrt ist.
- Ihre Gruppen sind die Ihrer letzten Anmeldung: Ein Verzeichnisbenutzer, der sich nie angemeldet hat, hat noch keine.

---

## Die Ansicht

Ab 7.12.0 hat **Profil > Genehmigungen** zwei Tabs, jeder eine Tabelle mit ihrer Anzahl neben dem Namen:

- **Meine Vertretungen** (`/profile/approvals`): die Vertretungen, die Sie vergeben haben, mit **Delegiert an**, dem ersten und letzten Tag und einem Kommentar.
- **An mich übertragen** (`/profile/approvals/to-me`): die Vertretungen, die Sie erreichen, mit **Delegiert von**, schreibgeschützt.

**An mich übertragen** listet die, die Ihnen namentlich gegeben wurden, und die, die Sie über eine Ihrer Gruppen oder Rollen erreichen. Seine Spalte **Delegiert an** zeigt, welche. Jeder Tab hat die übliche Suche, **Spalten** und **CSV exportieren** in der Titelzeile.

---

## Eine neue Vertretung

**Neue Vertretung** in der Titelzeile von **Meine Vertretungen** öffnet einen Dialog. Sein erstes Feld, **Vertreten durch**, wählt die Art: **Benutzer**, **Gruppe** oder **Rolle**. Das Feld darunter folgt der Wahl:

- **Benutzer**: `ldap/maria`. Wer für Sie genehmigt, als Typ/Benutzername; ein bloßer Name ist lokal.
- **Gruppe**: `ldap/DBAs`. Jedes Mitglied der Gruppe darf für Sie genehmigen.
- **Rolle**: `dba`. Jeder mit der Rolle darf für Sie genehmigen.

Beim Tippen schlägt es Ihre eigenen Gruppen und Rollen vor, und alle Benutzer, Gruppen und Rollen, wenn Sie diese in den Einstellungen sehen dürfen. Ein unbekannter Name wird trotzdem angenommen, etwa ein Verzeichnisbenutzer, der sich noch nicht angemeldet hat.

Dann **Beginn** und **Ende**, der erste und der letzte Tag, und ein optionaler **Kommentar**, etwa der Grund.

- Eine Vertretung an sich selbst, eine, die vor ihrem Beginn endet, oder eine, die sich mit einer anderen Ihrer Vertretungen überschneidet, wird abgelehnt.
- **Vertretung entfernen** im Menü einer Zeile beendet eine.
- Eine in einem Repository gehaltene Vertretung zeigt stattdessen ein Schloss und wird in ihren Dateien geändert.

---

## Wer übertragen darf

Jeder Benutzer darf, außer eine seiner Rollen schaltet die Rollenoption `allowApprovalDelegation` aus (siehe [Rollenoptionen](../repositories/roles.html#role-options)). Dann sagt die Ansicht es und bietet keine **Neue Vertretung** an.

---

## Alle Vertretungen, in den Einstellungen

**Einstellungen > Zugriff > Vertretungen** listet für einen Admin die Vertretungen aller Benutzer auf, mit dem Symbol eines Benutzers, einer Gruppe oder einer Rolle vor jeder Vertretung. **Neu** und **Bearbeiten** öffnen denselben Dialog, zusätzlich mit **Benutzer**. Eine Vertretung kann auch aus einem Repository mit dem Verwendungstyp **Vertretungen** kommen, in einer Liste `controller_approval_delegations:` (siehe [Konfiguration in git](../repositories/config-as-code.html#approval-delegations)), oder aus dem Abschnitt `approval_delegations:` des Config-Seeds:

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

`delegate_type` ist `user`, `group` oder `role`, `user`, wenn es fehlt, und sagt, was `delegate_to` nennt.

Jeder Eintrag wird an seinem Benutzer und seinem ersten Tag erkannt.
