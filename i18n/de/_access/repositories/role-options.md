---
layout: default
title: "Rollenoptionen"
parent: "Rollen"
nav_order: 4
translated_from: 8bacc8464c010752d84613b4131b1f6b3129273c
---

# Rollenoptionen
{: .no_toc }

Was eine Rolle ihren Mitgliedern erlaubt, und wie sich die Optionen mehrerer Rollen kombinieren
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Für Admins: jede Option einer [Rolle](roles.html), was sie erlaubt und wer sie hat, wenn keine Rolle etwas anderes sagt.

---

## Die Optionen

Die `options` einer Rolle schalten Funktionen für ihre Mitglieder ein oder aus. Die Seite der Rolle zeigt sie in fünf Gruppen, jede Option mit einem (i), das sagt, was sie gewährt, derselbe Text, den die Ansicht **Berechtigungen** des Profils zeigt:

| Option | Erlaubt dem Benutzer | Standard |
|---|---|---|
| **Einstellungen** | | |
| `showSettings` | Jede Einstellungsseite sehen und ändern; das Serverprotokoll und die Backups haben eigene Optionen | Nur Admins |
| `showAppearanceSettings` | Die Erscheinungsbild-Einstellungen ändern, ohne die übrigen Einstellungen (ab 7.3.0) | Aus |
| `showAccessSettings` | Benutzer, Gruppen, Vertretungen und den Haftungsausschluss verwalten, bis zu den eigenen Rechten, ohne die übrigen Einstellungen (ab 7.13.0) | Aus |
| `showConnectionsSettings` | Die Verbindungs-Einstellungen verwalten (Anmeldedaten, Runner und mehr) sowie SSH, den Chat-Assistenten und MCP, ohne die übrigen Einstellungen (ab 7.3.0) | Aus |
| `allowBackupOps` | Die Datenbank sichern und wiederherstellen | Nur Admins |
| **Observability** | | |
| `showObservability` | Jede [Seite unter Observability](../observability/) außer den beiden Protokollen sehen, ohne die Einstellungen (ab 7.13.0) | Nur Admins |
| `showLogs` | Das Serverprotokoll sehen | Nur Admins |
| `showAuditLog` | Das Audit-Protokoll sehen, ohne die übrigen Einstellungen (ab 7.3.0) | Nur Admins |
| **Designer** | | |
| `showDesigner` | Den Designer sehen und verwenden | Nur Admins |
| `allowFormDesign` | Die Formulare, die Kategorien und die Konstanten im Designer bearbeiten. Ohne sie nur lesen (ab 7.3.0) | Ein |
| `designAllForms` | Jedes Formular im Designer sehen und bearbeiten. Ohne sie nur die Formulare der Rollen des Benutzers (ab 7.5.0) | Ein |
| `allowPlaybookDesign` | Die Playbooks im Designer bearbeiten: speichern, erstellen, entfernen und pushen. Ohne sie nur lesen | Ein |
| `designAllPlaybooks` | Jedes Playbook im Designer sehen und bearbeiten. Ohne sie nur die, die die Formulare des Benutzers verwenden oder noch kein Formular verwendet (ab 7.5.0) | Ein |
| `allowWorkflowDesign` | Die Workflows im Designer bearbeiten: speichern, erstellen, entfernen und pushen. Ohne sie nur lesen | Ein |
| `designAllWorkflows` | Jeden Workflow im Designer sehen und bearbeiten. Ohne sie nur die, die die Formulare des Benutzers verwenden oder noch kein Formular verwendet (ab 7.5.0) | Ein |
| `allowInventoryDesign` | Die Inventare im Designer bearbeiten: speichern, erstellen, entfernen und pushen. Ohne sie nur lesen | Ein |
| `allowVarsFileDesign` | Die Variablendateien im Designer bearbeiten: speichern, erstellen, entfernen und pushen. Ohne sie nur lesen | Ein |
| `allowRteDesign` | Die [Ausführungsumgebungen](../rte/designer.html) im Designer bearbeiten. Ohne sie nur lesen (ab 7.8.0) | Ein |
| `allowRteBuild` | Die Ausführungsumgebungen auf einem [Builder](../rte/builder.html) bauen (ab 7.8.0) | Nur Admins |
| `manageBuilders` | Builder hinzufügen, ändern, freigeben, ablehnen und entfernen (ab 7.8.0). Vor 7.14.0 nahm der Server diese Aktionen nur von einem Admin an | Nur Admins |
| **Jobs** | | |
| `showJobs` | Die Seite Jobs sehen | Ein |
| `showAllJobLogs` | Die Jobs jedes Benutzers sehen, nicht nur die eigenen | Nur Admins |
| `manageAllJobs` | Die Jobs jedes Benutzers abbrechen, löschen und neu starten; Löschen und Neustarten brauchen zusätzlich die beiden Optionen unten (ab 7.3.0). Ab 7.14.0 bricht die Jobs eines Formulars mit `abortable: false` nur ein Admin ab | Nur Admins |
| `showExtravars` | Die Extravars eines Formulars und eines Jobs sehen | Ein |
| `showDebugButtons` | Die Debug-Buttons eines Formulars sehen | Ein |
| `showArtifacts` | Die Artefakte eines Jobs sehen: was ein AWX-Job zurückgibt oder was ein Playbook mit `set_stats` gesammelt hat | Ein |
| `allowVerboseMode` | Jobs im ausführlichen Modus ausführen | Ein |
| `allowCheckMode` | Jobs im [Check-Modus](../jobs/actions.html#check-mode) ausführen, einem Probelauf (ab 7.13.0) | Ein |
| `allowJobRelaunch` | Einen Job mit den Formulardaten eines früheren Laufs neu starten | Nur Admins |
| `allowJobDeletion` | Jobs löschen: die eigenen oder mit `manageAllJobs` die aller Benutzer. Ohne sie bleibt der Job-Verlauf vollständig (ab 7.3.0) | Ein |
| `allowScheduledJobs` | Wiederkehrende und einmalige Zeitpläne erstellen und verwalten, auf der Seite **Zeitpläne** (siehe die Warnung unten) | Nur Admins |
| `allowPlannedJobs` | Einen Job einplanen, der einmal zu einer festgelegten Zeit läuft (**Später ausführen**) | Ein |
| `allowStoredJobs` | Die Daten eines Formulars speichern und später wieder laden | Ein |
| `allowStoredJobsShare` | Einen [gespeicherten Job](../jobs/stored-jobs.html) mit anderen Benutzern teilen, die ihn aus dem Formular laden; er bleibt der eigene (ab 7.5.0) | Nur Admins |
| `allowStoredJobsViewAll` | Die gespeicherten Jobs sehen und laden, die andere Benutzer geteilt haben (ab 7.5.0) | Nur Admins |
| `allowFileUploads` | Dateien über die Dateifelder eines Formulars hochladen (ab 7.3.0) | Ein |
| `allowApprovalDelegation` | Die eigenen Genehmigungen für eine Weile an einen anderen Benutzer übergeben, unter [Profil > Genehmigungen](../profile/approvals/delegating.html) (ab 7.12.0) | Ein |
| **Zugang und Integrationen** | | |
| `admin` | Admin sein wie die Mitglieder der Rolle `admin`: jedes Formular, der Designer, die Einstellungen und die Benutzer (ab 7.6.0) | Aus; für `admin` immer ein, für `default` nie |
| `allowLogin` | Sich bei AnsibleForms anmelden | Ein |
| `allowChat` | Den [Chat-Assistenten](../chat/) verwenden, wenn er aktiviert ist | Ein |
| `allowMcp` | Den [MCP-Server](../mcp/) von einem KI-Agenten aus verwenden, wenn er aktiviert ist | `allowChat` der Rolle |
| `allowApiTokens` | [API-Token](../profile/api-token.html) für Skripte erstellen, bis zur längsten Laufzeit, die die Instanz erlaubt (ab 7.3.0) | Nur Admins |
| `extendedTokenExpiration` | Auch API-Token erstellen, die nie ablaufen; erfordert `allowApiTokens` | Aus |

---

## Optionen, die andere einschließen

Manche Optionen schließen andere ein, und die Seite der Rolle zeigt die eingeschlossenen eingeschaltet und ausgegraut:

- **`showSettings`** gewährt auch `showAppearanceSettings`, `showAccessSettings`, `showConnectionsSettings`, `showObservability` und `showAuditLog`.
- **`manageAllJobs`** gewährt auch `showAllJobLogs`, da man die Jobs aller Benutzer sehen muss, um sie zu bearbeiten.
- **Die Design-Optionen** zählen nur mit `showDesigner`, und `extendedTokenExpiration` nur mit `allowApiTokens`.
- **`allowStoredJobsShare`** und **`allowStoredJobsViewAll`** zählen nur zusammen mit `allowStoredJobs`.

Bis 7.2.0 ließ `showAllJobLogs` einen Benutzer auch die angezeigten Jobs abbrechen und löschen; ab 7.3.0 braucht das `manageAllJobs`. Eine Rolle aus der Zeit vor 7.3.0 mit `extendedTokenExpiration` und ohne `allowApiTokens` erhält `allowApiTokens`, sodass sie ihre Token behält.

`designAllForms`, `designAllPlaybooks` und `designAllWorkflows` sind für Admins immer eingeschaltet, und was der Designer einem Benutzer ohne sie zeigt, beschreibt [Eingeschränkte Designer](../designer/#limited-designers).

`admin` macht die Benutzer einer Rolle zu Admins, egal wie die Rolle heißt: Sie erhalten bei der Anmeldung die Rolle `admin` mit deren Standardwerten. Nur ein Admin schaltet es für eine Rolle mit Mitgliedern ein oder fügt einer solchen Rolle Mitglieder hinzu, und ein Speichern der Rollen, das dem speichernden Admin die Admin-Rechte nehmen würde, wird abgelehnt.

---

## Wie sich mehrere Rollen kombinieren

**Nur Admins** bedeutet eingeschaltet für Benutzer mit der Rolle `admin` und ausgeschaltet für alle anderen. Passt ein Benutzer zu mehreren Rollen, werden die Optionen wie folgt kombiniert:

- **Zwischen den Rollen des Benutzers** ist eine Option nur an, wenn jede Rolle, die sie setzt, zustimmt: Ein explizites `false` gewinnt. `admin` ist die Ausnahme: Eine Rolle, die sie gibt, genügt.
- **Die Rolle `default`** ergänzt die Optionen, die keine andere Rolle des Benutzers setzt, als Standardwerte für alle.
- **Nirgends gesetzte Optionen** übernehmen den Standard aus der Tabelle.

`showExtraVars` mit großem V wird als andere Schreibweise von `showExtravars` akzeptiert; ist eine der beiden Schreibweisen `false`, ist die Option ausgeschaltet.

---

## Optionen, die Sie mit Vorsicht gewähren sollten

Zwei Optionen können mehr Schaden anrichten, als ihre Namen vermuten lassen: die eine durch das, was sie gibt, die andere durch das, was sie nimmt.

{: .warning }
> Behandeln Sie `allowScheduledJobs` als Option auf Admin-Ebene. Zeitpläne gehören nicht dem Benutzer, der sie erstellt hat: Jeder Benutzer mit der Option sieht alle Zeitpläne und kann sie ändern. Ein Zeitplan läuft außerdem mit Admin-Rechten, für jedes Formular, unabhängig von den eigenen Zugriffsrechten des Erstellers. Gewähren Sie sie nur Rollen, denen Sie wie Admins vertrauen würden.

{: .warning }
> `allowLogin: false` auf der Rolle `default` sperrt jeden Benutzer aus, dessen andere Rollen nicht `allowLogin: true` setzen, einschließlich der Admins. Gewähren Sie sie den Rollen, die sich anmelden müssen, wieder, bevor Sie speichern. Die App lehnt ein Speichern ab, das dem speichernden Admin die Anmeldung oder die Einstellungen nehmen würde, nicht aber den anderen Admins, und eine Änderung in Git wird darauf nicht geprüft.
