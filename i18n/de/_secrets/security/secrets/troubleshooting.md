---
layout: default
title: "Fehlerbehebung"
parent: "Verschlüsselungsschlüssel"
nav_order: 4
translated_from: 0884dd258a26616ebd85c82aa661328a3f40d89b
---

# Fehlerbehebung
{: .no_toc }

Die Meldungen beim Start und was zu tun ist
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Für Administratoren: Die Meldungen zum Schlüssel stehen im Serverprotokoll, im Log des Workers, wenn `AF_ROLE` den Server aufteilt. Die meisten beginnen mit `[SECURITY]`.

---

## Die Meldungen

Jede sagt, ob etwas geändert wurde:

| Meldung | Was zu tun ist |
|---|---|
| `ENCRYPTION_SECRET is not set. Stored passwords are encrypted with the default key` | Nur eine Warnung. [Setzen Sie einen Schlüssel](encryption-secret.html#setting-it): Die gespeicherten Secrets werden damit neu verschlüsselt |
| `The stored secrets were encrypted with a key that is not ENCRYPTION_SECRET` | Der Server startet nicht, und nichts wurde geändert. Setzen Sie `ENCRYPTION_SECRET_PREVIOUS` auf den alten Schlüssel, oder setzen Sie den alten Schlüssel wieder ein |
| `Could not re-encrypt the stored secrets with ENCRYPTION_SECRET, nothing was changed` | Der Rest der Meldung sagt, warum. Die Secrets haben noch den alten Schlüssel |
| `Re-encrypted 14 stored secrets from the default key with ENCRYPTION_SECRET` | Nichts: Es hat funktioniert |

---

## Der Schlüssel wurde nicht geändert, aber der Server verweigert den Start

Der Wert, der den Server erreicht, ist dann nicht der, den Sie vermuten:

| Was Sie prüfen | Warum |
|---|---|
| Anführungszeichen um den Wert | `docker run --env-file` macht sie zu einem Teil des Schlüssels |
| Ein `$` im Wert | Docker Compose ersetzt es: Setzen Sie den Wert in einfache Anführungszeichen |
| Ein Zeilenumbruch am Ende | Ein mit `echo` erstelltes `Secret` enthält einen: Verwenden Sie `printf '%s'` |
| Eine andere Datei oder ein anderes `Secret` | Der neue Container liest eine andere Quelle als der vorherige |

Mehr dazu steht unter [Secrets aus der Umgebung](../../secrets-from-the-environment/troubleshooting.html).

---

## Jede Anmeldung bei einem anderen System schlägt fehl

LDAP, die Runner und die Repositories lehnen alle auf einmal ihr Passwort ab, wenn ein Knoten die Secrets mit einem anderen Schlüssel liest:

- **Nur auf einem Knoten**: Er hat nicht dasselbe `ENCRYPTION_SECRET` wie die anderen.
- **Nach einer Wiederherstellung**: Das Backup wurde mit einem anderen Schlüssel erstellt, siehe [Wiederherstellen](backups-and-loss.html#restoring-it).
- **`Invalid key length` im Log**: Der Schlüssel enthält einen Buchstaben mit Akzent oder Umlaut, siehe [Einen guten Schlüssel erzeugen](encryption-secret.html#making-a-good-one).
