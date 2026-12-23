---
layout: default
title: "Fehlerbehebung"
parent: "AnsibleForms-Builder"
nav_order: 6
translated_from: 9d17a2672db9f0bc5f2d01b436c45924c206af56
---

# Fehlerbehebung
{: .no_toc }

Was die Meldungen des Builders bedeuten und was Sie prüfen sollten
{: .fs-6 .fw-300 }

---

Für Administratoren, deren Builder nicht startet, nicht aufgenommen wird oder nicht pusht.

Das Log des Builders sagt, warum er nicht starten oder beitreten kann; die Fehler eines Builds stehen im Log seines Jobs.

| Was Sie sehen | Was Sie prüfen |
|---|---|
| `buildkitd stopped`, `failed to setup UID/GID map` | Starten Sie ihn mit den zwei Sicherheitsoptionen, oder setzen Sie `BUILDKIT_HOST`. Unter rootless Podman fügen Sie `--user 0 --privileged` hinzu |
| `violates PodSecurity`, kein Pod startet | Sein Namespace ist nicht auf der Stufe **privileged**: Labeln Sie ihn, oder setzen Sie `builder.buildkitHost` |
| Eine Verbindung mit 401 abgewiesen | Sein `RTE_NAME` oder `RTE_TOKEN` ist nicht der Name des Builders und das Token seiner Anmeldedaten, oder das Beitritts-Token ist aufgebraucht, abgelaufen oder widerrufen |
| Eine Verbindung mit 409 abgewiesen | Ein Runner, kein Builder, trägt seinen Namen: Setzen Sie einen anderen `RTE_NAME` |
| `waiting for an admin to approve it` | Geben Sie ihn unter **Einstellungen > Verbindungen > Builder** frei |
| **Bauen** meldet `No builder is online` | Starten Sie einen Builder, geben Sie ihn frei und schalten Sie ihn unter **Einstellungen > Verbindungen > Builder** ein |
| `cannot build linux/arm64` oder `linux/amd64` | Der Host hat kein QEMU für die andere Architektur: siehe [amd64 und arm64](architectures.html) |
| Ein Build wartet mit `Waiting for a free slot` | Der Builder führt so viele Builds aus, wie er darf: Erhöhen Sie **Max. gleichzeitige Builds** im Tab **Einstellungen**, oder fügen Sie einen Builder hinzu |
| Ein Push meldet `unauthorized` | Benutzer, Passwort oder Token der Anmeldedaten der Registry: **Verbindung testen** auf der Registry prüft sie |
| Ein Push meldet `x509: certificate signed by unknown authority` | Die Registry hat ein selbstsigniertes Zertifikat: Schalten Sie ihre **TLS-Prüfung** aus |
| `server gave HTTP response to HTTPS client` | Die Registry antwortet über reines http: Eine Registry wird nur über https erreicht |
| **Bauen** meldet `The registry '<name>' is disabled` | Die Registry ist ausgeschaltet: Schalten Sie sie unter **Verbindungen > Registries** ein |
| `the signing key does not open with its password` | Das Passwort der Signaturschlüssel-Anmeldedaten ist nicht das des Schlüssels; das Image ist gepusht, unsigniert |
