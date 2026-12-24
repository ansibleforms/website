---
layout: default
title: "Die Seite eines Anmeldedaten-Eintrags"
parent: "Anmeldedaten"
nav_order: 3
translated_from: bb8842a910ec91e2d7bf628e0f87b78da819a09a
---

# Die Seite eines Anmeldedaten-Eintrags
{: .no_toc }

Die Tabs eines Eintrags und was ihn verwendet
{: .fs-6 .fw-300 }

Die Seite eines Anmeldedaten-Eintrags zeigt die Schritte seines Dialogs als Tabs, dazu was ihn verwendet:

| Tab | Was er enthält |
|---|---|
| Details | Name und Beschreibung, ab 7.9.0 am Ende der Schalter **Aktiviert**, geschrieben mit **Speichern** (siehe [Anmeldedaten ausschalten](../credentials.html#turning-a-credential-off)). |
| Typ | Wofür die Anmeldedaten sind. Er wird beim Anlegen der Anmeldedaten gewählt und lässt sich nicht ändern: Für einen anderen Typ legen Sie neue Anmeldedaten an. |
| Anmeldung | Jedes Feld seines Typs, wie im Schritt **Anmeldung** des Dialogs: der Benutzer, das Passwort und wo er sich anmeldet (Host und Port, die Datenbank, der Mail-Server, die Server des Verzeichnisses, der Tenant oder Issuer, die Adresse des Servers und sein TLS). Bei CyberArk-Anmeldedaten AppID, Client-Zertifikat und Schlüssel. Ab 7.6.0 die Auswahl, wie er sich anmeldet, und bei SSH-Anmeldedaten privater Schlüssel und Passphrase. Der private Schlüssel eines Signaturschlüssels wird hier nicht gezeigt: Um ihn zu ändern, fügen Sie einen neuen Signaturschlüssel hinzu und wählen stattdessen diesen. |
| Speicher | Datenbank oder Secret Store sowie der Store und die Referenz. Nicht für CyberArk und HashiCorp Vault. |
| Verwendet von | Alles, was diese Anmeldedaten nennt: Secret Stores, Benachrichtigungskanäle, Repositories, LDAP-Verzeichnisse, SSO-Anbieter, Runner, [Datenbanken](../databases.html) (ab 7.5.0), [Registries](../registries.html) (ab 7.9.0), [Trace-Collectors](../production/tracing.html) (ab 7.13.0), der Chat-Assistent, Formulare und die Workflows des Designers. Ab 7.10.0 auch die Formulare, die beim Ausführen einen Namen bilden, der zu diesem passt, etwa `$(env)-db`. Eine Zeile öffnet das Element. |

Das Passwort wird im Tab **Anmeldung** eingegeben und nach dem Speichern nie wieder angezeigt: Leer gelassen bleibt das gespeicherte erhalten. Dasselbe gilt für den Client-Schlüssel von CyberArk-Anmeldedaten und ab 7.6.0 für den privaten Schlüssel und die Passphrase von SSH-Anmeldedaten.

Ab 7.6.0 gilt das nur, solange die Anmeldeart gleich bleibt. Geändert (SSH **Privater Schlüssel** auf **Passwort** und zurück, SMTP **Keine Anmeldung** auf **Anmeldung**, Entra ID **Zertifikat** auf **Geheimnis** und zurück, **Token** auf **Passwort** und zurück), passt nichts Gespeichertes mehr: Das neue Geheimnis ist erforderlich, und **Speichern** verlangt es. SSH-Anmeldedaten, die auf **Passwort** geändert werden, verwerfen beim **Speichern** den gespeicherten privaten Schlüssel und die Passphrase, wie der Tab unter der Auswahl sagt. Mit **In einen Schlüssel schreiben** im Tab **Speicher** gibt es nur die Auswahlen mit Passwort, siehe [Wie sich Anmeldedaten anmelden](types.html#how-a-credential-signs-in).

Oben rechts befinden sich **Verbindung testen** (nur bei Datenbank-Anmeldedaten), **Löschen** und **Speichern**.

Die Beschreibung ist ab 7.13.0 optional; davor verlangte diese Seite eine.

Ab 7.3.0 werden **Löschen** und ein neuer Name abgewiesen, solange **Verwendet von** etwas anderes als Formulare und Workflows auflistet, siehe [Verwendete Anmeldedaten](../credentials.html#credentials-in-use).

Im [Config-Seed](../seed/) deklarierte Anmeldedaten sind auf dieser Seite schreibgeschützt: Ändern Sie sie stattdessen in der Seed-Datei.
