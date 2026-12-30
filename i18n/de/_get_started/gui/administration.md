---
layout: default
title: "Administration"
parent: "Rundgang durch die Oberfläche"
nav_order: 3
redirect_from:
  - /gui/settings.html
  - /gui/ldap-configuration.html
  - /gui/credential-manager.html
  - /gui/backups.html
  - /gui/restore.html
  - /gui/server-log.html
  - /gui/swagger-interface.html
translated_from: 6ec9ee75ea74b068a3176a6ea90526f731feaf60
---

# Administration
{: .no_toc }

Das Menü Einstellungen: das System, sein Erscheinungsbild, Zugriff und Verbindungen, und die Seiten unter Observability
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Das Menü Einstellungen

**Einstellungen** in der Kopfzeile öffnet die Administrationsseiten, im linken Menü gruppiert unter **System**, **Erscheinungsbild**, **Zugriff** und **Verbindungen**. Jeder Eintrag erscheint nur für einen Benutzer mit der Rollenoption, die seine Seite braucht: `allowBackupOps` für **Backups** und `showSettings` für jede andere Seite. Ab 7.3.0 öffnen drei Optionen einen Teil davon ohne den Rest:

| Rollenoption | Öffnet |
|---|---|
| `showAppearanceSettings` | Die Seiten unter **Erscheinungsbild** |
| `showAccessSettings` | Die Seiten unter **Zugriff**, außer **LDAP**, **SSO** und **Anmeldedaten**, ab 7.13.0; ändern lässt sich nur, was nicht mehr Rechte hat als der Benutzer selbst |
| `showConnectionsSettings` | Die Seiten unter **Verbindungen**, außer **Syslog** und **Tracing**, und **Anmeldedaten** (ab 7.15.0 unter **Zugriff**), **SSH**, **Chat-Assistent** und **MCP** (ab 7.14.0 unter **System**); Repositories, Secret Stores und geschützte Anmeldedaten zu ändern bleibt Sache eines Admins |

Siehe [Rollen](../repositories/role-options.html) für die Rollenoptionen.

---

## Listen und Datensatzseiten

Ab 7.3.0 teilen sich die Einstellungslisten und Datensatzseiten ein Layout, mit ihren Bedienelementen in einer eigenen Zeile unter dem Titel:

| Teil | Wie es funktioniert |
|---|---|
| Suchfeld | Auf jeder Einstellungs- und Datensatzseite das Erste in dieser Zeile. Ein Wort grenzt alle Tabs auf einmal ein: die passenden Felder, Zeilen oder Einträge erscheinen unter dem Namen ihres Tabs |
| Seitengröße | Eine Tabelle zeigt so viele Zeilen, wie auf den Bildschirm passen, bis eine Seitengröße gewählt wird: 10, 20, 50 oder 100 |
| Spalten | Jede benannte Spalte sortiert, und eine leere Zelle zeigt `–`. Ab 7.1.0 ändert das Ziehen der Linie rechts an einer Spaltenüberschrift die Breite der Spalte; ein Doppelklick gibt ihr die eigene Breite zurück |
| Schaltfläche **Spalten** | Blendet Spalten ein oder aus. **Als Vorlage speichern** behält die Auswahl unter einem Namen, in diesem Browser |
| **CSV exportieren** | Speichert die angehakten Zeilen, oder jede Zeile, die die Suche behält, wenn keine angehakt ist, mit all ihren Spalten |
| Kontrollkästchen | Zeilen haben sie nur dort, wo sich mit den angehakten Zeilen etwas tun lässt, und das Zeilenmenü (⋮) bietet dieselbe Aktion an |
| Zeilenmenü | Kurze Beschriftungen, etwa **Bearbeiten** und **Löschen**. Eine Liste mit einer Spalte **Aktiviert** hat sie an erster Stelle und bietet in jedem Zeilenmenü **Aktivieren** oder **Deaktivieren** an, je nachdem, was zutrifft |

Die Listen mit einer Spalte **Aktiviert** sind die SSO-Anbieter, die LDAP-Verzeichnisse, die Runner, die Zeitpläne, die Benachrichtigungskanäle, die Syslog-Server, die Ankündigungen, die Labels und die Versionen des Haftungsausschlusses und ab 7.9.0 die Repositories, die Registries, die Anmeldedaten, die Secret Stores, die Datenbanken und die Builder und ab 7.13.0 die Trace-Collectors.

---

## System

Die Instanz selbst: ihre Einstellungen, ihre Backups und, ab 7.14.0, ihr SSH-Schlüssel, ihr Chat-Assistent und ihr MCP-Server.

