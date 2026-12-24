---
layout: default
title: "Ihre Genehmigungen übertragen"
parent: "Genehmigungen"
nav_order: 2
translated_from: 167ffb453463f024205ddb945cf7cce6af2c0a27
---

# Ihre Genehmigungen übertragen
{: .no_toc }

Jemand anderen für Sie genehmigen lassen, während Sie abwesend sind
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Für alle, die Jobs genehmigen: was ein Vertreter darf und wie Sie einen benennen.

---

## Was eine Vertretung bewirkt

Ab 7.12.0 übergibt eine Vertretung Ihre Genehmigungen für eine Weile an jemand anderen, etwa für einen Urlaub. Sie geht an eines von dreien:

- **Einen Benutzer**: Dieser Benutzer stimmt für Sie ab.
- **Eine Gruppe**: Jedes Mitglied der Gruppe stimmt für Sie ab.
- **Eine Rolle**: Jeder mit der Rolle stimmt für Sie ab.

Vom ersten bis zum letzten Tag, beide eingeschlossen, in der Zeitzone der App (**Einstellungen > Erscheinungsbild > Standardwerte**), genehmigt oder lehnt Ihre Vertretung für Sie in jeder Genehmigungsstufe ab, die Sie nennt: über eine Ihrer Rollen, eine Ihrer Gruppen oder Ihren Benutzer. Siehe [Vertretung](../../forms/approval.html#delegation) auf der Seite der Genehmigung.

- Eine Gruppe oder Rolle wird bei der Abstimmung geprüft: Wer dann darin ist, darf für Sie abstimmen.
- Sie zählen einmal im Quorum der Stufe, wer auch immer für Sie abstimmt.
- Die Stimmen des Jobs sagen, wer für wen abgestimmt hat: `approved by john, for ldap/maria`.
- Über eine Gruppe oder Rolle sagen sie auch, welche: `approved by john (ldap/DBAs), for ldap/maria`.
- Ihre Vertretung genehmigt nie für Sie einen Job, den Sie selbst gestartet haben, außer die Genehmigung setzt `allowSelf`, darf ihn aber ablehnen.
- Ihre Vertretung kann nicht weitergeben, was Sie übertragen haben, und eine Vertretung wirkt nicht, solange einer von Ihnen gesperrt ist.
- Die Glocke und **Jobs > Wartet auf Genehmigung** zeigen Ihrem Vertreter die Jobs, die auf Sie warten. Eine Nachricht geht weiterhin nur an die Adressen und Kanäle, die das Formular nennt, sagen Sie es also Ihrem Vertreter oder verwenden Sie einen gemeinsamen Kanal.
- Ihr Vertreter kann auch aus Slack abstimmen: Die Stimme zählt dort für Sie wie in der App.
- Als Gruppen gelten die der letzten Anmeldung: Ein externer Benutzer (LDAP oder SSO), der sich nie angemeldet hat, hat noch keine.

---

## Die Ansicht Genehmigungen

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

Eine Rolle wird aus einer Liste aller Rollen der App gewählt. Ein Benutzer oder eine Gruppe wird eingetippt: Vorgeschlagen werden Ihre eigenen Gruppen, und alle Benutzer und Gruppen, wenn Sie diese in den Einstellungen sehen dürfen. Ein unbekannter Name wird trotzdem angenommen, etwa ein externer Benutzer (LDAP oder SSO), der sich noch nicht angemeldet hat.

Dann **Beginn** und **Ende**, der erste und der letzte Tag, und ein optionaler **Kommentar**, etwa der Grund.

- Eine Vertretung an sich selbst, eine, die vor ihrem Beginn endet, oder eine, die sich mit einer anderen Ihrer Vertretungen überschneidet, wird abgelehnt.
- **Vertretung entfernen** im Menü einer Zeile beendet eine.
- Eine in einem Repository oder im Config-Seed aufbewahrte Vertretung zeigt stattdessen ein Schloss und wird dort geändert.
- Eine beendete Vertretung wird nicht mehr aufgelistet.
- Ist die [Rollenoption](../../repositories/role-options.html) `allowApprovalDelegation` ausgeschaltet, können Sie keine Vertretung einrichten, und Ihre bereits eingerichteten Vertretungen zählen nicht mehr.
