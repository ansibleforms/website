---
layout: default
title: "Status"
nav_order: 5
translated_from: 5ef83be5b4dd529b56f7c7bb0a9b529a97eda2a8
---

# Status
{: .no_toc }

Der Zustand der Instanz und der Systeme, von denen sie abhängt
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Prüfungen

Die Seite **Status** unter **Observability > Übersicht** zeigt Benutzern mit der Rollenoption `showSettings` oder `showObservability`, wie es der Instanz geht. Sie liest nur, daher sendet ein Aktualisieren nie eine Mail und startet nie einen Job. Sie hat zwei Tabs, und die Anzahl der Probleme erscheint in der Beschriftung des Tabs **Prüfungen**.

Jede Prüfung ist grün (in Ordnung), gelb (braucht Aufmerksamkeit) oder rot (ein Problem), mit Details beim Aufklappen der Zeile:

| Prüfung | Was sie betrachtet |
|-------|------------------|
| Datenbankverbindung | Die Datenbank antwortet |
| Datenbankbenutzer | Gelb, wenn der Benutzer Rechte auf jede Datenbank hat, wie `root`, statt nur auf `AnsibleForms.*` |
| Datenbankschema | Jede Tabelle, jede Spalte und jeder Index dieser Version existiert, sonst mit Angabe des fehlgeschlagenen Patches; gelb, wenn nur ein Index fehlt |
| Zeitplaner | Ein Worker führt die Systemaufgaben aus, und keine davon hat aufgehört, eingeplant zu werden |
| Knoten | Die Prozesse in der Datenbank, gelb, wenn sie unterschiedliche Versionen ausführen |
| Jobs | Laufende Jobs und Jobs, die auf Genehmigung warten, gelb, wenn ein Job länger als 24 Stunden gelaufen ist |
| Backup-Werkzeuge | Der Dump-Befehl von [`MYSQLDUMP_COMMAND`](../customization/retention.html#env_MYSQLDUMP_COMMAND) existiert, und seine Version |
| Letztes Backup | Gelb, wenn es keines gibt oder das neueste älter als zwei Tage ist, rot, wenn es keinen brauchbaren Dump hat |
| Designer-Sperre | Wer die Designer-Sperre hält, gelb, wenn sie länger als 8 Stunden gehalten wurde |
| Repositories | Rot, wenn ein Repository fehlgeschlagen ist oder kein Arbeitsverzeichnis auf der Festplatte hat |
| Konfigurations-Seed | Die Datei des [Config-Seeds](../seed/) ist lesbar und lässt sich parsen, und ihr letztes Neuladen hat funktioniert |
| Secret Stores | Jeder Secret Store antwortet, gelb, wenn das Token eines HashiCorp Vault innerhalb von 7 Tagen abläuft |
| Runner | Jeder Runner antwortet und kann Jobs ausführen, gelb, wenn es keinen gibt oder keinen Standard-AnsibleForms-Runner |
| Server-Ausdrücke | Gelb, wenn [`EXPRESSION_SANITIZER`](../customization/security.html#env_EXPRESSION_SANITIZER) `legacy` ist |
| Geheimnisse | Gelb, wenn `ENCRYPTION_SECRET` der öffentlich bekannte Standard ist oder `ACCESS_TOKEN_SECRET` nicht gesetzt ist |
| LDAP | Die Server jedes aktivierten LDAP-Verzeichnisses sind erreichbar, ohne sich an ihnen anzumelden. Gelb, wenn einer von mehreren nicht antwortet oder ein TLS-Zertifikat innerhalb von 14 Tagen abläuft, rot, wenn es abgelaufen ist |
| Job-Speicher | Die Größe der Job-Tabellen, gelb über 1 GB, wenn keine Job-Aufbewahrung gesetzt ist |
| Beschreibbare Ordner | In jeden konfigurierten Ordner lässt sich schreiben |
| Speicherplatz | Die Festplatte mit den Backups, gelb ab 85 % Belegung und rot ab 95 % |

Ein ausgeschaltetes Repository, ein ausgeschalteter Secret Store oder ein ausgeschalteter Runner wird ab 7.13.0 nicht geprüft: Die Details der Zeile nennen es.

---

## Informationen

Fakten über die Instanz ohne Bewertung, das Erste, wonach ein Support-Gespräch fragt: die Version von AnsibleForms, die Basis-URL, Version und Host der Datenbank, die Konfigurationsquelle, der Config-Seed, die Aufbewahrungseinstellungen, die Authentifizierungsmethoden, der Server des aktiven [Mailkanals](../notification-channels.html), Protokollstufe und -pfad, die Betriebszeit, die Zeitzone, die Node.js-Version und die Plattform.

Die Seite liest `/api/v2/health`, das einen angemeldeten Benutzer mit `showSettings` oder `showObservability` braucht. Für ein Überwachungssystem verwenden Sie stattdessen die Probes und die Metriken unter [Überwachung](../production/monitoring.html).
