---
layout: default
title: "Betrieb in Produktion"
nav_order: 1
permalink: /production/
translated_from: 0e667e2eaf74ea7f834d8d58dafd57d0ecb39552
---

# Betrieb in Produktion
{: .no_toc }

Eine Instanz veröffentlichen, sichern und überwachen, auf die sich Menschen verlassen
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Vor dem Livegang

Mit den Standardwerten läuft eine Instanz schnell, aber mehrere davon sind nur für einen ersten Eindruck gedacht. AnsibleForms protokolliert beim Start eine Warnung `[SECURITY]`, wenn `ENCRYPTION_SECRET` oder `ACCESS_TOKEN_SECRET` nicht gesetzt ist, und die Seite **Status** meldet die Backups, die Aufbewahrungseinstellungen und den Ausdrucks-Sanitizer.

---

## Checkliste für die Produktion

Gehen Sie diese Punkte einmal durch, bevor sich Benutzer auf die Instanz verlassen, und erneut nach einem größeren Upgrade:

| Punkt | Was zu tun ist | Details |
|------|------------|---------|
| Admin-Passwort | Das Passwort des lokalen Admin-Kontos ändern | [Härtung](../security/hardening.html#the-admin-account) |
| Verschlüsselungsgeheimnis | [`ENCRYPTION_SECRET`](../customization/security.html#env_ENCRYPTION_SECRET) setzen, bevor Sie Anmeldedaten speichern | [Verschlüsselungsschlüssel](../security/secrets.html#the-two-master-secrets) |
| Token-Geheimnis | [`ACCESS_TOKEN_SECRET`](../customization/security.html#env_ACCESS_TOKEN_SECRET) setzen, damit Sitzungen einen Neustart überstehen | [Verschlüsselungsschlüssel](../security/secrets.html#the-two-master-secrets) |
| HTTPS | TLS mit Ihrem eigenen Zertifikat terminieren, nicht mit dem Beispielzertifikat | [HTTPS](../security/https.html) |
| Reverse Proxy | Die Instanz hinter einem Proxy veröffentlichen, optional unter [`BASE_URL`](../customization/server.html#env_BASE_URL) | [Reverse Proxy](reverse-proxy.html) |
| Schema-Endpunkt | [`ALLOW_SCHEMA_CREATION`](../customization/server.html#env_ALLOW_SCHEMA_CREATION) auf `0` setzen, sobald das Schema existiert | [Härtung](../security/hardening.html#the-database) |
| Ausgehende Aufrufe | REST-Ausdrücke mit [`REST_DENIED_HOSTS`](../customization/security.html#env_REST_DENIED_HOSTS) einschränken | [Härtung](../security/hardening.html#expressions-and-outbound-calls) |
| Optionale Funktionen | MCP und den Chat-Assistenten ausgeschaltet lassen, sofern Sie sie nicht verwenden | [Härtung](../security/hardening.html#optional-features) |
| Backups | Prüfen, dass das nächtliche Backup funktioniert, und es auf einen anderen Host kopieren | [Backups](backups.html) |
| Aufbewahrung | Entscheiden, wie lange Jobs und Audit-Einträge aufbewahrt werden | [Protokolle](logs.html#retention) |

---

## In diesem Abschnitt

Jedes Thema hat eine eigene Seite; die Absicherung der Instanz wird unter [Härtung](../security/hardening.html) behandelt:

| Seite | Inhalt |
|---|---|
| [Netzwerk](../network.html) | Ein Reverse Proxy vor AnsibleForms und HTTPS |
| [Backups](backups.html) | Nächtliche Backups, was sie enthalten, Wiederherstellungen und was sonst noch zu sichern ist |
| [Die Seiten unter Observability](../observability/) | Wie es der Instanz gerade geht und was auf ihr passiert ist |
| [Serverprotokoll](logs.html) | Protokolldateien, Syslog und wie lange Jobs und Audit-Einträge aufbewahrt werden |
| [Skalierung](scaling.html) | Mehrere Controller-Knoten mit einem Worker; der Runner hat einen eigenen Abschnitt, [AnsibleForms-Runner](../rte/runner/) |
| [Überwachung](monitoring.html) | Health-Probes für einen Load Balancer oder Kubernetes und Prometheus-Metriken |
| [Tracing](tracing.html) | Ein OpenTelemetry-Trace jedes Jobs, für Jaeger oder Grafana Tempo |
| [Wartung](../maintenance.html) | Die Aufgaben, die AnsibleForms von selbst ausführt, und die Bereinigung alter Jobs |
