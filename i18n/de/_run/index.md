---
layout: default
title: Wie ein Job läuft
nav_order: 1
permalink: /run/
translated_from: e624637a89f5073227ecd43e4b1c145676b65108
---

# Wie ein Job läuft
{: .no_toc }

Vom gestarteten Formular zum Container einer Laufzeitumgebung
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Für Administratoren: wo die Jobs von AnsibleForms laufen, und die drei Teile dieses Abschnitts, die sie dorthin bringen.

---

## Von einem Formular zu einem Container

Ein gestartetes Formular wird zu einem Job, und der Job geht drei Schritte vom Controller bis zum Playbook, das er ausführt:

1. **Der Controller** : Er prüft das Formular, speichert den Job und übergibt ihn einem Runner, dem vom Formular genannten oder dem Standard seines Typs
2. **Der Runner** : der eigene Runner von AnsibleForms für Playbooks und Workflows, oder AWX, AAP, Ascender, Jenkins, Rundeck oder Semaphore
3. **Der Container** : Der Runner von AnsibleForms startet für den Job einen Container mit dem Image einer Laufzeitumgebung, an seinem Ende entfernt

Der Controller führt selbst kein Playbook aus. Der veraltete Node-Runner führt stattdessen jedes Playbook in seinem eigenen Container aus,
dessen Image dann die Laufzeitumgebung ist, und ein Runner eines anderen Produkts führt seine Templates und Jobs so aus, wie dieses Produkt es tut.

---

## In diesem Abschnitt

Jede Gruppe dieses Abschnitts behandelt einen dieser Teile:

| Gruppe | Inhalt |
|---|---|
| [Runner](../runners.html) | Die Runner-Typen, einen hinzufügen und einen freigeben, der beitreten will, und die Einstellungen eines Runners |
| [AnsibleForms-Runner](../rte/runner/) | Der eigene Runner von AnsibleForms: seine Modi und Einstellungen, auf Docker, Podman oder Kubernetes, und mehrere davon |
| [Laufzeitumgebungen](../runtime-environments.html) | Was das Image eines Jobs enthält, eine im Designer definieren, der Builder, die Registries |
