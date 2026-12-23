---
layout: default
title: "Ein Secret ändern"
parent: "Secrets aus der Umgebung"
nav_order: 5
translated_from: 83313cb8242195321bb331afd8828acfeff08aa4
---

# Ein Secret ändern
{: .no_toc }

Dem Server einen neuen Wert geben und ihn dazu bringen, ihn zu verwenden
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Für Administratoren: Der Server liest seine Umgebung nur beim Start, daher braucht ein neuer Wert einen Neustart.

---

## Die Schritte

Ein Git-Repository braucht nach dem Neustart außerdem einen Pull:

1. Ändern Sie den Wert dort, wo er aufbewahrt wird: im Secret-Manager, im `Secret` oder in der Datei.
2. [Starten Sie den Server neu](#restarting-the-server).
3. Der Config-Seed wird beim Start angewendet. Bei einem Git-Repository verwenden Sie **Pull** am Repository oder warten Sie auf seinen nächsten Pull.

---

## Den Server neu starten

Wie Sie neu starten, hängt davon ab, wo der Server läuft:

| Wo | Befehl |
|---|---|
| Kubernetes | `kubectl rollout restart deployment/<name>` |
| Docker Compose | `docker compose up -d` |
| Docker oder Podman | Den Container entfernen und erneut starten: Ein bloßer Neustart behält die alten Variablen |
| Native Installation | `sudo systemctl restart ansibleforms` |

Ein `Secret`, das sich ändert, startet die Pods nicht neu, die es als Variablen lesen, egal wer es geändert hat. Bei mehreren App-Knoten starten Sie alle neu.
