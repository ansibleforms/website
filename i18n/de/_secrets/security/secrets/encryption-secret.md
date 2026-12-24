---
layout: default
title: "Das Verschlüsselungs-Secret"
parent: "Verschlüsselungsschlüssel"
nav_order: 1
translated_from: 7b50556f4e7e5fe2339245933369396d4add8247
---

# Das Verschlüsselungs-Secret
{: .no_toc }

Was es verschlüsselt, wie Sie ein gutes erzeugen und welche Server es brauchen
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Für Administratoren: [`ENCRYPTION_SECRET`](../../customization/security.html#env_ENCRYPTION_SECRET) ist der Schlüssel jedes in der Datenbank gespeicherten Secrets.

---

## Was er verschlüsselt

Jedes gespeicherte Secret wird mit AES-256 verschlüsselt, mit einem eigenen zufälligen Startwert, sodass zwei gleiche Passwörter in der Datenbank nicht gleich aussehen:

| Gespeichertes Secret | Wo Sie es eingeben |
|---|---|
| Passwörter, Token, Client-Schlüssel und Passphrasen von Schlüsseln | [Anmeldedaten](../../credentials.html) |
| Webhook-Adressen von Slack und Teams | [Benachrichtigungskanäle](../../notification-channels.html) |
| Der API-Schlüssel des Modells, wenn er ohne Anmeldedaten angegeben wurde | Der [Chat-Assistent](../../chat/) im Config-Seed oder in einem Repository; die App verlangt Anmeldedaten |
| Die Facts und Variablen eines pausierten Playbooks, bis sein Job endet | Nirgends: Die [Checkpoints](../../jobs/pausing.html) bewahren sie auf |
| Die Passwortfelder eines gestarteten Jobs, ab 7.13.0 | Das Formular |

Die Passwortfelder der Jobs werden nicht neu verschlüsselt, wenn [sich der Schlüssel ändert](changing.html). Der Neustart eines Jobs, der mit dem alten Schlüssel angelegt wurde, wird dann abgelehnt, außer [`ENCRYPTION_SECRET_PREVIOUS`](../../customization/security.html#env_ENCRYPTION_SECRET_PREVIOUS) enthält diesen Schlüssel noch: Starten Sie das Formular erneut und geben Sie das Passwort ein.

Diese hängen nicht von ihm ab:

- **Passwörter lokaler Benutzer** werden als Einweg-Hash aufbewahrt, sodass niemand sie zurücklesen kann, mit oder ohne den Schlüssel.
- **Sitzungen und API-Token** werden mit [`ACCESS_TOKEN_SECRET`](../../sessions-and-tokens/signing-key.html) signiert.
- **Secrets in einem [Secret Store](../../secret-stores/)** bleiben dort; nur die Anmeldung des Stores selbst liegt in der Datenbank.

---

## Einen guten Schlüssel erzeugen

Dies erzeugt 32 zufällige Zeichen, mehr kann der Schlüssel nicht aufnehmen:

```bash
openssl rand -base64 24
```

| Regel | Warum |
|---|---|
| 32 Zeichen | Nur die ersten 32 zählen. Ein kürzerer wird mit einem Text aufgefüllt, der im Quellcode öffentlich ist, und ist daher schwächer, als er aussieht |
| Einfache Buchstaben, Ziffern und Zeichen, keine Akzente oder Umlaute | Enthält er einen Buchstaben mit Akzent oder Umlaut, lässt sich nichts verschlüsseln |
| Nicht derselbe wie `ACCESS_TOKEN_SECRET` | Wird einer bekannt, verrät er den anderen nicht |

---

## Den Schlüssel setzen

Setzen Sie ihn in der Umgebung des Servers, bevor Sie die ersten Anmeldedaten speichern:

| Wo der Server läuft | Wo Sie ihn setzen |
|---|---|
| Kubernetes | Die Values des Charts, ein erzeugtes `Secret` oder ein eigenes: siehe [Kubernetes](../../installation/kubernetes.html#3-set-the-credentials) |
| Docker und Podman | Die Umgebungsdatei der App: siehe [Docker](../../installation/docker.html) |
| Native Installation | `app.env`: siehe [Nativ](../../installation/native.html) |

Die Einstellungsseiten verweigern seine Bearbeitung, und die API gibt ihn nie zurück.

---

## Welche Server ihn brauchen

Jeder Server, der die Datenbank liest, braucht denselben Wert:

| Server | Braucht ihn |
|---|---|
| Jeder Controller-Knoten und der Worker | Ja, auf allen denselben: siehe [Skalierung](../../production/scaling.html) |
| Ein Runner in einem Socket-Modus, `outbound` oder `inbound` | Nein |
| Ein [Node-Runner](../../rte/run.html) im veralteten Datenbankmodus, der sich selbst registriert | Ja, siehe [Modi](../../rte/modes.html) |

Geben Sie ihn sonst nirgends weiter: Mit dem Schlüssel und einer Kopie der Datenbank kann jeder jedes gespeicherte Secret lesen.