| Seite | Wofür sie da ist |
|---|---|
| **Allgemein** | Die Umgebungsvariablen des Servers, in Tabs, ab 7.14.0 **Server**, **Datenbank**, **Ordner**, **Aufbewahrung**, **Backups**, **Git**, **YTT** und **Protokollierung**. Es fehlen die, die eine andere Seite ändert (**Jobs**, **Sicherheit**, **MCP**, **Chat-Assistent**, die [Systemaufgaben](../jobs/system-tasks.html)), und die, die nur die Umgebung setzt, etwa `OTEL_*`. Siehe [Umgebungsvariablen](../customization/). |
| **Jobs** | Ab 7.14.0, wie die Jobs laufen und was ein Start darf, in Tabs: **Start**, **Ausgabe**, **Grenzen**, **Uploads** und **AWX / Ascender**. Bis 7.13 standen diese Einstellungen unter **Allgemein**. Siehe [Funktionen](../customization/features.html). |
| **Backups** | Backups der Datenbank und der lokalen Ordner des Designers erstellen, wiederherstellen und löschen. Siehe [Backups](../production/backups.html). |
| **SSH** | Das Schlüsselpaar, mit dem sich die App mit Git verbindet, und die bekannten Hosts. Bis 7.13 unter **Verbindungen**. Siehe [SSH](../repositories/authentication.html#ssh-with-the-generated-key). |
| **Sicherheit** | Ab 7.14.0 die Regeln, die die Instanz schützen, in Tabs: **Anmeldung**, **Token**, **HTTPS**, **Header** und **Ausdrücke**. Bis 7.13 standen diese Einstellungen unter **Allgemein**. Siehe [Sicherheitsvariablen](../customization/security.html). |
| **Chat-Assistent** | Der KI-Anbieter des Chat-Assistenten. Bis 7.13 unter **Verbindungen**. Siehe [Chat-Assistent](../chat/). |
| **MCP** | Der MCP-Server für KI-Agenten. Bis 7.13 unter **Verbindungen**. Siehe [MCP](../mcp/). |

![Einstellungen > Allgemein](../assets/screenshots/settings.jpg)

### Backups

Die Liste der Backups, nächtliche und manuelle: **Backup erstellen** erstellt sofort eines, und das Menü einer Zeile hat **Öffnen**, **Herunterladen**, **Wiederherstellen** und **Löschen**. Ab 7.11.0 holt **Backup importieren** ein heruntergeladenes Backup herein, von diesem oder einem anderen Host.

![Einstellungen > Backups](../assets/screenshots/backups.jpg)

### Wiederherstellen

**Wiederherstellen** zeigt, was das Backup enthält, und stellt es dann wieder her; **Vor dem Wiederherstellen ein neues Backup erstellen (empfohlen)** ist standardmäßig angehakt.

![Ein Backup wiederherstellen](../assets/screenshots/restore.jpg)

---

## Erscheinungsbild

Wie die Instanz für alle aussieht, und die Meldungen, die sie zeigt.

| Seite | Wofür sie da ist |
|---|---|
| **Standardwerte** | Theme, Sprache, Formularansicht, Zeitzone, Datumsformat und Menübreite für Benutzer, die keine gewählt haben. Siehe [Standardwerte](../appearance.html#defaults). |
| **Branding** | Ab 7.12.0 eine Seite mit drei Tabs: der [Name](../appearance.html#name) der Anwendung, das [Logo](../appearance.html#logo) in der Kopfzeile und das [Symbol](../appearance.html#icon) im Browser-Tab. |
| **Links** | Der Designer-Link, ab 7.14.0 der Observability-Link und Ihre eigenen Links und Menüs in der Kopfzeile. Siehe [Links](../appearance.html#links). |
| **Labels** | Labels neben dem Logo, etwa PRODUCTION und EU. Siehe [Labels](../appearance.html#labels). |
| **Ankündigungen** | Meldungen unter der Kopfzeile, jede von ihrem Beginn bis zu ihrem Ende. Siehe [Ankündigungen](../announcements.html). |

---

## Zugriff

Wer sich anmelden darf und was er danach tun darf.

| Seite | Wofür sie da ist |
|---|---|
| **Haftungsausschluss** | Bedingungen, die jeder Benutzer einmal akzeptiert, und wer welche Version akzeptiert hat. Siehe [Haftungsausschluss](../disclaimer.html). |
| **Benutzer** | Die lokalen Benutzer sowie die aus LDAP und Single Sign-on. Siehe [Benutzer und Gruppen](../users-and-groups.html). |
| **Gruppen** | Die lokalen Gruppen sowie die aus LDAP und Single Sign-on. Siehe [Benutzer und Gruppen](../users-and-groups/local-group.html). |
| **Rollen** | Die Rollen: wer sie hat und was sie erlauben. Siehe [Rollen](../repositories/roles.html). |
| **Vertretungen** | Wer für wen genehmigt, solange er abwesend ist, ab 7.12.0. Siehe [Vertretungen verwalten](../profile/approvals/managing.html). |
| **LDAP** | Anmeldung mit einem LDAP-Verzeichnis oder Active Directory. Siehe [LDAP](../authentication/ldap.html). |
| **SSO** | Single Sign-on mit Entra ID oder OpenID-Connect-Anbietern. Siehe [Authentifizierung](../authentication/). |
| **Anmeldedaten** | Die Konten und Secrets, die Formulare, Playbooks und Verbindungen verwenden. Bis 7.14 unter **Verbindungen**. Siehe [Anmeldedaten](../credentials.html). |

![Zugriff > LDAP, das Hauptverzeichnis](../assets/screenshots/ldap.jpg)

![Zugriff > Anmeldedaten, der Tab Anmeldung von Anmeldedaten](../assets/screenshots/credentials.jpg)

---

## Verbindungen

Die Systeme, die AnsibleForms erreicht, und womit es sich bei ihnen anmeldet.

| Seite | Wofür sie da ist |
|---|---|
| **Repositories** | Die Git-Repositories, aus denen die Formulare und Playbooks kommen. Siehe [Git-Repositories](../repositories/). |
| **Registries** | Die Container-Registries, in die die Ausführungsumgebungen gepusht werden, ab 7.9.0. Siehe [Registries](../registries.html). |
| **Secret Stores** | HashiCorp Vault und CyberArk, aus denen sich Anmeldedaten lesen lassen. Siehe [Secret Stores](../secret-stores/). |
| **Datenbanken** | Die Datenbanken, die Formulare abfragen, jede mit ihren Anmeldedaten. Siehe [Datenbanken](../databases.html). |
| **Runner** | Wo Jobs laufen: AnsibleForms-Runner für Playbooks und AWX und Ähnliches für Vorlagen. Siehe [Runner](../runners.html). |
| **Builder** | Die Builder, die die Images der Ausführungsumgebungen bauen, ab 7.9.0. Siehe [AnsibleForms-Builder](../rte/builder.html). Der Tab **Einstellungen** jedes Builders legt **Max. gleichzeitige Builds** fest. |
| **Benachrichtigungen** | SMTP-Server, Slack, Microsoft Teams, Telegram und Webhooks. Siehe [Benachrichtigungskanäle](../notification-channels.html). |
| **Syslog** | Syslog-Server, die das Serverprotokoll, das Audit-Protokoll oder beides empfangen. Siehe [Syslog](../production/logs.html#syslog). |
| **Tracing** | Die Collectors, an die der OpenTelemetry-Trace jedes Jobs gesendet wird, ab 7.13.0. Siehe [Tracing](../production/tracing.html). |

---

## Observability

Wie es der Instanz geht und was auf ihr passiert ist, ab 7.13.0 unter **Observability** in der Kopfzeile. Die Seiten unten sind die von 7.14.0; siehe [Die Seiten unter Observability](../observability/).

| Seite | Was sie zeigt |
|---|---|
| [**Zusammenfassung**](../observability/summary.html) | Was Aufmerksamkeit braucht, die Jobs eines Zeitraums und das System auf einen Blick |
| [**Jobs**](../observability/jobs.html) | Die Jobs, die jetzt geplant sind, laufen und warten, und die in einem Zeitraum beendeten |
| [**Topologie**](../observability/topology.html) | Die Controller-Knoten, die Runner und die Builder, und wie jeder verbunden ist |
| [**Status**](../observability/status.html) | Der Zustand der Instanz und der Systeme, von denen sie abhängt |
| [**Einblicke**](../observability/insights.html) | **Formularläufe**, **Host-Änderungen**, **Host-Fehler** und **Genehmigungen**: was die letzten Tage ergeben haben |
| [**Ressourcen**](../observability/resources.html) | **Rechenleistung**, **Arbeitsspeicher**, **Netzwerk** und **Speicher**: was der Server nutzt |
| [**Verbindungen**](../observability/connections.html) | **Repositories**, **Runner**, **Builder** und **Benachrichtigungen**: ob sie funktionieren und nachkommen |
| [**Audit-Protokoll**](../observability/audit-log.html) | Wer was geändert hat und ob es erlaubt war |
| [**Serverprotokoll**](../production/logs.html) | Das eigene Protokoll des Servers, zur Fehlersuche |

### Serverprotokoll

Die Zeilen des Protokolls für den neben dem Titel gewählten Zeitraum, beim Öffnen heute, die neueste zuerst und laufend ergänzt, während sie geschrieben werden. Karten und ein Diagramm zählen die Fehler und die Warnungen, und ein Klick auf einen Tag des Diagramms zeigt nur diesen Tag. Das Suchfeld findet einen Text in den Zeilen, und **CSV exportieren** speichert die gefundenen. Siehe [Die Seite Serverprotokoll](../production/logs.html#the-server-log-page).

![Observability > Serverprotokoll](../assets/screenshots/logs.jpg)

---

## API-Dokumentation

**API-Dokumentation** im Hilfemenü (das Fragezeichen in der Kopfzeile) verlinkt auf die Swagger UI der REST-API unter `/api/v2/docs`. Siehe [API](../api/).

![Swagger-Oberfläche](../assets/screenshots/swagger.jpg)
