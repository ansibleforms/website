---
layout: default
title: "Den Schlüssel ändern"
parent: "Verschlüsselungsschlüssel"
nav_order: 2
translated_from: a7cd3875c1107a49754255c8ee082f2be4f34eb9
---

# Den Schlüssel ändern
{: .no_toc }

Ihn zum ersten Mal setzen oder ersetzen, ohne ein gespeichertes Secret zu verlieren
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Für Administratoren: Ab 7.3.0 verschlüsselt ein neues `ENCRYPTION_SECRET` beim nächsten Start jedes gespeicherte Secret neu. In älteren Releases muss jedes Secret erneut eingegeben werden.

---

## Funktionsweise

Das erledigt der Worker bei seinem Start, bevor irgendetwas anderes ein Secret schreibt:

1. Er stellt fest, mit welchem Schlüssel die gespeicherten Secrets verschlüsselt wurden: dem neuen, dem vorherigen oder dem öffentlichen Standardschlüssel.
2. Er entschlüsselt jedes Secret mit diesem Schlüssel und verschlüsselt es mit dem neuen.
3. Er speichert alle auf einmal: Schlägt etwas fehl, wird nichts geändert, und der Server startet nicht.

Eine Instanz ohne `AF_ROLE` ist ihr eigener Worker, daher genügt ihr Neustart.

---

## Was zu setzen ist

Das hängt vom bisher verwendeten Schlüssel ab:

| Bisher | Was zu setzen ist |
|---|---|
| Kein `ENCRYPTION_SECRET`, also der öffentliche Standardschlüssel | Nur `ENCRYPTION_SECRET`, auf den neuen Schlüssel |
| Ein eigener Schlüssel | `ENCRYPTION_SECRET` auf den neuen Schlüssel und [`ENCRYPTION_SECRET_PREVIOUS`](../../customization/security.html#env_ENCRYPTION_SECRET_PREVIOUS) auf den alten, für einen Start |

---

## Schritt für Schritt

Für einen einzelnen Server, mit dem alten Schlüssel zur Hand:

1. Erstellen Sie ein [Backup](../../production/backups.html) und bewahren Sie den alten Schlüssel in Ihrem Secret-Manager auf: Das Backup lässt sich nur mit diesem lesen.
2. Lassen Sie pausierte Playbooks zu Ende laufen. Was sie gespeichert haben, wird nicht neu verschlüsselt, daher können sie nach einem Neustart mit dem neuen Schlüssel nicht weiterlaufen.
3. Setzen Sie die Variablen wie oben, zum Beispiel:

   ```bash
   ENCRYPTION_SECRET=<the new key>
   ENCRYPTION_SECRET_PREVIOUS=<the old key>
   ```

4. Starten Sie den Server neu und suchen Sie diese Zeile in seinem Log:

   ```
   [SECURITY] Re-encrypted 14 stored secrets from ENCRYPTION_SECRET_PREVIOUS with ENCRYPTION_SECRET
   ```

5. Entfernen Sie `ENCRYPTION_SECRET_PREVIOUS` und starten Sie noch einmal neu.
6. Bewahren Sie den neuen Schlüssel in Ihrem Secret-Manager auf.

---

## Mit mehreren Knoten

Ein Controller-Knoten mit dem alten Schlüssel kann ein mit dem neuen verschlüsseltes Secret nicht lesen, und einer, der Anmeldedaten speichert, würde sie mit dem alten Schlüssel schreiben. Stellen Sie daher alle zusammen um:

1. Stoppen Sie die Controller-Knoten und den Worker.
2. Setzen Sie das neue `ENCRYPTION_SECRET` auf allen und `ENCRYPTION_SECRET_PREVIOUS` auf dem Worker.
3. Starten Sie den Worker und warten Sie auf die Zeile in seinem Log.
4. Starten Sie die Controller-Knoten.
5. Geben Sie den neuen Schlüssel jedem [Node-Runner](../../rte/run.html) im Datenbankmodus, der sich selbst registriert. Ein Runner in einem Socket-Modus braucht nichts.

---

## Wenn der Schlüssel bekannt geworden ist

Ein neuer Schlüssel schützt, was ab jetzt gespeichert wird, nicht was bereits kopiert wurde. Wenn jemand sowohl den alten Schlüssel als auch die Datenbank oder ein Backup gehabt haben könnte, ändern Sie auch die Passwörter und Token selbst, in den Systemen, zu denen sie gehören.
