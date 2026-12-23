---
layout: default
title: "Zuletzt verwendet und Läufe"
parent: "Gespeicherte Jobs"
nav_order: 3
translated_from: 6fb75afa213169f189dbf21109b9ff674ce335e5
---

# Zuletzt verwendet und Läufe
{: .no_toc }

Wann ein gespeicherter Job zuletzt verwendet wurde und welche Jobs aus ihm gestartet wurden
{: .fs-6 .fw-300 }

---

Für alle, die die Liste in Ordnung halten: welche gespeicherten Jobs noch in Gebrauch sind.

Ab 7.7.0 merkt sich ein gespeicherter Job seine letzte Verwendung und die aus ihm gestarteten Jobs, so sehen Sie die noch genutzten.

Diese Starts zählen als Verwendung eines gespeicherten Jobs:

| Start | Wann er zählt |
|---|---|
| Das daraus geöffnete Formular (**Im Formular öffnen**) oder eines, das mit **Aus Speicher laden** gefüllt wurde | Wenn der Job gestartet wird |
| **Später ausführen** aus diesem Formular | Wenn der geplante Lauf startet, nicht wenn er geplant wird |
| Ein **Neustart** eines aus ihm gestarteten Jobs | Wenn der Neustart beginnt, mit denselben oder geänderten Werten |
| `launch_job` oder `plan_job` von MCP mit ihm | Wie oben |

Die Läufe eines Zeitplans zählen nie, auch nicht bei einem, der aus einem gespeicherten Job erstellt wurde: Ein Zeitplan hat seine eigene Kopie der Werte. Ein Start zählt nur, wenn der Benutzer den gespeicherten Job sehen darf; einer, der inzwischen gelöscht oder verborgen ist, wird übersprungen, und der Job läuft trotzdem.

Die Job-Seite nennt den gespeicherten Job, aus dem ein Job gestartet wurde, mit einem Link, wenn Sie ihn sehen dürfen. Der Tab **Läufe** auf der Seite des gespeicherten Jobs listet die aus ihm gestarteten Jobs auf, die Sie sehen dürfen, mit Status, Start, Ende und Dauer.
