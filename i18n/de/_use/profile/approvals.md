---
layout: default
title: Genehmigungen
parent: Ihr Profil
nav_order: 6
translated_from: 6f23763aa676f77549aa2eff602909b856ad7196
---

# Genehmigungen
{: .no_toc }

Übergeben Sie Ihre Genehmigungen an einen anderen Benutzer, während Sie abwesend sind
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Was eine Vertretung bewirkt

Ab 7.12.0 übergibt eine Vertretung Ihre Genehmigungen für eine Weile an einen anderen Benutzer, etwa für einen Urlaub.

Vom ersten bis zum letzten Tag, beide eingeschlossen, in der Zeitzone der App (**Einstellungen > Erscheinungsbild > Standardwerte**), genehmigt oder lehnt Ihre Vertretung für Sie in jeder Genehmigungsstufe ab, die Sie nennt: über eine Ihrer Rollen, eine Ihrer Gruppen oder Ihren Benutzer. Die Stimmen des Jobs sagen, wer für wen abgestimmt hat, `approved by john, for ldap/maria`, und Sie zählen einmal im Quorum der Stufe, wer auch abstimmt. Siehe [Vertretung](../forms/approval.html#delegation) auf der Seite der Genehmigung.

- Ihre Vertretung stimmt nie für Sie bei einem Job ab, den Sie selbst gestartet haben, außer die Genehmigung setzt `allowSelf`.
- Ihre Vertretung kann nicht weitergeben, was Sie übertragen haben, und eine Vertretung wirkt nicht, solange einer von Ihnen gesperrt ist.
- Ihre Gruppen sind die Ihrer letzten Anmeldung: Ein Verzeichnisbenutzer, der sich nie angemeldet hat, hat noch keine.

---

## Ihre Vertretungen

**Profil > Genehmigungen** listet Ihre Vertretungen auf, mit dem Benutzer, dem ersten und letzten Tag und einem Kommentar. **Neue Vertretung** in der Titelzeile öffnet einen Dialog:

| Feld | Was es erwartet |
|---|---|
| **Vertreten durch** | Den Benutzer, als `<type>/<username>`: `ldap/john`, `entraid/anna` oder ein bloßer Name für einen lokalen Benutzer |
| **Beginn**, **Ende** | Den ersten und den letzten Tag |
| **Kommentar** | Optional, etwa der Grund |

Eine Vertretung an sich selbst, eine, die vor ihrem Beginn endet, oder eine, die sich mit einer anderen Ihrer Vertretungen überschneidet, wird abgelehnt. **Vertretung entfernen** im Menü einer Zeile beendet eine. Eine in einem Repository gehaltene Vertretung zeigt stattdessen ein Schloss und wird in ihren Dateien geändert.

Darunter listet **An mich übertragen** die Vertretungen, die andere Ihnen gegeben haben, schreibgeschützt.

---

## Wer übertragen darf

Jeder Benutzer darf, außer eine seiner Rollen schaltet die Rollenoption `allowApprovalDelegation` aus (siehe [Rollenoptionen](../repositories/roles.html#role-options)). Dann sagt die Ansicht es und bietet keine **Neue Vertretung** an.

---

## Alle Vertretungen, in den Einstellungen

**Einstellungen > Zugriff > Vertretungen** listet für einen Admin die Vertretungen aller Benutzer auf. **Neu** und **Bearbeiten** öffnen denselben Dialog, zusätzlich mit **Benutzer**. Eine Vertretung kann auch aus einem Repository mit dem Verwendungstyp **Vertretungen** kommen, in einer Liste `controller_approval_delegations:` (siehe [Konfiguration in git](../repositories/config-as-code.html#approval-delegations)), oder aus dem Abschnitt `approval_delegations:` des Config-Seeds:

```yaml
controller_approval_delegations:
  - user: ldap/maria
    delegate_to: ldap/john
    start: 2026-12-24
    end: 2027-01-06
    comment: Christmas holidays
```

Jeder Eintrag wird an seinem Benutzer und seinem ersten Tag erkannt.
