---
layout: default
title: "Backups und ein verlorener Schlüssel"
parent: "Verschlüsselungsschlüssel"
nav_order: 3
translated_from: 4c5560ee1fa13372ed6f357101c4e3fcb592e37f
---

# Backups und ein verlorener Schlüssel
{: .no_toc }

Auf einem anderen Host wiederherstellen oder ohne den alten Schlüssel neu beginnen
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Für Administratoren: Ein Backup enthält die gespeicherten Secrets verschlüsselt und nie den Schlüssel, den sie brauchen.

---

## Was ein Backup braucht

Ein Backup lässt `ENCRYPTION_SECRET`, `ENCRYPTION_SECRET_PREVIOUS` und `ACCESS_TOKEN_SECRET` absichtlich weg: Wer das Backup findet, kann die Secrets darin nicht lesen. Bewahren Sie zu jedem Backup, an einem anderen Ort, den Schlüssel auf, der beim Erstellen in Gebrauch war. Siehe [Backups](../../production/backups.html).

---

## Wiederherstellen

Was Sie setzen, hängt vom Schlüssel des Servers ab, auf dem Sie wiederherstellen:

| Der Server hat | Was zu tun ist |
|---|---|
| Den Schlüssel, mit dem das Backup erstellt wurde | Nichts weiter: Stellen Sie es wieder her |
| Einen anderen Schlüssel, etwa bei einem neuen Host oder einem seither geänderten Schlüssel | Stellen Sie es wieder her, setzen Sie `ENCRYPTION_SECRET_PREVIOUS` auf den Schlüssel des Backups und starten Sie neu: Die wiederhergestellten Secrets werden mit dem Schlüssel des Servers [neu verschlüsselt](changing.html) |

Bis zu diesem Neustart schlägt die Anmeldung bei allem fehl, was ein gespeichertes Secret verwendet.

---

## Wenn der Schlüssel verloren ist

Nichts kann die gespeicherten Secrets zurückbringen: nicht AnsibleForms, nicht ein Backup. Suchen Sie zuerst dort, wo eine Kopie sein könnte:

- Das `Secret` im Cluster. Das vom Helm-Chart erzeugte übersteht `helm uninstall`.
- Die Umgebungsdatei der App und die Backups dieses Hosts.
- Ein Container, der noch läuft, oder ein gestoppter: `docker inspect <container>` zeigt seine Variablen.

Ohne den Schlüssel verweigert der Server den Start, da er nicht lesen kann, was gespeichert ist. Um ohne die alten Secrets weiterzumachen:

1. Stoppen Sie den Server und erstellen Sie eine Kopie der Datenbank.
2. Setzen Sie ein neues `ENCRYPTION_SECRET` und bewahren Sie diesmal eine Kopie davon auf.
3. Entfernen Sie die Markierung des alten Schlüssels aus der Datenbank:

   ```sql
   UPDATE AnsibleForms.settings SET encryption_check = NULL;
   ```

4. Starten Sie den Server. Die gespeicherten Secrets sind noch da, aber unlesbar.
5. Geben Sie jedes Secret erneut ein: die Anmeldedaten, die Webhook-Adressen und den API-Schlüssel des Chat-Assistenten, wenn er nicht in Anmeldedaten steht.

{: .warning }
> Tun Sie das nur, wenn der Schlüssel wirklich weg ist. Finden Sie ihn später, lässt sich nur noch die Kopie der Datenbank aus Schritt 1 damit lesen.

Lokale Benutzer melden sich an wie zuvor. Im [Config-Seed](../../seed/) aufbewahrte Secrets kommen beim Start zurück, die eines [Repositorys](../../repositories/config-as-code.html) mit seinem nächsten Pull.
