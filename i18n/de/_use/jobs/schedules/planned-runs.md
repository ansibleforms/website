---
layout: default
title: "Geplante Läufe"
parent: "Zeitpläne"
nav_order: 5
translated_from: 0024423cf160796d590e61f88e396ad3f231f69b
---

# Geplante Läufe
{: .no_toc }

Was Später ausführen macht: ein Lauf eines Formulars, als der Benutzer, der ihn geplant hat
{: .fs-6 .fw-300 }

---

Für Administratoren: die Läufe, die Benutzer für sich selbst planen, und wie sie geprüft werden.

**Später ausführen (einmalig)** erzeugt einen geplanten Lauf: einen einmaligen Zeitplan, der an den Benutzer gebunden ist, der es gewählt hat. Ab 7.2.0 gilt das für jeden Benutzer, auch für einen Admin oder einen mit `allowScheduledJobs`.

- **Beim Planen** prüft der Server, ob der Benutzer das Formular ausführen darf (seine `roles`), und der Verbose-Modus braucht `allowVerboseMode`. Ein geplanter Lauf ist immer einmalig; ein Cron-Ausdruck oder eine rrule wird abgelehnt. Ab 7.13.0 braucht der [Check-Modus](../actions.html#check-mode) `allowCheckMode`.
- **Unter der Start-Validierung `enforce`** werden die Feldwerte beim Planen geprüft, sodass ein Lauf, der abgelehnt würde, abgelehnt wird, während der Benutzer noch hinsieht.
- **Beim Ausführen** läuft der Job als dieser Benutzer, in seinem Besitz, mit denselben Prüfungen wie ein Start aus dem Browser: die Rollen des Formulars, wie sie dann sind, die entfernten reservierten Extravars und die Start-Validierung. `ansibleforms_user` beschreibt ihn.

Wer ohne `allowScheduledJobs` plant, sieht **Jobs > Geplant** nicht; der Job erscheint im eigenen Jobverlauf. Ein geplanter Lauf wird nach seinem Lauf immer entfernt.
